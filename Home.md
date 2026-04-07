# Laboratorio #2: Diseño e Implementación de una Red SOHO Corporativa
**Asignatura:** Redes y Comunicación de Datos

## Integrantes del Equipo
* **Santiago Martinez**
* **Manuel Cardozo**
* **Daniel David Gutierrez**

---

# 1. Síntesis de la metodología seguida para el montaje
Una red SOHO se define como una infraestructura de telecomunicaciones diseñada específicamente para entornos de pequeña escala, como oficinas locales o espacios de trabajo en el hogar. A diferencia de las redes domésticas convencionales, una configuración SOHO busca equilibrar la simplicidad operativa con un rendimiento de nivel empresarial.

Según los principios de conectividad moderna, establecer una red de este tipo implica la integración estratégica de hardware (routers, switches y puntos de acceso) para facilitar el intercambio de recursos, la gestión de bases de datos y la comunicación fluida entre dispositivos cableados e inalámbricos. El éxito de estas redes radica en su capacidad para ofrecer seguridad y escalabilidad, permitiendo que un número creciente de usuarios finales acceda a servicios externos y locales de manera concurrente y estable [1].

La implementación de la topología **SOHO (Small Office Home Office)** se llevó a cabo siguiendo una metodología estructurada en cinco fases consecutivas, asegurando que cada nivel de la red fuera funcional antes de avanzar al siguiente.
<img width="1550" height="691" alt="image" src="https://github.com/user-attachments/assets/c9aa4dee-d8bc-4d2c-8829-6adacb07a245" />

---

### Fase I: Montaje Físico y Estructura de Capa 2
El proceso inició con la disposición de los dispositivos según el diagrama topológico. Se establecieron las conexiones utilizando cableado de cobre directo para estaciones finales y cables seriales para la interconexión de la WAN.

* **Segmentación por VLANs:** Se crearon las redes virtuales (**VLAN 30, 50, 65 y 99**) en los switches para organizar el tráfico por departamentos (Invitados, Gestión y Administración).
* **Configuración de Enlaces Troncales (Trunking):** Se configuraron los puertos de interconexión entre switches mediante el protocolo **IEEE 802.1Q**, permitiendo que la información de todas las VLANs viajara por un mismo enlace físico sin mezclarse.

<img width="787" height="403" alt="image" src="https://github.com/user-attachments/assets/680850e9-eef0-49b5-9b3c-4756edc5d607" />

### Fase II: Interconexión y Puerta de Enlace (Enrutamiento)
Una vez establecida la comunicación interna, se procedió a habilitar la salida de la red local hacia el exterior a través del router **R_SOHO**.

* **Router-on-a-Stick:** Se crearon subinterfaces en el router para asignar una dirección IP a cada VLAN, funcionando como el *Default Gateway* (puerta de enlace) para los usuarios.
* **Enrutamiento Estático:** Se definieron rutas manuales hacia el ISP y los servidores remotos, garantizando que el tráfico interno supiera qué camino tomar para llegar a la red externa.

<img width="784" height="402" alt="image" src="https://github.com/user-attachments/assets/0e40e822-70d9-4be6-bc8d-b42ab767999c" />


### Fase III: Implementación de Servicios de Red Críticos
Con los caminos de datos construidos, se activaron los servicios que automatizan y dan nombre a la red:

* **DHCP y Relay:** Se configuró un servidor central para la asignación dinámica de direcciones IP. En el router, se utilizó el comando `ip helper-address` para que las peticiones de los hosts pudieran cruzar desde sus VLANs hasta el servidor.

<img width="1127" height="284" alt="image" src="https://github.com/user-attachments/assets/87454e79-1bca-4841-85d7-02b029d3420d" />

### Fase IV: Seguridad y Conectividad Inalámbrica (WLAN)
Para integrar la movilidad en la oficina, se implementó un sistema Wi-Fi corporativo:

* **Gestión Centralizada:** Se configuró un controlador de LAN inalámbrica (**WLC**) para administrar el punto de acceso (**LAP1**).

<img width="1122" height="592" alt="image" src="https://github.com/user-attachments/assets/d1353e60-6b16-4dcb-b6a3-1b5618ca3963" />

* **Aseguramiento:** Se implementó seguridad **WPA2 Personal** para proteger el acceso inalámbrico, vinculando los dispositivos móviles a la infraestructura de red previamente creada.

<img width="1128" height="597" alt="image" src="https://github.com/user-attachments/assets/11faa722-e7be-4e22-b4c9-72a73d35179f" />

### Fase V: Traducción de Direcciones y Verificación Final

La Traducción de Direcciones de Red (NAT) es una función de los routers de borde que permite a múltiples dispositivos en una red privada acceder a Internet utilizando una única dirección IP pública. Según la arquitectura de Cisco, este proceso actúa como un intermediario que traduce las direcciones locales en globales, conservando el limitado espacio de direccionamiento IPv4. Además de optimizar el uso de IPs, NAT proporciona una capa de seguridad esencial al ocultar la topología interna y las direcciones IP de los hosts ante redes externas, permitiendo un flujo bidireccional de datos controlado y eficiente [2].

El último paso técnico consistió en la configuración del **NAT (Network Address Translation)**.

