# Gobernador de espacio

El NPC decide si una transferencia entra, se encola, se rechaza o se dosifica,
mirando no solo el espacio libre del momento sino lo que ya está comprometido y
la tendencia del disco.

## Lo que mide

| Dato | Fuente | Precisión |
|---|---|---|
| Espacio libre real | `GetDiskFreeSpaceEx` | exacta |
| Bytes comprometidos por el NPC | tabla de reservas | exacta |
| Bytes recibidos/enviados por el NPC | contadores del motor | exacta |
| Tendencia del disco | muestreo del libre cada 5 s | estimada |
| Escritura por proceso | `GetProcessIoCounters` | aproximada |
| Cuotas de volumen | `GetDiskFreeSpaceEx` / cuotas NTFS | exacta si están activas |

**No hay API de reservas de terceros.** Un navegador descargando 500 GiB no
declara nada. Por eso el gobernador distingue entre *comprometido* (lo que él
reservó) y *en riesgo* (lo que otros están consumiendo ahora).

## Las cuentas

```
libre_real     = número del sistema (GetDiskFreeSpaceEx)
libre_efectivo = libre_real − Σ reservas_activas
```

`reservas_activas` son las que este equipo comprometió, no todas las del mundo.
`libre_efectivo` es lo que podría ofrecerse hoy sin tocar lo ya comprometido.

Para la tendencia hay que separar tres magnitudes y no mezclarlas nunca:

```
consumo_propio = escrituras del NPC + eventos de reserva materializada    [B]
consumo_ajeno  = (libre_anterior − libre_actual) − consumo_propio         [B]
tasa_ajena     = consumo_ajeno / intervalo                                [B/s]
headroom       = libre_efectivo − reserva − piso
tiempo_agotado = headroom / tasa_ajena                                    [s]
margen         = tiempo_agotado − tiempo_estimado_de_transferencia        [s]
```

La proyección resta **tres** cosas y no dos: la reserva propia y el piso. La
reserva porque, al aceptar, esos bytes se materializan y dejan de estar
disponibles para el consumo ajeno; calcular el agotamiento sin restarla
sobrestima el margen en `reserva / tasa_ajena`, que en el ejemplo de este
documento son más de 50 minutos. El piso, porque es la cantidad de espacio que
la política declara intocable: un disco que llega al piso ya se considera
agotado para el gobernador, y proyectar sobre bytes que no se pueden usar
sobrestima otra vez, en `piso / tasa_ajena`.

Si `libre_efectivo − reserva < piso`, entonces `headroom ≤ 0`,
`tiempo_agotado = 0` y la oferta se rechaza sin proyectar: no tiene sentido
estimar cuándo se llena un disco que ya está por debajo del piso que el producto
se comprometió a respetar.

La razón de restar `consumo_propio` es la otra mitad del problema y es distinta.
La reserva materializada extiende el archivo de preparación hasta el tamaño
declarado en el momento de aceptar: en el ejemplo de este documento, 40 GiB de
golpe. Calculada sobre `libre_real`, la fórmula leería 40 GiB / 5 s = 8 GiB/s de
consumo ajeno, proyectaría un agotamiento inmediato y empezaría a rechazar
transferencias que sí entraban. La reserva propia **no es** un consumo de otro y
no puede entrar en la tendencia.

Los dos errores son opuestos y hay que evitar los dos: descontar la reserva de la
tendencia (mal) y no descontarla del headroom (también mal). La reserva no es
consumo ajeno, pero sí es espacio que deja de estar libre.

Los eventos de reserva se descuentan como eventos discretos, no como tasa. Las
escrituras propias se miden con los contadores del proceso
(`GetProcessIoCounters`, aproximada) y se concilian con los bytes que el motor
informa como escritos; la diferencia se trata como ruido y no como tendencia.

Con `tasa_ajena ≈ 0`, el margen es infinito y se acepta.

## Qué decide y qué informa

Hay dos condiciones y conviene no confundirlas. La primera decide; la segunda
informa.

- **Decide el espacio:** se acepta si `libre_efectivo ≥ reserva + piso`, y nada
  más. Es un cálculo exacto sobre números exactos.
