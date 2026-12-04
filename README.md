# AM Radio Receiver (225 kHz)

An AM receiver for 225 kHz (Polskie Radio Program 1, longwave), designed and built from discrete components only. No ICs. Simulated in LTspice, built on a breadboard, and drives an 8 Ω speaker at about 1 W.

![Schematic](screenshot.png)

## Signal chain

```
antenna -> CE amp (Q1) -> JFET buffer (J1) -> CE amp (Q3) -> JFET buffer (J3)
        -> envelope detector (D2) -> JFET buffer (J2) -> CE driver (Q4)
        -> class AB push-pull (BD139 / BD140) -> 8 ohm speaker
```

| Stage | Parts | Role |
|-------|-------|------|
| RF amplifier 1 | Q1 (2N3904), C3 | Common-emitter amplifier with emitter bypass for gain at the carrier frequency |
| Buffer 1 | J1 (J201 N-JFET) | Source follower, high input impedance, isolates the stages |
| RF amplifier 2 | Q3 (2N3904), C7 | Second common-emitter gain stage |
| Buffer 2 | J3 (J201) | Source follower feeding the detector |
| Envelope detector | D2, C6 (220 pF), R11, R12 | Diode detector that recovers the audio envelope from the carrier |
| Buffer 3 | J2 (J201) | Source follower between the detector and the audio stage |
| Audio driver | Q4 (2N3904) | Common-emitter driver for the output stage |
| Power amplifier | BD139 / BD140, D3, D4 | Class AB push-pull, diodes bias the pair to reduce crossover distortion |
| Output | C9 (1000 µF), 8 Ω | AC-coupled to the speaker, about 1 W |

Supply: single 24 V rail.

## Simulation

The input is modelled with a behavioral source (`B1`): a 225 kHz carrier, amplitude about 0.7 mV, amplitude-modulated with a 100 Hz tone. Transient analysis runs for 500 ms (`.tran 500m`).

1. Install [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html)
2. Put the `.asc` file in the same folder as `bd139.lib` and `bd140.lib` (the output transistors use these models)
3. Open the `.asc` file and run the simulation
4. Plot the voltage across the 8 Ω load to see the recovered 100 Hz tone

## Build

Built on a solderless breadboard from the same schematic
