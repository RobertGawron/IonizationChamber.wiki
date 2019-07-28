1.  First install tools via apt-get (libusbis needed by stm8flash):

```
apt-get install screen
apt-get install git
apt-get install sdcc
apt-get install doxygen
apt-get install uncrustify
apt-get install libusb-1.0-0-dev
apt-get install python3-pip
```

2. Clone, build and install flasher:

```
git clone https://github.com/vdudouyt/stm8flash.git
cd stm8flash/
make
make install
```
3. Install python libraries.
```
pip3 install pyserial
```


4. Flasher enumerates as USB device, add access to this device for non-root users (so that its possible to flash the chip without being root):

```
chmod o+w /dev/bus/usb/001/004
```