- **Informa el tiempo:** el `margen` es una proyección estimada. Se usa para
  elegir entre aceptar, dosificar o encolar, y para el aviso al usuario. No
  autoriza por sí solo a rechazar una transferencia que entra: con tendencia
  dudosa, se acepta y se reevalúa durante la transferencia.

La distinción existe porque el margen depende de una estimación y la reserva no.
Antes este documento tenía las dos condiciones escritas como si fueran la misma
regla, y no lo son.

## Umbrales (valores iniciales, configurables)

| Parámetro | Valor | Motivo |
|---|---|---|
| Piso absoluto | 2 GiB | el sistema necesita aire |
| Margen de seguridad | 5 % del volumen o 5 GiB, el mayor | absorbe picos |
| Muestreo | 5 s | suficiente para tendencias, barato |
| Ventana de decisión | 2 muestras | evita decidir por un pico aislado |
| Margen mínimo aceptable | 20 % del tiempo estimado | si no, se dosifica o se encola |

## Acciones

| Situación | Acción | Qué ve el usuario |
|---|---|---|
| `libre_efectivo ≥ reserva + piso`, margen holgado | **Aceptar** | la transferencia arranca |
| Entra ahora, pero la tendencia no da margen | **Dosificar** | "se recibe a 40 MiB/s para no competir" |
| No entra ahora, pero entrará | **Encolar** | "en espera: faltan 28 GiB, se reintenta automáticamente" |
| `libre_efectivo < reserva + piso` | **Rechazar** | "no hay espacio: faltan 28 GiB" |

## El caso del usuario

Llegan 40 GiB y esta oferta todavía **no** es una reserva. Hay 120 GiB libres,
sin otras reservas activas, y una descarga consume 12 MiB/s. Se usan GiB y MiB
en todo el ejemplo para que no haya dos unidades en el mismo cálculo
(1 GiB = 1024 MiB).

```
libre_real     = 120 GiB
libre_efectivo = 120 GiB − 0 GiB (reservas activas) = 120 GiB
reserva        = 40 GiB
piso           = 2 GiB

espacio: 120 ≥ 40 + 2  → entra

headroom       = 120 − 40 − 2 = 78 GiB = 79 872 MiB
tiempo_agotado = 79 872 MiB / 12 MiB/s = 6656 s ≈ 111 min
estimado de la transferencia (40 GiB a 80 MiB/s) ≈ 512 s ≈ 9 min
margen = 6656 − 512 = 6144 s ≈ 102 min → holgado: se acepta
```

La reserva y el piso se restan del headroom por dos razones distintas. La reserva
porque, al aceptar, esos 40 GiB se materializan y dejan de estar disponibles para
el consumo ajeno: sin restarla, el margen se sobrestima en `reserva / tasa_ajena`,
que acá son 57 min. El piso porque son los 2 GiB que la política declara
intocables: sin restarlo, se sobrestima en `piso / tasa_ajena`, que acá son 2,8
min pero que en un enlace rápido o con un piso grande pesa igual.

Si la descarga fuera a 600 MiB/s:

```
tiempo_agotado = 79 872 MiB / 600 MiB/s ≈ 133 s ≈ 2,2 min
estimado ≈ 9 min → el margen no alcanza, aunque el espacio sí
→ dosificar o encolar, y avisar: "el disco se llena en ~2 minutos por otra descarga"
```

La diferencia con la versión anterior de este ejemplo está en la primera línea:
antes el `libre_efectivo` restaba la oferta antes de que fuera una reserva, y la
misma variable tenía dos definiciones en el mismo documento.

Unidades: el margen se expresa en **segundos** en la fórmula y en el recibo, y en
minutos solo en el aviso al usuario, donde se escribe "≈ 102 min". El recibo no
lleva sufijos que cambien la unidad.

## Reserva materializada

Aceptar no es anotar un número: es crear el archivo de preparación y extenderlo
hasta el tamaño declarado. En NTFS eso fuerza la asignación. Sin ese paso, la
reserva es una promesa en memoria que el primer programa que escriba se lleva
puesta.

