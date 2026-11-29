# BOIII-Community useful commands:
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

> Draw Vehicle Damage (VD) string refcount
> ```
> drawVDRefCount
> ```

> Draw cumulative vehicle damage hits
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

> Draw Yaw angle (warns Turn Left / Turn Right when exceeding ±1,000,000)
> ```
> drawViewAngles
> ```

---

> Draw player movement velocity
> ```
> drawVelocity
> ```

---

> Draw player X, Y, Z coordinates
> ```
> drawPosition
> ```

---

> Time to hold the `use` button to activate use
> ```
> g_useholdtime [0-1000]
> ```

---

> Opens a message box that suspends the game and delays the 25 day error
> ```
> pause_hard
> ```

---

> Prevents connection timeout disconnects while using `pause_hard` in co-op
> ```
> sv_timeout 1800
> ```
> ```
> cl_timeout 3600
> ```

---

> Will hide map name, round number and game timer from Discord Rich Presence
> ```
> discord_streamer_mode [0-1]
> ```

---

> Change controller button icons (0 = Auto, 1 = Xbox, 2 = PlayStation)
> ```
> gpad_glyphs [0-2]
> ```

---

> Downloads Workshop mod into your `mods/` folder
> ```
> mod_download <WorkshopModID>
> ```

> Commands to load mods wherever in the menu
> 
> ```
> mod_load <WorkshopModID>
> ```
> ```
> mod_unload
> ```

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

> Opens logs folder
> ```
> openlogs
> ```
