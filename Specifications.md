# Bits

The Sitepo-8 is 8bit. It uses a 12bit system to access memory locations, giving access to 4096 memory indexes.

# Registers

The system has 5 registers.

## "ALU"

Registers a, b, and c are used by the "ALU" for arithmetic and bitwise operations.

# Input

Register i is used for input. The system can receive eight input signals, comparable to an NES controller. These 8 signals are all 1bit, and combine into the i register.

### Inputs

Inputs will be referred to as: up, down, left, right, one, two, three, and start.

They occupy the i register in that order, with up being the least significant.

### Controls

The "dpad" uses WASD or arrow keys.

one, two, and three are mapped to either c, x, and z or j, k, and l respectively.

start is mapped to either space or enter/return.

## Line counting

The l register is used for determining which line to execute.

# Screen

The system's screen is 96x96 pixels, with 1bit per pixel.