## Developer/Build Requirements
I haven't started using NuGet for these things, but it is a consideration.

To develop this code, the following must be installed.
* [Space Engineers Game](http://www.spaceengineersgame.com/)
* [7Zip](http://www.7-zip.org/) - used in Build script on Setup project, to generate a .Zip of all release files without an .MSI.

There are two options. Visual Studio 2015 or 2017.  The options for Visual Studio 2017 are not 100% confirmed, as they have not been tested with a clean PC.

* Visual Studio 2015
  * Visual Studio 2015.  A free version is available called [Visual Studio Community 2015](https://www.visualstudio.com/downloads/download-visual-studio-vs). See [license terms](https://www.visualstudio.com/support/legal/mt171547) to work with it.
  * [MS .NET Framework 4.0](https://www.microsoft.com/en-au/download/details.aspx?id=17851) (or [Offline installer](https://www.microsoft.com/en-us/download/details.aspx?id=17718))
  * [MS .NET Framework 4.6.1](https://www.microsoft.com/en-us/download/details.aspx?id=49981) (or [Offline installer](https://www.microsoft.com/en-au/download/details.aspx?id=49982)) Currently the game is also .NET 4.6.1, so to retain compatibility with those users, SEToolbox is also .NET 4.6.1.
  * [Windows Installer XML (WiX) toolset](http://wixtoolset.org/releases/) - Generates the .msi installer package. 3.10.1 and above is recommended for Visual Studio 2015.
  * Shaders:
    * [Windows SDK for Windows 8.1 (Includes DirectX SDK)](http://msdn.microsoft.com/en-us/windows/desktop/aa904949) - binaries will be installed to C:\Program Files (x86)\Windows Kits\8.0\bin\x86
    * [Shader Effects BuildTask and Templates.zip](https://wpf.codeplex.com/downloads/get/40167) or [Mirror](https://github.com/midspace/SEToolbox/raw/master/Documentation/Shader%20Effects%20BuildTask%20and%20Templates.zip) - Install the ShaderBuildTaskSetup.msi
    * Shader [WPF Futures](https://wpf.codeplex.com/releases/view/14962) [Documentation](https://wpffx.codeplex.com/) - for any questions you have on the Shader.
    * Common [issues](http://blogs.msdn.com/b/chuckw/archive/2011/12/09/known-issue-directx-sdk-june-2010-setup-and-the-s1023-error.aspx) when installing the Shader.

* Visual Studio 2017
  * Visual Studio 2017.  A free version is available called [Visual Studio Community 2017](https://www.visualstudio.com/downloads/). See [license terms](https://go.microsoft.com/fwlink/?LinkId=831111&clcid=0x409) to work with it.
    * Workload / .Net desktop development
    * Component / .Net / .Net Framework 4.6.1 targeting pack
    * SDKs, libraries, and frameworks / Windows 8.1 SDK
  * [Windows Installer XML (WiX) toolset](http://wixtoolset.org/releases/) - Generates the .msi installer package. 3.11.1
  * [WiX Toolset Visual Studio 2017 Extension](http://wixtoolset.org/releases/)
  * Shaders:
    * [Shader Effects BuildTask and Templates.zip](https://wpf.codeplex.com/downloads/get/40167) or [Mirror](https://github.com/midspace/SEToolbox/raw/master/Documentation/Shader%20Effects%20BuildTask%20and%20Templates.zip) - Install the ShaderBuildTaskSetup.msi

## Resources
These don't need to be installed (But we need to be aware of any updates. Best to "Follow" the projects on GitHub to check for any new releases):
* [HelixToolkit](https://github.com/helix-toolkit) (for opening 3D mesh files, and displaying).
* All other references are nuget packages, and require your visual studio to download before compiling.

## Local references
When references the Keen assemblies from your installation of Space Engineers:

1. Copy `Main\SEToolbox\global.targets` to `Main\SEToolbox\user.targets`.
1. Open the `user.targets` file.
1. Modify the `MainPath` to indicate the path to SpaceEngineers in the Steam directory on your computer.
1. Make sure to close and re-open the solution in Visual Studio as it does not refresh automatically when a linked .targets file is updated.

## Independent development
Some projects are signed with a strong name key file.
 
The is no need to remove or turn off the signing on the "SEToolbox.ImageShaders" and "SEToolbox.ImageLibrary" projects as they are not currently password protected.

## Debugging
Unable to view or inspect any of the MyObjectBuilder objects from the Space Engineers assemblies?

Because of how the assemblies are loaded, sometimes Visual Studio does not allow you to inspect the MyObjectBuilder objects. To force it, there are a few lines in the CoreToolbox.cs. They are approximately at line 159, and have the string "//#warning Force the local debugger to load the Types allowing inspection."
Uncomment those lines, and these will allow you to code inspect the SE Types.


## Cutting a Release
Generally the release goes a lot like this.
**Testing the changes:**

1. Keen release their major update.
1. I read the change log (which doesn't always include all changes) and watch the video.
1. There may be posts on the forum regarding issues launching or running SEToolbox already. (A very good indication of what might need fixing).
1. Allow Steam to download the Space Engineers update.
1. Make sure you have the latest source on SEToolbox. Set the configuration as "Debug", and make sure all tests pass. If there are major changes to Space Engineers, the tests will fail.
1. With multiple people working, this would be time to create any issues on [GitHub](https://github.com/midspace/SEToolbox/issues), and label it properly. `Update to SE Release 01.034.007` or `Breaking changes in SE 01.034.007` or similar.
1. Clean your solution, then Compile and check for issues.
1. Fix any bugs caused by the update. Test any parts of the application that may be affected. The usual trouble areas are, the drag-drop stops working between two running Toolboxes, the Component List may not show up, browsing for existing save games does not work.
1. Run all tests, and make sure they pass.
1. Run the T4 template in "SEToolbox\Interop\SubtypeId.tt". The resultant output (when comparing to the previous version) will indicate any new cubes (somewhat exciting).
1. Updated the version information in "SEToolbox\Properties\AssemblyInfo.cs" and "SEToolboxSetup\Product.wxs". They should match. The number is described in the AssemblyInfo, but I'll repeat it here. The first 3 numbers to match the current Space Engineers release. The Forth number to indicate my own build of SEToolbox to match that release. Always check the current version by running Space Engineers.
1. Switch the configuration to "Release". Run the tests again.

**Building for Release:**

1. Open Windows Explorer and browse to the directory holding your SEToolbox source. In the root directory where the "readme.txt" is a "build.bat". Simply run the `build.bat`.
1. The build should run without any issues (red lines of text). If there are red lines, you will need to investigate if it is either a code problem, or a build problem and solve as appropriate.
1. Rarely there may be an issue from the `LIGHT.EXE` which is part of the wix compiler for the .msi package. If this occurs, simply try again.
1. A successful build will appear in the "bin" folder that will automatically be created. One .msi and one .zip file.
1. Install the .msi.
1. Test the installation, and run SEToolbox from the Start menu to make sure it works.
1. Extract .zip, and make sure it works also.
1. If everything is good, check in the changes to GitHub.

**Releasing:**

1. Go to [SEToolbox downloads](https://github.com/midspace/SEToolbox/releases), and click [Draft a new release](https://github.com/midspace/SEToolbox/releases/new).
1. Add the tag version `v#.###.###.#`. Name the release title `SEToolbox ##.###.### Release #`, where # is the version numbers. These numbers are picked up in SEToolbox when it checks for updates by using Regex, so the format has to match (4 numbers in that arrangement, but not expressly that number of digits).
1. When typing up the release notes, it helps to look through any [code changes](https://github.com/midspace/SEToolbox/commits/master) since the last release.
1. Drag and drop the .msi file .zip file into the `attach binaries by dropping them here`. You may have to wait a short period as it uploads.
1. Now hit "Publish".
1. Go to the [Keen thread for SEToolbox](http://forums.keenswh.com/post/6638984).
1. Post an update to the thread. Add any discussion and photos you think are necessary.

## Release stats
There is an github API for release stats (number of downloads), but you need to make a webpage.
There are a few external sites that have created them already, so you check out our release stats here:

https://www.somsubhra.com/github-release-stats/?username=midspace&repository=SEToolbox

https://tooomm.github.io/github-release-stats/?username=midspace&repository=SEToolbox

## Keen Software House releases
Living in Australia, Keen usually do their release around 2~5AM Friday my time.

Not helpful at all, as I get up and go to work, and can't look at any issues until I get home, unless I sneak in a bit of time at work to look at any compile issues. Fixing any content that requires me to open and play the game so that has to wait until I get home.