# CH572 Standard Library - English Translation

This repository contains translated versions of the CH572 Standard Peripheral Drivers and library files with the Chinese comments converted to English for English-speaking developers.

## Purpose

The CH572 microcontroller documentation and library files originally contain Chinese comments. This repository aims to:
1. Provide English translations of all comments in the standard library files
2. Maintain a clean, version-controlled collection of these translated files
3. Serve as a drop-in replacement for the original Chinese-commented library files

## Directory Structure

- `StdPeriphDriver/` - Contains standard peripheral driver source files
  - `inc/` - Header files for standard peripheral drivers
- Additional directories will be added as translation progresses

## Translation Status

- [X] StdPeriphDriver
  - [X] CH57x_clk.c
  - [X] CH57x_cmp.c
  - [X] CH57x_flash.c
  - [X] CH57x_gpio.c
  - [X] CH57x_i2c.c
  - [X] CH57x_keyscan.c
  - [X] CH57x_pwm.c
  - [X] CH57x_pwr.c
  - [X] CH57x_spi.c
  - [X] CH57x_sys.c
  - [X] CH57x_timer.c
  - [X] CH57x_uart.c
  - [X] CH57x_usbdev.c
  - [X] CH57x_usbhostBase.c
  - [X] CH57x_usbhostClass.c

- [X] StdPeriphDriver Headers
  - [X] CH572SFR.h
  - [X] CH57x_clk.h
  - [X] CH57x_cmp.h
  - [X] CH57x_common.h
  - [X] CH57x_flash.h
  - [X] CH57x_gpio.h
  - [X] CH57x_i2c.h
  - [X] CH57x_keyscan.h
  - [X] CH57x_pwm.h
  - [X] CH57x_pwr.h
  - [X] CH57x_spi.h
  - [X] CH57x_sys.h
  - [X] CH57x_timer.h
  - [X] CH57x_uart.h
  - [X] CH57x_usbdev.h
  - [X] CH57x_usbhost.h
  - [x] ISP572.h

## Usage

You can use the translated files in two ways.
1. Replace the corresponding original files in your projects.
2. Copy them to your MounRiver Studio template directory to use them by default in new projects.

## Original Source

These files are based on the original CH572 library code provided by WCH (Nanjing Qinheng Microelectronics Co., Ltd.).

## Testing

Claude translated the Chinese comments into English. The translated files have had limited testing and the comments may contain errors. Verify hardware-specific details against the original WCH documentation before relying on them.

## Copyright Notice

Copyright (c) 2021 Nanjing Qinheng Microelectronics Co., Ltd.
This software (modified or not) and binary are used for the CH572D microcontroller manufactured by Nanjing Qinheng Microelectronics.
