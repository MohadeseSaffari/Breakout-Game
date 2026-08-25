# Micro Breakout — 8086 Assembly + STM32 Controller

A university microprocessor/interfacing project that implements a graphical **Breakout game in 8086 Assembly under DOSBox** and connects it to a simulated **STM32F401RE hardware controller in Proteus** through bidirectional UART communication.

The STM32 reads two push buttons to control the paddle and receives the game score and current state to display on a **16×2 LCD**. The project combines DOS/Assembly programming, embedded C, STM32, UART communication, Proteus simulation, and virtual serial ports.

## Features

* Breakout game written in 8086 Assembly
* Runs in DOSBox
* VGA Mode 13h, 320×200 graphics
* Paddle and ball movement
* Wall, paddle, and block collision detection
* 24 blocks arranged in 4 rows × 6 columns
* Random block HP values from 1 to 5
* Score system
* Win condition at score 30
* Game-over state
* Keyboard control for testing
* STM32F401RE external controller
* Two push buttons for left/right movement
* 16×2 LCD for score and game status
* Bidirectional UART communication
* Proteus simulation
* Virtual serial connection between DOSBox and Proteus

## Communication

UART settings:

```text
Baud rate: 9600
Data bits: 8
Parity: None
Stop bits: 1
```

STM32 sends:

```text
L -> Move paddle left
R -> Move paddle right
S -> Stop
```

The game sends:

```text
P<number> -> Current score
G0        -> Playing
G1        -> Game Over
G2        -> Win
```

## Tools Used

* 8086 Assembly
* DOSBox
* EMU8086 / compatible assembler
* STM32CubeMX
* Keil µVision
* STM32 HAL
* Proteus
* Virtual Serial Port Driver
* COMPIM

## How to Run

### 1. Create the virtual COM pair

Create a virtual serial pair:

```text
COM12 <-----> COM13
```

DOSBox will use COM12 and Proteus will use COM13.

### 2. Configure DOSBox

In `dosbox.conf`, configure:

```ini
[serial]
serial1=directserial realport:COM12
serial2=disabled
serial3=disabled
serial4=disabled
```

You can also automatically mount the project folder:

```ini
[autoexec]
mount c "C:\path\to\project"
c:
```

### 3. Build the STM32 project

Open the STM32 project in Keil µVision and build it.

The project should generate a HEX file.

Load this HEX file into the STM32F401RE component in Proteus.

### 4. Configure Proteus

Set COMPIM to:

```text
Port: COM13
Baud rate: 9600
Data bits: 8
Parity: None
Stop bits: 1
```

UART wiring:

```text
STM32 PA2 / USART2_TX -> COMPIM RXD
COMPIM TXD            -> STM32 PA3 / USART2_RX
```

### 5. Assemble the game

Compile:

```text
breakout_uart.asm
```

and generate the DOS executable, for example:

```text
BREAKOUT.EXE
```

Place the executable inside the folder mounted in DOSBox.

### 6. Run the complete project

Start the programs in this order:

1. Start the virtual COM pair.
2. Open Proteus.
3. Start the Proteus simulation.
4. Open DOSBox.
5. Run:

```dos
BREAKOUT.EXE
```

6. Press `SPACE` to start the game.
7. Use the two buttons in Proteus to move the paddle.

You can also control the game directly from the keyboard:

```text
A / Left Arrow  -> Move left
D / Right Arrow -> Move right
Q               -> Quit
```

## Project Files

Main project files include:

```text
breakout_uart.asm   -> Assembly game
Proteus project     -> Hardware simulation
BREAKOUT.EXE        -> Executable file
Breakout.hex        -> the machine code that the STM32 executes
```

## Final Result

The final system connects an 8086 DOS game to an ARM-based STM32 controller through UART. The STM32 acts as an external game controller while also displaying the current score and game status on the LCD.