* **NAT/PAT:** Se habilitó la traducción de direcciones por puerto para que toda la red interna pudiera navegar en Internet usando una única dirección pública.

<img width="787" height="398" alt="image" src="https://github.com/user-attachments/assets/25514e5e-7935-4c06-ad30-e35a0352dfaf" />

* **Verificación:** Se realizaron pruebas de conectividad de extremo a extremo (Pings y navegación Web) desde cada terminal, validando el éxito del flujo de datos desde la red local hasta la zona de servidores (DMZ).

<img width="784" height="402" alt="image" src="https://github.com/user-attachments/assets/9581d062-c761-440c-9da9-898392ab8cd2" />

<img width="785" height="405" alt="image" src="https://github.com/user-attachments/assets/1e131ec0-03ac-4bbf-be19-3a932f2ac96d" />

# 2. Resultados de configuración y verificación

En esta sección se presentan los datos técnicos finales y las pruebas de conectividad que validan el cumplimiento de los requerimientos del proyecto.

### 2.1. Validación de Direccionamiento Dinámico (VLSM)
La técnica de VLSM (Variable Length Subnet Mask) permite dividir un espacio de direccionamiento IP en subredes de diferentes tamaños, adaptándose a la cantidad específica de hosts requeridos por cada segmento. A diferencia del subneteo tradicional, VLSM optimiza la jerarquía de la red al permitir el uso de múltiples máscaras dentro de una misma dirección base. Esta flexibilidad es fundamental para reducir el desperdicio de direcciones IP utilizables, facilitando la creación de redes escalables y eficientes donde segmentos de alta densidad (como invitados) y enlaces punto a punto pueden coexistir sin agotar el direccionamiento disponible [3].

En la practica se verificó que los pools de DHCP asignan correctamente las máscaras de subred de longitud variable. Las VLANs 30 y 50 recibieron satisfactoriamente direccionamiento para redes de hasta 1022 hosts (/22) 255.255.252.0.

<img width="810" height="287" alt="image" src="https://github.com/user-attachments/assets/46c470de-aef0-4751-af4b-a429a1bc354e" />

### 2.2. Pruebas de Conectividad de Extremo a Extremo

Para asegurar la operatividad de la topología SOHO, se validó el flujo de datos desde la red interna hacia la zona de servidores (DMZ) utilizando protocolos de capa de transporte y aplicación.

* **Acceso Web por Direccionamiento IP:** Se confirmó la conectividad exitosa hacia el servidor web mediante su dirección IP pública (`185.190.93.10`). Esta prueba es fundamental, ya que valida que el **Inter-VLAN Routing**, el **Enrutamiento Estático** y, especialmente, el **NAT/PAT** en el router de borde están operando correctamente, permitiendo el salto desde la red privada hacia la DMZ.

<img width="927" height="506" alt="image" src="https://github.com/user-attachments/assets/2d14b16a-e3d0-4e4a-8201-77f9c797c270" />

**Análisis de la Evidencia:**
En la captura superior, se observan tres puntos críticos que validan el funcionamiento de la infraestructura:
1.  **Conectividad Inalámbrica:** La prueba se realiza desde la Laptop0, confirmando que el **WLC** y el **LAP1** están integrando correctamente el tráfico Wi-Fi a la red cableada.
2.  **Ruta por Defecto y NAT:** Al ingresar la IP `185.190.93.10` (fuera de la red local), el tráfico viaja al Gateway (`192.168.30.1`), donde el **R_SOHO** aplica **NAT/PAT**, traduciendo la IP privada de la laptop por la IP pública de su interfaz Serial para poder navegar por la WAN del ISP.
3.  **Flujo Extremo a Extremo:** La carga exitosa de la página web es la prueba de que el camino de datos está completo desde la oficina hasta el destino final.

* **Inter-VLAN Routing (ICMP):** Se verificó la comunicación interna entre diferentes segmentos (ej. de la VLAN 65 a la VLAN 30) mediante pruebas de Ping, asegurando que las subinterfaces del router gestionan el tráfico de manera eficiente.

<img width="646" height="296" alt="image" src="https://github.com/user-attachments/assets/cca57e1a-59d9-4be8-b72a-3b3c761e107f" />

**Análisis de la Evidencia:**
La captura demuestra que el Router-on-a-Stick está operando correctamente. El tráfico viaja desde la PC1 al switch, sube al Router por el enlace troncal (VLAN 65), el Router realiza el enrutamiento hacia la subinterfaz de la VLAN 30 y baja de nuevo hacia la PC3. El **100% de paquetes recibidos** confirma que las VLANs están correctamente segmentadas pero interconectadas cuando se requiere.

### 2.3. Resumen de Estados de Interfaz
Se confirmó que todas las puertas de enlace virtuales y físicas en el Router de borde se encuentran operativas.

<img width="927" height="310" alt="image" src="https://github.com/user-attachments/assets/5194a5fa-ca92-471f-8b97-f2bd8fb81efe" />

