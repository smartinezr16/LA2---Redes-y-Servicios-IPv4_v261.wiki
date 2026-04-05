Proyecto: Red Corporativa DASAMA
Bienvenida a la documentación oficial del laboratorio. En esta Wiki se detalla el diseño, configuración y validación de una red empresarial segmentada por VLANs con servicios inalámbricos centralizados.

## Vista General de la Topología Funcional
<img width="1639" height="701" alt="Captura de pantalla 2026-04-05 081020" src="https://github.com/user-attachments/assets/47d862a8-e4a2-425d-9748-fd6bc759f289" />

# 1. Metodología de Montaje, Configuración y Verificación

La implementación de la topología se realizó siguiendo un enfoque de capas (**Cisco Hierarchical Model**), asegurando que cada segmento de red tuviera una función específica y conectividad redundante. A continuación, se detallan las fases ejecutadas:

---

## 1.1. Diseño de Direccionamiento y Subneteo (Variable $X=1$)

El diseño lógico de la red se fundamentó en el uso de una variable asignada ($X=1$) para garantizar un esquema de direccionamiento único. Se aplicó la técnica de **VLSM (Variable Length Subnet Mask)** para maximizar la eficiencia del espacio de direcciones, especialmente en los enlaces seriales.

* **Cálculo de Redes LAN:** Utilizando la semilla $172.18.(octeto).0/24$, se definieron segmentos con capacidad para 254 hosts, ideales para escalabilidad corporativa.
* **Cálculo de Enlaces WAN:** Se aplicaron máscaras **/30** ($255.255.255.252$) en las conexiones punto a punto entre routers, limitando el rango a las 2 IPs necesarias para las interfaces seriales.

### Cuadro de Direccionamiento Resultante ($X=1$):

| Segmento / VLAN | Red de Red | Máscara | Gateway | Propósito |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 30 (Guest)** | `172.18.31.0` | `255.255.255.0` | `172.18.31.1` | Usuarios Invitados |
| **VLAN 50 (Internal)** | `172.18.51.0` | `255.255.255.0` | `172.18.51.1` | Impresoras y PCs Intranet |
| **VLAN 65 (Staff)** | `172.18.66.0` | `255.255.255.0` | `172.18.66.1` | Servidores y Personal |
| **VLAN 99 (Wireless)** | `172.18.99.0` | `255.255.255.0` | `172.18.99.1` | Gestión WLC y Dispositivos |
| **Serial SOHO-ISP** | `86.106.76.4` | `255.255.255.252` | N/A | Enlace WAN Público |
| **Web Server (DMZ)** | `185.190.91.0` | `255.255.255.0` | `185.190.91.1` | Servidor Web Externo |

---

## 1.2. Configuración de la Infraestructura de Switching (Capa 2)

El primer paso consistió en la preparación de los switches `SW2_Intranet` y `SW3_Intranet` para dar soporte a la segmentación por departamentos:

* **Creación de VLANs:** Se configuraron las VLANs de servicios: `VLAN 30`, `VLAN 50`, `VLAN 65` y la `VLAN 99`.
* **Modo Acceso:** Se asignaron los puertos finales (como las **Printers 1 y 2**) a la `VLAN 50`, garantizando que el tráfico de impresión estuviera aislado del resto de la red.
* **Configuración de Trunks y VLAN Nativa:** Se definieron los enlaces troncales entre switches y hacia el router `R_SOHO`. Un paso crítico fue configurar el puerto del Access Point (`Fa0/10`) y el del WLC (`Fa0/24`) como **Trunk con VLAN 99 Nativa**. Esto permitió que el tráfico de gestión (**CAPWAP**) y el tráfico de datos inalámbricos fluyeran sin etiquetas que causaran descartes en el switch.

---

## 1.3. Implementación de la Red Inalámbrica (WLAN)

Se utilizó una arquitectura basada en controladora (**Centralized WLC Deployment**) para gestionar el acceso de dispositivos móviles:

* **Aprovisionamiento del LAP1:** El punto de acceso ligero se conectó al switch y, mediante el intercambio de mensajes en la VLAN 99, logró el registro exitoso en el **WLC 2504**.
* **Configuración de la WLAN:** Se creó el SSID **DASAMA_WIFI**. Se vinculó la interfaz de administración del WLC al **Gateway 172.18.99.1** para permitir la salida de tráfico hacia otras subredes.
* **FlexConnect:** Se habilitó el modo **FlexConnect Local Switching** en el AP para optimizar el reenvío de tráfico directamente en el switch de acceso cuando fuera necesario.

---

## 1.4. Enrutamiento Inter-Edificios y Retorno de Paquetes (Capa 3)

