## VM Setup Instructions

### Download and Install VirtualBox

1. Go to the [VirtualBox Download Page](https://www.virtualbox.org/wiki/Downloads) and download the VirtualBox package for your platform and the VirtualBox Extension Pack.<br>

2. Install the VirtualBox package first followed by the VirtualBox Extension Pack.<br>

3. Next download the [DietPi VirtualBox image](https://dietpi.com/downloads/images/DietPi_VirtualBox-x86_64-Bullseye.7z) and extract the `DietPi_VirtualBox-x86_64-Bullseye.ova` file from the 7zip file.

### Import the DietPi Virtual Machine
4. Start VirtualBox and select Import Appliance... from the File menu:<br>

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-extension-manager/images/dietpi-vm/01-import.png" alt="Import" width="600px"/><br><br>

5. Select the Browse button, right from the file input field, and select the `DietPi_VirtualBox-x86_64-Bullseye.ova` file:<br>

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-extension-manager/images/dietpi-vm/02-appliance.png" alt="Select Appliance" width="600px"/><br><br>

6. Select the Next button to get to the Appliance settings. The default settings are fine, select the Import button to create the virtual machine:<br>

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-extension-manager/images/dietpi-vm/03-settings.png" alt="Create Appliance" width="600px"/><br><br>

### Adjust the Settings
7. In the left pane of the VirtualBox Manager you should now see a VM named DietPi_VirtualBox-x86_64-Bullseye. Select it and then select the Settings button in the toolbar:<br>

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-extension-manager/images/dietpi-vm/04-toolbar-settings.png" alt="Settings" width="600px"/><br><br>

8. Select USB in the pane at the left and select USB 2.0 from the list:<br>

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-extension-manager/images/dietpi-vm/05-usb2.png" alt="USB 2.0" width="600px"/><br><br>

9. Select the Add device button from the list at the right and select the USB devices you want to have available within the VM (e.g. an optical drive):<br>

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-extension-manager/images/dietpi-vm/06-optical-drive.png" alt="USB 2.0" width="600px"/><br><br>

10. Select OK to close the Settings window.

<br>

>ℹ️ If you don't want the mouse pointer captured when you click the DietPi window then you can disable it by running the following in a Command window:

    "\Program Files\Oracle\VirtualBox\VBoxManage.exe" setextradata DietPi_VirtualBox-x86_64-Bullseye GUI/MouseCapturePolicy Disabled

### Start the Virtual Machine
11. Select the Start button in the toolbar to start the DietPi VM:<br>

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-extension-manager/images/dietpi-vm/07-toolbar-start.png" alt="Start VM" width="600px"/><br><br>

12. Wait till the scrolling messages stop and you are asked to log in

13. Now follow the [DietPi Setup Instructions](https://github.com/TheAppgineer/roon-extension-manager/wiki/DietPi-Setup-Instructions#step-3-install-the-roon-extension-manager)

