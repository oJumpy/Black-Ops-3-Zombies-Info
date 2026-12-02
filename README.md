<h1 align="center">BO3 Zombies Infos for High Rounders</h1>

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/c/ce/Transparent.gif" width="119" height="1" alt="" /><a href="https://github.com/oJumpy/BOIII-T7-Zombies-AutoTimers"><img src="assets/badge-autotimer.svg" alt="LiveSplit AutoTimer"></a>
  &nbsp;
  <a href="commands.md"><img src="assets/badge-commands.svg" alt="BOIII Commands"></a><img src="https://upload.wikimedia.org/wikipedia/commons/c/ce/Transparent.gif" width="62" height="1" alt="" />
</p>

<p align="center">
  <a href="https://docs.google.com/spreadsheets/d/1-c85Fazc0h1Swi5EEIgGgTfXB3mFmIOZBzWQkaj7mes/edit?gid=1423684734#gid=1423684734"><img src="https://img.shields.io/badge/Google%20Sheets-Leaderboards%20/%20Averages-grey?style=for-the-badge&logo=googlesheets&logoColor=white&labelColor=0F9D58" alt="Leaderboards / Solo Averages"></a>
  &nbsp;
  <a href="https://docs.google.com/spreadsheets/d/1z7OWzh2xMY5oA12GQIj3_kdVJOrK0BRunPw0Jy3ND88/edit?gid=0#gid=0"><img src="https://img.shields.io/badge/Google%20Sheets-SPH%20Calculator-grey?style=for-the-badge&logo=googlesheets&logoColor=white&labelColor=0F9D58" alt="SPH Calculator"></a>
</p>

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/c/ce/Transparent.gif" width="64" height="1" alt="" /><a href="https://docs.google.com/spreadsheets/d/1tZzWyMXOmVbWzf9ZrgWBRRMjJwL7Xfpze-X9_pz7PpU/edit?gid=0#gid=0"><img src="https://img.shields.io/badge/Google%20Sheets-Reset%20/%20Entities-grey?style=for-the-badge&logo=googlesheets&logoColor=white&labelColor=0F9D58" alt="Reset/Entities Spreadsheet"></a>
  &nbsp;
  <a href="https://docs.google.com/spreadsheets/d/1EHfs-Lb9yy_EahHVTvN8M3QsKiY_X3Prn09-EtJT0d8/edit?gid=601464579#gid=601464579"><img src="https://img.shields.io/badge/Google%20Sheets-All%20CSV%20Data-grey?style=for-the-badge&logo=googlesheets&logoColor=white&labelColor=0F9D58" alt="All CSV Data / Weapon Orders"></a><img src="https://upload.wikimedia.org/wikipedia/commons/c/ce/Transparent.gif" width="21" height="1" alt="" />
</p>

## Table of Contents

