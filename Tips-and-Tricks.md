# What is this page?
In the process of developing MAVRIC, previous students have picked up bits of knowledge that don't really fit anywhere on this wiki. Instead of leaving them to be forgotten and rediscovered by future students, they should be collected and listed on this page.

## James Talbert (2016? - 2019)

## Brady Anderson (2018 - 2020)
### Phoenix tips
The environment variable `$MAVRIC_BOARD` is exported on the various Raspberry Pi boards of Phoenix. This environment variable sets which role (Arm, Drive, or Master) the Raspberry Pi board will perform.

### Jetson tips
Network interfaces such as `can0`, `eth0`, are listed at `/sys/class/net` instead of `/dev`.

You can use `udevadm info /path/to/dev/or/interface` to list `udev` properties of a device or interface. For example, the `KERNEL=can0` attribute is used to remap the native can0 interface to can1.

After editing `udev` rules, you will need to restart the Jetson or run the command `sudo udevadm control --reload-rules && sudo systemctl restart systemd-udevd && sudo udevadm trigger`. Restarting the Jetson is more reliable, so do that if you can.

MAVRIC has `udev` rules at `/etc/udev/rules.d/99-mavric-devices.rules`.

MAVRIC also has startup scripts listed in `/etc/rc.local`.

For reasons unknown, the native `can1` driver (remapped to `can2`) does not seem to work. You should not need to use it anyway.

Sometimes the Phoenix Tuner program doesn't connect to the Jetson properly. If CAN devices don't seem to be showing up in the tuner, do the following:
 - Click "Run Temporary Diagnostic Server" and input the Jetson's login credentials. The install will fail. This step is important because it gets you logged in to the Jetson so the next step can succeed.
 - Click "Install Phoenix Diagnostics". The install will probably succeed. If it doesn't, click "Uninstall Phoenix Diagnostics" and do this step again.
 - If the install succeeded but the server isn't running, use the "Force Stop" and "Force Start" buttons to bring the server down and up again.

The Phoenix Tuner program ships with some stock firmware files for various FRC devices, including the Talon SRX. These firmware files are installed on Windows computers at `C:\Users\Public\Public Documents\FRC\`