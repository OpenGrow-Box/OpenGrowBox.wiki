# Control Chain Execution

The control chain is automatically initiated whenever there is a change in the VPD (Vapor Pressure Deficit) value. This triggers a series of events that adjust the system based on the specific capabilities of each registered device.

## How It Works

1. **VPD Change Detection**  
   The system continuously monitors the VPD value. Once a change is detected, the control process is activated immediately.

2. **Action Determination**  
   A chain of events is triggered:
   - The system evaluates the current VPD against the desired targets.
   - Depending on the deviation, it decides whether a "reduce" or "increase" action is necessary.

3. **Device-Specific Adjustments**  
   Based on the capabilities of the device, the system responds accordingly:
   - **For Devices with Dimmable Options:**  
     - The system will attempt to modify the device’s operating mode.
     - It can reduce the voltage or adjust the PWM (Pulse Width Modulation) to finely tune the output, ensuring a smooth transition.
   - **For Non-Dimmable Devices:**  
     - The system switches to a bang-bang control strategy.
     - In this mode, the device is toggled fully on or off to rapidly achieve the desired state, as gradual adjustments are not possible.

## Key Benefits

- **Dynamic Response:**  
  The control mechanism reacts instantly to VPD fluctuations, maintaining optimal environmental conditions for plant growth.
  
- **Tailored Adjustments:**  
  Each device is controlled based on its individual features, allowing for both gradual (dimmable) and binary (bang-bang) adjustments.
  
- **Enhanced Efficiency:**  
  By leveraging device-specific capabilities, the system ensures that adjustments are as smooth and efficient as possible, optimizing performance and energy use.

This multi-layered control chain is designed to maintain the ideal conditions within your grow environment by continuously adapting to changes and leveraging the full range of device functionalities.
