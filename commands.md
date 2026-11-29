# BOIII-Community useful commands:

## Table of Contents
* [Trackers](#trackers)
* [pause_hard](#pause_hard)
* [Controller](#controller)
* [Easter Eggs](#easter-eggs)
* [Discord Rich Presence](#discord-rich-presence)
* [Workshop Mods](#workshop-mods)
* [flashscripthashes](#flashscripthashes)
* [Debugs](#debugs)

## Trackers
> Enable all trackers
> ```
> toggletrackers
> ```
> Clear all enabled trackers
> ```
> cleartrackers
> ```
> Toggle trackers text labels
> ```
> drawTrackerLabels
> ```

---

> Draw Child GSC and CSC variable counts
> ```
> drawScriptUsage
> ```
> Draw Child GSC variable count - Grenade/Equipment/Box Error
> ```
> drawScriptUsageGSC
> ```
> Draw Child CSC variable count - Gorod Krovi Freeze Error
> ```
> drawScriptUsageCSC
> ```

---

> Draw Vehicle Damage (VD) string refcount ("Hitmarker" Freeze)
> ```
> drawVDRefCount
> ```

> Draw cumulative vehicle damage hits ("Hitmarker" counter)
> ```
> drawVehicleHits
> ```

---

> Draw G-Spawn and Entities active counts
> ```
> drawEntities
> ```

---

> Draw both Reset value and countdown timer
> ```
> drawReset
> ```
> ```
> drawResetValue
> ```
> ```
> drawResetTimer
> ```

---

> Draw both FrameTime value and countdown timer
> ```
> drawFrameTime
> ```
> ```
> drawFrameTimeValue
> ```
> ```
> drawFrameTimer
> ```

---

> Draw Darkness value
> ```
> drawDarkness
> ```

---

> Draw server time
> ```
> drawServerTime
> ```

> Draw level time
> ```
> drawLevelTime
> ```

---

> Draw Yaw angle (warns Turn Left / Turn Right when exceeding ±1,000,000)
> ```
> drawViewAngles
> ```

> Draw player movement velocity
> ```
> drawVelocity
> ```

> Draw player X, Y, Z coordinates
> ```
> drawPosition
> ```

## pause_hard

> Opens a message box that freezes the game and delays the 25 day error
> ```
> pause_hard
> ```

> Prevents connection timeout disconnects while using `pause_hard` in co-op
> ```
> sv_timeout 1800
> ```
> ```
> cl_timeout 3600
> ```


## Controller

> Change controller button icons (0 = Auto, 1 = Xbox, 2 = PlayStation)
> ```
> gpad_glyphs [0-2]
> ```

> Time to hold the `use` button to activate use
> ```
> g_useholdtime [0-1000]
> ```

## Easter Eggs

> Easter Egg speedrun verification (cheat-protects extra dvars and hides most in-game trackers)
> ```
> cg_ee [0-1]
> ```
> - When `cg_ee` is set to `1`, the following dvars and commands are cheat protected:  
> `cg_fovscale`, `g_useholdtime`, `cg_drawPosition`, `cg_drawViewAngles`, `pause_hard` and all debug trackers (only `cg_drawVelocity` is shown)
>
> *[BOIII-Community Changelog r1792 - October 27, 2026](https://gitlab.com/boiii-community/BOIII-Community/-/blob/main/changelog.md#r1792---october-27-2026)*

## Discord Rich Presence

> Will hide map name, round number and game timer from Discord Rich Presence
> ```
> discord_streamer_mode [0-1]
> ```

## Workshop Mods

> Download Steam Workshop mods directly into your `mods/` folder
> ```
> mod_download <WorkshopModID>
> ```
> Check manually for updates on the currently loaded mod
> ```
> mod_update
> ```
> Commands to load/unload mods wherever in the menu
> ```
> mod_load <WorkshopModID>
> ```
> ```
> mod_unload
> ```
> *[BOIII-Community Changelog r1733 - September 9, 2026](https://gitlab.com/boiii-community/BOIII-Community/-/blob/main/changelog.md#r1733---september-9-2026)*

## flashscripthashes

> Manually trigger flash script checksums on screen
> ```
> flashscripthashes
> ```
> **Move `flashscripthashes`:**  
> If you want to keep your camera/LiveSplit/images in the top left corner below the identifier, you can adjust the position of the `flashscripthashes` so they don't overlap:
> ```
> cg_flashScriptHashesX [2-280]
> ```
> ```
> cg_flashScriptHashesY [22-50]
> ```
> *(Note: The Identifier in the very top-left corner cannot be moved)*

## Debugs
> ```
> scriptusage
> ```
> ```
> stringusage
> ```
> ```
> printentities
> ```

> Opens logs folder (`boiii_players/logs/`)
> ```
> openlogs
> ```