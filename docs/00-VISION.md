# Visión y apuesta de valor

## El problema

Dos equipos en la misma red quieren pasarse una carpeta, y el problema no es la
velocidad. El problema aparece cuando algo falla y no queda constancia de nada:
el que recibe no sabe si tiene espacio, ni si llegó completo, ni quién le mandó
qué.

El error de este documento, en su primera versión, fue compararse con las
herramientas más débiles. La comparación honesta es con las que ya resuelven la
mitad del trabajo:

| Herramienta | Qué resuelve | Qué no resuelve |
|---|---|---|
| `robocopy /Z`, `rsync` | reanudación y verificación, gratis, ya instaladas | no reservan espacio, no emiten recibo, no tienen política explicable |
| Syncthing, Resilio | sincronización continua entre equipos | no hay operación con principio y fin, ni recibo de una entrega |
| SMB, Explorador | compartir con permisos | copiar sin reanudación ni verificación |
| LocalSend, "Compartir cerca" | envío sin cuentas ni nube | sin reanudación entre sesiones, sin recibo verificable |
| TeraCopy y similares | copia con verificación y reportes | reporte de pago, no firmado, no es prueba ante un tercero |

La evidencia de que estos dolores existen y quién los sufre está en
[70-PROBLEMAS-DEL-NICHO](70-PROBLEMAS-DEL-NICHO.md), con las fuentes.

La conclusión de esa tabla es la tesis del producto: **la transferencia es
commodity; la gobernanza de la transferencia no lo es.** Quien necesita reanudar
ya tiene `rsync`. Lo que nadie tiene es una operación que decida si conviene
empezar, que se niegue a llenar el disco, y que deje un recibo firmado que se
pueda mostrar en una reunión.

## La apuesta

**Un núcleo de transferencia administrado, con contrato bilateral.**

No competimos por ancho de banda: competimos por constancia. La transferencia
deja de ser un gesto y pasa a ser una operación con:

- **oferta y aceptación** antes de mover un byte;
- **reserva de espacio** verificada en el receptor;
- **verificación** de integridad en las dos puntas;
- **reanudación** a través de cortes y reinicios;
- **recibo** firmado, exportable, con la evidencia completa.

## El público

PyMEs y equipos de trabajo con entre 2 y 50 máquinas, sin infraestructura
dedicada: un estudio, una clínica, una oficina técnica, un taller. Tienen
carpetas compartidas informales y nadie que las administre.

**Dos equipos alcanzan.** El producto no exige un servidor para funcionar: dos
máquinas con el agente instalado se pasan archivos con reserva, verificación y
recibo. Ese es el despliegue más chico y el más probable, y es el que decide si
el producto se adopta.

El **nodo central** ([60-NODO-CENTRAL](60-NODO-CENTRAL.md)) es un **modo de
despliegue**, no un requisito: se activa cuando ya hay un equipo encendido —el
servidor del cliente, un NAS de la oficina, la máquina del estudio que nunca se
apaga— y aporta catálogo, cuentas y retención de recibos. Un cliente con
servidor Windows no compra hardware: corre el agente sobre lo que ya tiene
encendido y respaldado.

No es el público del almacenamiento empresarial con alta disponibilidad: quien
necesita un pool distribuido, replicación geográfica o acceso desde fuera de la
red no lo va a resolver con esto, y conviene decírselo en la primera reunión.

## El disparador de compra

Nadie compra trazabilidad un martes tranquilo. La compra ocurre por una de dos
razones, y conviene decirlas porque definen el canal:

1. **Un incidente.** Una entrega disputada: el estudio dice que mandó el
   proyecto, el taller dice que llegó a medias, y ninguno de los dos puede
   probarlo. El costo de esa discusión, una sola vez, suele superar el precio
   del producto.
2. **Una obligación.** Un cliente, una aseguradora o una norma exige demostrar
   que un dato llegó íntegro y cuándo. La trazabilidad deja de ser comodidad y
   pasa a ser condición para facturar.

En los dos casos, quien firma no es el usuario que copia archivos: es el dueño
del estudio, el socio que responde por el trabajo, o el responsable de sistemas
del cliente que exige la evidencia. El producto se le vende a esa persona, y el
usuario la sufre o la agradece, pero no la compra.

Consecuencia para el diseño: el recibo tiene que poder mostrarse **a alguien que
no usa el producto**. Eso es lo que justifica la exportación a CSV y, más
adelante, a PDF. Un recibo que solo se lee dentro de la aplicación no sirve para
el caso que lo justifica.

## Lo que se vende

| Se vende | No se vende |
|---|---|
| "Sé qué llegó, cuándo, de quién y con qué hash" | "copio más rápido" |
| "No te llena el disco a mitad de la noche" | "tengo el protocolo más eficiente" |
| "Si se corta, sigue donde iba" | "funciona en cualquier red" |
| "Cada decisión del sistema está registrada" | "usa inteligencia artificial" |

## Lo que esto NO es

- No es una nube: no hay servidor nuestro en el medio.
- No es sincronización continua: es transferencia puntual, con principio y fin.
- No es un backup: no hay versiones ni retención histórica.
- No es una VPN ni un sistema de acceso remoto.
- No es una carpeta compartida más: la carpeta que administra es exclusiva del
  agente. Quien quiera una carpeta normal, usa una carpeta normal y no tiene
  recibo.

## La frase de una línea

> ZeroCopy Enterprises mueve datos entre dos equipos de la misma red y deja
> constancia firmada de que llegaron completos, sin llenar el disco del que
> recibe.
