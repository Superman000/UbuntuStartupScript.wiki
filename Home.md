Welcome to the UbuntuStartupScript wiki!

This script has been tested on Ubuntu 16.04 LTS.

This startup bash script performs the following functions:
* Installs Google Chrome and removes Mozilla Firefox
* Installs VLC
* Installs notepadqq (Similar to Notepad++ available on Windows platforms)
* Creates and configures a shared folder called 'SharedFolder' in the /home/<username>/Documents/ directory (This folder has read/write permissions over a Windows network. Note that the script will ask for an SMB password. Enter a password of your choice - this will be used to authenticate you, along with your Ubuntu username, when accessing the folder from Windows)
* Installs and configures an instance of Serviio DLNA media server (You will need to specify the shared folder created previously, or any other folder, as the location from which you want to stream media by using the Serviio GUI - the Serviio GUI will be opened when the script has completed executing)
* Installs Teamviewer
* Updates the default download location for Transmission bit torrent client to the shared folder
* Installs the latest version of base R along with version 0.99.902 (x64) of Rstudio

**Usage instructions**

Start by installing git

sudo apt-get install git

In order to clone the repository on your local machine, run the following command from the Ubuntu terminal:

git clone https://github.com/Superman000/UbuntuStartupScript.git

Change your directory by running:

cd ./UbuntuStartupScript

Finally, the script can be run by executing the following command:

bash StartupScript.sh