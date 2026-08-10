# Li-Fi Data Transfer System

## Overview

A basic Li-Fi (Light Fidelity) data transfer system that uses visible light for wireless communication.

This project was developed without using a microcontroller.

## Objective

To demonstrate data transmission using visible light with an LED as the transmitter and a photodiode as the receiver.

## Components Used

- LED
- Photodiode
- LM741 Op-Amp
- Resistors
- Breadboard
- Jumper wires
- Power supply

## Working

The input signal is used to control the LED.

The LED transmits the signal through variations in light intensity. The photodiode detects these variations and converts them back into an electrical signal.

The received signal is then processed using an LM741 op-amp to obtain the output.

## Block Diagram

Input Signal → LED Transmitter → Visible Light → Photodiode Receiver → LM741 Op-Amp → Output

## Technologies / Concepts

- Li-Fi / Visible Light Communication
- Optical Communication
- Analog Electronics
- Photodiode Detection
- Op-Amp Signal Processing

## Project Features

- Wireless data transmission using visible light
- No microcontroller used
- Low-cost hardware implementation
- Simple transmitter and receiver design

## Future Scope

- Increase transmission distance
- Improve data transmission speed
- Implement bidirectional communication
- Develop a PCB-based compact system
