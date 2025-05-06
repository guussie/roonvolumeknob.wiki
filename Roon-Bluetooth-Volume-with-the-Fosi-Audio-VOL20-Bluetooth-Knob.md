Welcome to the roonvolumeknob wiki!


This wiki explains the process of using the [Fosi Audio VOL20 Bluetooth Knob](https://fosiaudio.com/products/vol20-bluetooth-volume-control-knob?_pos=1&_psq=vol20&_ss=e&_v=1.0) to control volume for a specific Roon Zone.

The Roon Zone can be selected through a simple web interface.

This application is implemented on a Raspberry Pi 4, using the RPi Bluetooth interface. I have experienced that this setup doesn't work with a Raspberry Pi Zero 2W, so beware.

Make sure your RPi is available and properly initiated, with SSH access. Also make sure your Fosi Audio VOL20 knob is charged and available.

Once you have followed the below process you can:

* Set the Roon Zone in the web interface: http://[ip-address-of-your-raspberry-pi]
* Enable the service in your Roon Application
* The Zone you have set will be saved on the Raspberry Pi and will persist even after a reboot
* Control the Volume of the specified Roon Zone with the Volume Knob
* Stop and Start the music with the side button on the Volume Knob

What is not possible:

* The Fosi Audio Bluetooth Knob doesn't seem to transmit its battery status, so you will not be able to see the battery status. You will need to charge the Knob from time to time.
* I have not managed to make the Zone information for the know visible in the Extension in the Roon Application. So this information can only be accessed through the web interface. Maybe someone else can figure out if this is possible.

# WARNING : This software is still buggy, so try and troubleshoot on your own. A stable version will be published as soon as it is available.

## Implementation
 
Once you have SSH access to your Raspberry Pi:

### Step 1: Setting up Bluetooth on Raspberry Pi

    sudo apt-get update
    sudo apt-get upgrade

    # Install Bluetooth packages
    sudo apt-get install bluetooth bluez bluez-tools rfkill

    # Enable and start the Bluetooth service
    sudo systemctl enable bluetooth
    sudo systemctl start bluetooth

    # Check if Bluetooth is running
    sudo systemctl status bluetooth

### Step 2: Pairing the VOL20 with Raspberry Pi

    # Enter Bluetooth control
    sudo bluetoothctl

    # In the bluetoothctl console:
    # Turn on the agent
    agent on

    # Set default-agent
    default-agent

    # switch on the Fosi Audio Bleutooth knob and press the side button with the Bluetooth icon twice

    # Scan for devices
    scan on

    # Wait for your VOL20 to appear (note the MAC address)
    # When you see it, pair with it (replace XX:XX:XX:XX:XX:XX with your device's MAC)
    pair XX:XX:XX:XX:XX:XX

    # Trust the device so it reconnects automatically
    trust XX:XX:XX:XX:XX:XX

    # Connect to the device
    connect XX:XX:XX:XX:XX:XX

    # Exit bluetoothctl
    exit

Now your VOL20 knob is connected to your Raspberry Pi.

Note: if you can't find the MAC address of the VOL20 device, there is a way to find it using an Apple Mac computer:

1. Pair the VOL20 with the Apple Mac
2. Open System Report
3. Click on Bluetooth under Hardware. There you will find the VOL20 device with its MAC address
4. When in bluetoothctl, skip the scan and straight go to pairing, using the MAC address you found.

### Step 3: Creating a Roon Extension

Roon Extensions are built using Node.js. Let's set up the environment:

    # Install Node.js and npm
    sudo apt-get install nodejs npm

    # Create a directory for your extension
    mkdir ~/roon-volume-control
    cd ~/roon-volume-control

    # Initialize a new Node.js project
    npm init -y

    # Install required packages
    npm install express body-parser

    # Install Roon API packages from GitHub
    npm install github:roonlabs/node-roon-api
    npm install github:roonlabs/node-roon-api-status
    npm install github:roonlabs/node-roon-api-transport
    npm install github:roonlabs/node-roon-api-settings

Create the main Roon Volume application:

    cd ~/roon-volume-control
    nano app.js

Paste the app.js code from the code repository.

Make sure to enter the following parameters:

- MAC address of the VOL20 device
- IP address of your HomeBridge server (if you have one)
- Startup volume level (you have to do this into places and you have to dig pretty deep into the code, around line 1000)

### Step 4: Identifying your Bluetooth device input

The code above uses /dev/input/eventX to read from your Bluetooth device. You'll need to install some additional software. The code automatically identifies the correct device:

    # Install evtest to monitor events
    sudo apt-get install evtest

In case you are curious, you can identify the Bluetooth device manually:

    # List all input devices
    ls -la /dev/input/

    # Test each event device until you find the VOL20
    sudo evtest /dev/input/event0
    # Try different numbers (event1, event2, etc.) until you find your device
    # Press Ctrl+C to exit when testing each device

### Step 5: Create a package.json file

    nano package.json
    
Paste the code below:

    {
      "name": "roon-bluetooth-volume-control",
      "version": "1.0.0",
      "description": "Control Roon volume using a Bluetooth volume knob",
      "main": "app.js",
      "scripts": {
        "start": "node app.js"
      },
      "author": "Your Name",
      "license": "MIT",
      "dependencies": {
        "body-parser": "^1.19.0",
        "express": "^4.17.1",
        "node-roon-api": "github:roonlabs/node-roon-api",
        "node-roon-api-settings": "github:roonlabs/node-roon-api-settings",
        "node-roon-api-status": "github:roonlabs/node-roon-api-status",
        "node-roon-api-transport": "github:roonlabs/node-roon-api-transport"
      }
    }

### Step 6: Test the application

    cd ~/roon-volume-control
    node app.js

When the code is running without errors, open the Roon App, go to Settings, Extensions. You should see the Roon Volume Control and you need to enable it.

Now open the web page of your Raspberry Pi. The address will depend on which name you have given the Raspberry Pi, but would generally be:

    roonvolume.local

Select the Roon Zone you want to control and save the setting.

You can also activate HomeBridge support. A description of how to set up HomeBridge will follow in the near future. You can create a "humidity" sensor that will display the battery level in percentage in your Home app (on any Apple device). There may be similar solutions for Android and Web Hooks, but I am not familiar with that platform and will not post any solutions related to this.

### Step 7: Make the service run automatically at startup

    # Create a systemd service file
    sudo nano /etc/systemd/system/roon-volume.service

Paste the below code into the service file:

    [Unit]
    Description=Roon Bluetooth Volume Control
    After=network.target
    
    [Service]
    WorkingDirectory=/home/pi/roon-volume-control
    ExecStart=/usr/bin/node app.js
    Restart=always
    User=pi
    Environment=PATH=/usr/bin:/usr/local/bin
    Environment=NODE_ENV=production
    
    [Install]
    WantedBy=multi-user.target

Save the file (Ctrl+X, then Y, Enter), then enable and start the service:

    sudo systemctl enable roon-volume
    sudo systemctl start roon-volume

This will make your Roon Bluetooth Volume Control start automatically at boot. You can check its status with:

    sudo systemctl status roon-volume

### Step 7: Make the web page easily accessible

The device's web page is accessible on Port 3000 (xxx.xxx.xxx.xxx:3000). We can make it accessible from Port 80 so you don't need to add the port number. We do this by forwarding any requests on Port 80 to Port 3000, for security reasons.

    sudo apt-get install iptables iptables-persistent
    sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 3000
    sudo netfilter-persistent save

You can now access your Roon Volume web interface with:

    xxx.xxx.xxx.xxx
    roonvolume.local [substitute roonvolume with the name of your Raspberry Pi]

To undo this redirect, use the following commands:

Delete the specific rule:

    sudo iptables -t nat -D PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 3000

And save the setting:
    
    sudo netfilter-persistent save