# Revisión de la especificación: diagnóstico

Revisión del borrador completo, hecha sobre el commit `defdf66`. No es una
reescritura ni una propuesta cerrada: es un diagnóstico con hallazgos
identificados, para que cada uno se discuta, se acepte o se descarte por
separado.

**Estado al 2026-11-29: los 17 hallazgos están resueltos.** Trece se corrigieron
en la especificación (H1, H2, H3, H4, H5, H6, H10, H11, H12, H13, H14, H15, H16),
dos se reescribieron porque el diagnóstico original era parcial (H7 y H9, ver más
abajo), y uno se resolvió con una decisión (H8, vía A11). El detalle de cada
cierre está en la columna de la tabla y en [90-DECISIONES](90-DECISIONES.md).

Este documento **no se reescribe**: queda como registro de lo que decía la
especificación antes de las correcciones. Por eso conserva las citas originales
aunque el texto citado ya no exista con esa redacción.

Las preguntas que este informe abre están registradas como **A11 a A14** en
[90-DECISIONES](90-DECISIONES.md). Los hallazgos marcados como *corrección* no
abren decisión: son defectos del texto actual que se arreglan en el documento
correspondiente.

## Resumen

| # | Hallazgo | Tipo | Severidad | Documento afectado |
|---|---|---|---|---|
| # | Hallazgo | Tipo | Severidad | Documento afectado | Estado |
|---|---|---|---|---|---|
| H1 | El código de emparejamiento no está ligado al handshake | corrección | alta | [20-PROTOCOLO](20-PROTOCOLO.md) | corregido |
| H2 | El manifiesto no compromete los bloques | corrección | alta | [20-PROTOCOLO](20-PROTOCOLO.md) | corregido |
| H3 | La reserva materializada contamina la tendencia del gobernador | corrección | alta | [30-GOBERNADOR](30-GOBERNADOR-ESPACIO.md) | corregido |
| H4 | El recibo "bilateral" no está ligado entre puntas | decisión A12 | alta | [40-AUDITORIA](40-AUDITORIA.md) | cerrado por D11 |
| H5 | El origen puede cambiar durante la transferencia | decisión A13 | alta | [20-PROTOCOLO](20-PROTOCOLO.md), [40-AUDITORIA](40-AUDITORIA.md) | cerrado por D12 |
| H6 | No hay recolección de reservas huérfanas | decisión A14 | media | [30-GOBERNADOR](30-GOBERNADOR-ESPACIO.md), [50-ARQUITECTURA](50-ARQUITECTURA.md) | cerrado por D13 |
| H7 | El conjunto competitivo está mal elegido | corrección | alta (comercial) | [00-VISION](00-VISION.md) | corregido y acotado |
| H8 | El público y el nodo central se contradicen | decisión A11 | alta (estratégica) | [00-VISION](00-VISION.md), [60-NODO-CENTRAL](60-NODO-CENTRAL.md) | cerrado por D10 |
| H9 | La palanca de compra no está definida | corrección | media | [00-VISION](00-VISION.md) | corregido y acotado |
| H10 | El recibo no atribuye una decisión a una persona | corrección | media | [40-AUDITORIA](40-AUDITORIA.md) | corregido |
| H11 | Unidades y variables inconsistentes en el gobernador | corrección | baja | [30-GOBERNADOR](30-GOBERNADOR-ESPACIO.md) | corregido |
| H12 | El renombrado atómico exige mismo volumen y no se dice | corrección | baja | [20-PROTOCOLO](20-PROTOCOLO.md), [50-ARQUITECTURA](50-ARQUITECTURA.md) | corregido |
| H13 | `hash_global` sobre longitud válida no está definido | corrección | baja | [40-AUDITORIA](40-AUDITORIA.md) | corregido |
| H14 | El criterio de salida de 0.1 es un escenario único | corrección | media | [ROADMAP](../ROADMAP.md) | corregido |
| H15 | El criterio de 0.2 no dice cómo se monta el escenario | corrección | baja | [ROADMAP](../ROADMAP.md) | corregido |
| H16 | El límite del encadenamiento no está declarado | corrección | baja | [40-AUDITORIA](40-AUDITORIA.md) | corregido |
| H17 | La proyección no descuenta el piso del headroom | corrección | media | [30-GOBERNADOR](30-GOBERNADOR-ESPACIO.md) | corregido |

