# Decisiones y preguntas abiertas

Registro corto de decisiones. Cada una con estado y motivo. Cuando se cierra,
se anota la fecha y no se vuelve a discutir sin causa nueva.

## Cerradas

| # | Decisión | Motivo |
|---|---|---|
| D1 | El producto vive en `enterprise/`, separado del escritorio | evita que dos productos se pisen |
| D2 | La red es LAN, sin nube ni relay externo | alcance acotado, sin costo de infraestructura |
| D3 | Transporte TCP + TLS 1.3, un puerto | estándar, auditable, sin inventar protocolo |
| D4 | Descubrimiento mDNS **y** código de 6 dígitos | el multicast falla en redes corporativas |
| D5 | La carpeta compartida la escribe solo el NPC (L2) | garantiza que nada entra sin auditoría |
| D6 | Verificación obligatoria en la primera versión | es el diferencial; no es opción de lujo |
| D7 | Topología de hub designado, no malla distribuida | un pool sobre laptops falla el primer viernes |
| D8 | Un solo hub por red, elegido en la instalación | dos hubs producen conflicto de identidad |
| D9 | **A9** El rol de hub se elige en la instalación, no se autodetecta. 2026-11-29 | la autodetección produce dos hubs y nadie sabe cuál manda |
| D10 | **A11** El nodo central es un modo de despliegue, no un pilar del producto. 2026-11-29 | dos equipos no necesitan hub; exigirlo mata el despliegue más chico y el más probable, y contradecía a `00-VISION` |
| D11 | **A12** Recibo bilateral por digest común firmado por ambas puntas, con acuse cruzado; `bilateral` solo con las dos firmas. 2026-11-29 | la firma única no deja recibo cuando la red corta en el último segundo; el acuse cruzado sin estado no distingue "cerrado por ambas" de "cada uno firmó lo suyo" |
| D12 | **A13** Consistencia del origen por huella al ofertar, al reanudar y antes de publicar; si cambia, `origen_inestable` y se descarta el temporal. 2026-11-29 | el temporal solo valdría si fuera demostrablemente un prefijo del origen nuevo; guardar dos versiones mezcladas invita a reanudar sobre contenido inválido |
| D13 | **A14** La tabla de reservas vive en el directorio de preparación del volumen de destino; la memoria es caché reconstruible; barrido al arrancar con cuarentena y reporte. 2026-11-29 | una tabla en memoria se pierde en el reinicio y deja disco ocupado que nadie explica |
| D14 | **A1** Cuando la transferencia no entra: si el espacio alcanza pero el tiempo no da margen, se **dosifica**; si no entra ahora pero su tendencia hace que entre, se **encola** con `reintentar_en`; si no entra y no hay tendencia, se **rechaza** con `espacio_insuficiente`. Nunca se rechaza por tiempo una transferencia que entra por espacio. 2026-11-29 | es lo que `30-GOBERNADOR` ya establece desde el borrador, y A12 lo confirmo al separar lo que decide de lo que informa: el espacio decide, el tiempo elige entre dosificar y encolar |
| D15 | **A2** La carpeta administrada es exclusiva del NPC (L2): solo él escribe. Todo destino es administrado u ordinario, y el NPC no recibe en una carpeta ordinaria. L3 solo para auditar escrituras de terceros dentro de la carpeta administrada, y se cobra aparte. 2026-11-29 | garantiza que todo lo que entró pasó por el núcleo sin exigir un driver, y le deja al usuario una salida simple: una carpeta normal fuera de la administración. La ACL impide escribir, no leer ni borrar: eso queda en los límites del recibo |
| D16 | **A4** El NPC corre como **servicio** con cuenta de servicio dedicada (no LocalSystem), y el modo portátil existe con garantía menor y declarada. La lectura de orígenes se hace suplantando al usuario que inicia la transferencia, nunca al administrador, y **solo sobre la selección explícita que ese usuario marcó**: un `OFFER` que nombre rutas fuera de la selección se rechaza con `fuera_de_seleccion`. 2026-11-29 | sin privilegios no se puede imponer una ACL, y un proceso de usuario muere al cerrar sesión: el criterio de 0.3 exige recibir y emitir recibo sin operador presente. La cuenta dedicada evita dar a la administración de archivos el poder de LocalSystem. La suplantación del administrador queda prohibida: convertiría cualquier transferencia aceptada en una lectura con privilegios de administrador que ningún registro distingue de una legítima |
| D17 | **A3** Firma **ed25519** por equipo, generada en la instalación y guardada en DPAPI de ámbito de máquina. Identidad = clave pública; confianza por TOFU con la huella del emparejamiento; sin CA y sin certificado comprado. 2026-11-29 | verifica sin infraestructura y sin costo por equipo, y la confianza la establece el mismo acto que el producto ya exige (comparar el código). El certificado por equipo solo aporta revocación centralizada, que es una conversación de 0.6: mientras tanto, revocar es quitar la clave del almacén |

