## CIT Resewn Continuation 1.2.2-fork.18+26.3

Fabric beta for Minecraft 26.3. It brings Fabric up to date with the fixes in the 26.3 NeoForge beta.

### Fixed

* Rules that match a name, lore or custom data can now override a server-supplied `item_model`. General rules still respect the server's model.
* Fixed a crash with Improved Transparency enabled when an item display in the world showed an item with a custom enchantment glint.
* Fixed a crash ("Components not bound yet") when another mod draws an item before a world has loaded, such as on the title screen. Thanks to Wyvest for the fix.

### Installation

Install `citresewn-continuation-1.2.2-fork.18+26.3.jar` in your client's `mods` folder, along with Fabric API. Defaults are included, so don't install the standalone defaults jar. Mod Menu and Cloth Config are optional and enable the settings screen.

### Beta feedback

On our test PC, Minecraft 26.3 sometimes crashed during startup or resource pack reloads, both with and without this mod. If something goes wrong for you, please [report it on GitHub](https://github.com/EthanVisagie/CIT-Resewn-Continuation/issues) with your Java and Fabric Loader versions, the packs you used and your latest log.
