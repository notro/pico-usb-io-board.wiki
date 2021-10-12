This project turns the [Raspberry Pi Pico](https://www.raspberrypi.com/products/raspberry-pi-pico/) into a USB I/O Board.

It implements the parts of the DLN protocol used in the Linux drivers that targets the [DLN-2 USB-I2C/SPI/GPIO Adapter](https://diolan.com/dln-2):

- [drivers/mfd/dln2.c](https://elixir.bootlin.com/linux/latest/source/drivers/mfd/dln2.c)
- [drivers/gpio/gpio-dln2.c](https://elixir.bootlin.com/linux/latest/source/drivers/gpio/gpio-dln2.c)
- [drivers/i2c/busses/i2c-dln2.c](https://elixir.bootlin.com/linux/latest/source/drivers/i2c/busses/i2c-dln2.c)
- [drivers/iio/adc/dln2-adc.c](https://elixir.bootlin.com/linux/latest/source/drivers/iio/adc/dln2-adc.c)
- [drivers/spi/spi-dln2.c](https://elixir.bootlin.com/linux/latest/source/drivers/spi/spi-dln2.c)

## UDEV

It's necessary to add the USB ID 1d50:6170 to the Linux driver. This can be done with the help of a UDEV rule.

/etc/udev/rules.d/40-usb-dln2.rules
```
ACTION=="add", SUBSYSTEM=="usb", \
        ATTR{idVendor}=="1d50", ATTR{idProduct}=="6170", \
        RUN+="/sbin/modprobe -b dln2"

ACTION=="add", SUBSYSTEM=="drivers", ENV{DEVPATH}=="/bus/usb/drivers/dln2", \
        ATTR{new_id}="1d50 6170 ff"

```
Note: ff is VENDOR class interface

Show the added id:
```bash
$ cat /sys/bus/usb/drivers/dln2/new_id
16d0 10a9 ff
```
