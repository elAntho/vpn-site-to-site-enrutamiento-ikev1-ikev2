# 🔐 VPN Site-to-Site Basada en Enrutamiento (Cisco VTI)


## 👨‍💻 Información del Proyecto
* **Autor:** Anthony de los Santos
* **Matrícula:** 2025-1335
* **Institución:** Instituto Tecnológico de Las Américas (ITLA)
* **🎥 Demostración en YouTube:** https://youtu.be/40sQ4fN3VD0

---

## 📖 Breve Definición
Una **VPN Site-to-Site Basada en Enrutamiento (Route-Based VPN)**, implementada en Cisco bajo el estándar **VTI (Virtual Tunnel Interface)**, es una arquitectura moderna donde el túnel criptográfico se representa como una interfaz lógica enrutable dentro del sistema operativo (`Tunnel10` o `Tunnel11`). 

A diferencia de las VPN por políticas (que dependen de ACLs rígidas para interceptar paquetes), en VTI el tráfico se protege simplemente dirigiéndolo hacia la interfaz virtual mediante la **tabla de enrutamiento** (rutas estáticas o protocolos dinámicos como OSPF/EIGRP). Esto simplifica drásticamente la administración, reduce errores de configuración y permite soportar tráfico multiprotocolo de forma nativa.

---

## ⚙️ Descripción y Detalles de Funcionamiento en la Topología
En este laboratorio se ha desplegado y comprobado una interconexión VTI entre los enrutadores perimetrales **R-1** (Sede Principal) y **R-2** (Sucursal), cruzando la infraestructura de red del núcleo **R-ISP**. El esquema de direccionamiento respeta la matrícula **2025-1335**.

### 🗺️ Parámetros Lógicos y Criptográficos del Entorno:
* **Enrutador Central (R-1):** WAN IP `25.35.1.2/30` | LAN Protegida: `192.133.10.0/24`
* **Enrutador Sucursal (R-2):** WAN IP `25.35.2.2/30` | LAN Protegida: `192.133.20.0/24`
* **Direccionamiento de las Interfaces VTI:** * `10.10.10.0/30` para la implementación bajo **IKEv2** (`Tunnel10`).
  * `10.11.11.0/30` para la implementación bajo **IKEv1** (`Tunnel11`).
* **Protección del Túnel:** Se aplica el comando `tunnel protection ipsec profile`, el cual vincula dinámicamente los parámetros criptográficos (AES-128 / SHA-1 / Grupo DH 2) a la interfaz virtual sin necesidad de usar *Crypto Maps* físicos en el puerto Ethernet WAN.
* **Mecanismo de Desvío:** Se configuraron rutas estáticas apuntando directamente hacia la interfaz lógica (`ip route 192.133.20.0 255.255.255.0 Tunnel10`), logrando una latencia mínima y confirmando el paso del tráfico mediante trazas ICMP transparentes.