Lectura del conjunto: **cinco hallazgos altos son técnicos y tocan el protocolo
o el gobernador**; dos son estratégicos y tocan el documento de visión. Ninguno
obliga a cambiar la arquitectura; tres obligan a cambiar mensajes del protocolo
antes de escribir la primera línea.

## Método y alcance

Se leyó la totalidad de `README.md`, `ROADMAP.md` y `docs/`. Cada hallazgo se
contrasta contra lo que el propio repositorio afirma, no contra una
implementación, porque el repositorio declara "Borrador de especificación. Nada
implementado".

No hay mediciones propias. Cuando el informe usa un número, ese número sale de
los documentos citados.

## Lo que se sostiene sin cambios

Conviene decirlo primero, porque es lo que no debería perderse en la discusión:

1. **"No decide en el camino de los bytes".** Es la decisión más madura del
   borrador. Todo el resto del mercado agrega adaptatividad y con eso destruye
   la auditabilidad. Es el invariante que hay que defender con más fuerza.
2. **El giro de "copiar" a "constatar".** El dolor del usuario no es el ancho de
   banda: es no saber si llegó completo ni quién lo mandó.
3. **La evidencia de la decisión de espacio dentro del recibo.** Es la
   diferencia real con un log de aplicación: el recibo prueba que el sistema
   evaluó, no solo que copió.
4. **La sección "Lo que el recibo no prueba".** Enumera los límites de la
   garantía antes de que el cliente los descubra. Es honestidad técnica y, al
   mismo tiempo, el mejor argumento de venta disponible.
5. **El límite con el producto de escritorio y la puerta común del motor.** Es
   la defensa estructural contra el crecimiento de alcance, que es la forma más
   común en que muere una especificación de este tipo.
6. **La separación entre el núcleo determinista y la interfaz en lenguaje
   natural.** Está bien resuelta en [10-MODELO-NPC](10-MODELO-NPC.md).

## H7 — El conjunto competitivo está mal elegido

> **Corrección al diagnóstico original.** Este hallazgo se escribió antes de leer
> `docs/70-PROBLEMAS-DEL-NICHO.md`, que ya hacía el análisis de competidores con
> fuentes. El problema no era "no hay análisis", sino que `00-VISION.md` seguía
> comparándose con las tres alternativas equivocadas mientras el análisis real
> vivía en otro documento. Se corrigió `00-VISION.md` y **no se duplicó** `70`:
> la tabla de competidores quedó resumida en visión, con el detalle y las fuentes
> en `70`. El texto de abajo se conserva como se escribió.

[00-VISION](00-VISION.md) compara el producto con SMB, con "Compartir cerca" de
Windows y con copiar por el Explorador. Ninguna de las tres alternativas hace lo
que el producto promete: las tres carecen de reanudación y de verificación.

La objeción que va a aparecer en la primera reunión es otra:

> "Eso lo hago con `robocopy /Z` y un archivo de hashes. Viene con Windows."

Es una objeción válida. La reanudación y la verificación ya existen, sin costo,
en la caja. Si la propuesta se lee como "transferencia con reanudación y
verificación", el producto compite contra algo que el cliente ya tiene instalado
y pierde por precio.

Lo que esas herramientas no hacen, y es donde está el negocio:

- no reservan espacio en el receptor ni se niegan a empezar si no entra;
- no emiten un recibo firmado que sirva como evidencia ante un tercero;
- no exponen una política explicable: por qué se aceptó, con qué números;
- no tienen catálogo, cuotas ni retención.

La conclusión es de posicionamiento: **el diferencial no es la transferencia, es
la gobernanza de la transferencia**. Hoy el documento vende la parte commodity y
menciona la parte escasa como consecuencia. Debería ser al revés.

Corrección propuesta: reemplazar la lista de "El problema" por una tabla que
nombra las herramientas que ya resuelven lo commodity (`robocopy`, `rsync`,
Syncthing, Resilio, DFS-R) y una columna con lo que ninguna resuelve. Si el
documento no puede llenar esa tabla, el producto no tiene tesis.

## H8 — El público y el nodo central se contradicen

[00-VISION](00-VISION.md) define el público como equipos de 2 a 50 máquinas
"sin infraestructura dedicada" y aclara que **no** es el público de un servidor
de archivos corporativo.

