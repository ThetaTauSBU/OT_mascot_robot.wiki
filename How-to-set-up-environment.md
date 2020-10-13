## Raspberry Pi VM set up
Follow the steps here for "Run Raspberry Pi on VirtualBox"
https://raspberrytips.com/run-raspberry-in-virtual-machine/#Download_Raspbian_image

## **IF YOU ARE ON MACOS**

When you try to boot raspbian on virtualbox and virtualbox crashes, go to your terminal and run `$ sudo virtualbox`
From now on this is the only way you should access virtualbox and the raspbian vm.

## Setting up the Repo
Once you are on the Pi image on VirtualBox follow these steps:
1. Fork this repo
2. Go to https://github.com/your_username/OT_mascot_robot and hit the green Code button and copy the git URL ![](https://github.com/ThetaTauSBU/OT_mascot_robot/blob/main/wiki_images/clone.png)
3. Run this command in your terminal `$ git clone https://github.com/your_username/OT_mascot_robot.git`
4. cd into your clone of the repo
5. Set your upstream to point to the ThetaTauSBU repo `$ git remote add upstream https://github.com/ThetaTauSBU/OT_mascot_robot.git`
6. Create a new branch and push to your local repo. Happy coding!

# Staying up to date
1. Update your local repo to the latest version of main `$ git fetch upstream`
2. Check out your fork's local master branch. `$ git checkout main`
3. Merge the changes from upstream/master into your local master branch or feature branch. `$ git pull upstream/main`