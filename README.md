A custom GPS L1 receiver. The RF front end accepts a typical, passive GPS L1 antenna, mixes it with I/Q components to capture amplitude and phase of the BPSK signal, samples both components using 2-bit ADCs, and outputs the data (along with SPI for chip-configuration) over PMOD.

Codes are correlated and processed using a Zynq 7010 via a Zybo Z7 board from Digilent.
