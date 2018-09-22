# Notes about skycoin firmware

## Wiring st-link to program the device

![](file:///home/mbenthaier/my_projects/skycoin/879023447.jpg)

![](file:///home/mbenthaier/my_projects/skycoin/1125245901.jpg)

![](file:///home/mbenthaier/my_projects/skycoin/891900696.jpg)

## Testing skycoin hardware with trezor firmware

### Where to get trezor firmware

Check [trezor-mcu](https://github.com/trezor/trezor-mcu) repository for documentation.

We can get official firmware releases like this

    wget -O trezor.signed.bin https://wallet.trezor.io/data/firmware/1/trezor-1.6.1.bin

### Combining a bootloader with a firmware:

The section "How to perform a custom signature" in skycoin hardware wallet firmware's [README.md](https://github.com/skycoin/hardware-wallet/blob/master/tiny-firmware/README.md#how-to-perform-a-custom-signature) file explains how to sign a firmware and then combine it with a bootloader into one binary file.

### Beware of the memory protection

This post [here](https://blog.trezor.io/trezor-one-firmware-update-1-6-1-eecd0534ab95) shows that Trezor team is making a lot of effort to make their bootloader impossible to modify from a delivered device.

This means that once the official trezor bootloader is flashed on a STM32F205 microprocessor it should be very very difficult to remove (if not impossible).

The memory protection is located [here](https://github.com/trezor/trezor-mcu/blob/master/setup.c#L167) in the code. Look for MEMORY_PROTECT in [setup.c](https://github.com/trezor/trezor-mcu/blob/master/setup.c).

### How to burn a firmware using st-link

Check [here](https://github.com/skycoin/hardware-wallet/blob/master/tiny-firmware/README.md#3-how-to-burn-the-firmware-in-the-device) for detailed information.

If you already have a ST-LINK and installed its command line, the command is: 

    st-flash write trezor.bin 0x08000000