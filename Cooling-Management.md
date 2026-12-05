# Cooling Management

## Monitoring
The page displays detected temperatures, GPU fan RPM, PWM percentage, power consumption and driver information where supported. Select a detected graphics card. Two live charts show GPU and system temperatures; use **Select sensors** or the default-sensor button to choose the displayed readings. History ranges are 5, 15 and 30 minutes. A missing reading is not a zero reading.

## Fan control
Custom control is intended for compatible AMD GPUs exposing supported Linux driver fan controls. Monitoring other sensors does not imply that UGSP can control their fans. Do not assume compatibility with NVIDIA GPUs, laptop embedded controllers or CPU fans.

- **Auto:** use the driver's automatic regulation. Recommended unless you understand your hardware.
- **Manual:** request a fixed PWM percentage. PWM is a control signal, not necessarily a proportional RPM value.
- **Curve:** select a temperature sensor and configure six temperature/PWM points. Edit the numeric fields or drag the points in the graph. The curve must have increasing temperatures and non-decreasing fan duty.

Choose a suitable mode and press **Apply**. Administrative authentication is required. Watch the actual fan speed and temperature; do not lower cooling beyond safe operating limits. **Save curve** stores the curve locally; saving is not the same as applying it. **Restore Auto** returns control to the driver.

## Safety
The privileged cooling helper is separate from the normal GUI. A watchdog is designed to restore automatic fan control if the helper exits or its private communication pipe closes. Version 0.6.0 was tested on supported AMD hardware with a forced helper termination and automatic recovery. This is not a guarantee against every possible hardware, driver or operating-system failure. If temperatures rise unexpectedly, restore automatic control and stop the workload. Do not deliberately terminate the watchdog or experiment with privileged processes on a production system.

## Diagnostics and recording
Use the cooling diagnostics panel in Settings to view details, copy them or save TXT. The cooling page also supports diagnostic recordings of 1, 5, 10 or 15 minutes, at one-second intervals (maximum 900 samples). Start the recording, stop it if needed, then save CSV. Review exports before sharing them; they may contain hardware identifiers or other system details.

---

[Back to Wiki Home](https://github.com/Odee1978/ugsp/wiki/Home)
