# Laboratorio de Redes y Comunicación de Datos #3

***

## 1. Introducción

Para este laboratorio, se le asignó al grupo de trabajo realizar de manera exitosa la configuración y simulación de una red LAN implementando una topología y un proceso de subneteo realizado previamente segun los requerimientos presentados por el cliente, todo esto utilizando un cableado estructurado. Para el desarrollo del laboratorio, se trabajó en un archivo de Cisco Packet Tracer donde anteriormente se había realizado una actividad para la creación de una sala de redes simulada con su cableado estructurado. Para lograr de manera satisfactoria el laboratorio, el grupo identificó, junto con el documento presentado por el profesor, los pasos a seguir dentro de la sala de redes para obtener el resultado deseado.


***
## 2. Montaje

### 2.1 Dispositivos Utilizados 

Una vez analizados los pendientes y estudiado los pasos a seguir, el grupo hizo uso de la herramienta Cisco Packet Tracer para visualizar la sala de redes, y poder trazar la ruta de trabajo dentro de Packer Tracer para realizar el laboratorio. El primer paso consistió en identificar y organizar los dispositivos necesarios para el desarrollo de la topología. A los elementos de red utilizados se les clasificarán en dos grandes categorías/clasificaciones. La primera, según la capa a la que pertenecen (se hablara principalmente de capa 2 y 3) ó según si son dispositivos intermedios o terminales. En términos de dispositivos terminales, usaremos doce PC's enumerados de 0 al 11 los cuales serán la fuente o destino de los mensajes y datos. Por otro lado, en términos de dispositivos intermedios usaremos 4 switches y un router, modelos Switch CISCO Serie 2960 y Router Cisco 2811 respectivamente, siendo estos los dispositivos que se encargaran de permitir la comunicación y el intercambio de información. En la siguiente imagen (Imagen 1) los dispositivos terminales (o hosts) se identifican con un circulo de color rojo y los intermedios con un circulo de color azul.

