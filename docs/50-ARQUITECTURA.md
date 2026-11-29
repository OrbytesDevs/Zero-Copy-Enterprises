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
