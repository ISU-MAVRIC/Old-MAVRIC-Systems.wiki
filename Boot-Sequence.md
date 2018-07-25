The boot sequence for MAVRIC uses systemd to run the startup scripts.
The systemd configuration is stored in a file called `mavric-[board].service` the full path: `/etc/systemd/system/mavric-[board].service`

The contents of the file:

```
[Unit]
Description=[e.g. Launch Roscore and interface nodes]
After=systemd-modules-load.service

[Service]
Type=simple
Enivronment=MAVRIC_BOARD=<Master|Drive|Arm|Science>
Environment=ROS_MASTER_URI=http://162.168.1.11:11311
Environment=ROS_IP=192.168.1.<11|12|13|14>
ExecStart=/home/pi/catkin_ws/src/mavric/src/startup.bash

[Install]
WantedBy=multi-user.target
```

To reload any changes to these files: `sudo systemctl daemon-reload`
To run the script manually: `sudo systemctl start mavric-[board].service`

The startup script is in the repository, but the actual service description has to be outside of it. Other than the things in the template above, try to put everything in the roslaunch files, or in the startup.bash script.