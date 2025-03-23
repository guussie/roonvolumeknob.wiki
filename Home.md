Welcome to the roonvolumeknob wiki!


This wiki explains the process of using the Fosi Audio VOL20 Bluetooth knob to control volume for a specific Roon Zone.

The Roon Zone can be selected through a simple web interface.

This application is implemented on a Raspberry Pi 4, using the RPi Bluetooth interface.


    mkdir ~/roon-volume-control
    cd ~/roon-volume-control
    nano app.js

Paste the code below:

    const RoonApi = require("node-roon-api");
    const RoonApiSettings = require("node-roon-api-settings");
    const RoonApiStatus = require("node-roon-api-status");
    const RoonApiTransport = require("node-roon-api-transport");
    const express = require('express');
    const bodyParser = require('body-parser');
    const { spawn } = require('child_process');
    
    // Global variables
    let roon = null;
    let roonCore = null;
    let transport = null;
    let zoneList = {};
    let selectedZone = null;
    let selectedOutput = null;
    let currentVolume = 50;
    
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
        } else {
            selectedZone = null;
            selectedOutput = null;
            svc_status.set_status("No zone selected", false);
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
    
    // Start the app
    app.listen(PORT, () => {
        console.log(`Web interface running at http://localhost:${PORT}`);
    });

    // Start Roon discovery
    roon.start_discovery();
    
    // Start Bluetooth monitoring
    startBluetoothMonitoring();
    
    console.log("Roon Bluetooth Volume Control started!");