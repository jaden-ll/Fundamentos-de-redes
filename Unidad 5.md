
**Red y host**:

Toda direccion tiene dos partes: la parte de red, igual para todos los equipos del grupo, y la parte de host, identifica a cada equipo

La direccion sola no dice donde termina una y empieza la otra.

**Direcciones publicas:**

Las direcciones publicas son unicas en todo Internet y las asigna el **proveedor de servicio** (ISP).

Un equipo con direccion publica es alcanzable desde internet; las privadas no

**Direcciones privadas:**
Se usan solo dentro de una red y no se enrutan en Internet: 10.0.0.0/8, 172.16.0.0/12 y 192.168.0.0/16. para salir a Internet usan  **NAT**

**Direcciones especiales**:

127.0.0.1 es el loopback (el propio equipo) y 169.254.0.0/16 es la asignacion automatica (**APIPA**) cuando falla el DHCP.

0.0.0.0/0 es la reuta predeterminada

**DIrecciones IPv4:**

Una direccion IPv4 tiene 32 bits escritos en 4 octetos decimales separados por puntos, como 192.168.1.10; una parte identifica la red y la otra el host.

**DHCP:**

El cliente obtiene su configuracion en cuatro pasos, **DORA; Discover, Offer, Request y Acknowledge**. el primer mensaje es un **broadcast**.

El servidor entrega, **IP, mascara, puerta de enlace y DNS**.

**Para que sirve?**

**DHCP:** (protocolo de configuracion de host) es un servicio que asigna direcciones IP automaticamente a los equipos de la red.

Evita configurar cada equipo a mano y los conflictos por direcciones duplicadas.

## Proceso DHCP (DORA)

| Mensaje | Acrónimo | Flujo | Destino (L3 / L2) | Función principal |
| :--- | :---: | :--- | :--- | :--- |
| **1. DHCP Discover** | **D** | Cliente $\rightarrow$ Servidor(es) | Broadcast (`255.255.255.255` / `FF:FF:FF:FF:FF:FF`) | El cliente busca servidores DHCP disponibles en la subred al no tener IP configurada (usa origen `0.0.0.0`). |
| **2. DHCP Offer** | **O** | Servidor $\rightarrow$ Cliente | Unicast o Broadcast | El servidor ofrece una configuración de red (IP disponible, máscara, *gateway*, DNS y tiempo de *lease*). |
| **3. DHCP Request** | **R** | Cliente $\rightarrow$ Servidor(es) | Broadcast (`255.255.255.255` / `FF:FF:FF:FF:FF:FF`) | El cliente acepta formalmente una oferta (indicando el servidor elegido con la opción 54) y descarta el resto. |
| **4. DHCP Ack** | **A** | Servidor $\rightarrow$ Cliente | Unicast o Broadcast | El servidor confirma la asignación, registra el *lease* y autoriza al cliente a usar la dirección IP. |

> [!note] Unicast vs. Broadcast en Offer y Ack
> Aunque el cliente aún no tiene la IP asignada durante el **Offer** y el **Ack**, el servidor suele enviarlos por **Unicast** apuntando a la MAC del cliente y a la IP ofrecida. Si el cliente activa el *Broadcast Flag* (porque su pila TCP/IP no acepta unicast sin interfaz configurada), el servidor responde por **Broadcast**.

### Mensajes adicionales del ciclo de vida
- **DHCP NAK:** El servidor rechaza la solicitud (ej. renovación de una IP que ya no corresponde a la subred).
- **DHCP Release:** El cliente libera voluntariamente su IP antes de que expire el *lease*.
- **DHCP Decline:** El cliente avisa al servidor que la IP ofrecida ya está en uso en la red (detectado vía *Gratuitous ARP*).

**Tiempo de concesion:**

La direccion se entrega en prestamo por tiempo de concesion (lease), no de forma permanente.

el cliente renueva a la mitad del tiempo; en windows, ipconfig/release libera la direccion e ipconfig/renew pide otra.

**El pool de direcciones**:

El servidor reparte direcciones de un POOl ( rango) y entrega con ellas la mascara, la puerta de enlace y el dns.

las direcciones fijas de servidores, impresoras y routers se excluyen del pool, o se reserva por la misma direccion mac.

**Actividad 5.1:**

|            | ¿Qué es?                                                                                  | ¿Para qué sirve?                                                                                                                                             |
| :--------- | :---------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Capa 2** | Es donde los dispositivos se hablan por su dirección física dentro de la misma red local. | Para mover datos de un dispositivo a otro dentro de la misma red sin hacerse bolas y detectando si algún dato llegó dañado.                                  |
| **Capa 3** | Es la capa de las direcciones IP y los routers.                                           | Para encontrar el mejor camino y mandar los datos de una red a otra hasta que lleguen a su destino final (es como tal lo que hace que funcione el internet). |
| **Capa 4** | Es la capa que controla la entrega de los datos                                           | Para asegurar que los datos lleguen completos y en orden o mandarlos rápido sin importar si se pierde algo en el camino                                      |
Actividad 5.2:

