# Laboratorio #3 Redes y Comunicación de datos
## 1. Introducción
La información ha sido durante mucho tiempo uno de los más grandes activos que ha existido ya que puede significar una ventaja comercial o estratégica y la forma de almacenar estos datos antes era en hoja y grandes archivadores físicos, pero desde que llego la era del internet el como compartimos y guardamos la información ha cambiado un poco ya que hoy en día las grandes empresas no usan gigantescos archivadores para almacenar toda la información que manejan, ya que estos los guardan en un servidor al cual se le llama la nube, en la nube las grandes empresas pueden almacenar grandes cantidades de datos a los cuales pueden acceder en cualquier momento y cualquier lugar ahorrándoles el costo que conllevaría almacenar físicamente toda la información.

A pesar de que ahora es más fácilmente almacenar y compartir la información, otro problema se alzó, y este fue el tema del agotamiento de las IPs, este problema se comenzó a analizar en los 90 el cual resulto el desarrollo de IPv6 el cual buscaba resolver el agotamiento de las IPv4. Aunque la solución fue efectiva, la implementación de IPv6 a sido lenta ya que según un estudio del 2023 solo el 39% del mundo a implementado IPv6, a causa de esto surgió un problema el cual fue ¿Cómo comunicar las redes IPv4 con las redes IPv6?, ya que no se podían intercambiar paquetes entre estas dos redes con diferentes versiones del protocolo de internet se idearon diferentes estrategias para esto y como resultado se presentaron 3 diferentes soluciones las cuales fueron los métodos, tunneling, translating y dual-stack.

El tunneling es una técnica que permite encapsular paquetes de datos de por ejemplo una red que nativamente es IPv6 dentro de un paquete de una red IPv6; Translating consiste en traducir una IPv6 a una IPv4 y viceversa; El dual-stack es una técnica donde las dos IPv4 y IPv6 coexisten en una misma red, en otras palabras una red tiene tanto la IPv4 como la IPv6.

Entendido lo anterior en este laboratorio se va a explicar como construir una red empresarial usando alguno de los tres métodos anteriormente mencionados para comunicar la red empresarial con otra red LAN con una versión IP diferente.

## 2. Montaje
### 2.1 Elementos de red
![image](https://github.com/user-attachments/assets/5543c991-9e2f-4051-b7d4-da2cfb8aa7d2)

### 2.2 Sala de redes

### 2.3 Tipología

#### 2.3.1 Subneteo

#### 2.3.2 Direccionamiento