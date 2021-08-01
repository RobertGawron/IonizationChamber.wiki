1.  Install tools via apt-get:

```console
apt-get install screen git sdcc doxygen uncrustify libusb-1.0-0-dev python3-pip texlive-latex-base texlive-latex-extra texlive-extra-utils poppler-utils cmake cppcheck r-base-core
```
Note: libusb is needed by stm8flash.

2. Clone, build and install stm8flash:

```console
git clone https://github.com/vdudouyt/stm8flash.git
cd stm8flash/
make
make install
```
3. Install python libraries.
```console
pip3 install pyserial
```

4. Install R libraries, run R in command line:
```console
pi@raspberrypi:~/IonizationChamber/software/DataAcquisitionFromDevice $ R

R version 3.5.2 (2018-12-20) -- "Eggshell Igloo"
Copyright (C) 2018 The R Foundation for Statistical Computing
Platform: arm-unknown-linux-gnueabihf (32-bit)
```

Type (write yes on next prompts):

```
install.packages('latticeExtra')
```

```
install.packages('gridExtra')
```

```
install.packages('Hmisc')
```

5. Stm8flash enumerates as USB device, add access to this device for non-root users (so that its possible to flash the chip without being root):

```console
chmod o+w /dev/bus/usb/001/004
```

In above example, _/dev/bus/usb/001/004_ is where the stm8flash enumerates, you will get id of your stm8flash from error message when trying to flash the board.

6. If additional data is collected via DMM, install:

```console
pip3 install python-usbtmc
pip3 install pyusb
``` 