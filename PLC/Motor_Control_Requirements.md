# Motor Control Requirements

## Project
Water Treatment Automation

## Motor Description
The motor is used to drive a water transfer pump.

## Control Requirements

1. Start the motor using a start pushbutton.
2. Stop the motor using a stop pushbutton.
3. Stop the motor during overload conditions.
4. Check process permissives before starting.
5. Provide motor running status.
6. Provide motor fault indication.
7. Allow fault reset after the fault condition is cleared.

## PLC Programming

- Programming Language: Siemens SCL
- Controller: Siemens S7-1200
- Development Software: TIA Portal

## Testing Requirements

- Start command test
- Stop command test
- Overload trip test
- Permissive interlock test
- Fault reset test