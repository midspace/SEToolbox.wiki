## The following are current known issues in SEToolbox:

### Asteroids
~~The current Asteroid file format does not work. Please read the following document on the [New Asteroid file format](New-Asteroid-file-format) for a work around.~~<br/>
As of Apr 7 2018, release [v1.186.500.2](https://github.com/midspace/SEToolbox/releases/tag/v1.186.500.2) has enabled the viewing and edited of asteroid materials again.


### Avast Antivirus / SEToolbox frozen on startup
It's come to our attention since version 1.126, that upon launching SEToolbox with the Avast free Antivirus installed, will cause SEToolbox to freeze, and Avast to uses 100% CPU.<br/>
I would not recommend disabling your antivirus software, but you can instruct Avast it ignore SEToolbox by adding it to its exception list.<br/>

Please read the following on how to do this.<br/>
http://www.getavast.net/support/managing-exceptions<br/>

There are 2 applications that are part of the installation. Currently I have no idea if one or the other is causing the issue.<br/>
SEToolbox.exe<br/>
SEToolboxUpdate.exe<br/>

If you are concerned about SEToolbox containing a virus, Avast themselves recommend using www.virustotal.com to scan the application to verify that it is clean.<br/>
You can instruct virustotal to virus scan the file via the download url, like this: <br/>
https://github.com/midspace/SEToolbox/releases/download/v1.126.003.1/SEToolbox-01.126.003.1.zip


### No Icons
If you do not see any icons for cubes, components, etc.,<br/>
None of the icons work since Keen changed to using Textures with pre-multipled alpha. I do not know how to decode these outside of the GPU currently.<br/>
~~This will be because you have mapped SEToolbox to the Space Engineers Dedicated server.
The Dedicated server does not contain any icons or textures for cubes or components.~~


### Other
Additional bugs and issues are listed in the [issues](../labels/bug) page.

*Next page: [Frequently Asked Questions](./Frequently-Asked-Questions)*