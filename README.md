# Proyecto Final - Fundamentos de Enrutamiento (ITLA)

**Institución:** Instituto Tecnológico de las Américas (ITLA) - Centro de Excelencia de Redes y Seguridad  

**Estudiante:** Sebastián Gómez Vidal <br>
**Matrícula:** 2026-0602 <br>
**Asignatura:** TI-202 - Fundamentos de Enrutamiento <br>
**Profesor:** Onel Luis Pelegrino  
**Grupo:** Jueves 2-6pm
---

## Descripción del Proyecto

Este repositorio contiene la topología y configuraciones del proyecto final de Fundamentos de Enrutamiento (TI-202). El objetivo principal es diseñar, implementar y asegurar una infraestructura de red empresarial escalable y redundante utilizando **Cisco Packet Tracer**, logrando conectividad total de extremo a extremo entre múltiples sucursales y redes inalámbricas.

---

## Direccionamiento y VLANs

El direccionamiento IPv4 está basado en VLSM utilizando los dígitos de la matrícula estudiantil (`6.2`) como los primeros dos octetos.

### Switch Multicapa (SWM1)

| VLAN | Nombre | Hosts | Red / Prefijo | Puertos Asignados |
| :--- | :--- | :---: | :--- | :--- |
| **2** | Servidores | 64 | `6.2.74.128/25` | `Fa0/1 - 3` |
| **3** | Empleados | 100 | `6.2.74.0/25` | `Fa0/4 - 8` |
| **4** | Finanzas | 25 | `6.2.75.0/27` | `Fa0/9 - 11` |
| **5** | TI | 16 | `6.2.75.64/27` | `Fa0/12 - 13` |
| **-** | WIFI | 350 | `6.2.72.0/23` | `Fa0/14 - 18` |
| **7** | Nativa | N/A | `6.2.75.136/29` | No utilizado |

### Router R3-DHCP y Enlaces Punto a Punto

| VLAN / Enlace | Nombre | Hosts | Red / Prefijo | Puertos / Interfaces |
| :--- | :--- | :---: | :--- | :--- |
| **500** | Académicos | 20 | `6.2.75.32/27` | `Fa0/9`, `Fa0/17` |
| **300** | Docentes/Estudiantes | 1500 | `6.2.64.0/21` | `Fa0/6`, `Fa0/20` |
| **P2P** | R3-DHCP $\rightarrow$ SMC1 | 2 | `6.2.75.96/30` | Enlace serial/ethernet |
| **P2P** | R3-DHCP $\rightarrow$ R1 | 2 | `6.2.75.100/30` | Enlace serial/ethernet |
| **P2P** | R3-DHCP $\rightarrow$ R2 | 2 | `6.2.75.104/30` | Enlace serial/ethernet |
| **999** | Admin/Nativa | N/A | `6.2.75.128/29` | No utilizado |

---

## Tecnologías y Protocolos Implementados

### 1. Conmutación (Switching) y Redundancia de Capa 2
* **Segmentación de Red:** Creación y asignación de VLANs según los departamentos y roles definidos.
* **EtherChannel (LACP):** Agregación de enlaces configurada mediante el protocolo LACP entre `SW1 - SW2` (Grupo 1) y `SWM1 - SW3` para aumentar el ancho de banda y proveer redundancia.
* **Spanning Tree Protocol (STP):** Ajuste de prioridades para establecer a `SW2` como **Puente Raíz (Root Bridge)** para las VLANs `300`, `500` y `999`.

### 2. Enrutamiento y Alta Disponibilidad (Capa 3)
* **Inter-VLAN Routing:** Enrutamiento entre VLANs configurado tanto en el Switch Multicapa (`SWM1` / `SMC1`) como mediante *Router-on-a-Stick* en los routers de borde.
* **HSRP (Hot Standby Router Protocol):** Implementado entre `R1` y `R2` para redundancia de primer salto en las VLANs `300`, `500` y `999`:
  * **Router Activo:** `R2`.
  * **Gateway Virtual:** 1ra IP utilizable de cada subred.
  * **Interfaces Físicas:** 2da IP utilizable (`R1`) y 3ra IP utilizable (`R2`).
* **Enrutamiento Estático:** Rutas estáticas estándar para la comunicación interna de toda la topología y ruta estática predeterminada (`0.0.0.0 0.0.0.0`) apuntando hacia el **ISP**.

### 3. Servicios de Red e Infraestructura Inalámbrica (WLAN)
* **Servidor DHCP Centralizado:** Configurado en `R3-DHCP` para asignar direccionamiento dinámico a todas las PCs y Access Points (APs) de la red.
* **Wireless LAN Controller (WLC):** Gestión centralizada de 3 perfiles inalámbricos protegidos con **WPA2-Personal**:
  * **AP-BIBLIOTECA:** Difunde los SSID *Corporativos* y *Biblioteca*.
  * **AP-LOBBY:** Difunde los SSID *Campus* y *Corporativos*.

### 4. Seguridad de Red (Hardening)
* **Acceso Remoto Seguro:** Configuración de **SSH** exclusivamente en el switch multicapa principal con credenciales locales cifradas, además de banners de advertencia con mi nombre y matricula.
* **Port Security:** Límite máximo de **2 direcciones MAC** por puerto de acceso con modo de violación en `shutdown`.
* **Mitigación de Ataques en Capa 2:** Implementación de controles contra ataques de VLAN (*VLAN Hopping*), DHCP (*DHCP Snooping*), ARP (*Dynamic ARP Inspection*) y STP (*BPDU Guard / Root Guard*).

---

## Contenido del Repositorio
* `CONFIG FINAL PARTE 1`: Archivo Explicativo PARTE 1
* `CONFIG FINAL PARTE 2`: Archivo Explicativo PARTE 2
* `README.md`: Documentación general del proyecto.
