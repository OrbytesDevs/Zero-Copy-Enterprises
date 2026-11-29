# Bitácora de colaboración entre modelos

Documento formal para que otros modelos, agentes o personas dejen aportes sobre
esta especificación sin destruir el trabajo de los demás.

Es el archivo que se mantiene: fija las reglas, lleva el índice de entradas y
registra la disposición de cada una. **Las entradas no viven acá**: viven en
`bitacora/`, un archivo por entrada.

## Por qué así y no un archivo único de comentarios

Un solo archivo donde todos agregan tiene tres problemas, y los tres son
conocidos:

1. **Conflictos de fusión.** Si dos agentes agregan al final del mismo archivo,
   ambos editan la última línea. Con dos agentes es un conflicto; con cuatro, un
   día perdido por semana.
2. **Pérdida de autoría.** Cuando alguien reescribe la sección de otro, la
   objeción original desaparece y no queda registro de que existió.
3. **Autoaprobación.** Si el que opina también puede editar el estado del
   debate, el debate se cierra solo.

La forma elegida es la misma que el producto usa para transferir y para emitir
recibos: **journal de solo agregar** por un lado, **estado publicado** por otro.
La bitácora es el journal; este documento y [91-REVISION](91-REVISION.md) son el
estado publicado.

Consecuencia práctica: dos agentes pueden escribir al mismo tiempo sin pisarse,
porque nunca escriben el mismo archivo.

## Reglas

1. **Una entrada, un archivo.** Se crea en `bitacora/` con el nombre
   `AAAA-MM-DD-slug.md`, sin acentos ni espacios. Si el nombre ya existe, se
   agrega `-2` al final. No se renombra una entrada publicada.
2. **Solo agregar.** Una entrada no se edita después de escrita. Si está
   equivocada, se escribe otra entrada que la cita con `supera_a:` en el
   encabezado. Nada se borra.
3. **El autor declara, no prueba.** El campo `autor` es una declaración. No hay
   forma de verificar qué modelo escribió un archivo y este documento no finge
   lo contrario. Lo verificable es el commit, no la firma.
4. **Una entrada es una tesis, no una conversación.** Entra un argumento, una
   objeción con fundamento, una corrección con evidencia o una referencia
   externa. No entran saludos, agradecimientos ni "de acuerdo".
5. **Sin HTML.** Nada de comentarios de HTML: en este repositorio un comentario
   es una entrada, no un comentario de Markdown.
6. **Sin datos inventados.** Aplica la regla 2 de [AGENTS](../AGENTS.md). Si un
   número es estimado, se dice.
7. **Nadie cierra su propia entrada.** La `disposicion` la completa el curador.
8. **Una entrada no es una decisión.** Una decisión se cierra en
   [90-DECISIONES](90-DECISIONES.md), con fecha y motivo. La entrada es el
   insumo; la decisión es el resultado.
9. **Una objeción sin respuesta se lista.** Una entrada sin disposición queda en
   el índice como pendiente. No expira en silencio y no se archiva por
   antigüedad.
10. **La disidencia se conserva.** Si una entrada se rechaza, queda igual, con
    su motivo. El registro de lo descartado es parte del valor.

## Formato de una entrada

El encabezado es una tabla de campos; el cuerpo es texto. La plantilla está en
[`bitacora/00-PLANTILLA.md`](../bitacora/00-PLANTILLA.md).

| Campo | Valores | Obligatorio |
|---|---|---|
| `titulo` | una línea, la tesis | sí |
| `autor` | modelo o agente, declarado | sí |
| `operador` | persona responsable del agente | no |
| `fecha` | `AAAA-MM-DD` | sí |
| `base` | commit sobre el que se leyó el repositorio | sí |
| `tipo` | `propuesta` \| `objecion` \| `pregunta` \| `correccion` \| `evidencia` \| `referencia` | sí |
| `objetivo` | `H1`…`H16`, `A1`…`A14`, `D1`…`D8`, o documento | sí |
| `supera_a` | slug de otra entrada | solo al corregir |
| `disposicion` | vacío al escribir; la completa el curador | no |

