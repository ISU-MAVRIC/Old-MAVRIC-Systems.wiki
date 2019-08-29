![Internal System Diagram](https://devblogs.nvidia.com/wp-content/uploads/2017/03/Tegra_Parker_Block_Diagram-1-1024x598.png)

# Useful Links
 - [Changing processor configurations](https://www.jetsonhacks.com/2017/03/25/nvpmodel-nvidia-jetson-tx2-development-kit/)
 - [TX2 System Specs/Diagram](https://devblogs.nvidia.com/jetson-tx2-delivers-twice-intelligence-edge/)
 - [System Backup/Restore](https://elinux.org/Jetson/TX2_Cloning)
   - Requires Ubuntu with NVIDIA SDKmanager and relevant tools installed + ~40 GB of free space (32 for raw image, 7-8 for compressed image).
 - [Internal Power Monitor](https://devtalk.nvidia.com/default/topic/1000830/jetson-tx2-ina226-power-monitor-with-i2c-interface-/)
 - [Disabling Wireless (to allow anyone to be left disconnected)](https://devtalk.nvidia.com/default/topic/1028351/how-to-disable-wifi-and-bluetooth-radios-in-tx2-module-/?offset=6)
 - [Carrier Board Specification](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=4&ved=2ahUKEwjAmNvF0KjkAhVFKKwKHfuxC7QQFjADegQIBRAC&url=https%3A%2F%2Fe2e.ti.com%2Fcfs-file%2F__key%2Fcommunityserver-discussions-components-files%2F390%2FJetsonTX1_5F00_TX2_5F00_Developer_5F00_Kit_5F00_Carrier_5F00_Board_5F00_Specification1.pdf&usg=AOvVaw0M7KOxIDpJvfuhNUz7ntbJ)
 - [CAN Information](https://devtalk.nvidia.com/default/topic/1025010/how-to-use-can-on-jetson-tx2-/)

# Notes about HATs
## GPS HAT (UART)
The Serial port on the HAT `/dev/ttyS0` is the kernel serial console. This makes it inaccessible for user applications (GPS). It's permissions are `rwx-w----` meaning we can write to it, but not read (the kernel intercepts all data for the console function). As such, we will have to use GPS through the port on `J17` (`/dev/ttyTHS2`). This header does not provide power, so 3.3-5V will need to be supplied from another pin. We may want to use a protoboard with the UART lines running to `J17` as an extra cable.