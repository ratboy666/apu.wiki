Welcome to the apu wiki!

***** DOUBLE PRECISION Support:

The REDDING library supports double precision. Since double precision is the SAME as
REAL in F80, but just has 4 more mantissa bytes, the following strategy may work:

Do a single precision 32 bit REAL multiply with the chip. Save exponent and, if
overflow/underflow, we are done... That gives us 24 bits of mantissa. Shift the
mantissas and multiply again, to get more mantissa bits. Since we have 32 bit
multiply - easy enough to get 24 more bits in one more multiply (48 bits mantissa
-- 7 bytes, least significant byte not used) or 32x32->64 bit multiply for full
double precision.


***** BRUN Support:

bascom support can be done -- if /o is used, apu can be linked.

However, if brun.com is used, the support needs to be patched into brun.com

Link a bascom program, and look at the symbol table. The addresses of, say, $AD
is where a three-byte jmp to the actual routine will be inserted.

apu should be assembled and linked to 3D80. From there until 3FFF is available.
bascom programs begin at 4000h (from bcload). This gives 640 bytes to patch
in AM9511A support (0280h). This is enough for INTEGER*2 and REAL.

Patching BRUN.COM this way just accelerates programs that are already written.

A question is... what do calls to $ERR do in BASCOM/BASRUN? Build a test case
and find out... I have never done it... but I imagine you could link BASIC-80
calling FORTRAN-80. See if COMMON actually works... (between the languages).

APU is 848 bytes long... a bit too big to patch into BRUN .. but there will be
"holes" in BRUN, so it may actually all fit!


