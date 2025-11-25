Introduction
A deadlock occurs when tasks are permanently blocked because each is waiting for a
resource held by another. It is characterized by four conditions: mutual exclusion,
hold and wait, no preemption, and circular wait. Embedded targets provide an
excellent platform to illustrate this with visible indicators. This experiment aims to (i)
reproduce a deterministic deadlock on STM32F103 with FreeRTOS, (ii) provide a clear
LED-based timeline of events, and (iii) outline verification steps using the FreeRTOS
task view.
Methods
Two FreeRTOS tasks are created with the same priority. Each task first locks a different
mutex, simulates work, and then tries to lock the second mutex with osWaitForever.
Since Task A holds mutex1 and waits for mutex2, while Task B holds mutex2 and waits
for mutex1, both become blocked indefinitely. LED patterns act as a live trace: “alive”
double-blink, solid ON while holding the first mutex, fast blinks while waiting for the
second mutex, and finally a frozen state (no further toggling).
Software:
• Toolchain/IDE: STM32CubeIDE (recent version).
• HAL: STM32F1 HAL drivers.
• RTOS: FreeRTOS via CMSIS-OS v1 interface.
• System tick base: moved to TIM1 (HAL tick increment in
HAL_TIM_PeriodElapsedCallback when htim->Instance == TIM1) to
avoid SysTick conflicts with FreeRTOS.
• Key RTOS config (effective):
o USE_PREEMPTION = 1
o CPU_CLOCK_HZ = 72000000
o TICK_RATE_HZ = 1000
o MAX_PRIORITIES ≥ 5
o MINIMAL_STACK_SIZE = 128
o TOTAL_HEAP_SIZE ≈ 8 KB
o USE_MUTEXES = 1, USE_RECURSIVE_MUTEXES = 1
Hardware:
• MCU board: STM32F103C8T6 (Blue Pill) or equivalent F103 variant.
• LEDs: Red on PA2, Orange on PA3; each with ~220 Ω series resistor to GND.
• Programmer: ST-Link V2 (SWD: 3V3, GND, SWDIO/PA13, SWCLK/PA14).
• Breadboard and jump wires.
Setup:
1. Clocking (72 MHz): HSE 8 MHz → PLL ×9 → SYSCLK 72 MHz; APB1 /2, APB2 /1.
2. GPIO: PA2, PA3 as Output Push-Pull, no pulls, low speed; both default LOW.
3. 3. Sys timebase: TIM1 (not SysTick). HAL_TIM_PeriodElapsedCallback
increments HAL tick on TIM1.
4. FreeRTOS/CMSIS-OS v1: enabled; mutexes allowed.
5. Tasks and mutexes :
mutex1 = osMutexCreate(osMutex(mutex1));
mutex2 = osMutexCreate(osMutex(mutex2));
osThreadDef(TaskA, TaskDeadlockA, osPriorityNormal, 0, 192);
osThreadCreate(osThread(TaskA), NULL);
osThreadDef(TaskB, TaskDeadlockB, osPriorityNormal, 0, 192);
osThreadCreate(osThread(TaskB), NULL);
Procedure:
1. Build & Flash: Clean/build in STM32CubeIDE; program via ST-Link; start
execution.
2. LED Timeline (approx.):
a. 0.0–0.5 s: PA2 double-blink (“alive”); PA3 OFF (Task B sleeps 500 ms).
b. 0.5–1.2 s: PA2 solid ON (Task A holds mutex1); B still sleeping/then
wakes.
c. ~0.5–0.7 s: PA3 double-blink (“alive”).
d. 0.7–1.7 s: PA3 solid ON (Task B holds mutex2).
e. 1.2–2.2 s: PA2 fast blinks (A waits for mutex2 with osWaitForever).
f. 1.7–2.7 s: PA3 fast blinks (B waits for mutex1 with osWaitForever).
g. >2.7 s: Both LEDs freeze (deadlock reached).
