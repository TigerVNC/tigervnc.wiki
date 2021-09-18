To get autostart for `x0vncserver`, you need to prepare a start script and a systemd unit.

### Start script
Create a file with path `/usr/local/bin/x0vnc.sh`.

```bash
#! /bin/bash

# Export an environment variable of the display manager
export XAUTHORITY="/var/run/lightdm/root/:0"

# Start the VNC server for :0 display in background
(/usr/bin/x0vncserver -display :0 -SecurityTypes None) &

# Provide clean exit code for the service
exit 0
```

### Systemd service unit
Create a file with path `/etc/systemd/system/x0vncserver.service`.

```ini
[Unit]
Description=Remote desktop service (VNC) for :0 display

# Require start of
Requires=display-manager.service

# Wait for
After=network-online.target
After=display-manager.service

[Service]
Type=forking

# Start command
ExecStart=/usr/local/bin/x0vnc.sh

# Restart service after session log out
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### Check out work of script
Give permissions for an execution

`sudo chmod u+x /usr/local/bin/x0vnc.sh`

Launch the script

`sudo /usr/local/bin/x0vnc.sh`

Try to connect via VNC. No password is required.

### Check out work of systemd unit
```
sudo systemctl daemon-reload
sudo systemctl start x0vncserver.service
sudo systemctl status x0vncserver.service
```
### Enable autostart
```
sudo systemctl enable x0vncserver.service
```
### Stop service/disable autostart
```
sudo systemctl stop x0vncserver.service
sudo systemctl disable x0vncserver.service
```