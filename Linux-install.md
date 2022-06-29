In order to use Wally and flash your board on Linux, you need to:

1. Install the required dependencies.
2. Add a udev rule file to your distro.
3. Download the Wally binary.

## 1. Install the required dependencies.

Note some distributions might already have these dependencies installed (ex: Ubuntu)

Wally's GUI requires three dependencies to run properly: `gtk3`, `webkit2gtk` and `libusb`.
If you plan to use the CLI version only, then only `libusb` is required.

### 1.1 Arch and its derivatives (Manjaro, Antergos, ...)
There is a package in [Arch's community repository](https://archlinux.org/packages/community/x86_64/zsa-wally/)
```bash
sudo pacman -S zsa-wally 
```

### 1.2 Debian and its derivatives (Ubuntu, Kali, Mint, ...)
```bash
sudo apt install libusb-1.0-0-dev
```

### 1.3 Red Hat / Fedora and its derivatives (Centos, Scientific Linux, ...)
```bash
sudo yum install gtk3 webkit2gtk3 libusb
```

_Note: Feel free to open a PR with an update to the docs if you would like your distro listed above._

## 2. Create a udev rule file
While low-level device communication is handled by the kernel, device-related events are managed in userspace by `udevd`. Custom `.rules` files can be defined in order to get access to those events without elevated privileges.

In `/etc/udev/rules.d/` create a file named `50-wally.rules`:
```bash
sudo touch /etc/udev/rules.d/50-wally.rules
```

And paste the following configuration inside:

```conf
# Rules for Oryx web flashing and live training
KERNEL=="hidraw*", ATTRS{idVendor}=="16c0", MODE="0664", GROUP="plugdev"
KERNEL=="hidraw*", ATTRS{idVendor}=="3297", MODE="0664", GROUP="plugdev"

#Legacy rules for live training over webusb (Not needed for firmware v21+)
  # Rule for all ZSA keyboards
  SUBSYSTEM=="usb", ATTR{idVendor}=="3297", GROUP="plugdev"
  # Rule for the Moonlander
  SUBSYSTEM=="usb", ATTR{idVendor}=="3297", ATTR{idProduct}=="1969", GROUP="plugdev"
  # Rule for the Ergodox EZ
  SUBSYSTEM=="usb", ATTR{idVendor}=="feed", ATTR{idProduct}=="1307", GROUP="plugdev"
  # Rule for the Planck EZ
  SUBSYSTEM=="usb", ATTR{idVendor}=="feed", ATTR{idProduct}=="6060", GROUP="plugdev"

# Wally Flashing rules for the Ergodox EZ
ATTRS{idVendor}=="16c0", ATTRS{idProduct}=="04[789B]?", ENV{ID_MM_DEVICE_IGNORE}="1"
ATTRS{idVendor}=="16c0", ATTRS{idProduct}=="04[789A]?", ENV{MTP_NO_PROBE}="1"
SUBSYSTEMS=="usb", ATTRS{idVendor}=="16c0", ATTRS{idProduct}=="04[789ABCD]?", MODE:="0666"
KERNEL=="ttyACM*", ATTRS{idVendor}=="16c0", ATTRS{idProduct}=="04[789B]?", MODE:="0666"

# Wally Flashing rules for the Moonlander and Planck EZ
SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="df11", \
    MODE:="0666", \
    SYMLINK+="stm32_dfu"
```

_Note: The snippet above defines rules for all ZSA's keyboards. Feel free to only copy the block relevant to you._

Make sure your user is part of the plugdev group (it might not be the default on some distros):

```
$> sudo groupadd plugdev
$> sudo usermod -aG plugdev $USER
```
Make sure to logout once after that.  If that doesn't do the trick, fully reboot your machine and try again.

## 3. Download the Wally binary and run it

Download the [latest linux version available from here](https://configure.ergodox-ez.com/wally/linux), make it executable (`chmod +x wally`) and execute it.

Ran into an issue while following this guide? Feel free to [contact us](mailto:contact@ergodox-ez.com) and we'll help!