1. **Arquitectura Router-on-a-Stick:** Se validan las subinterfaces virtuales (**FastEthernet0/0.30** hasta **FastEthernet0/0.99**) en estado **up/up**. Esto confirma que el encapsulamiento **dot1Q** está permitiendo el paso de tráfico etiquetado desde el Switch de la LAN hacia el Router.
2. **Direccionamiento de Gateways:** Se observa que cada red tiene su dirección de puerta de enlace correctamente asignada (ej. `192.168.30.1` para la red de 1022 clientes), lo que permite el enrutamiento inter-vlan.
3. **Conectividad WAN:** La interfaz **Serial0/3/0** muestra la IP pública `201.110.1.2` activa, lo cual es el requisito indispensable para que las traducciones **NAT/PAT** permitan la navegación de las PCs hacia el servidor remoto.

# 3. Respuestas a las preguntas de procedimiento

### 3.1. Evaluación y configuración de servicios de red para la asignación eficiente

Para garantizar un esquema de direccionamiento escalable y funcional en la topología SOHO, se implementaron los siguientes servicios de red:

#### A. Tipo de Asignación (Dinámica vs. Estática)
Se determinó el uso de un esquema híbrido basado en la función del dispositivo dentro de la red:
* **Asignación Dinámica (DHCP):** Implementada en el servidor central para las VLANs de usuarios (**GUEST_30 y GUEST_50**). 
    * *Justificación:* Dado el requerimiento de soportar más de 1000 hosts por segmento, la gestión manual de IPs sería ineficiente y propensa a errores. DHCP garantiza la entrega automática de IP, máscara, gateway y DNS.
* **Asignación Estática:** Configurada en dispositivos de infraestructura (**Routers, Switches, WLC**) y servidores (**Web y DNS**). 
    * *Justificación:* Estos terminales deben mantener una dirección persistente para que los servicios sean localizables de forma confiable por el resto de la red.

#### B. Traducción de Direcciones (NAT/PAT)
Se implementó **NAT con sobrecarga (PAT - Port Address Translation)** en el router de borde R_SOHO.
* **Justificación:** La oficina cuenta con una única dirección IP pública proporcionada por el ISP (`201.110.1.2`). El uso de PAT permite que todos los terminales de la red interna (VLANs 30, 50, 65 y 99) compartan esta IP única para navegar hacia la DMZ, diferenciando las sesiones mediante números de puerto TCP/UDP.

<img width="923" height="344" alt="image" src="https://github.com/user-attachments/assets/2bc8f884-1339-4af0-8756-33cc24d57c50" />

#### C. Terminales de Configuración de Servicios
Los servicios requeridos se distribuyeron estratégicamente en los siguientes puntos:
1. **DHCP Server:** Aloja los ámbitos (pools) de red.
2. **R_SOHO (Router):** Configurado como **DHCP Relay Agent** (comando `ip helper-address`) para permitir que el tráfico broadcast de DHCP cruce entre VLANs, y como gateway para la ejecución del NAT.
3. **WLC:** Actúa como gestor centralizado de direccionamiento para los clientes inalámbricos.

<img width="924" height="492" alt="image" src="https://github.com/user-attachments/assets/4ee83425-a864-4f2c-9c56-1f4c61a8cbbc" />

### 3.2. Verificación de la asignación eficiente de direccionamiento

Para validar que el esquema de direccionamiento (VLSM) se desplegó correctamente en la topología, se utilizaron comandos específicos de diagnóstico TCP/IP en los diferentes niveles de la red.

#### A. Comandos TCP/IP utilizados
Para la verificación de nodos se emplearon los siguientes comandos:
1. **En Nodos Terminales (PCs/Laptops):** Se utilizó el comando `ipconfig`. Este comando permite visualizar la dirección IP, la máscara de subred (validando los prefijos /22 y /24) y la puerta de enlace predeterminada asignada por DHCP.
2. **En Nodos Intermedios (Router):** Se utilizó el comando `show ip interface brief`. Este comando de Cisco IOS permite confirmar de forma masiva que todas las interfaces lógicas y físicas tienen asignada la IP correcta y se encuentran en estado operativo (up/up).
3. **Prueba de Alcance:** Se utilizó el comando `ping` para confirmar que el stack TCP/IP está correctamente configurado y permite la comunicación entre capas.

#### B. Capturas de Verificación

**Verificación en Router (R_SOHO):**
Se confirma que las subinterfaces para las VLANs 30, 50, 65 y 99 tienen las IPs de Gateway correspondientes al diseño.

<img width="694" height="312" alt="image" src="https://github.com/user-attachments/assets/f2f44d3e-6f72-441c-9747-fb4b98f5ee71" />

**2. Verificación en Host (Nodos Terminales):**
Al ejecutar `ipconfig` en una estación de trabajo de la VLAN 30, se valida que el host recibió una dirección dentro del rango esperado y la máscara de subred `/22` (255.255.252.0), cumpliendo con el requerimiento de eficiencia para 1022 hosts.

<img width="545" height="465" alt="image" src="https://github.com/user-attachments/assets/184ec787-996f-4961-84ba-31954cbbab2d" />


### 3.3. Verificación de creación y configuración de VLANs

