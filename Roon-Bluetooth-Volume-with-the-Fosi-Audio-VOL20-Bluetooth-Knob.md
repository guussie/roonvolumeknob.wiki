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
    npm install node-roon-api node-roon-api-settings node-roon-api-status node-roon-api-transport express body-parser

I have noticed that this last command doesn't always work. You may have to install the different applications individually. Ignore any error messages.

    nano app.js

Paste the code below:

  
    const RoonApi = require("node-roon-api");
    const RoonApiStatus = require("node-roon-api-status");
    const RoonApiTransport = require("node-roon-api-transport");
    const express = require('express');
    const bodyParser = require('body-parser');
    const { spawn, exec } = require('child_process');
    const fs = require('fs');
    const path = require('path');
    const os = require('os');
    const http = require('http');
    const https = require('https');
    
    // Configuration files
    const CONFIG_FILE = path.join(__dirname, 'config.json');
    const WEBHOOK_CONFIG_FILE = path.join(__dirname, 'webhook-config.json');
    
    // Global variables
    let roon = null;
    let roonCore = null;
    let transport = null;
    let zoneList = {};
    let selectedZone = null;
    let selectedOutput = null;
    let currentVolume = 50;
    let initialVolumeSet = false;
    let webhookUrl = null;
    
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
                    // Note: we'll validate this zone exists later when zones are loaded
                }
            } else {
                console.log("No saved configuration found");
            }
        } catch (err) {
            console.error("Error loading configuration:", err);
        }
    }
    
    // Function to save webhook configuration
    function saveWebhookConfig() {
        const config = {
            webhookUrl: webhookUrl,
            lastUpdated: new Date().toISOString()
        };
    
        try {
            fs.writeFileSync(WEBHOOK_CONFIG_FILE, JSON.stringify(config, null, 2));
            console.log("Webhook configuration saved");
        } catch (err) {
            console.error("Error saving webhook configuration:", err);
        }
    }
    
    // Function to load webhook configuration
    function loadWebhookConfig() {
        try {
            if (fs.existsSync(WEBHOOK_CONFIG_FILE)) {
                const configData = fs.readFileSync(WEBHOOK_CONFIG_FILE, 'utf8');
                const config = JSON.parse(configData);
             
                if (config.webhookUrl) {
                    webhookUrl = config.webhookUrl;
                    console.log("Loaded webhook URL:", webhookUrl);
                }
            } else {
                console.log("No webhook configuration found");
            }
        } catch (err) {
            console.error("Error loading webhook configuration:", err);
        }
    }
    
    // Function to find the VOL20 device
    function findVOL20Device() {
        return new Promise((resolve, reject) => {
            // First check if the Bluetooth device is connected
            exec('bluetoothctl devices | grep -i "VOL20"', (error, stdout, stderr) => {
                console.log("Checking bluetooth devices...");
            
                if (!error && stdout.trim()) {
                    const btDeviceMatch = stdout.match(/([0-9A-F:]{17})\s+VOL20/i);
                    if (btDeviceMatch) {
                        const btAddress = btDeviceMatch[1];
                        console.log(`Found VOL20 with address: ${btAddress}`);
                    
                        // Check if the device is connected
                        exec(`bluetoothctl info ${btAddress} | grep "Connected: yes"`, (err, out) => {
                            if (!err && out.includes("Connected: yes")) {
                                console.log("VOL20 is connected");
                            
                                // Now let's find the input device
                                exec('ls -l /dev/input/event*', (err2, out2) => {
                                    if (!err2) {
                                        // Get all event devices
                                        const eventDevs = out2.match(/event\d+/g);
                                        if (eventDevs && eventDevs.length > 0) {
                                            // Check each device to identify VOL20
                                            identifyVOL20Device(eventDevs)
                                                .then(device => {
                                                    if (device) {
                                                        console.log(`Found VOL20 on device: ${device}`);
                                                        resolve(`/dev/input/${device}`);
                                                    } else {
                                                        // If we couldn't positively identify VOL20, use heuristics
                                                        console.log("Could not positively identify VOL20 device, using heuristics...");
                                                    
                                                        // In many scenarios, VOL20 is either event0 or the highest numbered event
                                                        // First check if we have event0
                                                        if (eventDevs.includes('event0')) {
                                                            console.log("Using event0 as fallback for VOL20");
                                                            resolve('/dev/input/event0');
                                                        } else {
                                                            // Otherwise, use the highest numbered event device (most recently connected)
                                                            const sortedDevs = [...eventDevs].sort((a, b) => {
                                                                return parseInt(b.replace('event', '')) - 
                                                                    parseInt(a.replace('event', ''));
                                                            });
                                                        
                                                            console.log(`Using most recent event device (${sortedDevs[0]}) as fallback for VOL20`);
                                                            resolve(`/dev/input/${sortedDevs[0]}`);
                                                        }
                                                    }
                                                });
                                        } else {
                                            console.log("No event devices found. Using fallback.");
                                            resolve('/dev/input/event0');
                                        }
                                    } else {
                                        console.log("Error listing input devices. Using fallback.");
                                        resolve('/dev/input/event0');
                                    }
                                });
                            } else {
                                console.log("VOL20 is not connected. Please check your Bluetooth connection.");
                                // Fallback to a default device
                                resolve('/dev/input/event0');
                            }
                        });
                    } else {
                        console.log("VOL20 device not found in bluetoothctl devices list");
                        resolve('/dev/input/event0');
                    }
                } else {
                    console.log("Error listing Bluetooth devices or VOL20 not found");
                    resolve('/dev/input/event0');
                }
            });
        });
    }
    
