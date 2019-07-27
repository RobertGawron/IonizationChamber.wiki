First install tools via apt-get (libusbis needed by stm8flash):

```
apt-get install screen
apt-get install git
apt-get install sdcc
apt-get install doxygen
apt-get install uncrustify
apt-get install libusb-1.0-0-dev
```

Clone, build and install flasher:

```
git clone https://github.com/vdudouyt/stm8flash.git
cd stm8flash/
make
make install
```