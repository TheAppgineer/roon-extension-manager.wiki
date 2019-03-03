# Roon Extension Manager
## Introduction
With the release of Roon 1.3 (build 192) the Roon API became available to developers, they can use it for the development of Roon Extensions. The [1.3 Release Notes](https://community.roonlabs.com/t/roon-1-3-is-live/19239) state the following:

<br>

><h3>Roon API (BETA)</h3>
>The Roon API will allow developers to enable:
>
>- Custom volume controls even if the device is not Roon Ready
>- Custom convenience switching/standby can be used even for devices not Roon Ready
>- Display of now-playing data and transport controls
>- Lightweight hierarchical browsing
>- Plugin settings from Roon UI
>
>Roon’s API is still in a pretty early state, but 1.3 contains support for these features and is suitable for experimentation.
>
>We have several exciting integrations planned over the next few months using the API as a jumping off point, and look forward to expanding and improving the Roon API with your feedback. Please try it out and let us know!

<br>

Since that time multiple developers stepped in and released their extensions to the Roon Community. The central place for announcements and discussion is at the [Roon API](https://community.roonlabs.com/c/tinkering/roonapi) subforum.

The biggest issue users ran into is the installation of the extensions. That led to the idea to come up with a repository of community developed extensions and a matching installer.

## What's the goal?
The goal of the project is to make it (much) easier for developers to distribute their extensions and for users to put them into use.

The project consists out of multiple parts, the most important ones being:

### The Extension Repository
The [repository](https://github.com/TheAppgineer/roon-extension-manager/wiki/Extension-Repository) contains the community developed extensions. There are extensions for volume and source control on specific devices, extensions that add playback modes and extensions that expose Roon functionality via web interfaces. New extensions will be added when they arrive, if the author agrees on inclusion.

### The Extension Manager
The Extension Manager is a special extension that allows for the installation of the extensions included in the repository. Via Settings&rightarrow;Extensions within Roon the repository can be viewed and an extension can be selected to perform a certain action on it.

Possible actions are:

* Install
* Update
* Uninstall
* Start
* Restart
* Stop

An image of the Settings screen:<br>
<img src="https://github.com/TheAppgineer/roon-extension-manager-packaging/blob/master/images/roon-extension-manager.jpg" alt="Roon Extension Manager" width="500px"/>

There is also a video on [YouTube](https://www.youtube.com/watch?v=iW1ZNlQr_so)

### The Installation Packages
To simplify [installation](https://github.com/TheAppgineer/roon-extension-manager/wiki/Installation) there are installers available for Windows, there is an installation script for Linux and there is a Docker image. Manual installation is possible on Windows, Linux and Mac OS.

## Status
The project is in active development for quite some time (June 2017) but the developed software is still in beta status, as is the Roon API it depends on (as stated above).

This doesn't mean that it is not usable, it surely is. Developers submitted their extensions to the repository and the number of users that are running the manager and other extensions with good results keeps on growing. The release of the different installers definitely had a positive impact on the usability. Simplifying installation remains an important focus point.

## @ Roon Labs Community
https://community.roonlabs.com/c/tinkering/roonapi

https://community.roonlabs.com/t/roon-extension-manager/26632