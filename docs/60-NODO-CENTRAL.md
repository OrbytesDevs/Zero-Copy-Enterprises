# Nodo central: modo de despliegue

## La idea

El NPC tiene un **modo de despliegue** llamado nodo central. Se elige en la
instalación y no es obligatorio: sin él, el producto funciona igual entre pares.
Con él, el equipo elegido pasa a ser el almacenamiento y el coordinador de la
red, y el resto de las máquinas lo ven como "la nube de la oficina": un lugar
donde dejar y pedir archivos, con catálogo, permisos y recibo.

No hay servidor nuestro en el medio. La nube **es** una de las máquinas.

## Topología

```
                 ┌──────────────────────┐
                 │  Nodo central (hub)  │
                 │  NVMe · NPC en modo  │
                 │  hub · catálogo      │
                 └───────┬──────────────┘
          ┌──────────────┼──────────────┐
          │              │              │
     ┌────▼────┐    ┌────▼────┐    ┌────▼────┐
     │ Equipo  │    │ Equipo  │    │ Equipo  │
     │ cliente │    │ cliente │    │ cliente │
     └─────────┘    └─────────┘    └─────────┘
```

Opcional: un **nodo espejo** con una copia del catálogo y del contenido crítico.

## Roles

| Rol | Qué hace | Qué necesita |
|---|---|---|
| **Hub** | catálogo, cuentas, cuotas, almacenamiento, recibos | un equipo encendido, NVMe, IP fija o nombre mDNS |
| **Cliente** | envía, recibe, consulta el catálogo | el NPC instalado |
| **Espejo** (opcional) | réplica del catálogo y de las carpetas marcadas | segundo equipo con espacio |

Un cliente puede funcionar sin hub para envíos directos entre pares; el hub
aporta catálogo, cuentas y retención de recibos.

## Qué aporta el hub

1. **Catálogo**: qué archivos hay, en qué nodo, con qué tamaño y hash.
2. **Identidad**: cuentas y tokens por equipo; quién puede leer qué carpeta.
3. **Cuotas**: cuánto puede ocupar cada usuario o cada carpeta.
4. **Recibos**: se guardan centralizados y se replican en cada punta.
5. **Política**: ventanas de transferencia, piso de espacio, tamaño máximo.

## Requisitos del equipo que hace de hub

| Requisito | Valor | Motivo |
|---|---|---|
| Disco | NVMe, con espacio libre para la reserva máxima | el gobernador necesita materializar reservas |
| Encendido | permanente, sin suspensión | si el hub se duerme, la nube no existe |
| Red | IP fija o nombre mDNS estable | los clientes tienen que encontrarlo |
| Alimentación | UPS recomendada | un corte a mitad de transferencia deja reservas abiertas |
| Sistema | Windows 10/11 Pro o Server | servicio, cuentas, permisos |

## Modos de falla

| Falla | Efecto | Mitigación |
|---|---|---|
| Hub apagado | no hay catálogo; los envíos directos siguen funcionando | cola local, reintento, aviso |
| Hub sin espacio | rechaza nuevas ofertas | gobernador + aviso al administrador |
| Red aislada (AP con aislamiento) | los clientes no se ven | código manual; si tampoco, no hay producto en esa red |
| Hub reinstalado | se pierden cuentas y catálogo | backup del catálogo y de los recibos |
| Dos hubs en la misma red | conflicto de identidad | el instalador exige un hub por red; el cliente no acepta dos |

## Lo que esto es y lo que no es

**Es** una nube privada local: almacenamiento y coordinación en la propia red,
sin internet, sin cuentas externas, sin costo mensual.

**No es**:

- un pool distribuido con erasure coding (eso es Ceph y requiere otro diseño);
- alta disponibilidad: el hub es un punto único de falla, y se asume;
- un reemplazo de servidor de archivos para cargas pesadas;
- accesible desde fuera de la LAN.

## Cuándo se activa el modo nodo central

El modo nodo central **no es la puerta de entrada**. Se activa por decisión
explícita en la instalación, y solo cuando ya existe un equipo que cumple el
papel: no se pide comprar hardware para empezar.

Tres situaciones lo justifican:

1. **El cliente ya tiene servidor.** Un Windows Server, un NAS o la máquina del
   estudio que nunca se apaga. El agente corre ahí en modo hub y usa el
   almacenamiento existente. Es la puerta de entrada al cliente mediano y no
   exige cambiar nada de su infraestructura.
2. **Hay una carpeta que muchas máquinas consultan.** El catálogo ahorra que cada
   equipo tenga que conocer al resto.
3. **Hace falta retención centralizada de recibos.** Alguien tiene que poder
   mostrar la historia completa sin recorrer diez máquinas.

Lo que **no** justifica activarlo: dos o tres equipos que se pasan archivos. Ahí
el modo hub solo agrega un punto único de falla y un requisito de disponibilidad
que nadie pidió.

## Puente con empresas que ya tienen servidor

Si el cliente ya tiene un servidor Windows, el NPC puede correr **en ese
servidor** en modo hub, usando su almacenamiento. No hay que comprar hardware:
se aprovecha lo que ya está encendido y respaldado. El cliente conserva su
infraestructura y su política de respaldo, y gana la capa que le faltaba:
reserva, verificación y recibo por transferencia.

Este es el caso de despliegue que el producto prioriza, porque el comprador ya
existe y el costo de entrada es bajo. El modo sin hub sigue siendo válido y es
el que se usa cuando no hay servidor: dos equipos y nada más.

## Decisiones

- **A9** (cerrada) El rol de hub se elige en la instalación; no se autodetecta.
  Se cerró junto con A11: la autodetección produce dos hubs y nadie sabe cuál
  manda. Ver [90-DECISIONES](90-DECISIONES.md).
- **A10** (abierta) ¿El catálogo es un archivo SQLite en el hub o se consulta en
  vivo? Recomendación: SQLite en el hub, replicado al espejo. Queda para cuando
  el modo nodo central entre en el alcance (0.3): no bloquea el prototipo ni la
  operación sin hub.

## El catálogo y la verdad

La recomendación de A10 (SQLite en el hub, replicado al espejo) tiene un problema
que conviene decir antes de cerrarla: **un catálogo es una copia de un hecho, y
las copias se desincronizan**. Un hub que dice "el archivo está en el equipo 3" y
un equipo 3 que dice "ese archivo no está" es un estado normal, no un error.

La regla que lo resuelve no necesita decidir A10, y conviene dejarla escrita
ahora porque condiciona cualquier implementación:

- **El catálogo es un índice, no una autoridad.** Sirve para saber dónde buscar;
  nunca reemplaza la consulta ni el recibo. Antes de mover un byte, el par destino
  se contacta y responde.
- **Un recibo nunca depende del catálogo.** Si el hub se pierde, los recibos
  siguen en cada punta y en la carpeta compartida, que es donde
  [40-AUDITORIA](40-AUDITORIA.md) dice que se guardan. El hub aporta la historia
  agregada, no la prueba.
- **Si el catálogo y el disco discrepan, gana el disco.** La entrada se marca
  obsoleta y se corrige con una consulta, no se "arregla" el disco.
- **La réplica es de la verdad, no de la copia.** El espejo replica la tabla de
  lo que se sabe, no el contenido: si el contenido crítico también se replica,
  eso es una decisión de respaldo del cliente, no del producto.
- **A11** (cerrada) El nodo central es un modo de despliegue, no un pilar del
  producto. El motivo y la fecha están en [90-DECISIONES](90-DECISIONES.md).
