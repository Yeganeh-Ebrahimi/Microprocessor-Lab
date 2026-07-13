# STM32 Microprocessor Laboratory Architecture

A structured educational repository containing STM32 firmware experiments, hardware configurations, and embedded system analysis.

This project demonstrates fundamental embedded programming concepts using:

- STM32CubeID
- STM32CubeMX
- STM32 HAL Library
- Proteus Simulation Environment

The experiments cover GPIO programming, interrupts, timers, UART communication, ADC/DAC conversion, and DMA-based data acquisition.

---

# Repository Structure

```text
STM32-Microprocessor-Lab/

├── README.md

├── Lab01-CubeMX_IAR_Baseline/
│   └── Firmware/

├── Lab02-GPIO_Output/
│   └── Firmware/

├── Lab03-GPIO_Input_Polling/
│   └── Firmware/

├── Lab04-EXTI_Interrupt/
│   └── Firmware/

├── Lab05-UART_USART/
│   └── Firmware/

├── Lab06-Timers_Counters/
│   └── Firmware/

├── Lab07-DAC_Output/
│   └── Firmware/

└── Lab08-ADC_DMA/
    └── Firmware/
```

---

# Laboratory Overview

| Laboratory | Topic | Main Concepts |
|------------|-------|---------------|
| Lab 01 | STM32CubeMX & IAR Setup | Code generation and project configuration |
| Lab 02 | GPIO Output | Digital output control |
| Lab 03 | GPIO Input Polling | Synchronous input monitoring |
| Lab 04 | EXTI Interrupts | NVIC, ISR, interrupt priorities |
| Lab 05 | UART Communication | Serial data transmission |
| Lab 06 | Timers & Counters | Hardware scheduling and event counting |
| Lab 07 | DAC | Digital-to-Analog conversion |
| Lab 08 | ADC | Analog acquisition and DMA |

---

# Lab 01: STM32CubeMX & IAR Integration

## Objective

Understanding the STM32 development workflow and automatic code generation.

Topics:

- STM32CubeMX configuration
- IAR project generation
- HAL initialization
- User code protection zones

### Important Rule

Always place custom code inside USER CODE blocks.

---

# Lab 02: GPIO Output Control

## Objective

Controlling digital outputs using STM32 GPIO peripherals.

Concepts:

- GPIO configuration
- Output modes
- Pin states
- HAL GPIO drivers

---

# Lab 03: GPIO Input Polling

## Objective

Reading external digital inputs using synchronous polling.

Concepts:

- Button reading
- Input registers
- Software debounce
- Runtime debugging


## Polling Architecture

```text
CPU
 |
Read GPIO State
 |
Process Condition
 |
Repeat
```


### Advantages

- Simple implementation
- Easy debugging


### Disadvantages

- CPU continuously occupied
- Higher power consumption
- Poor real-time scalability

---

# Lab 04: External Interrupts (EXTI)

## Objective

Handling hardware events asynchronously using interrupts.

Concepts:

- EXTI controller
- NVIC priorities
- ISR execution
- Hardware debouncing

---

# Lab 05: UART / USART Serial Communication

## Objective

Implementing serial communication between STM32 and external devices.

Concepts:

- UART protocol
- USART peripheral
- Baud rate configuration
- Serial frames
- Interrupt communication


## UART vs USART

| UART | USART |
|-|-|
| Asynchronous only | Synchronous + asynchronous |
| No clock line | Optional clock line |
| Simple communication | Advanced communication |


## Serial Frame Structure

| Component | Purpose |
|-|-|
| Start Bit | Synchronization |
| Data Bits | Information transfer |
| Parity Bit | Error detection |
| Stop Bit | End of transmission |

---

# Lab 06: Timers & Counters

## Objective

Using hardware timers for accurate timing and event measurement.

Concepts:

- Timer peripherals
- Periodic interrupts
- Hardware counters
- Multi-rate scheduling


## Timer-Based Scheduling

Hardware timers replace software delays.

Example:

```text
Timer Interrupt

 ├── LED 1 : 1000 ms
 |
 ├── LED 2 : 500 ms
 |
 └── LED 3 : 200 ms
```


Advantages:

- Non-blocking execution
- Accurate timing
- Better multitasking


## External Counter Mode

Timers can count external pulses.

```text
External Signal

       ↓

Timer Counter Register
```


Applications:

- Frequency measurement
- Pulse counting
- Encoder systems

---

# Lab 07: Digital-to-Analog Converter (DAC)

## Objective

Generating analog voltage signals from digital values.

Concepts:

- DAC resolution
- Voltage quantization
- Analog waveform generation


## 12-bit DAC Mapping

Digital range:

```text
0 ---------------- 4095
```


Voltage equation:

\[
V_{out}=V_{ref}\times\frac{DigitalValue}{4095}
\]


---

# Lab 08: ADC Acquisition Methods

## Objective

Analyzing different ADC data acquisition architectures.

Three approaches:

1. Polling
2. Interrupt
3. DMA


## ADC Comparison

| Feature | Polling | Interrupt | DMA |
|-|-|-|-|
| CPU Usage | High | Medium | Very Low |
| Blocking | Yes | No | No |
| Speed | Low | Medium | High |
| Complexity | Easy | Medium | Advanced |


## Polling Mode

CPU waits until ADC conversion finishes.

Suitable for:

- Simple sensors
- Low-speed measurements


## Interrupt Mode

ADC notifies CPU after conversion completion.

Suitable for:

- Real-time applications
- Medium-speed sampling


## DMA Mode

ADC transfers data directly into RAM.

Advantages:

- Minimum CPU involvement
- Continuous sampling
- High-performance acquisition


Applications:

- Audio processing
- Signal analysis
- Sensor monitoring

---

# Final Learning Outcomes

## Hardware Skills

 GPIO configuration  
 Timer programming  
 ADC/DAC operation  
 UART communication  


## Embedded Programming Skills

 STM32 HAL programming  
 Interrupt-driven architecture  
 Polling-based systems  
 DMA data transfer  
 Real-time scheduling  


## Development Tools

- STM32CubeMX
- STM32 HAL Library
- Proteus
- STM32CubeID
