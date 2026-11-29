# Hoja de ruta

Tres hitos. Cada uno con un criterio de salida **medible**: no se pasa al
siguiente porque "está casi", sino cuando el criterio se cumple.

Los criterios de 0.1 y 0.2 son matrices, no anécdotas: diez repeticiones del mismo
escenario informan mucho menos que una repetición de diez escenarios distintos, y
un producto que promete constancia se prueba rompiéndolo de todas las formas.

## 0.1 — El núcleo mínimo

**Objetivo:** demostrar que la reanudación funciona sobre red.

- Transporte TCP + TLS 1.3, un puerto.
- Emparejamiento por código de 6 dígitos ligado al transcript del handshake.
- Manifiesto con raíz de Merkle y verificación de cada bloque contra el
  compromiso.
- Envío de **un archivo** con bloques, hash por bloque y hash final.
- Reanudación tras corte del enlace y tras reinicio de ambos procesos.
- Recibo mínimo firmado, con digest y estado `bilateral` o `unilateral`.
- Sin interfaz gráfica: línea de comandos.

**Criterio de salida:** una repetición de cada escenario de la matriz, en un
archivo de 4 GB, y **diez de diez** intentos por escenario con hash coincidente en
las dos puntas.

| Escenario | Falla introducida | Resultado exigido |
|---|---|---|
| E1 | corte de enlace en `recibiendo` | reanudar desde el último bloque confirmado |
| E2 | corte de enlace en `verificando` | repetir la verificación, no republicar |
| E3 | muerte del receptor (`kill -9`) en `recibiendo` | retomar desde el journal |
| E4 | muerte del emisor en `recibiendo` | el receptor conserva estado y espera |
| E5 | disco lleno durante `recibiendo` | abortar, conservar temporal, liberar reserva |
| E6 | corrupción del journal al arrancar | detectar, no publicar, registrar |
| E7 | reinicio simultáneo de las dos puntas | retomar o fallar limpio, nunca publicar parcial |
| E8 | doble envío del mismo archivo | no duplicar ni sobrescribir en silencio |
| E9 | archivo de origen modificado a mitad | resultado `origen_inestable`, temporal descartado |
| E10 | bloque alterado en una reanudación | falla contra la raíz de Merkle, no se escribe |

**Lo que no entra:** carpetas, cola, gobernador, interfaz.

## 0.2 — El gobernador

**Objetivo:** que el receptor no se llene nunca a mitad de una transferencia.

- Oferta y aceptación con manifiesto.
- Reserva materializada en el volumen del destino.
- Gobernador con tendencia sin la propia reserva, piso y margen.
- Acciones: aceptar, encolar, rechazar, dosificar.
- Barrido de reservas huérfanas con cuarentena y reporte.
- Aviso al usuario con números concretos.
- Recibo con la evidencia de la decisión.

**Criterio de salida:** con un volumen de 500 GB ocupados y una descarga activa
escribiendo a 12 MB/s, enviar 40 GB. El sistema debe aceptar; repetir con la
descarga a 600 MB/s y debe dosificar o encolar. En ningún caso debe quedarse sin
disco, y el recibo debe explicar la decisión con los números que la sustentan.
Luego, matar el receptor a mitad de la reserva, reiniciar, y verificar que el
barrido recupera el espacio y lo reporta.

**Cómo se monta el escenario:** no hace falta un disco de 500 GB. Se usa un
volumen virtual con cuota (VHD con límite, o `fsutil` sobre un volumen de
prueba), y la descarga activa se simula con un escritor que declare su tasa. El
gobernador tiene que leer el mismo dato que leería en producción: el libre del
volumen y su variación. Si el escenario se simula sustituyendo la fuente de
espacio libre, esa sustitución se prueba aparte con un volumen real, porque un
simulador que miente invalida el criterio.

**Lo que no entra:** carpetas completas, servicio, interfaz gráfica,
reconciliación.

## 0.3 — Producto

**Objetivo:** que un cliente lo instale y lo use sin ayuda.

- Carpetas completas con reanudación por archivo.
- Cola de envíos y envíos múltiples.
- Interfaz gráfica mínima (bandeja + ventana de estado).
- Instalador con regla de firewall y cuenta de servicio.
- Modo nodo central elegible en la instalación.
- Reconciliación de la carpeta administrada contra los recibos: barrido por
  existencia y tamaño, completo con hash a pedido, reporte como incidencia del
  recibo. Es lo que convierte el recibo en prueba de tenencia y no solo de
  entrega (ver [50-ARQUITECTURA](docs/50-ARQUITECTURA.md)).
- Exportación de recibos a CSV/JSON.
- Documentación de operación.

**Criterio de salida:** un equipo de 10 máquinas despliega, transfiere una
carpeta de 200 GB entre dos de ellas, se corta la red a mitad, y el operador
recibe el recibo sin intervenir.

Se repite con el nodo central activo en el servidor existente del cliente y el
resultado es el mismo.

Y una segunda prueba, específica de la reconciliación: después de la entrega, se
borran dos archivos y se reemplaza otro conservando el nombre. El barrido debe
reportar dos ausentes y un alterado, sin reparar nada, y la incidencia debe quedar
en el recibo del que recibió. Si el barrido no distingue el reemplazo del archivo
intacto, la prueba falla: es el caso que más importa.

## Lo que queda fuera de esta hoja de ruta

- Internet, NAT, relay.
- Sincronización continua.
- Filtro de kernel (L3).
- Aplicación móvil.
- Snapshot del origen (VSS): se usa la comprobación de huella, no la copia
  puntual. Ver [40-AUDITORIA](docs/40-AUDITORIA.md).
