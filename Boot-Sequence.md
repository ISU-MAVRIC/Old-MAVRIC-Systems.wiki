The boot sequence for MAVRIC uses systemd to run the startup scripts.
The systemd configuration is stored in a file called `mavric-[board].service` the full path: `/etc/systemd/system/mavric-[board].service`

The contents of the file:

```
[Unit]
Description=[e.g. Launch Roscore and interface nodes]
After=systemd-modules-load.service

[Service]
Type=simple
# Replace the script with the one for this particular board
ExecStart=[A script that sources ~/catkin_ws/devel/setup.bash and then calls roslaunch]

[Install]
WantedBy=multi-user.target
```

The `/usr/bin/RunMaster` script:

```
#!/bin/bash

source /home/pi/catkin_ws/devel/setup.bash
export ROS_MASTER_URI=http://192.168.1.11:11311/
roscore&
sleep 5
rosrun mavric Drive_Train_P.py&
```

To reload any changes to these files: `sudo systemctl daemon-reload`
To run the script manually: `sudo systemctl start mavric-[board].service`

It is important to use roslaunch rather than launcching all the nodes directly. I don't know why, but ROS will not work right if you don't.