// Helper function to identify which event device is VOL20
function identifyVOL20Device(eventDevs) {
    return new Promise((resolve) => {
        let completed = 0;
        let foundDevice = null;
        
        // If no devices to check, return null immediately
        if (!eventDevs || eventDevs.length === 0) {
            resolve(null);
            return;
        }
        
        // Check each device for VOL20 identification
        eventDevs.forEach(device => {
            // Use evtest --info to get device information
            exec(`sudo evtest --info /dev/input/${device} | grep -i "name"`, (err, stdout) => {
                // Increment the completed counter
                completed++;
                
                // If we found VOL20 in the device name
                if (!err && stdout && (
                    stdout.toLowerCase().includes("vol20") || 
                    stdout.toLowerCase().includes("volume") || 
                    stdout.toLowerCase().includes("media") ||
                    stdout.toLowerCase().includes("bluetooth")
                )) {
                    console.log(`Device ${device} might be VOL20: ${stdout.trim()}`);
                    foundDevice = device;
                }
                
                // If we've checked all devices, resolve with the found device or null
                if (completed === eventDevs.length) {
                    resolve(foundDevice);
                }
            });
        });
        
        // Safety timeout in case exec commands hang
        setTimeout(() => {
            if (completed < eventDevs.length) {
                console.log("Timeout while identifying VOL20 device");
                resolve(foundDevice);
            }
        }, 5000);
    });
}

// Function to check if evtest is installed
function checkEvtestInstalled() {
    return new Promise((resolve) => {
        exec('which evtest', (error, stdout) => {
            if (error || !stdout.trim()) {
                console.log("evtest not found, attempting to install it...");
                exec('sudo apt-get update && sudo apt-get install -y evtest', (err) => {
                    if (err) {
                        console.error("Error installing evtest:", err);
                        resolve(false);
                    } else {
                        console.log("evtest installed successfully");
                        resolve(true);
                    }
                });
            } else {
                console.log("evtest is already installed at:", stdout.trim());
                resolve(true);
            }
        });
    });
}

