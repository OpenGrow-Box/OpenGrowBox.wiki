# Zelt Modes

The grow tents not only display live data and allow you to control entities, but they also come with preconfigured control modes. Depending on your tent, the following modes are available:

- **VPD-Perfection**  
  In this mode, the system initially targets the values of the current Plant Stage. Once these are reached, it uses the average value of all Plant Stages as the target.

- **IN-VPD-Range**  
  This mode attempts to keep the VPD within the range defined by the lowest and highest values of the current Plant Stage.

- **Targeted-VPD**  
  In both the tent views and the global view, you have the option to set a desired VPD. If this value is greater than 0 and the control mode is set to Targeted-VPD, the system will try to achieve the specified target VPD.

- **Disabled**  
  (For those who want to handle everything manually!)

- **Drying / ElClassico**  
  This mode attempts to maintain the classic drying method: 60% humidity at 18°C.

- **DewBased**  
  This mode tries to regulate the environment based on the dew point.

- **SharkMouseFarms**  
  This mode aims to adhere to various VPDs to regulate the pressure coming from the blossoms.

---

# Grow Zelte und Räume

You can create as many rooms as you want.  
**Important:** The room name must exactly match the hub name as defined in the integration.  
> **Tip:** Create the rooms directly with OpenGrowBox for best results.

---

# Plant Stages

Each OpenGrowBox instance comes with predefined Plant Stages that set fixed values.  
These stages determine the minimum and maximum acceptable VPD values for the plant's condition and **must be selected** for the controls to work.

Below is an example of the Plant Stages configuration:

```json
{
  "Germination": {"vpdRange": [0.412, 0.70], "minTemp": 20, "maxTemp": 26, "minHumidity": 65, "maxHumidity": 80},
  "Clones": {"vpdRange": [0.412, 0.65], "minTemp": 20, "maxTemp": 26, "minHumidity": 65, "maxHumidity": 80},
  "EarlyVeg": {"vpdRange": [0.65, 0.80], "minTemp": 20, "maxTemp": 28, "minHumidity": 55, "maxHumidity": 70},
  "MidVeg": {"vpdRange": [0.80, 1.0], "minTemp": 20, "maxTemp": 30, "minHumidity": 55, "maxHumidity": 65},
  "LateVeg": {"vpdRange": [1.05, 1.1], "minTemp": 20, "maxTemp": 30, "minHumidity": 55, "maxHumidity": 65},
  "EarlyFlower": {"vpdRange": [1.0, 1.25], "minTemp": 22, "maxTemp": 28, "minHumidity": 50, "maxHumidity": 65},
  "MidFlower": {"vpdRange": [1.1, 1.35], "minTemp": 22, "maxTemp": 26, "minHumidity": 45, "maxHumidity": 60},
  "LateFlower": {"vpdRange": [1.2, 1.65], "minTemp": 20, "maxTemp": 24, "minHumidity": 40, "maxHumidity": 55}
}
