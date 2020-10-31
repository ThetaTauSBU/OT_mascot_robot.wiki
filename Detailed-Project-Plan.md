## Buckle up fellas because this will be a journey...
The project is broken up into four discrete milestones in order to encapsulate logical chunks of work.
* [Milestone 1: Pi set up](https://github.com/ThetaTauSBU/OT_mascot_robot/wiki/Detailed-Project-Plan#milestone-1-pi-set-up)
* [Milestone 2: Voice Recognition](https://github.com/ThetaTauSBU/OT_mascot_robot/wiki/Detailed-Project-Plan#milestone-2-voice-recognition)
* [Milestone 3: LCD Response](https://github.com/ThetaTauSBU/OT_mascot_robot/wiki/Detailed-Project-Plan#milestone-3-lcd-response)
* [Milestone 4: Face Recognition](https://github.com/ThetaTauSBU/OT_mascot_robot/wiki/Detailed-Project-Plan#milestone-4-face-recognition)
* [Stretch Goal: Motor Implementation](https://github.com/ThetaTauSBU/OT_mascot_robot/wiki/Detailed-Project-Plan#stretch-goal-motor-implementation)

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
TL;DR Here is the work required to complete this milestone:
* Install `voicecommand` onto the Pi
* Verify the installation is working
* Update `voicecommand` config to support use cases specified
* (Bonus) Have `voicecommand` accept either `.wav` or free speech as input.

Thankfully we won't have to do too much coding to implement voice recognition since the voice recognition software is something we'll download from the internet. In order to download the software execute the following commands one after the other:
```
$ wget –-no-check-certificate “http://goo.gl/KrwrBa” -O PiAUISuite.tar.gz
$ tar -xvzf PiAUISuite.tar.gz
$ cd PiAUISuite/Install/
$ sudo ./InstallAUISuite.sh
```
During installation you will be asked questions and respond with y/n. Just press y for all of them. 

You can verify the voice-to-text conversion by running `./speech-recog.sh` in the directory: `/home/pi/PiAUISuite/VoiceCommand` The software is activated to run continuously when you execute the command `sudo voicecommand -c` in the terminal. By default, the keyword used to activate it is "Pi" — only after saying "Pi" while it is listening can you execute the other commands. Change the keyword from "Pi" to "Mascot" for now. You can change the keyword and other voice commands and actions by opening the commands configuration file. To do this, enter the command `voicecommand -e`. Inside this, you can see various options for setting the keyword, the speech response, etc. Please remove the "#" before the lines in the file when changing them.

This isn't required but it'd be a nice quality of life improvement: to test this module without having the device physically present, you will have to record sound bytes in `.wav` format and redirect input into `voicecommand`
## Use Cases to support
1. Identify next event. (ex. "When is the next event?")
2. Identify active member count. (ex. "How many active members?")
3. Tell local weather (ex. "What is the weather?")
4. Tell local time (ex. "What time is it?")
5. Search nearest restaurant (ex. "What is the nearest restaurant?")
6. Identify name of a chair (ex" Who is the current ___ char?")

# Milestone 3: LCD Response
You are in either one of these two situations:
1. [You are in possession of the Pi and are assigned a milestone 3 task](https://github.com/ThetaTauSBU/OT_mascot_robot/wiki/Detailed-Project-Plan#you-are-in-possession-of-the-pi-and-are-assigned-a-milestone-3-task)
2. [You are NOT in possession of the Pi and are assigned a milestone 3 task](https://github.com/ThetaTauSBU/OT_mascot_robot/wiki/Detailed-Project-Plan#you-are-not-in-possession-of-the-pi-and-are-assigned-a-milestone-3-task)

## You are in possession of the Pi and are assigned a milestone 3 task
You have two responsibilities:
1. Implement your feature
2. Integrate and test the feature on the Pi's hardware (including the LCD)

Input should be coming from the microphone on the Pi and output should be sent to the LCD.

## You are NOT in possession of the Pi and are assigned a milestone 3 task
You only have one responsibility:
1. Implement your feature

You do not need to test your code with the Pi's hardware and LCD for obvious reasons. Implementation might be a little sketchy since you do not have a the Pi to provide input to, nor an LCD to provide output. So pretend your feature takes input/output from the command line. Once your PR is approved, the person who is in possession of the Pi will be responsible for integrating what you wrote with the LCD and testing it.

## Fetching a Response
Depending on the use case you are assigned to implement, you may require different data sources:
* Use cases that require Amazon DynamoDB
> * Identify next event. (ex. "When is the next event?")
> * Identify active member count. (ex. "How many active members?")
> * Identify name of a chair (ex" Who is the current ___ char?")

You will have to install aws CLI. In your terminal run the following commands
```
$ curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
$ sudo installer -pkg AWSCLIV2.pkg -target /
```
You will also have to set up the boto3 library. Install it be running
```
$ pip3 install boto3 --user
```
Set up your credentials for AWS by creating a file in the path `~/.aws/credentials` with the contents
```
[default]
aws_access_key_id = YOUR_KEY
aws_secret_access_key = YOUR_SECRET
```
DM Joey for these credentials, they should **NEVER** be pushed to github. Then create another file in the path `~/.aws/config` with the contents
```
[default]
region=us-east-2
```
Run the sample script in `scripts/sample_db.py` and you should see the following outputted if you set everything up correctly.
```
{'Chair': 'none', 'FirstName': 'Anna', 'Active': False, 'LastName': 'Wu', 'Number': Decimal('1')}
```

* Use cases that don't require Amazon DynamoDB
> * Tell local weather (ex. "What is the weather?")
> * Tell local time (ex. "What time is it?")
> * Search nearest restaurant (ex. "What is the nearest restaurant?")

The use cases that depend on Dynamo will require you to write a little database code in python in order to establish a connection to the DB and query it. The use cases that don't have that dependency can ignore any database code. It is up to the discretion of the contributor to figure out ways of fetching responses that don't rely on the DB.
 
# Milestone 4: Face Recognition
Will be updated after 10/14
# Stretch Goal: Motor Implementation
Will be updated after 10/15