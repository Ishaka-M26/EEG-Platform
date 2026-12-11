

# EEG Platform

A custom multichannel EEG acquisition platform for exploring real-time EEG processing and closed-loop neurotechnology.
<p align="center">
  <img src="docs/images/eeg-frontend-pcb2.jpg" width="450">
</p>

## Demo: Real-Time Blink Detection

The ADS1299 acquires data at 250 samples per second (SPS). The processor uses every 10th sample to calculate the peak-to-peak amplitude of Channel 1 over a 1-second window (25 samples).
When the peak-to-peak amplitude exceeds a threshold of 800 ADC counts, an LED is activated and held on for approximately 5 seconds.

In this test, a manually performed eye blink produced a transient
increase in the measured range and triggered the LED in real time.

<!-- video -->
https://github.com/user-attachments/assets/f996c3a0-e510-41c0-a689-779db01b0a72


### Electrode Placement
For the blink detection experiment, Channel 1 was configured to measure the differential voltage between Fp1 and A1, following the International 10–20 electrode placement system.
- CH1P (1P): Fp1, left frontopolar region
- CH1N (1N): A1, left earlobe (reference electrode)

The frontal electrode placement allows the system to capture voltage transients associated with eye blinks. These transients are primarily related to ocular activity (EOG artifacts) rather than cortical EEG activity.
<p align="center">
  <img src="docs/images/blink_electrode_placement.png" width="450">
</p>

<p align="center">
  <em>Electrode placement for blink detection based on the International 10–20 system.</em>
</p>

### Example output

```text
CH1 min=-23961 max=-23366 range=595  LED=0
CH1 min=-24158 max=-23965 range=193  LED=0
CH1 min=-24212 max=-22453 range=1759 LED=1  <-- blink detected
CH1 min=-24368 max=-24239 range=129  LED=1
CH1 min=-24333 max=-24226 range=107  LED=1
CH1 min=-24637 max=-24358 range=279  LED=1
```

The third window exceeded the detection threshold:
1759 > 800

and triggered the LED. The LED remains on for approximately 5 seconds
after detection, which is why LED=1 continues in the following
windows even though their ranges fall below the threshold.



## Experiment: Alpha-Band Spectral Analysis

As a next step toward real-time EEG-based brain-state estimation, I implemented FFT-based spectral analysis on the Zynq processing system.

EEG signals were recorded from an occipital channel under eyes-open (EO) and eyes-closed (EC) conditions. Power spectral density (PSD) was calculated using a 256-point Hann-windowed FFT at a sampling rate of 250 SPS.

### Preliminary Results

<p align="center">
  <img src="docs/images/alpha_psd.png" width="80%">
</p>

*Mean PSD under eyes-open and eyes-closed conditions. The shaded region indicates the alpha band (8–13 Hz).*

The preliminary results show differences in spectral power between the two conditions. However, a clear eyes-closed increase within the alpha band was not observed. Larger differences appeared at frequencies above 13 Hz.

Further validation of electrode contact, signal quality, and spectral characteristics is needed before attributing these differences to cortical alpha activity.


### Electrode Placement

For the alpha-band experiment, Channel 1 was configured to measure the differential voltage between the left occipital region and the left ear, based on the International 10–20 electrode placement system.
- CH1P (1P): Near O1, left occipital region
- CH1N (1N): A1, left ear (reference electrode)

Ten20 conductive paste was applied to improve electrode contact with the scalp.
<p align="center">
  <img src="docs/images/ten20.jpg" width="180" alt="Ten20 conductive paste">
</p>
<p align="center">
  <sub>Ten20 conductive paste used for electrode contact.</sub>
</p>

The occipital electrode placement was selected to investigate alpha-band activity (8–13 Hz), which is commonly more prominent over posterior brain regions during eyes-closed conditions.




## Setup

<p align="center">
  <img src="docs/images/eeg_platform_setup.png" width="80%">
</p>

**Prototype setup: EEG electrodes, custom ADS1299 interface board, and Zybo Zynq-7000.**


<p align="center">
  <img src="docs/images/eeg_platform_setup_major_components.png" width="80%">
</p>

**Hardware connections and major components of the current prototype.**


# Overview
A custom EEG acquisition platform for real-time neural signal measurement and future closed-loop neurostimulation research.

The system is built around a custom ADS1299-based EEG frontend and a Zynq-based processing platform.  
The current focus is reliable multichannel EEG acquisition, real-time data transfer, and system-level validation from analog input to digital processing.

---

## System Overview

![EEG Platform System Overview](docs/images/system_overview.png)

The platform consists of:

- **Custom EEG Frontend Board**
  - ADS1299-based multichannel EEG acquisition
  - Input protection
  - On-board power regulation
  - BIAS / common-mode feedback
  - SPI interface to the processing platform

- **Zybo Z7 / Zynq Platform**
  - ADS1299 SPI interface
  - EEG data reception and transfer
  - Optional real-time processing
  - Future stimulation trigger generation

- **Host PC**
  - Visualization
  - Data logging
  - Offline analysis
  - System configuration

The long-term goal is to extend this platform toward a closed-loop architecture in which brain-state information is estimated in real time and used to control non-invasive stimulation.

---

## Custom EEG Frontend

The EEG frontend board is designed specifically for this project.

![EEG Frontend PCB](docs/images/eeg-frontend-pcb-implemented.png)

It is based on the **ADS1299**, an 8-channel, 24-bit analog front end for biopotential measurement.  
The board integrates EEG input protection, analog acquisition, power regulation, and the digital interface required for connection to the Zynq platform.

The KiCad schematic and PCB design files are available in:

```text
hardware/kicad/eeg-frontend/
```

## ADS1299 Initialization

The ADS1299 is configured directly from FPGA logic over SPI.
The initialization sequence was verified on hardware using Vivado ILA.

![ADS1299 SPI initialization](docs/images/ads1299_spi_init.png)

Vivado ILA capture of the ADS1299 initialization sequence. SPI chip-select, clock, and DIN activity are monitored in the PL, and config_done is asserted after the initialization sequence completes.

### Initialization sequence

| Step | SPI command | Purpose |
|---|---|---|
| 1 | `SDATAC (0x11)` | Stop continuous data mode before register writes |
| 2 | `WREG CONFIG3` | Enable internal reference |
| 3 | `WREG CH1SET..CH8SET` | Configure channel gain and input mode |
| 4 | `RDATAC (0x10)` | Resume continuous data output |


---

## Project Direction

The project is being developed in stages:

1. **EEG frontend design and fabrication**
2. **Multichannel EEG acquisition**
3. **Zynq-based real-time data handling**
4. **Signal processing and brain-state estimation**
5. **Future closed-loop stimulation integration**

The initial objective is not to build a complete clinical neurostimulation device, but to establish a reliable hardware and software platform for real-time EEG-based neural interface research.

---

## Repository Structure

```text
eeg-platform/
├── docs/
│   └── images/
│       ├── eeg-frontend-3d.png
│       ├── eeg-frontend-pcb.png
│       └── system_overview.png
│
├── hardware/
│   └── kicad/
│       ├── eeg-frontend/
│       └── reference_design/
│
└── README.md
```