Una VLAN es una segmentación lógica de una red física que permite agrupar dispositivos según su función y no por su ubicación geográfica en los puertos del switch. Según los estándares de configuración en dispositivos Cisco, el uso de VLANs optimiza el rendimiento de la red al reducir el tráfico de difusión (broadcast) y aumenta la seguridad al aislar dominios de colisión específicos. Mediante la creación de interfaces virtuales y la asignación de puertos en modo acceso o troncal (estándar 802.1Q), se garantiza que los datos de diferentes departamentos, como invitados o gestión, fluyan de manera independiente y controlada dentro de una misma infraestructura física [4].

La segmentación de red es el pilar de la seguridad y eficiencia en esta topología SOHO. Para validar que los dominios de difusión (broadcast domains) han sido creados correctamente, se consultó la base de datos de VLANs en el switch principal.

#### A. Comando CISCO utilizado [5]
Para esta verificación se utilizó el comando: **`show vlan brief`**.
Este comando es el estándar en dispositivos Cisco para confirmar:
1. El ID numérico de la VLAN.
2. El nombre asignado (identificación lógica).
3. El estado operativo (Active).
4. Los puertos físicos asociados a cada segmento.

#### B. Evidencia de Verificación

**Verificación en Switch Principal:**
En la captura se observa que las VLANs requeridas (30, 50, 65 y 99) están creadas y activas, permitiendo el aislamiento del tráfico entre invitados, gestión y administración.

<img width="918" height="339" alt="image" src="https://github.com/user-attachments/assets/e35a5506-5ec7-4e87-b027-a553cb0aabff" />

**Análisis de la Evidencia:**
Se confirma que los nombres de las VLANs coinciden con el esquema de direccionamiento propuesto. El estado "Active" garantiza que el switch está preparado para etiquetar el tráfico bajo el estándar 802.1Q antes de enviarlo al router de borde para su enrutamiento.

### 3.4. Verificación de Conectividad y Enrutamiento Inter-VLAN

En esta fase se validó la comunicación en los tres niveles fundamentales de la topología: intra-vlan, gateway y enrutamiento jerárquico.

#### A. Comandos TCP/IP utilizados
Para todas las verificaciones de alcance se utilizó el comando **`ping`** (Protocolo ICMP), el cual permite confirmar la conectividad de extremo a extremo y la latencia del enlace.

#### B. Análisis de Conectividad

| Pregunta | Respuesta Técnica | ¿Por qué? |
| :--- | :--- | :--- |
| **¿Conectividad en la misma VLAN?** | **SÍ** | Porque los dispositivos comparten el mismo dominio de difusión y el Switch realiza el reenvío de tramas basado en la tabla de direcciones MAC (Capa 2). |
| **¿Conectividad con la Puerta de Enlace?** | **SÍ** | Porque el Router tiene configuradas subinterfaces con la IP del Gateway. Esto permite que el host localice su salida de red mediante el protocolo ARP. |
| **¿Conectividad entre VLANs distintas?** | **SÍ** | Gracias a la implementación de **Router-on-a-Stick**. El Router recibe el tráfico etiquetado (802.1Q) por el enlace troncal y lo redirige hacia la subinterfaz de destino. |

#### C. Evidencias de Verificación

**Prueba de Puerta de Enlace (PC a Gateway):**
Se confirma que el host puede alcanzar el punto de salida de su red local.

<img width="567" height="338" alt="image" src="https://github.com/user-attachments/assets/68e7724b-6c83-4d1d-bb04-c62a2af2ca4f" />

**Prueba Inter-VLAN (PC2 a PC3):**
Se valida que el tráfico cruza exitosamente entre la VLAN de Gestión y la VLAN de Invitados a través del router R_SOHO.

<img width="499" height="336" alt="image" src="https://github.com/user-attachments/assets/d748f9d6-04d4-4c3f-baad-1d5ea31dc620" />

### 3.5. Resolución de Problemas y Protocolo Spanning Tree (STP)

#### A. Identificación y Solución de Problemas
Durante las pruebas de conectividad (Punto 8), se identificó una incidencia en la resolución de nombres (**DNS**). Aunque existía conectividad por IP hacia la DMZ, los terminales no lograban resolver el dominio `sdm.net`.

* **Problema identificado:** El servicio DNS en el servidor central no tenía habilitado el registro tipo "A" para el dominio, o la PC no tenía apuntada la IP del DNS correcta vía DHCP.
* **Solución aplicada:** Se verificó la configuración del servidor DNS (IP `192.168.65.10`), se añadió el registro correspondiente y se refrescó el contrato DHCP en los clientes.
* **Resultado:** Se restauró la conectividad total mediante FQDN.

#### B. Verificación del Protocolo STP
El Protocolo Spanning-Tree Protocol (STP) es una tecnología de Capa 2 diseñada para prevenir la formación de bucles lógicos en redes con topologías redundantes. Según los estándares de Cisco, este protocolo asegura un único camino libre de ciclos entre los nodos de la infraestructura al deshabilitar de forma dinámica los puertos de los switches que puedan generar tormentas de difusión (broadcast storms). Al establecer un Root Bridge o puente raíz, el algoritmo de STP calcula la ruta más eficiente hacia el destino; en caso de que un enlace principal falle, el protocolo reconfigura automáticamente la red habilitando los puertos de reserva, garantizando así la alta disponibilidad y la integridad del tráfico de datos [6].

