This page rehashes and expands the vagrant use from this [wiki](https://github.com/mri4all/console/wiki/Setting-Up-the-Dev-Environment)

These installation steps will create a new virtual machine (using VirtualBox) with a Ubuntu OS, install dependencies, based on the virtual scanner tabletop repository. 

If you are new to Vagrant, please see this [explainer video](https://www.youtube.com/watch?v=7DLfOGt8YvA&t=531s) before starting 

### Downloads

1. Download and install vagrant from [here](https://developer.hashicorp.com/vagrant/install?ajs_aid=7864bc42-0569-460f-8440-cf18d3355d73&product_intent=vagrant) for your operating system.

2. Download and install virtualbox from [here](https://www.virtualbox.org/wiki/Downloads) for your operating system. 

3. Download the `Installation` folder from the vstabletop repository from [here](https://github.com/imr-framework/vs-tabletop/tree/main/installation). It should have the `Vagrantfile` and the `install.sh` scripts. These are used to setup the virtual machine and provision it for running or developing the vstabletop games.

### 

4. Save the `Installation` folder under a new folder called `games`. For example, 
![image](https://github.com/imr-framework/vs-tabletop/assets/30870273/4f9a7ee8-0417-4ac7-a547-02f86448df8a)

5. CD into the `Installation` folder and run `vagrant up`. This should install the chosen Ubuntu OS from the repositories of virtual machines from Vagrant. This will take a few minutes, depending on your internet speed! 

![image](https://github.com/imr-framework/vs-tabletop/assets/30870273/377e68c5-19c6-47b0-ac2b-7b047c4f160a)

It does the following:
i. Configure VM
ii. Install packages for Ubuntu
iii. Clone the vstabletop repository from main (latest). 

CUSTOM - DO NOT TRY IF NEW TO VAGRANT:
a) If you do not want the latest, you can edit the `install.sh` script line 76 to make it point to a release you choose.
`sudo su $VS_USER -c "git clone https://github.com/imr-framework/vs-tabletop vs-tabletop-main" '

b)If you want to try another OS like Centos or Windows Server, please visit [here](https://app.vagrantup.com/boxes/search). The dependencies for operating systems other than MacOS, Windows 10, and Ubuntu have NOT been tested. 

6. 


