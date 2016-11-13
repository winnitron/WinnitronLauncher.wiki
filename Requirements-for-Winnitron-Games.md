## Operating System
For now, the we've been running Winnitron under Windows 7 so make sure your build is for Windows. We're hoping to support other platforms soon, but most people build for Windows anyways, so we figured that would be the best place to start.

##Back Button
The new Winnitron launcher will use a back button instead of a home button, each press of the back button bringing the players out of the game they're playing and closer to the main Winnitron Launcher Menu.

This way we've found it's simpler to implement on the launcher side of things, and it also gives the game developers a little freedom on how to implement it. But each game will need to make sure to utilize it properly or it won't make it onto any of the Official Winnitron Playlists.

Required: ESC to Quit

The back button will be mapped to the ESC key on a keyboard, so you need to absolutely make sure your game will quit when the ESC key is hit.

Optional: ESC as Back Button

Optionally, you can make the ESC key operate like a back button. So, if players are currently playing a game and they hit the back button, it takes them back to your game's main menu. Press it again and it quits the game.

You are not limited to how many of these layers your game will have, but the more you have, chances are greater that it will be frustrating to the player and they may not play your game again. So the fewer times players need to press ESC to get back to the Winnitron Launcher the better.

Optional: Confirmation after back button pressed

If you want to add in a confirmation box when players hit the back button while in game, e.g. "Are you sure you want to quit to main menu?", make sure that you can select it via Player 1 controls and confirm with Button 1.

Once the game quits, the launcher will automatically go back to the launcher.

##Screenshot & Folder Structure
In order to get your game's screenshot up on the launcher just make sure you have a PNG file that's 1024x768 (for now) that's named the same as your executable and save it in the root of your game folder.

Your game executable, your game folder, and your screenshot should all have the same name.

e.g. if you're game is called "Super_Crate_Box.exe", make a PNG named "Super_Crate_Box.png" and all your assets are in a folder named "Super_Crate_Box"

##Controls
We've changed the keyboard layout to accept up to 4 players with each player having 2 buttons each.  We've found games are most accessible for players with this layout and simplest for developers. If you need more buttons, it could be your game is too complex for a casual arcade setting stuck_out_tongue_winking_eye

### Player Keys

![Winnitron Keyboard Layout](http://i.imgur.com/fDF8aXt.png)

| Player   | Movement      | Button 1   | Button 2   |
|----------|---------------|------------|------------|
| 1        | Arrow Keys    | .          | /          |
| 2        | WASD          | `          | 1          |
| 3        | IJKL          | G          | H          |
| 4        | Numpad 8456   | Numpad 1   | Numpad 2   |


### Other Keys

| Key           | Action        |
|---------------|---------------|
| ESC           | Back/Home     |
| Return        | Force Sync    |

##Game Design for a Casual Arcade Experience
The Winnitron was originally made to be a casual arcade experience, something placed in a local venue where people can walk up to it and freely disscover and play games from people all around the world. This is why there is only 2 buttons per player, to keep things approachable and unintimidating to people who normally wouldn't play arcade games or indie games.

This is obviously a very subjective category, and I'm not saying I'm a guru in game design, but it seems that there are a few key things to keep in mind when making your game for the Winnitron or an arcade game in general:

###Short play sessions

The Winnitron is intended to be free-to-play, so if you make your game sessions last 30mins, people could potentially keep playing non-stop while people wait behind them.

A good rule of thumb is to have your game sessions last max 3 mins as people will be more likely to let others play when a round is finished.

###Immediate controls

When you approach an arcade machine you don't want to have to read a bunch of instructions on how to play, you just want to be able to push the joystick and hit buttons and make things happen on screen. The more immediate the visual feedback is on-screen, the quicker it is for new players to learn and get into your game. This is why top down shoot-em-ups are popular arcade games, each button press, each move of the joystick is easily deciphered within a few seconds.

###Skill-based

It seems that making your game skill based will keep players coming back to your game for more. They just need to beat that highscore, or figure out a new tactic to beat their friend who always seems to have an edge.

##Official Winnitron Playlist
When you post your game in the Games Showcase, and it adheres to the above specifications, and is of exceptional quality/polish, we will add your game to the Official Winnitron Playlist which will ship with standard Winnitron Launcher install and sync with all future Winnitrons.

We want these games to be inspiration for new devs on how to properly create a good game for a casual arcade experience.