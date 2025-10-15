# 🔒 SSH to the Raspberry Pi
-- WIP


***
<br>
<br>


# 🖥️ Connecting to RPi via VNC
Step 1: Enable VNC on the Raspberry Pi
- Open a terminal on your Pi, or use the desktop interface.

- Run the Raspberry Pi configuration tool:
```
sudo raspi-config
```

- Navigate:
   - Interface Options → VNC → Yes

- Exit raspi-config and reboot if prompted:
```
sudo reboot
```

Step 2: Check the RPi IP address
- In a terminal, type:
```
hostname -I
```
-This will give you an IP address like 192.168.1.42

Step 3: Install VNC Viewer on your computer
- Download VNC Viewer for your OS (Windows, macOS, Linux) from https://www.realvnc.com/en/connect/download/viewer/
- Install it.

Step 4: Connect to your Raspberry Pi
- Open VNC Viewer on your computer.
- In the VNC Server field, type the IP address from Step 2, e.g., 192.168.1.42
- Click Connect.
- Enter your Raspberry Pi username and password (default: pi / raspberry unless changed).

You should now see your Raspberry Pi desktop remotely.

Step 5 (Optional): Set a Static IP
- For easier repeated connections, configure a static IP for your Raspberry Pi in your router, so it doesn’t change after reboot.

Tip: Make sure your Pi and computer are on the same network. To connect over the internet, you’d need port forwarding or RealVNC’s cloud service or you can use the new Raspberry pi Connect feature.

