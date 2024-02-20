# Síntesis de la metodología seguida para el montaje, configuración y verificación del funcionamiento de la topología en Cisco Packet Tracer:

## 1. Desarrollo del esquema de direccionamiento IPv4:
* Utilizar la guía de diseño estructurado propuesta en clase, adaptada a los requerimientos de red específicos.
* Asignar direcciones IPv4 a cada dispositivo de red según el esquema definido, utilizando el valor X correspondiente al número del equipo de trabajo asignado.

## 2. Montaje de la topología de red en Cisco Packet Tracer:
* Utilizar los modelos de dispositivos requeridos, como el router 2811, switch 2960 y Multilayer Switch (MLSW) 3650.
* Realizar la configuración básica de los routers y switches, incluyendo la configuración del MLSW en la intranet Madrid según lo requerido.
 
## 3. Configuración de servicios de red requeridos:
* Evaluar si se necesita asignación dinámica o estática de direcciones IP.
* Configurar la traducción de direcciones (NAT) de manera dinámica y/o estática según los requisitos.
* Configurar los servicios en los terminales correspondientes según los requerimientos de la red. 

## 4. Configuración de filtros de paquetes (ACLs):
* Configurar Access Control Lists (ACLs) para cumplir con los requerimientos de filtrado de tráfico, como restringir o permitir el acceso a servicios específicos.
* Ubicar los ACLs en los dispositivos de red adecuados para controlar el flujo de tráfico según las políticas de seguridad establecidas.

## 5. Configuración de protocolos para comunicación intra e inter VLANs y enrutamiento:
* Configurar enlaces "Trunk" utilizando IEEE 802.1q para permitir la comunicación entre VLANs.
* Configurar protocolos de enrutamiento como OSPF o EIGRP en las interfaces de red pertinentes para facilitar la conectividad y el intercambio de información entre dispositivos.
# Resultados de configuración y verificación de funcionamiento de  la topología:

# Respuestas a las preguntas formuladas en la sección de procedimiento:

## Diseño estructurado Intranet BOG:
### 1. ¿Cuántas subredes se necesitan?
Se necesitarán 5

### 2. ¿Cuántos hosts requiere cada subred?
Se asumen 14 hosts, para tener espacio de crecimiento. Según el problema hay entre 1 y 2 dispositivos.

### 3. ¿Qué dispositivos hacen parte de cada subred?
Para aa está el PC1 y PC3. Para bb esta PC2 y PC4. Para cc esta Server y Printer. Para dd esta VOIP. Para ee esta Native.

### 4. ¿Qué partes de la red utilizan direcciones privadas y cuáles publicas?
Toda la intranet BOG utiliza direcciones privadas.

### 5. ¿En dónde se deben conservar las direcciones?
En los routers

### 6. ¿Como se asignará las direcciones de los dispositivos?
Son definidas manualmente

