This section explains the controls in more depth than the readme and includes more in-depth explanations of how some control methods work.
## UI
![UI](https://github.com/bax2004rj/botemu/raw/master/mdImg/about.png)
The UI consists of two parts with quite a lot of things:
- Menu bar
- Main area
### Menu bar
Obviously, this is a menu bar. You are presented with the following options:
|Name|Function|
|----|--------|
|File| Currently unused, but when done it will allow the loading of replays|
|Edit| Currently unused, but will likely contain placement tools, for moving the bot and game pieces around manually|
|View| Launch and hide windows |
|Game| Very close to not being unused, it will let you configure the bot, and select number of overly basic ai bots (In future releases we may make it a multiplayer game, and you may connect to multiplayer servers, and select what year of VRC competition you want to play)|
|AI|  Define tensorflow model parameters|
|Timer| Set game timer and related options|
|Scoreboard| Shows score of both teams|
|Record button|Currently unused, will let you get recordings and replays of data|
|Mode Timer|Shows what stage of the match you are in, and how long you have left in it|
|General timer| Shows total time remaining, activated by pressing space|
### Main area
This where most of everything happens. Here are the things you will likely see
|Object|How to use them|
|------|---------------|
|Window|Has data in it, use it like you would on whatever OS you are running it on|
|Playfield| Basic representation of the playfield. The squares with triangles and numbers in them represent the robots (in future versions with multiplayer, there will be visible changes to avoid confusion). You can move the map around by middle clicking (laptops allow for you to do this by pressing both left & right buttons) and dragging. `I`,`J`,`K` and `L` (in the same configuration as `WASD`) will move the playfield around. `U` zooms in and `O` zooms out|
|Scale|Tells you what size the playfield is at your current zoom level, bottom is in meters, top side is in feet|
## Bot controls
### Default: Tank drive
#### Theory of operation
The core concept is that sections of motors are directly controlled by an individual Y-axis of the analog stick. Therefore:
- if we were to only push the left stick forward, we would only be turning the motors on the left side on, and turning right.
- Pushing the right stick only does the opposite
- Pushing one forward and the other backwards will spin your bot in the direction of the reversed stick
- Pushing both at the same value will make it move forward/backwards
#### Controls
W/S simulates left side
Arrow up/down simulates right side
Q simulates intake
E powers up flywheel
Tab fires the disk