Esta fase fue la más compleja, ya que requería asegurar la visibilidad entre la red inalámbrica de un edificio y los servidores del otro:

* **Rutas Estáticas de Ida:** Se verificó que los routers `R_SOHO` y centrales conocieran la red de servidores `172.18.66.0/24`.
* **Rutas Estáticas de Retorno (Paso Crítico):** Se identificó que los paquetes llegaban al servidor pero no regresaban al Smartphone. Para solucionar esto, se configuraron rutas estáticas en los routers `R_Servers` e `ISP_TX` apuntando hacia la red inalámbrica `172.18.99.0/24` a través de los saltos correspondientes (`86.106.76.5` y `185.190.91.1`). Esto permitió cerrar el ciclo de comunicación (**Round-Trip**).

---

## 1.5. Configuración de Servicios y Verificación Final

* **Servicios Web y DNS:** En el servidor central, se activaron los servicios **HTTP** y **DNS**. Se creó un registro tipo A para el dominio `dasama.net` apuntando a la IP pública del servidor web `185.190.91.10`.
* **Configuración de Clientes:** Se asignaron direcciones IP estáticas al **Smartphone** y la **Tablet**, configurando manualmente el servidor DNS (`172.18.66.5`) y el Gateway (`172.18.99.1`).
* **Metodología de Verificación:** Se utilizó una secuencia lógica de pruebas:
    1.  **Ping local:** Del dispositivo final al Gateway para validar Capa 2.
    2.  **Traceroute:** Para identificar saltos bloqueados en los routers ISP (Capa 3).
    3.  **Nslookup:** Para validar la resolución de nombres del servidor DNS (Capa 7).
    4.  **HTTP Request:** Verificación final mediante el navegador web para confirmar la carga de la página corporativa.

# 2. Resultados y Verificación Detallada de Funcionamiento

En esta sección se documenta de manera técnica la validación de la infraestructura, asegurando que el flujo de datos cumple con las políticas de segmentación y enrutamiento establecidas.

---

## 2.1. Verificación del Direccionamiento en el Host (Capa 3)

Antes de las pruebas de conectividad, se verificó que el **Smartphone0** obtuviera los parámetros de red correctos. Esto valida que la comunicación con el Gateway y la configuración manual es consistente.

| Parámetro | Valor Configurado | Validación |
| :--- | :--- | :--- |
| **Dirección IP** | `172.18.99.150` | Perteneciente a la VLAN 99 |
| **Máscara de Subred** | `255.255.255.0` | Máscara /24 según VLSM |
| **Default Gateway** | `172.18.99.1` | Interfaz Virtual del Router SOHO |
| **DNS Server** | `172.18.66.5` | Apuntando al servidor de servicios |

<img width="982" height="339" alt="image" src="https://github.com/user-attachments/assets/235a284b-a14b-4b7a-a53a-7dc3cd699dcf" />

---

## 2.2. Prueba de Conectividad Extremo a Extremo (ICMP)

Se ejecutó un `ping` desde el **Smartphone0** hacia el **Server-PT (172.18.66.5)**. Esta prueba confirma que el túnel CAPWAP entre el AP y el WLC permite el paso de tráfico de datos y que el Router SOHO puede encaminar paquetes hacia el exterior.

### Evidencia de Ping:
<img width="985" height="390" alt="Captura de pantalla 2026-04-05 081943" src="https://github.com/user-attachments/assets/a51d1966-5d7a-4607-83ba-369b01bdf264" />

* **Análisis Técnico:** La respuesta exitosa indica que la **Ruta de Retorno** en el router `R_Servers` está operativa. Sin esta ruta, el paquete llegaría al servidor pero se perdería al intentar regresar al Smartphone.

---

## 2.3. Diagnóstico de Ruta (Traceroute)

Al realizar el rastreo hacia el servidor web (`185.190.91.10`), se identificó un comportamiento de **bucle de enrutamiento** en los saltos intermedios del ISP.

### Evidencia del Traceroute:
<img width="988" height="689" alt="Captura de pantalla 2026-04-05 083049" src="https://github.com/user-attachments/assets/a777dc6c-96ea-4bf5-9f32-8575a29f92f2" />

**Análisis del Tráfico:**
1.  **Salto 1 (172.18.99.1):** El paquete sale correctamente del Router SOHO.
2.  **Saltos 2-4:** El paquete transita por la red troncal del ISP.
3.  **Salto 5 en adelante:** Se observa un rebote constante entre `185.190.91.1` y `86.106.76.1`. 

**Conclusión técnica:** Aunque existe un bucle en el rastreo de UDP (usado por tracert), el servicio **HTTP (TCP)** y el **Ping (ICMP)** logran establecer conexión debido a que las rutas estáticas de destino final están presentes, pero hay una inconsistencia en las rutas por defecto de los routers intermedios del ISP proporcionado en la guía.

