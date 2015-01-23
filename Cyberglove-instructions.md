# Physical connection

# Configuration
## Serial port
Find out the name of the serial port where the glove is plugged.

Normally /dev/ttyUSB0 if it is a USB to serial or /dev/ttyS0 if it is a built-in serial port (equivalent to COM1 in Windows)

Use the argument `serial_port` with the launchfile (if it's different than the default value /dev/ttyUSB0):

```
roslaunch cyberglove cyberglove.launch serial_port:=/dev/ttyUSB1
```

## Glove version
This Cyberglove driver supports Cyberglove II and Cyberglove III. By default the driver uses version 2. To use a Cyberglove 3, use the argument `version` with the launchfile:

```
roslaunch cyberglove cyberglove.launch version:=3
```

 
## Commands remapping
The default controller suffix is controller_suffix="position_controller"

If you need to run another type of controller, use the argument with the right value:

```
$ roslaunch sr_hand gazebo_arm_and_hand.launch controller_suffix:=position_controller
```

# Run

```
$ sudo -s
# roslaunch cyberglove cyberglove.launch

(or using any arguments you need)

# roslaunch cyberglove cyberglove.launch serial_port:=/dev/ttyUSB1 version:=3
```

in another terminal:

```
$ roslaunch sr_remappers remapper_glove.launch
```

in terminal number 3 we run the node that remaps the /sendupdate topic to the actual joint controllers running:

```
$ roslaunch sr_hand srh_etherCAT_noTF.launch
```

To control a simulated Shadow hand in terminal number 4:

```
$ roslaunch sr_hand gazebo_arm_and_hand.launch
```