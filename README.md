
# Ex. No.1 - SIMULATION ANALYSIS ON FOUR BAR CHAIN MECHANISM

## DATE: 01/12/2026

## AIM:To determine and simulate the displacement, acceleration and velocity analysis for the given four bar chain mechanism.

## GIVEN DATA:

- Fixed link (r1) = 100 mm
- Crank (r2) = 40 mm
- Coupler link (r3) = 90 mm
- Rocker (r4) = 80 mm
- Input angular velocity (ω2) = 5 rad/s

## THEORY:

A four bar chain mechanism consists of four rigid links connected by four turning pairs to form a closed kinematic chain. One link is fixed, while the remaining three links move relative to it.

In this experiment:
- AD represents the fixed link.
- AB represents the input crank.
- BC represents the coupler link.
- CD represents the output rocker.

The Grashof condition is:

S + L ≤ P + Q

40 + 100 ≤ 80 + 90

140 ≤ 170

Therefore, the given mechanism satisfies the Grashof condition.

## REQUIREMENTS:

- Virtual Labs Software
- Computer or Laptop
- Web Browser
- Internet Connection

## PROCEDURE:

1. Open the Virtual Lab and select Acceleration Analysis of Grashof Four Bar Mechanism.
2. Open the Variables section.
3. Enter the given link lengths and input angular velocity.
4. Set r1 = 100 mm, r2 = 40 mm, r3 = 90 mm and r4 = 80 mm.
5. Set the input angular velocity ω2 = 5 rad/s.
6. Click Simulation to run the mechanism.
7. Observe the position, velocity and acceleration diagrams.
8. Record the angular velocity, angular acceleration and linear velocity and acceleration values displayed in the simulation.

## VARIABLES:

| Variable | Value |
|---|---|
| r1 | 100 mm |
| r2 | 40 mm |
| r3 | 90 mm |
| r4 | 80 mm |
| ω2 | 5 rad/s |

![Variables](<img width="1002" height="478" alt="image" src="https://github.com/user-attachments/assets/7716e6e2-d62d-4781-ad53-b6a337889fce" />
)

## OUTPUT:

### Position, Velocity and Acceleration Diagrams

![Simulation Output](<img width="995" height="632" alt="image" src="https://github.com/user-attachments/assets/f916d4ee-cf17-4248-a150-2d5e3a388d69" />
)

### Simulation Results:

| Link | Length (mm) | θ (°) | ω (rad/s) | V (mm/s) | α (rad/s²) | Ac (mm/s²) | At (mm/s²) | A (mm/s²) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| r2 | 40 | 160 | 5 | 200 | 0 | 1000 | 0 | 1000 |
| r3 | 90 | 27.55 | 0.94 | 85.02 | 6.88 | 80.31 | 618.82 | 624.01 |
| r4 | 80 | 136.26 | 1.95 | 155.81 | -6.56 | 303.46 | -525 | 606.39 |

## RESULT:

Thus, the displacement, acceleration and velocity analysis for the given four bar chain mechanism is successfully simulated.

**Name:** Ashwin Kumaran P

**Register Number:** 26004251

