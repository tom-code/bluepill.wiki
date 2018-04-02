# notes on using bluepill board with STM32F103C8



basic board info: http://wiki.stm32duino.com/index.php?title=Blue_Pill
![](http://wiki.stm32duino.com/images/1/19/STM32_Blue_Pill_top.jpg)

software to use:
### arduino IDE (1.8.5)
arduino ide can be used to develop high level code using arduino libraries. compiled result can be also uploaded to board from ide.

let arduino download board specific files: http://wiki.stm32duino.com/index.php?title=Boards_Manager_package

put this url in arduino ide: http://dan.drown.org/stm32duino/package_STM32duino_index.json
```
board: generic STM32F103C
variant: 64kflash
upload method: stlink (if you have it) or "stm32duino bootloader" if bootloader is installed
```

### openocd+gdb (debugging via st-link v2)
```
openocd -f interface/stlink-v2.cfg -f target/stm32f1x.cfg 
telnet localhost 4444
>reset halt
>flash write_image erase lis.ino.bin 0x08000000
>reset run
```

gdb - download gcc-arm-none-eabi
```
arm-none-eabi-gdb lis.ino.elf
>target remote localhost:3333
```

### opencm3 + gcc-arm-none-eabi toolchain
- download and extract gcc-arm-none-eabi
- add gcc-arm-none-eabi/bin to your $PATH
- clone https://github.com/libopencm3/libopencm3
- compile libopencm3 (just start make)
- you can start from this: https://github.com/tom-code/bluepill/tree/master/opencm3-blink

