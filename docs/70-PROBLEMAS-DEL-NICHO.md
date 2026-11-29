# Problemas del nicho y respuesta de Zero-Copy Enterprises

Investigación de falencias documentadas en herramientas de copia y transferencia,
y qué resuelve este producto de cada una. Las fuentes son foros oficiales,
documentación de fabricantes y reseñas: **no es un estudio formal**, es evidencia
de que el dolor existe y de quién lo sufre.

## Resumen en una tabla

| # | Problema documentado | Quién lo sufre | Respuesta de ZC Enterprises | Costo / riesgo |
|---|---|---|---|---|
| P1 | Copiar no verifica nada | todos | hash por bloque y por archivo, recibo firmado | costo de CPU/IO; ya resuelto en el motor |
| P2 | Reanudar es malo o inexistente | quien copia >10 GB | reanudación por offset, entre sesiones y equipos | estado persistido en ambas puntas |
| P3 | Miles de archivos chicos destruyen el rendimiento | fotógrafos, backups, obras | cola con concurrencia adaptativa; no prometer magia | la latencia manda; no se elimina |
| P4 | "Tener logs" no es una auditoría | empresas, estudios contables | recibo bilateral encadenado, exportable | hay que definir retención y firma |
| P5 | Las funciones útiles están detrás de pago | usuarios domésticos | gratis la copia, pago la garantía y el gobierno | hay que sostener el modelo |
| P6 | Compartir en LAN es frágil y confuso | oficinas sin TI | emparejamiento por código, sin cuentas | depende de mDNS y de la red |
| P7 | Nadie avisa si el destino se va a llenar | quien recibe sin estar presente | gobernador de espacio con reserva y proyección | estimación, no certeza |
| P8 | No hay prueba de entrega | quien manda un archivo importante | recibo con hash, horas y resultado | no prueba el contenido de negocio |

## P1 — Copiar no verifica

Microsoft lo responde explícitamente en sus foros: *"no hay forma real de
verificar con certeza que las copias se hicieron correctamente"*
([Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/2412377/does-a-windows-explorer-copy-operation-verify-afte)).
El Explorador asume que si la escritura no dio error, el dato está íntegro
([Yahoo Tech](https://tech.yahoo.com/computing/articles/why-don-t-trust-windows-121414294.html)).

**ZC**: verificación obligatoria con SHA-256 por bloque y global, y esa
verificación es la que alimenta el recibo. Es el diferencial central del
producto, no una opción.

## P2 — Reanudar es malo

La misma nota describe la reanudación de Windows como ineficiente: al retomar,
vuelve a verificar archivos de destino y no siempre lo hace bien. En el uso real,
un corte de Wi-Fi a mitad de una copia grande equivale a empezar de nuevo.

**ZC**: el motor ya reanuda por offsets con journal; en red, el receptor
persiste su estado y pide "desde el byte N". Esta es la función que más
justifica el producto.

## P3 — Archivos chicos, el enemigo silencioso

En SMB, el rendimiento con miles de archivos chicos lo determina **la cantidad
de archivos y los metadatos**, no el ancho de banda del enlace
([ZimaSpace](https://shop.zimaspace.com/blogs/support-tips/smb-copy-speed-drops-thousands-small-files-test-first)).
Microsoft también apunta a fluctuaciones enormes al mover muchos archivos
sueltos entre discos ([Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/3891467/issues-copying-files-in-file-explorer)).

**ZC**: concurrencia adaptativa y cola; **no** prometemos eliminar la latencia.
Honestidad: en este escenario somos iguales o un poco mejores, no un orden de
magnitud.

## P4 — "Tener logs" no es una auditoría

La distinción está bien documentada en el sector: lo que un auditor pide es una
**cadena de custodia**, no un archivo plano de marcas de tiempo
([Files.com](https://www.files.com/blog/audit-trails-vs-logs-ciso-visibility)).
Las plataformas de transferencia serias registran por operación el origen, el
destino y las horas ([IBM MFT](https://www.ibm.com/docs/en/wm-mft?topic=logs-transaction-log)).

**ZC**: recibo bilateral firmado y encadenado, con la decisión del gobernador
incluida. Es exactamente lo que separa "tengo un log" de "tengo una prueba".

## P5 — Las funciones útiles están detrás de pago

TeraCopy exige la versión Pro para uso comercial, y funciones como listas de
favoritos y **exportación de reportes a CSV/HTML** son de pago
([Heise](https://www.heise.de/download/product/teracopy-49538)). Las reseñas
también marcan que la velocidad no siempre es la prometida y que se detiene sin
motivo ([App Store](https://apps.apple.com/gb/app/teracopy/id1378806557)).

**ZC**: gratuito el copiado del producto de escritorio; el pago es la garantía
(recibo, gobernador, servicio, despliegue). No se cobra por "ir rápido".

## P6 — Compartir en LAN es frágil

LocalSend resuelve el envío sin cuentas y sin nube, con PIN opcional y
confirmación de recepción ([FAQ LocalSend](https://localsend.dev/sp/faq.html)),
pero no da reanudación entre sesiones ni recibo verificable. El "Compartir cerca"
de Windows depende de que ambos equipos tengan la función activa y suele fallar
entre subredes.

**ZC**: emparejamiento por código de 6 dígitos (funciona aunque mDNS esté
bloqueado) y estado persistido.

## P7 — Nadie avisa si el destino se va a llenar

No hay herramienta de consumo que reserve espacio antes de recibir. El receptor
se entera cuando falla.

**ZC**: oferta y aceptación con reserva materializada y proyección por tendencia.

## P8 — No hay prueba de entrega

Quien manda una carpeta importante no tiene cómo demostrar que llegó completa.

**ZC**: recibo con hash, horas, resultado y decisión.

## Lo que NO resolvemos (y hay que decirlo)

- **No somos más rápidos por arte de magia**: en archivos chicos por red, la
  latencia y los metadatos mandan, y eso no se arregla con software.
- **No reemplazamos un backup**: probamos una transferencia, no una retención.
- **No somos una nube**: no hay acceso desde fuera de la LAN.
- **No garantizamos el contenido de negocio**: garantizamos identidad de bytes.
- **No funciona en redes que aíslan clientes**: hay que detectarlo y avisarlo.
- **No convive con otros programas que escriban en la misma carpeta**: la carpeta
  administrada es exclusiva del agente. Un respaldo o una sincronización que
  apunte ahí falla, y hay que declararla ordinaria o cambiarle el destino. Es el
  precio de garantizar que todo lo que entró pasó por el núcleo.

## Conclusión

El nicho no está pidiendo más velocidad: está pidiendo **constancia**. La
verificación es el argumento, la reanudación es la prueba de que funciona, y el
recibo es lo que se puede mostrar en una reunión.

Prioridad de implementación, derivada de esta investigación:

1. Recibo bilateral (P1, P4, P8) — es el producto.
2. Reanudación entre sesiones y equipos (P2) — es la prueba.
3. Gobernador de espacio (P7) — es lo que evita el desastre.
4. Concurrencia adaptativa (P3) — mejora, no milagro.
