Welcome to the LC-SCSI wiki! This wiki will be used to document my planning for this project.

# Pin Assignment
The following is the current planned pin mapping. None of this is tested. 

The aim is to use pins which are 5V tolerant.

Morpho Pin refers to the header of the NUCLEO board. 

## SCSI Pins

| Signal       | SCSI Pin | DB 25 Pin | Micro Pin | Morpho Pin |
|--------------|----------|-----------|-----------|------------|
| DB0          | 2        | 8         | PB0       | CN7  38    |
| DB1          | 4        | 21        | PB1       | CN10 24    |
| DB2          | 6        | 22        | PB2       | CN10 22    |
| DB3          | 8        | 10        | PB3       | CN10 31    |
| DB4          | 10       | 23        | PB4       | CN10 27    |
| DB5          | 12       | 11        | PB5       | CN10 29    |
| DB6          | 14       | 12        | PB6       | CN10 17    |
| DB7          | 16       | 13        | PB7       | CN7  21    |
| DBP (PARITY) | 18       | 20        | PB8       | CN10  3    |
| ATN          | 32       | 17        | PC5       | CN10  6    |
| BSY          | 36       | 6         | PC1       | CN7  36    |
| ACK          | 38       | 5         | PC7       | CN10 19    |
| RST          | 40       | 4         | PA0       | CN7  28    |
| MSG          | 42       | 2         | PC0       | CN7  38    |
| SEL          | 44       | 19        | PC6       | CN10  4    |
| C/D          | 46       | 15        | PC4       | CN10 34    |
| REQ          | 48       | 1         | PC2       | CN8  35    |
| I/O          | 50       | 3         | PC3       | CN8  37    |

## SD Card
Aiming to use 4-bit transfers for performance.

| Signal       | Micro Pin | Morpho Pin |
|--------------|-----------|------------|
| SDIO_CMD     | PD2       | CN7  4     |
| SDIO_CK      | PC12      | CN7  3     |
| SDIO_D0      | PC8       | CN10 2     |
| SDIO_D1      | PC9       | CN10 5     |
| SDIO_D2      | PC10      | CN7  1     |
| SDIO_D3      | PC11      | CN7  2     |

