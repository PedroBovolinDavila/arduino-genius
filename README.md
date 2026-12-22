# Arduino Genius Game

An Arduino-based implementation of the classic Genius (Simon Says) memory game, featuring four colored LEDs, four push buttons, and a buzzer.

The project combines embedded C/C++ programming, digital electronics, sound generation, and state-based programming to recreate the classic memory challenge.

## Project Overview

The objective is to memorize an increasingly long sequence of lights and sounds and reproduce it using the corresponding buttons.

Each successful round adds a new element to the sequence, progressively increasing the difficulty.

This project was developed collaboratively as part of the **Projeto Integrador** course in the Electrical Engineering program at **Universidade Estadual de Londrina (UEL)**.

Our group designed the circuit, developed the software, tested the simulation in Tinkercad, and assembled a physical prototype.

## Circuit Design

The following image shows the circuit designed and simulated using Tinkercad.

![Arduino Genius Circuit](images/circuito.png)

In addition to the simulation, the project was physically assembled and tested by our group as part of the academic coursework.

## Hardware Components

- Arduino board
- 4 LEDs (green, blue, red, and yellow)
- 4 push buttons for player input
- 1 dedicated start button
- 1 buzzer
- Resistors
- Connecting wires

## Pin Configuration

| Component | Arduino Pin |
|---|---|
| Green LED | 4 |
| Blue LED | 5 |
| Red LED | 6 |
| Yellow LED | 7 |
| Green Button | 8 |
| Blue Button | 9 |
| Red Button | 10 |
| Yellow Button | 11 |
| Start Button | 2 |
| Buzzer | A4 |

All player buttons are configured using the Arduino's internal pull-up resistors (`INPUT_PULLUP`). Therefore, a button press is detected as a LOW signal.

## Game Logic

The program is organized around a finite state machine controlled by the `modo` variable. Each state represents a different stage of the game.

### Initial State (`i`)

When the Arduino starts, an introductory animation plays using the LEDs and buzzer.

The player can start a new game by pressing the dedicated start button or any of the four colored buttons.

### Sequence Generation (`p`)

The Arduino generates a random sequence using the `random()` function.

- Each LED represents a different sound frequency.
- LEDs illuminate individually, accompanied by their corresponding sounds.
- The sequence grows by one element after each successful round.
- The sequence is stored in the `ordemLeds` array, which supports up to 25 elements.

The sequence timing is controlled using `millis()`, avoiding blocking delays during playback.

### Player Input (`r`)

After the sequence is displayed, the game waits for the player's response.

- Each button corresponds to one LED and one sound.
- Pressing a button activates its corresponding LED and buzzer tone.
- The player's input is compared against the stored sequence.

If the input is correct, the player advances through the sequence. Once the entire sequence is reproduced correctly, a new round begins.

An incorrect input immediately triggers the error state.

### Error State (`e`)

When the player makes a mistake:

- All four LEDs turn on simultaneously.
- The buzzer produces a low-frequency error tone.
- After the error signal, the game returns to the initial state.

The player can then start another game.

### Maximum Sequence Length

The game supports sequences of up to 25 elements. Completing all 25 rounds returns the program to its initial state.

## Software Architecture

The program uses a state machine to separate game behavior into four main states.

| State | Description |
|---|---|
| `i` | Initial animation and game initialization |
| `p` | Sequence generation and playback |
| `r` | Player input and sequence validation |
| `e` | Error handling and game reset |

### Button Debouncing

Mechanical buttons can generate multiple electrical transitions during a single press due to contact bounce.

To prevent false readings, the project implements a non-blocking debounce algorithm using `millis()`.

Each button is represented by a `Botao` structure containing:

- `estadoAnterior`: Previous electrical reading.
- `estadoEstavel`: Last confirmed stable state.
- `ultimoTempoMudanca`: Timestamp of the last detected transition.

A button press is only registered after the electrical signal remains stable for at least 50 milliseconds.

### Hardware Interrupts

The dedicated start button is connected to digital pin 2 and configured with `attachInterrupt()`.

The interrupt is triggered on the falling edge (`FALLING`), allowing the start button to trigger game initialization independently of the regular button-reading routine.

### Sound Generation

The buzzer uses Arduino's `tone()` and `noTone()` functions to generate different frequencies.

Each colored LED has an associated frequency, providing auditory feedback that complements the visual sequence.

## Technologies and Concepts

- Arduino
- Embedded C/C++
- GPIO configuration
- Digital input and output
- Hardware interrupts
- Finite State Machines (FSM)
- Non-blocking timing with `millis()`
- Button debouncing
- Random sequence generation
- Sound generation with `tone()`
- Circuit simulation with Tinkercad
- Hardware prototyping

## Project Structure

```text
arduino-genius-game/
│
├── images/
│   └── circuito.png
│
├── genius.cpp
│
└── README.md
```

## Getting Started

### Requirements

- Arduino IDE
- Compatible Arduino board
- Required electronic components

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/arduino-genius-game.git
   ```

2. Open the `genius.cpp` source file.

3. To compile using the Arduino IDE, create an Arduino sketch named `genius` and place the source code inside `genius.ino`.

4. Assemble the circuit according to the pin configuration.

5. Select the appropriate board and port in the Arduino IDE.

6. Upload the program to the board.

7. Press the start button or any colored button to begin playing.

## Academic Context

Developed as part of the **Projeto Integrador** course in the Electrical Engineering program at **Universidade Estadual de Londrina (UEL)**.

This project provided practical experience in embedded systems, electronic circuit design, hardware integration, and collaborative software development.

It also allowed us to apply programming concepts to a physical system, combining software logic with real-world electronic components.
