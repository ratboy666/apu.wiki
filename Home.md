Welcome to the apu wiki!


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