![Image1v](https://github.com/Sloac21/WikiLab3/blob/49795e56c624501edffc074815a5bb82b5f778b5/image_2023-05-04_203121254.png)
> Imagen 1 - Elementos de Red.


### 2.2 Sala de Redes

En primer lugar, se realizará un repaso y revisión del cableado estructurado que se tenía preparado de anteriores laboratorios. A comparación de anteriores laboratorios, este cableado estructurado fue bastante sencillo de realizar, dado que inicialmente se hizo una conexión desde las PC's (entradas FastEthernet) hasta cada montura de pared (Jack 3). Luego se realizó una conexión desde el "PunchDown 3" de la montura de pared hasta cualquiera de los PuchDown del Patch Panel B, que se encontraba en el Rack 1, dentro del closet de cableado principal(ambas conexiones hechas con cable de cobre). Cabe destacar que se realizó un trabajo preciso donde se buscaba que las conexiones con los PunchDown del Patch Panel B siguieran una lógica o secuencia para efectos de orden en el cableado. Obteniendo así que el número de montura de pared "m" correspondiera al número de PunchDown "m" numerándolos de derecha a izquierda por o en el PatchPanel, así pues, la montura #0 se conecta con el PunchDown #0 y así consecutivamente. Finalmente, se realizó la interconexión entre racks por medio de los Patch Panels de interconexión 1, 2, 3 y 4 que corresponden al número del rack. Para ilustrar las conexiones a partir de grupos de 8 PuchDowns se realizó la siguiente tabla (Tabla 1).

![Tabla 1 ](https://github.com/mnuP/WikiLab2/blob/main/Tabla%20distribucion%20patchpannels%20de%20interconexion.png)
> Tabla 1 - Disposición PunchDowns de PachPannels de Interconexión.


Por último, pero no menos importante, se organizaron todos los cables que iban desde la sala de redes hasta la sala de cableado, como se muestra en la siguiente Imagen 2.

![Image1](https://github.com/mnuP/WikiLab2/blob/main/SaladeRedesIMG.png)
> Imagen 2 - Sala de Redes.


### 2.3 Topología

Para armar la topología en la sala de redes se hizo uso del diagrama brindado en la documentación del laboratorio [1]. Lo cual, facilitó totalmente el proceso, dado que ya se contaba con la sala de redes previamente mencionada en el numeral 2.2. No obstante, cabe aclarar que en este laboratorio el administrador de red no solo le pidió al grupo armar la topología, sino a su vez, proponer una división de las redes para las subredes presentadas y/o necesarias para la topología de red a partir de un espacio de direccionamiento dado. Donde era necesario tener en cuenta que se estaría trabajando con 5 VLAN (VLAN 20: Estudiantes, VLAN 35: Biblioteca, VLAN 40: Cuerpo docente, VLAN 55: Servicio técnico y VLAN 99: Nativa). Donde las VLAN 35,20 y 50 requerían 950 clientes cada una y las VLAN 99 y 55 requerían 254 clientes cada una. 

Para realizar el subneteo se contaban con muchos caminos y rutas posibles para lograrlo. Sin embargo, el grupo decidió ceñirse la los requerimientos de la forma más puntual posible, esto con el fin de optimizar el espacio de direccionamiento dado y así pensando a futuro tener un buen espacio disponible a cualquier cambio deseado, tal como el crecimiento del numero de departamentos, es decir más VLANS. El procedimiento que se realizó para lograr esto fue utilizando una mascara de subred variable, en otras palabras, para las tres VLANS de 950 usuarios usamos /22 obteniendo 1022 clientes (host) disponibles para asignar. Por otro lado, en las dos VLANS de 254 usamos /24 obteniendo exactamente 254 clientes (host) disponibles para asignar. Al realizar esto, podemos decir que se logró ser lo más exacto posible con el numero de clientes disponibles, previendo cualquier cambio que pueda surgir en el futuro. Dicho anteriormente, uno de los aspectos mas importantes a mencionar y resaltar es que las máscaras de subred utilizadas son variables, por lo cual el espacio utilizado está optimizado de la mayor forma posible. Con el fin de utilizar de la manera más eficiente el espacio de direccionamiento dado y estar preparados de la mejor manera para futuros imprevistos o cambios  dados en la compañía. El proceso realizado se pude ver en detalle en el anexo numero 4 [4]. Finalmente, a partir del subneteo realizado se construyó la tabla de direccionamiento (Imagen 3), una herramienta clave para la configuración de direccionamiento de los dispositivos utilizados en la practica.

![Image 3](https://github.com/Sloac21/WikiLab3/blob/b052f2f4e96bf86e157b9e5d871896803b726220/Tabla%20Direccionamiento.jpg)
> Imagen 3 - Direccionamiento.

 
***

## 3. Configuración y Verificación.

### 3.1 Configuración básica

Los primeros pasos para configuración básica de los dispositivos comienza por la asignación de las Direcciones IP, las Máscaras de subred y las puertas de enlace a los distintos Pc's siguiendo la tabla de direccionamiento [4]. Además, se realizó su debida verificación utilizando el comando "ipconfig /all" y comparando la asignación realizada con los valores en la tabla[1].

![Imagen 4](https://github.com/Sloac21/WikiLab3/blob/919be6dbe48878ac230bca0f3b135a70f6d57b50/Imagen%204%20Redes.png)
> Imagen 4 - Verificación direccionamiento PC1.


Posteriormente, se realizó el proceso de configuración básica de los Switches y Routers, que consiste en los siguientes pasos: asignar el nombre, las claves de la consola, vty y el modo privilegiado y el mensaje del día. En este caso, y en la configuración avanzada, se utilizó el comando "copy running-config startup-config" para guardar los cambios[2] siempre que se terminara una configuración.

### 3.2 Configuración avanzada y creación de VLANs

Para lograr la configuración avanzada se utilizó una serie de pasos indicados en la lectura recomendada Switch Config[2]. En esencia, consistía en la configuración de los puertos asignados de modo de acceso o mayormente conocidos como el modo troncal a cada puerto; todo esto a partir de la distribución indicada en la tabla de asignaciones de VLAN[1]. Por medio de los comandos "switchport mode access", "switchport mode trunck". 

Seguidamente, se realizó la creación de las diferentes VLAN y la asignación de sus respectivos nombres (VLAN 20: Estudiantes, VLAN 35: Biblioteca, VLAN 40: Cuerpo docente, VLAN 55: Servicio técnico y VLAN 99: Nativa) por medio del comando "name _nombre_". Por último, se asignaron los puertos a cada una de las VLAN (siguiendo nuevamente la tabla de asignaciones), el paso a paso consiste en ingresar a la interface (puertos) utilizando el comando "interface range fa0/#-#" para luego asignar esa serie de puertos a la VLAN requerida utilizando el comando "switchport access VLAN #", este proceso se debe realizar para cada una de las VLANs. Cabe resaltar, que para lograr la asignación de los puertos a la VLAN de gestión (VLAN 99) se realiza, además de los pasos anteriormente mencionados, los comandos "swichtport mode trunk" el "switchport trunk native VLAN 99". Para así finalizar con la configuración de la interfaz de gestión donde se le asigna a la VLAN 99, la dirección Ip y las máscaras de subred que se encuentran indicadas en la tabla de direccionamiento[1].

Una vez acabado el procedimiento mencionado anteriormente, para verificar la configuración y creación de las VLAN se pueden utilizar diversos comandos. Para este caso, utilizaremos el comando "show vlan brief" (Imagen 5) y "show running-config" (Imagen 6) para verificar la asignación de puertos y la correcta creación de las VLANs, al igual, que la asignación de Ip's y mascaras de subred respectivamente. Cabe resaltar que utilizando el comando "show running-config" es otra forma de verificar la asignación de puertos pero no tan resumida y organizado como "show vlan brief"[3].

![Imagen 5](https://github.com/Sloac21/WikiLab3/blob/12936cdd43fb6949d150d4b09232b09d17380424/Imagen%205%20Redes.png)
> Imagen 5 - Verificación VLANs switch.

![Imagen 6](https://github.com/Sloac21/WikiLab3/blob/12936cdd43fb6949d150d4b09232b09d17380424/Imagen%206%20Redes.png)
> Imagen 6 - Verificación direccionamiento Switch.

Por último, la configuración del router. Para esta, se utilizó de igual forma los pasos dados en la lectura recomendada "Switch-Basic configuration" en la cual se nos hace mención de los siguientes pasos: crear y configurar las sub interfaces para las diferentes VLAN que ser configurado previamente en los switches, lo que se logró accediendo a la sub-interfaz utilizando el comando "interface fa0/0.#". Luego se ejecuta el comando "encapsulation dot1q #" (en la Vlan de gestión 99 podremos native al final) y para terminar se asignara la dirección ip y mascara de subred con el siguiente comando "ip address #.#.#.#  #.#.#.#", donde en este caso será la puerta de enlace para los dispositivos de cada Vlan.

Para verificar, solo es necesario utilizar el comando "show runnin-config" como se muestra en la Imagen 7 donde se puede observar que fue asignado de manera correcta.


![Imagen 7](https://github.com/Sloac21/WikiLab3/blob/8f706d95a2c449800effe802d6848c669ad251f8/Imagen%207%20Redes.png)
> Imagen 7 - Verificación Sub-Interfaces Router.


### 3.4 Verificación General 

Para poder verificar de manera final el funcionamiento general de la red LAN se realizaron pruebas de conectividad entre PC's de la misma VLAN (Imagen 8), PC's de distintas VLAN (Imagen 9) y de PC's con su puerta de enlace (Imagen 10). Para esto se utilizo el comando "ping", a continuación se muestran algunas de las pruebas exitosas al usar este comando.

![Imagen 8](https://github.com/Sloac21/WikiLab3/blob/97abb7a1779a7fa2a7233e58bc07ca696ee85097/Imagen%208%20Redes.png)
> Imagen 8- Ping PC3 a PC7 (Misma VLAN).

![Imagen 9](https://github.com/Sloac21/WikiLab3/blob/97abb7a1779a7fa2a7233e58bc07ca696ee85097/Imagen%209%20Redes.png)
> Imagen 9 - Ping PC3 a PC5 (Distinta VLAN).

![Imagen 10](https://github.com/Sloac21/WikiLab3/blob/97abb7a1779a7fa2a7233e58bc07ca696ee85097/Imagen%2010%20Redes.png)
> Imagen 10 - Ping PC0 a Puerta de Enlace.

***
## 4. Respuesta a las preguntas y Protocolos Identificados

Las respuestas a la preguntas que aparecen en el documento guía han sido respondidas y documentadas a lo largo de esta WIKI. Sin embargo, esta sección busca sintetizar de forma organizada las respuestas a estas preguntas.

¿Qué comando TCP/IP debe utilizar (Para verificar la asignación de direcciones IP en cada una de las interfaces NIC de los PCs)? 
- Para ello se utilizo el comando "ipconfig /all" (Imagen 4).

¿Qué  comando  CISCO  debe utilizar (Verifique  que  se  hayan  creado  y  configurado  correctamente  las  VLANs)? 
- Se utilizo el comando "show vlan brief" (Imagen 5).

Verifique que haya conectividad entre las PCs pertenecientes a la misma VLAN. ¿Qué comandos TCP/IP debe utilizar? 
- Se utilizo el comando "Ping" (Imagen 8).

¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? 
- Si tienen conectividad (Imagen 10). Esto, ya que se logro configurar exitosamente tanto la puerta de enlace como las VLANs en los Switches junto a sus puertos troncales y de acceso (numeral 3.2).

¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué?
- Si tienen conectividad (Imagen 9). Esto, ya que se logró configurar exitosamente tanto la puerta de enlace como las VLANs en los Switches junto a sus puertos troncales y de acceso (numeral 3.2). Además, también es un signo de que se asignaron exitosamente las direcciones IP de cada dispositivo según la tabla de direccionamiento. 

Verifique  que el  protocolo  STP  esté  configurado.  ¿Qué  comando  CISCO  debe utilizar? ¿Cuál  Switch  fue asignado como puenteraíz?¿Por qué?
- Para verificar la información del protocolo STP utilizamos el comando "show spanning-tree" en el switch 1. Con la información dada a partir de ejecutar el comando, podemos saber que el switch 1 fue asignado como puente raíz ya que hay un mensaje explicito que lo afirma (Imagen 10). Esto debido al análisis de 2 ítems o características, las cuales son la prioridad y MAC address buscando el valor mas bajo.

![Imagen 11](https://github.com/Sloac21/WikiLab3/blob/b7dc2d59e29ea4f71fdaf880311a7c6f26cbf8ac/Imagen%2011%20Redes.png)
> Imagen 11 - Comando show spanning-tree SW1.

Verifique que sea posible hacer Telnet desde un PC a los demás switches y al router R1. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.
- Para acceder a telnet se usara el comando "telnet _ip address_" de esta forma podremos acceder y configurar un router o switch remotamente (Imagen 12).

![Imagen 12](https://github.com/Sloac21/WikiLab3/blob/35bf35c655bcf51bc9e1df4f16e1a07c0b671d29/Imagen%2012%20Redes.png)
> Imagen 12 - Telnet desde PC0 hacia Sw1.

Finalmente, se utilizo la herramienta de simulación (Imagen 13) para analizar y ver de una manera mas detallada los protocolos al momento de generar trafico. En este caso centrándonos en los protocolos STP y ARP. 

![Imagen 13](https://github.com/Sloac21/WikiLab3/blob/6d49a5ddeaa86b70e508d3d59f29f490bd20ef31/Imagen%2013%20Redes.png)
> Imagen 13 - Herramienta de simulación.

El protocolo STP fue configurado para evitar los bucles en la red, este protocolo lo podemos ver activo al momento de ejecutar, por ejemplo, el comando ping desde alguno de los dispositivos asegurando de esta forma un trafico ideal de la información y los datos. Por otro lado el protocolo ARP también lo logramos ver presente al momento de intentar mandar un mensaje, mas específicamente en este ejemplo el router realiza el protocolo ARP para solicitar la dirección física del dispositivo al cual le quiere enviar el mensaje. Esto se puede ver claramente en la Imagen 13 en donde se construye y se envía una petición por el puerto fa0/1 del R1.

![Imagen 14](https://github.com/Sloac21/WikiLab3/blob/e8e23f8edf4d37d58d248968038ff67de4cbc0ef/Imagen%2014%20Redes.png)
> Imagen 14 - Modelo OSI.

***
## 5. Retos Presentados

El reto más relevante se vio relacionado con el subneteo. Esto principalmente debido a que existen muchas diferentes opciones y métodos de llevar este proceso a cabo, por lo que evaluar todas las posibles opciones de subneteo, revisarlas detalladamente para luego filtrar hasta llegar a la opción más eficiente fue el reto para esta práctica de laboratorio. Cabe resaltar que gracias a las prácticas anteriores hacer todo el montaje y las configuraciones no fue de mayor complejidad, por lo cual no hubo retos nuevos con respecto a esta etapa sino que esta se complio sin pasar por ninguna complicacion.

***
## 6. Conclusiones

En síntesis, el exitoso montaje y simulación de la sala de red LAN fue clave para poder dar respuesta a las preguntas planteadas dentro del laboratorio así como las planteadas por el grupo de trabajo a medida que iban surgiendo mientras se realizaba el laboratorio. También es importante resaltar que se pudo realizar de manera correcta el subneteo necesario para el laboratorio, siendo este el mas efectivo posible, ya que se dejó un gran espacio para que en el futuro se pueda dar soporte a nuevas Vlans producto del crecimiento del numero de departamentos. Aun presentando retos en el planteamiento de este, fue posible salir adelante y se pudo ejecutar dicho subneteo sin problemas mayores. Además, gracias a las anteriores prácticas de laboratorio y los conocimientos adquiridos a lo largo del curso, los pasos del laboratorio se pudieron realizar sin complicaciones y se presentó una correcta topología de red, incluyendo las divisiones de subred (Vlan´s) requeridas, así como la configuración y verificación de los dispositivos involucrados.

***

***
## 7. Referencias

[1] J. M. Aranda, "Simulación red LAN", 2023, Práctica de Laboratorio No. 2 Configuración y simulación de Red LAN, Chía, Colombia.

[2] J. M. Aranda, "Lecture#3", Cisco Switch - Basic configuration. Slides, Chía, Colombia, Content Library.

[3] "Cisco Packet Tracer - Skills for All". skillsforall. https://skillsforall.com/learningcollections/cisco-packet-tracer (accedido el 3 de abril de 2023).

[4] Proceso subneteo
https://github.com/Sloac21/WikiLab3/blob/b052f2f4e96bf86e157b9e5d871896803b726220/Imagen%203%20Redes.jpg
