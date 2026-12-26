# FactroryIO_Basic_Elevator
PLC ladder logic for a three-level box conveyor system with two lifts, built in Siemens TIA Portal V20 for an S7-1200 and simulated with PLCSIM and Factory I/O. Boxes are emitted, routed in sequence to levels 0, 1 and 2, then collected and removed automatically. Uses edge detection, latches, TP timers and a counter-based level sequencer.

## Overview
Boxes are routed in turn to levels 0, 1 and 2 using two lifts.

## Tools
TIA Portal V20, S7-1200 (CPU 1214C), PLCSIM, Factory I/O

## Program structure
Edge detection, start/stop, conveyors, lifts, level sequencer

## Code
[Ladder logic (PDF)](code/ladder.pdf)

## Demo
![Conveyor system animation](Demo.gif)

## Credits
Based on a [YouTube](https://www.youtube.com/watch?v=oLxdowtdMNg&list=PLoNuzZ8YcNpoRk85kNIm4ghsrAEEGML6I&index=24) tutorial:
and [FactoryIO](https://docs.factoryio.com/tutorials/siemens/setting-up-s7-plcsim-v20/#connecting-factory-io-to-s7-plcsim)
