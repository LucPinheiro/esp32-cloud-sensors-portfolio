# 🌡️ 01 - ClimaLab ESP32 (Monitor Ambiental en la Nube)

> [!IMPORTANT]
> Este proyecto se ha trasladado a su **repositorio propio**, con el código fuente, la documentación completa y las capturas:
>
> ### 👉 [github.com/LucPinheiro/ClimaLab-ESP32](https://github.com/LucPinheiro/ClimaLab-ESP32)

---

## 📌 Resumen

Sistema de telemetría IoT que publica temperatura y humedad **cada 5 segundos** en **Arduino IoT Cloud** para su monitorización en un dashboard en vivo con historial térmico.

| | |
| :--- | :--- |
| **Placa** | Freenove ESP32-WROVER CAM (`ESP32 Wrover Module`) + placa de extensión GPIO |
| **Datos (v1)** | Telemetría simulada con precisión decimal → próxima versión con **DHT11 / DHT22** en GPIO 14 |
| **Nube** | Arduino IoT Cloud · Thing `ClimaLab_Thing` · variables `temperatura` y `Humidity` |
| **Dashboard** | *Monitor ClimaLab*: gauge de temperatura + Historial Térmico (LIVE) |
| **Estado** | ✅ v1 completada |

<p align="center">
  <a href="https://github.com/LucPinheiro/ClimaLab-ESP32">
    <img src="https://raw.githubusercontent.com/LucPinheiro/ClimaLab-ESP32/main/docs/img/dashboard-monitor-climalab.png" alt="Dashboard Monitor ClimaLab en Arduino IoT Cloud" width="90%">
  </a>
</p>

---

⬅️ [Volver al portafolio](../README.md)
