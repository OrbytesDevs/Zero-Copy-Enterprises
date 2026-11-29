# Arquitectura y niveles de intervención

## Componentes

```
┌────────────────────────── Equipo A ──────────────────────────┐
│  Aplicación / bandeja                                          │
│        │                                                       │
│  ┌─────▼──────────┐   ┌──────────────┐   ┌────────────────┐   │
│  │  NPC (agente)  │──▶│ Gobernador   │──▶│ Reservas       │   │
│  │  oferta/recibo │   │ de espacio   │   │ (en disco)     │   │
│  └─────┬──────────┘   └──────────────┘   └────────────────┘   │
│        │                                                       │
│  ┌─────▼──────────┐   ┌──────────────┐   ┌────────────────┐   │
│  │  Transporte    │◀─▶│ Verificador  │──▶│ Publicador     │   │
│  │  TLS 1.3 / TCP │   │ SHA-256      │   │ rename atómico │   │
│  └────────────────┘   └──────────────┘   └────────────────┘   │
│                                                        │       │
│  ┌─────────────────────────────────────────────────────▼────┐  │
│  │  Motor ZeroCopy (IOCP, reanudación, journal, hashes)      │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
```

El **motor** no sabe de red ni de políticas: recibe trabajos con opciones y
devuelve resultados. El **NPC** no mueve bytes: decide, encola y registra.

Las reservas viven en el directorio de preparación del volumen de destino, no en
memoria. La caché en memoria es una copia de consulta, reconstruible al arrancar
recorriendo el directorio: si el proceso muere, la contabilidad no se pierde y el
barrido tiene qué leer. Las reglas están en
[30-GOBERNADOR](30-GOBERNADOR-ESPACIO.md).

## Flujo de una recepción

1. `HELLO` → emparejamiento con código.
2. `OFFER` → el gobernador evalúa y **reserva**.
3. `ACCEPT` → se crea el archivo de preparación **en el volumen del destino**, con el tamaño declarado.
4. `STREAM` → el motor escribe en el temporal, con reanudación.
5. `VERIFY` → hash por archivo y global.
6. `PUBLISH` → renombrado atómico a la carpeta compartida.
7. `RECEIPT` → se firma y se guarda en las dos puntas.

## Niveles de intervención

| Nivel | Qué garantiza | Qué cuesta | Riesgo |
|---|---|---|---|
| **L1 Proceso** | todo lo que entra por el NPC pasa por él | software normal | bajo |
| **L2 Servicio + ACL** | la carpeta compartida solo la escribe el NPC | instalador, cuenta de servicio | bajo |
| **L3 Filtro de kernel** | intercepta escrituras de cualquier programa | firma EV, atestación, driver | alto: un fallo no cuelga la app, cuelga la máquina |

Decisión inicial: **L2**. L3 solo si un cliente exige auditar escrituras hechas
por fuera del NPC sobre la carpeta administrada.

## La carpeta compartida: administrada u ordinaria

Todo destino es una de dos cosas, y la elección se hace al declararlo, no al
recibir.

| Clase | Quién escribe | Qué garantiza | Qué cuesta |
|---|---|---|---|
| **Administrada** | solo el NPC (ACL de L2) | todo lo que entró pasó por el núcleo: reserva, verificación, recibo | el usuario no puede arrastrar archivos a mano |
| **Ordinaria** | cualquiera | nada; es una carpeta normal | el NPC no la usa como destino de recepción |

La regla es una sola y no tiene excepciones: **el NPC no recibe en una carpeta
ordinaria**. Si el usuario quiere guardar algo a mano al lado de lo recibido,
crea una carpeta ordinaria dentro de la administrada; eso funciona, pero lo que
escriba ahí no tiene recibo, y el producto no finge que lo tenga.

### Qué hace la ACL y qué no

La ACL de L2 impide la escritura, no la lectura ni el borrado. Quien tenga
permiso en el equipo puede leer lo recibido y puede borrarlo. Eso es coherente
con lo que el producto promete: prueba que lo que está ahí llegó íntegro, no que
esté protegido de un administrador. El recibo lo dice en sus propios límites
([40-AUDITORIA](40-AUDITORIA.md)).

La ACL se documenta como configuración conocida, con sus dos consecuencias: un
respaldo de terceros que escriba en la carpeta va a fallar mientras el NPC la
administre, y una herramienta de sincronización que la tenga como destino también.
La solución en los dos casos es la misma y es del usuario: declarar esa carpeta
como ordinaria, o cambiar el destino del respaldo.

