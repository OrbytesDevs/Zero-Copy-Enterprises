# El núcleo: NPC (Núcleo de Procesamiento de Datos)

> Nota de nombre: internamente "NPC" está bien. En material para clientes usar
> **Núcleo de transferencia** o **Agente de datos**. "NPC" se lee como personaje
> de videojuego y resta seriedad en un pliego.

## Qué es

Un proceso dedicado, presente en **cada** equipo, que administra todo lo que
sale y entra por la carpeta compartida. No es un acelerador: es un
**gobernador y fedatario**.

No reemplaza al motor de transferencia. Lo **usa**: le pide trabajos, con
política y con registro.

## Funciones

| Función | Qué hace | Doc |
|---|---|---|
| Oferta y aceptación | negocia antes de mover bytes | [20-PROTOCOLO](20-PROTOCOLO.md) |
| Reserva de espacio | compromete y materializa el espacio del receptor | [30-GOBERNADOR](30-GOBERNADOR-ESPACIO.md) |
| Gobernador | mide, proyecta, acepta, encola o rechaza | [30-GOBERNADOR](30-GOBERNADOR-ESPACIO.md) |
| Verificación | hashes por bloque y por archivo, en ambas puntas | [20-PROTOCOLO](20-PROTOCOLO.md) |
| Publicación | prepara, verifica y publica con renombrado atómico | [50-ARQUITECTURA](50-ARQUITECTURA.md) |
| Auditoría | recibo bilateral firmado y exportable | [40-AUDITORIA](40-AUDITORIA.md) |

## Lo que el NPC nunca hace

1. **No publica un archivo parcial** con nombre definitivo.
2. **No borra un origen** sin verificación previa del destino.
3. **No acepta** una transferencia sin reserva de espacio confirmada.
4. **No decide en el camino de los bytes**: la integridad se resuelve con
   reglas deterministas, no con criterios adaptativos.
5. **No recibe en una carpeta ordinaria.** Solo acepta destinos administrados,
   donde la escritura es del NPC y de nadie más. Recibir en una carpeta abierta
   rompería la garantía de que todo lo que entró pasó por el núcleo.

## Niveles de autonomía

| Nivel | Comportamiento | Quién aprueba |
|---|---|---|
| 1 | Propone un plan, no ejecuta | Persona |
| 2 | Ejecuta con aprobación previa | Persona aprueba |
| 3 | Ejecuta y reporta | El agente, todo registrado |
| 4 | Ejecuta y se autoajusta dentro de presupuesto | El agente, con techo |

El producto empieza en **nivel 2** por defecto y el 3 se habilita por política.
El 4 es una promesa de venta futura, no una función del primer release.

## El bucle

```
OBSERVAR   → espacio libre, tendencia, reservas, enlaces, historial
ANALIZAR   → ¿entra? ¿cuánto margen hay? ¿qué riesgo de llenado?
PLANIFICAR → aceptar / encolar / rechazar / dosificar
EJECUTAR   → emitir trabajos al motor
REGISTRAR  → decisión, evidencia, resultado
```

El registro no es un log de depuración: es el producto. Sin él, la autonomía
no es vendible.

## Por qué no es "un agente con IA"

Un modelo de lenguaje puede **capturar la intención** del operador ("mandá esto
al taller cada noche") y **explicar** las decisiones en lenguaje natural. No
decide integridad, ni publicación, ni borrado: eso es determinista y auditable.
La IA es la interfaz; el núcleo es la garantía.
