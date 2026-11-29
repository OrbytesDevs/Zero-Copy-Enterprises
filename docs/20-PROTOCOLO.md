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

El receptor responde con su nonce. Ambos calculan un código de 6 dígitos y el
usuario lo compara en pantalla (o lo lee de un QR) y confirma en las dos puntas.
Sin confirmación, no hay sesión.

**El código se calcula sobre el transcript del handshake TLS, no sobre los
nonces sueltos.** Un código derivado solo de dos valores que un intermediario
puede reenviar sin alterarlos no protege de nada: el atacante en el medio
transmite el handshake tal cual, las dos puntas ven el mismo número, las dos
confirman y la sesión queda autenticada contra el atacante. Por eso el material
del código incluye el transcript completo de TLS, obtenido con un exportador de
clave de la sesión (channel binding, RFC 5705 o el exportador de TLS 1.3):

```
codigo = truncar_6_digitos( SHA-256( "zc-sas-v1" ‖ nonce_A ‖ nonce_B ‖ transcript_TLS ) )
```

El algoritmo exacto y su vector de prueba son parte del protocolo: si cada
implementación lo resuelve distinto, la comparación entre productos distintos
falla y el usuario no puede distinguir un error de configuración de un ataque.

Definición exacta, para que no quede a interpretación:

```
d      = SHA-256( "zc-sas-v1" ‖ nonce_A ‖ nonce_B ‖ transcript_TLS )   [32 bytes]
n      = d[0]<<24 | d[1]<<16 | d[2]<<8 | d[3]                          [entero]
codigo = n mod 1 000 000, formateado a 6 dígitos con ceros a la izquierda
```

- `nonce_A` y `nonce_B` viajan como 16 bytes crudos, en ese orden.
- `transcript_TLS` es el exportador de TLS 1.3 (`EXPORTER-Channel-Binding`,
  etiqueta `zc-sas-v1`, 32 bytes). No se usa el handshake completo.
- La comparación es de los 6 dígitos, no del digest.

Vector de prueba (obligatorio en la suite):

```
nonce_A     = aa aa ... (16 bytes 0xaa)
nonce_B     = bb bb ... (16 bytes 0xbb)
transcript  = cc cc ... (32 bytes 0xcc)
SHA-256     = 8bf7c413d91c6fb4db81a907b9d082266c4ccc9ac24f1f4291e067601194449e
codigo      = 270611
```

La confirmación es explícita en las dos puntas. El estado `confirmado` se
registra junto al `device_id` y a la huella de la clave del par, de modo que la
sesión siguiente puede omitir la comparación solo si la huella coincide. Si el
par presenta una clave o un `device_id` conocido con huella distinta, se vuelve
a pedir el código: un equipo reinstalado o suplantado no hereda la confianza.

### OFFER

```json
{
  "transfer_id": "uuid",
  "destino": "compartida/trabajos/2026-11",
  "archivos": 1284,
  "bytes_totales": 42949672960,
  "arbol": "merkle-sha256",
  "hash_manifiesto": "sha256:…",
  "opciones": { "verificar": true, "reanudable": true, "durable": false }
}
```

**El `OFFER` solo puede nombrar rutas de la selección local.** Una transferencia
nunca se define por lo que pide el par, sino por lo que el usuario de origen
eligió enviar:

- El emisor mantiene la **selección**: rutas marcadas por el usuario local. Es el
  único conjunto que el servicio puede leer con la identidad de ese usuario.
- Toda ruta del `OFFER` que no esté en la selección se rechaza con
  `fuera_de_seleccion`, y el intento queda registrado en el recibo. No se amplía
  la selección a pedido del par.
- La interfaz muestra la lista completa antes de aceptar y antes de enviar.

Sin esta regla, el servicio que suplanta al usuario para leer orígenes se
convierte en un lector de archivos a pedido de cualquier par de la red, con los
permisos de esa persona.

**`hash_manifiesto` es la raíz de un árbol de Merkle sobre los bloques
ofertados, no un resumen del listado de archivos.** Cada bloque de 1 MiB tiene
su hoja, cada archivo tiene su raíz, y el manifiesto tiene la raíz de esas
raíces. El emisor entrega, a pedido, la hoja y la ruta de pruebas de cualquier
bloque.

Construcción exacta, obligatoria para que dos implementaciones coincidan:

```
hoja(b)     = SHA-256( 0x00 ‖ b )
nodo(i, d)  = SHA-256( 0x01 ‖ i ‖ d )      i = hijo izquierdo, d = hijo derecho
```

El orden de los hijos es parte de la definición: `i` siempre es el subárbol que
cubre los bloques de offset menor. Sin esa regla, dos implementaciones que eligen
distinto producen raíces distintas para el mismo contenido y no interoperan.