## Abiertas

| # | Pregunta | Impacto | Responsable |
|---|---|---|---|
| A5 | ¿Un solo NPC por equipo o uno por volumen? | complejidad de reservas | arquitectura |
| A6 | ¿Tamaño de bloque fijo (1 MiB) o adaptativo por enlace? | rendimiento vs simplicidad | técnico |
| A7 | ¿Nombre comercial? "ZeroCopy Enterprises" es interno | marketing | producto |
| A8 | ¿Se cobra por equipo, por sitio o por transferencia? | modelo de negocio | comercial |
| A10 | ¿Catálogo SQLite en el hub o consulta en vivo? | rendimiento vs frescura | arquitectura |
| A15 | ¿La reconciliación de la carpeta administrada contra los recibos entra en la v1 o en 0.3? | el recibo pasa de prueba de entrega a prueba de tenencia | producto |

## Notas de cierre

- **2026-11-29, A3** se cierra después de A4 porque la custodia depende de la
  cuenta que ejecuta el servicio: DPAPI de ámbito de máquina si es el servicio, del
  usuario si es el modo portátil. Queda una consecuencia declarada y no resuelta:
  como la clave vive en el equipo y puede usarla el servicio, **cualquier proceso
  que se ejecute como la cuenta del servicio puede firmar en su nombre**. El
  recibo prueba posesión de la clave, no inocencia del proceso. Va en los límites
  de [40-AUDITORIA](40-AUDITORIA.md).
- **2026-11-29, A3** descarta el certificado por equipo para la primera versión.
  Si un cliente exige revocación centralizada, la forma correcta no es un
  certificado comprado por equipo sino una CA interna del cliente, que es
  infraestructura suya y no nuestra.

- **2026-11-29, A4** se cierra después de A2 y no antes: la respuesta depende de
  ella. Como L2 exige administrar una ACL, el modo que la sostiene es el
  servicio; el portátil se conserva pero declara su garantía menor en el recibo
  (`decision.administracion`). Queda acoplado con A3: la custodia de la clave de
  firma es una consecuencia de qué cuenta ejecuta el servicio.
- **2026-11-29, A4 (enmienda)** la suplantación queda acotada a la **selección
  explícita** del usuario local. Suplantar no es autorizar: el par remoto elige
  qué pide en el `OFFER`, y leer con la identidad del usuario cualquier ruta que
  el par nombre equivale a un lector de archivos a pedido. Un `OFFER` fuera de la
  selección se rechaza con `fuera_de_seleccion`. Sin selección, el servicio no
  suplanta y falla cerrado.
- **2026-11-29, A2** se cierra con la regla de dos clases de carpeta. La ACL de
  L2 impide la escritura, no la lectura ni el borrado: el producto prueba que lo
  que está ahí llegó íntegro, no que esté protegido de un administrador. Se dejan
  documentadas las dos consecuencias operativas, porque son las que generan
  tickets: un respaldo o una sincronización que escriba en la carpeta
  administrada va a fallar, y la solución es declararla ordinaria o cambiarle el
  destino.

- **2026-11-29, A1** no estaba abierta: estaba sin formalizar. La tabla de
  acciones de [30-GOBERNADOR](30-GOBERNADOR-ESPACIO.md) respondía la pregunta
  desde el borrador original y D11 le dio la regla de precedencia (el espacio
  decide, el tiempo informa). Se cierra con lo que ya estaba escrito, sin agregar
  comportamiento nuevo, y se deja la consecuencia explícita: una transferencia
  que entra por espacio nunca se rechaza por margen de tiempo; en el peor caso
  se dosifica.

- **2026-11-29, A9** se cierra junto con A11: la respuesta de A11 vuelve
  irrelevante la autodetección y conviene no dejar dos registros de lo mismo.
- **2026-11-29, A12** cierra el hallazgo H4 de
  [91-REVISION](91-REVISION.md). El recibo pasa a versión 2. La forma elegida es
  la tercera opción evaluada: acuse cruzado **y** firma de las dos partes, con el
  estado declarado en el recibo.
- **2026-11-29, A13** cierra el hallazgo H5. El snapshot (VSS) queda descartado
  para la primera versión y anotado como refinamiento posterior, junto con el
  caso del origen que solo creció.
- **2026-11-29, A14** cierra el hallazgo H6. Las dos mitades de la pregunta se
  cerraron juntas, porque un barrido al arrancar no tiene qué leer si la tabla
  vive en memoria.

## Principios para cerrar una decisión

1. Si hay que elegir entre predecible y óptimo, **predecible**.
2. Si la decisión no se puede explicar en el recibo, **no se toma**.
3. Si rompe el producto de escritorio, **no entra**.
