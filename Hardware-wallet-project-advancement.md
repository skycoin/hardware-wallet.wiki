
# Hardware wallet project advancement

This document aims at describing the features related to skycoin hardware wallet and follow up their advancement.
The project advancement is summarized on [this github project](https://github.com/skycoin/services/projects/1)

<!-- MarkdownTOC autolink="true" bracket="round" levels="1,2,3" -->


## Notes for developpers

### Repositories

This subproject is divided in three repositories:

* [firmware](https://github.com/skycoin/hardware-wallet)
* [javacript PC interface](https://github.com/skycoin/hardware-wallet-js)
* [golang PC interface](https://github.com/skycoin/hardware-wallet-go)

### Issues tracking

All the ongoing issues can be tracked using [this github project](https://github.com/skycoin/services/projects/1).

* All the issues involving a modification in firmware's code are and should be tagged "[Hardware Wallet]".
* All the issues involving a modification in [javacript PC interface](https://github.com/skycoin/hardware-wallet-js) code are and should be tagged "[Hw-Wallet-Js]".
* All the issues involving a modification in [golang PC interface](https://github.com/skycoin/hardware-wallet-go) code are and should be tagged "[Hw-Wallet-Go-API]".

### Travis builds

* A [travis build](https://github.com/skycoin/hardware-wallet/blob/master/.travis.yml) was created for firmware's code. Make sure the travis build pass after every push.
* A [travis build](https://github.com/skycoin/hardware-wallet-js/blob/master/.travis.yml) was created for javascript PC interface code. Make sure the travis build pass after every push.
* A [travis build](https://github.com/skycoin/hardware-wallet-go/blob/master/.travis.yml) was created for golang PC interface code. Make sure the travis build pass after every push.

### Project's wiki

* Go lang PC interface's wiki is [here](https://github.com/skycoin/hardware-wallet-go/wiki/Hardware-wallet-Go-integration)

## Firmware features description

Check [this wiki](https://github.com/skycoin/hardware-wallet/wiki/Skycoin-hardware-wallet) for an overview of firmware's features.

## Notes about the firmware

Skycoin firmware can be downloaded [here](https://github.com/skycoin/hardware-wallet/blob/master/releases/skycoin.bin).

You can also find a "[non locking](https://github.com/skycoin/hardware-wallet/wiki/Hardware-wallet-project-advancement#notes-about-the-firmware)" trezor release [here](https://github.com/skycoin/hardware-wallet/blob/master/releases/trezor.bin).
The [trezor.bin](https://github.com/skycoin/hardware-wallet/blob/master/releases/trezor.bin) dowloaded from there is safe to use and will not lock the device.

Check [this wiki](https://github.com/skycoin/hardware-wallet/wiki/Notes-about-skycoin-firmware) to see how to do it and the things you should know before doing it.

## Other TODOs

Known bugs and possible improvements:
* The Storage structure in storage.c still contain fields copied from trezor code base that we are not using anymore.
* the "MAGIC" four letters used by the bootloader to recognize skycoin firmware are still: TRZR, should be changed for SKCN or SKYN [see this issue](https://github.com/skycoin/hardware-wallet/issues/21) When the device is waiting for a Pin code it waits forever until the PIN code message arrives [see this issue](https://github.com/skycoin/services/issues/135)
* Decide and fix check signature feature behaviour: [issue #138](https://github.com/skycoin/services/issues/138)
