Welcome to the clockwise-pac-man-modified-date wiki!

I used an ESP32 from AZ-Delivery, for this one to get working I needed to modify pinout in file:

.pio\libdeps\esp32dev\ESP32 HUB75 LED MATRIX PANEL DMA Display\src\platforms\esp32\esp32-default-pins.hpp

#pragma once

`#define R1_PIN_DEFAULT  25`
`#define G1_PIN_DEFAULT  26`
`#define B1_PIN_DEFAULT  27`
`#define R2_PIN_DEFAULT  14`
`#define G2_PIN_DEFAULT  12`
`#define B2_PIN_DEFAULT  13`

`#define A_PIN_DEFAULT   23`
`#define B_PIN_DEFAULT   19`
`#define C_PIN_DEFAULT   5`
`#define D_PIN_DEFAULT   17`
`#define E_PIN_DEFAULT   19 // IMPORTANT: Change to a valid pin if using a 64x64px panel.`
            
`#define LAT_PIN_DEFAULT 4`
`#define OE_PIN_DEFAULT  15`
`#define CLK_PIN_DEFAULT 16`