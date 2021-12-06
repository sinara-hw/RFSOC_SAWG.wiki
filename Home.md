The RFSOC_SAWG is a general-purpose Smart AWG based on XIlinx RFSOC
###  THIS IS _INITIAL_ SPECIFICATION
The baseboard is essentially an AFE and defines the use cases and properties of the board. It's based on Trenz [RFSOC module](https://shop.trenz-electronic.de/en/TE0835-02-MXE21-A-RFSoC-Module-with-Xilinx-Zynq-UltraScale-RFSoC-ZU25DR-1-4-GB-DDR4-6.5-x-9-cm?c=571)
Depending on the gateware/firmware/AFE configuration the module can serve as a SAWG, RF generator, digitizer, low latency SERVO, SC/ion trap controller, etc.


One possible HW configuration with AFE/connectors copied from Phaser project
![](https://user-images.githubusercontent.com/4325054/144922291-439894c8-c6c5-4e1d-9f7b-5d1cb88af949.png)