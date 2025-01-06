This page rehashes and expands the vagrant use from this [wiki](https://github.com/mri4all/console/wiki/Setting-Up-the-Dev-Environment)

These installation steps will create a new virtual machine (VM, using VirtualBox) with a Ubuntu OS, install dependencies, based on the virtual scanner tabletop repository. 

If you are new to Vagrant, please see this [explainer video](https://www.youtube.com/watch?v=7DLfOGt8YvA&t=531s) before starting 

### Downloads

1. Download and install vagrant from [here](https://developer.hashicorp.com/vagrant/install?ajs_aid=7864bc42-0569-460f-8440-cf18d3355d73&product_intent=vagrant) for your operating system.

2. Download and install virtualbox from [here](https://www.virtualbox.org/wiki/Downloads) for your operating system. 

3. Download the `Installation` folder from the vstabletop repository from [here](https://github.com/imr-framework/vs-tabletop/tree/main/installation). It should have the `Vagrantfile` and the `install.sh` scripts. These are used to setup the virtual machine and provision it for running or developing the vstabletop games.

### 

4. Save the `Installation` folder under a new folder called `games`. For example, 
![image](https://github.com/imr-framework/vs-tabletop/assets/30870273/4f9a7ee8-0417-4ac7-a547-02f86448df8a)

5. CD into the `Installation` folder and run `vagrant up`. This should install the chosen Ubuntu OS from the repositories of virtual machines from Vagrant. This will take a few minutes, depending on your internet speed! Do NOT close any small window that represents the VM box. You will need it later
![image](https://github.com/imr-framework/vs-tabletop/assets/30870273/377e68c5-19c6-47b0-ac2b-7b047c4f160a)

It does the following:
i. Configure VM
ii. Install packages for Ubuntu
iii. Clone the vstabletop repository from main (latest). 

CUSTOM - DO NOT TRY IF NEW TO VAGRANT:
a) If you do not want the latest, you can edit the `install.sh` script line 76 to make it point to a release you choose.
`sudo su $VS_USER -c "git clone https://github.com/imr-framework/vs-tabletop vs-tabletop-main" '

b)If you want to try another OS like Centos or Windows Server, please visit [here](https://app.vagrantup.com/boxes/search). The dependencies for operating systems other than MacOS, Windows 10, and Ubuntu have NOT been tested. 

6. Once it is successfully installed, then you should see `Installation complete` message.


7. ssh into the VM using the command: `vagrant ssh`. The output should look like this: 
![image](https://github.com/imr-framework/vs-tabletop/assets/30870273/acfd19ab-810b-47fa-bb52-c5b4d23ac014)

8. CD into the vstabletop-main folder using: `cd /opt/games/vs-tabletop-main/`

9. Activate the virtual environment using: `source ../env/bin/activate`

10. Run the app.py to start the vstabletop games `python3 ./vstabletop/main/app.py`

11. The output should look like below:
![image](https://github.com/imr-framework/vs-tabletop/assets/30870273/0c7686f8-2d9b-4c65-b968-cfda8895a408)

12. Now, login to the VM directly using the small window that would have come up during the `vagrant up` command
![image](https://github.com/imr-framework/vs-tabletop/assets/30870273/b820b0f0-8e28-4322-be11-160c8192b060)

13. Username: vagrant
Password:vagrant

14. Then, start the xserver using the command: `startx`
![image](https://github.com/imr-framework/vs-tabletop/assets/30870273/2b28ab18-4b69-4b7a-bba3-760db08bf5e3)

15. This should launch the desktop like below. Expand the desktop to full screen
![image](https://github.com/imr-framework/vs-tabletop/assets/30870273/b5a39cd3-4a52-46b6-a5b9-a21a05e4c7a8)

16. Launch firefox (installed during the provisioning of the VM already, so it should be there, no need to install). Use the search button (looking glass at the bottom to search for firefox)
![image](https://github.com/imr-framework/vs-tabletop/assets/30870273/14e361ec-25f9-49b5-bff9-a16ce0f9b78d)

17. In the address bar, type: `http://0.0.0.0:5000`. It should bring up the vstabletop games welcome screen like below
![image](https://github.com/imr-framework/vs-tabletop/assets/30870273/ca4f9530-dd1d-4bc8-9b5a-3a78336de4dc)

18. Login with the [admin credentials](https://github.com/imr-framework/vs-tabletop/blob/main/README.md) or create your new user
![image](https://github.com/imr-framework/vs-tabletop/assets/30870273/80a95f2c-e788-4bf8-859f-e171bbb77b23)

19. You are all set! You should see the games page once you login
![image](https://github.com/imr-framework/vs-tabletop/assets/30870273/eb4533c2-1a56-4f48-8515-3a42f3a4250a)

20. If you would like to use this setup for coding, please install VS code from [here](https://code.visualstudio.com/download). Follow instructions [here](https://medium.com/@lopezgand/connect-visual-studio-code-with-vagrant-in-your-local-machine-24903fb4a9de) to set it up.
If there are any issues, please report. The authors are more than happy to support or extend the wiki to support VS code or [Pycharm](https://www.jetbrains.com/help/pycharm/vagrant.html).  

If you have trouble logging into VS code on the VM, check if you are missing the "private_key" file under .vagrant/machines/default/virtualbox/ If yes, then use the private_key in the installation folder.

21. If you need to push changes to the GitHub repo, please fork and PR. If you are a contributor already, then you need to let the VM know your Git credentials, before pushing:

`git config --global user.name "Your Name"`

`git config --global user.email "youremail@yourdomain.com"`






