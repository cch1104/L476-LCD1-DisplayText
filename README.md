# STM32 1602 LCD Driver (4-Bit Mode)

## Overview

This project uses an STM32 microcontroller to control a 1602 LCD display in **4-bit mode** using GPIO pins and HAL library functions.

## Features

* Initialize LCD in 4-bit mode
* Send commands to LCD
* Send character data
* Print strings
* Move cursor position
* Clear display

## Hardware Connections

| LCD Pin | STM32 Pin                |
| ------- | ------------------------ |
| RS      | PA6                      |
| EN      | PA7                      |
| D4      | PA8                      |
| D5      | PA9                      |
| D6      | PA10                     |
| D7      | PA11                     |
| VSS     | GND                      |
| VDD     | 5V / 3.3V                |
| VO      | Potentiometer (contrast) |
| LED+    | Power (backlight)        |
| LED-    | GND                      |

## Source File

* `lcd.c`

## Main Functions

### `lcd_Init()`

Initializes the LCD.

### `lcd_Clear()`

Clears the screen.

### `lcd_Puts(const char *s)`

Displays a string.

### `lcd_Putch(char c)`

Displays one character.

### `lcd_Goto(int col, int row)`

Moves cursor to selected column and row.

Example:

* `lcd_Goto(1,0)` → Row 1, Column 1
* `lcd_Goto(5,1)` → Row 2, Column 5

## Example Usage

```c
lcd_Init();
lcd_Clear();
lcd_Goto(1,0);
lcd_Puts("Hello");
lcd_Goto(1,1);
lcd_Puts("STM32 LCD");
```

## Important Notes

* Use proper delays during initialization.
* Backlight pins must be connected or screen may appear off.
* Contrast pin (VO) usually needs a potentiometer.
* If only black boxes appear, initialization likely failed.

## Recommended Fixes

* Use `HAL_Delay(1)` instead of `HAL_Delay(0.1)`.
* Preserve GPIO lower bits when writing to `ODR`.
* Use `0x0C` for display ON without blinking cursor.

