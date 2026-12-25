# Traffic Light Controller Using FSM

## Project Overview
This project implements a digital Traffic Light Controller using a Finite State Machine (FSM) in Logisim Evolution.

The controller cycles through three traffic light states: RED, GREEN, and YELLOW. The state transitions are controlled by a clock signal.

## Tools Used
- Logisim Evolution

## FSM State Representation

| State | Q1 Q0 | Traffic Light |
|---|---|---|
| S0 | 00 | RED |
| S1 | 01 | GREEN |
| S2 | 10 | YELLOW |
| S3 | 11 | Unused |

## State Transition Sequence

RED → GREEN → YELLOW → RED

| Current State | Next State |
|---|---|
| 00 | 01 |
| 01 | 10 |
| 10 | 00 |
| 11 | 00 (designed recovery transition) |

## Boolean Expressions

**Next State Logic**

- D1 = Q1'Q0
- D0 = Q1'Q0'

**Output Logic**

- RED = Q1'Q0'
- GREEN = Q1'Q0
- YELLOW = Q1Q0'

## Working
- Two D flip-flops store the current FSM state.
- Combinational logic determines the next state.
- The controller advances on the rising edge of the clock.
- A reset input brings the controller back to the initial RED state (00).
- Three LEDs indicate the current traffic light.

## Testing Performed
- Verified the RED → GREEN → YELLOW → RED sequence.
- Verified that state changes occur on the rising clock edge.
- Verified that the falling edge does not advance the state.
- Verified reset operation from all three valid states.

## Project Files
- `Traffic_Light_Controller_Project.circ` – Logisim Evolution circuit file.

## Learning Outcomes
- Understanding Finite State Machines.
- Designing state transition logic.
- Implementing D flip-flops and combinational logic.
- Testing sequential digital circuits.

## Circuit Diagram

![Traffic Light Controller Circuit](traffic-light-controller.png.png)

## Simulation Results

### 1. RED State
![RED State](red-state.png.png)

### 2. GREEN State
![GREEN State](green-state.png.png)

### 3. YELLOW State
![YELLOW State](yellow-state.png.png)


## FSM State Transition Diagram

```mermaid
stateDiagram-v2
    [*] --> RED : Reset

    RED --> GREEN : Rising Clock Edge
    GREEN --> YELLOW : Rising Clock Edge
    YELLOW --> RED : Rising Clock Edge
```
  
