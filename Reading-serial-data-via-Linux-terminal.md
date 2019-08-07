# Reading data from serial port

## IMHO best way

Just make a python script using pyserial and tweak it to data you expect to obtain.

## Out of the box solution: screen

**Starting serial port data capture**

* screen
* screen /dev/ttyUSB0 9600 (where ttyUSB0 is the id of the serial port)

**Disconnecting from the serial port**

* ```ctrl-a-c```
* ```screen -list```
* find id of the screen session, it's the first number before dot, e.g. below it's 20859

```console
root@raspberrypi:/home/pi/IonizationChamber/software/Firmware# screen -list
There is a screen on:
        20859.pts-7.raspberrypi (04/07/19 17:50:35)     (Attached)
1 Socket in /run/screen/S-root.
root@raspberrypi:/home/pi/IonizationChamber/software/Firmware#
```

* screen -S id_of_screen_session -X quit

## Popular solution: miniterm

User interface of this tool is a total garbage and I don't know why people advice it when question about Linux command line serial port reader is asked. Don't use it. Really, don't.

## More info
[Serial port terminal on Linux](https://unix.stackexchange.com/questions/22545/how-to-connect-to-a-serial-port-as-simple-as-using-ssh)
[Disconnecting from screen serial port session](https://stackoverflow.com/questions/1509677/kill-detached-screen-session)