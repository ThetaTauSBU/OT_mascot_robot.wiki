## Buckle up fellas because this will be a journey...
The project is broken up into five discrete milestones in order to encapsulate logical chunks of work.
* Milestone 1: Pi set up
* Milestone 2: Voice Recognition
* Milestone 3: LCD Response
* Milestone 3: Face Recognition
* Milestone 4: Motor Implementation

# Milestone 1: Pi set up
TL;DR Here is the work required to complete this milestone:
* Install Raspbian stretch OS onto the Raspberry Pi (requires you to have the physical device)
* Verify OS installation is working
* Make the Raspberry Pi SSH-able
* Verify contributors can SSH onto the Pi

## OS Installation & Verification
There won't be much coding for this milestone since it is more focused towards set up. Majority of the work will be done by whoever has the physical device in their possession. In order for our programs to execute on the Pi, an OS must be installed so that we can have an execution environment similar to your command line.

We can verify the OS is installed correctly by plugging in the Pi to a keyboard and monitor. A command line interface should be displayed. The default credentials are

username: pi

password: raspberry

Once you are in play with some bash commands (`clear`, `ls -la`, `echo hello`, `cd /`). Verify you can use the command `ifconfig`, `python3`, and `pip`

## Making the Pi SSH-able
Aight. This is gunna get really wild. Depending on how painful this task is, we might just turn to alternate solutions. This task is highly dependent on the type of router the Pi is connected to, and the ISP. Generally what needs to be done here is to set up port forwarding at port 22. Here is an abstraction of the steps needed:

1. Connect to the router's settings page by putting the router's local IP address into the web browser on a PC. The local IP is usually either 192.168.0.1, or 192.168.0.0, depending on the brand of the router. It will ask you for a username and password, and unless you changed it, it's usually admin (username) and password (password), or admin and admin.

2. Click on the LAN setup tab (might be called something else on yours), go to address reservation and reserve an IP address for the Pi so that every time it connects to the router, it will never change the IP (you'll see why it's important later)

3. Go to the "Port Forwarding" tab (usually under advance settings), and set it up so whenever an outside device tries to connect to the router at port 22, it would send it to the IP of the Pi (this is why I reserved the IP for the Pi in the previous step, so it would always send to the right IP).

If you want to connect to the Pi via Putty from outside the LAN, instead of connecting to the Pi's IP, you have to connect to your router's outside IP. You can find this by going to that router settings page we went to before, and looking under "Router Status" (Make sure you're still connecting to port 22 in Putty, by the way)

Also note, every time you turn on and off the router, it will change its outside IP address, so you'll have to and find it every time you plug it in again.

We will verify completion of this step by having every contributor SSH into the Pi.

# Milestone 2: Voice Recognition
# Milestone 3: LCD Response
# Milestone 4: Face Recognition
Will be updated after 10/13
# Milestone 5: Motor Implementation
Will be updated after 10/14