[60-NODO-CENTRAL](60-NODO-CENTRAL.md) pide, para el hub: equipo encendido
permanentemente sin suspensión, NVMe con espacio para la reserva máxima, IP fija
o nombre mDNS estable, UPS recomendada y backup del catálogo.

Un equipo que necesita UPS, IP fija, disco dedicado y respaldo del catálogo es un
servidor de archivos. Un hub con esos requisitos compite con un NAS, en desventaja:
le faltan las funciones que el NAS ya trae y le sobra mantenimiento.

Hay una salida, y el propio repositorio la tiene escrita pero enterrada: el
párrafo "Puente con empresas que ya tienen servidor" de
[60-NODO-CENTRAL](60-NODO-CENTRAL.md). Ese párrafo es la mejor idea comercial del
documento y está en la última sección del último archivo.

Opciones, para A11:

1. **Hub como pilar.** El producto es la nube privada local. Exige que el
   cliente monte un equipo dedicado. Contradice a `00-VISION`; hay que cambiar
   el público declarado.
2. **Hub como modo de despliegue.** El producto es la transferencia gobernada
   entre pares; el hub es una forma de instalación cuando el cliente ya tiene un
   equipo encendido. El público de `00-VISION` queda intacto y el párrafo del
   puente pasa a ser la tesis, no la excepción.
3. **Dos productos.** Separar el agente de transferencia (venta directa) del
   nodo central (venta con hardware o servidor del cliente). Duplica el trabajo
   comercial y de soporte.

