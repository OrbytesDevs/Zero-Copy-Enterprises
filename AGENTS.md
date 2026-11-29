# Guía de edición para modelos y colaboradores

Este repositorio es una **especificación**, no un blog ni una propuesta de
marketing. Cualquier modelo o persona que lo edite debe respetar estas reglas.

## Qué es este repositorio

Especificación de Zero-Copy Enterprises: producto de transferencia de archivos
entre equipos de una LAN, con un núcleo por equipo (NPC) que negocia, reserva
espacio, verifica y emite un recibo firmado.

## Estructura

| Archivo | Contenido | Se toca cuando… |
|---|---|---|
| `README.md` | límite con el producto de escritorio, principios, índice | cambia el alcance o se agrega un documento |
| `ROADMAP.md` | tres hitos con criterio de salida medible | cambia el orden o el alcance de un hito |
| `docs/00-VISION.md` | público, qué se vende y qué no | cambia el posicionamiento |
| `docs/10-MODELO-NPC.md` | funciones del núcleo, niveles de autonomía | cambia el comportamiento del núcleo |
| `docs/15-CAPA-IA.md` | frontera de la capa de IA | cambia qué puede o no puede hacer el asistente |
| `docs/20-PROTOCOLO.md` | mensajes, reanudación, errores | cambia el protocolo entre pares |
| `docs/30-GOBERNADOR-ESPACIO.md` | fórmulas, umbrales, acciones | cambian las políticas de espacio |
| `docs/40-AUDITORIA.md` | recibo bilateral, campos, exportación | cambia el formato del recibo |
| `docs/50-ARQUITECTURA.md` | componentes, niveles L1/L2/L3 | cambia la estructura del sistema |
| `docs/60-NODO-CENTRAL.md` | modo nodo central: topología hub + clientes | cambia la topología de red |
| `docs/90-DECISIONES.md` | decisiones cerradas y abiertas | **siempre** que una decisión cambie |
| `docs/91-REVISION.md` | diagnóstico con hallazgos numerados (H1…) | se cierra o se descarta un hallazgo |
| `docs/95-BITACORA.md` | reglas, índice y disposiciones de los aportes | se registra o se dispone una entrada |
| `bitacora/` | una entrada por archivo, solo agregar | un modelo o una persona deja un aporte |

## Reglas de edición

1. **Idioma**: español neutro, sin emojis, tono técnico. Sin regionalismos.
2. **No inventar datos**: si un número es una estimación, decilo
   ("estimado", "orden de magnitud", "valor inicial a medir"). Está prohibido
   presentar una cifra inventada como medición.
3. **Decisiones**: toda propuesta que cambie una decisión cerrada debe
   explicitar el motivo y actualizar `docs/90-DECISIONES.md`. Una decisión
   abierta se cierra con fecha y motivo, no se borra.
4. **Consistencia**: si cambiás un umbral en el gobernador, verificá que el
   ejemplo numérico siga siendo coherente.
5. **Formato**: Markdown puro, tablas con encabezado, sin HTML, sin imágenes.
   Un encabezado `##` por sección; nada de `####` salvo necesidad real.
6. **Alcance**: no agregar funciones que el `README.md` excluye (nube en
   internet, sincronización continua, filtro de kernel) sin pasar por una
   decisión abierta.

## Qué NO se toca sin discusión previa

- El **límite** entre este producto y el de escritorio.
- Los **cinco principios** del `README.md`.
- Los **invariantes** del núcleo: no publicar parciales, no borrar sin
  verificar, no aceptar sin reserva, no decidir en el camino de los bytes.

## Cómo devolver una edición

- Preferido: el **archivo completo** reescrito, manteniendo rutas y nombres.
- Alternativa: un **diff unificado** por archivo.
- Si la edición toca más de tres documentos, entregar primero un resumen de los
  cambios y esperar aprobación.

## Qué se espera de una buena revisión

- Detectar contradicciones entre documentos.
- Señalar supuestos no medidos.
- Proponer alternativas con su costo, no solo objeciones.
- Citar software del nicho que ya resolvió el problema (LocalSend, Syncthing,
  croc, Resilio, Tahoe-LAFS, Ceph) cuando corresponda.
