# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

name: keerthana V  reg no:26011011
date : 4/12/2026 


## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter

<img width="1296" height="981" alt="image" src="https://github.com/user-attachments/assets/d4f54f38-1fe6-4e15-bac6-5569c12f8b36" />


### Half wave rectifier with filter

<img width="1600" height="1028" alt="image" src="https://github.com/user-attachments/assets/c37a17f9-d1df-492e-9c8d-b4bb1913b5c9" />


### Full wave bridge rectifier without filter

<img width="1600" height="809" alt="image" src="https://github.com/user-attachments/assets/9a90de00-9f8e-4f55-94c8-a35f611fc225" />


### Full wave bridge rectifier with filter

<img width="1600" height="795" alt="image" src="https://github.com/user-attachments/assets/0a46e357-8a5e-4801-8d80-76c4fc3808ee" />


## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform

<img width="1050" height="532" alt="Screenshot 2026-12-04 191401" src="https://github.com/user-attachments/assets/62d2e170-b899-4925-9106-73e502221c97" />

<img width="1051" height="537" alt="Screenshot 2026-12-04 191428" src="https://github.com/user-attachments/assets/82256fd1-fa83-4af6-9142-a29eeb91d080" />


### Half wave rectifier with filter – waveform

<img width="1043" height="756" alt="Screenshot 2026-12-04 191503" src="https://github.com/user-attachments/assets/64a0ba13-978f-404a-8b40-5bd6c4e25848" />

<img width="1051" height="535" alt="Screenshot 2026-12-04 191534" src="https://github.com/user-attachments/assets/08676023-3486-4ae3-9ddf-633af60d6021" />


### Full wave bridge rectifier without filter – waveform

<img width="1050" height="405" alt="Screenshot 2026-12-04 191623" src="https://github.com/user-attachments/assets/a91abf45-7f3c-4368-b431-66cca8287d9f" />

<img width="1048" height="542" alt="Screenshot 2026-12-04 191646" src="https://github.com/user-attachments/assets/909c4f7f-70b1-4a2a-a31f-1220c7e59554" />


### Full wave bridge rectifier with filter – waveform

<img width="1042" height="360" alt="Screenshot 2026-12-04 191718" src="https://github.com/user-attachments/assets/7688b3d0-6704-412c-962f-6403339b31a3" />

<img width="1043" height="545" alt="Screenshot 2026-12-04 191740" src="https://github.com/user-attachments/assets/44d80fe7-c1d2-4bed-b5b3-28176cac9fc1" />

## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
