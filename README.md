# LiFi Analog Data Transfer System

## 📌 Project Overview

This project demonstrates a **LiFi (Light Fidelity) based analog data transfer system** in which visible light is used as the communication medium.

Unlike conventional RF-based wireless communication, this system transmits an **analog audio signal through variations in LED light intensity**. The transmitted optical signal is detected by a photodiode and reconstructed into an electrical signal at the receiver.

The system follows the principle of **Intensity Modulation and Direct Detection (IM/DD)**.

---

## 🎯 Objectives

* To understand the fundamental principles of LiFi and visible light communication.
* To design a functional transmitter and receiver for analog signal transmission.
* To transmit an audio signal wirelessly using visible light.
* To study the effects of distance, alignment, and ambient light on communication.
* To analyze the transmitted and received waveforms using a Digital Storage Oscilloscope (DSO).
* To understand practical limitations of short-range optical communication.

---

## ⚙️ System Architecture

```text
Audio Input
     │
     ▼
Transmitter Amplifier
     │
     ▼
     LED
     │
     │  Visible Light
     ▼
  Photodiode
     │
     ▼
Receiver Amplifier
   (LM741)
     │
     ▼
  Speaker
```

The transmitter converts the input audio signal into variations in LED light intensity. The photodiode detects these variations and converts them back into an electrical signal, which is amplified and reproduced through a speaker.

---

## System Block Diagram

![LiFi System Block Diagram]
<img width="528" height="419" alt="Block diagram" src="https://github.com/user-attachments/assets/74566424-c9e6-4693-8604-00b4821b4ef2" />

---

## 🔧 Hardware Components

| Component          | Function                              |
| ------------------ | ------------------------------------- |
| LED                | Optical transmitter                   |
| Photodiode (BPW34) | Optical receiver                      |
| LM741 Op-Amp       | Amplification of the received signal  |
| Resistors          | Current control and biasing           |
| Capacitors         | Coupling, filtering and stabilization |
| 9V Battery         | Power supply                          |
| Breadboard         | Circuit prototyping                   |
| Connecting Wires   | Electrical connections                |
| Audio Input Jack   | Audio signal input                    |
| Speaker            | Audio output                          |

The component selection and functions are based on the implemented LiFi prototype described in the project report.

---

## 🔌 Working Principle

### 1. Transmitter

An audio signal from an external source is applied to the transmitter through an audio jack.

The signal is amplified and applied to the LED. The LED intensity varies according to the instantaneous amplitude of the audio signal.

### 2. Optical Channel

The varying LED light carries the analog information through free space.

The transmitter and receiver require proper line-of-sight alignment for reliable communication.

### 3. Receiver

The BPW34 photodiode detects the variations in received light intensity and converts them into a corresponding electrical current.

Since the received signal is weak, it is amplified using an LM741 operational amplifier.

### 4. Output

The amplified signal is supplied to a speaker, which converts the recovered electrical signal back into audible audio.

---

## Circuit Diagram
<img width="549" height="419" alt="Circuit diagram" src="https://github.com/user-attachments/assets/1bfef076-d86a-47ee-9a2e-b6e0fbf45818" />

---

## 🧪 Experimental Testing

The prototype was tested under different conditions to study:

* Transmission distance
* Transmitter-receiver alignment
* Ambient light interference
* Signal clarity
* Signal distortion
* Received waveform

The system was tested at distances ranging from **5 cm to 20 cm** in an indoor environment. Reliable audio transmission was observed approximately within **10–15 cm** under suitable alignment and lighting conditions.

---

## 📊 Results

| Parameter                   | Observed Result              |
| --------------------------- | ---------------------------- |
| Reliable transmission range | Approximately 10–15 cm       |
| Signal delay                | Approximately 0 ms           |
| Audio clarity               | High under optimal alignment |
| Ambient light interference  | Moderate                     |
| Power supply                | 9V DC                        |
| Estimated signal distortion | Less than 5%                 |

The report identifies distance, alignment, and ambient lighting as important factors affecting the received signal.

---

## 📈 DSO Waveform Analysis

The transmitted and received signals were observed using a Digital Storage Oscilloscope.

The transmitted waveform and reconstructed received waveform showed successful transfer through the optical channel. The received signal exhibited some amplitude reduction, noise and waveform smoothing due to factors including optical attenuation, photodiode sensitivity, ambient light and the amplification stage.

> **<img width="276" height="167" alt="image" src="https://github.com/user-attachments/assets/b8104873-fad4-4069-8dd1-e34106b8b752" />
**

---

## ⚠️ Limitations

* Requires direct line-of-sight communication.
* Communication range is limited.
* Ambient light can introduce interference.
* Alignment between LED and photodiode is important.
* The current prototype supports analog transmission rather than high-speed digital data transmission.

---

## 🚀 Future Scope

Possible improvements identified for the system include:

* Digital LiFi implementation
* Digital modulation techniques such as OOK, PWM and ASK
* Error detection and correction
* IoT integration
* Extended-range optical communication
* Portable LiFi modules
* Higher-speed data transmission

---

## 🛠️ Technologies / Concepts

* Analog Electronics
* Optical Wireless Communication
* Visible Light Communication
* Intensity Modulation
* Direct Detection
* Signal Amplification
* Photodiode Detection
* Circuit Design
* Digital Storage Oscilloscope (DSO)
* Signal Analysis

---

## 👩‍💻 Project Type

**Hardware / Electronics / Communication Engineering Project**

**Department:** Electronics & Telecommunication Engineering

**Academic Year:** 2025–2026