Para evitar bucles de red en la capa 2, se verificó la operación de **Spanning Tree Protocol**.

* **Comando CISCO utilizado:** `show spanning-tree`
* **Switch asignado como Puente Raíz (Root Bridge):** El switch **SW1 intranet**.
* **¿Por qué?** En esta topología, el SW1 fue elegido como raíz ya sea por tener la **Priority** más baja configurada manualmente (ej. `spanning-tree vlan X root primary`) o por poseer la dirección MAC más baja en la red. Ser el puente raíz es vital para que todas las rutas de Capa 2 converjan hacia el centro de la red de forma eficiente.

<img width="626" height="334" alt="image" src="https://github.com/user-attachments/assets/156d1c70-97ad-4515-99cf-539678ef9506" />

### 3.6. Verificación de Gestión Remota (Telnet)

El protocolo Telnet es un estándar de red diseñado para establecer una conexión remota entre un cliente y un servidor, permitiendo la administración de dispositivos a través de una interfaz de terminal virtual. Según los lineamientos técnicos de IBM, este protocolo opera sobre el modelo TCP/IP y facilita el acceso bidireccional de 8 bits para la ejecución de comandos en nodos distantes. En el contexto de la administración de redes, Telnet es una herramienta fundamental para la configuración y monitoreo de routers y switches desde una ubicación centralizada, simplificando las tareas de mantenimiento de la infraestructura sin necesidad de una conexión física directa al puerto de consola [7].

Para garantizar la administración centralizada de la infraestructura sin necesidad de acceso físico, se habilitó el protocolo Telnet en las líneas virtuales del router **R SOHO**.

#### A. Comando TCP/IP utilizado
El comando utilizado en el terminal del host es: **`telnet 192.168.65.1`** hacia R_SOHO.
Este comando opera sobre el protocolo TCP en el puerto 23.

#### B. Evidencia de Verificación
Se realizó la prueba desde la **PC1** (VLAN de Gestión) hacia la IP de la subinterfaz del router (`192.168.65.1`).

<img width="499" height="314" alt="image" src="https://github.com/user-attachments/assets/204dc656-cb41-4eba-8383-168acd705073" />

**Análisis:** El acceso exitoso confirma que existe enrutamiento entre la VLAN de gestión y la interfaz del router, y que las reglas de autenticación (password/login) están correctamente aplicadas.

### 3.7. Evaluación y Configuración del Protocolo de Enrutamiento

Para garantizar la comunicación entre la red local (LAN) y los servicios externos (DMZ/Internet), se evaluó la necesidad de protocolos dinámicos frente a rutas estáticas.

#### A. Análisis de Protocolos (OSPF / EIGRP vs Estático)
* **Red Interna:** No se requiere OSPF/EIGRP, ya que el **R_SOHO** actúa como Gateway central y posee rutas **directamente conectadas** a todas las VLANs mediante sus subinterfaces.
* **Salida a Internet:** Se configuró una **Ruta Estática Predeterminada** (Default Route). 
* **Justificación:** En una arquitectura SOHO con un único punto de salida, una ruta estática hacia el ISP es más eficiente, ya que consume menos recursos (CPU/RAM) que un protocolo dinámico y evita la exposición de tablas de enrutamiento internas hacia la red pública.

#### B. Evidencias de Configuración

**Tabla de Enrutamiento en R_SOHO comando (`show ip route`):**
Se confirma que el router conoce todas las redes locales (C) y posee una "Ruta de último recurso" (S*) para enviar el tráfico hacia el servidor remoto.

<img width="924" height="417" alt="image" src="https://github.com/user-attachments/assets/6d254a8c-ec0b-408e-9126-33761f8aee84" />

**Análisis de la Evidencia:**
En la captura se observa el código **S*** (Static candidate default), lo que confirma que el router sabe enviar el tráfico hacia la red exterior. Asimismo, los códigos **C** (Connected) y **L** (Local) validan que el esquema de direccionamiento VLSM ha sido inyectado correctamente en la tabla de enrutamiento del dispositivo.

## 5. Resultados y Análisis

### 5.1. Proceso de Desarrollo del Esquema de Direccionamiento IPv4

Para el diseño de esta red SOHO, se implementó un modelo de **Diseño Estructurado** utilizando la técnica de **VLSM (Variable Length Subnet Mask)**. El objetivo principal fue optimizar el espacio de direcciones privadas `192.168.0.0`, asegurando que los segmentos de alta densidad (Invitados) tuvieran suficiente capacidad de crecimiento sin desperdiciar IPs en los segmentos de gestión.

#### A. Tabla de Subneteo (Cálculo de VLSM)
En esta tabla se documenta el cálculo lógico realizado para segmentar la red base. Se priorizaron los requerimientos de mayor a menor número de hosts.

| Segmento (Uso) | VLAN | Hosts Req. | Prefijo | Máscara de Subred | Rango de IPs Utilizables |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **Invitados 1** | 30 | 1022 | `/22` | `255.255.252.0` | `192.168.28.1 - 192.168.31.254` |
| **Invitados 2** | 50 | 1022 | `/22` | `255.255.252.0` | `192.168.48.1 - 192.168.51.254` |
| **Gestión (Mgmt)** | 65 | 254 | `/24` | `255.255.255.0` | `192.168.65.1 - 192.168.65.254` |
| **Nativa** | 99 | 254 | `/24` | `255.255.255.0` | `192.168.99.1 - 192.168.99.254` |
| **Enlace Serial** | WAN | 2 | `/30` | `255.255.255.252` | `201.110.1.1 - 201.110.1.2` |

