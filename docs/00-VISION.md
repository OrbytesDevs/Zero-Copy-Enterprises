# Visión y apuesta de valor

## El problema

Dos equipos en la misma red quieren pasarse una carpeta. Hoy pueden:

- compartir una carpeta por SMB, con permisos, cuentas y configuración;
- usar el "Compartir cerca" de Windows, lento y frágil;
- copiar por la red con el Explorador, sin reanudación ni verificación.

En los tres casos, cuando algo falla —y en Wi-Fi falla seguido— no queda
constancia de nada, y el que recibe no sabe si tiene espacio, ni si llegó
completo, ni quién le mandó qué.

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

No es el público de un servidor de archivos corporativo: ese ya tiene su
solución y no la va a cambiar por esto.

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

## La frase de una línea

> ZeroCopy Enterprises mueve datos entre dos equipos de la misma red y deja
> constancia firmada de que llegaron completos, sin llenar el disco del que
> recibe.
