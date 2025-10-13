# VNC (raspberry pi remote)
Step 1: Enable VNC on the Raspberry Pi
1. Open a terminal on your Pi, or use the desktop interface.
2. Run the Raspberry Pi configuration tool:
   ```bash
   sudo raspi-config
   ```
Navigate:

```graphql
Copy code
Interface Options → VNC → Yes
Exit raspi-config and reboot if prompted:
```
```bash
sudo reboot
```
Step 2: Check the Raspberry Pi IP address
In a terminal, type:

```bash
hostname -I
```
This will give you an IP address like 192.168.1.42.

Step 3: Install VNC Viewer on your computer
Download VNC Viewer for your OS (Windows, macOS, Linux).

Install it.

Step 4: Connect to your Raspberry Pi
Open VNC Viewer on your computer.

In the VNC Server field, type the IP address from Step 2, e.g.:

Copy code
192.168.1.42
Click Connect.

Enter your Raspberry Pi username and password (default: pi / raspberry unless changed).

You should now see your Raspberry Pi desktop remotely.

Step 5 (Optional): Set a Static IP
For easier repeated connections, configure a static IP for your Raspberry Pi in your router, so it doesn’t change after reboot.

Tip: Make sure your Pi and computer are on the same network. To connect over the internet, you’d need port forwarding or RealVNC’s cloud service.