# Zero-Copy Enterprises

Especificación del producto empresarial construido sobre el motor de ZeroCopy,
separado de la aplicación de escritorio (`OrbytesDevs/zero-copy`).

## El límite

| | ZeroCopy (escritorio) | Zero-Copy Enterprises |
|---|---|---|
| Qué es | copiador local con reanudación y verificación | núcleo de transferencia administrado entre equipos |
| Motor | el mismo | el mismo |
| Ciclo | releases frecuentes, usuarios finales | releases por cliente, despliegue controlado |
| Documentación | `docs/` del repositorio de la app | **este repositorio** |

Nada de lo que se decida acá puede romper el producto de escritorio. Si un
cambio de motor nace por una necesidad de Enterprises, entra al motor por la
puerta común y se prueba contra la suite de la app antes de tocar este producto.

## Principios

1. **El dato no se mueve si puede no moverse.** Renombrar antes que copiar;
   clonar antes que duplicar; pedir al servidor antes que traer.
2. **Toda decisión se registra.** Autonomía sin registro es una caja negra, y
   una caja negra no se vende a una empresa.
3. **El receptor manda.** Nunca se acepta una transferencia sin espacio
   reservado y verificado.
4. **La red no se inventa, se usa.** TCP estándar, TLS estándar, un puerto.
   Lo propio es el contrato, no el transporte.
5. **Fallar es un estado, no un accidente.** Toda interrupción deja algo
   reanudable o nada, nunca un archivo a medias con nombre definitivo.

## Índice

- [Visión y apuesta de valor](docs/00-VISION.md)
- [El núcleo: NPC](docs/10-MODELO-NPC.md)
- [Capa de IA: qué hace y qué no](docs/15-CAPA-IA.md)
- [Protocolo entre pares](docs/20-PROTOCOLO.md)
- [Gobernador de espacio](docs/30-GOBERNADOR-ESPACIO.md)
- [Auditoría y recibo bilateral](docs/40-AUDITORIA.md)
- [Arquitectura y niveles de intervención](docs/50-ARQUITECTURA.md)
- [Nodo central: la nube privada local](docs/60-NODO-CENTRAL.md)
- [Problemas del nicho y respuesta del producto](docs/70-PROBLEMAS-DEL-NICHO.md)
- [Decisiones y preguntas abiertas](docs/90-DECISIONES.md)
- [Revisión de la especificación: diagnóstico](docs/91-REVISION.md)
- [Bitácora de colaboración entre modelos](docs/95-BITACORA.md)
- [Hoja de ruta](ROADMAP.md)

## Cómo participar

Antes de editar, leer [AGENTS.md](AGENTS.md): fija el idioma, el formato y las
reglas para cambiar decisiones.

El repositorio es público para discusión técnica: se leen las propuestas, se
debaten las decisiones abiertas y se proponen alternativas. Las decisiones
abiertas están en [docs/90-DECISIONES.md](docs/90-DECISIONES.md).

## Estado

Borrador de especificación. Nada implementado.
