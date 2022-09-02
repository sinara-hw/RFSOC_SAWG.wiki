The RFSOC_SAWG is a general-purpose Smart AWG based on XIlinx RFSOC
###  THIS IS _INITIAL_ SPECIFICATION
The baseboard is essentially an AFE and defines the use cases and properties of the board. It's based on Trenz [RFSOC module](https://shop.trenz-electronic.de/en/TE0835-02-MXE21-A-RFSoC-Module-with-Xilinx-Zynq-UltraScale-RFSoC-ZU25DR-1-4-GB-DDR4-6.5-x-9-cm?c=571)
Depending on the gateware/firmware/AFE configuration the module can serve as a SAWG, RF generator, digitizer, low latency SERVO, SC/ion trap controller, etc.

Features:
- RFSOC ZU27DR / ZU47DR
- support for EEM and DIOT connectors (assembly variant)
- SMPM ADC and DAC connectors; DAC connectors exposed to panel
- SMPM ADC and DAC clock inputs
- firefly on-board connector with optional front panel fiber MTP connector (100Gbit) or QSFP connector
- dual SFP cage accessible from the front panel
- SD card connector (accessible inside)
- Ethernet connector for debugging (accessible inside)
- USB JTAG/console
- JTAG over DIOT backplane support
- External reference clock input from DIOT backplane and front panel
- DIOT power sequencing



One possible HW configuration - just baluns and connectors
![](https://user-images.githubusercontent.com/4325054/181061849-bf14cb5f-ddc1-4078-9979-bb544de8dfee.png)

Another possible configuration with AFE/connectors copied from Phaser project
![](https://user-images.githubusercontent.com/4325054/144922291-439894c8-c6c5-4e1d-9f7b-5d1cb88af949.png)

