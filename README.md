# KeyboardANSI104

## Why did I make this?
Previously, I had made a keyboard, but without the numpad and a lot of macrokeys, which made my life much easier. This time I wanted to make one with the numberpad section, which expands the number of columns adn thus requires me to use a much different approach because I will need a lot more GPIO pins. So I thought of taking the RP2040 bare chip, but there would be too many connections to bother with, and the STM32 Blackpill does not have a footprint in KiCad, which made me choose the RP2040 Stamp, which already has the bare necessities and will take little time to connect.

## Pictures
<img width="1307" height="565" alt="Screenshot 2026-06-30 105240" src="https://github.com/user-attachments/assets/d0defd66-3610-464c-b146-b1d55c5c3270" />
<img width="827" height="760" alt="Screenshot 2026-06-30 105232" src="https://github.com/user-attachments/assets/36fb7870-cdf0-461c-b4b6-e0b6098dc771" />
<img width="901" height="492" alt="Screenshot 2026-06-30 105228" src="https://github.com/user-attachments/assets/db9dcdc5-dda2-43e8-a769-a20b141eb969" />
<img width="1142" height="420" alt="image" src="https://github.com/user-attachments/assets/3b1fcfd6-01bc-4cb9-bfa5-dec00e0c03f2" />
<img width="1920" height="1080" alt="ansi1041" src="https://github.com/user-attachments/assets/e911acdb-0951-4f1c-8a3e-d7134297a0bd" />
<img width="1920" height="1080" alt="MAIN" src="https://github.com/user-attachments/assets/bfb1e7fb-9ca8-4f3d-b0a9-1d97281cd408" />
<img width="1920" height="1080" alt="ansi1042" src="https://github.com/user-attachments/assets/92bbe9ef-4cd6-48f3-b6b4-dc5189999074" />

## Zine
<img width="1304" height="1999" alt="zine (1)" src="https://github.com/user-attachments/assets/14c8b1c5-9b9a-4ed3-aa91-b83f37f65973" />

## Assembly Instructions -
Use a precise iron to solder the connections. 
Flash the RP2040. Hold the BOOT button (or short the BOOT pin to ground), plug the board into your computer via USB, and release the button. Drag and drop the firmware file.
The PCB is sandwiched between the top and the bottom layer of the case.
Place the switches and the keycaps, and then place the case.
Head the M3 heatset into the case.
Place the necessary screws.