// Function to trigger webhook
function triggerWebhook(action) {
    if (!webhookUrl) {
        return; // No webhook configured
    }
    
    try {
        // We'll use the 'http' or 'https' module based on the URL
        const url = new URL(webhookUrl);
        const httpModule = url.protocol === 'https:' ? https : http;
        
        // Prepare the request data
        const data = JSON.stringify({
            action: action,
            timestamp: new Date().toISOString(),
            zone: selectedZone && zoneList[selectedZone] ? zoneList[selectedZone].display_name : 'None'
        });
        
        const options = {
            hostname: url.hostname,
            port: url.port || (url.protocol === 'https:' ? 443 : 80),
            path: url.pathname + url.search,
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'Content-Length': data.length
            }
        };
        
        console.log(`Triggering webhook for ${action}:`, webhookUrl);
        
        const req = httpModule.request(options, (res) => {
            console.log(`Webhook response status: ${res.statusCode}`);
        });
        
        req.on('error', (error) => {
            console.error('Error triggering webhook:', error);
        });
        
        req.write(data);
        req.end();
    } catch (err) {
        console.error('Error triggering webhook:', err);
    }
}

// Create the Roon API instance
roon = new RoonApi({
    extension_id: "com.roonvolume.bluetooth",
    display_name: "Bluetooth Volume Control",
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
                            outputs: zone.outputs || [],
                            state: zone.state || "unknown"
                        };
                    });
                    console.log("Available zones loaded");
                    
                    // Check if the selected zone still exists, if not, clear it
                    if (selectedZone && !zoneList[selectedZone]) {
                        console.log(`Previously selected zone ${selectedZone} no longer exists. Clearing selection.`);
                        selectedZone = null;
                        selectedOutput = null;
                        saveConfig(); // Save the cleared configuration
                    }
                    
                    // If we have a selected zone, update its output info
                    updateSelectedZoneOutput();
                }
            } else if (response === "Changed" && body.zones_changed) {
                // Update zones info when changes occur
                body.zones_changed.forEach(zone => {
                    if (zoneList[zone.zone_id]) {
                        zoneList[zone.zone_id].outputs = zone.outputs || [];
                        zoneList[zone.zone_id].state = zone.state || "unknown";
                        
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
            // Store the current volume from the Roon system
            currentVolume = selectedOutput.volume.value;
            console.log("Current volume:", currentVolume);
            
            // If the initialVolumeSet flag is not set, set initial volume
            if (!initialVolumeSet && transport) {
                const initialVolume = 50; // The initial volume level you want
                console.log(`Setting initial volume to ${initialVolume}`);
                transport.change_volume(selectedOutput.output_id, "absolute", initialVolume, function(error) {
                    if (error) {
                        console.log("Error setting initial volume:", error);
                    } else {
                        console.log("Initial volume set successfully");
                        initialVolumeSet = true;
                    }
                });
            }
        }
    } else {
        selectedOutput = null;
    }
}

// Set up status
let svc_status = new RoonApiStatus(roon);

// Create web server
const app = express();
const PORT = 3000; // Using port 3000 with port forwarding

app.use(bodyParser.urlencoded({ extended: true }));

// Home page
app.get('/', (req, res) => {
    const zoneOptions = Object.entries(zoneList).map(([id, info]) => {
        return `<option value="${id}" ${id === selectedZone ? 'selected' : ''}>${info.display_name}</option>`;
    }).join('');
    
    // Check if selectedZone exists in zoneList before trying to access its properties
    const selectedZoneName = (selectedZone && zoneList[selectedZone]) ? 
                             zoneList[selectedZone].display_name : 
                             'None';
                             
    const currentVolumeDisplay = (selectedOutput && selectedOutput.volume) ?
                                selectedOutput.volume.value :
                                'N/A';
    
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
                .webhook { margin-top: 20px; }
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
                <p>Selected Zone: ${selectedZoneName}</p>
                <p>Current Volume: ${currentVolumeDisplay}</p>
            </div>
            
            <div class="webhook">
                <p><a href="/webhook">Configure Webhook for Play/Pause</a></p>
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

// Webhook configuration page
app.get('/webhook', (req, res) => {
    const html = `
        <!DOCTYPE html>
        <html>
        <head>
            <title>Webhook Configuration</title>
            <style>
                body { font-family: Arial, sans-serif; padding: 20px; }
                input, button { padding: 8px; margin: 10px 0; }
                .form { margin-top: 20px; }
                .back { margin-top: 20px; }
                .note { margin-top: 20px; color: #666; font-size: 0.9em; }
            </style>
        </head>
        <body>
            <h1>Webhook Configuration</h1>
            
            <div class="form">
                <form action="/save-webhook" method="post">
                    <label for="url">Webhook URL:</label><br>
                    <input type="text" id="url" name="url" value="${webhookUrl || ''}" style="width: 100%; max-width: 500px;"><br>
                    <button type="submit">Save</button>
                </form>
            </div>
            
            <div class="note">
                <p>This webhook will be triggered when the play/pause button is pressed.</p>
                <p>For Homebridge webhook plugin, use a URL like: http://homebridge-ip:webhook-port/endpoint</p>
            </div>
            
            <div class="back">
                <a href="/">Back to main page</a>
            </div>
        </body>
        </html>
    `;
    
    res.send(html);
});

// Save webhook configuration
app.post('/save-webhook', (req, res) => {
    const url = req.body.url;
    
    if (url) {
        webhookUrl = url;
        saveWebhookConfig();
        console.log("Webhook URL saved:", webhookUrl);
    } else {
        webhookUrl = null;
        saveWebhookConfig();
        console.log("Webhook configuration cleared");
    }
    
    res.redirect('/webhook');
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
    
    // Get the current state to know whether we're about to play or pause
    let currentState = "unknown";
    if (selectedZone && zoneList[selectedZone]) {
        currentState = zoneList[selectedZone].state;
    }
    
    transport.control(selectedZone, "playpause", function(error) {
        if (error) {
            console.log("Error toggling play/pause:", error);
        } else {
            console.log("Play/pause toggled");
            
            // Trigger appropriate webhook based on the previous state
            // If it was playing, we're now pausing, and vice versa
            const action = currentState === "playing" ? "pause" : "play";
            triggerWebhook(action);
        }
    });
}

// Start monitoring Bluetooth device
async function startBluetoothMonitoring() {
    console.log("Starting Bluetooth monitoring...");
    
    try {
        // Check if evtest is installed
        const evtestInstalled = await checkEvtestInstalled();
        if (!evtestInstalled) {
            console.error("evtest is not installed and could not be installed automatically");
            setTimeout(startBluetoothMonitoring, 30000); // Try again in 30 seconds
            return;
        }
        
        // Find the VOL20 device
        const devicePath = await findVOL20Device();
        console.log(`Using device: ${devicePath}`);
        
        // Check if the device exists
        if (!fs.existsSync(devicePath)) {
            console.error(`Device path ${devicePath} does not exist`);
            setTimeout(startBluetoothMonitoring, 10000);
            return;
        }
        
        // Run with sudo to ensure permissions
        const process = spawn('sudo', ['evtest', devicePath], {
            // Ensure the process stays attached to the parent
            detached: false,
            // Pipe the process's stdout to this process
            stdio: ['ignore', 'pipe', 'pipe']
        });
        
        // Add error handling for process startup
        process.on('error', (error) => {
            console.error("Error starting evtest:", error);
            setTimeout(() => {
                console.log("Attempting to restart Bluetooth monitoring...");
                startBluetoothMonitoring();
            }, 10000); // Wait 10 seconds before retrying
        });
        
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
        
        // Log stderr output for debugging
        process.stderr.on('data', (data) => {
            console.error(`evtest stderr: ${data}`);
        });
        
        process.on('close', (code) => {
            console.log(`evtest process ended with code ${code}, restarting...`);
            
            // Delay the restart to avoid rapid cycling
            setTimeout(() => {
                startBluetoothMonitoring();
            }, 5000);
        });
    } catch (err) {
        console.error("Exception in startBluetoothMonitoring:", err);
        
        // Try again after a delay
        setTimeout(() => {
            startBluetoothMonitoring();
        }, 10000);
    }
}

// Initialize the extension
roon.init_services({
    required_services: [RoonApiTransport],
    provided_services: [svc_status]
});

// Load saved configuration
loadConfig();

// Load webhook configuration
loadWebhookConfig();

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

To undo this redirect, use the following commands:

Delete the specific rule:

    sudo iptables -t nat -D PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 3000

And save the setting:
    
    sudo netfilter-persistent save