### El caso que decide L3

Un cliente que exige auditar escrituras de terceros **dentro** de la carpeta
administrada necesita L3, porque por definición hay un proceso escribiendo que no
es el NPC. Ese requisito no se resuelve con más política: se resuelve con un
driver, se cobra aparte y se declara con su riesgo —un fallo ahí no cuelga la
aplicación, cuelga la máquina.

Un filtro de kernel puede ver la escritura, pero **no ve quién la pidió**. Para
distinguir una escritura legítima de un proceso que pasó por el núcleo de una
hecha a mano, el driver tiene que recibir del agente la identidad del usuario y el
identificador de la transferencia en curso, y etiquetar cada escritura con eso.
Sin esa etiqueta, L3 solo puede decir "alguien escribió", que es exactamente lo
que no sirve para auditar.

## Reconciliación: de prueba de entrega a prueba de tenencia

El recibo prueba que lo transferido llegó íntegro. No prueba que siga estando: la
ACL impide escribir y no borrar, así que un usuario puede borrar lo recibido y no
queda registro en ninguna parte. Un auditor que pregunta después de la entrega no
pregunta "¿llegó?", pregunta "¿está?".

La **reconciliación** es un barrido, manual o programado, que compara la carpeta
administrada contra los recibos de ese equipo y reporta:

```
faltan 3 archivos del recibo 4f2a…: a.bin (borrado), b.bin (reemplazado), c.bin
```

Reglas, para que sea verificable y no una alarma más:

- **Compara tamaño y hash**, no fecha: una fecha cambia por copia, un hash no.
- **Distingue tres estados**: presente e íntegro, ausente, alterado. "Alterado" con
  el mismo nombre es el caso que más importa, porque un reemplazo silencioso es
  peor que un borrado.
- **No repara y no borra nada.** Solo informa al operador. Un producto que se
  audita a sí mismo no es auditable.
- **Respeta la retención**: si el recibo ya no existe por política de retención,
  no hay nada que reconciliar, y el barrido no inventa una falta.
- **Registra el resultado en el recibo** como incidencia nueva, no modificando el
  original: el recibo de entrega no cambia; se le agrega la evidencia de lo que se
  encontró después.

La frecuencia no decide nada: un barrido que corre cada noche sobre una carpeta de
200 GB con millones de archivos es una lectura completa que compite con el
trabajo real. Por eso el modo por defecto compara **existencia y tamaño** (barato)
y el barrido completo con hash se pide explícitamente o se programa fuera del
horario. Decir esto ahora evita prometer una función que ahoga la red de la
oficina.

## Dónde corre el NPC

La garantía de L2 no la puede sostener un proceso de usuario: para que la ACL
impida escribir hay que ser administrador, y un proceso que corre con la sesión
de la persona muere cuando esa persona cierra sesión. Eso decide el despliegue.

| Modo | Quién lo instala | Qué garantiza | Qué no puede hacer |
|---|---|---|---|
| **Servicio** | administrador | L2 completo: carpeta administrada exclusiva, recibe sin sesión abierta, recibo persistente | nada del producto; es el modo recomendado |
| **Portátil** | el propio usuario, sin admin | integridad y recibo de lo que él recibe y envía | administrar una carpeta: no puede imponer una ACL que él mismo no puede saltarse |

### El servicio

Corre como cuenta de servicio dedicada, **no como LocalSystem**. La diferencia
importa: LocalSystem es administrador pleno del equipo, y un servicio que
administra archivos no necesita ese poder. La cuenta necesita tres permisos y
ninguno más:

1. escribir en las carpetas administradas (dueño de la ACL);
2. leer los orígenes que el usuario le indique, con la identidad del usuario que
   inicia la transferencia, no con la suya;
3. abrir el puerto y usar el almacén de claves.

El punto 2 es el que se olvida. Un servicio que lee con su propia identidad
convierte cualquier archivo que el usuario pueda leer en un archivo que el
servicio puede leer, y la política de acceso del sistema de archivos deja de
aplicarse sin que nadie lo note. La lectura de origen se hace suplantando al
usuario que pidió la transferencia, y eso es parte del diseño, no un detalle de
implementación.

