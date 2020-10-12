## **DO NOT FOLLOW THESE STEPS YET, THEY STILL NEED TO BE TESTED AND REFINED. FINALIZED ON 10/14 -JOEY**
https://raspberrytips.com/run-raspberry-in-virtual-machine/#Download_Raspbian_image

1. Fork this repo
2. Go to https://github.com/your_username/OT_mascot_robot and hit the green Code button and copy the git URL ![](https://github.com/ThetaTauSBU/OT_mascot_robot/blob/main/wiki_images/clone.png)
3. Run this command in your terminal `$ git clone https://github.com/your_username/OT_mascot_robot.git`
4. Set your upstream to point to the ThetaTauSBU repo `$ git remote add upstream https://github.com/ThetaTauSBU/OT_mascot_robot.git`
5. Create a new branch and push to your local repo. Happy coding!

# Staying up to date
1. Update your local repo to the latest version of main `$ git fetch upstream`
2. Check out your fork's local master branch. `$ git checkout master`
3. Merge the changes from upstream/master into your local master branch. `$ git merge upstream/master`