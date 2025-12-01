# Lab 9
Status Badge: ![Lab 9 Status](https://github.com/uofu-adv-emb-25/Lab9_GroupE/actions/workflows/main.yml/badge.svg)

This is the lab 9 repo for Brian and Luke.

## Invariants
    - There are only ever 0 or 1 trains on each of the SB and NB rails between the sensors
    - The alarm must be on or off
    - The barrier must be raised or lowered
    - The barrier must be lowered when a train is present
    - The alarm rings for a minimum of 20 seconds
    - The alarm must be on when a train is present and for 10 seconds after all trains depart
    - The barrier can only be down when the alarm is on
    - The approach signal will not be triggered again without the depart signal being triggered 
    - The depart signal will not be triggered without a precending aproach signal
    - Previous two imply train runs in one direction
    - The train reaches the barrier at least 10 seconds after the approach sensor
    - No vehicles or living organisms are present past the barrier when it is lowered
    - All components remain operational
    - Power is uninterrupted to all components

## Evaluate Example
If one train approaches and the barrier is lowered then a second train approaches and either train departs, you end up in a state where one train is present and the barrier is up.

## Evaluating Ours
We had similar issues but they were localized to if a second train approached while the barrier is already down.

## Prove it
| number | arms_down | alarm_on | northbound_present | southbound_present | north_approach | south_approach | north_depart | south_depart | time_elapsed | safety hazard |
|--------|-----------|----------|--------------------|--------------------|----------------|----------------|--------------|--------------|--------------|---------------|
| 0      | 0         | 0        | 0                  | 0                  | 6              | 5              | 24           | 24           | 29           | NO            |
| 1      | 0         | 0        | 0                  | 1                  | 7              | 23             | 24           | 0            | 29           | 16, 17        |
| 2      | 0         | 0        | 1                  | 0                  | 23             | 7              | 0            | 24           | 29           | 16, 17        |
| 3      | 0         | 0        | 1                  | 1                  | 23             | 23             | 5            | 6            | 29           | 16, 17        |
| 4      | 0         | 1        | 0                  | 0                  | 6              | 5              | 24           | 24           | 0            | NO (probably) |
| 5      | 0         | 1        | 0                  | 1                  | 7              | 23             | 24           | 30           | 13           | NO (probably) |
| 6      | 0         | 1        | 1                  | 0                  | 23             | 7              | 30           | 24           | 14           | NO (probably) |
| 7      | 0         | 1        | 1                  | 1                  | 23             | 23             | 30           | 30           | 15           | NO (probably) |
| 8      | 1         | 0        | 0                  | 0                  | 6              | 5              | 24           | 24           | 29           | NO, but 18    |
| 9      | 1         | 0        | 0                  | 1                  | 15             | 23             | 24           | 4            | 29           | 17, 18        |
| 10     | 1         | 0        | 1                  | 0                  | 23             | 15             | 4            | 24           | 29           | 17, 18        |
| 11     | 1         | 0        | 1                  | 1                  | 23             | 23             | 13           | 14           | 29           | 17, 18        |
| 12     | 1         | 1        | 0                  | 0                  | 6              | 5              | 24           | 24           | 0, 12        | NO, but bad   |
| 13     | 1         | 1        | 0                  | 1                  | 15             | 23             | 24           | 4            | 13           | NO            |
| 14     | 1         | 1        | 1                  | 0                  | 23             | 15             | 4            | 24           | 14           | NO            |
| 15     | 1         | 1        | 1                  | 1                  | 23             | 23             | 13           | 14           | 15           | NO            |

| number | invariant |
|--------|-----------|
| 16     | The barrier must be lowered 10 seconds after an approach |
| 17     | The alarm must be on when a train is present and for 10 seconds after all trains depart |
| 18     | The barrier can only be down when the alarm is on |
| 19     | The alarm must be on or off |
| 20     | The barrier must be raised or lowered |
| 21     | There are only ever 0 or 1 trains on each of the SB and NB rails between the sensors |
| 22     | The alarm rings for a minimum of 20 seconds |
| 23     | The approach signal will not be triggered again without the depart signal being triggered |
| 24     | The depart signal will not be triggered without a precending aproach signal |
| 25     | The train reaches the barrier at least 10 seconds after the approach sensor |
| 26     | No vehicles or living organisms are present past the barrier when it is lowered |
| 27     | All components remain operational |
| 28     | Power is uninterrupted to all components |
| 29     | Time elapsed only triggers 10 seconds after the alarm turns on |
| 30     | The barrier is lowered until departure |


## FSM
![FSM](FSM.jpeg "FSM")
