# Physical connection

# Configuration
## Serial port
Find out the name of the serial port where the glove is plugged.

Normally /dev/ttyUSB0 if it is a USB to serial or /dev/ttyS0 if it is a built-in serial port (equivalent to COM1 in Windows)

Modify this parameter in in the following file:

```
$ roscd sr_cyberglove_config
$ emacs serial/serial_port.yaml
```

`path_to_glove: "/dev/ttyS0"`

## Commands remapping
Edit the parametr controller_suffix in the following file:

```
$ roscd sr_hand
$ emacs launch/advanced/srh_etherCAT_noTF.launch
```

`<param name="controller_suffix" type="string" value="mixed_position_velocity_controller" />`

Edit it to match your currently running controllers. For example:

`<param name="controller_suffix" type="string" value="position_controller" />`

# Run

```
$ sudo -s
# roslaunch cyberglove cyberglove.launch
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