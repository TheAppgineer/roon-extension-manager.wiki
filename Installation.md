## Preinstalled
Although there are plans for it, there are currently no devices that come with the Roon Extension Manager preinstalled. If this changes you will read it here.

## Windows
Windows installers, in both 32 bits and 64 bits, are available for download.

#### @ Roon Labs Community
https://community.roonlabs.com/t/howto-install-extensions-on-windows-in-three-easy-steps/29783

## Linux
Follow the generic installation instructions of the [README](https://github.com/TheAppgineer/roon-extension-manager/blob/master/README.md) file.

### Setting up a systemd service
Follow these steps to run the Extension Manager as a systemd service:

- Install the updater via npm:

  `npm install -g https://github.com/TheAppgineer/roon-extension-manager-updater.git`

- Download this [shell script](https://raw.githubusercontent.com/TheAppgineer/roon-extension-manager-packaging/master/linux/roon-extension-manager.sh) and save it in the `lib/` subdirectory of the global installation directory you setup previously (e.g. ~/.RoonExtensions/lib).

- Set the execute permission for the shell script:

  `chmod +x /path/to/file/roon-extension-manager.sh`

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

## MAC
Follow the instructions in the [README](https://github.com/TheAppgineer/roon-extension-manager/blob/master/README.md) file.