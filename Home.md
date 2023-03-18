This page describes the setup process and boot sequence for the AQI sensor assuming the stock firmware has been loaded to the device.

# Setup Web Page
When the device is operating, it is accessible via a simple web interface. The Setup page allows for configuration of the WiFi network parameters, rebooting the device, or resetting the device to factory default configuration. Any submissions made on the Setup page require entering the six character string included on the Password label with the device as the Setup Password.

# Normal Boot Sequence
At power-on, the AQI sensor will step through a series of modes to enable initial setup or recovery of the sensor device. The user can see what mode the system is in based on the multicolor LED on the device.

1. Stage 1 - Auto Update - Solid Pink/Purple Light

If the device has a saved configuration with wifi credentials, at power-on time, it will attempt to connect to the WiFi network, and check for updated firmware. The light will be solid Pink/Purple during this time. The device will wait for up to 10 seconds while searching for the WiFi network. If there is an update available this mode may last longer than 10 seconds.

2. Stage 2 - Recovery Network - Blinking Teal/Light Blue Light

The device will attempt to connect to the recovery network. If the recovery network is found, the Teal/Light Blue light will stop blinking and will stay on solid. It will remain in this mode for 10 minutes, after which the device will reboot and begin the boot sequence again. If the recovery network is not found after 10 seconds of searching, the normal boot sequence will continue.

3. Stage 3 - Normal Network - Blinking Dark Blue Light

The device will attempt to connect to the configured WiFi network for normal operation. It will search for up to 30 seconds, after which if the network is not found, the device will start Access Point mode. If the normal network is found, the Dark Blue light will stop blinking and stay on solid and the normal boot sequence will continue.

4. Stage 4 - Normal Operation - Solid Green Light

The device has finished booting and has connected to the normal WiFi network. The light will be solid Green for a few seconds before turning off. The light will remain off during normal operation. If during normal operation WiFi connectivity is lost for more than 15 minutes, the system will reboot and begin the boot sequence again.

During normal operation the device will upload the JSON encoded sensor data once per minute to the configured server. The data can additionally be viewed via the device's built in web page by browsing to your device's IP address on your network.

Under normal operation when connected to an external WiFi network (the device is not in Access Point mode) the device will use a DHCP assigned network address. You may assign a static DHCP lease to the device if desired, which is left as an exercise to the reader.

# Access Point Mode - Blinking Orange Light
When the device does not have a saved configuration with a WiFi network to connect to, the boot sequence will be modified to allow initial configuration and the device will create a WiFi network for the user to connect to for initial configuration.

The name of the WiFi network the device creates will be `NVH_AQI`, and the password will be `NVHAQI` plus the six character string included on the Password label with the device. For example if the six character string was `A1B2C3`, the WiFi password would be `NVHAQIA1B2C3`.

In Access Point mode, the device will use `192.168.42.1` as its IP address.

The device will remain in Access Point mode for 10 minutes, after which it will reboot and try again.

# Recovery Network
As an alternative to the device's Access Point mode which is only enabled during initial config, or if the configured WiFi network is not available, the device checks for the presence of the recovery network at every boot.

In this mode you will need to configure a WiFi access point with the network name and password. These values match what is used for Access Point mode, to use the same example, you would configure your network with the name `NVH_AQI`, and the password `NVHAQIA1B2C3`.

If a network matching this configuration is not found, the device proceeds with normal boot.