La suplantación tiene un coste que conviene decir antes de que lo diga un
auditor: **suponer que el usuario leyó todo lo que el servicio transmitió es
falso**. La transferencia se inicia desde la interfaz de ese usuario, pero el
archivo que se envía lo elige un par remoto en el `OFFER`, y el emisor no puede
saber si el usuario de origen conocía esos nombres. Sin una regla, la
suplantación es una vía de lectura de archivos que el usuario no eligió,
disparada desde otra máquina.

La regla que lo cierra no es "suplantar con cuidado": es que **la suplantación
solo alcanza a lo que el usuario local eligió explícitamente**.

- El emisor mantiene una **selección**: la lista de rutas que el usuario local
  marcó para enviar. Es el único conjunto que el servicio puede leer con la
  identidad de ese usuario.
- Un `OFFER` que nombre cualquier ruta fuera de la selección se rechaza con
  `fuera_de_seleccion`, y el intento queda en el recibo. No se "completa" el
  pedido ni se pide ampliar la selección al usuario en medio de la transferencia.
- La interfaz muestra la lista completa antes de aceptar un `OFFER` entrante y
  antes de iniciar el envío. Lo que el usuario no vio, no se envió.
- Sin selección explícita, el servicio **no suplanta**: usa su propia identidad y
  falla si no tiene acceso. Falla cerrado, no escala.

Y una prohibición que va aparte, porque es de otro orden: **la suplantación es
del usuario que inicia, nunca del administrador**. Por eso el servidor de
despliegue no aplica: un servicio que suplanta al administrador de cada equipo
convierte cualquier transferencia aceptada en una lectura con privilegios de
administrador, y ningún registro la distingue de una legítima.

Consecuencias de correr como servicio, todas conocidas y ninguna sorpresa:

- **No hay interfaz en el servicio.** La bandeja y la ventana son un proceso de
  usuario distinto que habla con el servicio por un named pipe con ACL limitada
  al grupo de usuarios interactivos. Ese pipe es superficie de ataque: todo
  mensaje se valida igual que si viniera de la red, porque un proceso de usuario
  no es más confiable que un par remoto.
- **El servicio no ve unidades mapeadas ni credenciales de sesión.** Un destino
  UNC se resuelve con la identidad del servicio o con credenciales configuradas;
  las letras de unidad del usuario no existen para él. Se documenta como
  limitación, no se intenta adivinar.
- **Las claves de firma viven en el servicio** (DPAPI con ámbito de máquina, o
  del certificado de la cuenta de servicio). Esto acopla A4 con A3: la custodia
  de la clave depende de qué cuenta la tiene.
- **El servicio arranca antes del inicio de sesión y sobrevive al cierre.** Es lo
  que permite cumplir el criterio de 0.3 —recibir y emitir el recibo sin que el
  operador esté presente— y por eso el modo portátil no es un reemplazo.

### El modo portátil y lo que hay que decir

Sin permisos de administrador no se puede administrar una carpeta. El modo
portátil sigue siendo útil —envía, recibe en una carpeta del perfil del usuario,
verifica y emite recibo— pero su garantía es menor: **el mismo usuario que la
recibe puede escribir en ella a mano**, porque la ACL no puede negarle el acceso
a quien es dueño del volumen de su perfil.

Eso no invalida la verificación: el recibo sigue probando que lo transferido
llegó íntegro. Lo que no prueba es exclusividad. Y para no fingir, el recibo lo
declara: el campo `administracion` del bloque `decision` vale `servicio` o
`usuario`, y un recibo con `usuario` no puede presentarse como evidencia de que
nadie más escribió ahí.

## Qué se reutiliza del motor actual

| Pieza | ¿Sirve tal cual? |
|---|---|
| IOCP y pipeline de E/S | sí |
| Reanudación por offsets | sí, adaptando el sink a red |
| Journal por trabajo | sí, como base del estado de transferencia |
| SHA-256 y verificación | sí |
| Bitácora por trabajo | sí, como fuente del recibo |
| Publicación temp + rename | sí, es la base de `PUBLISH` |

Lo que hay que agregar: transporte, emparejamiento, gobernador, reservas y
firma de recibos.

## Separación de productos

El árbol `enterprise/` no modifica el producto de escritorio. Si una necesidad
de este producto obliga a cambiar el motor, el cambio entra por la puerta común,
se prueba con la suite de la raíz y recién después se usa acá.