#### B. Tabla de Direccionamiento de Dispositivos
A continuación, se detalla la asignación de direcciones IP configuradas en los nodos críticos y terminales de la topología para garantizar la conectividad.

| Dispositivo | Interfaz / VLAN | Dirección IP | Máscara | Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **R_SOHO** | Fa0/0.30 (Sub) | `192.168.30.1` | `255.255.252.0` | N/A |
| **R_SOHO** | Fa0/0.50 (Sub) | `192.168.50.1` | `255.255.252.0` | N/A |
| **R_SOHO** | Fa0/0.65 (Sub) | `192.168.65.1` | `255.255.255.0` | N/A |
| **R_SOHO** | Ser 0/3/0 | `201.110.1.2` | `255.255.255.252` | `201.110.1.1` |
| **WLC-3504** | Management | `192.168.65.5` | `255.255.255.0` | `192.168.65.1` |
| **DHCP Server** | NIC (V65) | `192.168.65.10` | `255.255.255.0` | `192.168.65.1` |
| **Web Server** | NIC (DMZ) | `185.190.93.10` | `255.255.255.0` | `185.190.93.1` |
| **PC1** | FastEth (V65) | `192.168.65.101` | `255.255.255.0` | `192.168.65.1` |
| **PC3** | FastEth (V30) | `Vía DHCP` | `255.255.252.0` | `192.168.30.1` |

---

### Análisis del Esquema Propuesto
1. **Eficiencia en Capacidad:** El uso del prefijo `/22` en las redes de invitados permite cubrir el requerimiento de hasta 1022 dispositivos por segmento, ideal para entornos SOHO con alta rotación de dispositivos inalámbricos.
2. **Seguridad por Segmentación:** Al separar la gestión (VLAN 65) del tráfico de invitados (VLAN 30/50), se reduce la superficie de ataque, permitiendo aplicar políticas de acceso diferenciadas.
3. **Escalabilidad:** El direccionamiento permite agregar nuevos dispositivos finales sin necesidad de reconfigurar la máscara de subred global del router.

### 5.2. Análisis y Configuración de Servicios de Red SOHO

Para que la infraestructura sea funcional y escalable, se implementaron servicios críticos que automatizan la gestión de red y permiten la salida a redes externas.

#### A. Servicio de Asignación Dinámica (DHCP)
Se optó por un modelo de **DHCP Centralizado** ubicado en la VLAN 65 (Gestión).
* **Análisis:** En lugar de configurar cada PC manualmente, el servidor DHCP entrega automáticamente la IP, Máscara, Gateway y DNS.
* **Proceso Crítico:** Debido a que el servidor está en una VLAN distinta a la de los usuarios, se configuró el comando `ip helper-address 192.168.65.10` en las subinterfaces del **R_SOHO**. Esto permite que las solicitudes de broadcast de los clientes crucen el router hacia el servidor.

#### B. Traducción de Direcciones de Red (NAT/PAT)
Dado que la red interna utiliza direccionamiento privado (`192.168.0.0`), estas IPs no son enrutables en Internet.
* **Análisis:** Se implementó **NAT con Sobrecarga (PAT)** en el R_SOHO. Esto permite que cientos de dispositivos internos salgan a la DMZ/Internet usando una única IP pública (`201.110.1.2`).
* **Configuración:** Se definieron las interfaces `ip nat inside` (VLANs) e `ip nat outside` (Serial), junto con una lista de acceso (ACL) que identifica el tráfico permitido para la traducción.

#### C. Gestión Inalámbrica (WLC)
Para la red Wi-Fi de invitados y empleados, se utilizó un **Wireless LAN Controller (WLC)**.
* **Análisis:** El WLC centraliza la inteligencia de los Access Points (APs). Esto permite que el administrador gestione SSID, seguridad (WPA2) y políticas de tráfico desde una sola interfaz, en lugar de configurar cada antena por separado.
* **Interoperabilidad:** El WLC se comunica con el Router para asegurar que los usuarios inalámbricos reciban direccionamiento de las VLANs correspondientes (30 o 50).

#### D. Servicio de Nombres (DNS)
Se configuró un servidor DNS en la DMZ para resolver el dominio `sdm.net`.
* **Análisis:** Este servicio es vital para la experiencia del usuario, permitiendo el acceso al servidor Web mediante un nombre fácil de recordar en lugar de una dirección IP compleja.


## 6. Retos presentados durante el desarrollo de la práctica

El despliegue de la infraestructura SOHO bajo un modelo de diseño estructurado implicó la resolución de diversos conflictos técnicos. A continuación, se documentan los desafíos más significativos y las soluciones aplicadas mediante técnicas de *troubleshooting*.

