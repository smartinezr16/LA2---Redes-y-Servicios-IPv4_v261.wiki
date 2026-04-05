Proyecto: Red Corporativa DASAMA
Bienvenida a la documentación oficial del laboratorio. En esta Wiki se detalla el diseño, configuración y validación de una red empresarial segmentada por VLANs con servicios inalámbricos centralizados.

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