# Pre-flight

## Checklist

### Physical
* Frame is stable
* Motors and ESC are properly attached
* Receiver properly connected to erle-brain
* Battery properly mounted and fully charged
* GPS and camera are properly mounted and stable
* Propellers are properly attached
* Safety rope (if needed) is properly attached 
* There are no loose wiring

### Connections
* All inputs from the controller knobs and switches are received and processed by erle-brain
* APM can connect to erle-brain, directly or via mavproxy
* All parameters from erle-brain have been downloaded to APM (Initial Setup) tab

### Failsafes
* Battery failsafe is set
* Radio failsafe is set
* RTL altitude set to 5 meters


# In-flight
* Don't panic
* Maintain proper orientation relative to the drone
* There are no people near the area
* Set mode to LAND when out of control

# Post-flight
* Use `srgbot-poweroff.sh` to shut down erle-brain before cutting down power
* Download logs (using `srgbot-log-download.sh`)