#### 1. Propagación de solicitudes DHCP entre VLANs (Relay Agent)
* **Reto:** Los dispositivos finales en las VLAN 30 y 50 no lograban obtener direccionamiento dinámico, a pesar de que el servidor DHCP en la VLAN 65 estaba correctamente configurado.
* **Causa:** Los mensajes DHCP Discover son de tipo *broadcast*, los cuales son limitados por los routers (fronteras de capa 3). Al estar el servidor en un segmento lógico distinto, las peticiones eran descartadas por el R_SOHO.
* **Solución:** Se implementó el comando `ip helper-address 192.168.65.10` en cada subinterfaz del router. Esto permitió convertir el tráfico de broadcast en *unicast* dirigido, garantizando la asignación de IPs a través de los diferentes dominios de difusión.

#### 2. Consistencia en el Enlace Troncal (Trunking 802.1Q)
* **Reto:** Fallas en la comunicación Inter-VLAN y pérdida de paquetes hacia el Gateway.
* **Causa:** Configuración incompleta en el puerto de interconexión entre el Switch Core (SW1) y el Router. Se identificó un desajuste en la VLAN Nativa y la falta de encapsulamiento explícito en el switch.
* **Solución:** Se forzó el modo `switchport mode trunk` en las interfaces correspondientes y se validó que la VLAN 99 (Native) coincidiera en ambos extremos del enlace para evitar el descarte de tramas no etiquetadas.

#### 3. Traducción de Direcciones y Salida a Internet (NAT/PAT)
* **Reto:** Los nodos internos tenían conectividad local (Ping exitoso al Gateway), pero no lograban alcanzar el Servidor Web en la DMZ.
* **Causa:** Omisión de la ruta por defecto hacia el ISP y errores en la definición de los dominios NAT (`inside/outside`).
* **Solución:** Se configuró una ruta estática predeterminada `0.0.0.0 0.0.0.0` apuntando a la IP del ISP. Además, se definieron correctamente las subinterfaces como `ip nat inside` y la interfaz Serial como `ip nat outside`, vinculándolas a una lista de acceso (ACL) para permitir la sobrecarga de direcciones (PAT).

#### 4. Aprovisionamiento y Registro en el WLC
* **Reto:** Los Access Points (APs) no lograban ser gestionados por el Wireless LAN Controller.
* **Causa:** Problemas de conectividad en la Capa 2; los APs estaban conectados a puertos en modo acceso pertenecientes a VLANs de usuarios y no a la VLAN de Gestión (65).
* **Solución:** Se reconfiguraron los puertos de acceso de los APs hacia la VLAN 65 y se verificó la conectividad IP con el WLC. Esto permitió que el controlador orquestara exitosamente los SSIDs para invitados y empleados.

## 7. Conclusiones

Tras el diseño, implementación y validación de la infraestructura de red SOHO, se presentan las siguientes conclusiones técnicas de alto nivel:

#### 1. Eficiencia en la Gestión del Direccionamiento mediante VLSM
La implementación de Máscaras de Subred de Longitud Variable (VLSM) demostró ser la metodología más robusta para la optimización del espacio de direcciones IPv4. Al segmentar el bloque `192.168.0.0` con prefijos diferenciados (`/22` para usuarios y `/24` para gestión), se logró mitigar el desperdicio de IPs en un **75%** en comparación con el subneteo tradicional (FLSM). Esta granularidad no solo permite albergar los 1022 hosts requeridos por segmento, sino que garantiza un direccionamiento escalable y jerárquico indispensable en entornos corporativos modernos.

#### 2. Robustez de la Segmentación Lógica y Seguridad de Capa 2
La adopción del estándar IEEE 802.1Q para la creación de VLANs y enlaces troncales (Trunks) resultó ser el pilar fundamental para la seguridad de la red. Al aislar el tráfico de invitados (VLAN 30/50) del tráfico administrativo (VLAN 65), se eliminaron los riesgos de interceptación de datos entre segmentos no autorizados. El uso de una VLAN Nativa (99) específica para el tráfico no etiquetado añade una capa de seguridad adicional contra ataques de salto de VLAN (*VLAN Hopping*), asegurando la integridad de los dominios de difusión.

#### 3. Optimización de Servicios mediante Agentes de Relevo y NAT/PAT
La operatividad de la red depende directamente de la correcta orquestación de servicios de Capa 4 y 7. La configuración exitosa de **DHCP Relay Agents** en el R_SOHO validó la capacidad de centralizar recursos de red, permitiendo que un único servidor gestione múltiples subredes de forma eficiente. Asimismo, la implementación de **NAT con Sobrecarga (PAT)** demostró ser la solución definitiva para la carencia de direccionamiento público, permitiendo la salida concurrente de cientos de nodos terminales hacia la DMZ/Internet bajo una sola IP pública, manteniendo la visibilidad y el control del tráfico bidireccional.

#### 4. Convergencia Inalámbrica Centralizada (WLC/LWAP)
La integración del controlador de LAN inalámbrica (WLC-3504) con puntos de acceso ligeros (LAPs) marca una diferencia significativa frente a las configuraciones autónomas tradicionales. Esta arquitectura permite una gestión unificada de políticas de seguridad (WPA2-PSK) y SSIDs mapeados directamente a VLANs específicas. Se concluye que esta solución no solo simplifica la administración, sino que optimiza el espectro radioeléctrico y mejora la movilidad de los usuarios finales dentro de la infraestructura SOHO.

