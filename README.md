# Circrzuit

A circuit simulator that runs in your web browser. Build a circuit, run it, and see what happens. 


## What you can do

- **Build circuits** with switches, buttons, batteries, resistors, diodes, LEDs, buzzers, motors, relays, transistors, displays and many sensors
- **Add boards** such as Arduino Uno, ESP32 and Raspberry Pi, then **upload code** (Arduino-style or Python) and watch it control your circuit
- **See live results**: wires and pins change colour (red = 1, blue = 0, grey = floating, orange = conflict)
- **Get helpful warnings** in the Problems panel: shorts, floating pins, and missing resistors (for example, an LED with no resistor will "burn out")
- **Switch views** with the tabs:
  - Circuit Diagram
  - Truth Table
  - List of Materials
  - Schematic
- **Switch looks** between a real-parts view and a standard schematic-symbol view
- **Export** the schematic as PDF, Word, PNG or JPEG, or print it
- **View the netlist** to see every connection

## Notes

- This is a simulator. A real part would stay damaged after a fault, but Circrzuit lets it recover so you can keep testing.
- Some code features are not supported yet (for example `input()` and `attachInterrupt()`).
- Your look settings are saved in your own browser only.

## Built with

Plain HTML, CSS and JavaScript. No libraries and no build step.

## Author

Lourenz G. Orbita ([@RnzOrbt](https://github.com/RnzOrbt))



