# Creating boot.bin using Xilinx bootgen

bootimage.bif:

    {
    	[bootloader]imagesdir/zynq_fsbl.elf
    	imagesdir/system.bit
    	imagesdir/u-boot.elf
    }


Run bootgen to create boot.bin:

    bootgen -image bootimage.bif -o i boot.bin