# Lora-puck
lora puck made with hackclubs blueprint guide.

#  everything i learnt
i was able to learn abt routing, and alot of other theory as mentioned in my journal. theory such as balanced and unbalanced circuits, how capacitors work, how radio communication works which is super kwel.

# zine 
<img width="584" height="720" alt="image" src="https://github.com/user-attachments/assets/31314452-4a75-44da-a614-17704a7ca67d" />

# the schematic
<img width="791" height="538" alt="image" src="https://github.com/user-attachments/assets/41b02685-341e-46f9-9e1c-d957df00e00c" />



# pcb

<img width="953" height="699" alt="image" src="https://github.com/user-attachments/assets/c8642185-b7ef-4904-9401-5fd0d9263fe8" />


# 3d view
<img width="717" height="590" alt="image" src="https://github.com/user-attachments/assets/759a18f3-d21d-473c-9f39-e6296386e4fd" />


## Bill of Materials (BOM)
| Ref | Qty | Value / Part | Package / Footprint | Supplier (Pakistan) | Est. Cost (PKR) | Est. Cost (USD) |
| :--- | :---: | :--- | :--- | :--- | :--- | :---: |
| AE1 | 1 | Antenna (1-Pin Header) | `PinSocket_1x01_P2.54mm_Vertical` | Digilog.pk / Electrobes.com | Rs. 30 (1x40 strip) | $0.11 |
| C1 | 1 | 47nF MLCC | `0402 (1005 Metric)` | Daraz.pk / Ewall.com.pk | Rs. 50 (pack) | $0.18 |
| C2 | 1 | 47pF MLCC | `0402 (1005 Metric)` | Daraz.pk / Ewall.com.pk | Rs. 50 (pack) | $0.18 |
| C3, C4 | 2 | 10uF MLCC | `0402 (1005 Metric)` | EVE-eVision (`evselectro.com`) / Daraz.pk | Rs. 65 (pack) | $0.23 |
| C5 | 1 | 1nF MLCC | `0402 (1005 Metric)` | Daraz.pk / Ewall.com.pk | Rs. 50 (pack) | $0.18 |
| C6 | 1 | 36pF MLCC | `0402 (1005 Metric)` | Daraz.pk / Ewall.com.pk | Rs. 50 (pack) | $0.18 |
| C7, C8 | 2 | 3.3pF MLCC | `0402 (1005 Metric)` | Daraz.pk / Ewall.com.pk | Rs. 50 (pack) | $0.18 |
| C9, C13, C14* | 12 | 100nF (0.1uF) MLCC | `0402 (1005 Metric)` | Daraz.pk / Ewall.com.pk | Rs. 50 (pack) | $0.18 |
| C10 | 1 | 470nF MLCC | `0402 (1005 Metric)` | Daraz.pk / Robochacha.pk | Rs. 50 (pack) | $0.18 |
| C11, C12 | 2 | 15pF MLCC | `0402 (1005 Metric)` | Daraz.pk / Ewall.com.pk | Rs. 50 (pack) | $0.18 |
| C16, C18 | 2 | 1uF MLCC | `0402 (1005 Metric)` | Daraz.pk / Robochacha.pk | Rs. 50 (pack) | $0.18 |
| FB1 | 1 | Ferrite Bead (Small) | `0402 (1005 Metric)` | Ewall.com.pk / Daraz.pk | Rs. 40 (pack) | $0.14 |
| FL1 | 1 | 0900FM15K0039 (RF Filter) | `RF_Converter` (see KiCad) | LCSC / AliExpress (imported) | Rs. 150 | $0.54 |
| J1 | 1 | USB-C Receptacle (16P) | `USB_C_Receptacle_USB2.0_16P` | Digilog.pk / Daraz.pk | Rs. 80 | $0.29 |
| L1 | 1 | 47nH Inductor | `0402 (1005 Metric)` | Ewall.com.pk / Daraz.pk | Rs. 40 (pack) | $0.14 |
| L2 | 1 | 9.1nH Inductor | `0402 (1005 Metric)` | Ewall.com.pk / Daraz.pk | Rs. 40 (pack) | $0.14 |
| L3 | 1 | 15uH Inductor | `0402 (1005 Metric)` | Ewall.com.pk / Daraz.pk | Rs. 40 (pack) | $0.14 |
| R1, R8 | 2 | 5.1K Resistor | `0402 (1005 Metric)` | Ewall.com.pk / Robochacha.pk | Rs. 30 (pack) | $0.11 |
| R2 | 1 | 100Ω Resistor | `0402 (1005 Metric)` | Ewall.com.pk / Robochacha.pk | Rs. 30 (pack) | $0.11 |
| R3, R7 | 2 | 1K Resistor | `0402 (1005 Metric)` | Ewall.com.pk / Robochacha.pk | Rs. 30 (pack) | $0.11 |
| R4 | 1 | R (placeholder — check value) | `0402 (1005 Metric)` | Ewall.com.pk / Robochacha.pk | Rs. 30 (pack) | $0.11 |
| R5, R6 | 2 | 27.4Ω Resistor | `0402 (1005 Metric)` | Ewall.com.pk / Robochacha.pk | Rs. 30 (pack) | $0.11 |
| SW1 | 1 | RESET (Tactile Switch) | `SW_Tactile_SPST_NO_CK_PTS636` | EVE-eVision / Daraz.pk | Rs. 15 | $0.05 |
| SW2 | 1 | BOOTSEL (Tactile Switch) | `SW_Tactile_SPST_NO_CK_PTS636` | EVE-eVision / Daraz.pk | Rs. 15 | $0.05 |
| U1 | 1 | PE4259 (RF Switch) | `Package_TO_SOT_SMD` (SC-70) | LCSC / AliExpress (imported) | Rs. 200 | $0.72 |
| U2 | 1 | AP2112K-3.3 (3.3V LDO) | `SOT-23-5` | MegaEshop.pk / Daraz.pk | Rs. 40 | $0.14 |
| U3 | 1 | SX1262IMLTRT (LoRa IC) | `QFN-24_4x4mm` | LCSC / AliExpress (imported) | Rs. 600 | $2.17 |
| U4 | 1 | W25Q128JVS (16MB Flash) | `SOIC-8_5.3x5.3mm_P1.27mm` | MegaEshop.pk / Daraz.pk | Rs. 250 | $0.90 |
| U6 | 1 | RP2040 Microcontroller | `QFN-56_7x7mm_P0.4mm` | Daraz.pk (or LCSC / AliExpress) | Rs. 450 | $1.63 |
| Y1 | 1 | 32 MHz Crystal | `SMD_3225-4Pin_3.2x2.5mm` | ElectronicStore.pk / Orwintech.com | Rs. 60 | $0.22 |
| Y2 | 1 | 12 MHz Crystal | `SMD_3225-4Pin_3.2x2.5mm` | ElectronicStore.pk / Orwintech.com | Rs. 60 | $0.22 |
| **TOTAL** | **49** | | | | **Rs. 2,775** | **$10.02** |



# the struggles
routing and part arrangment albeit still happy i got done with this quicker than it took me to make the devboard