**UDP:**
El UDP son transferencias de datos no garantizados con encabezados de 8 bits, basicamente son videos en vivo, juegos en linea, o cualquier otro servicio que dependa de otro en tiempo real

**TCP:**
El TCP son trasnmisiones de datos mas lentos pero garantizados, datos estaticos como lo es google, o servicios que ya estan predefinidos anteriormente.


**Actividad 5.3:**

**DNS**

**Definición:** Es un sistema jerárquico y distribuido que traduce nombres de dominio legibles para las personas (como `google.com`) a direcciones IP numéricas, para que las computadoras puedan identificarse y comunicarse entre sí en la red.

**Ventajas:**

- Nos evita tener que memorizar direcciones IP numéricas.
    
- Permite cambiar la IP o el servidor físico sin tener que modificar el nombre del dominio.
    
- Facilita el balanceo de carga usando múltiples registros para repartir el tráfico.
    
- Su arquitectura distribuida y el uso de caché ayudan a evitar puntos únicos de falla y aceleran las consultas repetidas.
    

**Desventajas:**

- La resolución de nombres agrega un pequeño retraso antes de establecer la conexión si el dominio no está en caché.
    
- Por defecto transmite las consultas en texto plano, lo que lo hace vulnerable a ataques como envenenamiento de caché (_DNS spoofing_), intercepción o DDoS (por lo que requiere extensiones como DNSSEC o DoH).
    
- Los cambios en los registros dependen del tiempo de vida (TTL), así que las actualizaciones no se reflejan al instante en todo el mundo.
    

**HTTP vs HTTPS**

**Definición:**

- **HTTP (Hypertext Transfer Protocol):** Es el protocolo que se usa en la web para transferir datos (como HTML, JSON o imágenes) bajo un modelo cliente-servidor sin estado. Envía toda la información en texto plano por el puerto 80.
    
- **HTTPS (HTTP Secure):** Es la versión segura de HTTP. Cifra toda la comunicación usando el protocolo TLS (el sucesor de SSL) y funciona por defecto en el puerto 443.
    

**Ventajas (de HTTPS frente a HTTP):**

- **Confidencialidad:** Cifra los datos mientras viajan por la red, evitando que terceros puedan leer contraseñas, tokens o información personal.
    
- **Integridad:** Asegura que la información no sea modificada ni inyectada (por ejemplo, publicidad maliciosa) durante el trayecto.
    
- **Autenticación:** Usa certificados digitales emitidos por una Autoridad Certificadora (CA) para comprobar que el servidor realmente es quien dice ser.
    
- **Compatibilidad y posicionamiento:** Los navegadores actuales marcan los sitios HTTP como "No seguros" y bloquean funciones modernas (como geolocalización, Service Workers o HTTP/2 y HTTP/3) si la conexión no está cifrada.
    

**Desventajas (de HTTPS frente a HTTP):**

- **Mayor carga y latencia inicial:** La negociación criptográfica al inicio de la conexión (_TLS handshake_) consume un poco más de CPU y tiempo, aunque hoy en día casi no se nota gracias a TLS 1.3.
    
- **Gestión de certificados:** Obliga a tramitar, instalar y renovar certificados periódicamente; si uno caduca o queda mal configurado, los usuarios no pueden entrar al sitio.
    
- **Dificultad para inspeccionar tráfico:** Complica el monitoreo en redes corporativas o el almacenamiento en caché en proxies intermedios, ya que los datos van cifrados de extremo a extremo.


### Capa 6: presentación 
La capa de presentación prepara los datos para que el otro extremo  los entienda. Sus tres tareas principales son traducir formatos,comprimir y cifrar.

### Capa 7 : 

Traducción , comprensión y cifrado 

Traducir: convertir en un formato común (ASCII,Unicode,JPEG,PNG,MP4,JSON,XML)
Comprimir: enviar menos bits.Cifrar :proteger el contenido; hoy lo hace TLS , el candado de HTTPS.

https://web.whatsapp.com

**DNS de Google**:
Las direcciones principales del servicio gratuito de resolución de nombres [Google Public DNS](https://developers.google.com/speed/public-dns?hl=es-419) son **8.8.8.8** y **8.8.4.4**.

Direcciones IP

- **IPv4 primario:** `8.8.8.8`

- **IPv4 secundario:** `8.8.4.4`

**DNS de CloudFare:**

Puedes configurar estas direcciones en tu dispositivo o router para navegar más rápido y con mayor privacidad: 

- **Estándar (sin filtros):**
    - IPv4 primario: `1.1.1.1`
    - IPv4 secundario: `1.0.0.1`
