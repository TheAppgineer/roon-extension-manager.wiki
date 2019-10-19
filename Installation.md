The Roon Extension Manager can be installed on a variety of platforms, this page contains detailed installation instructions for:

<br>

[<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-extension-manager/images/dietpi-logo.jpg" alt="DietPi Logo" width="80px"/>](#dietpi--v610)&ensp;&ensp;&ensp;&ensp;
[<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-extension-manager/images/sgc-logo.png" alt="Small Green Computer Logo" width="80px"/>](#sonictransporter-sonicorbiter-os--27)&ensp;&ensp;&ensp;&ensp;
[<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-extension-manager/images/linux-logo.png" alt="Linux Logo" width="80px"/>](#linux)&ensp;&ensp;&ensp;&ensp;
[<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-extension-manager/images/docker-logo.png" alt="Docker Logo" width="80px"/>](#docker)&ensp;&ensp;&ensp;&ensp;
[<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-extension-manager/images/windows10-logo.png" alt="Windows 10 Logo" width="80px"/>](#windows)&ensp;&ensp;&ensp;&ensp;
[<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-extension-manager/images/macosx-logo.png" alt="macOS X Logo" width="80px"/>](#macos)

<br>

After installation the Extension Manager should show up in Roon, it can be accessed via Settings&rightarrow;Extensions.

The figure below shows instances of the Roon Extension Manager running on different platforms:
<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-extension-manager/images/rem-instances.png" alt="Instances" width="650px"/>

## Ready-to-Go Integrations
Some devices and distributions come with the Roon Extension Manager already included, for these it is just a matter of enabling it and you are ready to go. The applicable products are:

### [DietPi](https://dietpi.com/) (&ge; v6.10)
Installation can be performed via the `dietpi-software` installer. The Extension Manager can be found in the 'Media Systems' group within 'Software Optimized'. It is strongly advised to also install Docker, which can be found in the 'System Security' group within 'Software Optimized'.

Alternatively, you can install from the command line:

    dietpi-software install 86 162

_Tip: Also install Docker to ensure that the full set of extensions becomes available._

_Tip: An installation video is available on [YouTube](https://www.youtube.com/watch?v=vcRn0NqZ_QI)_

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-extension-manager/images/dietpi.png" alt="DietPi Installation"/>

#### @ Roon Labs Community
https://community.roonlabs.com/t/roon-extension-manager-now-included-in-dietpi-v6-10/45514

### [sonicTransporter](https://sonictransporter.com) (Sonicorbiter OS &ge; 2.7)
Installation can be performed via the software manager icon in the web interface. Select Available Apps and click on Roon Extension Manager.

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-extension-manager/images/rem-on-sonictransporter.png" alt="sonicTransporter Installation" width="700px"/>

#### @ Roon Labs Community
https://community.roonlabs.com/t/roon-extension-manager-on-sonictransporter/69933

## Linux
### Using the Setup Script (Recommended)
#### Install
The Setup Script performs a prerequisite check, installs the Extension Manager and sets up a systemd service. It has to be run with administrator privileges. If you run it as a normal user with sudo (recommended), the service will run as that user. Installation is done in the home directory of the user.

The script is pretty basic and has limited error handling. It is used successfully on Fedora, Arch Linux and DietPi but should work an other distros as well.

- Download the [Setup Script](https://raw.githubusercontent.com/TheAppgineer/roon-extension-manager-packaging/master/linux/setup.sh)

- Set the execute permission for the Setup Script:

  `chmod +x /path/to/file/setup.sh`

- Run the Setup Script

  `sudo /path/to/file/setup.sh`

#### Uninstall
- Download the [Setup Script](https://raw.githubusercontent.com/TheAppgineer/roon-extension-manager-packaging/master/linux/setup.sh)

- Set the execute permission for the Setup Script:

  `chmod +x /path/to/file/setup.sh`

- Run the Setup Script with the `--uninstall` option

  `sudo /path/to/file/setup.sh --uninstall`

#### @ Roon Labs Community
https://community.roonlabs.com/t/howto-install-roon-extension-manager-on-linux/37974

### Manual Installation
Follow the generic installation instructions of the [README](https://github.com/TheAppgineer/roon-extension-manager/blob/master/README.md) file.

#### Setting up the updater
- Change directory:

  `cd ~/.RoonExtensions/lib`

- Install the updater via npm:

  `npm install -g https://github.com/TheAppgineer/roon-extension-manager-updater.git`

- Download the shell script:

  `curl -O https://raw.githubusercontent.com/TheAppgineer/roon-extension-manager-packaging/master/linux/roon-extension-manager.sh`

- Set the execute permission for the shell script:

  `chmod +x roon-extension-manager.sh`

#### Setting up a systemd service
Follow these steps to run the Extension Manager as a systemd service:

- Set up the [updater](#setting-up-the-updater)

- Download the [service file](https://raw.githubusercontent.com/TheAppgineer/roon-extension-manager-packaging/master/linux/roon-extension-manager.service) and change the paths in the `WorkingDirectory` and `ExecStart` field to the location of the shell script as setup in the previous step (use the absolute path here).

- Change the `User` field to the user name you use to run the Extension Manager. Make sure that the service file and shell script can be accessed by this user.

- Move the modified service file to the systemd location (check your distribution documentation for the right location):

  `sudo mv roon-extension-manager.service /etc/systemd/system/`

- Reload systemd:

  `sudo systemctl daemon-reload`

- Start the service, the Extension Manager should now show up in the Roon UI (Settings->Extensions):

  `sudo systemctl start roon-extension-manager`

- Enable the service if you want it to auto start at system boot:

  `sudo systemctl enable roon-extension-manager`

- View the status of the service by issuing the status command:

  `systemctl status roon-extension-manager`

## Docker
Docker containers can be run on the more powerful Synology or QNAP devices, on a Linux PC by installing the [Docker Community Edition](https://www.docker.com/community-edition), or on an ARM Single Board Computer (e.g. Raspberry Pi 2) running Raspbian or DietPi.

The Docker image can be found on [DockerHub](https://hub.docker.com/r/theappgineer/roon-extension-manager), setup instructions are there as well.

#### @ Roon Labs Community
https://community.roonlabs.com/t/docker-image-for-roon-extension-manager/44456

Synology specifics: https://community.roonlabs.com/t/docker-image-for-roon-extension-manager/44456/6<br>
QNAP specifics: https://community.roonlabs.com/t/extension-manager-dissapearing/50596/2

## Windows
### Install
Windows installers, in both 32 bits and 64 bits, can be downloaded from the [latest releases](https://github.com/TheAppgineer/roon-extension-manager-packaging/releases/latest) page. Please also read the information below the download links.

The provided installer installs the Roon Extension Manager as a Windows service. Once running, you can install and uninstall extensions from within the Roon UI. Select Settings&rightarrow;Extensions from the "hamburger menu" in the upper left corner and select the Extension Manager.

The service takes care that the Extension Manager starts when Windows starts, it is not necessary to login for the service to run.

Run the installer as administrator, this is required for setting-up the service.

There is a video of the installation process on [YouTube](https://youtu.be/BwY8TQMlLT4)

### Uninstall / Prepare for Re-install
To uninstall the Extension Manager or prepare for a re-install, take the following steps:

- Type `services` in the Windows search bar and open the Services application
- Select the Roon Extension Manager in the list and stop it
- Type `cmd` in the Windows search bar, right click the Command Prompt application and select Run as administrator.
- Answer the allow changes prompt with Yes
- Uninstall the service by entering: `sc delete roon-extension-manager`
- Type `uninstall a program` in the Windows search bar and select Uninstall a program
- Uninstall Node.js and Git
- Type `%appData%` in the Windows search bar and press Enter
- Delete the RoonExtensions folder
- Delete the npm-cache folder
- Type `env` in the Windows search bar and select Edit the system environment variables
- Select the Environment Variables... button
- Select NPM_CONFIG_PREFIX in the System variables section and press Delete
- Restart the system

#### @ Roon Labs Community
https://community.roonlabs.com/t/howto-install-extensions-on-windows-in-three-easy-steps/29783

## macOS
Follow the generic installation instructions of the [README](https://github.com/TheAppgineer/roon-extension-manager/blob/master/README.md) file.

### Auto starting at login using Automator
- Set up the [updater](#setting-up-the-updater)

- Launch Automator

- Select `New Document`

- Choose document type `Application`

- Scroll down the list of available Actions and double click `Run Shell Script`

- Paste into text input window:
  ```
  export PATH=/usr/local/bin/:$PATH
  cd ~/.RoonExtensions/lib
  while true; do ./roon-extension-manager.sh; done
  ```
- Save

- Open `System Preferences` -> `Users & Groups` and select your user.

- Click `Login Items`, click + and navigate to where your new application is saved.

#### @ Roon Labs Community
https://community.roonlabs.com/t/howto-install-roon-extension-manager-on-macos/38864