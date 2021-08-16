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
