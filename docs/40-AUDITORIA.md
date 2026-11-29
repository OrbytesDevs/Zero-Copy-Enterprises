# Auditoría y recibo bilateral

El recibo es el producto. Es lo que se muestra en la reunión y lo que se archiva
cuando alguien pregunta "¿esto llegó bien?".

## Qué contiene

Se emite **uno por transferencia**, firmado por cada punta, y las dos copias
deben coincidir en los campos comunes.

```json
{
  "version": 1,
  "transfer_id": "uuid",
  "inicio": "2026-11-28T23:58:12-03:00",
  "fin": "2026-11-29T00:07:41-03:00",
  "origen": { "device_id": "…", "nombre": "LAPTOP-A", "usuario": "victor" },
  "destino": { "device_id": "…", "nombre": "LAPTOP-B", "usuario": "recepcion" },
  "carpeta": "compartida/trabajos/2026-11",
  "archivos": 1284,
  "bytes": 42949672960,
  "hash_manifiesto": "sha256:…",
  "resultado": "completo",
  "verificacion": { "bloques": 40960, "discrepancias": 0, "hash_global": "sha256:…" },
  "decision": {
    "politica": "aceptar",
    "libre_antes": 128849018880,
    "reservado": 42949672960,
    "margen_min": 102,
    "nota": "habia una descarga activa a 12 MB/s"
  },
  "incidencias": [],
  "firma": { "algoritmo": "ed25519", "valor": "…" }
}
```

## Campos que no son opcionales

- `resultado`: `completo` | `parcial` | `fallido` | `cancelado`.
- `verificacion.hash_global`: el hash del conjunto, no solo de un archivo.
- `decision`: la evidencia de por qué se aceptó. Sin esto el recibo no prueba
  que el sistema evaluó el espacio, solo que copió.
- `firma`: permite detectar alteraciones posteriores.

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