- El último bloque de cada archivo puede ser parcial: la hoja se calcula sobre
  los bytes reales, nunca rellenando con ceros.
- Un nivel con cantidad impar de nodos **promueve el último sin hashearlo**; no
  se duplica.
- La raíz de un archivo con un solo bloque es la hoja de ese bloque, sin nodo
  intermedio.
- El árbol del manifiesto se arma con las raíces de los archivos, con la misma
  regla.
- La ruta de pruebas es la lista de hermanos desde la hoja hasta la raíz, en ese
  orden; el verificador concatena según el prefijo `0x01` y el lado que indique
  cada prueba.

Los prefijos `0x00` y `0x01` no son decorativos: sin separación de dominio, una
hoja podría presentarse como nodo interno y el árbol deja de probar lo que dice
probar.

Vector de prueba del árbol (obligatorio en la suite). Tres bloques de 4 bytes:

```
b0 = 00 01 02 03
b1 = 10 10 10 10
b2 = 20 20 20 20

hoja(b0) = a498efa8d0759e7b704095853db9bc1ef8cf65af37bed9d006c4b2917e695061
hoja(b1) = fb01ce8880f93a174d053602fd70a7400f57f8b778fe1cb18e69f7f36a7d455f
hoja(b2) = bc69c0e7b684b8f80d7844604bd951f77ce7b1de6a0a8482abcb43a876e3c020

nivel 1: nodo(h0, h1) = 3097c76f4ce7642a2119286c9d93f0cc33c59968e542830f949f921fa918c2a3
         h2 se promueve, no se duplica
raíz    = nodo(nivel1, h2) = cb5c3c2d2f40c63559a89ac394b7ecdaedcc195defc8d392ddcd1215cbce68c4
```

Un archivo de un solo bloque tiene por raíz `hoja(b0)`, sin nodo intermedio. El
vector incluye el caso impar a propósito: es el que distingue la promoción de la
duplicación, y el que rompe la interoperabilidad cuando se implementa mal.

La distinción importa. Si el receptor verifica un bloque contra un hash que
viaja junto al bloque, comprueba que llegó lo que el emisor dijo que iba a
mandar, no que sea lo ofertado: la verificación es circular. Con la raíz
comprometida en el `OFFER`, el receptor verifica **cada bloque contra el
compromiso**, y un emisor que cambie un byte en una reanudación no puede
falsificar la prueba.

Consecuencia sobre la reanudación: el receptor no necesita recibir la lista
completa de hojas, solo la raíz. Al reconectar, antes de escribir un bloque en
el offset `N`, pide la hoja de `N` con su ruta y la valida contra la raíz. Si no
valida, no se escribe nada y la transferencia se declara fallida.

### ACCEPT / REJECT

```json
{ "aceptado": true, "reservado": 42949672960, "libre_efectivo": 120000000000, "politica": "aceptar" }
```

```json
{ "aceptado": false, "motivo": "espacio_insuficiente", "faltan": 28311552000, "reintentar_en": 1800 }
```

Motivos normalizados: `espacio_insuficiente`, `cuota_excedida`,
`destino_no_disponible`, `politica_deniega`, `version_incompatible`,
`demasiados_archivos`, `sesion_ocupada`, `fuera_de_seleccion`.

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

## El volumen de la preparación

El `PUBLISH` es un renombrado atómico, y un renombrado es atómico **solo dentro
del mismo sistema de archivos**. Si el archivo de preparación vive en `C:` y la
carpeta compartida en `D:`, el renombrado deja de ser atómico y se convierte en
una copia con borrado: el invariante "nunca un archivo a medias con nombre
definitivo" se rompe justo en la configuración más probable, con el sistema en un
disco y los datos en otro.

Por eso el archivo de preparación se crea en el **volumen del destino**, en un
directorio oculto hermano de la carpeta compartida (por ejemplo,
`<destino>/.zc-preparacion/`), y la reserva se calcula contra el espacio libre de
ese volumen. Si ese volumen no alcanza, la oferta se rechaza con
`espacio_insuficiente` en el `ACCEPT`, aunque otro volumen tenga lugar: aceptar
para fallar al publicar es peor que rechazar a tiempo.

El directorio de preparación es además el libro contable de las reservas (ver
[30-GOBERNADOR](30-GOBERNADOR-ESPACIO.md)): lo que existe ahí es una reserva, y
lo que no existe no lo es. No hay tabla en otro lado que pueda desincronizarse.

En volúmenes de red, el renombrado tiene la misma restricción respecto del
recurso compartido, no del disco local del cliente: la preparación va en el mismo
recurso que el destino.
