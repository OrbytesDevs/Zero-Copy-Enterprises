# Auditoría y recibo bilateral

El recibo es el producto. Es lo que se muestra en la reunión y lo que se archiva
cuando alguien pregunta "¿esto llegó bien?".

## Qué contiene

Se emite **uno por transferencia**. El recibo es el mismo objeto en ambas puntas:
lo que las dos firman es el **digest común**, calculado sobre los campos que
ambas deben ver iguales.

```
digest = SHA-256( transfer_id ‖ hash_manifiesto ‖ archivos ‖ bytes
                  ‖ inicio ‖ fin ‖ device_id_A ‖ device_id_B
                  ‖ hash_global ‖ resultado )
```

`resultado` entra en el digest a propósito: un recibo `completo` de una punta y
`fallido` de la otra producen digests distintos, y eso se detecta.

```json
{
  "version": 2,
  "transfer_id": "uuid",
  "inicio": "2026-11-28T23:58:12-03:00",
  "fin": "2026-11-29T00:07:41-03:00",
  "origen": { "device_id": "…", "nombre": "LAPTOP-A", "usuario": "victor" },
  "destino": { "device_id": "…", "nombre": "LAPTOP-B", "usuario": "recepcion" },
  "carpeta": "compartida/trabajos/2026-11",
  "archivos": 1284,
  "bytes": 42949672960,
  "hash_manifiesto": "merkle-sha256:…",
  "resultado": "completo",
  "verificacion": { "bloques": 40960, "discrepancias": 0, "hash_global": "sha256:…" },
  "decision": {
    "politica": "aceptar",
    "administracion": "servicio",
    "autonomia": 2,
    "aprobado_por": "recepcion",
    "libre_antes": 128849018880,
    "reservado": 42949672960,
    "margen_s": 6144,
    "nota": "habia una descarga activa a 12 MB/s"
  },
  "incidencias": [
    {
      "tipo": "reconciliacion",
      "fecha": "2026-12-02T03:00:00-03:00",
      "ausentes": 2,
      "alterados": 1,
      "detalle": "a.bin (ausente), b.bin (alterado)"
    }
  ],
  "digest": "sha256:…",
  "firma_propia": { "algoritmo": "ed25519", "valor": "…" },
  "acuse_par": { "device_id": "…", "firma": "…" },
  "estado": "bilateral",
  "unilateral_motivo": null
}
```

## Campos que no son opcionales

- `resultado`: `completo` | `parcial` | `fallido` | `cancelado` |
  `origen_inestable`.
- `verificacion.hash_global`: el hash del conjunto, no solo de un archivo.
- `decision`: la evidencia de por qué se aceptó. Sin esto el recibo no prueba
  que el sistema evaluó el espacio, solo que copió.
- `decision.autonomia` y `decision.aprobado_por`: el nivel con el que se ejecutó
  y quién aprobó. Son obligatorios cuando el nivel es 2, porque un recibo que no
  distingue "el operador aprobó" de "el agente decidió solo" no registra la
  decisión, solo el resultado.
- `decision.administracion`: `servicio` cuando la carpeta destino es administrada
  por el NPC con ACL, `usuario` en modo portátil. Es la diferencia entre "nadie
  más podía escribir ahí" y "cualquiera con esa sesión podía": un recibo no puede
  afirmar la primera si la segunda es cierta.
- `digest`, `firma_propia` y `estado`: sin ellos el recibo no es verificable ni
  se puede afirmar que es bilateral.

Unidades: el margen se llama `margen_s` y está en segundos. El nombre lleva la
unidad para que nadie tenga que adivinarla. El valor es el de la fórmula del
gobernador con la reserva y el piso descontados: 6144 s en el ejemplo de
[30-GOBERNADOR](30-GOBERNADOR-ESPACIO.md).

## Bilateral significa bilateral

El recibo existe siempre. El estado dice qué fuerza tiene.

- Cada punta firma el `digest` con su clave y guarda su `firma_propia`.
- Al cerrar, cada punta envía su firma a la otra y la guarda como `acuse_par`.
- `estado` es `bilateral` **solo si** ambas firmas están presentes y verifican
  contra el mismo `digest`. En cualquier otro caso es `unilateral`, con el motivo
  en `unilateral_motivo`.

Un recibo `unilateral` sigue siendo válido como prueba de lo que esa punta vio:
el digest, la firma propia y el resultado. No prueba la conformidad de la otra.
Declararlo bilateral sin las dos firmas sería exactamente el tipo de afirmación
que este producto vende como imposible.

Esto también resuelve el caso que motiva el producto: si la red se corta en el
último segundo, la punta que sobrevive conserva un recibo firmado y unilateral,
en lugar de no tener nada. Al reconectar, el acuse se completa y el estado sube a
`bilateral` sin emitir un recibo nuevo: se agrega el acuse al existente y se
registra el cambio de estado como incidencia.

## Consistencia del origen

El archivo de origen puede cambiar mientras se transfiere: una exportación que se
sigue escribiendo, un documento abierto, un log que crece. Sin comprobación, el
destino recibe una versión desgarrada, el hash coincide con lo que se leyó y el
recibo firma `completo` con una firma válida. Es el error más caro posible,
porque no falla de forma visible.

