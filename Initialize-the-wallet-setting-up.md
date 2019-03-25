First you need to download, install and open the Skycoin desktop wallet, as it is used as the main way to interact with the hardware wallet. You can download it from https://www.skycoin.net/downloads/. Please be sure to download the “Installer” version for the operating system you are using. The “Portable” and mobile versions are not compatible with the hardware wallet.

**_//Linux users may need to run this script before continuing: https://github.com/skycoin/hardware-wallet/blob/master/tiny-firmware/prepare-sky-hw.sh . Maybe the script should be stored on another place, like the downloads page of the website//_**

Before continuing, make sure the hardware wallet is connected.

After opening the desktop wallet, if no wallet has yet been added to it, the blue wizard screen will be displayed, allowing you to create a new wallet. In this case, since the goal is not to create a software wallet but use the hardware wallet, ignore the form and simply press the “Using a hardware wallet?” button:

![](https://github.com/Senyoret1/hw-manual-images/blob/master/bt1.png)

If one or more wallets had already been added to the desktop wallet, then you won’t see the wizard, but the list with all the wallets you have added to the desktop wallet. In this case you must press the "Hardware Wallet" button at the end of the wallet list:

![](https://github.com/Senyoret1/hw-manual-images/blob/master/bt2.png)

After pressing any of those buttons, and if the hardware wallet screen shows the “NEEDS SEED!” message, the desktop wallet will show this window:

![](https://github.com/Senyoret1/hw-manual-images/blob/master/uc.png)

That is the hardware wallet options window and, as the connected device has not been configured yet, it allows you to make your hardware wallet to behave as a totally new device or to recover the coins from a backup that you had previously made.

To configure your device as a new one, simply press the “Configure Automatically” button and follow the instructions. If you want to recover coins from a backup, follow the instructions on the [[Restore configuration]] section of this manual.

After finishing, the following window is displayed, informing that the process has been completed correctly and allowing you to change the name with which the hardware wallet will be identified:

![](https://github.com/Senyoret1/hw-manual-images/blob/master/ne2.png)

If the hardware wallet is not connected to the computer, this error message is displayed:

![](https://github.com/Senyoret1/hw-manual-images/blob/master/nhw.png)