# 🧭 Device & Entity Mapping Guide

To map your **Devices & Entities** to the correct internal class, we use the **device domain** (e.g. `switch`, `light`, `fan`) and the **name after the dot** (e.g. `light`, `exhaust`, etc.) as matching criteria.


⚠️ Do not use any Space-Char " " on your Device Names it will translate in Home Assistant to an underSlash "_" and break the Device Identification logic. 



---

## 🌡️ Sensors

| Entity ID Format |                          |
|------------------|--------------------------|
| `sensor.sensorSome_humidity`    | Humidity  |
| `sensor.sensorSome_temperature` | Temp      |

| Entity ID Format | Device Sensors Mappings  |
|------------------|--------------------------|
| `sensor.exhaust_duty`     | Exhaust Duty Cycle       |
| `sensor.light_intensity`  | Light Voltage   |


| Coming Soon Sensors             |SOON Usable|
|------------------|--------------------------|
| `sensor.sensorSome_dewpoint`    |  Dewpoint |
| `sensor.sensorSome_moisture`    |  Moisture |
---

## 💡 Lights

| Device Name Format | Entity ID  |       |
|------------------|--------------|-------|
| `FlowerLight`   | `switch.flowerlight` | Correct ✅   |
| `Flower Light`    | `switch.flower_light`     | Wrong ❌ |

| Entity ID Format | Type         |
|------------------|--------------|
| `switch.light`   | Non-Dimmable |
| `light.light`    | Dimmable     |


---

## 🌬️ Exhaust

| Entity ID Format   | Type         |
|--------------------|--------------|
| `switch.exhaust`   | Non-Dimmable |
| `light.exhaust`    | Dimmable     |
| `fan.exhaust`      | Dimmable     |

---

## 🌪️ Inhaust *(Not fully implemented yet)*

| Entity ID Format   | Type         |
|--------------------|--------------|
| `switch.inhaust`   | Non-Dimmable |
| `light.inhaust`    | Dimmable     |
| `fan.inhaust`      | Dimmable     |

---

## 🌀 Ventilation

| Entity ID Format | Type         |
|------------------|--------------|
| `switch.vents`   | Non-Dimmable |
| `light.vents`    | Dimmable     |
| `fan.vents`      | Dimmable     |

---

## 💧 Humidifier

| Entity ID Format           | Type / Mode Support       |
|----------------------------|---------------------------|
| `switch.humidifier`        | Non-Dimmable              |
| `humidifier.humidifier`    | Modes – *Planned support* |

---

## 🧼 Dehumidifier

| Entity ID Format             | Type / Mode Support       |
|------------------------------|---------------------------|
| `switch.dehumidifier`        | Non-Dimmable              |
| `humidifier.dehumidifier`    | Modes – *Planned support* |

---

## ❄️ Cooler

| Entity ID Format | Type         |
|------------------|--------------|
| `switch.cooler`  | Non-Dimmable |

---

## 🔥 Heater

| Entity ID Format | Type         |
|------------------|--------------|
| `switch.heater`  | Non-Dimmable |



---

## Co² Pump

| Entity ID Format           | Type / Mode Support       |
|----------------------------|---------------------------|
| `switch.co2`             | Non-Dimmable              |

---

## 🚰 Water Pumps

| Entity ID Format           | Type / Mode Support       |
|----------------------------|---------------------------|
| `switch.pump`              | Non-Dimmable              |

---

## 🌡️ Climate Device *(Not implemented yet)*

| Entity ID Format   | Features                    |
|--------------------|-----------------------------|
| `climate.climate`  | Multi-mode – *Planned*      |

---

## ⚙️ Mapping Function

You can find the current mapping logic in the source code here:  
📄 [`OGBDeviceManager.py` – line 114](https://github.com/OpenGrow-Box/OpenGrowBox-HA/blob/main/custom_components/opengrowbox/OGBController/OGBDeviceManager.py#L114)
