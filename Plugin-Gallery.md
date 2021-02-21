### Plugins

Here are some of the XIV Launcher plugins, along with a quick view of the plugin's settings or functionality. If you don't see a plugin listed here, don't be afraid to contribute some information about it! This page requires manual updates

| Name	| Description	| Author	|
|-------|---------------|-----------|
| [Accurate CountDown](#accurate-countdown) | Shows the current countdown time. | Haplo064 |
| [Browser Host](#browser-host) | Dalamud plugin for in-game browser rendering. Think OverlayPlugin, but it's in the game itself. Use the settings button below or the /pbrowser command to configure. | ackwell |
| [ChatCoordinates](cChatcoordinates) | Places flag marker on map from coordinates in chat. "/coord help" for more info. | kij |
| [Chat Extender](#chat-extender) | This plugin adds functionality to FFXIV in-game chat. | Haplo064 |
| [Character Data Sync](#character-data-sync) | This plugin allows you to use your character data from your main character on all others. | goat |
| [Discord Rich Presence](#discord-rich-presence) | This plugin allows you to set up chat triggers. | goat |
| [Damage Info Plugin](!damage-info-plugin) | Configurable UI options for damage fly text. /dmginfo displays the config. | perchbird |
| [FPS Plugin](#fps-plugin) | Display game FPS. /pfps to open config | Caraxi |
| [Globetrotter](!globetrotter) | Automatically shows where treasure maps are located. /pglobetrogger /tmap | ascclemens |
| [HudSwap](!hudswap) | Automatically changes your HUD layout for you. /phudswap | ascclemens |
| [Item Search Plugin](#item-search-plugin) | Search for items. Type /xlitem to open search window. | Caraxi |
| [MacroRecursion](#macrorecursion) | Execute macros from macros. /runmacro ## [shared] [line] | Caraxi |
| [Market board](#market-board) | Browse the market board. /pmb to open. | fmauNeko |
| [Mouseover Action](!mouseover-action) | This plugin allows for macro-like use of actions without any macro delay. | attick |
| [NeatNoter](#neatnoter) | A note-taking plugin. | karashiiro |
| [NoSoliciting](#nosoliciting) | Hides RMT in chat and the party finder. /prmt | ascclemens |
| [Orchestrion Plugin](#orchestrion-plugin) | Adds a simple front-end for browsing and changing the in-game BGM. /porch to open | meli |
| [OwO](#OwO) | This plugin uwu's your chat. | goat |
| [Peeping Tom](#peeping-tom) | Shows who is or was targeting you. /ptom | ascclemens |
| [penny pincher](#penny-pincher) | Copies 1 less than cheapest price to your clipboard when you click "compare prices". Amount subtracted is configurable via /penny delta | tesu |
| [PingPlugin](#pingplugin) | A ping display plugin for Dalamud (Does not work with Mudfish FastConnect). | karashiiro |
| [Pixel Perfect](#pixel-perfect) | Adds an indicator of your hitbox. | Haplo064 |
| [PlayerTrack](#playertrack) | Keep track of players you meet. | kalilistic |
| [PriceCheck](#pricecheck) | Quickly price check your items. | kalilistic |
| [Simple Counter](#simple-counter) | Simple counter with Mob-specific automation to increment a counter on kill (not instant) | Dark |
| [SlideCast](#slidecast) | Adds an indicator of when it's safe to move while casting | Haplo064 |
| [SoundSetter](#soundsetter) | A Dalamud plugin that allows volume control from anywhere, including gpose and cutscenes. | kaeashiiro |
| [Teleporter](#teleporter) | Chat Commands for teleporting to Aetherytes. /tp or /tpt for help | Pohky |
| [Title Edit](#title-edit) | This plugin allows for the title screen to be changed to any expac's title screen. | attick |
| [VoidList](#voidlist) | Completely removes chosen players from your game. | Haplo064 |
| [Waymark Preset Plugin](#waymark-preset-plugin) | Manage waymark presets. Use "/pwaymark help" for more information. | PunishedPineapple |
| [XIV Combo](#xiv-combo) | This plugin condenses combos and mutually exclusive abilities onto a single button. | attick |

### Character Sync Config
This plugin allows you to use your character data from your main character on all others.

You can open the settigns with `/pcharsync`

To set up, login to the character you want to designate as the default character to copy configuration from. You can select which settings you'd like to sync. The plugin will also show your current character's directory information, if you'd like to manually sync or backup files.

![Character Sync Config settings screen](https://puu.sh/Gil8c.png)

### Discord Rich Presence
This plugin allows you to configure Discord Rich Presence options while playing FFXIV.

You can open the settings with `/prp` in game

![Rich Presence screenshot](https://puu.sh/GimhR.png)
![Discord Rich Presence settings screen](https://puu.sh/Gil8x.png)

### Globetrotter
Automatically shows where treasure maps are located. 

Can be configured with `/pglobetrogger` 
You can view the map pin with `/tmap`

![Globetrotter settings](https://puu.sh/Gil8O.png)

### MacroRecursion
Execute macros from macros. /runmacro <slot number> [shared] [line]

There are no plugin settings. Do note that running a macro will cancel the current one. MacroRecursion is a fancy GOTO statement, not a way to run a macro and then return to where you were.

To use MacroRecursion, add a `/runmacro` line to one of your macros.
* Slot Number - Which macro slot should be executed
* S/Shared - whether this is an individual macro or one from the shared macros screen (optional)
* Line - what line number the macro should execute from. (optional)

Example macro (Shared macro slot 83)
```
/bread <wait.11>
/bread motion <wait.11>
/runmacro 83 shared 2
```

### Market board
Browse marketboard data from https://Universalis.app/ 

Use `/pmb/` to open the display
![Marketboard view screen](https://puu.sh/GnCpV.png)

### Mouseover Action
This plugin allows for macro-like use of actions without any macro delay.

https://youtu.be/pm4eCxD90gs

You can open the settings with `/pmoaction`

Action stacks can be configured for fine-grained control.
![Mouseover settings action stacks](https://puu.sh/Gila6.png)

There are also the classic configuration settings
![Mouseover classic settings](https://puu.sh/Gilap.png)

### Neatnoter
A note-taking plugin.

You can open and close the plugin with `/notebook`

Click on "New Note" to make a new note. You can click on existing entries to open them again. Automatic backups/exports can be configured in the settings section.
![Neatnoter interface](https://puu.sh/Gilbv.png)
### NoSoliciting
Hides RMT in chat and the party finder.

You can open the settings with `/prmt`

![NoSoliciting advanced settings](https://puu.sh/Gilcr.png)
### Orchestrion plugin
Adds a simple front-end for browsing and changing the in-game BGM.

You can open the plugin with `/porch`

![Orchestrion plugin settings](https://puu.sh/Gildr.png)

### Peeping Tom
Shows who is or was targeting you. 

You can open the settings with `/ptom`

![Peepting Tom settings](https://puu.sh/GildQ.png)

### Pingplugin
A ping display plugin for Dalamud `(Does not work with Mudfish FastConnect).`

You can open the settings with `/pingconfig`
You can hide/show the plugin with `/ping`
You can hide/show a ping graph with `/pinggraph`

![Ping plugin settings](https://puu.sh/Gilee.png)

### Pixel Perfect
Adds an indicator of your hitbox.

You can open the settings with `/pp`

![Pixel Perfect settings](https://puu.sh/GilfT.png)

### PlayerTrack
Keep track of players you meet

PlayerTrack helps you keep a record of who you meet and the content you played together. By default, this is instanced content only - but you can expand or restrict this in settings. You can see all the details on a player by clicking on their name in the overlay. Here you can also record notes and set a personalized icon/color. PlayerTrack uses Lodestone to keep the data updated (e.g. world transfers). If this happens, you'll see an indicator next to their home world and can mouse-over to see their previous residence.

![PlayerTrack in action](https://github.com/kalilistic/PlayerTrack/blob/master/assets/preview.png)

### PriceCheck
Quickly price check your items.

To check prices, hold your keybind and then hover over an item in your inventory or linked in chat. You can set your keybind (or disable it) in the PriceCheck settings. The prices are averages from Universalis and will not match any specific listings you see on the market board. You can use /pcheck to open the overlay and /pcheckconfig to open settings.

![PriceCheck in action](https://i.imgur.com/hNtoNqa.png)

### SoundSetter
A Dalamud plugin that allows volume control from anywhere, including gpose and cutscenes.

You can open the settings with `/soundsetterconfig` or `/ssconfig`

[SoundSetter in action](https://puu.sh/Gj1T2.gif)

![SoundSetter config](https://puu.sh/Gj1Fo.png)

### Teleporter
Chat Commands for teleporting to Aetherytes. /tp or /tpt for help

You can use the plugin with `/tp <name>`
You can open the settings with `/tp config`

![Teleporter plugin settings](https://puu.sh/Gilgb.png)
### Voidlist
Completely removes chosen players from your game, out side of instanced duties. Their character will not render on your screen and their chat will not show up in the chat log. Player must be logged in and you must be able to select them to void them. Completely separate from the in-game blacklist feature.

You can open the settings with `/void`

![Voidlist plugin settings](https://puu.sh/GilgN.png)

### XIV Combo
This plugin condenses combos and mutually exclusive abilities onto a single button.

You can open the settings with `/pcombo`

![XIV Combo plugin settings](https://puu.sh/GilhO.png)

----
Don't see a plugin listed here? Have an update or more information to add? Feed free to add to this page!