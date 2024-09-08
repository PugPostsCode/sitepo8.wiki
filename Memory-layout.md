The Sitepo-8 has no fanciful memory usage like a character rom or sprite table.

The Sitepo-8 is capable of accessing 4096 ($fff) memory locations.

Memory is divided into two sections:
* Screen
* Everything else (free)

# Screen memory

is from $000 to $47F (0 to 1151). The Sitepo-8's screen is 1bit, so every byte defines a row of eight pixels.

# Free memory

is from $480 to $fff (1152 to 4096). This is used to store the program's instructions, and can be used as a kind of RAM. Programs are able to override their own code, as instructions live as entries in free memory.