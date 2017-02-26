## Video Tutorial

Click the image below to watch a tutorial on how to install the Launcher and hook in the Winnitron Network.  Otherwise keep reading for a text version.

[![Installation video tutorial](https://img.youtube.com/vi/PxQmOjasGYI/0.jpg)](https://www.youtube.com/watch?v=PxQmOjasGYI)

## Download and Install the Launcher

After downloading the latest release on the GitHub releases page, unzip the contents to the root of your computer at C:/WINNITRON

We suggest this primarily because the Winnitron is usually a standalone machine in an arcade box so having something on the root of the hard drive isn't going to mess up your tidy computer structure.

### Installing to Custom Path

You can unzip it to another folder, if you do this, make sure you go into <Your Winnitron Folder>/WINNITRON_Data/Options and edit the `winnitron_options.json` and update where the folders are.

## Set Winnitron to run on startup

We recommend this in case your Winnitron is sitting in a public setting - ideally someone should be able to (if all else fails) hard-reset the machine and have it boot up all the way to the Launcher on its own. How to do this *exactly* will depend on your BIOS (power recovery settings) the version of Windows you're running.

## Getting some games on your Winnitron

That's pretty much it in terms of getting your Launcher running, to start getting some games on there, please check out how to [manage your games](https://github.com/winnitron/WinnitronLauncher/wiki/Managing-Your-Games) for further help.

## PICO8 Support

The Winnitron now has easy PICO8 launching support!  In order to get it to work you need to download NWJS.exe and put it in the "WINNITRON_UserData/Options/Pico8" folder after you extract the .zip file.

For your PICO8 games, you must run EXPORT <your game>.html and place the .html file and the .js file into it's own folder and then place it into a Playlist folder of your choice.  For more info on how to get games running on your Winnitron, see [Managing Your Games](https://github.com/winnitron/WinnitronLauncher/wiki/Managing-Your-Games).