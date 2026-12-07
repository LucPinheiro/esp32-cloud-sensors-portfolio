# 📡 ESP32 Cloud Sensors Portfolio

Colección progresiva de proyectos de **Internet de las Cosas (IoT)** desarrollados con microcontroladores **ESP32**, distintos tipos de sensores (digitales, analógicos e I2C) e integración en tiempo real con plataformas en la nube.

---

## 🎯 Objetivo del repositorio
Documentar mi evolución práctica en el desarrollo de sistemas embebidos conectados: desde la lectura básica de variables ambientales hasta la automatización bidireccional y el envío de alertas instantáneas.

---

## 🗺️ Hoja de ruta de proyectos

| # | Proyecto | Sensores / Actuadores | Conceptos clave | Estado |
| :--- | :--- | :--- | :--- | :---: |
| **01** | [`ClimaLab-ESP32`](https://github.com/LucPinheiro/ClimaLab-ESP32) 🔗 | Telemetría de temperatura y humedad (v1 simulada → **DHT11 / DHT22**) | Arduino IoT Cloud, envío cada 5 s, *dashboard* con gauge e historial térmico en vivo. | ✅ v1 completada |
| **02** | [`02-AlertaPresencia-IoT`](./02-AlertaPresencia-IoT) | Sensor **PIR HC-SR501** + Sensor magnético de puerta | Lectura digital por eventos, interrupciones y notificaciones *push* en tiempo real. | ⏳ Pendiente |
| **03** | [`03-PlantCare-ESP32`](./03-PlantCare-ESP32) | Sensor capacitivo de humedad de suelo + Fotorresistencia (**LDR**) | Entradas analógicas (`ADC1`), calibración de rangos y conversión a porcentajes. | ⏳ Pendiente |
| **04** | [`04-EcoAir-Quality`](./04-EcoAir-Quality) | Sensor barométrico **BME280** + Sensor de gases **MQ-135** | Comunicación por bus **I2C**, integración multisensor y umbrales de alarma. | ⏳ Pendiente |
| **05** | [`05-SmartRelay-Automation`](./05-SmartRelay-Automation) | Sensor **DHT11** + **Módulo Relé** (1 canal) | Control bidireccional desde la nube, automatización por reglas y control manual. | ⏳ Pendiente |

> 🔗 Los proyectos terminados tienen **repositorio propio** con el código, la documentación completa y las capturas. La tabla enlaza directamente a ellos.

---

## ⭐ Proyecto destacado: [ClimaLab-ESP32](https://github.com/LucPinheiro/ClimaLab-ESP32)

Sistema de telemetría IoT con **Freenove ESP32-WROVER** que publica temperatura y humedad **cada 5 segundos** en **Arduino IoT Cloud** (`ClimaLab_Thing`). El dashboard *Monitor ClimaLab* muestra un gauge de temperatura y el historial térmico en modo LIVE. La v1 usa datos simulados para validar la arquitectura de extremo a extremo; la siguiente versión incorpora el sensor DHT11/DHT22.

<p align="center">
  <a href="https://github.com/LucPinheiro/ClimaLab-ESP32">
    <img src="https://raw.githubusercontent.com/LucPinheiro/ClimaLab-ESP32/main/docs/img/dashboard-monitor-climalab.png" alt="Dashboard Monitor ClimaLab en Arduino IoT Cloud" width="90%">
  </a>
</p>

**Tecnologías:** ESP32-WROVER · C++ (Arduino) · Arduino IoT Cloud · Arduino Cloud Agent · CH340 · WiFi

---

## 🛠️ Stack tecnológico y herramientas

* **Hardware:** Freenove ESP32-WROVER CAM con placa de extensión GPIO y ESP32 DevKit V1 (dual-core de 32 bits con WiFi/Bluetooth).
* **Lenguajes / Entornos:** C++ (Arduino IDE / PlatformIO) y MicroPython.
* **Plataformas Cloud IoT:** Arduino Cloud / Blynk IoT.
* **Protocolos de comunicación:** WiFi (HTTP/REST, MQTT), I2C, One-Wire.

---

## 📂 Estructura de cada proyecto

Cada carpeta sigue una estructura estándar para facilitar su replicación:

```text
nombre-del-proyecto/
├── src/          # Código fuente (.ino o .py)
├── docs/         # Diagramas de conexión, pinout y capturas de la nube
└── README.md     # Materiales, esquema de pines y guía paso a paso
```

---

## 🚀 Cómo replicar estos proyectos

1. Clona el repositorio del proyecto (enlazado en la tabla) o este portafolio:
   ```bash
   git clone https://github.com/LucPinheiro/ClimaLab-ESP32.git
   git clone https://github.com/LucPinheiro/esp32-cloud-sensors-portfolio.git
   ```
2. Entra en la carpeta del proyecto que quieras probar.
3. Revisa su `README.md` interno para ver el esquema de conexión de pines y las librerías necesarias.
4. Configura tus credenciales WiFi y el token de tu plataforma en la nube antes de subir el código a la placa.

---
📫 **Contacto:** [GitHub @LucPinheiro](https://github.com/LucPinheiro)