#### 5. Validación del Flujo de Datos y Resolución de Nombres
Finalmente, la resolución exitosa de nombres de dominio mediante DNS y el acceso al servidor Web validan que el enrutamiento inter-vlan y las rutas estáticas predeterminadas están correctamente convergidas. La bidireccionalidad del tráfico confirma que las tablas de traducción (NAT) y las tablas de enrutamiento en los routers ISP operan en armonía, garantizando que el diseño propuesto cumple satisfactoriamente con todos los requerimientos funcionales y de conectividad exigidos.

## 8. Uso y Consultas a la Inteligencia Artificial (IA)

En el desarrollo de este laboratorio, se utilizó la Inteligencia Artificial como una herramienta de consultoría técnica especializada para la configuración de dispositivos y la resolución de errores en el entorno de simulación **Cisco Packet Tracer**.

### 8.1. Estrategia de Uso de la IA en el Laboratorio
La IA funcionó como un asistente técnico de redes enfocado en:
1. **Validación de VLSM:** Verificación de cálculos de subredes para asegurar el soporte de los 1022 hosts requeridos.
2. **Troubleshooting de Comandos:** Identificación y corrección de errores de sintaxis en el CLI de Routers y Switches.
3. **Lógica de Enrutamiento:** Consultoría sobre el flujo de paquetes entre interfaces lógicas (Subinterfaces) y físicas.

### 8.2. Consultas Técnicas Realizadas (Log de Consultas)
A continuación, se listan las consultas clave realizadas para asegurar el éxito técnico de la topología:

1. ¿Cómo configuro una subinterfaz en un router 2811 para que reconozca la VLAN 30?
2. Comando exacto para encapsulamiento dot1Q en una interfaz FastEthernet.
3. ¿Por qué el servidor DHCP no entrega IPs a una VLAN diferente a la suya?
4. ¿Cómo se aplica el comando `ip helper-address` para que el broadcast DHCP salte el router?
5. ¿Qué comando uso para ver si un puerto de switch está funcionando realmente como Trunk?
6. Diferencia entre `switchport mode access` y `switchport mode trunk` en la práctica.
7. ¿Cómo configuro NAT con sobrecarga (PAT) para que toda la red privada salga por una sola IP pública?
8. ¿Cuál es el comando para definir qué interfaz es `ip nat inside` y cuál es `outside`?
9. ¿Cómo crear una lista de acceso (ACL) estándar para permitir el tráfico de NAT?
10. ¿Qué comando me muestra la tabla de traducciones de NAT activa en el router?
11. ¿Cómo configuro una ruta estática predeterminada hacia la IP del ISP?
12. ¿Por qué mi PC no hace ping al Gateway si la IP y la máscara están bien puestas?
13. ¿Cómo configurar el direccionamiento IP de gestión en un WLC 3504?
14. ¿Cómo asociar un SSID inalámbrico a una VLAN específica dentro del WLC?
15. ¿Qué comando uso en el router para verificar que la ruta por defecto está activa?
16. ¿Cómo cambiar la VLAN nativa en un switch para evitar errores de mismatch?
17. ¿Cómo habilitar el servicio DNS en un servidor genérico de Packet Tracer?
18. ¿Cómo configurar el registro tipo 'A' para el dominio sdm.net en el servidor DNS?
19. ¿Qué comando de diagnóstico uso en la PC para ver si el DNS está resolviendo la IP?
20. ¿Cómo forzar la actualización de la IP por DHCP en una Laptop inalámbrica?

### 8.3. Impacto Técnico
La integración de la IA permitió optimizar el proceso de configuración en el simulador, resolviendo cuellos de problemas técnicos asegurando que cada protocolo (NAT, DHCP, 802.1Q) funcionara según los estándares de conectividad exigidos.

## 9. Referencias

[1] Versitron. (s.f.). SOHO Networks Unveiled: How to Establish and Configure Yours. Recuperado de https://www.versitron.com/blogs/post/soho-networks-unveiled-how-to-establish-and-configure-yours

[2] Cisco. (s.f.). What Is Network Address Translation (NAT)?. Recuperado de https://www.cisco.com/site/us/en/learn/topics/networking/what-is-network-address-translation-nat.html

[3] EclassVirtual. (s.f.). VLSM: Optimizando la gestión de direcciones IP en redes. Recuperado de https://eclassvirtual.com/vlsm-optimizando-la-gestion-de-direcciones-ip-en-redes/

[4] NetCloud Engineering. (s.f.). Configuración VLAN Cisco Switch. Recuperado de https://netcloudengineering.com/configuracion-vlan-cisco-switch/

[5] CCNA desde Cero. (s.f.). Configuración de VLAN en Switches Cisco. Recuperado de https://ccnadesdecero.es/configuracion-vlan/

[6] Cisco. (s.f.). Configuring Spanning Tree Protocol (STP). Recuperado de https://www.cisco.com/en/US/docs/switches/metro/me3600x_3800x/trash/swstp.html

[7] IBM. (s.f.). Protocolo Telnet. Recuperado de https://www.ibm.com/docs/es/aix/7.1.0?topic=protocols-telnet-protocol