## Collecting log files

The Extension Manager has build-in logging functionality to allow the analysis of issues, might they occur. This covers issues in the Extension manager itself but also issues encountered in one of the extensions that were installed via the manager. Each extension has its own log file to simplify the analysis. What follows is a description of the necessary steps to enable logging for one or more extensions.

### The global logging switch

1. Open the ☰→Settings→Extensions in a Roon Remote and then open the Settings of the Extension Manager
2. Expand the Global Settings section and check if Logging is Enabled
3. If it is not Enabled then enable it and press Save (causes a restart)
<br>

> 💡 When logging is no longer necessary it can be disabled for all extensions by disabling it via these Global Settings

### Extension logging

With the global logging enabled, the extensions for which logging is required can now be restarted.

4. Open the extension for which logging has to be activated in the Settings of the Extension Manager
5. Select the Restart (with logging) action from the Action dropdown menu
6. Press the Save button to restart the extension(s)
<br>

> 💡 Repeat step 4 and 5 for each extension that requires logging, restarting extensions will be shown in the Pending Actions list

<br>
<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-extension-manager/images/rem-restart-with-logging.png" alt="Extension Manager logging setup"/>

### The log archive

Use the troublesome extension till the specific issue occurs again, after that a single archive containing all the captured logs can be downloaded.

7. Click the Extension Manager link in the Extensions overview to download the log archive

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-extension-manager/images/rem-log-download.png" alt="Log archive download"/>

8. Share the log archive with the extension developer for further analysis
<br>

> 💡 The log archive is named `extension-logs.tar.gz`, the `tar.gz` format is natively supported on Linux and macOS. On windows you can use the free [7-Zip](https://www.7-zip.org/download.html) tool.