![Screenshot 2024-02-17 at 12 01 40 PM](https://github.com/FelipeMendoza24/LA1-Admin_Redes/assets/78186138/a3be4ebc-7250-4b53-aa57-72eba4809b55)

## Diseño estructurado Intranet MAD:

### 1. ¿Cuántas subredes de necesitan?
Se necesitarán 5

### 2. ¿Cuántos hosts requiere cada subred?
Se asumen 14 hosts, para tener espacio de crecimiento. Segun el problema hasy entre 1 y 2 dispositivos.

### 3. ¿Qué dispositivos hacen parte de cada subred?
Para ff está el PC5 y PC8. Para gg esta PC6 y PC7. Para hh esta Server y Printer. Para ii esta VOIP. Para jj esta Native.

### 4. ¿Qué partes de la red utilizan direcciones privadas y cuáles publicas?
Toda la intranet MAD utiliza direcciones privadas.

### 5. ¿En dónde se deben conservar las direcciones?
En los routers

### 6. ¿Como se asignará las direcciones de los dispositivos?
Se definieron manualmente

![Screenshot 2024-02-17 at 12 03 07 PM](https://github.com/FelipeMendoza24/LA1-Admin_Redes/assets/78186138/8e893290-bff5-463b-8592-429c9be3cc15)

##¿Se requiere asignación dinámica y/o estática?¿Dónde?¿Traducción de direcciones de forma dinámica y/o estático y/o por puertos? ¿En qué terminales se deben configurar los servicios requeridos?

Se definio manualmente el esquema de direccionamiento desarrollado, se definieron en los PC, en los switches, y en los routers

## Access Lists. ¿Dónde se deben ubicar los ACLs?

Las ACLs se ubican en el router mas cercano de donde salen los paquetes.

## Enlace “Trunks”, IEEE 802.1q. ¿En qué interfaces se deben configurar OSPF o EIGRP (no RIP)y/o rutas estáticas?

EIGRP porque son mas simples y son 'non-hierarchical network', ademas se necesita de podo conocimiento del administrador.

## Valide la conectividad entre los nodos terminalesde cada Intranet(punto 3), y los ACLsconfigurados en ambas  Intranet  para  permitir  y  denegar el  acceso  al  contenido  de  la  página  web  alojada en  el  servidor Web del DMZ.

En el video realizado para el profesor, se valida esta conectividad.

# Puntos solicitados en la sección de Resultados y Análisis:
## Para el correcto funcionamiento:
Para el correcto funcionamiento de la red empresarial, es fundamental configurar adecuadamente los servicios de red requeridos. Estos servicios pueden incluir asignación de direcciones IP, traducción de direcciones de red (NAT), filtrado de tráfico (mediante ACLs), configuración de protocolos de enrutamiento, servicios de resolución de nombres (DNS), entre otros.

### Asignación de direcciones IP:
* Utiliza el esquema de direccionamiento IPv4 desarrollado previamente para asignar direcciones IP a cada dispositivo de red.
* Configura las direcciones IP estáticas en los dispositivos que las requieran y utiliza DHCP para la asignación dinámica en aquellos casos necesarios.

### Traducción de direcciones de red (NAT):
* Configurar NAT para permitir que los dispositivos internos accedan a recursos externos utilizando una dirección IP pública.
* Se puede configurar NAT estática para mapear direcciones internas a direcciones externas de manera fija, o NAT dinámico para asignar direcciones externas de manera dinámica según sea necesario.

### Filtrado de tráfico (ACLs):
* Definir Access Control Lists (ACLs) para controlar el flujo de tráfico en la red.
* Configurar ACLs para permitir o denegar el acceso a ciertos servicios o recursos de red según las políticas de seguridad establecidas.
* Ubicar los ACLs en los dispositivos de red adecuados para aplicar las políticas de filtrado en el lugar apropiado.

### Protocolos de enrutamiento:
* Configurar protocolos de enrutamiento como OSPF o EIGRP para facilitar la comunicación entre redes y la convergencia rápida en caso de cambios en la topología.
* Determinar las interfaces de red en las que se deben configurar los protocolos de enrutamiento y realiza la configuración correspondiente.

### Servicios de resolución de nombres (DNS):
* Configurar un servidor DNS para resolver nombres de dominio en direcciones IP y viceversa.
* Asignar las direcciones IP de los servidores DNS en los dispositivos de red que necesiten acceso a este servicio.
* Configurar registros DNS apropiados para los recursos de red, como servidores web o servidores de correo electrónico, para que puedan ser accedidos mediante nombres de dominio.

# Retos presentados durante el desarrollo de la práctica:
Determinar el esquema de direccionamiento IPv4 para cada intranet, Definir adecuadamente las VLANs en los switches a los que correspondan, Configuración de servicios de red es decir prever si se requiere asignación dinámica o estática de direcciones IP, Configuración de ACLs, Configuración de protocolos de enrutamiento y la Verificación de la topología.

# Conclusiones, recomendaciones y referencias:
Para concluir denotamos la Importancia del diseño estructurado y La necesidad de una buena metodología posteriormente utilizada para el diseño estructurado de la red, incluyendo la segmentación en subredes, asignación de direcciones IP y configuración de dispositivos es fundamental para garantizar un funcionamiento eficiente y seguro de la red empresarial, ademas de la correcta configuración de servicios como asignación de direcciones IP, traducción de direcciones de red (NAT) y configuración de protocolos de enrutamiento, asegura la conectividad y la seguridad de la red.
Hubo un atasco en nuestra Resolución de problemas Durante el desarrollo de la práctica, ya que se enfrentaron diversos retos por lo que no se concreto al 100%, pero de todos modos la resolución efectiva de estos problemas contribuye al desarrollo de habilidades técnicas y de resolución de problemas en entornos de redes que nos seran utiles en un futuro.

Referencias:
* All About Computers. (2022, 26 febrero). Vlan Configuration step by step in Cisco Packet Tracer [Vídeo]. YouTube. https://www.youtube.com/watch?v=kCf5sFnTB6U GD Networking Newbie. (2023, 30 abril). 
* Extended ACL to block http traffic [Vídeo]. YouTube. https://www.youtube.com/watch?v=mKEcrss5K4w Jorge Armijo. (2020, 11 abril). 
* Configuracion de Inter-VLAN Routing (Multilayer Switch) - parte 2 [Vídeo]. YouTube. https://www.youtube.com/watch?v=VOX3gNV0Q58 Tech Acad. (2018, 21 junio). 
* Router on a Stick Inter-VLAN Routing | CISCO Certification [Vídeo]. YouTube. https://www.youtube.com/watch?v=qwJlypSanLc