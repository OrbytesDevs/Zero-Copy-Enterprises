# Nodo central: la nube privada local

## La idea

Al instalar ZeroCopy Enterprises en un equipo, el NPC puede tomar el rol de
**nodo central**: el equipo con el NVMe pasa a ser el almacenamiento y el
coordinador de la red. El resto de las máquinas lo ven como "la nube de la
oficina": un lugar donde dejar y pedir archivos, con catálogo, permisos y
recibo.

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

## Requisitos del equipo hub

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

## Puente con empresas que ya tienen servidor

Si el cliente ya tiene un servidor Windows, el NPC puede correr **en ese
servidor** en modo hub, usando su almacenamiento. No hay que comprar hardware:
se aprovecha lo que ya está encendido y respaldado. Esa es la puerta de entrada
natural al cliente mediano, y no exige cambiar su infraestructura.

## Decisión pendiente

- **A9** ¿El rol de hub se elige en la instalación o se detecta solo?
  Recomendación: se elige. La autodetección produce dos hubs y nadie sabe cuál manda.
- **A10** ¿El catálogo es un archivo SQLite en el hub o se consulta en vivo?
  Recomendación: SQLite en el hub, replicado al espejo.
