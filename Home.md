Welcome to the Zynq Android 4.1 wiki!

This wiki documents Android 4.1 for the Xilinx Zynq SoC

See [ZynqAndroid4.1](wiki/ZynqAndroid4.1) for instructions on building Android 4.1 from source for the zedboard

1. edit fpga clock fclk2 to 167mhz in guy
1. chmod a+rw /dev/fpga0 
     clock device in /sys???
     /sys/devices/amba.0/e0004000.i2c/i2c-0/i2c-1/1-005d/frequency

1. restart surfaceflinger