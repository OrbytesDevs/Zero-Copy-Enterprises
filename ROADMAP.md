# Hoja de ruta

Tres hitos. Cada uno con un criterio de salida **medible**: no se pasa al
siguiente porque "está casi", sino cuando el criterio se cumple.

## 0.1 — El núcleo mínimo

**Objetivo:** demostrar que la reanudación funciona sobre red.

- Transporte TCP + TLS 1.3, un puerto.
- Emparejamiento por código de 6 dígitos.
- Envío de **un archivo** con bloques, hash por bloque y hash final.
- Reanudación tras corte del enlace y tras reinicio de ambos procesos.
- Recibo mínimo firmado y guardado en las dos puntas.
- Sin interfaz gráfica: línea de comandos.

**Criterio de salida:** cortar el Wi-Fi a mitad de un archivo de 4 GB, reconectar,
y obtener un archivo idéntico con hash coincidente en las dos puntas. Diez de
diez intentos.

**Lo que no entra:** carpetas, cola, gobernador, interfaz.

## 0.2 — El gobernador

**Objetivo:** que el receptor no se llene nunca a mitad de una transferencia.

- Oferta y aceptación con manifiesto.
- Reserva materializada (archivo de preparación extendido al tamaño declarado).
- Gobernador con tendencia, piso y margen.
- Acciones: aceptar, encolar, rechazar, dosificar.
- Aviso al usuario con números concretos.
- Recibo con la evidencia de la decisión.

**Criterio de salida:** simular una descarga de 500 GB en paralelo y enviar
40 GB; el sistema debe encolar o dosificar, nunca quedarse sin disco, y el
recibo debe explicar la decisión.

**Lo que no entra:** carpetas completas, servicio, interfaz gráfica.

## 0.3 — Producto

**Objetivo:** que un cliente lo instale y lo use sin ayuda.

- Carpetas completas con reanudación por archivo.
- Cola de envíos y envíos múltiples.
- Interfaz gráfica mínima (bandeja + ventana de estado).
- Instalador con regla de firewall y cuenta de servicio.
- Exportación de recibos a CSV/JSON.
- Documentación de operación.

**Criterio de salida:** un equipo de 10 máquinas despliega, transfiere una
carpeta de 200 GB entre dos de ellas, se corta la red a mitad, y el operador
recibe el recibo sin intervenir.

## Lo que queda fuera de esta hoja de ruta

- Internet, NAT, relay.
- Sincronización continua.
- Filtro de kernel (L3).
- Aplicación móvil.
