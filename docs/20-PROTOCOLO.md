# Protocolo entre pares

Transporte: **TCP con TLS 1.3**, un solo puerto configurable (por defecto 45871).
Descubrimiento por mDNS en la LAN, con **código de 6 dígitos** siempre disponible
como respaldo manual (necesario cuando la red bloquea multicast o aísla clientes).

## Secuencia

```
A                                    B
│  HELLO (versión, id, nombre)  →    │
│  ←  HELLO_OK (versión, nonce)      │
│  OFFER (manifiesto)           →    │
│  ←  ACCEPT (reserva) | REJECT      │
│  STREAM (bloques)             →    │
│  ←  ACK por bloque (opcional)      │
│  VERIFY (hash final)          →    │
│  ←  VERIFY_OK | MISMATCH           │
│  PUBLISH (renombrar)          →    │
│  ←  RECEIPT (firmado)              │
```

## Mensajes

### HELLO

```json
{ "proto": 1, "device_id": "…", "name": "LAPTOP-A", "nonce": "…" }
```

El receptor responde con su nonce. Ambos calculan un código de 6 dígitos a
partir de los dos nonces; el usuario lo compara en pantalla (o lo lee de un QR)
y confirma en las dos puntas. Sin confirmación, no hay sesión.

### OFFER

```json
{
  "transfer_id": "uuid",
  "destino": "compartida/trabajos/2026-11",
  "archivos": 1284,
  "bytes_totales": 42949672960,
  "hash_manifiesto": "sha256:…",
  "opciones": { "verificar": true, "reanudable": true, "durable": false }
}
```

### ACCEPT / REJECT

```json
{ "aceptado": true, "reservado": 42949672960, "libre_efectivo": 120000000000, "politica": "aceptar" }
```

```json
{ "aceptado": false, "motivo": "espacio_insuficiente", "faltan": 28311552000, "reintentar_en": 1800 }
```

Motivos normalizados: `espacio_insuficiente`, `cuota_excedida`,
`destino_no_disponible`, `politica_deniega`, `version_incompatible`,
`demasiados_archivos`, `sesion_ocupada`.

### STREAM

Bloques de 1 MiB por defecto, con hash por bloque. El receptor confirma cada N
bloques (ventana configurable). Si el enlace se corta, al reconectar envía
`RESUME { transfer_id, desde_offset }` y el emisor continúa desde ahí.

### VERIFY y PUBLISH

Al terminar el flujo, el emisor envía el hash del archivo completo. El receptor
lo calcula sobre lo recibido. Solo si coinciden se publica (renombrado atómico
desde el temporal). Si no coinciden, se descarta el temporal, se informa
`MISMATCH` y el recibo queda como fallido.

## Reanudación

El receptor persiste, por transferencia:

- estado (`oferta`, `aceptando`, `recibiendo`, `verificando`, `publicado`, `fallido`);
- bytes confirmados por archivo;
- hash del manifiesto.

Si el proceso muere y vuelve, al reconectar cualquiera de las dos puntas puede
retomar. El emisor no necesita recordar nada que el receptor no haya confirmado.

## Errores y tiempos

| Situación | Respuesta |
|---|---|
| Sin respuesta a HELLO | reintento con backoff (1 s, 2 s, 4 s, 8 s), máximo 5 |
| Corte durante STREAM | reanudar desde el último bloque confirmado |
| Disco lleno durante STREAM | abortar, conservar temporal, liberar reserva |
| Hash final distinto | descartar, informar, registrar |
| Versión de protocolo distinta | rechazar con `version_incompatible` |

## Lo que no hace este protocolo

- No atraviesa NAT ni sale de la LAN.
- No sincroniza carpetas.
- No cifra en reposo (eso es del volumen, no del transporte).
