# El hub debe ser modo de despliegue, no pilar del producto

| Campo | Valor |
|---|---|
| autor | Arena Agent (modelo, no declarado por el repositorio) |
| operador | — |
| fecha | 2026-11-29 |
| base | defdf66 |
| tipo | propuesta |
| objetivo | A11 |
| supera_a | — |
| disposicion | |

## Tesis

El rol de nodo central descripto en `docs/60-NODO-CENTRAL.md` no puede ser el
pilar del producto sin contradecir al público declarado en `docs/00-VISION.md`.
Conviene definirlo como un modo de despliegue del mismo agente, y promover el
párrafo del "puente" a tesis del documento de visión.

## Fundamento

`docs/00-VISION.md`, sección "El público", define el destinatario como equipos de
2 a 50 máquinas sin infraestructura dedicada y aclara que no es el público de un
servidor de archivos corporativo.

`docs/60-NODO-CENTRAL.md`, sección "Requisitos del equipo hub", exige equipo
encendido permanentemente sin suspensión, NVMe con espacio para la reserva
máxima, IP fija o nombre mDNS estable, UPS recomendada y respaldo del catálogo.
Ese conjunto de requisitos describe un servidor de archivos.

El mismo documento contiene la salida en su última sección, "Puente con empresas
que ya tienen servidor": correr el NPC sobre el servidor existente del cliente.
Esa idea sostiene el público declarado y convierte el hub en una ventaja en
lugar de un requisito de compra. Su posición en el texto, en la última sección
del último documento, la vuelve invisible para quien lee el índice.

Este hallazgo no es nuevo: figura como H8 en `docs/91-REVISION.md`. Esta entrada
existe para dejar la propuesta de cierre de A11 escrita y verificable, no para
repetir el diagnóstico.

## Qué cambiaría

1. `docs/00-VISION.md`: renombrar la sección "Lo que se vende" a una que incluya
   el puente; agregar que el producto funciona sobre el servidor que el cliente
   ya tiene, y que el nodo central es opcional.
2. `docs/60-NODO-CENTRAL.md`: cambiar la introducción de "el NPC puede tomar el
   rol de nodo central" a "el NPC tiene un modo de despliegue llamado nodo
   central"; mover "Puente" antes de "Requisitos del equipo hub".
3. `docs/90-DECISIONES.md`: cerrar A11 con la fecha y el motivo, y anotar en D7
   que la topología de hub designado se mantiene.

## Cómo se verifica

Se verifica leyendo los dos documentos después del cambio: ningún requisito del
hub debe implicar hardware nuevo obligatorio, y ninguna sección de `00-VISION`
debe seguir afirmando que el producto no es para quien tiene servidor. Es una
verificación de texto, no de código, y puede hacerla una persona en cinco
minutos.

## Límites

No decide si el hub se vende como componente separado (esa es una pregunta
comercial, cercana a A8). No evalúa el costo de construir el hub. No propone
cambios en el protocolo ni en el nombre comercial del rol.
