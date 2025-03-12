![](https://i.pinimg.com/originals/4f/4d/e3/4f4de3984c162d25546554e997b1ce6e.png)

## ❀ Clase 12: 13 02 2025

La seguridad en profundidad es una estrategia de ciberseguridad que emplea múltiples capas de defensa para proteger datos y sistemas ante ataques. Su objetivo es evitar que un solo fallo de seguridad comprometa toda la infraestructura.

 ### Seguridad de Datos
Los datos deben protegerse en diferentes estados:
1. **En proceso**: Cuando los datos están en uso en memoria.
2. **En reposo**: Cuando los datos están almacenados en un dispositivo.
3. **En tránsito**: Cuando los datos se mueven de un punto a otro dentro de una red.

 ### Almacenamiento Seguro de Datos
Los datos en reposo pueden almacenarse en:
- Bases de Datos.
- Discos duros locales.
- Servidores en la Nube.
- Instalaciones físicas empresariales.

Para proteger estos datos se utilizan técnicas de encriptación:
- **Cifrado**: Conversión de datos en un formato ilegible sin una clave de descifrado.
- **Codificación**: Transformación de datos sin un propósito de seguridad (por ejemplo, Base64).
- **Hashing**: Proceso irreversible que convierte los datos en una longitud fija (Ejemplo: MD5, SHA-256, SHA-512).
  - SHA-256 es actualmente el mínimo recomendado para evitar vulnerabilidades.

La información personal identificable (PII) incluye:
- Datos biométricos.
- Nombre completo.
- CURP.
- NSS.
- INE.
- Información de tarjetas de crédito.

### Regulaciones de Protección de Datos
- GDPR (General Data Protection Regulation - UE): Normativa de la Unión Europea sobre privacidad y seguridad de datos.
- HIPAA (Health Insurance Portability and Accountability Act - EE.UU.): Protección de información médica.
- SOP (Standard Operating Procedures - EE.UU.): Procedimientos estándar de seguridad de datos.
- PCI DSS (Payment Card Industry Data Security Standard): Estándar para la protección de datos de tarjetas de crédito.

### Seguridad en Tránsito
Para proteger los datos en tránsito se recomienda:
- Cifrado de extremo a extremo (End-to-End Encryption).
- Protocolos de seguridad para la transferencia de datos:
  - SSL/TLS: Protocolo de cifrado para conexiones seguras en la web.
    - TLS 1.2 es la versión más segura actualmente recomendada.
  - Otros protocolos:
    - SMTPS: Seguridad en correos electrónicos.
    - LDAPS: Seguridad en autenticaciones de directorios.
    - DNSSEC: Protección contra ataques DNS.

Es fundamental asegurarse de que siempre se utilice la versión más segura de cada protocolo para evitar vulnerabilidades.

 Ataques Comunes y Prevención

Man-in-the-Middle (MITM)
Un ataque MITM ocurre cuando un atacante intercepta y manipula la comunicación entre dos partes sin que estas lo sepan. Proceso:

1. Engaña a los extremos de la comunicación haciéndose pasar por el otro.
2. Recibe la información transmitida.
3. La descifra, la almacena y la vuelve a cifrar antes de enviarla al destino final.

Prevención de MITM
- Usar cifrado seguro (TLS 1.2 o superior).
- Implementar autenticación mutua.
- Utilizar redes seguras y VPN.
Ataques a Servidores y Protección
Cuando un atacante accede a un servidor, suele pivotear (moverse lateralmente) para obtener control total del sistema. Algunas formas de proteger los servidores incluyen:
- Uso de conexiones seguras:
  - SSH: `ssh user@host -c` para conexión cifrada.
- Cambio de credenciales predeterminadas.
- Uso de firewalls y segmentación de redes.
- Análisis forense post-ataque: Se ejecuta el ataque en un entorno controlado para estudiar el comportamiento del intruso y mejorar medidas de seguridad.

## Mejores Prácticas en Seguridad de Datos
1. Usar protocolos seguros con estándares fuertes.
2. Renovar certificados de seguridad:
   - Los certificados SSL/TLS tienen una duración típica de 1 año y deben renovarse antes de su vencimiento.
   - Evita que los navegadores marquen el sitio como inseguro.
3. Proteger los datos en proceso:
   - Shredding: Eliminación segura de datos.
   - Zeroing: Sobrescritura de información para evitar recuperación.

PCIDSS: Es como un estandar de proteccion de los datos de las tarjetas de credito 

![](https://i.pinimg.com/originals/4f/4d/e3/4f4de3984c162d25546554e997b1ce6e.png)

## ❀ Clase 13: 26 02 2025

Se trabajo de forma independiente en el salón

![](https://i.pinimg.com/originals/4f/4d/e3/4f4de3984c162d25546554e997b1ce6e.png)

## ❀ Clase 14: 03 03 2025

Fue día festivo por lo que no hubo clases.

![](https://i.pinimg.com/originals/4f/4d/e3/4f4de3984c162d25546554e997b1ce6e.png)

## ❀ Clase 15: 05 03 2025
No pude asistir debido a conferencia.

![](https://i.pinimg.com/originals/4f/4d/e3/4f4de3984c162d25546554e997b1ce6e.png)

## ❀ Clase 16: 10 03 2025

No pude ir a clase ya que por indicación de los juzgados familiares me tuve que presentar para unas pruebas psicologicas.

![](https://i.pinimg.com/originals/4f/4d/e3/4f4de3984c162d25546554e997b1ce6e.png)

## ❀ Clase 17: 12 03 2025

El web client es un software que nos facilita la navegación, usualmente son los sistemas de busqueda (Edge, Mozilla, Chrome, etc)

a nivel de lineas de comandos un web client es (curl, wget, lines, lynk) es un navegador a modo texto, hace lo mas posible para mostrarse como en la pagina web pero con puros caracteres ignorando los comandos de html de diseño

en SSLT TLS las mejores versiones o las aprobadas por seguridad es 1.2 y 1.3.

Un web server es aquel que nos permite montar nuestro servidor y poder utilizar el protocolo HTTP en pocas paabras es el servicio

La aplicacion web es aquel que ve el usuario, es lo que se sirve aqui se guarda la logica 

Errores:
100 --> problemas de información
200 --> Esta bien en el web server y web applications por lo que podria ser a nivel usuario
300 --> redirección, es un error en como esta la redirrecion HTTP -> HTTPS
400 --> es un problema a nivel de aqplicacion, si no tienes autorizacion para el uso de un recurso o hace falta uno.
500 --> es un problema en la arquitectura

**3 way Hand Shake** es una secuencia de tres segmentos TCP intercambiados entre un cliente y un servidor para establecer una conexión de extremo a extremo a través de una red IP no confiable. 

Hay una forma de ataque con el 3 vay hand shake que basicamente es hacer demasiados inicios de conversacion hasta tirar el servicio por quedarse sin recursos.
 