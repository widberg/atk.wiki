# Commands

The following list contains commands that can be used with the Frida/AsoboToolKit.
It has not be organized in any particular way.
Here is a small note bout the terms used;
Trigger: Command triggers an event.
Toggle: Command switches and value / state / event back and fourth.
Value: Gives a list of what values are expected.

This list is right now incomplete and written poorly.
Feel free to improve it.


Your Geljado / Broken Symmetry
______________________________

HideInGameGUI
(trigger | No takesies backsies!)

KillPlayer
(trigger)

PutParameter
(Values: ParameterID, Value;)
(Set's ingame parameters. parameters can be found in the pp001.tsc file.)

PersoSPEED
(Toggle, Displays Player Speed AND Position)

CameraINFO
(Toggle, show cam pos)

PlayLevel
(Trigger: MapName, Player; laods level)

PLAYChapter
(Value: C_WO_EXAMPLE)
(Launches predefined level)

PlayLevelMulti
(Trigger: MapName, Player1, Player2; laods level as multi)
SetSPLIT
(trigger, sets split screen in PlayLevelMulti was used)

CompleteObjectif
(trigger)

PlayerInvincible
(toggle)

LaserInfinite
(toggle)

FreezeTheCons
(Toggle, freezes NPC logic)

PauseTheDynamics
(Toggle, does what it says)

SetTimeFactor
(Input Factor: Default is 1.0)
(Speeds game up, get's reset after RTC activation)

SetBlockFrame
(Value: in ms)
(blocks frames, let's one through all n Ms; slows game down)

MakeAllBF
(Trigger, Loads multpiple levels in split screen, crashes)

UnlockAllAbilities
(trigger, unlocks laser)

IncreaseNRJCharge
(Trigger, increase blue charges by 50)

WinCurrentMission
(trigger, wins current objective, activate RTC bound to it)
(With "False" the text can be deactivated.)

LoseCurrentMission
(trigger,Pops up a dialog, and makes you lose.)

SWitchEnemies
(Toggle, hides and revials all NPC's)

SoundINFO
(Toggle, displays some sound info)

BackToMenu
(Goes back to main menu. Pre profile loading)

EnableBloomEffect
(Toggle, Value;)
(En- or disable bloom)

# Debug Tools

The "debug tools" are a feature of several Asobo games in which you can enter d-pad/analog stick/arrow key cheat codes in various menus in order to activate either some commands or exclusive debug features. Normally they're activated using the `EnableDebugTools` command, but the command does nothing in WALL-E - in fact, an `edt` command is seen in user.tsc, with a comment following, saying `// a enlever lors des vrais masters` ("to be removed during the real masters"). atk's `enableDPadCheats()` feature restores this functionality. What follows is a listing of the WALL-E debug tools.

## Main Menu
- **Down, Right, Up, Left:** Runs the `DisplayFPS` command (performance statistics in the bottom-right)
- **Down, Down, Up:** Enables the ability to skip all videos and skippable real-time cinematics
- **Up, Left, Up, Right, Down:** Unlocks all chapters

## Chapter Select
- **Up, Left, Up, Right, Down:** Unlocks all chapters
- **Right, Left, Left, Left, Left:** Unlocks the highlighted chapter and each one before it
- **Right, Left, Right, Left:** Enables the display at the top of the screen that is also seen in the "Unlock" menu

## Pause Menu
- **Up, Left, Up, Right, Down:** Opens the "Unlock" menu
- **Up, Right, Right, Left:** Runs the `WinCurrentMission` command (self-explanatory)
- **Up, Down, Left, Up, Down:** Hides or shows the HUD
- **Up, Up, Down:** Runs the `PersoSPEED` command (speed and position display at the top)
- **Down, Down, Down, Up, Up, Up:** Turns on the (slightly broken) input display
- **Up, Left, Down, Right:** Appears to increase your blue energy charge count by 1998
- **Up, Down, Up, Down:** Refills your laser completely

## "Unlock" Menu
- **Up, Down, Up, Down:** Changes "False" to "True" and the state of several flags in the level

## Extra Materials/Cheats
- **Up, Up, Right, Right, Right:** Increases your score by 8000 points