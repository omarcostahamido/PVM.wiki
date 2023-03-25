This page will help you connect to a Raspberry Pi from your own laptop. Note that this is about connecting to a Raspberry under the same local network (same WIFI or same router). For instructions on establishing a cloud connection, checkout [RealVNC website](https://help.realvnc.com/hc/en-us/articles/360002249917-VNC-Connect-and-Raspberry-Pi#establishing-a-cloud-connection-0-3) or this entry in [Raspberry Pi Documentation](https://www.raspberrypi.com/documentation/computers/remote-access.html#establishing-a-cloud-connection).

## The intuitive way: using VNC

[VNC](https://en.wikipedia.org/wiki/Virtual_Network_Computing) allows you to control the desktop of a remote machine. **RealVNC** is installed on Raspbian by default, and you could checkout the official Raspberry Pi website for [detailed steps](https://www.raspberrypi.com/documentation/computers/remote-access.html#vnc). This guide should be enough for you. There are only two things that might be tricky, and we will give some instructions below.

### Find the IP Address

If you find it hard to read the output of `ifconfig`, here's a way to get IP address visually. Hover your mouse over the Network icon, and write down the IP address (here it is `192.168.68.101`, ignore the slash `/` and the numbers after it).

![image](https://user-images.githubusercontent.com/34592958/198870301-8366e887-3f55-414f-9605-c5cd65ee6e5e.png)

Alternatively, when you open your VNC Server, you could also see it:

![image](https://user-images.githubusercontent.com/34592958/198871037-78171196-820a-456e-85bf-1c5e3622e0d0.png)

### Open RealVNC Server

If you don't know how to open the VNC Server after reading that guide, go to **Menu > Run**, and then enter "vncserver-x11"

![image](https://user-images.githubusercontent.com/34592958/198871153-a58f9235-a98f-459d-842a-f1af71e43844.png)
![image](https://user-images.githubusercontent.com/34592958/198871194-7d6978b5-6d28-4aad-a7ef-3335da8ecbef.png)

## The command-line way: SSH

Some people might just prefer to use the command-line to run everything. There is a complete step-by-step guide to set up an SSH connection, on the official website. Check it out: [Setting up an SSH Server](https://www.raspberrypi.com/documentation/computers/remote-access.html#ssh). Then, see also our own wiki guide on setting up SSH access with VS Code: [VS Code ssh to Raspberry Pi](https://github.com/omarcostahamido/PVM/wiki/VS-Code-ssh-to-Raspberry-Pi).