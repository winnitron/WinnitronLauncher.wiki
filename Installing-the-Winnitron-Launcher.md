## Download and Install the Launcher

After downloading the latest release on [the GitHub releases page](https://github.com/winnitron/WinnitronLauncher/releases), unzip the contents to `C:\`.

We suggest this primarily because the Winnitron is usually a standalone machine in an arcade box so having something on the root of the hard drive isn't going to mess up your tidy computer structure. The included configuration files have this setup, but you can change them if you want:

### Installing to Custom Path

You can unzip it to another folder, if you do this, there are two text files you have to update:

* `WINNITRON/WINNITRON_Data/Options/winnitron_userdata_path.json` Change this value to the location of your `WINNITRON_UserData` folder.
* `WINNITRON_UserData/Options/winnitron_options.json` Update the values in the `folders` section.

## Winnitron Network configuration

If you're going to be connecting your Winnitron to the Network (seems an obvious choice!) there are a few easy steps that are fun for the whole family:

* Sign up at http://network.winnitron.com
* Register your arcade machine
* On your machine's page, there's an API key.
* Copy that into `WINNITRON_UserData/Options/winnitron_options.json` under `sync -> api_key`
* Change the `sync -> type` value from `"none"` to `"network"`
  - valid values for this field are:
    - `network` Sync games from the Winnitron Network when the Launcher starts.
    - `none` Do not perform the sync.
    - `daily` Perform the sync at the specified under `DailySyncTime`

## Getting some games on your Winnitron

That's pretty much it in terms of getting your Launcher running, to start getting some games on there, please check out how to [manage your games](https://github.com/winnitron/WinnitronLauncher/wiki/Managing-Your-Games) for further help.

## PICO8 Support

The Winnitron now has easy PICO8 launching support!  In order to get it to work you need to download NWJS.exe and put it in the "WINNITRON_UserData/Options/Pico8" folder after you extract the .zip file.

For your PICO8 games, you must run EXPORT <your game>.html and place the .html file and the .js file into it's own folder and then place it into a Playlist folder of your choice.  For more info on how to get games running on your Winnitron, see [Managing Your Games](https://github.com/winnitron/WinnitronLauncher/wiki/Managing-Your-Games).