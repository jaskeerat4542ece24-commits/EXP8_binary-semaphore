# STM32 RTOS Semaphore Synchronization and Deferred Interrupt Processing

This repository contains an embedded C project developed for the STM32 Nucleo-F446RE development board. The project demonstrates the concept of Deferred Interrupt Processing by utilizing an External Interrupt (EXTI) and a FreeRTOS Binary Semaphore to synchronize a hardware event with a real-time task.

---

## Project Overview

The objective of this project is to move time-consuming application logic out of an Interrupt Service Routine (ISR) and into a dedicated RTOS task. This maintains system responsiveness and ensures the CPU spending inside the ISR remains minimal.

* **Kernel Framework:** FreeRTOS managed via the CMSIS-RTOS V2 wrapper layer.
* **Synchronization Primitive:** Binary Semaphore (initialized to 0/Unavailable).
* **Hardware Trigger:** Onboard User Push Button (PC13) configured with the EXTI controller.
* **Deferred Task Execution:** When the push button is pressed, the EXTI ISR quickly releases the binary semaphore and exits. The blocked LED task immediately wakes up, takes the semaphore, and blinks the user LED (PA5) 5 times with a 250 ms delay.

---

## Technical Architecture

The workflow follows a standard Producer-Consumer synchronization model:

1. **The Blocked Consumer:** At startup, the LED Control Task attempts to acquire the binary semaphore. Because the semaphore count is 0, the task enters the **Blocked** state, yielding CPU execution.
2. **The Hardware Producer:** A physical press on the user button triggers an asynchronous external interrupt. The CPU halts regular execution to run the `HAL_GPIO_EXTI_Callback`.
3. **Signaling Mechanism:** Instead of executing the processing loop inside the ISR, the callback invokes `osSemaphoreRelease` to increment the semaphore count to 1.
4. **Context Switch:** The FreeRTOS scheduler instantly moves the LED task from the Blocked state to the **Ready** state. Due to its priority assignment, a context switch occurs, the task consumes the semaphore token, runs the 5-cycle blink sequence, and safely blocks again.

---

## Hardware Requirements

* Development Board: STM32 Nucleo-F446RE (ARM Cortex-M4)
* Connectivity: USB Type-A to Mini-B cable (for flashing and debugging)

---

## Hardware & Peripheral Configuration

The hardware initialization profile is built via STM32CubeMX using these configurations:

| Component / Interface | MCU Pin | Configuration Mode | Function |
| :--- | :--- | :--- | :--- |
| **User LED (LD2)** | `PA5` | GPIO Output | Status Indicator Blinks |
| **Push Button (B1)** | `PC13` | GPIO EXTI13 | Falling Edge Trigger Detection |
| **SYS Timebase Source** | N/A | Hardware Timer (`TIM6`) | Isolated HAL Tick Source |

### Critical System Core Adjustments
* **Interrupt Enable:** Under System Core -> GPIO -> NVIC, the `EXTI line[15:10] interrupts` must be explicitly enabled.
* **Timebase Source Selection:** The HAL timebase source is shifted from `SysTick` to hardware timer **TIM6** to prevent resource conflicts, as FreeRTOS reserves `SysTick` exclusively for its internal kernel ticks.

---

## Software Implementation Structure

### EXTI Call-back Routine (Foreground ISR)
```c
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
  if(GPIO_Pin == GPIO_PIN_13)
  {
    // Release the semaphore to unblock the deferred task from the ISR context
    osSemaphoreRelease(myBinarySemHandle);
  }
}
