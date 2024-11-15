# Laboratorio #3 Redes y Comunicación de datos
## 1. Introducción
La información ha sido durante mucho tiempo uno de los más grandes activos que ha existido ya que puede significar una ventaja comercial o estratégica y la forma de almacenar estos datos antes era en hoja y grandes archivadores físicos, pero desde que llego la era del internet el como compartimos y guardamos la información ha cambiado un poco ya que hoy en día las grandes empresas no usan gigantescos archivadores para almacenar toda la información que manejan, ya que estos los guardan en un servidor al cual se le llama la nube, en la nube las grandes empresas pueden almacenar grandes cantidades de datos a los cuales pueden acceder en cualquier momento y cualquier lugar ahorrándoles el costo que conllevaría almacenar físicamente toda la información.

A pesar de que ahora es más fácilmente almacenar y compartir la información, otro problema se alzó, y este fue el tema del agotamiento de las IPs, este problema se comenzó a analizar en los 90 el cual resulto el desarrollo de IPv6 el cual buscaba resolver el agotamiento de las IPv4. Aunque la solución fue efectiva, la implementación de IPv6 a sido lenta ya que según un estudio del 2023 solo el 39% del mundo a implementado IPv6, a causa de esto surgió un problema el cual fue ¿Cómo comunicar las redes IPv4 con las redes IPv6?, ya que no se podían intercambiar paquetes entre estas dos redes con diferentes versiones del protocolo de internet se idearon diferentes estrategias para esto y como resultado se presentaron 3 diferentes soluciones las cuales fueron los métodos, tunneling, translating y dual-stack. [1][2][3]

El tunneling es una técnica que permite encapsular paquetes de datos de por ejemplo una red que nativamente es IPv6 dentro de un paquete de una red IPv6; Translating consiste en traducir una IPv6 a una IPv4 y viceversa; El dual-stack es una técnica donde las dos IPv4 y IPv6 coexisten en una misma red, en otras palabras una red tiene tanto la IPv4 como la IPv6. [2]

Entendido lo anterior en este laboratorio se va a explicar como construir una red empresarial usando alguno de los tres métodos anteriormente mencionados para comunicar la red empresarial con otra red LAN con una versión IP diferente.