Recomendación: la opción 2. Es la que menos construcción exige, la que sostiene
el público declarado y la que convierte el hub en una ventaja ("funciona sobre el
servidor que ya tenés") en lugar de un requisito ("comprate un equipo").

## H1 — El código de emparejamiento no está ligado al handshake

Cita de [20-PROTOCOLO](20-PROTOCOLO.md): el código de 6 dígitos se calcula "a
partir de los dos nonces".

Ese es el error clásico al construir un canal de autenticación por comparación
visual (SAS). Si el código depende solo de dos valores que el atacante en el
medio puede reenviar, el atacante no necesita alterarlos: transmite el handshake
tal cual entre las dos puntas, ambas ven el mismo número, ambas confirman y el
atacante queda en el medio con una sesión autenticada a cada lado.

El costo de explotarlo es bajo porque el ataque ocurre exactamente en el momento
en que el producto pide confianza: la primera vez que dos equipos se ven.

Corrección propuesta: el código se calcula sobre el **transcript completo del
handshake TLS** (canal binding, por ejemplo mediante un exportador de clave de
la sesión), no sobre los nonces sueltos. Así, cualquier alteración del handshake
cambia el número que ve el usuario. Conviene además fijar en el documento el
algoritmo exacto y su vector de prueba, porque este es el tipo de detalle que
cada implementación resuelve distinto y luego no interoperan.

Relacionado: la confirmación tiene que ser explícita en las dos puntas y el
estado "confirmado" tiene que quedar registrado junto al `device_id` con el que
se estableció, para que la próxima sesión no vuelva a pedir comparación sin
motivo. Hoy el documento no dice qué pasa después de la primera vez.

## H2 — El manifiesto no compromete los bloques

El `OFFER` lleva `hash_manifiesto`, y el `STREAM` lleva un hash por bloque. El
documento no dice **cómo se verifica un bloque reanudado contra el compromiso
del manifiesto**.

Si el receptor compara el bloque contra un hash que viaja con el bloque, la
verificación es circular: comprueba que llegó lo que el emisor dijo que iba a
mandar, no que sea lo ofertado. Un emisor malicioso, o una reanudación hecha
contra un estado viejo, entrega contenido distinto con hashes que coinciden, y
el recibo firma `completo`.

Para un producto cuya venta es la prueba, esto vacía la garantía.

Corrección propuesta: el manifiesto debe comprometer el árbol completo de hashes
(Merkle, o lista de hashes por bloque firmada en el `OFFER`), y el receptor debe
verificar **siempre contra ese compromiso**, nunca contra los hashes que llegan
con los bloques. Con Merkle, además, se resuelve la reanudación parcial sin
recalcular el archivo entero.

Efecto sobre el roadmap: agrega un paso al hito 0.1 (construcción y verificación
del árbol) y conviene que sea así, porque define el formato del manifiesto que
después usan todos los hitos.

## H3 — La reserva materializada contamina la tendencia del gobernador

La fórmula de [30-GOBERNADOR](30-GOBERNADOR-ESPACIO.md) es:

```
tasa_consumo = (libre_anterior − libre_actual) / intervalo
```

La reserva materializada extiende el archivo de preparación hasta el tamaño
declarado en el momento de aceptar. Eso hace caer el libre real de golpe: en el
ejemplo del propio documento, 40 GB en un solo intervalo de muestreo. Aplicada
la fórmula, el gobernador lee 40 GB / 5 s = 8 GB/s de "consumo de otros",
proyecta un agotamiento inmediato y empieza a rechazar o dosificar
transferencias que sí entraban.

El error es de atribución: **la fórmula no distingue una reserva propia de un
consumo ajeno**. El documento ya tiene el dato que falta en su tabla de fuentes
(`GetProcessIoCounters`, "aproximada"), pero la fórmula no lo usa.

Corrección propuesta: separar tres magnitudes y no mezclarlas nunca.

- `libre_real`: el número del sistema.
- `consumido_propio`: lo que el NPC escribió, medido por proceso y por evento de
  reserva.
- `consumido_ajeno`: `libre_real` menos consignaciones propias, derivado de la
  variación atribuible a otros.

La tendencia se calcula sobre `consumido_ajeno`, y los eventos de reserva se
descuentan como eventos discretos, no como tasa. Con eso la frase "sin filtro de
kernel no se pueden ver reservas de terceros" sigue siendo cierta y además deja
de importar para el cálculo propio.

## H4 — El recibo "bilateral" no está ligado entre puntas

[40-AUDITORIA](40-AUDITORIA.md) dice que se emite uno por transferencia, firmado
por cada punta, y que "las dos copias deben coincidir en los campos comunes".

Pero no hay ningún mecanismo que garantice que coinciden. Son dos documentos
independientes: el receptor puede tener `completo` y el emisor `fallido`, o
distintos valores en `verificacion.hash_global`, y nada lo detecta. El nombre
"bilateral" describe una intención, no una propiedad del sistema.

Para que sea bilateral hay que cerrar el intercambio: cada punta firma el
digest del recibo común y el acuse de la otra, y el recibo solo pasa a estado
`cerrado` cuando ambas firmas están presentes. Un recibo sin el acuse de la otra
punta queda `unilateral`, y el documento debe decir qué significa eso.

Esto abre **A12**: acuse cruzado del digest, o un único recibo firmado por las
dos partes. La primera opción es más simple y tolera que una punta nunca
responda; la segunda es más fuerte y exige que ambas estén en línea al final.

## H5 — El origen puede cambiar durante la transferencia

Ningún documento cubre el caso más común en la vida real: el archivo se está
escribiendo mientras se copia. Una exportación de base de datos, un render, un
archivo que otra persona tiene abierto.

En ese escenario el destino recibe una versión desgarrada, el hash coincide
—porque coincide con lo que se leyó—, el resultado se firma como `completo` y el
recibo miente con firma válida. Es el agujero que más rápido destruye la
confianza, porque no falla de forma visible.

Dos salidas, para A13:

1. **Snapshot.** Leer desde una copia puntual (VSS en Windows) cuando el origen
   lo permita. Garantía fuerte, costo de implementación y de permisos.
2. **Comprobación al publicar.** Registrar tamaño y fecha de modificación del
   origen al ofertar y volver a leerlos antes de publicar; si cambiaron, el
   resultado no es `completo` sino un estado explícito, por ejemplo
   `origen_inestable`. Garantía débil, costo casi nulo, y no miente.

Recomendación: la 2 en el primer release, porque el valor está en no afirmar de
más, y la 1 como opción por política cuando exista el servicio. Cualquiera de
las dos exige agregar el estado al enumerado de `resultado` y un campo al
recibo; eso es un cambio de formato, y por eso conviene decidirlo antes de 0.1,
que es el hito donde nace el recibo.

## H6 — No hay recolección de reservas huérfanas

Un receptor que se cae a mitad de una transferencia deja el archivo de
preparación extendido. En el ejemplo del gobernador son 40 GB de clusters
asignados; en un portátil de 120 GB libres eso es un ticket de soporte y la
conclusión del cliente de que el producto "se come el disco".

Ningún documento define quién barre los temporales, con qué antigüedad, ni cómo
se distingue un temporal legítimo de uno huérfano. Tampoco define qué pasa con
la reserva cuando el proceso se reinicia y ya no hay estado en memoria: la tabla
de reservas de [50-ARQUITECTURA](50-ARQUITECTURA.md) figura "en memoria", lo que
significa que un reinicio pierde la contabilidad y deja los bytes asignados sin
dueño declarado.

Abre **A14**: las reservas deben persistirse en el journal, no vivir solo en
memoria, y el barrido necesita una regla explícita. Mi propuesta: una reserva es
huérfana cuando el journal no muestra actividad para esa transferencia en un
plazo mayor que el `reintentar_en:` que el propio protocolo ya declara, y el
barrido reporta en el recibo del siguiente arranque, en lugar de borrar en
silencio.

## H9 — La palanca de compra no está definida

"Saber qué llegó, cuándo y de quién" solo duele cuando alguien pregunta. El
disparador real es un incidente (una entrega disputada, un archivo que se
perdió y nadie sabe de quién era) o una obligación (trazabilidad para una
auditoría o una norma).

Eso no es un detalle de marketing: define el canal. No se le vende al estudio,
se le vende a quien administra varios estudios. Y el público declarado —2 a 50
máquinas sin administrador— es justamente el que menos tolera un producto que
necesita despliegue, permisos de servicio y política de espacio.

Corrección propuesta: agregar a [00-VISION](00-VISION.md) una sección de
disparador de compra, con los dos casos (incidente y obligación) y una frase
sobre quién firma. Sin eso, el documento describe un producto correcto para un
comprador que no está identificado.

## H10 — El recibo no atribuye una decisión a una persona

[10-MODELO-NPC](10-MODELO-NPC.md) define cuatro niveles de autonomía, y el nivel
2 es "ejecuta con aprobación previa". El recibo no tiene ningún campo que
registre **quién aprobó** ni en qué nivel se ejecutó. Con eso, el nivel de
autonomía es una configuración que no deja rastro, y el recibo no puede probar
la diferencia entre "el operador aprobó" y "el agente decidió solo".

Corrección propuesta: agregar al bloque `decision` los campos `autonomia`
(nivel) y `aprobado_por`, este último opcional y obligatorio cuando el nivel es
2. Es un campo, pero es el que sostiene la venta de "cada decisión está
registrada".

## H11 — Unidades y variables inconsistentes en el gobernador

Tres detalles concretos, todos en
[30-GOBERNADOR](30-GOBERNADOR-ESPACIO.md) y su recibo:

- La fórmula define `margen` como una diferencia de **tiempos**, en segundos; el
  ejemplo de recibo trae `"margen_min": 102`, en minutos. Hay que fijar una
  unidad y usarla en los dos lugares.
- El `margen` de la fórmula se mide contra `tiempo_estimado_de_transferencia`,
  pero la condición de aceptación escrita más abajo es
  `libre_efectivo ≥ reserva + piso`. Son dos reglas distintas: una mira el
  tiempo, la otra mira el espacio. Hay que decir cuál manda y cuál es
  informativa.
- En el ejemplo numérico, `libre_efectivo` se calcula restando la oferta
  (120 − 40 = 80 GB), pero la definición de la fórmula ya descuenta las reservas
  activas. La oferta todavía no es una reserva. La misma variable tiene dos
  definiciones en el mismo documento.

Esto no es cosmético: son exactamente las ambigüedades que producen dos
implementaciones distintas del gobernador y discusiones sin fin sobre qué
significa "margen".

## H12 — El renombrado atómico exige el mismo volumen

El `PUBLISH` es un renombrado atómico y el invariante 1 de
[10-MODELO-NPC](10-MODELO-NPC.md) depende de él. `rename` es atómico solo dentro
del mismo sistema de archivos: si el temporal vive en otro volumen que el
destino, la operación es una copia y deja de ser atómica, con lo cual el
invariante "nunca un archivo a medias con nombre definitivo" deja de valer
justo en la configuración más probable (disco del sistema para el temporal,
disco de datos para la carpeta compartida).

Corrección propuesta: fijar en el documento que el archivo de preparación se
crea en el mismo volumen que el destino, y que si el espacio de ese volumen no
alcanza, la oferta se rechaza con `espacio_insuficiente` en lugar de aceptarse y
fallar al publicar.

## H13 — `hash_global` sobre longitud válida no está definido

El receptor extiende el archivo hasta el tamaño declarado para materializar la
reserva. El `hash_global` del recibo tiene que calcularse sobre la longitud
válida, no sobre el archivo extendido, y el documento no lo dice. Tampoco dice
qué pasa si el archivo publicado conserva esa longitud frente a un tercero que
lo lea con otras herramientas. Conviene una frase explícita: el hash se calcula
sobre los bytes verificados, y el archivo se trunca a la longitud válida antes
de publicar.

## H14 — El criterio de salida de 0.1 es un escenario único

El criterio es cortar el Wi-Fi a mitad de un archivo de 4 GB, reconectar y
obtener hash idéntico, diez de diez.

Está bien elegido como escenario, pero diez repeticiones del mismo escenario
informan mucho menos que una repetición de diez escenarios distintos. Para un
producto cuya promesa es la constancia, el criterio de salida debería ser una
matriz de fallas por estado del protocolo:

| Falla | Estado en que ocurre | Resultado esperado |
|---|---|---|
| Corte de enlace | `recibiendo` | reanudar desde el último bloque confirmado |
| Corte de enlace | `verificando` | repetir la verificación, no republicar |
| Muerte del proceso receptor | cualquiera | retomar desde el journal |
| Muerte del proceso emisor | cualquiera | el receptor conserva estado y espera |
| Disco lleno | `recibiendo` | abortar, conservar temporal, liberar reserva |
| Corrupción del journal | arranque | detectar, no publicar, registrar |
| Reinicio simultáneo de ambas puntas | cualquiera | retomar o fallar limpio, nunca publicar parcial |
| Doble envío del mismo archivo | `publicando` | no duplicar ni sobrescribir en silencio |

Diez de diez sigue siendo el umbral; lo que cambia es qué se repite diez veces.

## H15 — El criterio de 0.2 no dice cómo se monta

"Aceptar una descarga de 500 GB en paralelo y enviar 40 GB" exige del orden de
660 GB de disco para correrlo tal cual. Si el criterio no define cómo se monta
el escenario, no se puede correr en la máquina de nadie y deja de ser un
criterio. Basta con una frase: volumen virtual con cuota, o simulación del
muestreo del sistema de archivos con una fuente de libre sustituible.

## H16 — El límite del encadenamiento no está declarado

[40-AUDITORIA](40-AUDITORIA.md) dice que el encadenamiento detecta "borrar o
alterar uno". Es cierto para un tercero sin la clave. No es cierto para un
administrador del equipo, que puede volver a firmar la cadena entera con su
propia clave y producir una historia internamente consistente.

El documento tiene una sección ejemplar de límites del recibo; este es el que
falta. No cambia el diseño: cambia lo que se puede prometer en una reunión.

## H17 — La proyección no descuenta el piso del headroom

Hallazgo posterior, no detectado en la primera revisión. Apareció al corregir la
proyección, que en su primera versión no descontaba la reserva.

La fórmula quedó:

```
tiempo_agotado = (libre_efectivo − reserva) / tasa_ajena
```

Pero la condición de aceptación, en el mismo documento, es
`libre_efectivo ≥ reserva + piso`. La proyección resta la reserva y **no resta el
piso**: son los 2 GiB que la política declara intocables, y proyectar sobre bytes
que no se pueden usar sobrestima el margen en `piso / tasa_ajena`.

Es el mismo error de atribución que H3, un escalón más abajo, y es más
importante que el de la reserva en un aspecto: la reserva es del tamaño de la
transferencia, pero el piso es una política del producto que se aplica a toda
oferta. En el ejemplo del documento son 2,8 minutos; con un piso configurado
grande y un enlace rápido, la sobrestimación crece igual que con la reserva.

Corrección: `headroom = libre_efectivo − reserva − piso`, y si `headroom ≤ 0`,
`tiempo_agotado = 0` con rechazo, sin proyectar sobre un disco que ya está por
debajo del piso.

Dos defectos menores en el mismo cambio: las unidades del ejemplo se pasaron a
GiB/MiB mientras la tabla de umbrales y los avisos seguían en GB, y no estaba
definido el caso de un volumen más chico que el piso, que rechaza toda oferta
para siempre sin explicar la causa. Ambos corregidos en
[30-GOBERNADOR](30-GOBERNADOR-ESPACIO.md).

## Cierre

| Hallazgo | Qué se hizo | Dónde |
|---|---|---|
| H1 | código ligado al transcript de TLS, con algoritmo y vector de prueba | 20-PROTOCOLO |
| H2 | manifiesto con raíz de Merkle; verificación de cada bloque contra la raíz | 20-PROTOCOLO |
| H3 | tendencia sobre consumo ajeno, restando escrituras propias y reservas | 30-GOBERNADOR |
| H4 | recibo v2 con digest común y estado bilateral/unilateral | 40-AUDITORIA, D11 |
| H5 | huella del origen y `origen_inestable` con descarte del temporal | 40-AUDITORIA, D12 |
| H6 | reservas en disco, barrido con cuarentena y reporte | 30-GOBERNADOR, D13 |
| H7 | tabla de competidores reales y tesis reformulada | 00-VISION |
| H8 | nodo central como modo de despliegue | 00-VISION, 60-NODO-CENTRAL, D10 |
| H9 | sección de disparador de compra y quién firma | 00-VISION |
| H10 | `autonomia` y `aprobado_por` en el recibo | 40-AUDITORIA |
| H11 | se separa lo que decide de lo que informa; `margen_s` | 30-GOBERNADOR, 40-AUDITORIA |
| H12 | preparación en el volumen del destino; rechazo si no alcanza | 20-PROTOCOLO, 50-ARQUITECTURA |
| H13 | `hash_global` sobre longitud válida, con truncado y reverificación | 40-AUDITORIA |
| H14 | matriz de diez escenarios de falla en 0.1 | ROADMAP |
| H15 | cómo se monta el volumen de 500 GB | ROADMAP |
| H16 | límites del encadenamiento y de la identidad | 40-AUDITORIA |
| H17 | headroom con reserva y piso descontados; unidades en GiB/MiB; volumen chico | 30-GOBERNADOR, 40-AUDITORIA |

Los diecisiete cierres se aplicaron en ocho commits temáticos: protocolo,
gobernador, auditoría, visión, roadmap, decisiones, y los dos que agregó la
revisión del operador (headroom y vector de Merkle). H17 se cerró a propósito con
el mismo protocolo que los demás: un hallazgo se marca, no se corrige en
silencio.

## Orden de trabajo propuesto

Los hallazgos no son independientes. Este orden evita rehacer trabajo:

1. **H8 y H9 primero**, y en ese orden: definen el público y el disparador, y de
   eso depende qué se escribe en el resto de la visión.
2. **H7 después de H8**, porque la tabla de competidores depende de si el
   producto se define como transferencia gobernada o como nube privada.
3. **H2, H1 y H5 antes del hito 0.1**, porque los tres cambian el formato del
   manifiesto o del mensaje de emparejamiento, y el hito 0.1 es donde esos
   formatos quedan congelados.
4. **H4 y H10 antes del primer recibo firmado**, que también nace en 0.1.
5. **H3, H6 y H11 en el hito 0.2**, cuando el gobernador existe.
6. **H12, H13, H14, H15 y H16** son correcciones de texto y pueden entrar en
   cualquier momento, pero H14 conviene antes de empezar a medir el hito 0.1.

## Lo que esta revisión no cubre

- No evalúa código: no hay implementación en este repositorio.
- No mide rendimiento ni comportamiento en red real.
- No revisa el motor ni su suite: eso pertenece al repositorio de escritorio.
- No opina sobre precio, licencia ni forma jurídica del recibo.
- No propone nombres comerciales (A7 sigue abierta y es de marketing).

## Cómo cerrar este informe

Cada hallazgo se cierra de una de tres formas: se corrige el documento citado,
se cierra la decisión asociada en [90-DECISIONES](90-DECISIONES.md) con fecha y
motivo, o se descarta con el motivo escrito acá. Un hallazgo descartado se
marca, no se borra.