## BOM
| Designator | Footprint | Qty | Value | LCSC Part # | Supplier | Link | Notes |
|---|---|---|---|---|---|---|---|
| C13, C14 | 0603 | 2 | 10uF | C19702 | LCSC | [C19702](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_Samsung-Electro-Mechanics-CL10A106KP8NNNC_C19702.html) |  |
| C2 | 0402 | 1 | 100nF | C1525 | LCSC | [C1525](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_Samsung-Electro-Mechanics-CL05B104KO5NNNC_C1525.html) | Standard Decoupling Caps |
| D1, D10, D100, D101, D102, D103, D104, D11, D12, D13, D14, D15, D16, D17, D18, D19, D2, D20, D21, D22, D23, D24, D25, D26, D27, D28, D29, D3, D30, D31, D32, D33, D34, D35, D36, D37, D38, D39, D4, D40, D41, D42, D43, D44, D45, D46, D47, D48, D49, D5, D50, D51, D52, D53, D54, D55, D56, D57, D58, D59, D6, D60, D61, D62, D63, D64, D65, D66, D67, D68, D69, D7, D70, D71, D72, D73, D74, D75, D76, D77, D78, D79, D8, D80, D81, D82, D83, D84, D85, D86, D87, D88, D89, D9, D90, D91, D92, D93, D94, D95, D96, D97, D98, D99 | D_SOD-123 | 104 | 1N4148W | C81598 | LCSC | [C81598](https://www.lcsc.com/product-detail/Switching-Diode_ST-Semtech-1N4148W_C81598.html) | Order 110+ to cover hand-solder losses |
| J1 | USB_C_Receptacle_HRO_TYPE-C-31-M-12 | 1 | USB_C_Receptacle_USB2.0_14P | C165948 | LCSC | [C165948](https://www.lcsc.com/product-detail/C165948.html) |  |
| R1, R2 | 0402 | 2 | 5.1K | C25905 | LCSC | [C25905](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_Uniroyal-Elec-0402WGF5101TCE_C25905.html) |  |
| R3 | 0402 | 1 | 10k | C25086 | LCSC | [C25086](https://www.lcsc.com/product-detail/C25086.html) |  |
| R9 | 0603 | 1 | 100R | C22775 | LCSC | [C22775](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_Uniroyal-Elec-0603WAF1000T5E_C22775.html) |  |
| S1, S10, S100, S101, S102, S104, S11, S12, S13, S14, S15, S16, S17, S18, S19, S2, S20, S21, S22, S23, S24, S25, S26, S27, S28, S29, S3, S31, S32, S33, S34, S35, S36, S37, S39, S4, S40, S41, S42, S43, S44, S45, S46, S47, S48, S49, S5, S50, S52, S53, S54, S55, S56, S57, S6, S60, S61, S62, S63, S64, S65, S66, S67, S68, S69, S7, S70, S72, S73, S74, S76, S77, S78, S79, S8, S80, S81, S82, S83, S84, S85, S87, S88, S89, S9, S90 | SW_Cherry_MX_1.00u_PCB | 86 | ~ | -- | Cosmic Byte (IN) | [link](https://www.thecosmicbyte.com/product/cherry-mx-mechancial-5-pin-switches-compatible-with-hot-swappable-keyboards-pack-of-10/?attribute_pa_switch-type=mx-silent-red) | MX Silent Red, sold in 10-packs |
| S103 | SW_Cherry_MX_2.00u_PCB | 1 | INS | -- | Cosmic Byte (IN) | [link](https://www.thecosmicbyte.com/product/cherry-mx-mechancial-5-pin-switches-compatible-with-hot-swappable-keyboards-pack-of-10/?attribute_pa_switch-type=mx-silent-red) | MX Silent Red, sold in 10-packs |
| S30 | SW_Cherry_MX_2.00u_PCB | 1 | BACKSPACE | -- | Cosmic Byte (IN) | [link](https://www.thecosmicbyte.com/product/cherry-mx-mechancial-5-pin-switches-compatible-with-hot-swappable-keyboards-pack-of-10/?attribute_pa_switch-type=mx-silent-red) | MX Silent Red, sold in 10-packs |
| S38 | SW_Cherry_MX_1.50u_PCB | 1 | TAB | -- | Cosmic Byte (IN) | [link](https://www.thecosmicbyte.com/product/cherry-mx-mechancial-5-pin-switches-compatible-with-hot-swappable-keyboards-pack-of-10/?attribute_pa_switch-type=mx-silent-red) | MX Silent Red, sold in 10-packs |
| S51 | SW_Cherry_MX_1.50u_PCB | 1 | \ | -- | Cosmic Byte (IN) | [link](https://www.thecosmicbyte.com/product/cherry-mx-mechancial-5-pin-switches-compatible-with-hot-swappable-keyboards-pack-of-10/?attribute_pa_switch-type=mx-silent-red) | MX Silent Red, sold in 10-packs |
| S58 | SW_Cherry_MX_2.00u_Vertical_PCB | 1 | + | -- | Cosmic Byte (IN) | [link](https://www.thecosmicbyte.com/product/cherry-mx-mechancial-5-pin-switches-compatible-with-hot-swappable-keyboards-pack-of-10/?attribute_pa_switch-type=mx-silent-red) | MX Silent Red, sold in 10-packs |
| S59 | SW_Cherry_MX_1.75u_PCB | 1 | CAPS LOCK | -- | Cosmic Byte (IN) | [link](https://www.thecosmicbyte.com/product/cherry-mx-mechancial-5-pin-switches-compatible-with-hot-swappable-keyboards-pack-of-10/?attribute_pa_switch-type=mx-silent-red) | MX Silent Red, sold in 10-packs |
| S71 | SW_Cherry_MX_2.25u_PCB | 1 | ENTER | -- | Cosmic Byte (IN) | [link](https://www.thecosmicbyte.com/product/cherry-mx-mechancial-5-pin-switches-compatible-with-hot-swappable-keyboards-pack-of-10/?attribute_pa_switch-type=mx-silent-red) | MX Silent Red, sold in 10-packs |
| S75 | SW_Cherry_MX_2.25u_PCB | 1 | SHIFT | -- | Cosmic Byte (IN) | [link](https://www.thecosmicbyte.com/product/cherry-mx-mechancial-5-pin-switches-compatible-with-hot-swappable-keyboards-pack-of-10/?attribute_pa_switch-type=mx-silent-red) | MX Silent Red, sold in 10-packs |
| S86 | SW_Cherry_MX_2.75u_PCB | 1 | SHIFT | -- | Cosmic Byte (IN) | [link](https://www.thecosmicbyte.com/product/cherry-mx-mechancial-5-pin-switches-compatible-with-hot-swappable-keyboards-pack-of-10/?attribute_pa_switch-type=mx-silent-red) | MX Silent Red, sold in 10-packs |
| S91 | SW_Cherry_MX_2.00u_Vertical_PCB | 1 | VERTENTER | -- | Cosmic Byte (IN) | [link](https://www.thecosmicbyte.com/product/cherry-mx-mechancial-5-pin-switches-compatible-with-hot-swappable-keyboards-pack-of-10/?attribute_pa_switch-type=mx-silent-red) | MX Silent Red, sold in 10-packs |
| S92, S99 | SW_Cherry_MX_1.25u_PCB | 2 | CTRL | -- | Cosmic Byte (IN) | [link](https://www.thecosmicbyte.com/product/cherry-mx-mechancial-5-pin-switches-compatible-with-hot-swappable-keyboards-pack-of-10/?attribute_pa_switch-type=mx-silent-red) | MX Silent Red, sold in 10-packs |
| S93, S97 | SW_Cherry_MX_1.25u_PCB | 2 | WIN | -- | Cosmic Byte (IN) | [link](https://www.thecosmicbyte.com/product/cherry-mx-mechancial-5-pin-switches-compatible-with-hot-swappable-keyboards-pack-of-10/?attribute_pa_switch-type=mx-silent-red) | MX Silent Red, sold in 10-packs |
| S94, S96 | SW_Cherry_MX_1.25u_PCB | 2 | ALT | -- | Cosmic Byte (IN) | [link](https://www.thecosmicbyte.com/product/cherry-mx-mechancial-5-pin-switches-compatible-with-hot-swappable-keyboards-pack-of-10/?attribute_pa_switch-type=mx-silent-red) | MX Silent Red, sold in 10-packs |
| S95 | SW_Cherry_MX_6.25u_PCB | 1 | SPACE | -- | Cosmic Byte (IN) | [link](https://www.thecosmicbyte.com/product/cherry-mx-mechancial-5-pin-switches-compatible-with-hot-swappable-keyboards-pack-of-10/?attribute_pa_switch-type=mx-silent-red) | MX Silent Red, sold in 10-packs |
| S98 | SW_Cherry_MX_1.25u_PCB | 1 | MENU | -- | Cosmic Byte (IN) | [link](https://www.thecosmicbyte.com/product/cherry-mx-mechancial-5-pin-switches-compatible-with-hot-swappable-keyboards-pack-of-10/?attribute_pa_switch-type=mx-silent-red) | MX Silent Red, sold in 10-packs |
| SW1 | SW_SPST_TS-1088-xR020 | 1 | EN | C720477 | LCSC | [C720477](https://www.lcsc.com/product-detail/Tactile-Switches_XUNPU-TS-1088-AR02016_C720477.html) |  |
| SW3 | SW_SPST_TS-1088-xR020 | 1 | BOOT | C720477 | LCSC | [C720477](https://www.lcsc.com/product-detail/Tactile-Switches_XUNPU-TS-1088-AR02016_C720477.html) |  |
| U1 | RP2040_Stamp | 1 | MCU_RP2040_Stamp | -- | Pilover (IT) | [link](https://www.pilover.com/it/negozio/rp2040-stamp/) | Main Board |
| U2 | SOT-23 | 1 | MCP1700x-330xxTT | C39051 | LCSC | [C39051](https://www.lcsc.com/product-detail/C39051.html) |  |
| Total | | | | | | | $40 | 