## 2. Montaje
### 2.1 Elementos de red
![image](https://github.com/user-attachments/assets/5543c991-9e2f-4051-b7d4-da2cfb8aa7d2)

_Figura 1. Topología de red_

Intranet Bogota

![image](https://github.com/user-attachments/assets/deffd0ff-0156-45fb-b380-4009f319202b)

_Figura 2. Intranet Bogota_

1.  Nodos intermedios:
    * 3 Switch - Capa 2
    * 1 Router - Capa 3
2. Nodos terminales:
   * Servidor
   * 4 Desktop
   * 2 Impresoras 

DMZ

![image](https://github.com/user-attachments/assets/fff287a5-fda4-49f2-a59b-d46b0ad671cf)

_Figura 3. DMZ_

1.  Nodos intermedios:
    * 1 Switch - Capa 2
    * 1 Router - Capa 3
2. Nodos terminales:
   * 3 Servidores

Intranet MAD

![image](https://github.com/user-attachments/assets/5bd9e7e5-dea9-4944-b157-6ad9986dbbe9)

_Figura 4. Intranet MAD_

1.  Nodos intermedios:
    * 2 Switch - Capa 2
    * 1 Multilayer Switch - Capa 3
    * 1 Router- Capa 3
2. Nodos terminales:
   * 4 Desktop
   * 2 Impresoras 

Internet IPv4

![image](https://github.com/user-attachments/assets/71014ba6-733f-4e89-bab2-edbd0c1459a1)

_Figura 5. Internet IPv4_

1.  Nodos intermedios:
    * 4 Router - Capa 3

### 2.2 Sala de redes

![image](https://github.com/user-attachments/assets/85a72074-a26c-40b6-b21c-aeea3e3c831d)

_Figura 6. Sala de Redes_

![image](https://github.com/user-attachments/assets/150c7e4d-3817-4c77-a32c-614e5536bcb9)

_Figura 6. Rack_

En la _Figura 6. Rack_ se encuentran los siguientes dispositivos

RACK 1
* Switch Red Unisabana
* SW_DMZ
* Patch Panel A
* Patch Panel B
* Patch Panel C
* R1_BOG (Router)
* SW_Intranet
* Patch Panel - Interconexion 1
* Web server
* DNS Server
* Tracker Server

RACK 2
* ISP_BOG (Router)
* SW2_Intranet
* Patch Panel - Interconexion 2

RACK 3
* ISP_FL
* ISP_Net
* SW3_Intranet
* Patch Panel - Interconexion 3
* DHCP Server

RACK 4
* SW4_Intranet
* SW5_Intranet
* Multilayer Switch
* R2_Esp
* ISP_Esp
* Patch Panel - Interconexion 4

No todos los elementos que estan en el rack fueron utilizados en este proyecto como fue el caso del patch panel A y el Switch Unisabana. se uso el Patch Panel B el cual se uso para este proyecto

![image](https://github.com/user-attachments/assets/0ca3a178-1971-4157-a003-f4a4f96de3d1)
![image](https://github.com/user-attachments/assets/ac63c70b-2fc6-4fc0-97b3-01e0a55adc1c)
![image](https://github.com/user-attachments/assets/9aca4ac7-b9f6-4e68-ac58-c7429a0aade2)

_Figura 7. Conexiones_

### 2.3 Tipología

En este proyecto a diferencia del primer proyecto solo se usaron 2 tipologías de red LAN y WAN, siendo las redes LAN INTRANET_BOG, INTRANET_MAD, y DMZ, y la red WAN de Internet que como si conectaba todas la redes para hacer posible su comunicación.

![image](https://github.com/user-attachments/assets/8b779a86-6607-4536-882e-957ca896ac09)

_Figura 8. VLAN INTRANET BOG_

![image](https://github.com/user-attachments/assets/5a91d57d-c7b0-43ce-90a4-cc6ccf8c0ee7)

_Figura 9. VLAN INTRANET MAD_

En este proyecto también se hizo uso de las redes VLAN, que es la subdivisión de una red VLAN, las redes VLAN se hicieron en las redes INTRANET_BOG y INTRANET_MAD, la distribución de las redes VLAN se ilustran en las figuras _Figura 8. VLAN INTRANET BOG_ y _Figura 9. VLAN INTRANET MAD_.

#### 2.3.1 Subneteo

Como se explico en la sección anterior, se van a necesito hacer unas cuantas VLAN para las redes Intranet Bogotá y Intranet Madrid.

Para las VLAN de Intranet Bogota se tenia el siguiente espacio de direccionamiento 2001:1200:A13::/48.

El subneteo en IPv6 es mucho mas sencillo de hacer logicamente en IPv6 que en IPv4; para hacer subneteo en IPv6 se tiene que tener en cuenta algo y es la estructura de IPv6.

![image](https://github.com/user-attachments/assets/42c256e2-b615-46f2-a69b-4c665299ecd2)

_Figura 10. Estructura IPv6_[11]

Como se puede observar en la _Figura 10. Estructura IPv6_, la IPv6 esta dividida en 3 partes, la parte del prefijo de enrutamiento global, la parte de las subredes, y por ultimo la ID de Interfaz, donde ese ultimo son para asignar las IPv6 a los dispositivos conectados a la red.

Ahora para la intarnet Bogota se necesitaron 4 VLAN, la VLAN Guest, la VLAN Internal, La VLAN server, print y por ultimo la VLAN nativa.

Como se había dicho anteriormente la asignación de las VLAN en IPv6 es mas fácil que en IPv4 ya que en IPv6 tenemos un espacio específicamente para la asignación de subredes, que es en el cuarto hextecto, para separar un subred simplemente se le aumentan los valores para cambiar entre subredes, por ejemplo

2001:1200:A13:0::/64 VLAN 1

2001:1200:A13:1::/64 VLAN 2

Ya esas dos son dos subredes diferentes, y se puede ir aumentando hasta F, ya IPv6 trabaja en el sistema hexadecimal, ahora como se puede observar el numero que antes era 48 cambio a 64 y eso es porque ahora se esta usando el 4 hexteto, ahora la cantidad de subredes que se pueden hacer de este espacio de direccionamiento es de 4^16, que es la misma cantidad de direcciones que hay en IPv4.

Ahora las subredes que se seleccionaron fueron las siguientes

2001:1200:A13:0::/64 VLAN 1

2001:1200:A13:1::/64 VLAN 2

2001:1200:A13:2::/64 VLAN 3

2001:1200:A13:3::/64 VLAN 4

2001:1200:A13:4::/64 VLAN 5

2001:1200:A13:5::/64 VLAN 6

2001:1200:A13:6::/64 VLAN 7

2001:1200:A13:7::/64 VLAN 8

se selecciono la VLAN 1, para Guest, la VLAN 2 para internal, la VLAN 3 para Server, Print y por ultimo la VLAN 4 para Native.

Ahora para la intranet Madrid se tenia el siguiente espacio de direccionamiento, 2001:1200:B23::/48.

Entonces con el mismo procedimiento que se hizo con la intranet Bogota, se hizo la seleccion para las VLAN Guest, Internal, Server Print y Native de la intranet Madrid.

Dando como resultado las siguientes subredes

2001:1200:B13:0::/64 VLAN 1

2001:1200:B13:1::/64 VLAN 2

2001:1200:B13:2::/64 VLAN 3

2001:1200:B13:3::/64 VLAN 4

2001:1200:B13:4::/64 VLAN 5

Se elijiero respectivamente La VLAN 2 para GUEST, la VLAN 3 para INTERNAL, la VLAN 4 para Server, Printer y la VLAN 5 para NATIVE.

Ahora se necesito también hacer subneteo a la IP para los router ya que estos trabajan bajo IPv4 y necesitamos una conexión de punto a punto entre los router así que se necesitaron un total de 5 subredes con 2 IPv4 disponibles para la conexión punto a punto del espacio de direccionamiento 193.0.3.0/24.

Ya que se necesitaron 2 IPv4 disponibles, se convirtió ese numero a bits lo cual dio el siguiente resultado:

2 = 10 

Solo se necesito un total de 2 bits de la red; nuestra mascara de subred es 255.255.255.0 y si cuando se paso a bits dio el siguiente resultado:

255.255.255.0 = 11111111.11111111.11111111.00000000

y ya que solo se necesitan 2 bits la nueva mascara de red fue la siguiente

255.255.255.252. 11111111.11111111.11111111.11111100

y los incrementos entre subredes fue de 4 dando las siguientes subredes para las conexiones punto a punto.

193.0.3.0/30. -> 193.0.3.3/30.

193.0.3.4/30. -> 193.0.3.7/30.

193.0.3.8/30. -> 193.0.3.11/30.

193.0.3.16/30. -> 193.0.3.19/30.

Las IPv4 resultantes fueron las 5 IPv4 que se usaron en las conexiones punto a punto entre los router.

Ahora para la el subneteo de la red DMZ y ISP_BOG se uso el espacio de direccionamiento 2001:1200:C13::/48

donde se le asigno el espacio de direccionamiento DMZ la subred 2001:1200:C13::/64 y para el enlace con ISP_BOG se asignaron las siguientes espacios de direccionamiento

2001:1200:C13:1::/64 -> enlace

2001:1200:C13:2::/64 -> Túnel

Para poder hacer tunneling se necesita que uno de los ISP_BOG sea dual stack para hacer eso.

Ahora para el enlace de ISP_ESP se uso el siguiente espacio de direccionamiento 2001:1200:D23::/48 se dividió de la siguiente manera para el enlace y el túnel:

2001:1200:D23::/64 -> Enlace

2001:1200:D23:1::/64 -> Tunel

Ahora por ultimo para el Loopback se tenia la IPv6 2001:1200:E23::/48 que es de uso para los router mas críticos, y se asignaron de la siguiente forma

Router R1_BOG -> 2001:1200:E23::1/128

Router R2_ESP -> 2001:1200:E23::2/128

Y ya el proceso de Subneteo ya estaría completo, ahora para configurar esto se vera en la siguiente sección, pero la tabla de Subneteo quedo de la siguiente forma:

![WhatsApp Image 2024-11-14 at 11 57 11_6ba465eb](https://github.com/user-attachments/assets/b22cd74e-0d27-4acc-9746-5d9c319f90a4)

_Figura 10. Tabla de subneteo_

#### 2.3.2 Direccionamiento

Teniendo en cuenta el subneteo realizado y la asignación de VLANs a los dispositivos en la red empresarial que se puede observar en la Figura 1., se procedió a hacer la asignación de los protocolos de internet. En el caso de la internet, debido a que funciona con el protocolo IPv4 se hizo la asignación de direcciones IPv4 y máscaras de subred en la interfaces necesarias de los routers. Por otro lado, para los demás dispositivos e interfaces de la red que se encuentran fuera de la internet se hicieron asignaciones dinámicas y estáticas del protocolo IPv6. Estas asignaciones incluyeron las direcciones IPv6 con su prefijo, puertas de enlace predeterminadas y dirección IPv6 del servidor DNS en donde fuera pertinente. Sin embargo, antes de hacer estas asignaciones en la simulación de Cisco Packet Tracer, se realizo una tabla de direccionamiento con toda la información, con el fin de planear con anterioridad y tener la información organizada para evitar posibles errores a la hora de configurar los dispositivos. 

![WhatsApp Image 2024-11-14 at 13 13 05_f56c63fb](https://github.com/user-attachments/assets/258bd3b2-1a27-48d2-97e3-a48aeab38a39)
![WhatsApp Image 2024-11-14 at 13 13 34_3c07c12f](https://github.com/user-attachments/assets/a19220a5-4563-4bac-8274-fa28eab2e6d9)

_Figura 11. Tabla de direccionamiento_

Vale la pena aclarar que los únicos dispositivos que se configuraron con protocolos de asignación dinámica fueron todos los nodos terminales, exceptuando los servidores, lo cuales debían tener una dirección IP conocida para poder acceder a ellos. Para la asignación dinamica se utilizó Stateless SLAAC con servidor DHCP debido a que, por un lado, no era necesario llevar una trazabilidad de la asignación de direcciones IPv6 y por otro, era algo fundamental poder asignarles puertas de enlace predeterminadas y direcciones IPv6 del servidor DNS a los dispositivos. Por esta razón, estos dispositivos no tienen una dirección IPv6 asignada sino que tienen un mensaje como "Asignación_dinámica VLAN #". Aunque los prefijos, las puertas de enlace y direcciones de DNS sean constantes, las direcciones IPv6 no lo son. 

## 3. Configuración y verificación

### 3.1 Configuración básica

Para la configuración básica, en primer lugar, para los switches y routers se siguió la lista de pasos propuesta en las notas de clase que se observa a continuación. [4]

![image](https://github.com/user-attachments/assets/a4726b58-7bbb-404a-a30e-cfb513aa09bc)

_Figura 12. Pasos para configuración básica de switches y routers_

En segundo lugar, a los servidores se les asignó de manera estática sus direcciones IPv6, prefijos, puertas de enlace predeterminadas y dirección IP del servidor DNS, las cuales se habían establecido con anterioridad en la tabla de direccionamiento.

Como tercer y ultimo paso de la configuración básica, se activo la asignación automática de los demás nodos terminales para que recibieran esta misma información pero de manera dinámica como ya se explicó anteriormente.

#### 3.1.1 Configuración básica de switches y routers

Para hacer la configuración básica de los switches, routers y multilayer switch, se utilizó la pestaña de CLI (_Command Line Interface_) para asignarle a los dispositivos un hostname, una contraseña de consola, una contraseña de Telnet, una contraseña de Enable, un banner y una puerta de enlace predeterminada. Así mismo, en los routers también se activaron las interfaces necesarias y se les asignaron las direcciones IP y prefijos o máscaras de subred. Para llevar esto a acabo se utilizaron comandos como los que se ven a continuación. [4]

enable

conf t

hostname "Nombre"

enable secret Cisco1

line console 0

password Cisco1

login

line vty 0 15

login

exit

banner motd #Soy el dispositivo "Nombre"#

ipv6 unicast-routing

in range fa0/1-24

no shutdown

**Para configurar la puerta de enlace en switches y multilayer switch:**

sdm prefer dual-ipv4-and-ipv6 default

do reload

ipv6 route ::/0 2001:1200:B23:4::1

**Para routers:**

interface Se0/0/0

no shutdown

ipv6 add 2001:1200:C13:1::1/64

**Para guardar la configuración:**

copy running-config startup-config

Vale la pena aclarar que el comando ipv6 unicast-routing y el comando sdm prefer dual-ipv4-and-ipv6 default para los switches son pertinentes para poder utilizar con total tranquilidad y libertad el protocolo IPv6 en estos dispositivos. Además, adjunto a la tarea se encuentra un archivo con las configuraciones más detalladas de cada uno de estos dispositivos. [5]

#### 3.1.2 Configuración básica de hosts

Para la configuración básica de los computadores personales y las impresoras simplemente se activó la asignación dinámica como se ve en la Figura 13. para que eventualmente, al momento de hacer la configuración del stateless SLAAC con DHCP, estos dispositivos pudieran recibir automáticamente toda la información necesaria. Este proceso se llevó a cabo en la pestaña de desktop, dentro de la aplicación de IP Configuration y dentro de la sección de IPv6 configuration.

![image](https://github.com/user-attachments/assets/84f49b6b-83c6-4145-9e19-03db0fbc0173)

_Figura 13. Configuración básica de computadores e impresoras_

#### 3.1.3 Configuración básica servidores

Por otro lado, para configurar todos los servidores de la red, se les hizo una asignación estática, por lo que en la misma pestaña, aplicación de configuración para IPv6 que los demás hosts, en vez de activar la asignación dinámica, simplemente se realizó la asignación previamente definida en la tabla de direccionamiento, como se puede observar a continuación.

![image](https://github.com/user-attachments/assets/a0b680cc-9870-4df3-adbc-7d132d1e9e7e)

_Figura 14. Configuración básica de servidores_

### 3.2 Configuración avanzada

#### 3.2.1 Configuración avanzada stateless SLACC con servidor DHCP

Como ya se explicó anteriormente en el inciso 2.3.2 de direccionamiento, se eligió el método de stateless SLACC con servidor DHCP para hacer la asignación dinámica para los dispositivos que lo necesitaran. Esto con el fin de que los disposit5ivos fueran capaces de acceder al servicio DNS mientras que la dirección IPv6 se asigna con SLAAC utilizando EUI64, el cual es un proceso que genera la dirección IPv6 a partir de la dirección MAC. [2]

En los routers R1_BOG y R2_ESP se configuraron los DHCP pools para cada VLAN únicamente con la dirección del servidor DNS y el nombre del dominio como se ve en la siguiente imagen.

![image](https://github.com/user-attachments/assets/f082cf37-a799-423d-b44e-52d0474e7333)

_Figura 15. DHCP pools R1_BOG_

![image](https://github.com/user-attachments/assets/53c2e1c0-70bd-4f04-89cd-e240df06befd)

_Figura 16. DHCP pools R2_ESP_

Estas configuraciones luego se asignaron a las interfaces de las VLANs correspondientes.

#### 3.2.2 Configuración avanzada servidores web y DNS

Además de las configuraciones básicas de los servidores, fue necesario activar los servicios indicados en cada uno de ellos para cumplir con los requerimientos de este proyecto. En el servidor web, por un lado se activaron los servicios de HTTP y HTTPS en la pestaña de Services del servidor y dentro del File Manager, se modifico el archivo index.html para que se mostrará la pagina web creada para mostrar en la simulación. Esta configuración se ve a continuación.

![image](https://github.com/user-attachments/assets/5830cf37-ca01-4a4c-9aeb-aec50f269c43)

_Figura 17. Configuración avanzada del servidor web_

Por otro lado, en el servidor DNS se activó el servicio de DNS en la misma pestaña de Services y se creó el nombre del dominio como se puede observar en la siguiente imagen.

![image](https://github.com/user-attachments/assets/46105482-384f-4061-9607-72a697371f37)

_Figura 18. Configuración avanzada del servidor DNS_

### 3.3 Configuración de protocolos

#### 3.3.1 Configuración protocolo de Tunneling

En el contexto en el que ocurre el proyecto, las intranets de Bogotá y de Madrid se interconectan completamente a través de la internet que esta totalmente implementada en IPv4. Debido a que hoy en día es una época de transición de IPv4 al nuevo y mejorado IPv6, existen diferentes estrategias de migración para que ambos protocolos puedan coexistir en las redes informáticas. Los protocolos que existen para esto son Dual Stack, en el que los dispositivos de red manejan IPv4 e IPv6 a la vez, Tunneling, en el que dos o más redes IPv6 se pueden interconectar a través de una red IPv4, y Translators, en el cual una red totalmente IPv4 se puede comunicar con una red totalmente IPv6 con la ayuda de un traductor (parecido a como funciona NAT en IPv4 para hacer traducciones entre direcciones privadas y públicas). [2]

Para este proyecto se decidió implementar la estrategia de Tunneling debido a que, por su funcionamiento, es la que más se ajusta al requerimiento de la red para poder comunicar las dos intranets IPv6 a través de la internet IPv4. Este protocolo funciona encapsulando paquetes IPv6 en paquetes IPv4 para permitir el transporte del mismo a través de la internet. Sin embargo, para el funcionamiento de un túnel también se tuvo que implementar Dual Stack en unos de los routers. [2]

Para hacer la configuración del túnel, en primer lugar se identificaron los routers de los bordes, en este caso ISP_BOG e ISP_ESP, los cuales serían las entradas y salidas del túnel. Por esta razón, estos dos routers fueron los que debían soportar Dual Stack, ya que por un lado estan conectados a la red IPv6 y por otro a la red IPv4. Además, ahi es en donde debe ocurrir el encapsulamiento del paquete IPv6. En estos dos routers se creo una interfaz de Tunnel0, al cual se le asignó una dirección IPv6 (mostradas en la tabla de direccionamiento), una interfaz de origen, una dirección IPv4 de destinó y finalmente se activó el modo ipv6ip. Se puede ver un ejemplo de esta configuración en los routers en la siguiente imagen. [6]

![image](https://github.com/user-attachments/assets/62f92983-c2b1-46ed-9400-3947f9aa13af)

_Figura 19. Configuración protocolo Tunneling_

El túnel se configuró como un túnel manual en el que se asignaron de forma estática los puntos de origen y destino para poder tener más control y seguridad sobre el tráfico que pasa a través del túnel. De esta manera se puede asegurar que los datos sean transportados de un lado a otro con una mayor eficiencia y más confiabilidad. 

#### 3.3.2 Configuración protocolo EIGRPv6

Se encontraron dos desafíos en el planteamiento de este proyecto para la parte del enrutamiento a través de la internet. Por un lado, era necesario utilizar protocolos tanto para IPv4 como para IPv6, pero además, uno de los requerimientos del proyecto buscaba que pudieran coexistir dos protocolos de enrutamiento diferentes dentro de la misma red. Por esta razón, se utilizaron tres protocolos, entre ellos el EIGRPv6, que se explica en esta sección. 

El protocolo de enrutamiento EIGRPv6 se aplicó en todas las interfaces del router R1_BOG y en todas las interfaces del R2_ESP pero al mismo tiempo, también se implemento en las interfaces de los routers ISP_BOG e ISP_ESP que se conectan con los routers R1_BOG y R2_ESP respectivamente. EIGRP es un protocolo que utiliza el algoritmo distance vector para encontrar la mejor ruta y es ideal para redes o partes de la red relativamente simples. Esto se debe a que por una parte, este protocolo tiene una configuración más simple y rápida, por lo que se enfoca en cosas más simples como optimizar el tráfico, sin tener otros factores a tomar en cuenta como por ejemplo, las áreas de OSPF. Por estas razones, se eligió el protocolo EIGRPv6 para esta sección de la red que es un poco más simple que la parte de la internet. [6]

Para hacer la configuración del protocolo simplemente se le asignó un identificador a cada uno de los routers en donde se configuró y se activó con el comando no shutdown. Después se procedió a aplicar el protocolo en cada una de las interfaces establecidas anteriormente.

![image](https://github.com/user-attachments/assets/f092e5ef-bdb6-444f-8125-348e3f45fc6d)

_Figura 20. Configuración protocolo EIGRPv6_

#### 3.3.3 Configuración protocolo OSPFv2 y OSPF

Para cumplir con el requerimiento de coexistencia entre dos protocolos de enrutamiento diferentes, se aplicó el protocolo OSPFv2 en las interfaces del túnel de los routers ISP_BOG e ISP_ESP. Esto se hizo ya que el protocolo OSPF es más adecuado para redes más grandes o complicadas debido a que, aunque pueda demorarse más en converger por lo que utiliza el algoritmo de Dijkstra, tiene una alta escalabilidad y un control más detallado. [8]

En el caso de IPv6, el protocolo OSPFv2 se configura nuevamente asignándole un identificador al router y luego asignando el protocolo a las interfaces de los routers que lo deber utilizar. Sin embargo, una diferencia con la configuración de EIGRPv6 es que, en este caso, al asignar el protocolo a una interfaz, también se debe determinar el área a la cual va a pertenecer. Los comandos para esta configuración se pueden ver en la siguiente imagen.

![image](https://github.com/user-attachments/assets/4ec78f90-fd86-4ba4-992a-d26c003a97e2)

![image](https://github.com/user-attachments/assets/b13cb008-f0ae-42b2-b9d2-6fba76edacc5)

_Figura 21. Configuración protocolo OSPFv2_

Por otro lado, en la internet que esta configurada completamente en IPv4 se configuró el protocolo OSPF, por las mismas razones que ya se dieron al comienzo de esta sección. Sin embargo, la configuración del protocolo OSPF difiere un poco del protocolo OSPFv2. En el caso de IPv4, el protocolo no se tiene que asignar a ninguna interfaz en especifico sino que dentro de la misma configuración se le dice a través de cuales interfaces debe funcionar según sus direcciones IP. Esto se puede ver más claramente en la Figura 22.

![image](https://github.com/user-attachments/assets/f8b83f4d-cf3c-4f2c-aae2-1ab6a8b77444)

_Figura 22. Configuración protocolo OSPF_

#### 3.3.4 Redistribución

Debido a que en la parte de la red que funciona con el protocolo de red IPv6 se estan utilizando dos protocolos de enrutamiento diferentes (EIGRPv6 y OSPFv2) fue necesario también implementar una redistribución para que ambos protocolos pudieran funcionar al mismo tiempo. La redistribución logra que los dos protocolos coexistan intercambiando la información de enrutamiento entre ellos y traduciéndola a las métricas de cada uno respectivamente. Esto se debe configurar en ambos protocolos dentro de los routers ISP_BOG e IPS_ESP como se ve a continuación.

![image](https://github.com/user-attachments/assets/1530ce0d-4d7d-4b93-ae4c-5040f4fa570c)

_Figura 23. Configuración redistribución_

#### 3.3.5 Configuración protocolo SNMP

El último protocolo que se configuró fue el SNMP para permitir la gestión de las intranets de Bogotá y de Madrid. Para hacer la configuración de este protocolo de gestión se activaron las comunidades de "read only" y "read write" de SNMP en los routers R1_BOG y R2_ESP con los siguientes comandos:

snmp-server community public RO

snmp-server community private RW

Después, se debe activar el protocolo en los dispositivos que se quieran administrar también, es decir en todos los computadores personales. El procedimiento para hacer esta configuración consiste en entrar a la aplicación de MIB browser en el Desktop de cada computador y una vez ahí adentro, entrar en la opción de "Advanced..." para ingresar la dirección IPv6 del la puerta de enlace para ese computador, el puerto, los nombres de la comunidades "read only" y "read wite" (asignados antes en el router) y la versión del protocolo SNMP. Una vez habiendo ingresado esta configuración se puede seguir la ruta que se observa en la Figura 25. para utilizar los comandos set y get. [9]

![image](https://github.com/user-attachments/assets/450a8501-1a67-442a-8515-e904b45d1eda)

_Figura 24. Configuración protocolo SNMP_

![image](https://github.com/user-attachments/assets/494b8c55-109b-4681-8f08-015e10911cc2)

_Figura 25. Uso del protocolo SNMP_

#### 3.3.6 Access lists

Algunos de los requisitos del proyecto consistían en limitar los dispositivos que pueden utilizar el protocolo SNMP y cuales dispositivos pueden utilizar https y cuales http. Para poder limitar el tráfico que entra y sale de algunos dispositivos fue necesario crear access lists en los routers R1_BOG y R2_ESP y luego asignar las listas a unas interfaces en especifico. Las listas de acceso configuradas en cada uno de los routers se hicieron con el fin de que, en ambas intranets, los dispositivos que hacen parte de la subred Internal pudieran utilizar los protocolos https y SNMP pero no http, y los que hacen parte de la subred Guest pudieran utilizar http pero no https ni SNMP. Las listas se pueden ver a continuación. [10]

![image](https://github.com/user-attachments/assets/f8278bde-5500-4c82-8381-4bb97b26c238)

_Figura 26. Access list R1_BOG_

![image](https://github.com/user-attachments/assets/91642455-ebfd-48aa-9c32-39a9f7d148d9)

_Figura 27. Access list R2_ESP_

En el router R1_BOG, se les asignó la lista de acceso BOG1 a las interfases Fa0/0.2 y Fa0/0.3 y en el router R2_ESP, se les asignó la lista de acceso BOG1 a las interfases Fa0/0.2 y Fa0/0.3.

### 3.4 Creación y configuración de la solución "Tracker"

En este proyecto requería dar un solución Tracker el cual consistía en desarrollar un programa llamado "Tracker App" el cual consistía en monitorizar la temperatura y velocidad de reloj del procesador donde las mediciones de temperatura y velocidad de reloj son generadas aleatoriamente dentro de un rango de 30°C y 50°C, y 3.5 GHz y 4.0 GHz, estos números generados aleatoriamente se tenían que enviar por medio de la librería socket al server a una aplicación llamada "Tracker Replay", y el código que dio como resultado fue el siguiente

CLIENT (PC4) Tracker App

import socket
import random
import time

TCP_IP = '2001:1200:C13::4'  # Dirección IPv6 del servidor
TCP_PORT = 5005  # Puerto del servidor
BUFFER_SIZE = 20

s = socket.socket(socket.AF_INET6, socket.SOCK_STREAM)
s.connect((TCP_IP, TCP_PORT))  # Conectar al servidor

while True:
    numero1 = random.randint(30, 60)
    numero2 = round(random.uniform(3.5, 4), 2)
    Message = numero1, numero2
    data = Message.encode('utf-8')

    s.send(data)  # Enviar mensaje
    s.recv(BUFFER_SIZE)  # Recibir respuesta (echo)
    time.sleep(1)

s.close()


Server (Tracker Server) Tracker Replay

#!/usr/bin/env python
import socket

TCP_IP = '2001:1200:C13::4'  # Dirección IPv6 del servidor
TCP_PORT = 5005  # Puerto en el que el servidor escuchará
BUFFER_SIZE = 20

s = socket.socket(socket.AF_INET6, socket.SOCK_STREAM)
s.bind((TCP_IP, TCP_PORT))  # Bind a la IP y puerto del servidor
s.listen(1)


conn, addr = s.accept()
print(addr)

while True:
    data = conn.recv(BUFFER_SIZE)
    if not data:
        break
    print(data)
    conn.send(data)  # Enviar de vuelta (echo)

conn.close()


Cabe recalcar que este código se tenia que ejecutar en el también de cisco packet tracer en el apartado de programming de el PC4 y el Tracker Server.

### 3.5 Verificación

#### 3.5.1 Verificación routers y switches

Para hacer una verificación general de la configuración de los routers, switches y multilayer switch, nuevamente se ingresó al CLI de cada uno de los dispositivos y se ejecutó el comando "show running-config" el cual muestra la configuración completa incluyendo interfaces, protocolos, listas de acceso, entre otros. A continuación se pueden observar ejemplos de como se ven las configuraciones de un router un switch y el multilayer switch.

![image](https://github.com/user-attachments/assets/48d1cbbe-6405-46e6-b8bb-9a4f17788349)

_Figura 28. Verificación general de un router_

![image](https://github.com/user-attachments/assets/ffcfda9d-7c17-4372-be81-51cac00e8ee1)

_Figura 29. Verificación general de un switch_

![image](https://github.com/user-attachments/assets/f723c40d-2bfe-483d-81c7-a92686f18a54)

_Figura 30. Verificación general de un multilayer switch_

Los resultados de estas configuraciones se compararon despues con la tabla de direccionamiento para comprobar que todo estuviera correcto.

#### 3.5.2 Verificación stateless SLAAC con servidor DHCP

La verificación del protocolo de asignación dinámica de stateless SLAAC con servidor DHCP se hizo revisando detalladamente la configuración IP de cada uno de los dispositivos utilizaban ese servicio. Se revisó que cada host perteneciera a la VLAN correcta y que tanto el prefijo, la puerta de enlace y la dirección del servidor DNS estuvieran bien también. A continuación se ve un ejemplo de la verificación realizada.

![image](https://github.com/user-attachments/assets/996cd752-3acc-4549-9d9a-feaed3640c15)

_Figura 31. Verificación información de direccionamiento hosts_

#### 3.5.3 Verificación VLANs

Para verificar que la asignación de VLANs fuera correcta se utilizó el comando show vlan brief en cada uno de los switches de la red empresarial y nuevamente se comparó el resultado con la tabla ed direccionamiento. La repuesta del comando se ve como la siguiente imagen.

![image](https://github.com/user-attachments/assets/33e95ef0-7209-4ab1-a513-94f742dd2df3)

_Figura 32. Verificación asignación de VLANs_

#### 3.5.4 Verificación conectividad entre VLANs

Primero que todo, se verificó que los dispositivos dentro de una misma VLAN se pudieran comunicar entre sí. Esta verificación se realizó utilizando el el comando TCP/IP ping, como se puede ver a continuación. Debido a que este comando envía paquetes ICMP eco y espera una respuesta, se sabe que hay comunicación si el resultado del comando muestra que obtuvo respuestas y no hubo perdidas. 

![image](https://github.com/user-attachments/assets/6e12aa90-6d56-4e13-ab25-c4d95b49ac45)

_Figura 33. Verificación conectividad dentro de la misma VLAN_

En segundo lugar, también se utilizó el mismo comando ping para verificar que hubiera conectividad entre VLANs diferentes. Además, al verificar la conectividad entre dos VLANs, también se comprobó si tienen acceso a su puerta de enlace predeterminada, ya que los paquetes tuvieron que haber pasado por ahí para salir de una VLAN y entrar a la otra. El resultado de este proceso se puede observar en la siguiente imagen.

![image](https://github.com/user-attachments/assets/30e6d158-f630-42ce-be99-b73c77e70c3e)

_Figura 34. Verificación conectividad diferentes VLANs_

#### 3.5.5 Verificación servidores web y DNS

Para verificar el funcionamiento de los servidores web y DNS se ingresó a la pagina web lfcz.net desde uno de los computadores. Al ingresar la url y si todo esta funcionando de la manera correcta, el computador debe enviar un mensaje al servidor DNS en busca de la traducción del dominio y al tener la traducción, llega al servidor web y le permite al usuario ver la página web.

![image](https://github.com/user-attachments/assets/26194766-c062-42f9-acfb-6e6cdc27fb1c)

_Figura 35. Verificación pagina web_

#### 3.5.6 Verificación Tunneling

Para la verificación del funcionamiento correcto del túnel, primero se reviso la configuración en los routers y luego, se verifico que los paquetes estuvieran siendo encapsulados a la hora de enviarse utilizando un PDU.

![image](https://github.com/user-attachments/assets/6ea94abe-7a91-4fbf-9876-0e0142e19686)

_Figura 36. Verificación configuración túnel ISP_BOG_

![image](https://github.com/user-attachments/assets/418d2102-7895-4268-9df4-58bd408c2370)

_Figura 37. Verificación configuración túnel ISP_ESP_

![image](https://github.com/user-attachments/assets/1effa799-35a7-47a9-90da-47e0893fe295)

_Figura 38. Verificación encapsulamiento túnel_

#### 3.5.7 Verificación protocolos de enrutamiento

Para verificar la correcta configuración de los protocolos de enrutamiento, nuevamente se utilizó el comando "show running-config" en cada uno de los routers para verificar que los protocolos estuvieran bien y que estuvieran asignados en las interfaces necesarias. A continuación se puede observar un ejemplo de esto.

![image](https://github.com/user-attachments/assets/41e283db-7b1d-4b73-be77-75b5433fe57c)

![image](https://github.com/user-attachments/assets/bfafb797-e32a-43a9-8a54-4acfe8a8236c)

![image](https://github.com/user-attachments/assets/b4b5a172-4d65-4889-917e-9e1837a14b05)

_Figura 39. Verificación configuración protocolos de enrutamiento_

Además, para confirmar que pudiera haber paso de paquetes desde un lado de la internet al otro, se utilizó el comando ping desde un computador de la intranet de Madrid hasta el servidor web y se revisó que no hubieran perdidas de paquetes.

![image](https://github.com/user-attachments/assets/708c9e03-6f8c-4657-b530-325857de0515)

_Figura 40. Verificación comunicación a través de la internet_

#### 3.5.8 Verificación protocolo SNMP

Para probar el funcionamiento del protocolo SNMP en los computadores de la red se siguió la ruta que se ve en la siguiente imagen y se utilizaron tanto el comando get como el set. Al no dar ningún error, se comprobó que este estaba funcionando correctamente.

![image](https://github.com/user-attachments/assets/494b8c55-109b-4681-8f08-015e10911cc2)

_Figura 41. Verificación protocolo SNMP_

#### 3.5.9 Verificación access lists

Además, también se verificó que las listas de acceso estuvieran funcionando correctamente. Para esto, primero, se intento abrir la página web lfcz.net con el protocolo https desde un computador de la VLAN Internal y otro de la VLAN Guest, y luego, se hizo lo mismo con el protocolo http. Finalmente, también se hizo la misma prueba intentando usar el comando get del protocolo SNMP desde los dos computadores. Los resultados de estas pruebas se pueden ver a continuación.

![image](https://github.com/user-attachments/assets/4f519343-e8bd-4e91-bc98-473389a1b4a7)

_Figura 42. Verificación access list con https_

![image](https://github.com/user-attachments/assets/029e8f8b-f807-4326-9fed-b5ed6186e525)

_Figura 43. Verificación access list con http_

![image](https://github.com/user-attachments/assets/710d77b3-0156-4ed3-b539-525ea1137ae3)

_Figura 44. Verificación access list con SNMP_

#### 3.5.10 Verificación "Tracker"

Lamentablemente el "Tracker App" y el "Tracker Replay" por razones desconocidas por el momento no funciono en cisco packet tracer, ya que no se pudo ejecutar en cisco packet tracer, se hará una demostración de como debería funcionar el código por medio de replit

![image](https://github.com/user-attachments/assets/18407385-45b9-4e3d-b320-444a73ab0bac)

_Figura 45. Activacion Tracker Replay_

como se puede ver en la _Figura 28. Verificación Tracker App, Activacion_ se debe activar primero el server para que este habrá el puerto de recepción de la información y luego si ejecutar la otra app para enviar los mensajes

![image](https://github.com/user-attachments/assets/9eddf04b-83ae-4383-bc40-58e7bdf823c5)

_Figura 46. Verificación Tracker App_

Y como se puede observar en _Figura 29. Verificación Tracker App_ esto es lo que debería suceder en el apartado de programing de cisco packet tracer.

## 4. Resultados y análisis

Como se pudo observar a los largo de este proyecto los resultados y verificaciones de varias de las funciones de este proyecto ya se han llevado a cabo en las secciones anteriores y en este apartado se llevara a cabo la verificación y análisis de la comunicación entre la red INTRANET_BOG y INTRANET_MAD por medio de ping desde el PC4 que esta en la INTRANTE_BOG al PC5 que esta en la INTRANET_MAD.

![image](https://github.com/user-attachments/assets/69f9b1f8-50eb-41f8-8215-fefc37c977d1)

_Figura 47. Ping_

![image](https://github.com/user-attachments/assets/b070a70d-c99b-4f9d-8d81-1b47d631be08)

_Figura 48. PDU details_ 

Como se puede notar en la _Figura 47. Ping_ la conexión entre los dos fue exitosa y la _Figura 48. PDU details_ nos muestra el método de tunneling nos muestra la encapsulación del paquete IPv6 en un paquete IPv4 para poder transpórtalo en por medio del internet.

## 5. Conclusiones, retos y recomendaciones

En conclusión de este proyecto se lograron la mayoría de los objetivos deseados, desde el uso del método tunneling, las restricciones de acceso a las paginas web de los usuarios que estén conectados a la red INTRANET_BOG donde solo pueden acceder a la pagina por medio del puerto 443 y no por el puerto 80, solo los invitados pueden acceder por medio del puerto 80, y en la red INTRANET los usuarios solo pueden acceder a la pagina web por medio del puerto 443.

Algunos retos técnicos presentados a la hora de la realización de este proyecto fue la comunicación entre el resto de las redes y el Server_Tracker, donde el problema era que el servidor no tenia una IPv6 asignada el cual justamente estaba causando este problema.

Otro reto técnico que se presento fue la realización de la "Tracker App", la cual finalmente se pudo desarrollar, pero desafortunadamente no se pudo implementar en CISCO Packet Tracer por razones aun desconocidas, pero una causa probable sea que el ambiente de programming de cisco no soporte el uso de algunas librerías al desarrollar esta app.

## Referencias

[1] J. M. Aranda, "Lecture#5-Part-1", IPv6 Recap. Slides, Chía, Colombia, Content Library.

[2] J. M. Aranda, "Lecture#5-Part-2", IPv6. Slides, Chía, Colombia, Content Library.

[3] “¿Cómo va el despliegue de IPv6 en México y el mundo? Esto dicen expertos de ICANN, LACNIC y APNIC”. inicio | IBERO. Accedido el 15 de noviembre de 2024. [En línea]. Disponible: [https://ibero.mx/prensa/como-va-el-despliegue-de-ipv6-en-mexico-y-el-mundo-esto-dicen-expertos-de-icann-lacnic-y-apnic#:~:text=Sobre%20los%20avances%20en%20Latinoamérica,ya%20está%20en%20esta%20versión”](https://ibero.mx/prensa/como-va-el-despliegue-de-ipv6-en-mexico-y-el-mundo-esto-dicen-expertos-de-icann-lacnic-y-apnic#:~:text=Sobre%20los%20avances%20en%20Latinoam%C3%A9rica,ya%20est%C3%A1%20en%20esta%20versi%C3%B3n%E2%80%9D)

[4] J. M. Aranda, "Lecture#3-Part-2", Cisco Switch - Basic configuration. Slides, Chía, Colombia, Content Library.

[5] MarkNET. Cómo habilitar el soporte de IPv6 en un Switch | SDM PREFER. (24 de enero de 2023). Accedido el 14 de noviembre de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=g-CmLdWMDM8

[6] “Implementing Tunneling for IPv6  [Support]”. Cisco. Accedido el 14 de noviembre de 2024. [En línea]. Disponible: https://www.cisco.com/en/US/docs/ios-xml/ios/ipv6/configuration/15-1sg/ip6-tunnel.html

[7] “Introducción a EIGRP”. Cisco. Accedido el 14 de noviembre de 2024. [En línea]. Disponible: https://www.cisco.com/c/es_mx/support/docs/ip/enhanced-interior-gateway-routing-protocol-eigrp/13669-1.html

[8] J. M. Aranda, "Lecture#4-Part-2", Routing. Slides, Chía, Colombia, Content Library.

[9] José Leal. Configuración SNMP - Packet Tracer. (12 de mayo de 2020). Accedido el 14 de noviembre de 2024. [Video en línea]. Disponible: https://www.youtube.com/watch?v=xiBbMZPZjmQ

[10] Cisco, "IPv6 Access Control Lists", Cisco Systems, Aug. 17, 2023. [Online]. Available: https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_data_acl/configuration/xe-16/sec-data-acl-xe-16-book/ip6-acls-xe.html 

[11] Fundamentos de IPv6 – Parte 2 |. (s.f.). Fundamentos de IPv6 – Parte 2 |. https://www.w0lff4ng.org/fundamentos-de-ipv6-parte-2/