El emisor registra una **huella del origen** al ofertar: tamaño, fecha de
modificación e identidad del archivo. La vuelve a leer al reanudar y antes de
cada bloque, y la última lectura ocurre antes del `VERIFY`.

- **Si la huella cambió antes de enviar un solo byte**: la transferencia se
  rechaza en el `OFFER`, con `origen_inestable`. No hay nada que deshacer.
- **Si la huella cambió durante la transferencia**: el resultado es
  `origen_inestable`, no un error genérico. Se **descarta el temporal** y se
  libera la reserva en la misma transacción, antes de informar.

El descarte no es por simplicidad: el temporal solo valdría si su contenido
fuera demostrablemente un prefijo del origen nuevo, y guardar un archivo que
mezcla bytes de dos versiones invita a reanudar sobre contenido inválido, con lo
cual el error aparece al final. La promesa que se mantiene es una sola: nunca se
publica un archivo que mezcla versiones.

El recibo registra la evidencia, no solo la conclusión:

```json
"resultado": "origen_inestable",
"origen": {
  "huella_inicial": "…",
  "huella_al_detectar": "…",
  "bytes_transferidos": 12884901888
}
```

Refinamiento para una versión posterior, no para la primera: si el origen **solo
creció** y los bloques del prefijo verifican contra la raíz de Merkle, el prefijo
sigue siendo válido y se puede reanudar re-ofertando con el tamaño nuevo. Exige
hashes por bloque comprometidos en el manifiesto, que es lo que ya establece
[20-PROTOCOLO](20-PROTOCOLO.md), pero no entra en la primera versión.

## `hash_global` y la longitud válida

El receptor extiende el archivo de preparación hasta el tamaño declarado para
materializar la reserva. Ese archivo puede terminar con una cola de ceros que no
son datos.

- `hash_global` se calcula sobre los **bytes verificados**, es decir, sobre la
  longitud válida, nunca sobre el archivo extendido.
- Antes del `PUBLISH`, el archivo se trunca a la longitud válida y se verifica
  otra vez.
- Un tercero que lea el archivo publicado con cualquier herramienta ve el mismo
  contenido y el mismo hash que el recibo declara.

Esta regla existe porque el paso de materialización introduce una diferencia
entre "el archivo que existe en disco" y "los bytes que se transfirieron", y el
recibo tiene que declarar la segunda.

## Incidencias

`incidencias` es una lista de eventos posteriores a la entrega. No forma parte
del digest —el digest prueba lo que ambas puntas vieron al cerrar— y se agrega
después, firmado por el equipo que la detecta.

El primer tipo definido es `reconciliacion`: el resultado de comparar la carpeta
administrada contra el recibo. Los demás tipos se agregan acá cuando existan, con
su nombre y sus campos, para que una incidencia desconocida no se ignore en
silencio: un lector que encuentra un `tipo` que no conoce debe rechazar el
documento, no saltearlo.

Regla general de las incidencias: **no reescriben el recibo**. Un recibo de
entrega que dice `completo` sigue diciendo `completo` aunque después falten
archivos; lo que cambia es la lista de incidencias. Alterar el resultado original
sería convertir un registro en una narrativa.

## Encadenamiento

Cada recibo incluye el hash del recibo anterior del mismo equipo. Eso convierte
la colección en una cadena: borrar o alterar uno rompe la secuencia y se nota.
No es una blockchain ni hace falta: es un archivo de texto con hashes.

## Exportación

| Formato | Uso |
|---|---|
| JSON | archivo, integración, herramientas |
| CSV | hoja de cálculo, informes de TI |
| PDF (futuro) | entregar a un tercero que no abre JSON |

## Retención

Configurable por política: 30, 90, 365 días o indefinido. El recibo vive junto
a la carpeta compartida, no dentro del journal interno: si el equipo se
reinstala, el recibo sigue estando donde el usuario lo dejó.

## Lo que el recibo no prueba

- No prueba que el contenido sea *correcto* para el negocio, solo que es
  idéntico al que se envió.
- No prueba quién tenía permiso de enviarlo: eso es política de acceso.
- No reemplaza un backup: prueba una transferencia, no una retención.
- No prueba identidad de la persona: prueba posesión de una clave. Si la clave
  está en el equipo y el equipo está desbloqueado, cualquiera que lo use firma
  como su dueño.
- **No detecta a un administrador del equipo.** El encadenamiento detecta
  alteraciones de un tercero sin la clave, no las de quien puede volver a firmar
  la cadena entera con su propia clave. Contra eso no hay defensa local: se
  necesita un tercero que custodie la cadena, y eso está fuera del alcance
  declarado del producto.
- No prueba cuándo ocurrió algo frente a un reloj ajeno: las horas son del equipo
  que firma.
- **No prueba tenencia.** Prueba que llegó íntegro, no que siga estando. Un
  archivo borrado después deja el recibo intacto y sin contradicción: lo que
  cambia es la incidencia de reconciliación, si alguien la corre.
- **No prueba exclusividad si `administracion` vale `usuario`.** En modo portátil,
  el mismo usuario de la sesión puede escribir en la carpeta destino sin pasar por
  el núcleo. El recibo lo declara en lugar de ocultarlo.