---

## 2.4. Verificación de Servicios de Aplicación (Capa 7 - HTTP)

Finalmente, se valida el acceso al recurso compartido mediante el protocolo HTTP. Se ingresó la IP en el navegador del dispositivo final.

### Evidencia de Navegación:
<img width="983" height="259" alt="Captura de pantalla 2026-04-05 082025" src="https://github.com/user-attachments/assets/7bf3e15f-378f-445b-8fac-d59a44ea5ea8" />

* **Análisis de Capa 7:** La carga del mensaje **"Bienvenidos a la red de DASAMA - Grupo 1"** confirma que el puerto TCP 80 está abierto y que el servidor web está entregando correctamente el archivo `index.html`.

# 3. Respuestas al Procedimiento y Análisis Técnico

A continuación, se resuelven los interrogantes planteados durante la práctica, fundamentados en las observaciones directas del comportamiento de la red en Cisco Packet Tracer:

---

### 3.1. ¿Por qué es necesario configurar una VLAN Nativa en el enlace troncal hacia el AP y el WLC?

**Respuesta:** El Access Point Ligero (LAP) utiliza el protocolo CAPWAP para comunicarse con la controladora. Al configurar la VLAN 99 como nativa en los puertos Fa0/10 y Fa0/24 del switch, permitimos que el tráfico de gestión viaje sin etiquetas (untagged). Esto es vital para que el AP pueda recibir una dirección IP y registrarse en el WLC antes de que se establezcan los túneles de datos para los usuarios.

> **Evidencia Técnica (Switch SW2):**
<img width="981" height="494" alt="image" src="https://github.com/user-attachments/assets/963d93bf-06ae-4053-bec0-c955f2c051b8" />

---

### 3.2. ¿Cuál es la función del Default Gateway en la configuración del WLC y los dispositivos finales?

**Respuesta:** El Gateway (172.18.99.1) actúa como la puerta de salida hacia redes externas. Sin un Gateway configurado en el WLC, la controladora no podría responder a solicitudes de otras subredes, como el servidor DNS. De igual forma, el Smartphone y la Tablet lo requieren para que sus paquetes sean enrutados por el R_SOHO hacia el edificio de servidores.

> **Evidencia Técnica (WLC):**
<img width="982" height="294" alt="image" src="https://github.com/user-attachments/assets/759012ee-9cfe-4430-9661-983fcad7f6cd" />

---

### 3.3. Durante las pruebas iniciales, el comando ping llegaba al servidor pero no regresaba al origen. ¿A qué se debe este fenómeno?

**Respuesta:** Se debe a la **ausencia de Rutas de Retorno**. Aunque los routers conocían el camino de "ida", los routers intermedios (ISP_TX y R_Servers) no sabían cómo llegar de vuelta a la red inalámbrica `172.18.99.0/24`. La comunicación solo se logró tras agregar rutas estáticas que definieran el salto de regreso hacia el R_SOHO.

> **Evidencia Técnica (Router ISP/Servers):**
<img width="985" height="526" alt="image" src="https://github.com/user-attachments/assets/2866d9c2-9f2a-44e5-ab89-e0019dd5d663" />

---

### 3.4. ¿Qué importancia tiene el servicio DNS en la experiencia del usuario final?

**Respuesta:** El DNS permite la abstracción de la capa de red. Aunque la conectividad es posible por IP, el servicio DNS en el servidor `172.18.66.5` permite que el Smartphone resuelva el nombre `dasama.net`, facilitando el acceso sin memorizar direcciones IP complejas.

> **Evidencia Técnica (Servidor DNS):**
<img width="987" height="521" alt="image" src="https://github.com/user-attachments/assets/e88ca0fb-f7d5-4713-909a-7c67b64f6565" />

---

### 3.5. ¿Cómo influye el modo "FlexConnect Local Switching" en el rendimiento?

Identificamos la IP asignada en el dispositivo WLC1:
<img width="987" height="521" alt="image" src="https://github.com/user-attachments/assets/2e5bd3be-8a91-4f83-bde5-def501486808" />


**Respuesta:** Permite que el tráfico de datos de los usuarios sea conmutado localmente en el switch de acceso en lugar de viajar por el túnel CAPWAP hasta el WLC. Esto reduce la carga en la controladora y disminuye la latencia para servicios locales.

> **Evidencia Técnica (WLC Advanced):**
<img width="983" height="700" alt="image" src="https://github.com/user-attachments/assets/3395f437-a4ad-447c-90c2-5288ad806da9" />
