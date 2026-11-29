cat << 'EOF' > README.md
<div align="center">

# 🏛️ Universidad Don Bosco
### Facultad de Ingeniería — Escuela de Computación
**Asignatura:** Arquitectura de Computadoras (`ACO941`)  
**Proyecto:** Etapa 4 — Implementación y Despliegue de Sistema Domótico IoT Integral  
**Ciclo:** 02-2026 | **Fecha:** Noviembre de 2026  

---

### 👨‍💻 Integrantes del Equipo

| Nombre Completo | Carnet | Rol / Contribución Principal |
| :--- | :---: | :--- |
| **Jorge Steven Moreno Hernández** | `MH222714` | Infraestructura Docker, Broker MQTT, Bases de Datos y Grafana |
| **Raúl Adalberto Mulato Vásquez** | `MV222715` | Arquitectura de Red, Documentación Técnica y Orquestación |
| **William Alejandro Ortiz Ortiga** | `OA222716` | Simulación Electrónica en Wokwi, Firmware ESP32 y Dashboard Web |

---

![ESP32](https://img.shields.io/badge/Hardware-ESP32%20%7C%20Wokwi-blue?style=for-the-badge&logo=espressif)
![MQTT](https://img.shields.io/badge/Protocolo-MQTT%20%26%20WebSockets-purple?style=for-the-badge&logo=eclipse-mosquitto)
![Docker](https://img.shields.io/badge/Infraestructura-Docker%20Compose-2496ED?style=for-the-badge&logo=docker)
![PostgreSQL](https://img.shields.io/badge/SQL-PostgreSQL%2016-336791?style=for-the-badge&logo=postgresql)
![MongoDB](https://img.shields.io/badge/NoSQL-MongoDB%207.0-47A248?style=for-the-badge&logo=mongodb)
![Grafana](https://img.shields.io/badge/Analítica-Grafana-F46800?style=for-the-badge&logo=grafana)

</div>

---

## 📋 Descripción General del Proyecto

En esta cuarta y última etapa se concretó la integración total del ecosistema domótico, unificando el hardware simulado en la nube (**Wokwi**) con la infraestructura de servidores desplegada en las fases previas sobre **Ubuntu Server (`192.168.31.51`)**.

El sistema implementa una **arquitectura desacoplada de cuatro capas** capaz de recolectar telemetría ambiental en tiempo real, ejecutar control bidireccional de actuadores desde una interfaz web propia y almacenar de forma persistente tanto el historial numérico de sensores como la auditoría de eventos bajo un enfoque de **persistencia políglota**:

1. **Capa de Borde (Simulación Hardware):** Un microcontrolador **ESP32 DevKit v1** programado en C++ con temporización no bloqueante (`millis()`) y validación de integridad de lecturas (`isnan()` + `INPUT_PULLUP`), conectado a **4 sensores** (DHT22, PIR, LDR, HC-SR04) y **4 actuadores** (LED Sala, LED Exterior, Servomotor de Portón y Buzzer de Alarma).
2. **Capa de Transporte y Conectividad:** Comunicación ligera mediante **Eclipse Mosquitto** configurado con doble *listener*: puerto `1883` (TCP estándar para el ESP32 a través de túnel TCP y Node-RED) y puerto `9001` (**WebSockets** para conexión directa desde navegadores web).
3. **Capa de Procesamiento y Persistencia Políglota:** Orquestación automatizada en **Node-RED** que divide el flujo de mensajes hacia **PostgreSQL** (`telemetria_sensores`, optimizado para series temporales) y **MongoDB** (`eventos_actuadores`, optimizado para registros documentales flexibles de auditoría).
4. **Capa de Presentación y Analítica:** Dashboard Web responsivo alojado en **Apache (`httpd`)** para control en vivo y tableros dinámicos en **Grafana** con actualización automática cada 5 segundos.

---

## 🏗️ Arquitectura e Infraestructura Desplegada (Fases 1 a 4)

Todos los servicios de backend se encuentran contenerizados y aislados dentro de la red interna de **Docker** en la máquina virtual subida a este repositorio:

```text
[ ESP32 (Wokwi) ] ──(MQTT TCP / Túnel)──► [ Mosquitto Broker (:1883 / :9001) ]
                                                  │                 ▲
                          ┌───────────────────────┘                 │ (WebSockets)
                          ▼                                         ▼
                   [ Node-RED (:1880) ]                   [ Dashboard Web Apache (:80) ]
                     │            │
         (SQL INSERT)│            │(BSON Document)
                     ▼            ▼
       [ PostgreSQL (:5432) ]   [ MongoDB (:27017) ]
               │
               ▼
       [ Grafana (:3000) ]