La preparación se crea en el **volumen del destino** (ver
[20-PROTOCOLO](20-PROTOCOLO.md), "El volumen de la preparación"), y la reserva se
calcula contra el espacio libre de ese volumen. Aceptar contra otro volumen es
aceptar para fallar en el `PUBLISH`.

## Dónde vive la tabla de reservas

En el directorio de preparación del volumen de destino, no en memoria. Lo que
existe ahí es una reserva; lo que no existe, no lo es.

La razón es de recuperación. Una tabla en memoria se pierde en el reinicio y deja
los bytes asignados sin dueño declarado: el usuario ve disco ocupado que nadie
explica, y el gobernador no puede descontar lo que no sabe que existe. La tabla
en memoria se conserva como **caché** de consulta, reconstruible por completo al
arrancar recorriendo el directorio de preparación.

## Barrido de reservas huérfanas

Una reserva es huérfana cuando el journal no muestra actividad para su
transferencia en un plazo mayor que el `reintentar_en` que el `REJECT` declara,
o cuando su transferencia no figura en el journal y su antigüedad supera ese
plazo.

El barrido corre **al arrancar** y cada vez que se recupera el estado, con tres
reglas:

1. No borra: mueve el archivo de preparación a cuarentena dentro del mismo
   volumen y registra el evento. Si el operador reanuda la transferencia, el
   archivo vuelve y la reserva sigue válida.
2. Respeta las transferencias `recibiendo` y `verificando` que tengan journal
   vivo, aunque sean viejas.
3. Reporta en el recibo del arranque siguiente: cuántas reservas se barrieron,
   cuánto espacio se recuperó y qué transferencias quedaron sin terminar.

La cuarentena tiene su propio plazo, mayor, y también se barre. El objetivo no es
conservar temporales para siempre: es que ningún byte asignado quede sin
explicación en el recibo.

## Unidades

Todas las magnitudes de este documento se expresan en **GiB, MiB y MiB/s**, que es
lo que informa el sistema de archivos en Windows. No se mezclan GB decimales con
GiB binarios en el mismo cálculo: `2 GB` y `2 GiB` difieren un 7,4 %, y restar un
piso en GB de un libre en GiB produce un error que crece con el tamaño del
volumen.

En el texto para el usuario se escribe la unidad completa ("quedan 28 GiB"). En
la configuración se aceptan valores con sufijo (`2GiB`, `500MiB`) y sin sufijo se
interpretan como GiB. Está prohibido configurar un umbral sin unidad y que el
sistema adivine.

## Volúmenes más chicos que el piso

Si `piso > libre_real` del volumen, el gobernador rechaza **toda** oferta con
`espacio_insuficiente`, incluida una de 10 MiB, y lo informa como causa
persistente: el volumen es más chico que la política, no es una falta de espacio
momentánea. Reintentar no va a cambiar nada y el aviso tiene que decir eso.

Sin esta regla, un volumen de 1 GiB con un piso de 2 GiB se queda en un estado
donde nada entra y nadie entiende por qué. La salida es del operador: bajar el
piso para ese volumen, o no usar ese volumen como destino.

## Límites conocidos

- La tendencia es una **estimación**: una descarga que arranca después de la
  aceptación puede invalidarla. Por eso se reevalúa durante la transferencia y
  se puede pausar antes de llegar al piso.
- Sin filtro de kernel no se pueden ver reservas de terceros (ver
  [50-ARQUITECTURA](50-ARQUITECTURA.md), nivel L3).
- En volúmenes de red, la cuota del recurso no es la del disco local: hay que
  consultar ambas. La reserva se calcula contra la del recurso, porque es la que
  decide si el `PUBLISH` va a poder renombrar.
- La reserva materializada **compromete el espacio antes de usarlo**: en un
  volumen con poco aire, aceptar una transferencia grande reduce el espacio
  disponible para los demás procesos durante toda la transferencia, no solo al
  final. Es el precio de la garantía, y el aviso al usuario tiene que decirlo.
- El barrido de reservas huérfanas mueve archivos dentro del volumen de destino.
  Si ese volumen está desconectado, la cuarentena espera: no se libera espacio
  en un volumen que no se puede abrir, y el recibo lo informa como pendiente.
