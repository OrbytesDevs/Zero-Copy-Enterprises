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

## Abiertas

| # | Pregunta | Impacto | Responsable |
|---|---|---|---|
| A1 | ¿Qué pasa cuando la transferencia no entra: rechazar, encolar o dosificar? | define el comportamiento visible | producto |
| A2 | ¿La carpeta compartida es exclusiva del NPC o se permite escribir a mano? | decide L2 vs L3 | producto |
| A3 | ¿Firma de recibos: ed25519 local o certificado por equipo? | costo de gestión de claves | seguridad |
| A4 | ¿El NPC corre como servicio (SYSTEM) o como aplicación de usuario? | despliegue y permisos | arquitectura |
| A5 | ¿Un solo NPC por equipo o uno por volumen? | complejidad de reservas | arquitectura |
| A6 | ¿Tamaño de bloque fijo (1 MiB) o adaptativo por enlace? | rendimiento vs simplicidad | técnico |
| A7 | ¿Nombre comercial? "ZeroCopy Enterprises" es interno | marketing | producto |
| A8 | ¿Se cobra por equipo, por sitio o por transferencia? | modelo de negocio | comercial |
| A9 | ¿El rol de hub se elige en la instalación o se autodetecta? | evita dos hubs | producto |
| A10 | ¿Catálogo SQLite en el hub o consulta en vivo? | rendimiento vs frescura | arquitectura |
| A11 | ¿El hub es pilar del producto o modo de despliegue? | define el público y contradice o no a `00-VISION` | producto |
| A12 | ¿Recibo bilateral por acuse cruzado del digest o por firma única de las dos partes? | qué prueba el recibo | seguridad |
| A13 | ¿Consistencia del origen por snapshot o por comprobación al publicar? | agrega estado al resultado | producto |
| A14 | ¿Con qué regla se barren las reservas huérfanas y dónde vive la tabla de reservas? | evita que el producto se coma el disco | arquitectura |

## Principios para cerrar una decisión

1. Si hay que elegir entre predecible y óptimo, **predecible**.
2. Si la decisión no se puede explicar en el recibo, **no se toma**.
3. Si rompe el producto de escritorio, **no entra**.
