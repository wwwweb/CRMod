# 🧙 Chaos Reborn — Community Patch 1.14

> *Because 1.13 was never the end.*

Snapshot Games may have laid down their staffs, but the arcane fires have not gone cold. With the magic of artificial intelligence and the stubbornness of a Chaos wizard who just won't disbelieve, **Blubber** proudly presents twenty-five client-side mods for [Chaos Reborn](https://store.steampowered.com/app/319050/Chaos_Reborn/), requiring no server-side sorcery.

*May your casts be true, your illusions undetected, and your Gooey Blob land exactly where intended.*

---

## ✨ Mods v1.15.0

> Note: The last official game version is 1.13. This community patch virtually increases the game version to 1.14 by adding various modifications, bundled in CRMod. As CRMod itself is subject to continuous development, it has its own independent version.

### 📜 Async Creator `[F8]`

Ever tried to run a taboo match in async, only to find the controls missing?

In live lobbies, Reward and Taboo controls are available directly in the UI. In **async lobbies**, these controls are missing entirely. This mod fills that gap. Taboos and rewards can be set and viewed in the wide lobby view. Alternatively, chat commands can be used for configuration without using the wide view.

Click the **VIEW** button in the lobby or press **F8** to switch between the narrow lobby and the wide one with objectives, taboos and rewards. This works in every online lobby, live and async. Your choice is remembered for all lobbies.

As the server does not store the configuration, all settings are reconstructed from chat history when you reopen the lobby. The mod only needs to be installed by the lobby creator. Other players can join without it. If you use the UI for setting taboos, do not forget to post the setting by `/sharelong`, so non-mod users know about them.

