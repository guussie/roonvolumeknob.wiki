Welcome to the roonvolumeknob wiki!


This wiki explains the process of using the [Fosi Audio VOL20 Bluetooth Knob](https://fosiaudio.com/products/vol20-bluetooth-volume-control-knob?_pos=1&_psq=vol20&_ss=e&_v=1.0) to control volume for a specific Roon Zone.

The Roon Zone can be selected through a simple web interface.

This application is implemented on a Raspberry Pi 4, using the RPi Bluetooth interface.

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
    npm install node-roon-api node-roon-api-settings node-roon-api-status node-roon-api-transport express body-parser

    nano app.js

Paste the code below:

    const RoonApi = require("node-roon-api");
    const RoonApiSettings = require("node-roon-api-settings");
    const RoonApiStatus = require("node-roon-api-status");
    const RoonApiTransport = require("node-roon-api-transport");
    const express = require('express');
    const bodyParser = require('body-parser');
    const { spawn } = require('child_process');
    const fs = require('fs');
    const path = require('path');

    // Global variables
    let roon = null;
    let roonCore = null;
    let transport = null;
    let zoneList = {};
    let selectedZone = null;
    let selectedOutput = null;
    let currentVolume = 50;
    
    // Function to save configuration
    function saveConfig() {
        const config = {
            selectedZone: selectedZone,
            lastUpdated: new Date().toISOString()
        };
    
        try {
            fs.writeFileSync(CONFIG_FILE, JSON.stringify(config, null, 2));
            console.log("Configuration saved");
        } catch (err) {
            console.error("Error saving configuration:", err);
        }
    }
    
    // Function to load configuration
    function loadConfig() {
        try {
            if (fs.existsSync(CONFIG_FILE)) {
                const configData = fs.readFileSync(CONFIG_FILE, 'utf8');
                const config = JSON.parse(configData);
            
                if (config.selectedZone) {
                    selectedZone = config.selectedZone;
                    console.log("Loaded saved zone:", selectedZone);
                    // Note: we'll update the output after zones are loaded
                }
            } else {
                console.log("No saved configuration found");
            }
        } catch (err) {
            console.error("Error loading configuration:", err);
        }
    }
    
    // Create the Roon API instance
    roon = new RoonApi({
        extension_id: "com.roonvolume.bluetooth",
        display_name: "Bluetooth Volume Control Fosi Audio VOL20",
        display_version: "1.0.0",
        publisher: "Roon Volume Control",
        email: "your@email.com",
        
        core_paired: function(core) {
            console.log("Core paired:", core.display_name);
            roonCore = core;
            transport = core.services.RoonApiTransport;
            
            // Get zones
            transport.subscribe_zones((response, body) => {
            if (response === "Subscribed") {
                if (body.zones) {
                    zoneList = {};
                    body.zones.forEach(zone => {
                        zoneList[zone.zone_id] = {
                            display_name: zone.display_name,
                            outputs: zone.outputs || []
                        };
                    });
                    console.log("Available zones loaded");
                    
                    // If we have a selected zone, update its output info
                    updateSelectedZoneOutput();
                }
            } else if (response === "Changed" && body.zones_changed) {
                // Update zones info when changes occur
                body.zones_changed.forEach(zone => {
                    if (zoneList[zone.zone_id]) {
                        zoneList[zone.zone_id].outputs = zone.outputs || [];
                        
                        // If this is our selected zone, update output info
                        if (zone.zone_id === selectedZone) {
                            updateSelectedZoneOutput();
                            
                            // Update current volume if available
                            if (selectedOutput && selectedOutput.volume) {
                                currentVolume = selectedOutput.volume.value;
                                console.log("Current volume updated:", currentVolume);
                            }
                        }
                    }
                });
            }
        });
    },
    
        core_unpaired: function(core) {
            console.log("Core unpaired");
            roonCore = null;
            transport = null;
            zoneList = {};
            selectedOutput = null;
        }
    });
    
    // Helper function to update the selected output based on selected zone
    function updateSelectedZoneOutput() {
        if (!selectedZone || !zoneList[selectedZone]) {
            selectedOutput = null;
            return;
        }
    
        const outputs = zoneList[selectedZone].outputs;
        if (outputs && outputs.length > 0) {
            // Find the first output that has volume control
            selectedOutput = outputs.find(o => o.volume) || outputs[0];
            console.log("Selected output:", selectedOutput.output_id);
        
            // Update current volume
            if (selectedOutput.volume) {
                currentVolume = selectedOutput.volume.value;
                console.log("Current volume:", currentVolume);
            }
        } else {
            selectedOutput = null;
        }
    }
    
    // Set up status
    let svc_status = new RoonApiStatus(roon);
    
    // Create web server
    const app = express();
    const PORT = 3000;
    
    app.use(bodyParser.urlencoded({ extended: true }));
    
    // Home page
    app.get('/', (req, res) => {
        const zoneOptions = Object.entries(zoneList).map(([id, info]) => {
            return `<option value="${id}" ${id === selectedZone ? 'selected' : ''}>${info.display_name}</option>`;
        }).join('');
        
        const html = `
            <!DOCTYPE html>
            <html>
            <head>
                <title>Roon Volume Control</title>
                <style>
                    body { font-family: Arial, sans-serif; padding: 20px; }
                    select, button { padding: 8px; margin: 10px 0; }
                    .status { margin-top: 20px; padding: 10px; background: #f5f5f5; border-radius: 5px; }
                    .controls { margin-top: 20px; }
                </style>
            </head>
            <body>
                <h1>Roon Bluetooth Volume Control</h1>
            
                <form action="/set-zone" method="post">
                    <label for="zone">Select Zone:</label>
                    <select id="zone" name="zone">
                        <option value="">-- Select Zone --</option>
                        ${zoneOptions}
                    </select>
                    <button type="submit">Save</button>
                </form>
            
                <div class="status">
                    <h2>Status</h2>
                    <p>Selected Zone: ${selectedZone ? zoneList[selectedZone].display_name : 'None'}</p>
                    <p>Output ID: ${selectedOutput ? selectedOutput.output_id : 'None'}</p>
                    <p>Current Volume: ${selectedOutput && selectedOutput.volume ? selectedOutput.volume.value : 'N/A'}</p>
                </div>
                
                <div class="controls">
                    <h2>VOL20 Controls</h2>
                    <p>• Turn knob clockwise: Volume Up</p>
                    <p>• Turn knob counter-clockwise: Volume Down</p>
                    <p>• Press knob: Play/Pause</p>
                </div>
            </body>
            </html>
        `;
    
        res.send(html);
    });

    // Set zone
    app.post('/set-zone', (req, res) => {
        const zoneId = req.body.zone;
        
        if (zoneId && zoneList[zoneId]) {
            selectedZone = zoneId;
            updateSelectedZoneOutput();
        
            const zoneName = zoneList[zoneId].display_name;
            svc_status.set_status(`Controlling zone: ${zoneName}`, false);
            console.log(`Selected zone: ${zoneName} (${zoneId})`);
        
            // Save the configuration
            saveConfig();
        } else {
            selectedZone = null;
            selectedOutput = null;
            svc_status.set_status("No zone selected", false);

            // Save the configuration (clearing the selection)
            saveConfig();
        }
        
        res.redirect('/');
    });
    
    // Function to control volume
    function volumeUp() {
        if (!transport || !selectedOutput) {
            console.log("Transport or output not available");
            return;
        }
        
        console.log("VOLUME UP");
        transport.change_volume(selectedOutput.output_id, "relative_step", 1, function(error) {
            if (error) {
                console.log("Error increasing volume:", error);
            } else {
                console.log("Volume increased");
            }
        });
    }

    function volumeDown() {
        if (!transport || !selectedOutput) {
            console.log("Transport or output not available");
            return;
        }
    
        console.log("VOLUME DOWN");
        transport.change_volume(selectedOutput.output_id, "relative_step", -1, function(error) {
            if (error) {
                console.log("Error decreasing volume:", error);
            } else {
                console.log("Volume decreased");
            }
        });
    }
    
    function playPause() {
        if (!transport || !selectedZone) {
            console.log("Transport or zone not available");
            return;
        }
        
        console.log("PLAY/PAUSE");
        transport.control(selectedZone, "playpause", function(error) {
            if (error) {
                console.log("Error toggling play/pause:", error);
            } else {
                console.log("Play/pause toggled");
            }
        });
    }
    
    // Start monitoring Bluetooth device
    function startBluetoothMonitoring() {
        console.log("Starting Bluetooth monitoring...");
    
        const process = spawn('sudo', ['evtest', '/dev/input/event4']);
    
        process.stdout.on('data', (data) => {
            const output = data.toString();
        
            // Watch for key down events only
            if (output.includes('KEY_VOLUMEUP') && output.includes('value 1')) {
                volumeUp();
            }
        
            if (output.includes('KEY_VOLUMEDOWN') && output.includes('value 1')) {
                volumeDown();
            }
        
            if (output.includes('KEY_PLAYPAUSE') && output.includes('value 1')) {
                playPause();
            }
        });
    
        process.on('error', (error) => {
            console.error("Error with evtest:", error);
            setTimeout(startBluetoothMonitoring, 5000);
        });
    
        process.on('close', () => {
            console.log("evtest process ended, restarting...");
            setTimeout(startBluetoothMonitoring, 5000);
        });
    }
    
    // Initialize the extension
    roon.init_services({
        required_services: [RoonApiTransport],
        provided_services: [svc_status]
    });

    // Load saved configuration
    loadConfig();
    
    // Start the app
    app.listen(PORT, () => {
        console.log(`Web interface running at http://localhost:${PORT}`);
    });

    // Start Roon discovery
    roon.start_discovery();
    
    // Start Bluetooth monitoring
    startBluetoothMonitoring();
    
    console.log("Roon Bluetooth Volume Control started!");


### Step 4: Identifying your Bluetooth device input

The code above uses /dev/input/eventX to read from your Bluetooth device. You'll need to identify which event device corresponds to your VOL20:

    # List all input devices
    ls -la /dev/input/

    # Install evtest to monitor events
    sudo apt-get install evtest

    # Test each event device until you find the VOL20
    sudo evtest /dev/input/event0
    # Try different numbers (event1, event2, etc.) until you find your device
    # Press Ctrl+C to exit when testing each device

When you find your device, note the event number and update the btDevicePath variable in the code.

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

### Step 6: Make the service run automatically at startup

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

The device's web page is accessible on Port 3000. We can make it accessible from Port 80 so you don't need to add the port number. We do this by forwarding any requests on Port 80 to Port 3000, for security reasons.

    sudo apt-get install iptables iptables-persistent
    sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 3000
    sudo netfilter-persistent save

