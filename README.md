# Vibration Control Bench (LabVIEW Real-Time, CompactRIO)

Closed-loop PID control of a vibration bench on a CompactRIO, with a PC operator screen. The same application measures the bench's frequency response, in open or closed loop, and shows it as a Bode plot.

![Operator screen](docs/images/hmi-front-panel.png)

## What it does

- **PID control** on the real-time target, with gains and output limits set from the PC
- **Runs without the PC:** the controller starts in standalone mode, using the setpoint and gains from `VC_Parameters.ini`
- **Frequency sweeps:** steps a sine through a list of frequencies with linear or logarithmic spacing, waits for the response to settle, then measures amplitude and phase over a set number of cycles
- **Open and closed loop:** a sweep can drive the output directly or drive the PID setpoint
- **Bode plot:** magnitude in dB and phase against frequency
- **Input filter:** optional low-pass filter with adjustable cut-off and order
- **Scaling:** gain and offset for the input and the output
- **Live chart:** raw input, filtered input, setpoint and output

## How it is built

| Part | Role |
| --- | --- |
| `VC_HMI.vi` | PC operator screen: a state machine with an event structure |
| `VC_RT_Main.vi` | Real-time main loop: read, filter, choose mode, sweep or PID, write |
| `RT_SubVis/` | Input, output, filter, INI scaling, mode manager and sweep state machine |
| `IHM_SubVis/` | Parameter reading and progress window for the operator screen |
| `RT_Typedefs/`, `IHM_Typedefs/` | Shared type definitions |
| `VC_NetworkVariables.lvlib` | Network variables that link the PC and the controller |
| `VC_Parameters.ini` | Hardware channels, limits and default settings |

The controller handles network variables in their own loop, separate from the control loop. With the default settings it samples at 1 kHz and updates the control loop every 10 samples.

![Real-time main VI](docs/images/rt-main-diagram.png)

The sweep runs as a small state machine called once per control cycle: Init, Settle, Measure, Extract. This keeps the control loop running while a sweep is in progress.

![Sweep state machine, Measure state](docs/images/sweep-measure-diagram.png)

## Hardware

- NI cRIO-9056
- NI 9239 analog input in slot 1
- NI 9260 analog output in slot 2

## How to run

1. Install LabVIEW 2023 or later with the Real-Time module, NI-DAQmx, the PID toolkit and NI System Configuration.
2. Open `VibrationControl.lvproj`. Always open the VIs from the project, because LabVIEW needs it to find the network variables.
3. Set the IP address of your controller in the project, on the operator screen and in the INI file. The address in this repository is a placeholder. Check that the modules in the project match yours.
4. Copy `VC_Parameters.ini` to `c:\ni-rt\startup\` on the controller, and check the channel names, output limits and gains before connecting an actuator.
5. Deploy and run `VC_RT_Main.vi`, then run `VC_HMI.vi` on the PC and press Connect.

---
Developed by **Saad Khan**, Certified LabVIEW Developer. Client work shared with permission; client details have been removed.
