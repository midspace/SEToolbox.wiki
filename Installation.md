## Download
Download the latest from the [releases](../releases/latest) page.<br/>
You have a choice of either a Windows .MSI installer, or a .Zip archive.

## Installing

### Install from .MSI
1. Run the SEToolbox-xx.xxx.xxx.x-en.msi by double clicking on it.
1. Follow the prompts.
1. Accept the EULA, which is a standard Common Public Licence.
1. Specify a location to install, or leave it as the default location.
1. And Install.
1. Press Yes when the User Account Control prompts you.
1. When it has completed installation, click Finish.
1. To start, from the Start menu, navigate to "All Programs", "MidSpace", "SEToolbox", "Space Engineers Toolbox".
1. Or from Windows 8, type SEToolbox.

### Install from .ZIP

1. Extract the SEToolbox-xx.xxx.xxx.x.zip file to a location of your choosing. This location should not be the same place as the existing Space Engineers application.
1. To start, double click the "SEToolbox.exe"


## Running Space Engineers Toolbox the first time
1. From the Start menu, you will find the Space Engineers toolbox in the following location.
![](http://i.imgur.com/mzYoVaz.png)
1. After starting it, a brief splash image will appear.
1. SEToolbox will automatically locate the installation of Space Engineers during this time.
1. If SEToolbox does not locate Space Engineers, it will pop up with the following dialog. Simply browse to the location of your Space Engineers installation. Once it is validated, press continue and the Space Engineers Toolbox will finish loading.
![](http://i.imgur.com/vHx0g74.png)<br/>
Specify the correct directory appropriate for your Windows System.<br/>
  * If you are running Windows **32 bit**, then make sure to choose the **'Bin' path**.  
  * If you are running Windows **64 bit**, then make sure to choose the **'Bin64' path**.  
	SEToolbox should not have to ask you again, unless you move the game, or Keen Software House change the layout of 	the Space Engineers directories (Which in all likelihood will require a new release of SEToolbox).
1. Once your press continue, you will be prompted with a warning. This warning will appear every time there is a change to Space Engineers, as it will need to copy the required files to it's own installation directory, which requires UAC permission.
![](http://i.imgur.com/sM8E2Zm.png)
1. Once you confirm UAC for the SEToolboxUpdate.exe, it will copy the required files from Space Engineers and run.<br/>
![](http://i.imgur.com/CDW8yTQ.png)
1. Once complete, SEToolbox will automatically start up.

## Install issues

### The shortcut is missing, or the application does not start
If you believe there is an issue with installation, you can repair your install by running the SEToolboxSetup.MSI again, and selecting the "Repair" option when prompted. Remember to press Yes when the User Account Control prompts you.

### The application has started but it is not on my primary monitor
Any settings like the start up location on screen, or the stored location of Space Engineers can be reset when you start SEToolbox, simply by holding down the `SHIFT` key as you start up.

### "Installation directory must be on local a hard Drive"
Windows error: "Installation directory must be on a local drive"  
This can happen on some Windows machines. To work around this, try executing the installer from an elevated command prompt:

1. Open an elevated command prompt using one of the techniques on this page.
1. cd to the folder containing the installer.
1. Run the installer using msiexec, e.g.
`msiexec /i "SEToolboxSetup-01.120.006.1-en.msi"`

### "threw an exception. ---> System.BadImageFormatException"
If you see the words `BadImage` or `BadImageFormatException` when starting SEToolbox, this is because you have not correctly specified the path for the Space Engineers game files when [running SEToolbox for the first time].(https://github.com/midspace/SEToolbox/wiki/Installation/_edit#running-space-engineers-toolbox-the-first-time).

To fix this, you must close the SEToolbox dialog, and start it again while holding down the `SHIFT` key.<br/>
The dialog should appear during startup. You *must* specify the correct directory appropriate for your Windows System.<br/>
* If you are running Windows **32 bit**, then make sure to choose the **'Bin' path**.<br/>
* If you are running Windows **64 bit**, then make sure to choose the **'Bin64' path**.<br/>
![](http://i.imgur.com/vHx0g74.png)


## Uninstalling

### Uninstall from .MSI
1. Navigate to Control Panel, Programs and Features.
1. Search for "Space Engineers Toolbox".
1. Select it, and press "Uninstall".
1. Press Yes when the User Account Control prompts you.
1. When it has completed uninstall, click Finish.

#### Alternative Uninstall from .MSI
1. Run the SEToolbox-xx.xxx.xxx.x-en.msi by double clicking on it.
1. At the prompt, select "Remove".
1. Press Yes when the User Account Control prompts you.
1. When it has completed uninstall, click Finish.

*Next page: [Features](./Features)*