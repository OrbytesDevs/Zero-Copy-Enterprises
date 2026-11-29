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

**No hay API de reservas de terceros.** Un navegador descargando 500 GB no
declara nada. Por eso el gobernador distingue entre *comprometido* (lo que él
reservó) y *en riesgo* (lo que otros están consumiendo ahora).

## Las cuentas

```
libre_efectivo = libre_real − Σ reservas_activas
tasa_consumo   = (libre_anterior − libre_actual) / intervalo     [B/s]
tiempo_agotado = libre_efectivo / tasa_consumo                    [s]
margen         = tiempo_agotado − tiempo_estimado_de_transferencia
```

Con `tasa_consumo ≈ 0`, el margen es infinito y se acepta.
Con tasa positiva, el margen es lo que decide.

## Umbrales (valores iniciales, configurables)

| Parámetro | Valor | Motivo |
|---|---|---|
| Piso absoluto | 2 GB | el sistema necesita aire |
| Margen de seguridad | 5 % del volumen o 5 GB, el mayor | absorbe picos |
| Muestreo | 5 s | suficiente para tendencias, barato |
| Ventana de decisión | 2 muestras | evita decidir por un pico aislado |
| Margen mínimo aceptable | 20 % del tiempo estimado | si no, se encola |

## Acciones

| Situación | Acción | Qué ve el usuario |
|---|---|---|
| `libre_efectivo ≥ reserva + piso` y margen holgado | **Aceptar** | la transferencia arranca |
| Entra ahora, pero la tendencia no da margen | **Dosificar** | "se recibe a 40 MB/s para no competir" |
| No entra ahora, pero entrará | **Encolar** | "en espera: faltan 28 GB, se reintenta automáticamente" |
| No entra y no hay tendencia a que entre | **Rechazar** | "no hay espacio: faltan 28 GB" |

## El caso del usuario

Llegan 40 GB. Hay 120 GB libres. Una descarga consume 12 MB/s.

```
libre_efectivo = 120 GB − 40 GB (esta oferta) = 80 GB
tasa_consumo   = 12 MB/s
tiempo_agotado = 80 GB / 12 MB/s ≈ 111 min
estimado de la transferencia (a 80 MB/s) ≈ 9 min
margen ≈ 102 min → se acepta, con aviso de contexto
```

Si la descarga fuera a 600 MB/s:

```
tiempo_agotado ≈ 2,2 min
estimado ≈ 9 min → NO alcanza
→ encolar o dosificar, y avisar: "el disco se llena en ~2 minutos por otra descarga"
```

## Reserva materializada

Aceptar no es anotar un número: es crear el archivo de preparación y extenderlo
hasta el tamaño declarado. En NTFS eso fuerza la asignación. Sin ese paso, la
reserva es una promesa en memoria que el primer programa que escriba se lleva
puesta.

## Límites conocidos

- La tendencia es una **estimación**: una descarga que arranca después de la
  aceptación puede invalidarla. Por eso se reevalúa durante la transferencia y
  se puede pausar antes de llegar al piso.
- Sin filtro de kernel no se pueden ver reservas de terceros (ver
  [50-ARQUITECTURA](50-ARQUITECTURA.md), nivel L3).
- En volúmenes de red, la cuota del recurso no es la del disco local: hay que
  consultar ambas.