![Nucleo-F401RE Pinout](https://raw.githubusercontent.com/wiki/pgodwin/LC-SCSI/images/nucleo-f401re.PNG)

![STM32F401 Pin Assignments](https://raw.githubusercontent.com/wiki/pgodwin/LC-SCSI/images/stm32f401%20pin%20assignment%20v1.PNG)

## SCSI PHY Pin Definitions

 * **DB7-0, DBP**: *SCSI Data and SCSI Data Parity* -- 48mA, open drain, active-low

 * **ATN/**: *SCSI Attention* - 48mA, open drain. 

   The initiator asserts this signal to indicate to the target that a message out phase is desired. 
   The signal can be directly connected to the single-ended **SCSI ATN** line.

 * **REQ/**: *SCSI Data Transfer Request* - 48 mA, open drain, active-low. 

   This signal is asserted by the target requesting a data transfer. When this signal is active, 
   the **MSG/**, **C/D** and **I/O** phase lines are valid. This signal can be directly connected to the 
   single-ended SCSI REQ line.
 
 * **ACK/**: *SCSI Acknowledge* - 48 mA, open drain, active-low.

   This signal is asserted by the initiator in response to the **REQ/** signal to acknowledge a data transfer. 
   It can be directly connected to a single ended SCSI **ACK** line.
 
 * **MSG/**: *SCSI Message Phase Signal* - 48 mA, open drain.

   The target asserts this signal with the **I/O** and **C/D** signals to determine the information transfer phase. 
   This signal can be directly connected to the single-ended SCSI **MSG** line.

 * **I/O**: *SCSI Input-Output Phase* - 48 mA, open drain.

   This signal is asserted with the **MSG/** and **C/D** signals by the target to determine the information transfer 
   phase. Input (asserted) and output (de-asserted) transfers are always made with respect to the initiator. 
   This signal can be directly connected to the single-ended SCSI **I/O** line. 

 * **C/D**: *SCSI Control-Data-Phase* - 48 mA, open drain. 

   This signal is asserted with the **MSG/** and **I/O** signals by the target to determine the information transfer 
   phase. This signal can be directly connected to the single-ended SCSI **C/D** line. 

 * **BSY/**: *SCSI Busy* - 48 mA open drain, active-low.

   This signal is asserted when the SCSI bus is busy. When a device wants to arbitrate to use the SCSI bus, 
   it is driven active. Once the arbitration and selection phases are complete, the target drives this signal 
   active. This signal can be connected directly to the single-ended SCSI **BSY/** line.

 * **RST/**: *SCSI Reset* - 48 mA open drain, active low. 

   This signal is asserted to perform a SCSI bus reset. It can be directly connected to the single-ended 
   SCSI **RST** line. 

 * **SEL/**: *SCSI Select* - 48 mA open drain, active-low.

   This signal is asserted to select or re-select another SCSI device. This signal can be directly connected 
   to the single-ended **SEL** line.

# Outputs
The STM32 has a maximum sink current of 25 mA. I can't find a definitive answer for sink current, but it appears the max by design should be 48 mA. That would be for 8 device bus. As such, it may require external transceivers/bus drivers. However, I note RaSCSI will work as a single device on the Raspberry Pi, with a 16 mA sink capacity. 

The SN74LS641-1 is an obvious choice, but they're expensive and not fitting with the goal of a cheap device. I think if it's on a short bus it should be okay - otherwise look at cheaper bus drivers.

SN74lvt125 is used by SD2SCSI and might be a good option. These are available from [$0.31](https://lcsc.com/search?q=74lvt125) so fit with the price target.

ON Semicon/ON 74LVT245MTCX looks to be best. [$0.37c](https://lcsc.com/product-detail/74-Series_ON-Semicon_74LVT245MTCX_ON-Semicon-ON-74LVT245MTCX_C184166.html)

| Logic State | True/False |    Voltage    | TTL equivalent |
|:-----------:|:----------:|:-------------:|:--------------:|
|  Assertion  |    True    |  0.0 to 0.4 V |       low      |
|   Negation  |    False   | 2.5 to 5.25 V |      high      |

# Potential BOM
| Name             | Part #               | URL    | Qty | Price   | Total     |
|------------------|----------------------|--------|-----|---------|-----------|
| PCB              | TBA                  | -      | 1   | $2.00   | $2.00     |
| DB 25 Connector  | DS1037-25MNAKT74-0CC | [LCSC](https://lcsc.com/product-detail/D-Sub-Connectors_D-SUB-25pin-Male-head90degree-Black-feet-away2-77mm-Tin-plating-With-hex-screws_C75751.html) | 1   | $0.36   | $0.36     |
| Micro-controller | STM32F401RCT6        | [LCSC](https://lcsc.com/product-detail/ST-Microelectronics_STMicroelectronics_STM32F401RCT6_STMicroelectronics-STM32F401RCT6_C74524.html) | 1   | $1.89   | $1.89     |
| 74LVT125         | 74LVT125DB,118       | [LCSC](https://lcsc.com/product-detail/74-Series_NXP_74LVT125D_74LVT125D_C6107.html) | 4   | $0.2926 | $1.17     |
| SD Card Reader   | SD-002               | [LCSC](https://lcsc.com/product-detail/Connector-Card-Sockets_SOFNG-SD-002_C116683.html)  | 1   | $0.140   | $0.1404     |
| **Termination**  |
| Resistor Network | A09-103JP            | [LCSC] | 3   | $0.0842 | $0.2526 |
| 40p round header | C9811 (technically using 27/40poles)  | [LCSC] | 1   | $0.2385 | $0.2385 |
| **Jelly beans**  |
| Reset Button     | C59982               | [LCSC] | 1   | $0.0171 | $0.0171 |
| 3.3v Regulator      | KIA1117-3.3        | [LCSC] | 1   | $0.0609 | $0.0609 |
| Micro USB Connector | C40954             | [LCSC] | 1   | $0.0822 | $0.0822 |
| 100nf 16v Cap       | CC0402ZRY5V7BB104P | [LCSC] | 6   | $0.0015 | $0.009  |
| 4.7uF 6.3V          | CL10A475KQ8NNNL    | [LCSC] | 1   | $0.0058 | $0.0058 |
|                  |                      |        |     |   Total    | **$6.23** |