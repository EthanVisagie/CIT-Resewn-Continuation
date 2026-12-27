## CIT Resewn Continuation 1.2.2-fork.17+26.3

NeoForge beta for Minecraft 26.3.

### What's new

* NeoForge is now supported on 26.3, including custom item models, armor, elytra and enchantment glints.
* Includes these fixes made since the 26.3 Fabric beta:
  * Rules that match a name, lore or custom data can now override a server-supplied `item_model`. General rules still respect the server's model.
  * Fixed a crash with Improved Transparency enabled when an item display in the world showed an item with a custom enchantment glint.
  * Fixed a crash ("Components not bound yet") when another mod draws an item before a world has loaded, such as on the title screen. Thanks to Wyvest for the fix.

### Installation

Install `citresewn-continuation-neoforge-1.2.2-fork.17+26.3.jar` in your client's `mods` folder. Defaults are included. Cloth Config is optional and enables the settings screen.

### Beta feedback

On our test PC, Minecraft 26.3 sometimes crashed during startup or resource pack reloads, both with and without this mod. If something goes wrong for you, please [report it on GitHub](https://github.com/EthanVisagie/CIT-Resewn-Continuation/issues) with your Java and NeoForge versions, the packs you used and your latest log.