* **Setup**
  * [Overlays Crash Warning](#overlays-crash-warning)
  * [Sleep / Hibernate Guide](#sleep--hibernate)
    * [Testing & Choosing What Works FOR YOU](#testing--choosing-what-works-for-you)
  * [Workshop Mods](#workshop-mods)
* **Mechanics / Infos**
  * [AATs (Alternate Ammo Types) & Lucky Crit](#aats-alternate-ammo-types)
  * [Frozen / Torso / Invisible Zombie Rounds](#frozen-rounds)
  * [Shadows of Evil Death Barrier Timings](#shadows-of-evil-death-barrier-timings)
    * [Shadows of Evil Death Barrier Calculator](#shadows-of-evil-death-barrier-calculator)
  * [Weighted Mystery Box Weapons](#weighted-weapons)
  * [25 Day Error & Bypass](#25-day-error-bypass)
* **Errors**
  * [How To Read The Error Tracker (LiveSplit)](#how-to-read-livesplit-error-tracker)
  * [Rags Slams / Nade Swap Error](#rags-slams--nade-swap--nade-cancel-error)
  * [Throwable Equipment Error](#throwable-equipment-error)
  * [“Hitmarker” Freeze](#vehicle-damage-vd-refcount-freeze)
  * [Skull of Nan Sapwe Error](#skull-of-nan-sapwe-error)
  * [Early Reset / G_Spawn Error](#early-reset--g_spawn)
  * [Shadows of Evil Errors (Physics & G_Spawn)](#shadows-of-evil-errors)
  * [Gorod Krovi Freeze (CSC Leaks)](#gorod-krovi-freeze)
  * [Box Error (GSC Thread Leaks)](#box-error)
  * [25 Day Error](#25-day-error)
* **Niche Knowledge**
  * [Darkness](#darkness)
    * [Darkness Video + Images](#darkness-video--images)
  * [Instakill Drop Behavior](#instakill-drop-behavior)
  * [The Giant Free Perk Bottle](#the-giant-free-perk-bottle)
  * [Bugs/Parasites Behavior on Shadows of Evil](#bugsparasites-behavior-on-shadows-of-evil)
  * [Special Enemies Spawn Delays](#special-enemies-delay)
  * [Der Eisendrache Dogs Health Bug](#der-eisendrache-dogs-health-behavior)
  * [Specialist Charge Rates](#specialist-charge-rate)
  * [Upgraded Sword Behavior](#upgraded-sword-behavior)
  * [Trap Immunity / Panzer Flame Glitch](#trap-immunity--panzer-flame-glitch)
  * [Broken Randomize Function](#broken-randomize-function)
  * [Weighted Weapons](#weighted-weapons)
  * [Shadows of Evil Pods odds](#shadows-of-evil-pods-odds)
  * [Revelations Zombie Despawns](#revelations-zombie-despawns)
  * [TODO](#todo)

---

# Overlays Crash Warning

> [!CAUTION]
> **Having ANY kind of external overlay enabled while playing High Round Zombies games is a massive instability risk and can easily crash your game.** 
>
> While this is somewhat common knowledge in the community, it is very easily forgotten and ruins countless high round runs (like accidentally bringing up the Steam overlay mid game). You should completely disable **every kind of external overlay** before starting a run.

**Known Overlays that cause crashes:**
* **Steam Overlay**
* **Discord Overlay**
* **Xbox Game Bar**
* **NVIDIA GeForce Experience**
* **AMD Radeon Overlay**
* **MSI Afterburner**
* *Literally any other third party software that draws over your game.*

### How to Disable the Steam Overlay:
1. Open **Steam**.
2. Click on "**Steam**" in the top-left corner.
3. Click on "**Settings**".
4. On the left sidebar, select the "**In Game**" tab.
5. Toggle **OFF** the setting that says: *"Enable the Steam Overlay while in-game"*.

### How to Disable the Discord Overlay:
1. Open **Discord**.
2. Click on the **User Settings** (the gear icon ⚙️) next to your profile picture at the bottom left.
3. Scroll down the left sidebar to the **Activity Settings** section and click on **Game Overlay**.
4. Toggle **OFF** the setting that says: *"Enable in-game overlay"*.

### How to Disable the Xbox Game Bar (Windows):
1. Open Windows **Settings** (Press `Windows Key + I`).
2. Click on **Gaming**.
3. Select **Xbox Game Bar** (or just **Game Bar** depending on your Windows version).
4. Toggle **OFF** the switch at the top.

> [!IMPORTANT]
> Make sure you also go into the settings of your **GPU software** or **any other third party software that draws over your game** to ensure their respective in-game overlays are fully disabled.

---

# Sleep / Hibernate

*Disclaimer: While this method works for most players, results can vary depending on your specific PC configuration. Always test first.*

**1. Close Unnecessary Programs**
* Before putting your PC to sleep/hibernate, close **all programs** except:
  * **Black Ops 3** (required)
  * **Livesplit** (optional)
* **Crucially, close applications like OBS or Voicemeeter**, as they are known to cause instability during sleep/hibernate cycles.
* Running other applications in the background increases the chance of crashes.

**2. Configure Windows Power Settings**
This step is critical to prevent Windows from interfering with the suspended game.

**Part A: Basic Power & Sleep Settings**
1. Open Windows **Settings** (Windows Key + I).
2. Go to **System > Power & Sleep**. (You can also search for "**Power and Sleep Settings**" in the Start Menu).
3. Under **Screen**, set *"When plugged in, turn off after"* to Never.
4. Under **Sleep**, set *"When plugged in, PC goes to sleep after"* to Never.

**Part B: Advanced Power Plan Settings**
1. In the same Power & Sleep window, click "**Additional power settings**" on the right. (You can also search for "Choose a power plan" in the Start Menu).
2. Select the "**High performance**" plan, then click "**Change plan settings**" next to it.
3. On the next screen, click "**Change advanced power settings**".
4. A new window will open. Configure the following settings exactly:
   * **Hard disk** > **Turn off hard disk after:** Set to **0** (**Never**).
   * **Sleep** > **Sleep after**: Set to **0** (**Never**).
   * **Sleep** > **Allow hybrid sleep**: Set to **On**.
   * **Sleep** > **Hibernate after**: Set to **0** (**Never**).
   * **Sleep** > **Allow wake timers**: Set to **Disable**.
5. Click Apply and then OK.

**3. Lower FPS When Paused**

Once your game is paused, open the console (`~` key) and enter:

`/com_maxfps 10`

This reduces system load while the game is suspended.

![](https://github.com/user-attachments/assets/dc26d8d2-b58e-42fb-b35b-74cdea2e361e) 
![](https://github.com/user-attachments/assets/d6c0fefa-c1a2-4f06-852d-8160cf9fe6e7)

![](https://github.com/user-attachments/assets/7a1d39b3-45de-4515-912b-1cf814cf8180) 

![](https://github.com/user-attachments/assets/7f126f70-3302-4241-a7d1-c2a4878ac927)

![](https://github.com/user-attachments/assets/e1712922-317b-4f46-874f-cb53319871cc)
![](https://github.com/user-attachments/assets/54cca9bc-8709-4b0e-bb03-a252d9963092)

#

## Testing & Choosing What Works **FOR YOU**
**Important**: One method will reliably work for your system, but you need to test to determine which one.

1. **Test on Round 1**
   * Start a game, pause on Round 1, and put your PC to sleep/hibernate.
   * Wake the PC and check if the game is stable.
2. **Hibernate Test (Try First)**
   * Try to hibernate your PC 10 times in your Round 1 test.
   * If the game never crashes, hibernation is safe for you.
3. **Sleep Test (If Hibernate Fails)**
   * If hibernation causes **crashes**, repeat the test 10 times using **Sleep** instead.
   * For users where hibernate fails, sleep will work perfectly.

My Experience (Jumpy):
For me, hibernation crashes my game almost every time by the 3rd attempt. Sleep, however, has no issues. Your experience may differ, so testing is essential.

Note on Crashes: If your PC regularly crashes when attempting to sleep/hibernate *outside of the game*, it may indicate a system issue.

For the purpose of pausing your game overnight, there is no difference.
* Both will preserve your game.
* Both are resistant to power loss. If power goes out while your PC is asleep or hibernated, your game will not be lost.

---

# Workshop Mods

## [Strat Tester - Highlight & SPH](https://steamcommunity.com/sharedfiles/filedetails/?id=3715324145)
https://steamcommunity.com/sharedfiles/filedetails/?id=3715324145

Not the greatest strat tester, but it’s best we’ve got

## [Zombies Community patch](https://steamcommunity.com/sharedfiles/filedetails/?id=3003539961)
https://steamcommunity.com/sharedfiles/filedetails/?id=3003539961

## [Zombies Community patch 4Modderz](https://steamcommunity.com/sharedfiles/filedetails/?id=3228882538)
https://steamcommunity.com/sharedfiles/filedetails/?id=3228882538

<h3 align="center"><em>Aesthetic Mods</em></h3>

<table align="center">
  <tr>
    <th width="280" align="center">Ascendance</th>
    <th width="280" align="center">DS4C</th>
  </tr>
  <tr>
    <td align="center">
      <a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3652135484">
        <img src="https://github.com/user-attachments/assets/d32f0b0f-4066-4ab1-b254-55facbc99a57" width="250"/>
      </a>
      <br><br>
      By <a href="https://steamcommunity.com/profiles/76561199211441639/myworkshopfiles?appid=311210">oJumpy</a>
    </td>
    <td align="center">
      <a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3566816837">
        <img src="https://github.com/user-attachments/assets/29cb6bd4-1c44-4474-bba7-0e6a884989ad" width="250"/>
      </a>
      <br><br>
      By <a href="https://steamcommunity.com/id/Death_Storm44/myworkshopfiles?appid=311210">Death_Storm4</a>
    </td>
  </tr>
</table>

<br>

---

# AATs (Alternate Ammo Types) 

1 Unit = 1 Inch or 2.5 Cm

**Dead Wire**
* **Activation Chance:** 20% per bullet.
* **Player Cooldown:** 5 seconds.
* **Global/Coop Cooldown:** 2 seconds.
* **Kill Limit:** Max of 9 zombies (The initial target + chains to 8 additional zombies).
* **Radius:** Will chain to zombies within a 120 unit radius (10 feet) of the initial target.

**Fire Works**
* **Activation Chance:** 10% per bullet.
* **Player Cooldown:** 20 seconds.
* **Global/Coop Cooldown:** 10 seconds.
* **Radius:** Targets zombies within a 600 unit radius (50 feet / 15 meters).
* The summoned weapon physically spawns 56 units above the zombie, fires 10 bullets over 10 frames, and runs up to 3 Line of Sight (LOS) checks per zombie to make sure they aren't behind walls.

**Turned**
* **Activation Chance:** 15% per bullet.
* **Player Cooldown:** 15 seconds.
* **Global/Coop Cooldown:** 8 seconds.
* **Lifespan/Kill Limit:** The Turned zombie lasts for exactly 20 seconds OR until it reaches a maximum of 12 kills whichever happens first.
* When a zombie is initially Turned, it creates a small "blast" (aka Thunder Wall Effect) that flings and kills up to 3 nearby zombies within a 90 unit radius.

**Blast Furnace**
* **Activation Chance:** 15% per bullet.
* **Player Cooldown:** 15 seconds.
* **Global/Coop Cooldown:** 0 seconds (None).
* **Radius:** Ignites zombies within a 120 unit radius (10 feet) of the explosion point.
* The burn damage is applied over time via 6 "ticks" that occur every 0.5 seconds (lasting exactly 3 seconds before the zombies fully die).

**Thunder Wall**
* **Activation Chance:** 25% per bullet.
* **Player Cooldown:** 10 seconds.
* **Global/Coop Cooldown:** 0 seconds (None).
* **Kill Limit:** Flings/kills a maximum of 6 zombies.
* **Radius:** 180 unit range (15 feet).
* Thunder Wall uses `VectorDot` (dot products) to calculate the player's viewing angle. Because the shockwave travels away from the player, it only flings zombies standing **behind** the initial target you shot. Any zombies standing in front of the target (closer to you) will be completely ignored by the blast. They must be within the 180 unit forward cone.

### Lucky Crit
Lucky Crit gives you **2 additional chances** for an AAT to activate on a single bullet.<br>
So you get **3 chances per bullet** to proc an AAT.<br>
It does **NOT** bypass, reduce or ignore the AATs cooldowns.

**New Activation Chance with Lucky Crit**
- **Dead Wire:** 20% --> ~48%
- **Fire Works:** 10% --> ~27%
- **Turned:** 15% --> ~38%
- **Blast Furnace:** 15% --> ~38%
- **Thunder Wall:** 25% --> 57%

---

# Frozen Rounds

### **Universal**
Things like Fireworks, Turned (explosion effect), Thunder Wall, Flogger, Ice Staff

These are the rounds where **Universal** things will **NOT** kill zombies properly:
> ## **121, 123, 127, 129, 133, 135, 140, 141, 143, 150, 152, 153, 154, 162+**

### Shadows of Evil - Unupgraded Sword

Rounds where the **Unupgraded Sword** kills zombies properly, with just **ONE** slam:
> ## **1-126, 128, 130-132, 134-139, 142, 144-149, 151, 155-161**

Rounds Where the **Unupgraded Sword** does NOT kill zombies with just **ONE** slam, makes zombies one shot:
> ## **127, 129, 133, 140, 141, 143, 150, 152-154, 162+**

### Der Eisendrache - Bows

Rounds where the **Bows** kills zombies properly:

**Lightning Bow:**
> ## **1-112, 116-121, 123, 126, 127, 131, 135, 137-139, 141, 143, 152, 154, 162+**

**Fire Bow:**
> ## **1-120, 122, 124-126, 128, 130-132, 134, 136-139, 142, 144-149, 151, 155-161**

---

### Shadows of Evil Death Barrier Timings

* The Out-Of-Playable-Area (OOPA) monitor checks your position every 3 seconds and will kill you if you are not in a playable area. For simplicity, we will call it the **Death Barrier**.

* These timings are only accurate after a `fast_restart`. A normal `map_restart` can give you a different starting time for the first check.

* Additionally, your character adds an offset to the **Death Barrier** check:

| Boxer | Detective | Jessica | Nero |
| :---: | :---: | :---: | :---: |
| 0.85 | 1.00 | 1.15 | 1.30 |

* For example, playing as Boxer means the **Death Barrier** first checks your position at 0.85, then 3.85, then 6.85, then 9.85, and so on.

* Opening a door very close to the next **Death Barrier** check can delay it by around 1.7 seconds.

* **Be careful with the timings.** For example, if the check happens at 45.85, do not start running into the **Death Barrier** at 45.70 or 45.80, as you will die if you are still inside when the check happens at 45.85. Wait until slightly after 45.85 before starting your run.

### Timings

| Boxer | Detective | Jessica | Nero |
| ----: | ----: | ----: | ----: |
| 30.85 | 31.00 | 31.15 | 31.30 |
| 33.85 | 34.00 | 34.15 | 34.30 |
| 36.85 | 37.00 | 37.15 | 37.30 |
| 39.85 | 40.00 | 40.15 | 40.30 |
| 42.85 | 43.00 | 43.15 | 43.30 |
| 45.85 | 46.00 | 46.15 | 46.30 |
| 48.85 | 49.00 | 49.15 | 49.30 |
| 51.85 | 52.00 | 52.15 | 52.30 |
| 54.85 | 55.00 | 55.15 | 55.30 |
| 57.85 | 58.00 | 58.15 | 58.30 |
| 1:00.85 | 1:01.00 | 1:01.15 | 1:01.30 |
| 1:03.85 | 1:04.00 | 1:04.15 | 1:04.30 |
| 1:06.85 | 1:07.00 | 1:07.15 | 1:07.30 |
| 1:09.85 | 1:10.00 | 1:10.15 | 1:10.30 |
| 1:12.85 | 1:13.00 | 1:13.15 | 1:13.30 |
| 1:15.85 | 1:16.00 | 1:16.15 | 1:16.30 |
| 1:18.85 | 1:19.00 | 1:19.15 | 1:19.30 |
| 1:21.85 | 1:22.00 | 1:22.15 | 1:22.30 |

**From this point onward, we assume the first door has been opened close to the Death Barrier check**  
This delays the check by around 1.7 seconds, for the second door

| Boxer | Detective | Jessica | Nero |
| ----: | ----: | ----: | ----: |
| 1:26.55 | 1:26.70 | 1:26.85 | 1:27.00 |
| 1:29.55 | 1:29.70 | 1:29.85 | 1:30.00 |
| 1:32.55 | 1:32.70 | 1:32.85 | 1:33.00 |
| 1:35.55 | 1:35.70 | 1:35.85 | 1:36.00 |
| 1:38.55 | 1:38.70 | 1:38.85 | 1:39.00 |
| 1:41.55 | 1:41.70 | 1:41.85 | 1:42.00 |
| 1:44.55 | 1:44.70 | 1:44.85 | 1:45.00 |
| 1:47.55 | 1:47.70 | 1:47.85 | 1:48.00 |
| 1:50.55 | 1:50.70 | 1:50.85 | 1:51.00 |
| 1:53.55 | 1:53.70 | 1:53.85 | 1:54.00 |
| 1:56.55 | 1:56.70 | 1:56.85 | 1:57.00 |
| 1:59.55 | 1:59.70 | 1:59.85 | 2:00.00 |
| 2:02.55 | 2:02.70 | 2:02.85 | 2:03.00 |

The first door is normally opened within the first 1:25. The second door is opened between 1:25 and 3:00.

These are the timings that have worked in my testing. The door delay can shift the timing, depending how close you are to the **Death Barrier** check so keep that in mind when using the table.

### [Shadows of Evil Death Barrier Calculator](https://ojumpy.github.io/Black-Ops-3-Zombies-Info/tools/death-barrier-calculator/)

Use this calculator to generate the Shadows of Evil Death Barrier timings for your character and the time range you want easier.

---

# Errors

<h1 align="center">
  <em><strong>
    I could be wrong about some of this.<br>
    Not everything here is 100% confirmed.<br>
    Reach out if something is wrong.<br>
    I’d love to have second opinions about any of this.<br>
    Corrections and second opinions are very welcome.
  </strong></em>
</h1>

## Rags Slams / Nade Swap / Nade Cancel Error:
 *- **NOT** the same as Grenade / Widows CI Error -*

(Co-Op & Solo)
This is a **different error** from the standard **Throwable Equipment Error**. 
The "Throwable Equipment Error" is caused when you **SUCCESSFULLY** throw equipment. This error, however, is caused by cancelling the throw or rags slams.

### - What Causes This CI Error
Every time you **slam** with **Ragnarok DG-4**, **cancel** a grenade throw or **nade swap**, the game notifies `grenade_pullback` on the player. This creates two threads that never get cleaned up, permanently leaked in the **Child GSC** Pool.

The `beginGrenadeTracking()` thread (waiting for `grenade_fire`)

The `watchGrenadeCancel()` thread (waiting for `grenade_fire`)

After ~**3000 rags slams/nade swaps**, you have ~6000+ stuck threads. The **Child GSC variable** tracks active threads and crashes when it reaches ~130,000.

### - The Fix
**Fully throw ONE grenade, monkey, or trip mine every round to keep it simple or every ~1000/~2000 slams/swaps (or less). That's it.**

When you fully throw a grenade, the game finally triggers `grenade_fire`, and every waiting thread will terminate.

### - Simple Example
* Slam / nade swap **2000 times**
* Throw **1** grenade/monkey/trip mine
* All stuck threads are cleared
* You now can nade swap or slam another **~2000** times
* Repeat

### - Tools to Make This Easier
* [oJumpy's Debugger](github.com/oJumpy/Bo3-Debugger)
  ![](images/image12.png)
* [oJumpy’s Livesplit Script](https://github.com/oJumpy/Livesplit-AutoTimers-BOIII) with Child variable monitor
  
---

## Throwable Equipment Error

### - What Causes This Error
Every time you throw a lethal or tactical grenade (Frags, Monkeys, Gershes, QEDs...), **OR every time a zombie hits you while you have Widow’s Wine**, the game leaves a thread permanently stuck on your player that never gets deleted.

This is a **gradual build up error**. Each throw permanently leaks **1 thread**, a helper struct, and variables in the **Child GSC** pool. When the variable pool reaches the hard limit of **130,000**, the game crashes with a `Connection Interrupted` (CI Error).

### - What Happens?
When you throw a grenade, [`watchForGrenadeDuds()`](https://github.com/oJumpy/t7-zm_scripts/blob/f2ef6d9349da45d14352e748413226605bc6747d/zm/gametypes/_weapons.gsc#L1078) in [`_weapons.gsc`](https://github.com/oJumpy/t7-zm_scripts/blob/f2ef6d9349da45d14352e748413226605bc6747d/zm/gametypes/_weapons.gsc) starts tracking duds on the thrown grenade:

*(Note: When hit with Widow's Wine, [`widows_wine_contact_explosion()`](https://github.com/oJumpy/t7-zm_scripts/blob/f2ef6d9349da45d14352e748413226605bc6747d/zm/_zm_perk_widows_wine.gsc#L249) uses `MagicGrenadeType()` spawning a grenade that explodes instantly. This still triggers `"grenade_fire"` event, basically "throwing" an instant contact grenade).*

```gsc
function checkGrenadeForDud(weapon, isThrownGrenade, player)
{
	self endon("death");
	player endon("zombify");
	...
	for(;;)
	{
		self util::waittill_any_ex(0.25, "grenade_bounce", "stationary", "death", player, "zombify");
		...
	}
}
```

To check for both the grenade dying and the player getting downed/zombified at the same time, it calls [`waittill_any_ex()`](https://github.com/oJumpy/t7-zm_scripts/blob/f2ef6d9349da45d14352e748413226605bc6747d/shared/util_shared.gsc#L531) inside [`util_shared.gsc`](https://github.com/oJumpy/t7-zm_scripts/blob/f2ef6d9349da45d14352e748413226605bc6747d/shared/util_shared.gsc):

```gsc
function waittill_any_ex(vararg)
{
	s_common = spawnstruct();
	...
	for(i = n_start_index; i < a_params.size; i++)
	{
		if(!IsString(a_params[i]))
		{
			e_current = a_params[i];
			continue;
		}
		if(isdefined(e_current))
		{
			e_current thread waittill_string(a_params[i], s_common);
		}
	}
	s_common waittill("returned", str_notify);
	s_common notify("die");
	return str_notify;
}
```

To wait for both entities, `waittill_any_ex()` creates a temporary struct (`s_common`) and starts helper threads on both:
1. A thread on the **grenade** waiting for `"death"`
2. A thread on the **player** waiting for `"zombify"` (`player thread waittill_string(...)`)

This helper thread is supposed to close when `s_common` sends `"die"`, but it's never triggered:

```gsc
function waittill_string(msg, ent)
{
	if(msg != "death")
	{
		self endon("death");
	}
	ent endon("die");
	self waittill(msg);
	ent notify("returned", msg);
}
```

### - Why it Leaks
Because `checkGrenadeForDud` runs on the grenade with `self endon("death");`, the moment the grenade blows up, the grenade entity is deleted.

This instantly kills the loop while waiting. 

Because the script was killed before it finished, **it never reaches the line `s_common notify("die");`**.

The helper thread on the grenade dies because the grenade is gone, but the thread on the **player** is still sitting there waiting for `"zombify"` or `"die"`. Since neither will ever happen, that thread stays stuck on the player forever, leaking 1 thread and keeping `s_common` stuck.

### - Why off-host players Leaving the Game Clears It?
When a non-host player disconnects, the server completely deletes their GSC player entity. This triggers a full memory cleanup of that player, which automatically wipes out all of their stuck threads and variables from the server.

Only works for non-host players. If you’re off-host, you can throw equipment, but you must leave the game afterward to clear up threads.

**Important:** This only clears threads created by non-host players, not the host. That’s why some co-op games still crash even if players leave.

Example:
Non-host players can throw ~2000 nades.
After that, they need to leave the game to reset the error.

For instance, if Player 1, 2, 3, and 4 throw 500 nades each, that accumulates to 2000 nades.
Player 2 and 3 left the game, count went down to 1000, cleared only player 2 and 3, player 1 will never get cleared, so you want the host to avoid throwing nades

Host contribution remains. The host should avoid throwing nades.

### Recommendations (Jug Side First Room):
I'd recommend using[oJumpy’s Livesplit Script](https://github.com/oJumpy/Livesplit-AutoTimers-BOIII) and track `Child Server Variable`

[Here explains how to use the timer script if needed](https://github.com/oJumpy/Livesplit-AutoTimers-BOIII)

**-Only Host can see this-**

it will show as:

`Child GSC: <Current_Value> MAX: <Current_MAX_Value> / 130000`

You wanna focus mostly on the max value
When you first launch Verruckt it will show up as `70000 / 130000`

That's what you want to pay attention to, I recommend most likely if the variable is around 100k and counting up, you want to have a non-host player that's throwing nades to leave and join back. and the variable will stabilise, if it was to start increasing again, repeat.

**-Non-Host Players-**

The player that's throwing nades, can also use the livesplit tracker, to show how many nades he's thrown, the error usually seems to occur around 3500 to 4000 nades thrown.
![](images/image3.png)
So i suggest whenever you have thrown 2000 nades, leave and join back the game.

---

## Vehicle Damage (“VD”) RefCount Freeze
*This was previously known as the “Hitmarker Freeze”.*  
*This issue is **global** and server based, meaning all players in the match contribute to the buildup.*  
*(Technically, this error should be called an **Empty String RefCount Freeze**, but **“VD RefCount Freeze”** will make it easier to understand, since damaging vehicle entities is what triggers it).*

Corrected thanks to [BumbleTree](https://github.com/BumbleTree) in [Issue #2](https://github.com/oJumpy/Black-Ops-3-Zombies-Info/issues/2).

### - What Causes This Freeze
Every time any type of damage hits **any vehicle entity** (Spiders, Meatballs, Bugs), the game runs [`Callback_VehicleDamage`](https://github.com/oJumpy/t7-zm_scripts/blob/main/zm/gametypes/_globallogic_vehicle.gsc#L49) in [`globallogic_vehicle.gsc`](https://github.com/oJumpy/t7-zm_scripts/blob/main/zm/gametypes/_globallogic_vehicle.gsc). This function calls the shared damage feedback script to display a hitmarker:

```gsc
eAttacker thread damagefeedback::update(sMeansOfDeath, eInflictor);
```

Inside [`damagefeedback_shared.gsc`](https://github.com/oJumpy/t7-zm_scripts/blob/main/shared/damagefeedback_shared.gsc#L284), it calls the Engine `PlayHitMarker` function:

```gsc
self PlayHitMarker(hitAlias, damageStage, perkFeedback, damage_feedback_get_dead(victim, mod, weapon, damageStage));
```

We believe it's blank, because vehicle enemies use shared Multiplayer code, `PlayHitMarker` expects a perk icon name (like `"flakjacket"`). In Zombies, enemies don't have perks, so `perkFeedback` is left blank (`undefined`).

When this parameter is left blank, the game engine defaults to an **Empty String** (`""`), but has a bug where it **forgets to delete that empty string when the hitmarker finishes**, permanently leaking a reference on every hitmarker.

In the game engine, string reference counts are stored as a **16-bit number with a hard limit of `65,535`**.

Every hit against a vehicle enemy pushes this number higher. Once it reaches **65,535**, the counter **overflows back to 0**. The game engine misinterprets this as the string having zero uses left, tries to delete it, gets stuck in an infinite loop, and **freezes the game**.

### - How to Avoid the Freeze
On **Zetsubou No Shima**, use mostly **Electric Cherry** and **Skull of Nan Sapwe** to kill spiders.

On **Shadows of Evil**, avoid shooting **bugs or meatballs** with bullet weapons.

### - How to Track It
In the [BOII-Community Client](https://gitlab.com/boiii-community/BOIII-Community), enable `/cg_drawVDRefCount 1` in the console. This Draws Vehicle Damage (VD) string refcount.

---

## Skull of Nan Sapwe Error

Corrected thanks to [BumbleTree](https://github.com/BumbleTree) in [Issue #3](https://github.com/oJumpy/Black-Ops-3-Zombies-Info/issues/3).

### - What Causes This Error
Every time you take out the **Skull of Nan Sapwe**, the game starts a background watcher thread ([`function_79e34741`](https://github.com/oJumpy/t7-zm_scripts/blob/43d26ebadce245c3ebcf086a0c06d3355e08c2e7/zm/_zm_weap_keeper_skull.gsc#L731)) waiting for you to put it away.

```gsc
self waittill("weapon_change");
if(self.sessionstate != "spectator")
{
	w_current = self GetCurrentWeapon();
	if(isdefined(w_current) && zm_utility::is_hero_weapon(w_current))
	{
		self.var_230f31ae = 1;
		self thread function_79e34741();
		wait(1);
	}
}
```

This thread [`function_79e34741`](https://github.com/oJumpy/t7-zm_scripts/blob/43d26ebadce245c3ebcf086a0c06d3355e08c2e7/zm/_zm_weap_keeper_skull.gsc#L770) **only terminates when you press the actual Switch Weapon button** [`WeaponSwitchButtonPressed()`](https://github.com/oJumpy/t7-zm_scripts/blob/43d26ebadce245c3ebcf086a0c06d3355e08c2e7/zm/_zm_weap_keeper_skull.gsc#L775) (controller Y / Triangle, or the dedicated keyboard Switch Weapon key).

```gsc
function function_79e34741()
{
	self endon("disconnect");
	while(1)
	{
		if(self WeaponSwitchButtonPressed())
		{
			self.var_230f31ae = 0;
			self GadgetPowerSet(0, self.var_118ab24e - 2);
			self SetWeaponAmmoClip(level.var_c003f5b, 0);
			self GadgetDeactivate(0, level.var_c003f5b);
			break;
		}
		wait(0.05);
	}
}
```

If the Skull is put away by:
* Letting it drain to **0% ammo** making it go away automatically will leak
* Scrolling the **mouse wheel** (even if bound) will leak

Because the game never registers the switch button press. The thread remains permanently stuck accumulating GSC Variables.

### - How to Avoid the Error
* Whenever the Skull runs out of ammo at 0%, or if you put it away using the scroll wheel or automatically, **press your dedicated Switch Weapon button once** (controller Y / Triangle, or a keyboard key bound to Switch Weapon).
Because all stuck threads check this button every frame, **a single press will delete every accumulated thread.**

---

## Early Reset / G_spawn
*(Mostly an issue on ZnS, but it can happen on any map if you spawn kill ground spawners)*

**ZnS Example:**
In the **Skull Room**, **ground spawners** will **add entities** only if they’re killed instantly before fully spawning, usually while using an instakill or Death Machines.

This can cause **G_Spawn** if the entity count builds too high.

Be careful using Instakills and Death Machines, try not to spawn kill zombies

The **Skull of Nan Sapwe is safe.** It plays an animation first, so it doesn’t instantly kill the zombies spawning and doesn’t cause G_spawn or Entity buildup.

**Shadows of Evil Example:**
If you play the *Junction* Strategy and shoot directly at the ground spawner with an instakill or death machine, it will cause G_spawn to build up.

Using the Sword Slam **is safe.** It plays an animation first, so it doesn’t instantly kill the zombies spawning and doesn’t cause G_spawn or Entity buildup. ![](images/image3.png)

---

## Shadows of Evil Errors
### Physics Error
#### - What Causes the Error
This crash is a **Physics Overflow**. It occurs when a large group of zombies (roughly 15–24) are tightly inside each other and die simultaneously in the exact same coordinates. For example this can happen, from an Apothicon Servant shot when zombies are climbing/jumping from the ground spawner on to the rail during Junction Strategy or it can happen while shooting a Thundergun shot when a large amount of zombies is behind a single barrier, it completely overloads the physics collision system, causing an instant crash.

There's **NO** build up towards this error, it can happen instantly at any point, as long as the conditions are met without warning.

#### - What Happens
When these roughly 15 zombies die at the exact same coordinates, the game spawns all their ragdoll collision boxes on the exact same frame.<br>
Because the zombies are basically at the same spot, their ragdoll limbs overlap inside each other, forcing the physics system to create and sort a massive queue of overlapping collision pairs.<br>
These collision pairs are tracked in the engine's global physics manager inside the active collision pair list.<br>
To process this active collision list, the engine requests a temporary memory block. This block has a hardcoded limit of **`24576 bytes`** which can hold up to **3072 pointers**.<br>
Because of the sudden spike of overlapping ragdolls at the same spot all at once, it exceeds this **3072 Pointers** limit, the allocator fails and returns a `NULL` (0x0) pointer. The game fails to check for this and immediately tries to write to it at `0x14000EAC8` address, causing an instant `0xC0000005` Access Violation crash.

#### - How to Avoid the Crash
*Can look at pictures to where you can safely shoot*
* **Do NOT shoot near the rail.**
* If you want to **spam safely**, shoot the **ground spawner it self**.
  This has been tested and safe to do, there’s been multiple 255s doing this
* If you're doing **single shots**, shoot nearly outside the ritual circle that’s in Junction (look pictures) Safe

<p align="center">
  <img src="https://github.com/user-attachments/assets/953a03dc-f14d-4493-b398-fd63b97021f8" width="400" />
  <br>
  <img src="https://github.com/user-attachments/assets/20991393-77e7-4648-969c-4edfa2e869a9" width="400" />
  &nbsp;
  <img src="https://github.com/user-attachments/assets/d5973acb-0c0c-4caa-9d56-f97a0ce9cd8e" width="400" />
</p>

### G_spawn Error
#### - What causes the Error
This error is caused by an **entity leak** that occurs when zombies are instantly killed while still in their rising spawn animation, such as spawn killing a ground spawner with an Instakill or a Death Machine. <br>

This is a **gradual build up error**. Every time a zombie is spawn illed during its rise animation, one entity is permanently leaked into the game;s active pool.

#### - What Happens
When a zombie spawns from a ground spawner, this function `do_zombie_rise(spot)` runs inside `_zm_spawner.gsc`. <br>
This function handles the rising animations, using a temporary `script_origin` helper entity called an **anchor**:
```gsc
	self.anchor = spawn("script_origin", self.origin);
	self.anchor.angles = self.angles;
	self linkto(self.anchor);
```
Under normal conditions, once the zombie finishes it's animation, the thread unlinks the zombie and deletes the ancor:
```gsc
	self unlink();
	
	if(isDefined(self.anchor))
	{
		self.anchor delete();
	}
```
Because at the top of `do_zombie_rise()` registers `self endon("death");`, killing the zombie instantly while spawning terminates the thread immediately. The script is aborted before it can ever reach the cleanup bloc, leaving the `script_origin` ancor permanently orphaned. This keeps consiming slots in the engine's active pool, once the total entity count reaches 1022, the game gives you `G_Spawn: no free entities`


#### - How to Avoid the Crash
- Do **NOT** spawn kill, ground spawners with Instakiills or Death Machines
- Using the Sword Slam **is safe.** It plays an animation first, so it doesn’t instantly kill the zombies spawning and keeps the G_spawn count safe.

---

# Gorod Krovi Freeze
Gorod Krovi Error, is Child CSC based, which has an overflow of 65000, once that’s reached the game will freeze.

As of **20/04/2026** 

### - What causes the leak?
#### 1 - **Gauntlet**:
  - The Gauntlet stores its visual effects, like the blue glow from the punch and green fire for the dragon, in **arrays**.
  Every time you pull the Gauntlet out or change its ability between punch and flamethrower, you are permanently adding FXs to this “list”.
  Their effects are handled in `_zm_weap_dragon_gauntlet.csc`, in the `function_3011ccf6` function.

  Because the script calls `stopfx` but fails to actually delete the contents of `self.var_4d73e75b`, every time you pull out the punch ability and every single time you punch it permanently adds 8 items to the list.

  The Flamethrower instead, “just” adds 4 FXs every time you pull it out, permanently, but actually using the flamethrower seems to be safe

#### 2 - **Valks**:
  - Valkyries are definitely the main cause of the freeze, but it's specifically because of two different bugs:
  * **The Shock / Beam Attack:** When a valk locks onto you, it fires an electric beam, which it applies a “Target FX” to whatever it is shocking, if you **kill** the valk while it’s actively shocking something, the script fails to delete the “Target FX” leaving it orphaned permanently.
In `_sentinel_drone.csc`:
```gsc
function sentinel_drone_deathfx( localClientNum, oldVal, newVal, bNewEnt, bInitialSnap, fieldName, bWasTimeJump )
{	
	settings = struct::get_script_bundle( "vehiclecustomsettings", "sentinel_drone_settings" );
	
	if( isdefined( settings ) )
	{
		if( newVal )
		{
			handle = PlayFX( localClientNum, settings.drone_secondary_death_fx_1, self.origin );
			SetFXIgnorePause( localClientNum, handle, true );
			
			//Turn off the beam target FX
			if(isdefined(self.beam_target_fx) && isdefined(self.beam_target_fx[localClientNum]))
			{
				StopFX(localClientNum, self.beam_target_fx[localClientNum]);
				self.beam_target_fx[localClientNum] = undefined;
			}
		}
	}
}
```
  * **The Arms/Plates Dynamic Entities:** When you shoot off a valk’s arm, faceplate (i believe camera too seems to be an entity that can fall, not too sure though), it falls to the ground as a dynamic physics entity `dynEnt`. The code is supposed to clean up this entity once the piece hits the floor, however, it only cleans up the piece if it falls **less** than 15 units (inches), which I believe is a typo.
In `_sentinel_drone.csc`, function `sentinel_launch_piece`:
```gsc
			if(count == 5)
			{
				if( posHeight - dynEnt.origin[2] < 15)
				{
					SetDynEntEnabled(dynEnt, false);
				}
				else
				{
					break;
				}
			}
```
  Since valks hover further than that, meaning the script hits the `else` block, breaks the loop, just abandons those entities and these invisible dynamic entities stay active on the map forever.

15 Units btw… <br>
![alt text](assets/Valk%20leak.png)
This is why i wanna believe it was a typo

So you can actually safely kill valks, with shield blast, but you have to be careful to avoid the two leaks mentioned above.

#### - Suggestions
Kill valks as soon as they enter the bunker, while they are just hovering or moving.
If they start the “Charge” for the attack, you can still kill them within that window.
If they start zapping, you **DO NOT** kill them, wait about a second or two, for any zap to finish. <br>
Killing manglers seems to actually be safe, they don’t seem to be leaking anything in CSC

---

## Box Error
**NOT** *to be confused with typical grenade or Widows Wine GSC errors -*

### - What Causes This CI Error
Every single time you spin the mystery box, the game spawns a cleanup thread that is permanently stuck and never gets deleted.

This is a **gradual build up error**. It permanently leaks **Child GSC** variables, eventually leading to a `Connection Interrupted` (CI) / `Server Script Variable Overflow` crash when the Child GSC variable pool hits the engine's hard limit of **130,000**.

In a real high round game where zombie spawning, drops, nade cancel and throwing equipment (nades/monkeys) also consume variable slots, the game will typically crash or CI around after **28,000 to 32,000 box hits**.

### - What Happens?
Inside `_zm_magicbox.gsc`, every single box spin runs `self thread clean_up_hacked_box();` on the box's static `zbarrier` entity. 

If we look at `clean_up_hacked_box()`, the code is written in a broken order:
```gsc
function clean_up_hacked_box()
{
	self waittill("box_hacked_respin");
	self endon("box_spin_done");
	
	if(IsDefined(self.weapon_model))
	{
		self.weapon_model Delete();
		self.weapon_model = undefined;
	}
    ...
```
Because `waittill` is a blocking call, the thread immediately suspends on the first line. 

When the box finishes spinning normally and notifies `"box_spin_done"`, this thread has **not** executed the next line yet and hasn't registered the endon. The thread remains permanently suspended in memory, waiting for a `"box_hacked_respin"` notify that never comes.

### - Why This Mainly Affects Nacht der Untoten
Because the box must be hit so many times, Nacht is the only map where players are guaranteed to hit the GSC variable limit and crash.

### - What to do?
The best way to play Nacht is:
- **Never nade swap, nade cancel, or throw unnecessary equipment (nades/monkeys):**, these will also contribtes to the Box Error. Stealing your box hits left.
- **Avoid taking downs:**, just downing will leak variables, contributing to the Box Error.
- Do the 2 Easter Eggs:
  - Max Ammo Easter Egg
  - Barrels Song Easter Egg
  - Doing these 2 EEs, will clean up active threads, and help giving you some extra hits from the box

### - Fun fact
The only way to clear this leak during gameplay is to trigger a `"box_hacked_respin"` notification on the box's zbarrier. 
    
If you play with Mega Gobblegums, using **Respin Cycle** or triggering a Teddy Bear with **Unbearable** will notify `"box_hacked_respin"`. This triggers all the thousands of suspended `waittill` threads, allowing them to reach the end of the function and safely terminate, completely cleaning the leaked variables.
    
On a **Classics** or **No Gums** game, this is impossible. You have no way to clear up the leak.

---

# Read Error Tracker

## How To Read Livesplit Error Tracker

### How Values Are Displayed Example:
```text
Child GSC: <Current_Value> MAX: <Current_MAX_Value> / <Limit>
```
* **Current_Value:** Real-time value actively fluctuating as threads and memory allocate and deallocate.
* **Current_MAX_Value:** The highest recorded peak value during your session. **This is the main number you want to watch.**
* **Limit:** The value where the game will crash, freeze, or disconnect.

---

### 1. Error Trackers

| Tracker | Hard Limit | Crash / Error Result | Related Section |
| :--- | :---: | :--- | :--- |
| **Child GSC** | **130,000** | **Connection Interrupted (CI) / Script Variable Overflow.** Leaked by rags slams, nade cancels, off-host nades, skull of nan sapwe, and box hits. | • [Rags Slams / Nade Swap Error](#rags-slams--nade-swap--nade-cancel-error)<br>• [Throwable Equipment Error](#throwable-equipment-error)<br>• [Skull of Nan Sapwe Error](#skull-of-nan-sapwe-error)<br>• [Box Error](#box-error) |
| **Child CSC** | **65,000** | **Game Freeze.** Caused by client script variable leaks (Gauntlet FX and Valkyrie bugs on Gorod Krovi). | • [Gorod Krovi Freeze](#gorod-krovi-freeze) |
| **G-Spawn** | **1,022** | **Kicked with Error: `G_Spawn: no free entities`.** Caused by permanently orphaned `script_origin` anchors when spawn-killing ground spawners. | • [Early Reset / G_Spawn](#early-reset--g_spawn) |
| **Physics Error** | **3000+(?)** | Game will insta crash / Fatal error (`0xC0000005`) at 0x00007FF7639DEAC8 (0x000000014000EAC8) | • [Shadows of Evil Errors](#shadows-of-evil-errors) |
| **Hitmarkers** | **~60,000** | **Game Freeze.** Caused by excessive bullet damage feedback on special enemies (spiders, meatballs, bugs). | • [“Hitmarker” Freeze](#hitmarker-freeze) |
| **Active GSC Threads** | Shared w/ GSC | Tracks active script threads in real time. | |
| **MemTree** | 130,000 | It's unknown what happens on BO3 when this overflows, it never occurred as far as we know, yet | |

---

### 2. Engine & Reset Trackers

| Tracker | Hard Limit | Description | Related Section |
| :--- | :---: | :--- | :--- |
| **`com_frametime`** | **2,147,483,647** | Total engine uptime in milliseconds. Continuously counts up (even while paused) toward the 32-bit signed integer limit. | • [25 Day Error](#25-day-error) |
| **Frame Timer** | Calculated | Countdown timer (Days, Hours, Minutes) showing how much time you have left before reaching the 24.85 day limit. | • [25 Day Error](#25-day-error) |
| **Darkness** | **4,194,303** | 22-bit overflow timer tracking map lighting state. Triggers permanent pitch-black screen in specific zones. | • [Darkness](#darkness) |
| **Reset Value / Timer** | 2,147,483,646 | Engine tick counter and calculated time remaining until general map reset overflow. | |
| **Entities** | Variable | Total active entities currently loaded on the map. | |
| **ViewAngles** | ±11,796,490 | Tracks player camera yaw rotation with overflow detection. Aim lag starts happening around ±1,000,000. | |

---

### 3. Counter Trackers

| Tracker | Description | How to Use |
| :--- | :--- | :--- |
| **Rags Slams Counter** | Counts total Ragnarok DG-4 slams | When this counter hits **~1,000 to 2,000 slams**, fully throw **1** grenade/monkey/trip mine to clear all stuck tracking threads. |
| **Nade Counter** | Tracks grenades thrown | Non-host players should leave and rejoin every **~2,000 thrown grenades** to wipe their thread pool. |
| **Hitmarker Counter & HPH** | Tracks total bullet hits on special enemies and calculates Hitmarkers Per Hour. | Keep total bullet hitmarkers below **60,000** to avoid the freeze on ZnS and SoE. |

**Important**: The tracker doesn't update instantly. If you see the variable spike, it doesn't mean the last 5 seconds caused it. Look at the bigger picture of actions taken.

---

# 25 Day Error

### - What Causes the 25 Day Error (Freeze)
On every Call of Duty Zombies game prior to Black Ops 4, it starts tracking as soon as you open the game, your game will freeze after roughly **24.85 days**.

This happens because the game engine uses an internal millisecond counter (`com_frametime`) to track uptime. Even when the game is paused, it continuously adds milliseconds towards the **32-bit signed integer limit (`2,147,483,647`)**. Once it reaches roughly 2.147 billion milliseconds (~24.85 days), the integer overflows the game freezes and the game becomes unresponsive.

In LiveSplit:
* **`com_frametime`** tracks your raw milliseconds out of `2,147,483,647`.
* **`Frame Timer`** gives you a live countdown showing the exact Days, Hours, Minutes, and Seconds you have left before the freeze happens.

---

# 25 Day Error Bypass

*This method **freezes the timer** during hibernation, it does NOT reset it.*

#### How does it work?
* When you hibernate with the correct steps, the frame timer stops counting
* When you wake the PC and continue playing, the timer **resumes** from where it paused
* The timer does NOT reset back to zero, it only pauses during hibernation

#### When to do it?
You need to use this **every time you hibernate**, not just when the timer is close to expiring.

#### How to do it:
1. Before hibernating:
   * Turn **automatic time** **OFF** in Windows settings
2. **Hibernate your PC**
3. When restarting from hibernation:
   * Enter BIOS immediately
   * Change the date **back one month**
   * Save and exit BIOS
4. When Windows boots:
   * Your frame timer should still be at the pre-hibernation time
   * Turn **automatic time** back **ON**
   * If time doesn't correct itself, **manually set** the correct date/time
5. **Repeat this process** every time you need to bypass the 25 day limit

If you Sleep instead, you can do this in order to still bypass the error:

1. To access BIOS after sleep:
   * Flip the **PSU switch** **OFF**
   * Wait till you are ready to play again
   * Flip PSU switch back **ON**
   * You'll now get BIOS prompt on boot
2. **Enter BIOS** and follow same date-change steps as above
3. **Repeat** as needed

Note
It's probably possible to wait until the timer is close to the limit before doing this, but how reliable that is hasn't been fully tested. Playing it safe by doing it every session is the recommended approach.

---

# Niche Knowledge

<h1 align="center">
  <em><strong>
    I could be wrong about some of this.<br>
    Not everything here is 100% confirmed.<br>
    Reach out if something is wrong.<br>
    I’d love to have second opinions about any of this.<br>
    Corrections and second opinions are very welcome.
  </strong></em>
</h1>

### Darkness

*This is how fast you will reach Darkness in BO3, since it’s dependent on your FPS, even while the game is paused.*
*Darkness does NOT occur on every map / level and it’s also zone / area dependent*

### Hibernate / Sleep PC (Suspending the game)
**Never** - If you hibernate you will not reach Darkness as game would be frozen at 0 Fps

#### 10 FPS
having the game at 10 Fps the whole time it would take **34.68days** - 832hours

#### 24 FPS
having the game at 24 Fps the whole time it would take **14.28days** - 342hours

#### 60 FPS
having the game at 60 Fps the whole time it would take **5.58days** - 133hours

#### 100 FPS
having the game at 100 Fps the whole time it would take **3.52days** - 84hours

#### 120 FPS
having the game at 120 Fps the whole time it would take **2.85days** - 68hours

#### 144 FPS
having the game at 144 Fps the whole time it would take **2.36days** - 56hours

#### 200 FPS
having the game at 200 Fps the whole time it would take **1.70days** - 40hours

*Darkness will occur once it reaches 22-bit limit at 4,194,303, once this number overflows*

Can easily track this value using this [oJumpy’s Livesplit Script](https://github.com/oJumpy/Livesplit-AutoTimers-BOIII)

Right Click LiveSplit &rarr; Edit Layout &rarr; `+` button &rarr; Control &rarr; Scriptable Auto Splitter

Under **Options** and select Darkness ![](images/image3.png)

### Darkness Video + Images
*Video Showcase:*[https://www.youtube.com/watch?v=4GL_2VAVZUY](https://www.youtube.com/watch?v=4GL_2VAVZUY)

Darkness occurs **only** in these maps / levels:
- Shadows of Evil -  Most of Waterfront area
- The Giant - At Power Switch / Bowie Knife area (Only when power is on)
- Der Eisendrache - At Rocket Launch area, only happens when you take the Wundersphere 
- Zetsubou no Shima - Most of the entirety of Lab B
- Gorod Krovi - At Hatchery where Pack-A-Punch is located
- Revelations - It occurs mostly everywhere on the map, thankfully there’s workarounds for it
- Origins – At Gen 6 and Crazy Place

There’s Workarounds to Not get Darkness on DE, ZnS and Revelations

- DE - Instead of taking **Wundersphere**, you just **Teleport** to the Rocket Launch Area.
- [ZnS - Walk off the cliff go for ICR - Vesper ammo run first then M8 and Shield.](https://discord.com/channels/@me/530347473126948882/1445297752736268469)
- Revelations - Take the teleporter from Verruckt to Spawn, then run back to Verruckt.

*Shadows of Evil - Most of Waterfront Area (No Workarounds)*
<p align="center">
  <img src="https://github.com/user-attachments/assets/9b9f2435-b5e5-48c3-9271-eedb226e6220" width="400" />
  &nbsp;
  <img src="https://github.com/user-attachments/assets/fdede43c-801b-4479-914c-384d7e866cde" width="400" />
</p>

*Origins - Gen 6 and Crazy Place (No Workarounds)*
<p align="center">
  <img src="https://github.com/user-attachments/assets/1315e4a8-172d-49ca-8213-c7f624d99a64" width="400" />
  &nbsp;
  <img src="https://github.com/user-attachments/assets/a8c12c95-5ede-4a2e-8101-43f362fe61bf" width="400" />
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/0d8064cc-0761-4a99-a24a-67bfc225e090" width="400" />
  &nbsp;
  <img src="https://github.com/user-attachments/assets/63ac3a71-6ce8-46ef-967f-fd53fd23a757" width="400" />
</p>

![](images/image3.png)

### Instakill Drop Behavior
#### - What Happens
When Instakill is active, killing zombies with bullet weapons drops NO powerups unless the zombie hits the player first.

#### - Why does it happen?
An emp grenade gets registred as a tactical grenade but it isn't loaded. When the game can't find it the name defaults to "none". Kills from instakills and nukes returns the damage weapon as "none" and since "none" is now a tactical grenade it doesn't pass [`zombie_can_drop_powerup`](https://github.com/oJumpy/t7-zm_scripts/blob/2a5f3ec374a8a77c5538905615977928a58a807e/zm/_zm_spawner.gsc#L1608).

#### - What Maps Are Affected
* [The Giant](https://github.com/oJumpy/t7-zm_scripts/blob/2a5f3ec374a8a77c5538905615977928a58a807e/zm/zm_factory.gsc#L362)
* [Zetsubou No Shima](https://github.com/oJumpy/t7-zm_scripts/blob/2a5f3ec374a8a77c5538905615977928a58a807e/zm/zm_island.gsc#L842)
* [Revelations](https://github.com/oJumpy/t7-zm_scripts/blob/2a5f3ec374a8a77c5538905615977928a58a807e/zm/zm_genesis.gsc#L612)
* [Shangri-La](https://github.com/oJumpy/t7-zm_scripts/blob/2a5f3ec374a8a77c5538905615977928a58a807e/zm/zm_temple.gsc#L1199)

This does **NOT** happen on any other map. On maps like Der Eisendrache, Gorod Krovi, and Origins, Instakill behaves normally.

---

### The Giant Free Perk Bottle

The teleporter can give a free perk bottle if it initially selects full_ammo, then rerolls into free_perk

#### - How it happens

When the teleporter drop is selected, the game first picks a powerup from `level.zombie_special_drop_array`

The list includes `full_ammo`, `free_perk` and `nothing`

If `free_perk` or `nothing` is selected directly, no bottle is spawned. The map handles it the same way as nothing and returns no powerup

If `full_ammo` is selected, the game can reroll it into another powerup, starting from Round 11. **The reroll chance increases by 5 percentage points per round**

From Round 16 onward, there's also a separate `nothing` roll that can replace the selected powerup and cancel the drop before the reroll happens

From [`powerup_special_drop_override()`](https://github.com/oJumpy/t7-zm_scripts/blob/main/zm/zm_factory.gsc#L1607C1-L1669C2):

```gsc
case "full_ammo":
{
    if (level.round_number > 10 &&
        RandomInt(100) < (level.round_number - 10) * 5)
    {
        // Pick another powerup
        powerup = level.zombie_powerup_array[
            RandomInt(level.zombie_powerup_array.size)
        ];
    }

    break;
}
```
The reroll must select `free_perk` from `level.zombie_powerup_array` for the bottle to spawn

For example, on Round 16 the reroll chance is 30%. This is the chance to reroll `full_ammo`, **not** the chance to get a free perk bottle

The reroll picks from `level.zombie_powerup_array`, which contains `free_perk`. If the reroll selects it, the game changes the powerup variable to `free_perk`

The code does not check the new value again, so it skips the part that handles a directly selected `free_perk`

#### - Why the same bottle does not appear when selected directly

When `free_perk` or `nothing` is selected as the initial special drop, the map handles it as a no-drop result and sets `powerup = undefined`

This means a directly selected `free_perk` does not give a bottle, but a `free_perk` selected by the `full_ammo` reroll can

#### - Confirmed in-game

I tested the full condition and confirmed that the bottle successfully gave a perk

```text
INITIAL=full_ammo
CANDIDATE=free_perk
RESULT=free_perk
PERK=specialty_doubletap2
NUM_PERKS_BEFORE=0
NUM_PERKS_AFTER=1
```

---

### Bugs/Parasites Behavior on Shadows of Evil
#### - What Happens
If you play a "Bug Round" (Bonus round) in one district, for example *Waterfront*, and then move to a different district, for example *Junction*, for the normal zombie rounds, every Parasite that spawns will instantly fly all the way back to the previous district before returning to you.

#### - The Cause
This is caused by a failure to update the Wasp Spawner's location during normal rounds, combined with a delay in the Wasp's teleportation script.

1. In `_zm_ai_wasp.gsc`, the function `special_wasp_spawn()` (which handles Wasps during normal rounds) calculates a spawn point but **fails** to move the actual spawner entity.

From `_zm_ai_wasp.gsc` :function  `special_wasp_spawn()`
```gsc
spawner = level.wasp_spawners[0];

if( isDefined( spawner_override))
{
    spawner = spawner_override;
}
ai = zombie_utility::spawn_zombie( spawner );
```

Because spawner location `.origin` isn't updated, the Wasp is spawned at whatever coordinates the spawner was left at during the last Bug Round.

2. Inside `wasp_spawn_init()`, the game attempts to teleport the Wasp to the player, but it includes a 1.5 second wait, during this wait, the Wasp is still physically sitting in the old zone:

From `_zm_ai_wasp.gsc`: function `wasp_spawn_init()`
```gsc
// Spawn in fx and initialization
// - ai.favoriteenemy = the wasps target
function wasp_spawn_init( ai, origin, should_spawn_fx = true )
{
    ai endon( "death" );

    ai SetInvisibleToAll();

    if ( isdefined( origin ) )
    {
        v_origin = origin;
    }
    else
    {
        v_origin = ai.origin;
    }

    if( should_spawn_fx )
    {
        PlayFx( level._effect["lightning_wasp_spawn"], v_origin );
    }

//  playsoundatposition( "zmb_hellhound_prespawn", v_origin );
    wait( 1.5 );
//  playsoundatposition( "zmb_hellhound_bolt", v_origin );

    Earthquake( 0.3, 0.5, v_origin, 256);
    //PlayRumbleOnPosition("explosion_generic", v_origin);
//  playsoundatposition( "zmb_hellhound_spawn", v_origin );

    // face the enemy
    if ( IsDefined(ai.favoriteenemy) )
        angle = VectorToAngles( ai.favoriteenemy.origin - v_origin );
    else
        angle = ai.angles;
    angles = ( ai.angles[0], angle, ai.angles[2] );

    //DCS 080714: this should work for an ai vehicle but currently doesn't. Support should be added soon.
    //ai ForceTeleport( v_origin, angles );
    ai.origin = v_origin;
    ai.angles = angles;
}
```

During this time, its AI logic (`state_combat_update` in `_parasite.gsc`) turns on. The AI detects the NavVolume in the **old district(Waterfront)** and picks a “flight node” to move to. It executes the engine command `SetVehGoalPos()` to start flying there.

When the 1.5s timer ends, the script snaps the Wasp’s position to the player in *Junction*, but the **original “flight node” goal remains active and does not clear the** flight goal that was already set.

I used “districts” as an example to make it easier to understand. but this is *zone* based.

**- Simple Summary of the cause**
1. Wasp spawns at the **old** district (*Waterfront*) because the spawner didn't move.
2. Wasp AI starts and picks a spot to fly to in that **old** district.
3. The game teleports the Wasp to your position (in another district *Junction*), but it still wants to finish its flight to the **old** district.
4. Wasp flies away, hits its "ghost" goal, then finally comes back to fight you.

---

## Special Enemies Delay

### SoE, ZnS and GK
- When a special enemy is ready to spawn, the game triggers their specific spawn function. Because the game calls this spawn logic as a direct function rather than starting it on a separate thread, the main `round_spawning` loop must wait for this function to finish before it can try to spawn the next zombie.
This issue is present with **Meatballs**, **Valkyries**, and **Manglers**. At the end of their spawn loops, they all share the exact same scaling wait time snippet, where `case 1`, `case 2`, etc., correspond to the number of players currently in the game:
`_zm_ai_raps.gsc`, `_zm_ai_sentinel_drone.gsc`, and `_zm_ai_raz.gsc`:
```gsc
function waiting_for_next_spawn()
{
    switch(level.players.size)
    {
        case 1: n_default_wait = 2.25; break;
        case 2: n_default_wait = 1.75; break;
        case 3: n_default_wait = 1.25; break;
        default: n_default_wait = 0.75; break;
    }
    wait n_default_wait;
}
```
This means every time one of these enemies spawns, the entire spawner halts for **2.25 seconds on Solo**, scaling down to **0.75 seconds in a 4-player game**.

**Zetsubou No Shima (Spiders)** uses the same blocking structure, but with slightly worse scaling for co-op:
- When a spider is ready to spawn, it triggers `special_spider_spawn` in `_zm_ai_spiders.gsc` and at the end of the loop, it calls `waiting_for_next_spider_spawn`
```gsc
function waiting_for_next_spider_spawn()
{
    switch ( level.players.size )
    {
        case 1:
        {
            n_default_wait = 2.25;
            break;
        }
        case 2:
        {
            n_default_wait = 2;
            break;
        }
        case 3:
        {
            n_default_wait = 1.75;
            break;
        }
        default:
        {
            n_default_wait = 1.5;
            break;
        }
    }
    wait n_default_wait;
}
```
Because the `round_spawn` thread is actively processing this spider spawn, this “`wait n_default_wait;`” blocks the main `round_spawning`. Because the game calls the spider spawn logic as a direct function rather than starting it on a separate thread, `round_spawning` must wait for this `waiting_for_next_spider_spawn` function to finish before it can try to spawn the next zombie.

### Shadows of Evil Meatballs Blocking Spawns in Junction areas
If you stand in the **RED** areas meatballs will **NOT** spawn (SOLO)
<img src="https://github.com/user-attachments/assets/81db4b2d-fe2a-4c9f-98ee-f56dfb62fbca" width="600" />

* When playing the "Junction Strategy", you can make zombies **NOT** spawn if you stand in certain areas. 
* When Pack a Punch is completed, the game's custom spawn logic `function_33aa4940()` inside `zm_zod.gsc` will occasionally try to replace a standard zombie spawn with a mid round special meatball spawn. It does this by calling `zm_ai_raps::special_raps_spawn(1)` on the main spawning thread.
* To find a spawning position for the meatball, the game calls `calculate_spawn_position(favorite_enemy)`. This function queries the navmesh around the player (`positionquery_source_navigation`) using a minimum and maximum spawn range that scales based on player count:

`_zm_ai_raps.gsc`:
```gsc
function calculate_spawn_position(favorite_enemy)
{
    position = favorite_enemy.last_valid_position;
    if(!isdefined(position))
    {
        position = favorite_enemy.origin;
    }
    if(level.players.size == 1)
    {
        n_raps_spawn_dist_min = 450;
        n_raps_spawn_dist_max = 900;
    }
    else
    {
        if(level.players.size == 2)
        {
            n_raps_spawn_dist_min = 450;
            n_raps_spawn_dist_max = 850;
        }
        else
        {
            if(level.players.size == 3)
            {
                n_raps_spawn_dist_min = 700;
                n_raps_spawn_dist_max = 1000;
            }
            else
            {
                n_raps_spawn_dist_min = 800;
                n_raps_spawn_dist_max = 1200;
            }
        }
    }
    query_result = positionquery_source_navigation(position, n_raps_spawn_dist_min, n_raps_spawn_dist_max, 200, 32, 16);
    if(query_result.data.size)
    {
        a_s_locs = array::randomize(query_result.data);
        if(isdefined(a_s_locs))
        {
            foreach(s_loc in a_s_locs)
            {
                if(zm_utility::check_point_in_enabled_zone(s_loc.origin, 1, level.active_zones))
                {
                    s_loc.origin = s_loc.origin + vectorscale((0, 0, 1), 16);
                    return s_loc;
                }
            }
        }
    }
    return undefined;
}
```

#### Why Spawns Freeze:
* When standing in a **"Blocking Spot"** within Junction, the game tries to find a spawn location inside a **ring around you** (between 450 and 900 units away in Solo).<br>
Because the Junction is so small, just standing in the middle makes the entire area too close to you (under 450 units), while the actual spawning ring (450–900 units) is entirely inside closed areas (like the unopened Spawn Room).
Since there are no valid spots for a meatball to spawn within the required spawning distance, `calculate_spawn_position()` fails to find a single valid point in `level.active_zones` and returns `undefined`:
```gsc
if(!isdefined(s_spawn_loc))
{
    wait(randomfloatrange(0.6666666, 1.333333));
    continue;
}
```
* **This completely freezes the main round spawning thread.** No other zombies, meatballs, or parasites can spawn until the player physically moves out of the blocking spot and allows the loop to successfully find an active navmesh point and terminate.

* In a 3 player game, the **minimum** spawn distance increases to **700 units**. In a 4 player game, it increases to **800 units**. <br>
Because the Junction is so small, having 3 or 4 players in the room means the entire playable area is too close to the players. Any spawn point far enough away to be allowed just goes inside the closed Spawn Room.<br>
As a result, the spawner is unable to find any valid points and nothing spawns, making the Junction Strat basically unplayable in 3p/4p games.

### Extra Spiders Delay on ZnS
- When you shoot a spider and kill, it visually dies immediately and grants you +50 points. However, the spider entity itself stays alive for a full 10 seconds.

Their death state is handled in `_spider.gsc`, in `state_death_update` function:
`_spider.gsc`:
```gsc
// ----------------------------------------------
// State: death
// ----------------------------------------------
function state_death_update( params )
{
    self endon( "death" );

    self ASMRequestSubstate( "death@stationary" );
    vehicle_ai::waittill_asm_complete( "death@stationary", 2 );

    self vehicle_death::death_fx();

    vehicle_death::DeleteWhenSafe( 10 );
}
```

### Revelations Furies and Keepers Delay
- While on previous levels mentioned their delay depends on the number of players in the level, in Revelations it's hardcoded and does not scale down with player count at all.
During normal rounds, the game checks if it should replace a normal zombie spawn with a special enemy via `function_fd8b24f5()` inside `zm_genesis_ai_spawning.gsc`. Because this isn't threaded, it blocks the entire spawner:
* **Keepers (1.3 Second Delay):** 
When a Keeper spawns, the game calls `function_f55d851b()`. Inside this function, there is a hardcoded `wait(1.3);` before the AI is fully initialized and returns control to the spawner:
```gsc
function function_f55d851b()
{
    // ... Keeper spawn logic ...
    level thread function_6cc52664(var_d88e6f5f.origin); // Portal FX
    
    wait(1.3); // Blocks the main spawn thread
    
    var_d88e6f5f.zombie_think_done = 1;
    // ...
    return var_d88e6f5f;
}
```

* **Apothicon Furies (2.5 Second Delay):** 
Furies are by far the worst. When a Fury spawns, the game calls `function_21bbe70d()`, which then triggers the `apothicon_fury_spawn_meteor` drop animation `function_1f0a0b52(v_origin)`. The `apothicon_fury_spawn_meteor` drop utilizes a `waittill("movedone")` which takes 1.5 seconds. After it lands, the original script waits *another* 1 second:
```gsc
// Inside function_1f0a0b52() - Handles the meteor drop
var_3dd66385 moveto(v_spawn_pos, 1.5);
var_3dd66385 waittill(#"movedone"); // Blocks for 1.5 Seconds

// Back inside function_21bbe70d() - Handles the Fury spawn
var_ecb2c615 = zm_genesis_apothicon_fury::function_21bbe70d(v_origin, v_angles, 0);
if(isdefined(var_ecb2c615))
{
    // ...
    wait(1); // Blocks for another 1.0 Second
    var_ecb2c615.zombie_think_done = 1;
    return var_ecb2c615;
}
```
This means every single time an Apothicon Fury spawns during a normal round, the entire zombie spawn loop halts for **2.5 seconds**, regardless of how many players are in the game.

---

### Der Eisendrache dogs health behavior
On Der Eisendrache there’s a bug where if you use the **Teleporter** or **Wundersphere** to go to Rocket or viceversa, causing the dogs to de-spawn and re-spawn multiple times during the 2nd ever dog round of the game, the dog’s health will be permanently locked to the 2nd dog round health for the rest of the game. `level.dog_health = 900;`

This happens because in this function `function_1aaa22b5` in `zm_castle_dogs.gsc`
This function prevents dogs from getting stuck in a zone where they can’t reach the player, so the game kills the dog if you are in zone “v10” if they are not there, so they can spawn closer to the player

```gsc
function function_1aaa22b5()
{
    if(!isdefined(self.favoriteenemy))
    {
        return;
    }
    var_4b010f36 = self zm_utility::get_current_zone();
    var_3d24b4b1 = self.favoriteenemy zm_utility::get_current_zone();
    if(isdefined(var_4b010f36) && isdefined(var_3d24b4b1))
    {
        if(issubstr(var_4b010f36, "v10") && !issubstr(var_3d24b4b1, "v10") || (!issubstr(var_4b010f36, "v10") && issubstr(var_3d24b4b1, "v10")))
        {
            level.dog_round_count++;
            self kill();
        }
    }
}
```

At the start of every dog round, the game updates the dog's health based on that `level.dog_round_count` variable. This is handled in `_zm_ai_dogs.gsc` in the `dog_health_increase` function:

```gsc
function dog_health_increase()
{
    players = getplayers();

    if( level.dog_round_count == 1 )
    {
        level.dog_health = 400;
    }
    else if( level.dog_round_count == 2 )
    {
        level.dog_health = 900;
    }
    else if( level.dog_round_count == 3 )
    {
        level.dog_health = 1300;
    }
    else if( level.dog_round_count == 4 )
    {
        level.dog_health = 1600;
    }

    if( level.dog_health > 1600 )
    {
        level.dog_health = 1600;
    }
}
```

Because there is no “else” statement at the end. If level.dog_round_count is 5 or higher, none of these conditions are met, and the function finishes without doing anything, which is what happens in `function_1aaa22b5` when you teleport 2 or 3 dogs get killed from that function, because it does “`level.dog_round_count++;`” and you are on a second dog round the counter will go higher than 4, the health function `dog_health_increase` simply stops updating on all future dog rounds, The `level.dog_health` variable stays permanently locked at 900

---

### Specialist Charge Rate
Every zombie in Black Ops 3 gives exactly 2% charge to your specialist weapon when killed. Because the meter caps at 100%, it takes exactly **50 zombie kills** to fully charge any specialist weapon from zero.<br>
On Der Eisendrache, there is hardcoded penalty if you use the upgraded bows, which changes the charge rate to **0.25x** (25%). This means it takes **200 kills** withe the upgraded bows, to charge your Ragnaroks from 0%.<br>
**Storm Bow**, **Void Bow**, and **Wolf Bow** all trigger this penalty.<br>

The **Fire Bow** is actually supposed to have this penalty too, but it doesn't, because there's a typo when checking for the Fire Bow, the code looks for `"elemental_bow_run_prison"` instead of the actual weapon name, `"elemental_bow_rune_prison"`. Because of this missing "e", the game doesn't recognize the FIre Bow as an upgraded bow, meaning it completely bypases the penalty and charges the Ragnaroks in the normal rate of 2%, which it takes 50 kills from 0%.

From `_zm_weap_gravityspikes.gsc`:
```gsc
if(isdefined(e_player) && isdefined(e_player.hero_power))
	{
		w_gravityspike = getweapon("hero_gravityspikes_melee");
		if(isdefined(ai_enemy.heroweapon_kill_power))
		{
			n_perk_factor = 1;
			if(e_player hasperk("specialty_overcharge"))
			{
				n_perk_factor = getdvarfloat("gadgetPowerOverchargePerkScoreFactor");
			}
			if(isdefined(ai_enemy.damageweapon) && (
      issubstr(ai_enemy.damageweapon.name, "elemental_bow_demongate") || 
      issubstr(ai_enemy.damageweapon.name, "elemental_bow_run_prison") || // <-- Here Typo
      issubstr(ai_enemy.damageweapon.name, "elemental_bow_storm") || 
      issubstr(ai_enemy.damageweapon.name, "elemental_bow_wolf_howl")))
			{
				n_perk_factor = 0.25;
			}
			e_player.hero_power = e_player.hero_power + (n_perk_factor * ai_enemy.heroweapon_kill_power);
			e_player.hero_power = math::clamp(e_player.hero_power, 0, 100);
			if(e_player.hero_power >= e_player.hero_power_prev)
			{
				e_player gadgetpowerset(e_player gadgetgetslot(w_gravityspike), e_player.hero_power);
				e_player clientfield::set_player_uimodel("zmhud.swordEnergy", e_player.hero_power / 100);
				e_player clientfield::increment_uimodel("zmhud.swordChargeUpdate");
			}
			if(e_player.hero_power >= 100)
			{
				e_player update_gravityspikes_state(2);
			}
		}
	}
  ```

---

### Upgraded Sword Behavior

#### - Target Priority & Parasites
When the autonomous flying sword looks for an enemy, it targets whatever is physically closest to the player, not what is closest to the sword itself. However, because it scans all enemy types (not just zombies), it will prioritize Parasites (Wasps) if they fly directly over your head. Because Parasites can fly out of bounds, the sword will chase them and can get permanently stuck outside the map's pathing grid (nav-mesh) until its energy depletes.

#### - The "Look Away" Tech
If the flying sword currently has **no active targets** (no zombies are nearby), it runs a check on your camera's Field of View. <br>
If the idling sword leaves the 120 degree cone in front of your screen, meaning you turned your back to it, the game forces the sword to relocate. It will instantly fly to a spot exactly 80 units (about 6.5 feet / 2 meters) directly in front of the player's face. 

---

### Trap Immunity / Panzer Flame Glitch
#### - How does it happen?
If you stand directly underneath a Panzer while it is landing from the sky, you will become **permanently immune** to all Panzer flamethrower attacks and Electric Traps for the rest of the game.<br>
If you try this and find that it doesn't work, it's because you went under him too early. If you get burned immediately as he spawns, the temporary burn effect (which lasts for 1.5 seconds, as explained in the **Why** section below) will have enough time to finish and clear itself normally before the Panzer actually touches the ground. 

#### - Why does it happen?
When a Panzer spawns, the game checks if a player is standing underneath it. If they are, the script tells the game to burn the player using `function_3389e2f3()`.

`_zm_ai_mechz.gsc`:
```gsc
function function_3389e2f3(mechz)
{
	if(!(isdefined(self.is_burning) && self.is_burning) && zombie_utility::is_player_valid(self, 1))
	{
		self.is_burning = 1; // 1. Sets your "is_burning" state to true
		if(!self hasperk("specialty_armorvest"))
		{
			self burnplayer::setplayerburning(1.5, 0.5, 30, mechz, undefined);
		}
		else
		{
			self burnplayer::setplayerburning(1.5, 0.5, 20, mechz, undefined);
		}
		wait(1.5); // 2. Waittill the burn timer finishes
		self.is_burning = 0; // 3. Resets your "is_burning" state to false
	}
}
```

Because it runs directly on the Panzer's temporart landing script, the `wait( 1.5 );` pauses the whole script.<br>
If the Panzer finishes its landing animation and is into the map *before* those 1.5 seconds are up, the game engine kills the thread. 

Because the thread is killed, the line `self.is_burning = 0;` is completely skipped.<br>
The game now thinks your character is permanently on fire. Since Panzers and Traps check to make sure you aren't *already* burning before they damage you (to prevent stacking damage), they see you are "burning" and completely ignore you forever. 

`_zm_trap_electric.gsc` & `_zm_trap_fire.gsc`:
```gsc
// The trap checks if you are already burning before it decides to hurt you
if( !IS_TRUE( self.is_burning ) && zm_utility::is_player_valid( self ) )
{
    self.is_burning = 1;
    // ... Shocks / Burns the player ...
}
```

---

# Broken Randomize Function

The function `array::randomize(array)` is responsible for, as the function name suggests, randomizing arrays. This includes randomizing your Gobblegums Pack at the start of a cycle and randomizing the list of weapon `keys` when you spin the Box.
Because of how this formula is written, it is not truly random.

```gsc
function randomize( array )
{
	for ( i = 0; i < array.size; i++ )
	{
		j = RandomInt( array.size );
		temp = array[ i ];
		array[ i ] = array[ j ];
		array[ j ] = temp;
	}

	return array;
}
```

### How it Affects the Mystery Box (Nacht Example)
When you spin the box, the game randomizes the list of all registered weapons. It then reads the list from left to right and gives you the first weapon that is allowed to spawn.

Because of the broken **randomize function** and due to the function `GetArrayKeys()` which it actually returns the weapon list in **reverse order** of how they were written in the level weapon list, weapons coded at the *front* of the list (which are actually at the bottom of the code) are heavily favored to stay near the front. This means they are checked first and much *easier* to get, Weapons at the back (top of the code) are much **harder** to obtain.


On Nacht, weapons coded near the bottom like Ray Gun Mark 2, SVG, Locus, AK and Bootlegger, end up at the front of the list and are the easiest to roll. Weapons coded near the top, like Ray Gun, Thundergun, ICR, end up at the back of the list and are the hardest to obtain.

This means you are almost **twice as likely** to roll an SVG compared to rolling a Thundergun, because of this broken function.

### How it Affects Gobblegums (Pack Order RNG)
Because of the broken randomize function, the slot where you place a gum in your pack actually matters.

| Lobby Slot | 1st Hit | 2nd Hit | 3rd Hit | 4th Hit | 5th Hit |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Slot 1** | 20.00% | 20.00% | 20.00% | 20.00% | 20.00% |
| **Slot 2** | **24.19%** | 18.05% | 18.56% | 19.20% | 20.00% |
| **Slot 3** | 20.99% | **23.04%** | 17.41% | 18.56% | 20.00% |
| **Slot 4** | 18.43% | 20.48% | **23.04%** | 18.05% | 20.00% |
| **Slot 5** | 16.38% | 18.43% | 20.99% | **24.19%** | 20.00% |

#### - General Pack Setup Rule:
* **Slot 2** $\rightarrow$ Favors **1st Hit** (**24.19%**)
* **Slot 3** $\rightarrow$ Favors **2nd Hit** (**23.04%**)
* **Slot 4** $\rightarrow$ Favors **3rd Hit** (**23.04%**)
* **Slot 5** $\rightarrow$ Favors **4th Hit** (**24.19%**)
* **Slot 1** $\rightarrow$ No Favors (**20.00%** across all)

#### - Loadout Examples:

* **Alchem Strat (Trying to Prevent Overlaps):**
  We High rounders usually put **Alchems** in **Slot 4** (which is best, but could also use slot 3). 
  This gives it the highest chance to appear as your **2nd or 3rd Hit**. This makes it so you can hit gum machine while still holding/using an active Alchem, preventing you from getting another one on your very 1st hit and overlapping and wasting it.

* **Safety Setup (ABH & IPS):**
  On maps where you don't use Alchem, where you rely mostly on **ABH (Anywhere But Here)** and **IPS (In Plain Sight)**, put them in **Slot 3 and Slot 4**. 
  Same reason as alchems.

* **First-Hit Priority:**
  If you want a specific gum right away on Round 1, place it in **Slot 2** for the highest chance (**24.19%**) to get it on your very first hit.



---

# Weighted Weapons 

Out of the 14 maps, only 4 are affected by weighted mystery box functions. 
* [Zetsubou No Shima KT-4](#zetsubou-no-shima-kt-4)
* [Gorod Krovi Mark 3 & Verrückt Wunderwaffe DG-2](#gorod-krovi-mark-3--verrückt-wunderwaffe-dg-2)
* [Revelations Apothicon Servant](#revelations-apothicon-servant)

### **Zetsubou No Shima KT-4**
The KT-4 (`hero_mirg2000`) is weighted. When a player trades the KT-4, the game tracks your Box Hits to increase the forced percentage chance of obtaining it.<br>
Because the forced weighting actually stacks on top of the default box odds, your actual odds are slightly higher. Additionally, because the game uses `randomint(100) <= n_chance` for its random probability checks, the engine rolls an integer from 0 to 99, gaining an extra 1% chance. Stacking these with the base odds the true percentages are these:
* **1st Box Hit** after trading it: **~14.5%** (11% + 3.5% default odds).
* **2nd Box Hit**: **~14.5%**.
* **3rd Box Hit**: **~34.5%** (31% + 3.5% default odds).
* **4th Box Hit**: **~64.5%** (61% + 3.5% default odds).
* **5th+ Box Hit**: Drops back to **~13.2%**.

#### - From `zm_island_ww_quest.gsc`:
```gsc
function function_659c2324(a_keys)
{
	var_b45fbf8c = zm_pap_util::get_triggers();
	if(level flag::get("players_lost_ww"))
	{
		level.var_2cb8e184++; // box hit counter
		switch(level.var_2cb8e184)
		{
			case 1: n_chance = 10; break;
			case 2: n_chance = 10; break;
			case 3: n_chance = 30; break;
			case 4: n_chance = 60; break;
			default: n_chance = 10; break;
		}
		if(randomint(100) <= n_chance && zm_magicbox::treasure_chest_canplayerreceiveweapon(self, level.var_5e75629a, var_b45fbf8c) && !self hasweapon(level.var_a4052592))
		{
			arrayinsert(a_keys, level.var_5e75629a, 0); // forces the weapon to slot 0
			self thread function_97d5f905();
		}
		else
		{
			arrayremovevalue(a_keys, level.var_5e75629a);
		}
	}
	else if(self hasweapon(level.var_5e75629a) || self hasweapon(level.var_a4052592))
	{
		arrayremovevalue(a_keys, level.var_5e75629a); // Removes it if obtained
	}
	return a_keys;
}
```

### **Gorod Krovi Mark 3 & Verrückt Wunderwaffe DG-2**
For their respective Wonder Weapons, `zm_stalingrad` and `zm_asylum` both use the exact same weighting function. The game tracks your Box Hits to gradually increase your percentage chance of obtaining the Wonder Weapon:
Because the forced weighting actually stacks up to the default box odds, also Gorod Krovi has a much smaller base weapon list (23 weapons) than Verrückt (35 weapons), makes the Mark 3 easier to obtain. Additionally, because the game uses `randomint(100) <= n_chance` for its random probability checks, the engine rolls an integer from 0 to 99, gaining an extra 1% chance. Stacking these with the base odds the true percentages are these:
#### **Gorod Krovi Mark 3 actual odds:**
* **1 to 12 Box Hits**: **~10%** (Forced chance 6% + ~4% default odds).
* **13 to 17 Box Hits**: **~13%** (Forced chance 9% + ~4% default odds).
* **18+ Box Hits**: **~17%** (Forced chance 13% + ~4% default odds).

#### **Verrückt Wunderwaffe DG-2 actual odds:**
* **1 to 12 Box Hits**: **~9.3%** (Forced chance 6% + 3.3% default odds).
* **13 to 17 Box Hits**: **~12.3%** (Forced chance 9% + 3.3% default odds).
* **18+ Box Hits**: **~16.3%** (Forced chance 13% + 3.3% default odds).


#### - From `zm_stalingrad.gsc` (Gorod Krovi) in `function_659c2324`:
```gsc
level.var_12d3a848++; // Increments Box Hits
if(level.var_12d3a848 <= 12)
{
	n_chance = 5; // 5% chance
}
else
{
	if(level.var_12d3a848 > 12 && level.var_12d3a848 <= 17)
	{
		n_chance = 8; // 8% chance
	}
	else if(level.var_12d3a848 > 17)
	{
		n_chance = 12; // 12% chance
	}
}
if(randomint(100) <= n_chance && zm_magicbox::treasure_chest_canplayerreceiveweapon(self, level.w_raygun_mark3, var_b45fbf8c) && !self hasweapon(level.w_raygun_mark3_upgraded))
{
	arrayinsert(a_keys, level.w_raygun_mark3, 0); // Forces the Mark 3 to slot 0
	level.var_12d3a848 = 0; // Resets the Box Hits counter
}
```

#### - From `zm_asylum.gsc` (Verrückt) in `function_659c2324`:
```gsc
level.var_12d3a848++; // Increments Box Hits
if(level.var_12d3a848 <= 12)
{
	n_chance = 5; // 5% chance
}
else
{
	if(level.var_12d3a848 > 12 && level.var_12d3a848 <= 17)
	{
		n_chance = 8; // 8% chance
	}
	else if(level.var_12d3a848 > 17)
	{
		n_chance = 12; // 12% chance
	}
}
if(randomint(100) <= n_chance && zm_magicbox::treasure_chest_canplayerreceiveweapon(self, level.weaponzmteslagun) && !self hasweapon(level.weaponzmteslagunupgraded))
{
	arrayinsert(a_keys, level.weaponzmteslagun, 0); // Forces the Wunderwaffe to slot 0
	level.var_12d3a848 = 0; // Resets the Box Hits counter
}
```

### **Revelations Apothicon Servant**
If the box has moved locations at least once (`level.chest_moves > 0`), the game tracks your Box Hits without getting the **Apothicon Servant** (`idgun_genesis_0`). Instead of being a percentage based, like the previous ones, the game increases your odds by adding extra copies of the **Apothicon** into the weapon list:
* **1 to 6 Box Hits**: Completely random with no weighting functions applied.
* **7 to 12 Box Hits**: Adds an extra copy of `idgun_genesis_0` into the weapon list, **doubling** your chances of obtaining it.
* **Anything higher than 12 Box Hits**: Adds another copy of `idgun_genesis_0` into the list, **tripling** your chances of obtaining it.

*Note: The Apothicon Servant also benefits from the [Broken Randomize Function](#broken-randomize-function), making it even easier to obtain.*

#### - From `zm_genesis.gsc`:
```gsc
if(level.var_f06c86b9 > 12)
{
	a_keys[a_keys.size] = level.idgun_weapons[0]; // Adds an extra copy
}
if(level.var_f06c86b9 > 6)
{
	a_keys[a_keys.size] = level.idgun_weapons[0]; // Adds an extra copy
	a_keys = array::randomize(a_keys); // Shuffles the entire pool
}
```

# Zombies Health behavior from round 112+

In BO1, zombie health used to overflow past the 32-bit integer limit into negative numbers, making instakill rounds. 
To prevent this in BO3, Treyarch added an overflow check inside `ai_calculate_health`

[`zombie_utility.gsc`:](https://github.com/oJumpy/t7-zm_scripts/blob/f2ef6d9349da45d14352e748413226605bc6747d/MOD_TOOL_RAW/scripts/shared/ai/zombie_utility.gsc#L1906)
```gsc
function ai_calculate_health( round_number )
{
	level.zombie_health = level.zombie_vars["zombie_health_start"]; 
	for ( i=2; i <= round_number; i++ )
	{
		// After round 10, get exponentially harder
		if ( i >= 10 )
		{
			old_health = level.zombie_health;
			level.zombie_health += Int( level.zombie_health * level.zombie_vars["zombie_health_increase_multiplier"] );

			if ( level.zombie_health < old_health )
			{
				// we must have overflowed the signed integer space, just use the last good health, it'll give some headroom to the capped value to account for extra damage applications
				level.zombie_health = old_health;
				return;
			}
		}
		else
		{
			level.zombie_health = Int( level.zombie_health + level.zombie_vars["zombie_health_increase"] ); 
		}
	}
}
```

FireWorks:
[`_zm_aat_fire_works.gsc`](https://github.com/oJumpy/t7-zm_scripts/blob/f2ef6d9349da45d14352e748413226605bc6747d/MOD_TOOL_RAW/scripts/zm/aats/_zm_aat_fire_works.gsc#L221)
```gsc
// Gibs and Kills zombie
// self == affected zombie
// e_attacker == the script_model of the gun (needs to do the damage, so the player doesn't receive kickback)
// w_weapon == the weapon to apply damage using
// e_owner == the owner of the gun (for awarding challenge stat progress)
function zombie_death_gib( e_attacker, w_weapon, e_owner )
{
	gibserverutils::gibhead( self );
	
	if ( math::cointoss() )
	{
		gibserverutils::gibleftarm( self );
	}
	else
	{
		gibserverutils::gibrightarm( self );
	}
	
	gibserverutils::giblegs( self );
	
	self DoDamage( self.health, self.origin, e_attacker, w_weapon, "torso_upper" );

	if ( IsDefined( e_owner ) && IsPlayer( e_owner ) )
	{
		e_owner zm_stats::increment_challenge_stat( "ZOMBIE_HUNTER_FIRE_WORKS" );
	}
}
```

Thunderwall:
[`_zm_aat_thunder_wall.gsc`](https://github.com/oJumpy/t7-zm_scripts/blob/f2ef6d9349da45d14352e748413226605bc6747d/MOD_TOOL_RAW/scripts/zm/aats/_zm_aat_thunder_wall.gsc#L119)
```gsc
// Executes the fling. If the zombie is the one hit by the bullet, will fling automatically
		if ( v_curr_zombie_origin_sq < f_thunder_wall_range_sq )
		{
			a_ai_zombies[i] DoDamage( a_ai_zombies[i].health, v_curr_zombie_origin, attacker, attacker, "none", "MOD_IMPACT" );

			if ( IsDefined( attacker ) && IsPlayer( attacker ) )
			{
				attacker zm_stats::increment_challenge_stat( "ZOMBIE_HUNTER_THUNDER_WALL" );
			}
			
			// If current ai_zombie is not immune to indirect results from the AAT, ragdoll
			if ( !IS_TRUE( level.aat[ ZM_AAT_THUNDER_WALL_NAME ].immune_result_indirect[ self.archetype ] ) )
			{
				// Adds a slight variance to the direction of the fling
				n_random_x = RandomFloatRange( -3, 3 );
				n_random_y = RandomFloatRange( -3, 3 );
				
				a_ai_zombies[i] StartRagdoll( true );
				a_ai_zombies[i] LaunchRagdoll ( ZM_AAT_THUNDER_WALL_FORCE * VectorNormalize( v_curr_zombie_origin - v_thunder_wall_blast_pos + ( n_random_x, n_random_y, ZM_AAT_THUNDER_WALL_UPWARD_ANGLE ) ), "torso_lower" );
			}
			
			n_flung_zombies++;
		}
```

Turned:
[`_zm_aat_turned.gsc`](https://github.com/oJumpy/t7-zm_scripts/blob/f2ef6d9349da45d14352e748413226605bc6747d/MOD_TOOL_RAW/scripts/zm/aats/_zm_aat_turned.gsc#L223)
```gsc
// Gibs and Kills zombie
// self == affected zombie
function zombie_death_gib( e_attacker )
{
	gibserverutils::gibhead( self );
	
	if ( math::cointoss() )
	{
		gibserverutils::gibleftarm( self );
	}
	else
	{
		gibserverutils::gibrightarm( self );
	}
	
	gibserverutils::giblegs( self );
	
	self DoDamage( self.health, self.origin );
}
```

Ice Staff:
[`_zm_weap_staff_water.gsc`](https://github.com/oJumpy/t7-zm_scripts/blob/f2ef6d9349da45d14352e748413226605bc6747d/zm/_zm_weap_staff_water.gsc#L188)
```gsc
function staff_water_kill_zombie(player, str_weapon)
{
	self freeze_zombie();
	self zm_tomb_utility::do_damage_network_safe(player, self.health, str_weapon, "MOD_RIFLE_BULLET");
	if(isdefined(self.deathAnim))
	{
		self waittillmatch("death_anim");
	}
	if(isdefined(self))
	{
		self thread frozen_zombie_shatter();
	}
	player zm_score::player_add_points("death", "", "");
}
```

Unupgraded SoE Sword:
[`_zm_weap_glaive.gsc`](https://github.com/oJumpy/t7-zm_scripts/blob/f2ef6d9349da45d14352e748413226605bc6747d/zm/_zm_weap_glaive.gsc#L471)
```gsc
function tesla_death(player)
{
	self endon("death");
	self thread function_862aadab(1);
	wait(2);
	player thread zm_audio::create_and_play_dialog("kill", "sword_slam");
	self DoDamage(self.health + 1, self.origin);
}
```

Storm Bow:
[`_zm_weap_elemental_bow_storm.gsc`](https://github.com/oJumpy/t7-zm_scripts/blob/f2ef6d9349da45d14352e748413226605bc6747d/zm/_zm_weap_elemental_bow_storm.gsc#L339)
```gsc
...
		{
			n_damage = 4782;
			str_damage_mod = "MOD_UNKNOWN";
			var_79be6e3b = self.health;
		}
		var_dfc0ef57 = 0;
		if(isdefined(e_player) && (isdefined(level.zombie_vars[e_player.team]["zombie_insta_kill"]) && level.zombie_vars[e_player.team]["zombie_insta_kill"]) && self.archetype !== "mechz")
		{
			var_dfc0ef57 = 1;
		}
		if(var_79be6e3b > n_damage && !var_dfc0ef57)
		{
			self DoDamage(n_damage, self.origin, e_player, e_player, undefined, str_damage_mod, 0, level.var_16e90d5f);
			if(var_94d13bd0)
			{
				var_b50659f2 = 1;
				if(self.archetype === "mechz")
				{
					self thread function_23c30f35(e_player, var_9b78d768, var_337b3336);
				}
				else
				{
					self thread function_8a5627f3(e_player, var_9b78d768, var_337b3336);
				}
			}
			else
			{
				self.var_789ebfb2 = 0;
			}
		}
```

Fire Bow:
[`_zm_weap_elemental_bow_rune_prison.gsc`](https://github.com/oJumpy/t7-zm_scripts/blob/f2ef6d9349da45d14352e748413226605bc6747d/zm/_zm_weap_elemental_bow_rune_prison.gsc#L215)
```gsc
...
else if(self.archetype === "zombie")
		{
			if(math::cointoss())
			{
				GibServerUtils::GibHead(self);
				self clientfield::set("runeprison_zombie_death_skull", 1);
			}
			self DoDamage(self.health, var_c8bd3127.origin, e_player, e_player, undefined, "MOD_BURNED", 0, level.var_791ba87b);
		}
		self SetPlayerCollision(1);
		self Unlink();
	}
```

---

### Shadows of Evil Pods odds

- initially roughly **40% of all valid pod locations** are spawned
- later after `between_round_over` fires **3 to 5 pods spawn**, this is skipped for rounds 1-3 if no player has a fumigator

In [`zm_zod_pods.gsc`](https://github.com/oJumpy/t7-zm_scripts/blob/main/zm/zm_zod_pods.gsc):
```gsc
function private respawn_fungus_pods()
{
	level flag::wait_till("start_zombie_round_logic");
	for(i = 0; i < level.fungus_pods.a_e_unspawned.size; i++)
	{
		e_pod = level.fungus_pods.a_e_unspawned[i];
		e_pod.zone = zm_zonemgr::get_zone_from_position(e_pod.origin + vectorscale((0, 0, 1), 20), 1);
		if(!isdefined(e_pod.zone))
		{
			/#
				println(("" + zm_zod_util::vec_to_string(e_pod.origin)) + "");
			#/
			arrayremovevalue(level.fungus_pods.a_e_unspawned, e_pod);
		}
	}
	n_pods = int(0.4 * level.fungus_pods.a_e_unspawned.size);
	spawn_fungus_pods(n_pods);
	while(true)
	{
		level util::waittill_any("between_round_over", "debug_pod_spawn");
		if(level.round_number < 4 && !level flag::get("any_player_has_pod_sprayer") && (!(isdefined(level.debug_pod_spawn_all) && level.debug_pod_spawn_all)))
		{
			continue;
		}
		n_pods = randomintrange(3, 6);
		if(isdefined(level.debug_pod_spawn_all) && level.debug_pod_spawn_all)
		{
			n_pods = 1000;
		}
		spawn_fungus_pods(n_pods);
	}
}
```

A pod location is skipped during spawn selection if:

| Filter | Value / behavior |
|---|---|
| Recently harvested | A pod will not spawn if it was harvested in the last 2 rounds. |
| Nearby players | A pod will not spawn if any player is within `200` units. |
| Invalid zone | If the pod cannot be assigned to a zone, it is removed from the pool. |
| Duplicate zone in small spawn pass | If the requested spawn count is `<= 5`, the script avoids spawning more than one pod in the same zone during that pass. |

#### Pod growth

- each active pod starts its own growth thread (`fungus_pod_upgrade_think`)
- it checks its growth on `between_round_over`
- if the pod has a zone, it waits until that zone is enabled before growing

| Check after spawn / last growth | Chance to grow |
|---:|---:|
| 1st | 0% |
| 2nd | 0% |
| 3rd | 0% |
| 4th | 25% |
| 5th | 25% |
| 6th | 50% |
| 7th | 50% |
| 8th and later | 100% |

In `zm_zod_pods.gsc`:
```gsc
function private fungus_pod_upgrade_think()
{
	self endon(#"harvested");
	rounds_since_upgrade = 0;
	if(isdefined(self.zone))
	{
		zm_zonemgr::zone_wait_till_enabled(self.zone);
	}
	if(level clientfield::get("bm_superbeast"))
	{
		self fungus_pod_upgrade(3);
	}
	while(true)
	{
		level util::waittill_any("between_round_over", "debug_pod_spawn");
		rounds_since_upgrade++;
		n_upgrade_odds = level.fungus_pods.upgrade_odds[rounds_since_upgrade];
		if(!isdefined(n_upgrade_odds))
		{
			n_upgrade_odds = 1;
		}
		else
		{
			if(isdefined(level.debug_pod_spawn_all) && level.debug_pod_spawn_all)
			{
				n_upgrade_odds = 1;
			}
			else if(n_upgrade_odds == 0)
			{
				continue;
			}
		}
		if(randomfloat(1) <= n_upgrade_odds)
		{
			self fungus_pod_upgrade();
			rounds_since_upgrade = 0;
			if(self.n_pod_level >= 3)
			{
				return;
			}
		}
	}
}
```

#### Reward roll logic

The columns from `zm_zod_pods.csv` are:

| Column | Meaning |
|---|---|
| `ScriptID` | Unique row key. |
| `Level` | Pod level this reward belongs to: `1`, `2`, or `3`. |
| `Type` | Reward behavior type. |
| `Item` | Weapon name, powerup name, or blank for generic behavior. |
| `Count` | Optional amount, mainly used for bonus points. |
| `Weight` | Raw reward weight before normalization. |

The script groups rows by `Level`, then normalizes enabled rewards: `chance = reward_weight / total_enabled_weight_for_that_level * 100`. During harvest, it rolls: `n_roll = randomint(100)` and walks through the current level’s rewards cumulatively until one reward bucket matches.

In `zm_zod_pods.gsc`:
```gsc
function harvest_fungus_pod(e_harvester)
{
	self.model clientfield::increment("pod_harvest");
	e_harvester thread zm_audio::create_and_play_dialog("sprayer", "use");
	wait(0.1);
	self.harvested_in_round = level.round_number;
	zm_unitrigger::unregister_unitrigger(self.trigger);
	self.trigger = undefined;
	self notify(#"harvested", e_harvester);
	var_785a5f87 = self.n_pod_level;
	self.n_pod_level = 0;
	self.model clientfield::set("update_fungus_pod_level", self.n_pod_level);
	wait((getanimlength(("p7_fxanim_zm_zod_fungus_pod_stage" + var_785a5f87) + "_death_bundle")) - 0.5);
	e_harvester recordmapevent(24, gettime(), self.origin, level.round_number, var_785a5f87);
	level notify(("pod_" + self.script_int) + "_harvested");
	n_roll = randomint(100);
	n_cumulation = 0;
	var_68a89987 = 0;
	foreach(s_reward in level.fungus_pods.rewards[var_785a5f87])
	{
		/#
			str_forced = getdvarstring("");
			if(isdefined(str_forced) && str_forced != "")
			{
				s_reward_forced = 1;
				s_reward = level.fungus_pods.debug_reward_list[str_forced];
				setdvar("", "");
			}
		#/
		if(s_reward.type == "weapon")
		{
			s_reward.do_not_consider = function_b0138b1(s_reward.item);
		}
		if(isdefined(s_reward.do_not_consider) && s_reward.do_not_consider)
		{
			continue;
		}
		n_cumulation = n_cumulation + s_reward.chance;
		if(n_cumulation >= n_roll || (isdefined(s_reward_forced) && s_reward_forced))
		{
			var_68a89987 = 1;
			switch(s_reward.type)
			{
				case "craftable":
				{
					s_reward.do_not_consider = 1;
					normalize_reward_chances();
					playsoundatposition("evt_zod_pod_open_craftable", self.origin);
					drop_point = self.origin + vectorscale((0, 0, 1), 36);
					zm_zod_idgun_quest::special_craftable_spawn(drop_point, "part_skeleton");
					if(level flag::get("part_skeleton" + "_found"))
					{
						break;
					}
					else
					{
						mdl_part = level zm_craftables::get_craftable_piece_model("idgun", "part_skeleton");
						var_55d0f940 = struct::get("safe_place_for_items", "targetname");
						mdl_part.origin = var_55d0f940.origin;
						s_reward.do_not_consider = 0;
						normalize_reward_chances();
					}
					break;
				}
				case "grenade":
				{
					v_spawnpt = self.origin;
					grenade = getweapon("frag_grenade");
					n_rand = randomintrange(0, 4);
					e_harvester magicgrenadetype(grenade, v_spawnpt, vectorscale((0, 0, 1), 300), 3);
					playsoundatposition("evt_zod_pod_open_grenade", self.origin);
					if(n_rand)
					{
						wait(0.3);
						if(math::cointoss())
						{
							e_harvester magicgrenadetype(grenade, v_spawnpt, vectorscale((0, 0, 1), 300), 3);
						}
					}
					break;
				}
				case "parasite":
				{
					if(isdefined(e_harvester))
					{
						array::add(level.a_wasp_priority_targets, e_harvester);
					}
					s_temp = spawnstruct();
					s_temp.origin = self.origin + vectorscale((0, 0, 1), 30);
					var_b20468d0 = zm_ai_wasp::special_wasp_spawn(1, s_temp, 32, 32, 1, 1, 1);
					if(!ispointinnavvolume(var_b20468d0.origin, "navvolume_small"))
					{
						v_nearest_navmesh_point = var_b20468d0 getclosestpointonnavvolume(s_temp.origin, 100);
						if(isdefined(v_nearest_navmesh_point))
						{
							var_b20468d0.origin = v_nearest_navmesh_point;
						}
					}
					break;
				}
				case "powerup":
				{
					str_item = s_reward.item;
					while(!isdefined(str_item) || (str_item === "full_ammo" && var_785a5f87 != 3))
					{
						str_item = zm_powerups::get_valid_powerup();
					}
					if(isdefined(s_reward.count) && str_item == "bonus_points_team")
					{
						level.fungus_pods.bonus_points_amount = s_reward.count;
					}
					zm_powerups::specific_powerup_drop(str_item, self.origin, undefined, undefined, 1);
					break;
				}
				case "weapon":
				{
					playsoundatposition("evt_zod_pod_open_weapon", self.origin);
					self thread dig_up_weapon(e_harvester, s_reward.item);
					break;
				}
				case "zombie":
				{
					s_temp = spawnstruct();
					s_temp.origin = function_c9466e61(self.origin, 20);
					if(!isdefined(s_temp.origin))
					{
						s_temp.origin = self.origin;
					}
					s_temp.script_noteworthy = "riser_location";
					s_temp.script_string = "find_flesh";
					zombie_utility::spawn_zombie(level.zombie_spawners[0], "aether_zombie", s_temp);
					break;
				}
				case "shield_recharge":
				{
					v_origin = function_c9466e61(self.origin, 20);
					var_7905adb2 = rocketshield::create_bottle_unitrigger(v_origin, (0, 0, 0));
					var_7905adb2 thread function_92f587b4();
					break;
				}
				default:
				{
					break;
				}
			}
			break;
		}
	}
	if(!var_68a89987)
	{
		str_item = zm_powerups::get_valid_powerup();
		zm_powerups::specific_powerup_drop(str_item, self.origin, undefined, undefined, 1);
	}
	arrayremovevalue(level.fungus_pods.a_e_spawned, self);
	if(!isdefined(level.fungus_pods.a_e_unspawned))
	{
		level.fungus_pods.a_e_unspawned = [];
	}
	else if(!isarray(level.fungus_pods.a_e_unspawned))
	{
		level.fungus_pods.a_e_unspawned = array(level.fungus_pods.a_e_unspawned);
	}
	level.fungus_pods.a_e_unspawned[level.fungus_pods.a_e_unspawned.size] = self;
}
```

##### Dynamic reward disabling

Some rewards can be disabled or skipped at runtime:

| Reward | Runtime behavior |
|---|---|
| `shield_recharge` | Disabled until `shield_built`. |
| `weapon` | Skipped if an alive player already has that weapon base or an upgraded form. |
| `craftable` | The Apothicon Servant part reward is marked used after a successful drop, then the table is normalized again. |
| `full_ammo` from generic powerup logic | Only allowed for level 3 pods. |
| No selected reward | Falls back to a generic valid powerup. |

#### Reward types

| Type | Behavior |
|---|---|
| `powerup` | Drops a specific powerup if `Item` is set, otherwise uses generic valid powerup logic. `bonus_points_team` uses `Count` as the points amount. |
| `weapon` | Spawns a temporary weapon pickup above the pod. |
| `parasite` | Spawns a parasite near the pod. |
| `zombie` | Spawns a zombie near the pod. |
| `grenade` | Throws at least one frag grenade from the pod, with a chance for an additional grenade. |
| `shield_recharge` | Spawns a rocket shield recharge bottle. |
| `craftable` | Spawns the Apothicon Servant part. |

#### Default reward probabilities from this CSV

The tables below show the default normalized chances if none are disabled. To recalculate the chance see [Reward roll logic](#reward-roll-logic). For example the chance for a powerup from a mature pod with `L3_raygun` and `L3_idgun_part` disabled are `34 / (34 + 20 + 10 + 12 + 8 + 15 + 10) * 100 = 31,19%` instead of `24.82%`.

##### Level 1 — small pod

| ScriptID | Type | Item | Count | Weight | Default chance |
|---|---|---|---:|---:|---:|
| `L1_powerup` | `powerup` |  |  | 30 | 16.22% |
| `L1_pistol_revolver38` | `weapon` | `pistol_revolver38` |  | 25 | 13.51% |
| `L1_pistol_burst` | `weapon` | `pistol_burst` |  | 15 | 8.11% |
| `L1_sniper_fastbolt` | `weapon` | `sniper_fastbolt` |  | 15 | 8.11% |
| `L1_parasite` | `parasite` |  |  | 30 | 16.22% |
| `L1_zombie` | `zombie` |  |  | 30 | 16.22% |
| `L1_grenade` | `grenade` |  |  | 30 | 16.22% |
| `L1_shield_recharge` | `shield_recharge` |  |  | 10 | 5.41% |

##### Level 2 — medium pod

| ScriptID | Type | Item | Count | Weight | Default chance |
|---|---|---|---:|---:|---:|
| `L2_powerup` | `powerup` |  |  | 22 | 14.86% |
| `L2_points_200` | `powerup` | `bonus_points_team` | 200 | 8 | 5.41% |
| `L2_shotgun_pump` | `weapon` | `shotgun_pump` |  | 15 | 10.14% |
| `L2_pistol_fullauto` | `weapon` | `pistol_fullauto` |  | 15 | 10.14% |
| `L2_smg_standard` | `weapon` | `smg_standard` |  | 10 | 6.76% |
| `L2_parasite` | `parasite` |  |  | 20 | 13.51% |
| `L2_grenade` | `grenade` |  |  | 20 | 13.51% |
| `L2_zombie` | `zombie` |  |  | 20 | 13.51% |
| `L2_points_500` | `powerup` | `bonus_points_team` | 500 | 8 | 5.41% |
| `L2_shield_recharge` | `shield_recharge` |  |  | 10 | 6.76% |

##### Level 3 — mature pod

| ScriptID | Type | Item | Count | Weight | Default chance |
|---|---|---|---:|---:|---:|
| `L3_powerup` | `powerup` |  |  | 34 | 24.82% |
| `L3_points_1000` | `powerup` | `bonus_points_team` | 1000 | 20 | 14.60% |
| `L3_firesale` | `powerup` | `fire_sale` |  | 10 | 7.30% |
| `L3_raygun` | `weapon` | `ray_gun` |  | 3 | 2.19% |
| `L3_smg_sten` | `weapon` | `smg_sten` |  | 12 | 8.76% |
| `L3_shotgun_fullauto` | `weapon` | `shotgun_fullauto` |  | 8 | 5.84% |
| `L3_ar_damage` | `weapon` | `ar_damage` |  | 15 | 10.95% |
| `L3_shield_recharge` | `shield_recharge` |  |  | 10 | 7.30% |
| `L3_idgun_part` | `craftable` |  |  | 25 | 18.25% |

---

### Revelations Zombie Despawns

#### - What Happens
On Revelations, zombies can randomly despawn right after spawning or disappear right in front of you (even while looking at them), getting added back to `level.zombie_total` and delaying spawns.

#### - Why it happens
After waiting **30 seconds** at the start of rounds when zombies start spawning 1–5 or **20 seconds** on round 6+, [`cleanup_main`](https://github.com/oJumpy/t7-zm_scripts/blob/main/zm/zm_genesis_cleanup_mgr.gsc#L81) runs an island check every **3 seconds** using [`function_37a5b776`](https://github.com/oJumpy/t7-zm_scripts/blob/main/zm/zm_genesis_cleanup_mgr.gsc#L134).

If any alive player is inside one of the 7 island volumes (`start_island`, `apothicon_island`, `temple_island`, `prototype_island`, `asylum_island`, `prison_island`, `arena_island`) and isn't mid-jump-pad (`is_flung`) or outside all islands (such as mid-teleport), any zombie **not** touching that same island is de-spawned **when that 3 seconds check runs**, **before** checking alive time, active zone, distance, or if a player can see it.

This causes despawns in 3 ways:

1. 
   Every zombie spawns at the master spawner under the map for 1 server frame (`0.05s`) before [`move_zombie_spawn_location`](https://github.com/oJumpy/t7-zm_scripts/blob/main/zm/_zm_utility.gsc#L304) moves it to its window. If the cleanup check runs during that 1 frame, the zombie is still in the master spawner under the map (not in any island) and gets despawned on that check.
2. 
   `cleanup_main` adds `n_next_eval = n_next_eval + 3000;`. Because `n_next_eval` freezes between rounds and during the 30s/20s wait at the start of rounds, it falls 30–40~ seconds behind. As soon as that wait ends, instead of checking once every 3s, `cleanup_main` runs multiple checks back to back over 1.5~ seconds to catch up, which can repeatedly catch respawned zombies inside the master spawner.
3. 
   **5 spawners and paths around them outside all 7 islands** zombies de-spawn on the cleanup check even if you are looking right at them, until they walk inside the island volume:
     * `zm_temple_box_zone` (DE box window & path out of it)
     * `zm_castle_undercroft_zone`
     * `zm_prototype_apothicon_zone` (2 spawners)
     * `zm_temple2_zone`

#### - Notes
* **Going back to lobby instead of `fast_restart` does nothing:** this happens from map volumes and cleanup logic every game. No matter what.
* There is no practical workaround since almost every playable spot sits inside one of the 7 island.

---

# TODO

Turned Army // TODO

Danger Closest Gum invulnerability from flogger in coop // TODO

Gondola odds Der Eisendrache // TODO

Napalm Freeze // TODO

If you instantly kill the napalm while it spawns, the game will freeze.

You have to be careful using:
 death machines
the explosion from a nearby Shrieker/Sonic Zombie.

Strange Spiders behaviour // TODO

Spider won't move after it spawns, and after a half a second to a second it just teleports, somewhere random in the room, and sometimes upside down, sideways or normal but stuck in the ground, and it won't move, after this teleport For a few minutes it seems that it teleports to the same location 


on Revelations furies and Keeper not spawning when players stand in certain locations // TODO

Shang PAP causing random CI's very inconsistent, need to look what could cause it // TODO

---

