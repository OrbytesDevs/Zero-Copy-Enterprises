# Capa de IA: qué hace, qué no, y cómo se demuestra

Documento de frontera. Define el rol de la IA en el producto y, sobre todo, lo
que **no** le corresponde.

## Por qué existe este documento

Es fácil vender "procesamiento con IA" y muy difícil defenderlo en una reunión
técnica si no hay un modelo haciendo algo concreto. El sector ya tiene nombre
para eso: *AI washing*. Este documento fija qué se puede prometer y qué no.

## Dos capas, dos nombres

| Capa | Nombre | Qué hace | Cómo se vende |
|---|---|---|---|
| Núcleo | **NPC** | gobernar, reservar, verificar, firmar | procesamiento auditable |
| Asistente | **Capa IA** | entender pedidos, explicar, resumir | comodidad |

La capa de IA es **opcional y apagada por defecto**. Sin ella, el producto
funciona completo.

## Lo que la capa de IA puede hacer

1. **Crear trabajos en lenguaje natural.** "Mandá la carpeta del mes al taller
   cada noche a las 2" → un trabajo programado con destino, horario y política.
   La IA arma la propuesta; el usuario confirma.
2. **Explicar decisiones del núcleo.** "¿Por qué se encoló?" → respuesta con los
   números reales del recibo (espacio libre, reserva, tendencia).
3. **Resumir anomalías de los registros.** "Tres fallos seguidos hacia el nodo B
   los martes por la tarde" — agrupando lo que el usuario tendría que leer.
4. **Estimar tiempos con histórico.** Predicción de duración por destino y
   tamaño, comparada después con el tiempo real.

## Lo que la capa de IA no puede hacer

1. **No decide integridad.** Los hashes se calculan y se comparan con reglas.
2. **No autoriza borrados.** Nunca.
3. **No acepta ni rechaza transferencias.** Eso es del gobernador, con números.
4. **No publica archivos.** La publicación es un renombrado atómico, no una
   decisión.
5. **No ve el contenido de los archivos.** Solo metadatos: nombres, tamaños,
   fechas, resultados, decisiones.

## Arquitectura

```
usuario
  │  lenguaje natural
  ▼
[Capa IA]  ── propone trabajo / explica / resume ──▶  [NPC]  ── decide y firma ──▶ [motor]
  │                                                     │
  └── nunca escribe en el camino de los bytes ──────────┘
```

La IA **propone**; el núcleo **dispone**. Toda sugerencia queda registrada como
sugerencia, no como decisión.

## Privacidad y datos

| Dato | ¿Va al modelo? |
|---|---|
| nombres de archivo y rutas | sí, si el usuario activa la capa |
| tamaños, fechas, resultados | sí |
| **contenido de archivos** | **nunca** |
| hashes | solo si hace falta explicar un fallo |

Opciones de despliegue:

- **Sin IA** (por defecto): ninguna llamada externa.
- **Modelo local**: más privado, requiere hardware y mantenimiento.
- **Servicio externo**: más simple, exige consentimiento explícito y política
  de retención.

En empresa, la opción por defecto tiene que ser sin IA. La IA se habilita por
política, y con registro de qué se envió.

## Modos de falla

| Falla | Efecto | Mitigación |
|---|---|---|
| El modelo alucina un destino | propone un trabajo inválido | validación contra el catálogo antes de mostrar |
| El servicio no responde | no se pueden crear trabajos por lenguaje natural | la interfaz clásica sigue funcionando |
| El modelo inventa números al explicar | explicación falsa | la explicación se arma con los datos del recibo, no los inventa el modelo |
| Costo por uso | gasto impredecible | límite de consultas y caché de explicaciones |

## Qué se considera "demostrable"

Una función de la capa IA entra al material de venta solo si existe una demo
reproducible. En concreto:

1. Video o demo en vivo con un pedido en lenguaje natural que crea un trabajo.
2. La misma pregunta a la explicación, respondida con los números del recibo.
3. Un resumen de anomalías sobre registros reales.

Sin esos tres, no se menciona IA en la propuesta.

## Fase

La capa IA es **fase 2**: después del prototipo de reanudación y del gobernador
(hitos 0.1 y 0.2 del `ROADMAP.md`).

Motivo: sin recibo y sin reanudación no hay nada que explicar. La IA sobre un
producto sin garantías es una capa de marketing sobre un producto incompleto, y
el comprador lo nota.
