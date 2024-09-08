This page covers the instruction set, for developing programs for the console.

The Sitepo-8 only has 16 instructions.

On this page, assume "address", "value", and "line" to be custom values. I had them in angle brackets but it was like making them italicized so yeah.

"address" and "line" are in hex, with a $ placed in front. Hex numbers must always contain three digits: e.g. $010.

"value" are in binary, with a % placed in from. Binary numbers must always contain eight digits.

# nul

does nothing.

# set address value

sets the value of memory location address to value.

# mov address1 address2

moves the value of memory location address1 to address2.

# cop address1 address2

copies the value of memory location address1 to address2. like mov, but doesn't reset address1 to zero.

# ain address

sets the a register to the value in address.

# ita

sets the a register to the value in the i register.

# bin address

sets the b register to the value in address.

# cot address

sets address to the value in the c register.

# add

adds the a and b registers into the c register.

# sub

subtracts the a and b registers into the c register.

# orr

ors the a and b registers into the c register.

# and

ands the a and b registers into the c register.

# not

nots the a register into the c register.

# jmp line

jumps to line, unconditionally.

# jiz line

jumps to line, if the c register is zero.

# jnz line

jumps to line, if the c register is not zero.

# >address

defines where in memory the following instructions are stored. by default at the beginning of a program is set to $480.

# Ending a program

to end a program, simply jmp to $fff. if the program reaches $fff on its own, it will also end.