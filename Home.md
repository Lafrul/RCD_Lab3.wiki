# Laboratorio #3 Redes y Comunicación de datos
## 1. Introducción
La información ha sido durante mucho tiempo uno de los más grandes activos que ha existido ya que puede significar una ventaja comercial o estratégica y la forma de almacenar estos datos antes era en hoja y grandes archivadores físicos, pero desde que llego la era del internet el como compartimos y guardamos la información ha cambiado un poco ya que hoy en día las grandes empresas no usan gigantescos archivadores para almacenar toda la información que manejan, ya que estos los guardan en un servidor al cual se le llama la nube, en la nube las grandes empresas pueden almacenar grandes cantidades de datos a los cuales pueden acceder en cualquier momento y cualquier lugar ahorrándoles el costo que conllevaría almacenar físicamente toda la información.

A pesar de que ahora es más fácilmente almacenar y compartir la información, otro problema se alzó, y este fue el tema del agotamiento de las IPs, este problema se comenzó a analizar en los 90 el cual resulto el desarrollo de IPv6 el cual buscaba resolver el agotamiento de las IPv4. Aunque la solución fue efectiva, la implementación de IPv6 a sido lenta ya que según un estudio del 2023 solo el 39% del mundo a implementado IPv6, a causa de esto surgió un problema el cual fue ¿Cómo comunicar las redes IPv4 con las redes IPv6?, ya que no se podían intercambiar paquetes entre estas dos redes con diferentes versiones del protocolo de internet se idearon diferentes estrategias para esto y como resultado se presentaron 3 diferentes soluciones las cuales fueron los métodos, tunneling, translating y dual-stack.

El tunneling es una técnica que permite encapsular paquetes de datos de por ejemplo una red que nativamente es IPv6 dentro de un paquete de una red IPv6; Translating consiste en traducir una IPv6 a una IPv4 y viceversa; El dual-stack es una técnica donde las dos IPv4 y IPv6 coexisten en una misma red, en otras palabras una red tiene tanto la IPv4 como la IPv6.

Entendido lo anterior en este laboratorio se va a explicar como construir una red empresarial usando alguno de los tres métodos anteriormente mencionados para comunicar la red empresarial con otra red LAN con una versión IP diferente.

## 2. Montaje
### 2.1 Elementos de red
![image](https://github.com/user-attachments/assets/5543c991-9e2f-4051-b7d4-da2cfb8aa7d2)

_Figura 1. Topología de red_

Intranet Bogota

![image](https://github.com/user-attachments/assets/deffd0ff-0156-45fb-b380-4009f319202b)

_Figura 2. Intranet Bogota_

>1.  Dispositivos de red
> > * 3 Switch - Capa 2
> > * 1 Router - Capa 3
>2. Nodos
> > * Servidor
> > * 4 Desktop
> > * 2 Impresoras 

DMZ

![image](https://github.com/user-attachments/assets/fff287a5-fda4-49f2-a59b-d46b0ad671cf)

_Figura 3. DMZ_

>1.  Dispositivos de red
> > * 1 Switch - Capa 2
> > * 1 Router - Capa 3
>2. Nodos
> > * 3 Servidores

Intranet MAD

![image](https://github.com/user-attachments/assets/5bd9e7e5-dea9-4944-b157-6ad9986dbbe9)

_Figura 4. Intranet MAD_

>1.  Dispositivos de red
> > * 2 Switch - Capa 2
> > * 1 Multilayer Switch - Capa 3
> > * 1 Router- Capa 3
>2. Nodos
> > * 4 Desktop
> > * 2 Impresoras 

Internet IPv4

![image](https://github.com/user-attachments/assets/71014ba6-733f-4e89-bab2-edbd0c1459a1)

_Figura 5. Internet IPv4_

>1.  Dispositivos de red
> > * 4 Router - Capa 3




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

No todos los elementos que estan en el rack fueron usados en este proyecto como fue el caso del patch panel A y el Sitch Unisabana, se uso el Patch Panel B el cual se uso para este proyecto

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

#### 2.3.2 Direccionamiento