# task-1.3
digitalWrite() takes about 50 clock cycles to do its thing. It checks the pin number, finds the right register, sets the bit — all of that. That’s why it’s slower. If you use direct register access, it’s way faster. Just two clock cycles, since you skip the checks and go straight to setting the bit.

 you want your code to run fast and use less memory, go with the register method. Still, the regular Arduino functions are just easier to work with, and your code ends up much simpler.

Here’s how they stack up:

Memory: Arduino uses 924 bytes. The register method only needs 644.

Speed: Arduino takes about 50 cycles. The register method? Just 2 cycles.

Simplicity: Arduino is straightforward. The register method takes more effort.
