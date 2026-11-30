# CONTROLS

A portfolio of my projects. Each project has its own folder with a description
and screenshots.

## Projects

| Project | Description | Link |
|---------|-------------|------|
| CompactLogix Sequential Taillight Controller | Studio 5000 sequential taillights driven by an SQO sequencer stepping a [1, 3, 7, 0] pattern array every 2 seconds, with interlocked left/right sides and a proximity-sensor hazard mode that flashes the reds at 2 Hz, tested on a physical lab station | [View](compactlogix-sequential-taillights/) |
| CompactLogix Parking Garage Counter with HMI | Studio 5000 car counter using CTU/CTD on a shared counter with DN-bit and LES/MOV limits, plus a FactoryTalk View HMI with an animated barrier gate, live car count, and enter/exit/full indicators, tested on a physical lab station | [View](compactlogix-parking-garage-counter-hmi/) |
| CompactLogix Traffic Light Controller | Studio 5000 two-direction traffic light with four chained TON timers, a one-shot/XOR direction toggle, and a proximity sensor that uses EQU/GRT compares to switch to amber early, tested on a physical lab station | [View](compactlogix-traffic-light-controller/) |
| CompactLogix Conveyor Start/Stop with Auto Shutoff | Studio 5000 conveyor control with a one-button start/stop toggle, a 10-second TON automatic shutoff, a two-timer flashing light, and run/stop pilot lights, tested on a physical lab station | [View](compactlogix-conveyor-auto-shutoff/) |
| CompactLogix Garage Door State Machine | Studio 5000 state machine for a garage door with one-button up/down control, TON travel timers, state pilot lights, and proximity-sensor safety reversal, tested on a physical lab station | [View](compactlogix-garage-door-state-machine/) |
| CompactLogix Timed Motor Control | Studio 5000 ladder logic that runs a DC motor for 5 seconds with a TON timer, with Stop/E-Stop handling and a latched red fault light, tested on a physical lab station | [View](compactlogix-timed-motor-control/) |
| Prox Sensor Motor Control Station | Reverse-engineered CompactLogix training station with an NPN proximity sensor, motor/light control logic, BOM, and panel documentation | [View](prox-sensor-motor-control-station/) |
| CompactLogix 3-Wire Start/Stop | Tag-based ladder logic program on an Allen-Bradley CompactLogix PLC, downloaded to a physical lab station over EtherNet/IP with an interlocked start/stop and indicator light circuit | [View](compactlogix-3-wire-start-stop/) |
| Nut Filling Station | RSLogix 500 conveyor project that routes labeled boxes to the correct hopper and manages the fill cycle | [View](NutFillingStation/) |
| Compressor Receiver Pressure Control | SLC 500 ladder logic project controlling receiver pressure in a 90–110 psi deadband | [View](pressure-control/) |