All default taboos as well as wizard classes defined by avolebva are supported by Async Creator. A complete taboo reference is available [here](https://wwwweb.github.io/CRMod/cr-taboo-reference.html).

| Command (Lobby Chat) | Effect |
|---|---|
| `/reward none\|gold\|crystals` | Set the reward for the winner |
| `/taboo <slot(s)> <taboo(s)>` | Sets taboos for one or more slots (additive) |
| `/status`, `/statuslong` | Show reward + taboos for all slots locally |
| `/share`, `/sharelong` | Show reward + taboos for all in lobby chat |
| `/help` | List available commands |

> ⚠️ Taboos apply to deck cards only. The wizard's Mega Spell (staff ability) cannot be restricted.

> `/status`, `/share`, `/help` are available to all lobby participants. Configuration commands (`/reward`, `/taboo`) are creator only.

---

### 🔧 Async Lobby Fix

Fixes a bug in the base game where UI elements (including wizard names) can become invisible in async custom lobbies. No configuration needed, just drop it in and forget about it.

---

### ⏳ Async Ready Status `[F5]`
 
See at a glance how many are ready to rumble.
 
On the custom and ranked asynchronous games screen, this mod enhances the game list by changing the display content of some columns. 
For custom games, the lobby name is shown instead of a raw battle ID. Click **CHECK READY** or press **F5** to see how many wizards have joined, are still invited and are ready in each of your waiting lobbies. Your own ready status is shown with ✓ or ✗ in the turn column.
Other columns are also adjusted to more meaningful values depending on the match state, on both the custom and ranked games screens.

> ⚠️ Note: The check works by automatically entering and exiting each lobby to gather ready information. This generates no more server requests than a wizard normally generates by entering each lobby, but in quicker succession. Please don't spam it.

---

### 🎭 Battle Emotes
 
Say it with pixels.
 
Trigger pixelart animations over the battle field. Click **EMOTE** in the battle mod menu (mod button at the top left) to see all emotes as pictures, hover over one for a preview and click it to send it to everyone. Or use the battle chat: type `!gg`, `!wp`, `!glhf`, `!mb` and many more to drop an animated emote; combine several in a single message (`!gg !wp`) to play them together. Use `!help` in battle chat to see the full list of available emotes.
 
| Command (Battle Chat) | Effect |
|---|---|
| `!<emote name>` | Play the emote animation |
| `!moon [text]` | CR moon with a text overlay |
| `!replay` | Replay this session's emotes locally |
| `!help` | Show the full list of available emotes |
 
If you join an async battle after opponents have already played emotes since your last turn, they are replayed in sequence once you enter.
 
> ⚠️ Only players with the Battle Emotes mod installed see the animations. For everyone else, the command text (`!gg`) appears in chat as a normal message.

---

### 🏕️ Bot Camp `[F7]`
 
Your lobby, your dress code.
 
Click **BOTS** or press **F7** in an online custom lobby to open the Bot Camp window. Each slot shows a dropdown to pick the equipment: random equipment, a random one of your saved configs, or a specific online config. When ready, click **Start Offline** to leave the online lobby and launch the battle locally against AI opponents.

Two options make the AI opponents tougher:
- **Extra mana** gives them additional mana every turn, as much as you set (equipped modes only).
- **Advanced AI (experimental)** replaces the AI of the game with one that plans its turns ahead (sort of). It needs more CPU power and up to two minutes per turn.
 
---
 
### 🤖 Bot Revenge
 
One more round.
 
Adds a **Rematch** button to the end screen of async battles and duels where all opponents were AI. Challenge them again without setting up a new lobby.

---
 
### 🗂️ Chaos Manager
 
One panel to rule them all.
 
The **MODS** button on the login screen opens a list of all installed CRMod mods. Enable or disable individual mods with a checkbox; the header checkbox toggles all at once. Disabled mods are moved out of `BepInEx/plugins/` on the next game launch and re-enabled when you check them again. 

Chaos Manager also provides a button to check for and install CRMod updates from this github repository. **Hotkeys** and **Mod guide** open the keyboard reference and this page in your browser. Check **Versions** to see the version of each mod and a button that opens the config folder.

---

### 💬 Chat Commands

Every great battle deserves a chronicle. 

Click **REPORT** on the end screen to see the finished match report. Pick one of your formats, then copy the report or send it to Discord (needs setup).

The same works with commands in the battle chat:

| Command | Effect |
|---|---|
| `/report [format]` | Outputs a match report to chat and clipboard. Visible only to you by default, or to all players by configuration. |
| `/reportdiscord [format]` | Same, but also sends the report to Discord (needs setup). |

Works out of the box. Optionally, reports are fully customizable: define multiple named formats in the config file, each with its own template, webhook URL, and visibility setting (`local` or `all`). Set a format to `local` to keep reports off the shared chat entirely — useful when you just want a personal log or a Discord post without spamming other players. See [Setting up own report formats and Discord connection](#-setting-up-own-report-formats-and-discord-connection-optional) below.

---

### 🔀 Equip Sort

A tidy spellbook is a powerful spellbook.

Sorts your equipment configurations alphabetically — no more hunting through an unsorted list. Click the **Name**, **Staff**, or **Bodygear** column headers on the equipping screen to sort by that column (click again to reverse). Click on Staff column header multiple times to sort by **Mega Spell**. The selected configuration stays highlighted after sorting. Also keeps the equipment dropdown in lobbies sorted alphabetically at all times.

---

### 🧵 Fabric Fix

Corrects mini icons for Bodygear and Staff on the equipping screen.

---

### 🏎️ Gear Shift `[F3]`

Wrong staff, right moment - swap your loadout without taking your hands off the wheel.

Click the **GEAR** button at the top left of the online menu or press **F3** to open the Gear Shift window and switch your active equipment configuration on the spot, without visiting the equipping screen.

---

### 🏔️ Height Map `[F3]`

Because knowing the terrain is half the battle.

Displays the total height of every tile as an overlay label during battle. Useful for evaluating attack and movement options at a glance. Toggle with **F3**.

---
 
### 👗 Infinite Wardrobe
 
Your equipment, unlimited.
 
The game limits how many equipment configurations you can store on the server, actually capping your number of builds. Infinite Wardrobe lifts that ceiling by saving configurations to a local archive. Once a configuration is stored locally, the online slot can be re-used for another configuration. Local configurations cannot be directly used in battle, but can be restored to an online slot. Local configs appear in **yellow** in the configuration list; configs with missing items appear in **red**.

The **chest** on the equipping screen saves a local copy of the current configuration. The chest at the end of each row in the configuration list copies or moves that configuration from the server to your local archive. A **globe** marks local configs that are also on the server.

Click a local config to rename it, delete it, or bring it back with **Copy to server** or **Move to server**. If the server is full, click the configuration in the list that should make room.
 
> ⚠️ Local configs exist on your machine only, in `BepInEx/config/CRMod.InfiniteWardrobe.json`. Back up this file before you reinstall the game or your computer.

---

### 🍀 Limbo Luck `[Ctrl+L]`

Limbo giveth, Limbo taketh away. This mod keeps count.

Find out whether the dice are against you or whether it only feels that way. Limbo Luck compares the chances of your rolls in online battles with what
really happened, for casting, attack, defence and engagement. Click **LUCK** in the battle mod menu (mod button at the top left), press **Ctrl+L**, or click the cosmic balance in battle to open the window.

| View | Shows |
|---|---|
| This game | The current battle, optionally for all players |
| Recent | All battles since your last reset |
| Total | Everything since you installed the mod |

Each line comes with a verdict from *Very unlucky* to *Very lucky*. The **?** button explains all numbers and lets you make the window see-through.

> 🎲 Give it time: a single game has only a few rolls, so *This game* can be far off without meaning anything. The more rolls you collect, the more
*Recent* and *Total* tell you about your luck. A few hundred are a good start.

> ⚠️ Statistics are stored on your machine only.

---

### 🔄 Link Swap

Changes the in game Discord link to the new [Chaos Reborn in Exile](https://discord.gg/HPHEnHvt4e) Discord server.

---

### 📝 Mage Memo

Every wizard has a plan. This one remembers it.

Adds a notepad to every online battle. Click the round indicator or **NOTES** in the battle mod menu (mod button at the top left) to open a window for free notes, for example plans for async games. Notes are stored locally per battle, so they are still there on your next turn.

A ✎ next to the round indicator shows that a battle has notes, and blinks briefly when you enter the battle. Notes that have not been changed for 60 days are cleaned up automatically.

> ⚠️ Notes are stored on your machine only. Opponents cannot see them, and they do not follow you to another computer.

---

### 🔭 Map Cam `[Ctrl+Scroll]` `[Alt+Move]` `[Ctrl+H]` `[Ctrl+ +/-]`
 
See the bigger picture - or zoom in for the kill.
 
Extends the camera zoom range beyond the game's defaults: hold **Ctrl** and scroll to zoom further in or out. Release Ctrl in the normal zoom range to snap back to standard limits; release it while zoomed beyond the normal range to stay at the current level.

Hold **Alt** and move the mouse to freely rotate the camera. Release to freeze, hold again to keep adjusting. Double-tap Alt resets to the natural camera orientation.

Press **Ctrl+H** to hide the entire battle UI for clean screenshots. Press again to restore it.

Press **Ctrl+`+`/`-`** to increase or decrease zoom speed.

Can't remember all that? Click **CAM** in the battle mod menu (mod button at the top left) to see the camera keys.

---

### 🗺️ Map Preview `[F9]`

A wise wizard never steps onto a battlefield they haven't scouted.

See a preview image of the current map right in the lobby before a single spell is committed. Open it with the **MAP** button or **F9** and drag its edges to resize it. The button next to the X makes it as large as the screen allows.

---

### ⚔️ Map Setup `[F10]`

The art of war begins before the first creature is summoned.

For **6-player lobby creators**: instantly assigns balanced teams for **3v3**, **2v2v2** or **2v4** with a single click. Open it with the **TEAMS** button or **F10** as soon as all six slots are open or taken. The current setup is highlighted. Law and Chaos, brought into balance, at least for the setup.

---
 
### 🎲 Random Equip
 
Fortune favors the bold — and the unprepared.
 
Adds a **RANDOM EQUIP** button to the equipping screen, below the talismans. It rolls a random Staff, Gear, and all Talismans from your inventory. **ROLL AGAIN** re-rolls everything; **CANCEL** restores your configuration from before the first roll.

---
 
### 🎬 Replay
 
Every great duel deserves to be remembered.
 
Click **SAVE REPLAY** on the end screen to keep a finished battle. To choose the name yourself, type `/export [name]` in the battle chat; without a name, the file is named after the battle.

The **REPLAYS** button on the login screen lists all your replays. Click one to watch it, or delete it from the list.
 
| Command (Battle Chat) | Effect |
|---|---|
| `/export [name]` | Saves the finished battle as a `.chaos.gz` file. |
 
Replay files are stored in `BepInEx/config/replays/`; **Open folder** in the replay list takes you there. They are small (about 10 KBytes per file) and can be manually shared amongst wizards.
 
> ⚠️ Saving is only possible after the battle has ended.

---

### 🪄 Setup Wizard `[F6]`

Batch lobby setup, tamed.

Press **F6** on the custom games screen to open the Setup Wizard, a file-driven lobby manager. Each `.setupwizard` file in `BepInEx/config/setupwizard/` describes a set of lobbies to create, including slots, teams, rewards, taboos, and AI or player invites. The **+ New template** button generates a ready-to-edit template file with format reference and examples.

Lobbies move through a clear lifecycle: **idle → todo → waiting → ready → started**, with **ignored** and **archived** for housekeeping. The UI shows live status, flags discrepancies between a running lobby and its configuration in file, and lets you sync individual lobbies or all at once. A search field and filter pills keep large game series setups manageable.

Once a lobby is configured and all reward/taboo settings have been applied, the **▶ Start game** button becomes available. Setup Wizard coordinates with Async Creator automatically: rewards and taboos defined by Async Creator chat commands in the `.setupwizard` file are applied to the lobby.

An html showcase of Setup Wizard is available [here](https://wwwweb.github.io/CRMod/showcase-lobbysetup.html).

---

### 🔖 Taboo Display

Know thy enemy's constraints.

When you select an opponent's wizard during battle, their active taboos are shown in the top-left panel at the same spot your own taboos normally appear. Deselecting restores your own taboo display. Kind of a companion mod to Async Creator taboos, but can also be used for live games.

If a wizard's taboo combination matches one of the known wizard classes, the class name is shown as a suffix. A complete taboo reference is available [here](https://wwwweb.github.io/CRMod/cr-taboo-reference.html).

---

### 📍 Team Ping `[Ctrl+P]`

Point your allies where the magic happens.

Click **PING** in the battle mod menu (mod button at the top left) or press **Ctrl+P**, then left-click any tile to place a ping marker. Each further click on **PING** or press of **Ctrl+P** switches the mode, and the button shows the current one: in team games **OFF → TEAM → ALL**, in FFA **OFF → ALL → PRIV** (only you see it). Right-click or Escape cancels.

The marker is a pin in your player color. There is one per player, and it expires after one round. Right-click a marker to hide it on your screen.

> ⚠️ Only players that have the Team Ping mod installed can see the pings. The ping is transmitted via in-game chat. For other mod users, this is invisible. For players without the mod, a short `CRMod.Ping` message appears in chat.

> ⚠️ Team Ping is hard to test for a single wizard, so it is declared experimental and needs testing.

---

### 🎨 Wizard Skin `[F4]`

Let your aura speak for itself.

Lets you set the displayed skin for any wizard in the game, independently for each one. The skin is only visible on your own screen; other players see your and their own skins as usual. Click **STYLE** in the battle mod menu (mod button at the top left) or press **F4** to open the window and choose a skin for each wizard (Apprentice → Forgemaster → Wizard Lord → Wizard King → Demigod → God).

A `*` next to a wizard's name indicates the displayed skin differs from their actual skin.

The same window holds more looks for your battlefield:

🎄 **Winter** comes in three parts, mix them as you like: the **Winter Skin** covers the battlefield in snow and puts festive hats on wizards and selected creatures, **Snow** lets it fall lightly or heavily, and the **Snowman** takes the place of the Shadow Tree.

🐉 Turn on the **Dragon Skin** to summon Emerald and Ruby Dragons! The secret to their appearance, though, is yours to uncover through arcane studies.

🔅 Dim the **Team Markers** to fade the colored team highlights. Ideal for clean screenshots, especially with the battle UI hidden, or for the extra challenge of guessing which unicorn is yours mid-battle.

🏷️ Turn on the **Class Suffix** to append the class to wizard names in battle. A complete taboo reference is available [here](https://wwwweb.github.io/CRMod/cr-taboo-reference.html).

---

## ⌨️ Keyboard Reference
A quick overview of all mod key bindings is available in the [Keyboard Reference](https://wwwweb.github.io/CRMod/CRModKeyboardReference.html).

<p align="left">
<a href="https://wwwweb.github.io/CRMod/CRModKeyboardReference.html">
<img src="https://wwwweb.github.io/CRMod/images/html-preview/CRModKeyboardReference-top-preview.png" width="30%"/>
</a>
</p>

---

## 🃏 Taboo Reference
A complete overview of all taboos and how they filter spells is available in the [Taboo Reference](https://wwwweb.github.io/CRMod/cr-taboo-reference.html).

Thanks to avolebva's careful work, meaningful taboo combinations are available as named wizard classes. Async Creator, Taboo Display, and Wizard Skin support wizard classes for configuration and display.

<p align="left">
<a href="https://wwwweb.github.io/CRMod/cr-taboo-reference.html">
<img src="https://wwwweb.github.io/CRMod/images/html-preview/cr-taboo-reference-preview.png" width="30%"/>
</a>
</p>

---

## 🔧 Installation

For the **first installation**, apply the following steps:
1. BepInEx is a modding framework needed as a link between the game and CRMod. Download **[BepInEx 5.4.23.5](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.5/)** (the zip under Assets) and extract it into your Chaos Reborn folder. This is the folder where Steam or another game manager installed the game, e.g. `C:\SteamLibrary\steamapps\common\ChaosReborn`.
   - **Windows (Steam, 64 bit):** use [BepInEx_win_x64_5.4.23.5.zip](https://github.com/BepInEx/BepInEx/releases/download/v5.4.23.5/BepInEx_win_x64_5.4.23.5.zip)
   - **Windows (GOG, 32 bit):** use [BepInEx_win_x86_5.4.23.5.zip](https://github.com/BepInEx/BepInEx/releases/download/v5.4.23.5/BepInEx_win_x86_5.4.23.5.zip)
   - **Linux/Mac:** see [below](#linux--mac)

   > ⚠️ Make sure you download the BepInEx version that matches your Chaos Reborn installation (32/64 bit). In your Chaos Reborn folder you will find either `ChaosRebornWin64.exe` or `ChaosRebornWin32.exe`. Use BepInEx 5.4.x only - version 6 is not compatible.
2. Download **`CRMod-v1.15.0.zip`** from the [Releases page](https://github.com/wwwweb/CRMod/releases) and extract it into the same folder. The files will drop into the right places automatically
   > 🧙 Advanced wizardry: Those who know what they are doing may alternatively download individual mod files or clone the repository directly into their Chaos Reborn folder.
3. Launch the game once, then close it. BepInEx will finalize its setup.
4. Launch the game again. Now the mods are active.
   > Troubleshooting: If you are not sure if BepInEx and CRMod loaded, check `BepInEx\LogOutput.log`. The mod names should appear there.

For **updating from a previous version** of CRMod:
- If you are updating from CRMod v1.11.0 or newer, use the Chaos Manager. Click on the **MODS** button (called **Mod Manager** before v1.15.0) on the login screen and check for updates. Alternatively, update can be applied manually like for versions below v1.11.0.
- If you are updating from a version below CRMod v1.11.0, apply steps 2 and 4 of the installation procedure above (i.e. CRMod download and extract, game launch). Steps 1 and 3 can be omitted.


Your folder structure should look like this afterwards:
```
ChaosReborn\
    ChaosRebornWin64.exe
    winhttp.dll                         ← added by BepInEx
    BepInEx\
        CRMod.core\                     ← from here on added by CRMod
            CRMod.ChaosManager.Core.dll
        patchers\
            CRMod.ChaosManager.dll
        plugins\
            CRMod.AsyncCreator.dll
            CRMod.AsyncLobbyFix.dll
            CRMod.AsyncReadyStatus.dll
            CRMod.BattleEmotes.dll
            CRMod.BotCamp.dll
            CRMod.BotRevenge.dll
            CRMod.ChaosManager.dll
            CRMod.ChatCommand.dll
            CRMod.EquipSort.dll
            CRMod.FabricFix.dll
            CRMod.GearShift.dll
            CRMod.HeightMap.dll
            CRMod.InfiniteWardrobe.dll
            CRMod.LimboLuck.dll
            CRMod.LinkSwap.dll
            CRMod.MageMemo.dll
            CRMod.MapCam.dll
            CRMod.MapPreview.dll
            CRMod.MapSetup.dll
            CRMod.RandomEquip.dll
            CRMod.Replay.dll
            CRMod.SetupWizard.dll
            CRMod.TabooDisplay.dll
            CRMod.TeamPing.dll
            CRMod.WizardSkin.dll
        config\
            maps\
                2_Backbone.jpg
                ... (all map images)
                6_Triple_Double.jpg
```

### Linux / Mac

Linux and macOS are supported by BepInEx and CRMod, but step 1 of the installation above needs some extra steps. Chaos Reborn is usually run as a Windows game through a compatibility layer (Proton/Crossover/...), so the Windows version of BepInEx is used, and the game has to be launched with an additional command line parameter or compatibility layer setting, especially regarding `winhttp.dll`. The exact steps depend on your setup and are easy to find via a web search for BepInEx + Your system. I have not tested this myself, so please look up the exact parameter for your platform.

Untested on Linux/Mac - feedback welcome.

### 🗑️ Uninstall

To enable or disable individual mods without uninstalling, use the Chaos Manager on the login screen. To remove all mods entirely, remove the `BepInEx` folder and `winhttp.dll` from your Chaos Reborn folder.

---

## 📡 Setting up own report formats and Discord connection (optional)

The chat command mod supports multiple configurable report formats. Reports can optionally be sent to Discord.

1. Launch the game with the Chat Command mod active. On first launch, an initial configuration is created in `BepInEx\config\CRMod.ChatCommand.cfg`. You can test the report feature with the **REPORT** button on the end screen or by typing `/report` in battle chat. With the command, the report should appear in chat (visible only to you by default) and is copied to clipboard for manual transport.
2. If you want to configure own report formats, open `BepInEx\config\CRMod.ChatCommand.cfg` in any text editor. It provides two pre-defined report formats and a help to add your own format. The different formats can be used in game by typing `/report formatname`.
3. If you want to connect to Discord, in your Discord server: **Server Settings → Integrations → Webhooks → New Webhook**
4. Copy the Webhook URL and set it in the config file `BepInEx\config\CRMod.ChatCommand.cfg` at the according format
   ```ini
   WebhookUrl=https://discord.com/api/webhooks/...
   ```
5. Save the file and restart the game (or type `/reloadconfig` in battle chat).
6. Test the connection by sending a report. Type `/reportdiscord` (with optional template name from the config file where you set the Webhook URL) in battle chat. The report should appear in the Discord channel you used in step 3.

---

## 💡 Got a mod idea?

Rule of thumb: Mods can **read and display** most of what the game sends to your client, and **automate** most of what you can click yourself: lobby setup, chat commands, UI interactions. What's out of reach is anything the **server decides**: cast results, combat outcomes, balance, new cards.

Ideas and suggestions are welcome. Open an issue or drop a message on [Discord](https://discord.gg/HPHEnHvt4e).

---

## 🙏 Acknowledgements

CRMod would not be where it is without the small but dedicated Chaos Reborn community. Thanks for the ideas, the feedback, and the willingness to install mods from a stranger on the internet.

Special thanks to **avolebva** for designing the wizard classes and for allowing their integration into CRMod.

---

## Disclaimer

This is private fan work. No guarantee that it works, no warranty that it doesn't break something. See the License for details.

Tested under Windows 11 with the Steam version (64 bit) and GOG version (32 bit) of Chaos Reborn.

---

## 📜 License

Code: [MIT](LICENSE) — © 2026-2027 Blubber

Images (`BepInEx/config/maps/`): [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

---

## 🖼️ Mod Gallery

<table>
<tr>
<td align="center" width="50%">
<img src="https://wwwweb.github.io/CRMod/images/mods/asynccreator.jpg" width="100%"/><br/>
<sub><b>Async Creator</b></sub>
</td>
<td align="center" width="50%">
<img src="https://wwwweb.github.io/CRMod/images/mods/asyncreadystatus.jpg" width="100%"/><br/>
<sub><b>Async Ready Status</b></sub>
</td>
</tr>
<tr>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/emotes.jpg" width="80%"/><br/>
<sub><b>Battle Emotes</b> - Emote menu</sub>
</td>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/wp.gif" width="30%"/><br/>
<sub><b>Battle Emotes</b> - <code>!wp</code></sub>
</td>
</tr>
<tr>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/botcamp.jpg" width="100%"/><br/>
<sub><b>Bot Camp</b></sub>
</td>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/botrevenge.jpg" width="80%"/><br/>
<sub><b>Bot Revenge, Replay & Chat Commands</b> - Rematch, Save Replay & Report</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/chaosmanager.jpg" width="70%"/><br/>
<sub><b>Chaos Manager</b></sub>
</td>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/chatcommand-report.jpg" width="100%"/><br/>
<sub><b>Chat Commands</b> - Report</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/chatcommand.jpg" width="50%"/><br/>
<sub><b>Chat Commands</b> - Discord report</sub>
</td>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/equipsort.jpg" width="80%"/><br/>
<sub><b>Equip Sort</b></sub>
</td>
</tr>
<tr>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/gearshift.jpg" width="100%"/><br/>
<sub><b>Gear Shift</b></sub>
</td>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/heightmap.jpg" width="100%"/><br/>
<sub><b>Height Map</b></sub>
</td>
</tr>
<tr>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/infinitewardrobe.jpg" width="100%"/><br/>
<sub><b>Infinite Wardrobe</b></sub>
</td>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/limboluck.jpg" width="80%"/><br/>
<sub><b>Limbo Luck</b></sub>
</td>
</tr>
<tr>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/magememo.jpg" width="100%"/><br/>
<sub><b>Mage Memo</b></sub>
</td>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/mapcam-keys.jpg" width="90%"/><br/>
<sub><b>Map Cam</b> - Battle mod menu & camera keys</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/mapcam-zoom.jpg" width="100%"/><br/>
<sub><b>Map Cam</b> - Zoom & UI hide</sub>
</td>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/mappreview.jpg" width="100%"/><br/>
<sub><b>Map Preview</b></sub>
</td>
</tr>
<tr>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/mapsetup.jpg" width="100%"/><br/>
<sub><b>Map Setup & Map Preview</b></sub>
</td>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/randomequip.jpg" width="100%"/><br/>
<sub><b>Random Equip & Fabric Fix</b></sub>
</td>
</tr>
<tr>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/replay.jpg" width="70%"/><br/>
<sub><b>Replay</b></sub>
</td>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/setupwizard.jpg" width="100%"/><br/>
<sub><b>Setup Wizard</b></sub>
</td>
</tr>
<tr>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/taboodisplay.jpg" width="100%"/><br/>
<sub><b>Taboo Display</b></sub>
</td>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/teamping.jpg" width="100%"/><br/>
<sub><b>Team Ping</b></sub>
</td>
</tr>
<tr>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/wizardskin.jpg" width="100%"/><br/>
<sub><b>Wizard Skin</b> - Dragon Skin & Winter Skin</sub>
</td>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/wizardskin-winter.jpg" width="100%"/><br/>
<sub><b>Wizard Skin</b> - Winter Skin, Snow & Snowman</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/wizardskin-labels.jpg" width="50%"/><br/>
<sub><b>Wizard Skin</b> - Wizard Aura & Class Labels</sub>
</td>
<td align="center">
<img src="https://wwwweb.github.io/CRMod/images/mods/moon-CRMod.gif" width="40%"/><br/>
<sub><b>Battle Emotes</b> - <code>!moon</code></sub>
</td>
</tr>
</table>
