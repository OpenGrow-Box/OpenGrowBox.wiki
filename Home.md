# OpenGrowBox Integration for Home Assistant

Welcome to the OpenGrowBox Wiki! This project is designed to create a fully automated grow environment with Home Assistant. Simply install the integration, create rooms, and you'll have all the sensors and devices you need to optimally monitor and control your grow.

## Overview

**OpenGrowBox** offers:
- **Automation:** Monitor and control VPD, temperature, humidity, co2 and other important parameters in your grow environment.
- **Flexible UI Options:** Use the prebuilt user interface or create your own dashboard with Home Assistant cards.
- **Comprehensive Device Support:** All devices are supported as long as they have a proper `entity_id`.

## Installation

1. **Add the Integration**
   - Install `opengrowbox-ha` via HACS or directly from the repository.
   - Follow the instructions in the README to correctly install the integration.

2. **Configure Devices**
   - Add your sensors, lights, humidifiers, and other devices to Home Assistant.
   - Make sure that all device names and entity IDs adhere to the following guidelines.

## Naming Conventions for Devices and Entity IDs

To ensure compatibility and proper functioning, devices and their IDs must follow a specific format:

!! NEVER NAME A Room or device "OGB" !!
!! You Always need a Device matching with a working Entity !!
### Device Names

**Correct Examples:**
- `Humidifier`
- `Befeuchter`
- `HumidiferFlower`
- `Humidfier1`

**Incorrect Examples:**
- `Device1`
- `SomeRandomName`

### Entity IDs

**Correct Examples:**

- `switch.Humidifier`
- `humidifier.Humidifier`

- `switch.Dehumidifier`
- `humidifier.Dehumidifier`

- `switch.FlowerLight`
- `light.Flower`

- `switch.Exhaust`
- `fan.Exhaust`

- `switch.vents`
- `fan.vents` |  `light.vents` (if from tasmota)

- `sensor.sensor1_temperature`
- `sensor.sensor1_humidity`



**Incorrect Examples:**
- `sensor.temp`
- `sensor.humidity`
- `sensor.randomName`

### Examples for Light Devices

**Correct Examples:**
- `Light`
- `LightFlower`
- `light`
- `SunLight`
- `LightDeviceFlower`

**Incorrect Examples:**
- `Ligth`
- `Switch1`
### Entity IDs Light

**Correct Examples:**
- `switch.light`
- `light.flowerlight`

**Incorrect Examples:**
- `light.randomName`
- `sensor.randomName`

## Creating and Managing Rooms

After installing the integration:
- **REBOOT and SMOKE**
- **Create Your First Room** Navigate to your Integrations search for OpenGrowBox and create a room with desired name.
- **Using the Dashboard:** Use the prebuilt OpenGrowBox interface to create rooms and assign your devices to the respective areas.
- **Customization:** Assign sensors, lights, and other components to their respective rooms for an organized control setup.

## Customization Options

- **Custom User Interface:** If the default view doesn't suit you, you can create your own UI with Home Assistant cards.
- **Entity Mapping:** Take full advantage of flexible entity mapping to optimally represent your personal grow environment.

## Troubleshooting

If you encounter issues during setup or operation:
- **Check Entity IDs:** Ensure that all `entity_id`s adhere to the guidelines above.
- **Restart the Integration or Home Assistant** A restart can often help apply configuration changes.
- **Review Logs:** Check Home Assistant logs to identify any error messages.

## Further Information

For additional details, the latest updates, and community support:
- Visit the [GitHub Repository](https://github.com/OpenGrow-Box/OpenGrowBox-HA)
- Review the official documentation and forum posts

## Contributing

Community contributions are welcome! If you have ideas, bug reports, or improvements, please open an issue or create a pull request on the GitHub repository.

---

Enjoy automated gardening with OpenGrowBox and take your green oasis to the next level!