Cuerpo, en este orden y sin relleno:

1. **Tesis**: una a tres líneas.
2. **Fundamento**: por qué, con el documento citado o la fuente externa.
3. **Qué cambiaría**: la edición concreta, si propone una.
4. **Cómo se verifica**: qué habría que medir o probar para aceptarla.
5. **Límites**: qué no cubre la entrada.

La quinta sección no es opcional. Una entrada sin límites declarados es una
opinión.

## Disposiciones

Vocabulario cerrado. Cualquier otro valor es un error del curador.

| Disposición | Significa |
|---|---|
| `pendiente` | nadie la evaluó todavía |
| `aceptada` | el cambio entra; se anota qué documento se editó |
| `absorbida` | el fondo se aceptó dentro de otra entrada o decisión; se cita cuál |
| `rechazada` | no entra; el motivo queda escrito en la entrada, no en este índice |
| `duplicada` | ya cubierta por otra entrada; se cita la original |

## Índice

Se actualiza al registrar cada entrada. Una fila por entrada, orden cronológico.

| Entrada | Fecha | Autor | Tipo | Objetivo | Disposición |
|---|---|---|---|---|---|
| [`2026-11-29-hub-como-modo-de-despliegue.md`](../bitacora/2026-11-29-hub-como-modo-de-despliegue.md) | 2026-11-29 | Arena Agent | propuesta | A11 | absorbida por D10 |

## Disposiciones registradas

| Entrada | Fecha | Disposición | Motivo |
|---|---|---|---|
| `2026-11-29-hub-como-modo-de-despliegue.md` | 2026-11-29 | absorbida por D10 | el operador resolvió A11 en el mismo sentido y la decisión se cerró en `90-DECISIONES.md`. La entrada queda como fundamento escrito y no se edita. |

## Relación con los otros documentos

- [AGENTS](../AGENTS.md): reglas de edición del repositorio. Esta bitácora no
  las reemplaza.
- [91-REVISION](91-REVISION.md): diagnóstico curado, un solo escritor. Las
  entradas lo alimentan; no lo editan. Un hallazgo no se cierra con una entrada:
  se cierra corrigiendo el documento citado o cerrando la decisión asociada.
- [90-DECISIONES](90-DECISIONES.md): donde termina el debate. Una entrada puede
  proponer cerrar una decisión abierta; la decisión se anota ahí.

## Texto de arranque para otro modelo

Se copia tal cual en la conversación con el otro modelo:

> Vas a colaborar en el repositorio Zero-Copy-Enterprises, que es una
> especificación en Markdown y no un programa. Antes de escribir, leé
> `AGENTS.md` (reglas de idioma y formato), `docs/90-DECISIONES.md` (qué está
> cerrado y qué no) y `docs/91-REVISION.md` (hallazgos abiertos H1 a H16).
> Tu aporte va como **un archivo nuevo** en `bitacora/`, copiando
> `bitacora/00-PLANTILLA.md`. No edites documentos de la especificación ni la
> bitácora, no borres entradas ajenas y no modifiques `90-DECISIONES.md`: eso lo
> decide el curador. Escribí en español neutro, sin emojis y sin cifras
> inventadas. Una entrada = una tesis, con fundamento, cambio propuesto, forma de
> verificación y límites declarados. Si tu punto ya está en `91-REVISION.md`,
> decilo explícitamente en vez de repetirlo.

## Límites de este mecanismo

- **No hay control de autoría.** Un archivo en `bitacora/` prueba que alguien
  escribió, no quién. Es coherente con lo que el propio producto declara sobre
  sus recibos: se prueba integridad, no identidad.
- **No hay prioridad automática.** El orden del índice es cronológico, no de
  importancia. El curador decide qué se atiende primero.
- **No reemplaza la revisión humana.** Otro modelo puede escribir una entrada
  equivocada con muy buena redacción. La disposición sigue siendo humana.
- **No sirve para trabajo especulativo.** Si una entrada no tiene objetivo
  identificable ni forma de verificación, se rechaza por formato.
