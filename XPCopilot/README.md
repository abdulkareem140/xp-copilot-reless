# XPCopilot: a virtual First Officer for X-Plane 12

XPCopilot is a native X-Plane 12 plugin (C++, XPLM SDK 4.x) that acts as your Pilot Monitoring:

- **You talk, it acts.** Hold push-to-talk and say *"flaps one"*. The F/O checks the speed limit, moves the lever, confirms the lever really moved, and answers *"Flaps one"*.
- **It talks to you.** It makes the standard callouts by itself: *"One hundred knots"*, *"V1"*, *"Rotate"*, *"Positive climb"*, *"One thousand to go"*, *"Spoilers"*, *"Reverse green"* and *"Seventy knots"*.
- **It does the F/O's own work.** After landing it disarms the spoilers, retracts the flaps, switches the strobes and landing lights off, the taxi light on and starts the APU, then asks *"After landing checklist?"*. It offers each checklist at the right moment (before takeoff while you taxi, approach below ten thousand feet, landing with gear down and flaps set) and switches the lights at lineup and at ten thousand feet.
- **It reads the checklists.** Say *"before start checklist"*. The F/O reads each item, you answer *"set"* or *"checked"*, the F/O confirms *"Check"* and looks at the aircraft. If the parking brake or the beacon isn't set, he says so and sets it himself.
- **It watches the runway and the traffic, like a real F/O.** *"Approaching runway two seven. Final clear, runway clear."* It confirms the runway when you line up and warns on the wrong one, calls *"Stop, stop! We are not on a runway!"* on a takeoff roll from a taxiway, and at 500 ft says *"Runway clear"* or *"Traffic on the runway!"*. Traffic comes from X-Plane's TCAS: X-Plane AI, IVAO (Altitude), VATSIM (xPilot) and BeyondATC traffic.
- **Go-around, radios, briefings.** *"Go around, flaps"*, *"com one one two one decimal five"*, *"squawk four six two one"*, *"QNH one zero one three"*, *"takeoff briefing"*, *"request pushback"* (BetterPushback), *"cabin crew, seats for takeoff"*.
- **Everything runs offline.** Speech recognition is Vosk and the voice is Piper (four natural voices included: American and British, male and female) or the system voice. There is no cloud service and no subscription.
- **New aircraft without recompiling.** Each aircraft is a JSON profile. A profile inherits the generic one and overrides only what differs.

Status: **v1.12.6.** Tested against a simulated X-Plane; first reports from the real sim are coming in. See [Testing status](#testing-status).

## Supported aircraft

| Aircraft | Profile | State |
|---|---|---|
| ToLiss A319 / A320 / A321 / A330 / A340 | `toliss_a32x.json` | Some ToLiss datarefs are marked *UNVERIFIED*. |
| Zibo 737-800X, LevelUp 737NG, default 737 | `zibo_737.json` | New in 1.3. MCP, speedbrake and autobrake use the `laminar/B738` names (*UNVERIFIED*); flaps UP–40. |
| FlightFactor 777v2 | `ff_777.json` | New in 1.3. X-Plane's own commands; flaps UP–30 (*UNVERIFIED* detents). |
| Rotate MD-11 / MD-11F | `rotate_md11.json` | New in 1.3. Three engines; flaps UP–50 (*UNVERIFIED* detents). |
| Boeing 747-8 | `b747_8.json` | New in 1.3. Four engines; flaps UP–30 (*UNVERIFIED* detents). |
| Diamond DA62 | `da62.json` | New in 1.3. GA twin: flaps UP / APP / LDG, no APU, no V1. |
| Default X-Plane airliners and anything else | `_generic.json` | Standard X-Plane datarefs only |

Each new profile has its own checklists (`checklists/b737.json`, `b777.json`, `md11.json`, `b747.json`, `da62.json`). When an aircraft loads, `Log.txt` lists every dataref or command of its profile that the aircraft does not have (`profile check: …`). Send that part of the Log and the profile gets fixed.

## Install (Windows)

1. Copy the `XPCopilot` folder to `X-Plane 12/Resources/plugins/`.
2. Voice recognition is built in: the English speech model ships inside the plugin, so there is nothing else to download.
3. Start X-Plane and open **Plugins > XPCopilot > Settings**. Click **Set key** and press the key you want for push-to-talk, or **Set button** and press a joystick button. (Binding `XPCopilot/push_to_talk` in X-Plane's own keyboard or joystick settings also works.)
4. Pick the F/O's voice in **Settings > Voice**. Four natural (Piper) voices are included; your system voices are there too.

### Updates with SkunkCrafts Updater

From 1.6.0 the plugin folder has a `skunkcrafts_updater.cfg`, so [SkunkCrafts Updater](https://forums.x-plane.org/index.php?/forums/topic/292710-skunkcrafts-updater-standalone-client/) finds XPCopilot by itself and updates it: install the zip once, then let the updater bring each new version. It downloads only the files that changed. It never touches `config.json`, `settings.json` or `crash.txt`.

## The window

Open it from **Plugins > XPCopilot > Show / hide window**. Its header shows the aircraft's registration and type, and three buttons: **pop out** (its own window, for a second screen; click again to bring it back), **minimize** and **close**. Drag the header to move the window, and its edges to resize it.

Minimized, it becomes a small strip: the flight profile with the aircraft on it, what the F/O is doing (*F/O READY*, *F/O WAITING*, *LISTENING*), the phase and level, and the elapsed time from the takeoff roll (*ET 01:42*). Drag it anywhere; click it to open the window again.

It has three tabs:

- **Crew:**
  - The flight profile: gate, taxi, takeoff, climb, cruise (with the highest level flown), descent, approach and landing, with the departure airport and runway on the left and the arrival on the right. The flown part turns green and the current phase is lit.
  - A data row: on the ground, groundspeed, QNH, V1/VR/V2 and the pitch trim (green once the F/O has checked them); in the air, groundspeed, altitude, vertical speed and QNH.
  - **F/O NOW:** what the F/O is doing or waiting for: the checklist item he is reading (with the list and the item number), a checklist or flow he offered, the flight control check, an engine start he is watching, or a reminder such as *FLIGHT CONTROLS ... CHECK* while you taxi.
  - Before departure, the ground checks: engines started, flight controls, pitch trim and takeoff speeds.
  - **Interphone:** the conversation with the F/O. His warnings (*"Captain, ..."*) are amber. Click the box at the bottom and **type** a command (for example `gear up`, then Enter), which is useful without a microphone. **Hold to talk** is a push-to-talk button for the mouse.
- **Checklists:** a progress bar of the aircraft's normal checklists (*B/START*, *A/START*, *B/TO* ...): green when done, amber while being read. Click one, or use the arrows beside its name, to look at it. Done items get a tick and the current item is amber. **Start**, **Check**, **Skip**, **Repeat** and **Stop** run the checklist without speaking.
- **Settings:** status chips at the top (microphone, voice, push-to-talk key, flight phase), four pages on the left, and a help line at the bottom that explains whatever is under the mouse.
  - **Push to talk:** a keyboard key (with Ctrl/Alt/Shift if you like), a joystick button, and *Hold to talk* or *Press on / press off*. For a joystick button, leave the button unassigned in X-Plane's joystick settings.
  - **Voice:** *American male (Joe)*, *American female (Kristin)*, *British male (Northern English)*, *British female (Cori)*, or your system's voice. Then speed, volume, **Test voice**, and where it plays: *Cockpit* (X-Plane's cockpit sound, the default), *Copilot radio* (follows the radio volume and the aircraft's audio panel) or, on Windows, *Windows sound* (straight to your speakers, outside X-Plane). If the F/O is silent, try another output; problems are also shown in the Crew tab.
  - **Microphone:** the input device, a live level meter, and **Test mic**, which listens for four seconds and shows what it understood without acting on it.
  - **Flows & callouts:** switches for the callouts, the F/O's flows, the checklist offers, the runway and traffic calls, and whether the window opens when X-Plane starts.

Settings are saved automatically in `XPCopilot/settings.json`, which takes priority over `config.json` and is kept when you update the plugin.

**"Say again":** when the F/O doesn't understand you, what he heard goes into `XPCopilot/misheard.txt`. Type what you meant in the window (within a minute) and he learns it for next time, in `XPCopilot/learned.json`. Delete a line there to make him forget it.

**Updates:** once per start XPCopilot checks the version file SkunkCrafts Updater uses on GitHub. When a newer version is out, the window says so and the header shows **UPDATE x.y.z AVAILABLE**. Turn it off in Settings (*Tell me about updates*).

## The F/O's flows

You are the captain: the F/O asks before he touches anything. With **F/O flows** on (Settings, or say *"flows on"* / *"flows off"*), at each point of the flight he asks a short question; answer *"yes"* and he does the items, *"no"* / *"standby"* and he leaves them. Anything already in place is skipped, and if nothing is left to do he doesn't ask.

| When | The F/O asks | On *"yes"* he does |
|---|---|---|
| Both engines started | *APU off?* | APU bleed off, APU off |
| Taxiing out | *Taxi light on?* | Taxi light on |
| You say *"lined up"* / *"cleared for takeoff"* | (your call: no question) | Strobes, landing lights, nose light on, TCAS TA/RA, radar on |
| Flaps and gear up after takeoff | *After takeoff items?* | Taxi light off |
| Climbing through the transition altitude | *"Transition altitude." Set standard?* | Both altimeters to STD |
| Climbing through 10,000 ft | *"Ten thousand." Landing lights off?* | Landing lights off |
| Descending through 10,000 ft | *"Ten thousand." Landing lights on?* | Landing lights on (the cabin call is made at once) |
| Descending through the transition level | *"Transition level." Set QNH?* | Destination QNH |
| Gear down on approach | *Landing lights on?* | Landing lights and nose light on (A320: runway turnoff lights too) |
| Off the runway after landing, below 30 kt | *After landing items?* | Spoilers disarmed, flaps up, strobes and landing lights off, taxi light on, radar off, TCAS standby, APU start |
| Parked, brake set, engines off | *Beacon off?* | Beacon off |

The after landing items are never done while the aircraft is still on a runway: the F/O waits until you have vacated it. On the takeoff roll he touches nothing (he starts the chrono, also with the flows off); if a light is off he tells you (see [Human factor](#human-factor-captain-this-is-wrong)).

To have him do the flows without asking, as before 1.8, turn off **Ask before flows** in **Settings > Flows & callouts**. You can always run a flow yourself: *"after landing flow"*, *"parking flow"*, *"lined up"*.

**Checklists are yours to call.** The F/O does not start or offer the normal checklists any more: say *"before takeoff checklist"* when you want it. To have him offer them again (*"Before takeoff checklist?"*), turn on **Checklist offers** in the same settings page. Only a clear answer counts: *"yes"*, *"go ahead"*, *"read it"*; *"no"*, *"standby"*, *"not now"*, *"negative"*. The emergency checklists are always offered (see [Emergencies](#emergencies)).

When you say *"check"* or *"checked"* outside a checklist (as the SOPs have you acknowledge a call), the F/O takes it without a word.

Flows are defined in the profiles (`"flows"` in `_generic.json`, inherited by every aircraft); see `src/aircraft/Flows.h` for the format (`ask_text`, `off_runway`).

## Runway and traffic

The F/O reads every airport's runways from your scenery (`Custom Scenery/*/Earth nav data/apt.dat` in `scenery_packs.ini` order, then X-Plane's global airports) and watches the traffic X-Plane's TCAS shows. That is X-Plane AI, plus the traffic of IVAO Altitude, VATSIM xPilot and BeyondATC: they draw it with XPMP2, which shares it with TCAS (only one plugin can, so keep TCAS sharing on in the one you use).

| When | The F/O says |
|---|---|
| Taxiing up to a runway (holding point) | *"Approaching runway two seven. Final clear, runway clear."* or *"Caution, traffic on final, three miles."* / *"Caution, traffic on the runway."* |
| You line up | *"Runway two seven, checks."* If you gave a departure runway and this is another: *"Check runway! We are on runway zero niner, departure runway is two seven."* |
| Takeoff roll off a runway | *"Stop, stop! We are not on a runway!"* |
| Final, 1000 ft | If you gave a landing runway and are lined up for another: *"Check runway! …"* |
| Final, 500 ft | *"Runway clear."* or *"Traffic on the runway!"* |
| Taxiing | *"Traffic ahead, one hundred metres."*, *"Traffic on the left."* |

Ask him: *"departure runway two seven left"*, *"landing runway two seven"*, *"confirm runway"*, *"check traffic"* / *"check final"*, *"clear left"* (he answers for his side: *"Clear right."*) or *"check right"*. Off in **Settings > Flows & callouts**.

## Go-around

*"Go around, flaps"*: the F/O says *"Go around"*, sets the go-around flaps (one step up, or the aircraft's go-around setting, for example 30 → 15 on the 737) and calls *"Positive climb"*. You call *"gear up"* and the flaps from there; he checks the speed for each step. His approach calls stop at once. The after takeoff checklist, the gear-down lights and the landing checklist come again for the next approach. He stays on QNH on the missed approach: no STD, no second *"Ten thousand"*.

## Pilot Monitoring calls

| When | The F/O says |
|---|---|
| Takeoff roll, both engines at takeoff thrust | *"Thrust set"* |
| You call the takeoff FMA (*"MAN FLEX, SRS, RUNWAY, A/THR blue"*) | *"Checked"*, or what is missing on the A320's FMA: *"Check FMA. No SRS"* |
| A320 in flight: you call an FMA change (*"ALT star"*, *"G S blue"*, *"LOC star"*) | *"Checked"*, or what the FMA shows: *"Captain, F M A shows speed, alt, heading, loc blue"* |
| A320 in flight: an FMA change nobody called in 4 s (1 s when he flies) | He calls it: *"Alt star"*, *"Thrust climb, climb"*, *"G S blue"* |
| Through the minimums | Waits for *"continue"* / *"landing"* or *"go around"*; nothing said in 4 s: *"Minimums. Continue or go around?"* |
| Approach, gear down, below 1500 ft: speed 5 kt below or 10 kt above the target | *"Speed"* |
| Below 1000 ft, descending faster than 1000 ft/min | *"Sink rate"* |
| Bank over 35° in flight | *"Bank angle"* |
| ILS below 1500 ft: localizer off by half a dot, glideslope by one dot | *"Localizer"*, *"Glideslope"* |
| 1000 ft above the ground | *"One thousand, stabilized"*, or *"One thousand, not stabilized, go around"* (gear down, landing flaps, speed −5/+10 kt, sink under 1000 ft/min) |
| Landing roll (A320) | *"Spoilers"*, *"Reverse green"*, *"Decel"*, *"Seventy knots"* (Boeing: *"Speedbrakes up"*, *"Reversers normal"*, *"Sixty knots"*) |

The target speed is the autopilot speed (ToLiss: the speed target on the PFD). *"Callouts off"* turns all of them off.

**Transition:** the F/O sets STD through the transition altitude and the destination QNH through the transition level. On the ToLiss A320 he takes both and the QNH from the MCDU PERF pages. Otherwise say them: *"transition altitude five thousand"*, *"transition level six zero"*, *"destination QNH one zero one three"*. Without them he uses 18,000 ft and the sea-level pressure where you are.

**Rejected takeoff:** say *"stop"* on the takeoff roll. The F/O makes the roll-out calls, and once stopped says *"Aircraft stopped"*, sets the parking brake and calls *"Attention, crew at stations"*. During a pushback, *"stop"* stops the pushback.

**Controls:** *"your controls"*: *"I have control"*, and in the air he engages the autopilot. *"My controls"* / *"I have control"*: *"You have control"*; the autopilot stays as it is. He only touches the autopilot on aircraft where he can see whether it is engaged.

## On the ground with the captain: engine start, flight controls, trim, speeds

New in 1.9. The F/O monitors these with you, the way a Pilot Monitoring does:

- **Engine start.** Say *"start engine two"* (or just start it): *"Starting engine two"*, then from the engine display *"Start valve open"*, *"N2 rising"*, *"Fuel flow"*, *"Oil pressure rising"*, *"EGT rising"*, *"N1 rising"*, *"Start valve closed"*, *"Engine two stabilized"*. If something goes wrong he tells you: *"Captain, no light off, engine two"* (fuel flowing for 20 s and the EGT not rising), *"Captain, hung start, engine two"* (N2 stuck below idle for 30 s). If the beacon is off when you call the start: *"Captain, beacon off"*. The start valve calls need the aircraft's start valves (ToLiss A320); on other aircraft the rest is said.
- **Flight control check.** Say *"flight control check"* (*"Go ahead"*), or just move the stick to a stop after engine start. Move the sidestick / yoke full up, full down, full left, full right and back, then the rudder pedals: he calls *"Full up"*, *"Full down"*, *"Neutral"*, *"Full left"*, *"Full right"*, *"Neutral"*, *"Full left rudder"*, *"Full right rudder"*, *"Neutral"*, then *"Flight controls checked"*. No rudder pedals: the stick is enough. Not finished: *"Flight control check not complete, full right"*. The before takeoff checklist's *"Flight controls"* item waits for it, and on the takeoff roll he says *"Captain, flight controls not checked"* if it was never done.
- **Pitch trim.** *"Check pitch trim"*: on the ToLiss A320 he reads the THS, *"Pitch trim one point two up"*. Give him your takeoff trim from the MCDU (*"trim one point two up"*, *"takeoff trim zero point five nose down"*) and he compares: *"Pitch trim one point two up, checked"*, or *"Captain, pitch trim is zero point eight up, takeoff trim one point two up"*. On other aircraft he checks the trim against the aircraft's takeoff trim: *"Pitch trim set for takeoff"* or *"Captain, pitch trim not set for takeoff"*.
- **Takeoff speeds.** *"Check takeoff speeds"*: he reads them from the FMS (ToLiss: MCDU PERF), *"V1 one four two, rotate one four five, V2 one four nine, flex sixty. Checked"*. If the speeds you said differ from the FMS, or are out of order, he tells you.
- **Timer.** On the takeoff roll he starts the chrono (elapsed time) himself, with the flows on or off. *"Start the timer"* / *"stop the timer"* work at any time.

## Human factor: "Captain, this is wrong"

A good First Officer speaks up. When something is not as it should be, he tells you, once:

| When | The F/O says |
|---|---|
| Takeoff roll and the before takeoff checklist wasn't done | *"Captain, before takeoff checklist not done"* |
| Takeoff roll without takeoff flaps | *"Captain, flaps not set"* |
| Takeoff roll with the parking brake set | *"Captain, parking brake set"* |
| Takeoff roll with the speedbrakes out | *"Captain, speedbrakes extended"* |
| Takeoff roll with the landing lights off | *"Captain, landing lights off"* |
| Takeoff roll with TCAS not in TA/RA (A320) | *"Captain, TCAS not in TA RA"* |
| Below 1000 ft on approach with the gear up | *"Captain, gear not down"* |
| Below 800 ft, gear down, spoilers not armed | *"Captain, spoilers not armed"* (not on the ToLiss: its arming can't be read yet) |
| Faster than 260 kt below 10,000 ft | *"Captain, speed, two fifty below ten thousand"* |
| Taxiing faster than 30 kt | *"Captain, taxi speed"* |
| Taxiing with the engines running and the beacon off | *"Captain, beacon off"* |

They are callouts in the profiles (`hf_…` in `_generic.json`); *"callouts off"* turns them off with the others.

## Emergencies

The F/O watches for failures in every phase, calls them, and offers the checklist. The emergency checklists are offered even with **Checklist offers** off.

| When | The F/O says | Then asks |
|---|---|---|
| Engine fire | *"Engine fire, engine one"* | *Engine fire checklist?* |
| An engine stops in flight | *"Engine failure, engine two"* | *Engine failure checklist?* |
| An engine stops on the takeoff roll | *"Engine failure, engine one"* (stop or go is your decision) | |
| Cabin altitude above 10,000 ft | *"Cabin altitude"* | *Emergency descent checklist?* |
| Low fuel warning | *"Low fuel"* | *Low fuel checklist?* |
| Stall warning | *"Stall"* | |
| Master warning / caution in flight | *"Master warning"* (A320: with the ECAM title, *"Master warning. Engine 1 fire"*) | A320: *ECAM actions?* |

Answer *"yes"* (or *"ECAM actions"*) and he reads it like any checklist. A normal checklist in progress gives way to it.

- **ECAM actions (ToLiss A320):** he reads the blue action lines on the E/WD as a checklist: *"Thrust lever 1"* - *"idle"*. Say *"ECAM actions"* at any time.
- **"Mayday"** / *"declare emergency"*: *"Mayday, squawk seven seven zero zero"*; he sets 7700 and calls the purser.
- **"Nearest airport"**: the nearest airport with a runway of at least 1800 m (set `"min_runway"` in a profile's `vars` to change it), with bearing and distance: *"Nearest suitable airport Echo Delta Delta Foxtrot, bearing zero niner zero, forty two miles"*.
- You can start them yourself: *"engine fire checklist"*, *"engine failure checklist"*, *"emergency descent checklist"*, *"smoke checklist"*, *"low fuel checklist"*, *"unreliable speed checklist"*.

These checklists (`checklists/emergency.json`) are short memory aids, the same for every aircraft. **Always follow your aircraft's own QRH and ECAM**: XPCopilot is a training aid, not a procedure.

## Radios, briefings, pushback and cabin

- **Radios:** *"com one one two one decimal five"* (sets the standby and swaps it in, then reads it back), *"com two standby one three five decimal seven seven five"*, *"swap com one"*, *"squawk four six two one"*, *"Q N H one zero one three"*, *"altimeter two niner niner two"*, *"standard"*.
- **ATC clearances:** say the whole instruction as you read it back: *"cleared Jeddah, climb four thousand, squawk two three four five, departure frequency one one niner decimal seven"*. He sets each part (altitude, squawk, frequency on standby, heading, speed, QNH) and reads it back once: *"Climb four thousand, squawk two three four five, one one nine decimal seven on standby, com one"*.
- **Taxi:** *"taxi to runway two seven via alpha bravo one, hold short runway two five"*: *"Taxi to runway two seven via alpha, bravo one, hold short runway two five"*. Approaching runway 25: *"Approaching runway two five, hold short"*; onto it: *"Captain, hold short runway two five!"*. *"Cross runway two five"* clears it.
- **Briefings:** *"takeoff briefing"* reads the runway, flaps, V-speeds, initial climb and squawk, plus the engine failure brief. *"Approach briefing"* reads the runway, minimums, QNH and the go-around.
- **Pushback:** *"request push back"* / *"stop push back"* run BetterPushback (`BetterPushback/start`, `BetterPushback/stop`).
- **Cabin:** *"cabin crew, seats for takeoff"*, *"… prepare for landing"*, *"… arm doors and cross check"*, *"… disarm doors and cross check"*, *"boarding complete"*. The F/O makes the PA. To have a cabin-announcement plugin play it instead, put that plugin's command names in `config.json`:

```jsonc
"cabin_commands": { "takeoff": "<plugin command>", "landing": "...", "doors_arm": "...", "doors_disarm": "...", "boarding": "..." }
```

(X-Plane's keyboard settings list a plugin's commands: search for its name.)

## 3D First Officer (ToLiss Airbus only)
A 3D F/O in the right seat of the ToLiss A319 / A320 / A321 / A330 / A340. He moves with what he does:
- He looks at you when you talk (push-to-talk) and while he talks, and his jaw moves with his voice.
- He reaches up for the overhead (lights, APU, signs, packs), forward for the FCU, for the gear lever and
  autobrake, down to the pedestal (radios, transponder, TCAS, park brake) and the flaps lever, and for his chrono.
- Between jobs he looks at the PFD, the ND, the ECAM or outside; he blinks and breathes.

**He comes in by himself:** in a ToLiss Airbus XPCopilot draws him in the right seat, where the ToLiss F/O
figure sits, and he moves with the F/O seat. The ToLiss figure is hidden while he is shown. No file of the
aircraft is changed: the ToLiss hides its whole cockpit when one is. (If 1.12.0 to 1.12.2 changed the aircraft,
XPCopilot puts it back by itself; load the aircraft once more then.)

**If the ToLiss cockpit goes missing:** send `Resources/plugins/XPCopilot/cockpit_log.txt` with your Log.txt. At
each aircraft load it writes down the aircraft's files, what XPCopilot put back, everything XPCopilot wrote to the
aircraft, and the ToLiss switches that hide or show the cockpit. **3D F/O: Off** in Settings turns everything of
him off, to test whether he has to do with it at all.

**Settings > 3D F/O:**
- **Remove** takes him out, the ToLiss figure comes back, and he is not added again in that aircraft. **Add him** brings him back.
- **Shown** hides him without removing him (the ToLiss figure shows while he is hidden).
- **Left / right, Down / up, Forward / back:** 1 cm or 5 cm a press, kept per aircraft. **Reset** puts him back
  onto the ToLiss seat. The moves are commands too: `XPCopilot/fo3d/seat_forward`, `seat_back`, `seat_up`,
  `seat_down`, `seat_left`, `seat_right`.
- **Check a pose:** Rest, Look, Talk, Overhead, FCU, Gear, Pedestal, Flaps, MCDU, Chrono. He holds the pose until
  you press it again, so you can see from your seat whether his hand meets the control.
- **Each control its own hand position:** the row above the poses goes through every control he works
  (landing lights, APU master, gear, flaps ...) with **<** and **>**. Press **Hold**: he puts his hand there, and
  you move it with the controls below. From then on he uses that position for that control alone. A control
  you have not set shares its group pose (shown as "as overhead", "as fcu" ...).
- **Move his hand:** while a pose is held, choose Left hand or Right hand and a joint with **<** and **>**
  (arm up / down, arm out / in, elbow, wrist, fingers ...), then move it with **-5 -1 +1 +5**. He moves at once.
  Your changes are kept in `fo_poses_user.json` (an update does not replace it); **Reset this pose** goes back to
  the pose as shipped.

His poses are in `3d/fo_poses.json` (angles per joint, and which action reaches for which pose), so they can be
tuned without a new build: *Reload profiles and phrases* does not reload them, restart X-Plane.

## APU

*"Start the APU"* / *"APU on"*, *"APU off"*, *"APU master on/off"*, *"APU bleed on/off"*. The F/O says *"APU available"* when it's ready. The ToLiss APU command names are not documented: the profile tries several, and `Log.txt` lists them as `missing all of …` if none is found. If that happens, look up the right names with DataRefTool and send them in.

## Checklists

Say *"before start checklist"* (or *"start the before start checklist"*), or pick one in the Checklists tab and click **Start**.

- The F/O reads each item. Answer with the response (*"set"*, *"closed"*) or any of *"check"*, *"checked"*, *"set"*, *"confirmed"*, *"completed"*, *"yes"*.
- Items with a check are verified against the aircraft: parking brake, beacon, flaps, gear, spoilers, rudder trim, seat belt signs, strobes, APU bleed, engines and batteries, and that V1 and the minimums have been given (say *"V one one four five"*, *"minimums two hundred"*). If one doesn't match, the F/O says *"Check …"*. For switches he can reach (beacon, seat belts, parking brake, strobes, landing lights, spoilers, APU bleed) he puts it right himself (*"Check parking brake, I'll do it … Set"*). Otherwise fix it, by hand or by voice (*"beacon on"*): he notices and carries on. If you answer *"checked"* a second time, your word stands. Say *"skip"* to leave an item. Turn off the F/O's *"Check"* after your answers in **Settings > Flows & callouts**.
- Some items are the F/O's (for example the beacon); it looks and answers them itself.
- *"Say again"* repeats the item, *"stop checklist"* interrupts it. The F/O starts a checklist only when you call it (or say yes to his offer, if offers are on). The command `XPCopilot/checklist_check` answers the current item from a key or button.

ToLiss A320-family aircraft use `checklists/a320.json`; everything else uses `checklists/generic.json`. A profile chooses its file with `"checklists": "a320"`. The format:

```jsonc
{ "name": "A320 family normal checklists",
  "lists": [ { "id": "before_start", "name": "Before start",
               "items": [ { "c": "Parking brake", "r": "Set",
                            "check": { "dataref": "AirbusFBW/ParkBrake", "value": 1 } },
                          { "c": "Beacon", "r": "On", "fo": true } ] } ] }
```

`c` is the challenge, `r` the response, `check` an optional condition (the same format as the profiles) and `fo: true` makes it an F/O item.

## What you can say

The full list is in `phrases.json`. You can edit it to add your own wording.

| Category | Examples |
|---|---|
| Gear and flaps | "gear up", "gear down", "flaps one", "speed checked flaps two", "flaps up", "flaps full" |
| Spoilers | "spoilers arm", "disarm spoilers" |
| FCU / MCP | "heading two seven zero", "altitude five thousand", "climb flight level three five zero", "speed two five zero", "vertical speed minus one thousand" |
| Push / pull | "pull heading", "managed navigation", "open climb", "managed descent", "selected speed", "managed speed" |
| Autopilot | "autopilot one on", "autopilot two on", "autopilot off", "autothrust on", "arm localizer", "arm approach" |
| Lights and signs | "landing lights on", "taxi light off", "strobes on", "beacon on", "nav lights on", "seatbelt signs on" |
| Brakes | "set parking brake", "parking brake off", "autobrake medium" |
| Boeing / MD / GA flaps | "flaps five", "flaps fifteen", "flaps twenty five", "flaps thirty", "flaps approach", "flaps landing" |
| Briefing | "v one one four five", "v r one four eight", "v two one five two", "minimums two hundred" |
| Ground checks | "start engine two", "flight control check", "check pitch trim", "trim one point two up", "check takeoff speeds", "start the timer" |
| Checklists | "before start checklist", "checked", "set", "skip", "next item", "stop checklist", "yes" / "standby" to an offer |
| APU and flows | "start the APU", "APU off", "APU bleed off", "lined up", "after landing flow", "flows off" |
| Runway and traffic | "departure runway two seven left", "landing runway zero niner", "confirm runway", "check traffic", "check final", "clear left", "check right" |
| Go-around | "go around flaps" |
| Rejected takeoff | "stop", "reject", "abort takeoff" |
| Controls | "your controls", "my controls", "i have control" |
| Transition | "transition altitude five thousand", "transition level six zero", "destination q n h one zero one three" |
| TCAS and radar | "tcas ta ra", "ta ra", "tcas ta only", "tcas standby", "radar on", "radar off" (TCAS is hard for the speech model: anything it hears as "...cas..." is taken as a TCAS mode) |
| Emergencies | "mayday", "declare emergency", "nearest airport", "ECAM actions", "engine fire checklist" |
| Takeoff FMA | "man flex s r s runway a thr blue", "man toga s r s runway a thr blue" |
| Lights and FMA | "all lights on", "all lights off", "loc star", "glide slope star", "land green", "flare", "s r s" |
| Radios | "com one one two one decimal five", "com two standby one three two decimal four", "swap com one", "squawk seven zero zero zero", "q n h one zero one three", "altimeter two niner niner two", "standard" |
| Briefings | "takeoff briefing", "approach briefing" |
| Ground and cabin | "request push back", "stop push back", "cabin crew seats for takeoff", "cabin crew prepare for landing", "cabin crew arm doors and cross check" |
| ATC and taxi | "climb four thousand squawk two three four five", "contact departure one two four decimal three five", "taxi via alpha bravo one hold short runway two five", "cross runway two five" |
| Minimums | "minimums two hundred", "radio minimums two hundred", "baro five hundred", "set minimums two hundred", "check minimums", "continue" |
| Systems | "packs off", "engine anti ice on", "wing anti ice on" (where the profile has them: FF 757) |
| Copilot | "callouts off", "say again", "cancel", "status", "voice training" |

Numbers can be spoken digit by digit ("two five zero") or as words ("two hundred fifty", "five thousand").

## Configuration: `config.json`

```jsonc
{
  "speech": {
    "vosk_model": "models/vosk-model-small-en-us-0.15",
    "input_device": "",      // part of the microphone name, empty = system default
    "use_grammar": true      // restrict recognition to known phrases (much better accuracy)
  },
  "voice": { "backend": "auto", "piper_voice": "en_US-joe-medium", "volume": 1.0 },   // auto | piper | system | none
  "callouts": true,
  "flows_ask": true,              // the F/O asks before his flows
  "fo_offers_checklists": false,  // the F/O offers the normal checklists (emergency ones: always)
  "runway_calls": true,
  "cabin_commands": {},     // see "Radios, briefings, pushback and cabin"
  "transition_altitude": 18000
}
```

## How aircraft profiles work

Each action follows the same sequence: **require → do → verify → reply**.

```jsonc
"FLAPS": {
  "require": [{ "dataref": "sim/flightmodel/position/indicated_airspeed", "op": "<=",
                "value": {"slot": "flaps", "map": {"one": 235, "two": 205, "three": 190, "full": 182}},
                "fail": "Unable, speed too high for flaps {flaps}" }],
  "do":     [{ "step_to": "sim/cockpit2/controls/flap_ratio",
               "target": {"slot": "flaps", "map": {"zero": 0, "one": 0.25, "two": 0.5, "three": 0.75, "full": 1}},
               "inc_cmd": "sim/flight_controls/flaps_down", "dec_cmd": "sim/flight_controls/flaps_up" }],
  "verify":  { "dataref": "sim/cockpit2/controls/flap_ratio", "value": {...same map...}, "tolerance": 0.05 },
  "reply":   "Flaps {flaps}"
}
```

- **Step types:** `cmd`, `cmd_begin`, `cmd_end`, `hold` (+`seconds`), `set` (+`index`, `value`), `wait`, `step_to`. Any step can carry an `"if"` condition.
- **Values:** a number, `"$slot"`, `{"dataref": ..., "index", "add", "mul"}`, `{"var": "v1"}`, or `{"slot": ..., "map": {...}}`.
- **Conditions:** `{dataref|var|slot ..., "op": "== != < <= > >=", "value": ..., "tolerance"}`, plus `all`, `any` and `not`.
- **Reply formats:** `{heading:digits}` → "two seven zero", `{altitude:alt}` → "five thousand" or "flight level three five zero", `{vs:words}` → "minus one thousand", `{freq:freq}` → "one two one decimal five", `{squawk:code}` → "zero two zero zero".
- **Go-around flaps:** `"go_around_flaps": {"thirty": "fifteen"}` (current setting → go-around setting). Without it the flaps go one step up.
- **Callouts:** `{"id", "text", "phases": [...], "when": cond, "rearm": cond, "requires_var", "edge"}`. A child profile disables an inherited callout with `{"id": "...", "enabled": false}`.
- **Ground checks:** `"crew_checks": {"engine_start": {"start_valve": "...", "n2": "...", "egt": "...", "fuel_flow": "...", "stable_n2": 50, "egt_limit": 0}, "flight_controls": {"pitch": "...", "roll": "...", "yaw": "...", "enabled": true}, "pitch_trim": {"ths_degrees": "..."}}`. Each key is optional; without one the X-Plane dataref is used (`sim/joystick/yoke_*_ratio` for the controls, the takeoff trim for the trim).
- **Flight phases:** `PARKED TAXI TAKEOFF_ROLL TAKEOFF CLIMB CRUISE DESCENT APPROACH LANDING`. They are worked out from standard datarefs, so they work on every aircraft.
- **Alternative names:** write `"name1|name2"` for a dataref or command whose name differs between versions. The first one that exists is used, and `Log.txt` says which (`using command …`).
- **Matching:** `"match": [{"author_contains": [...]}, {"path_contains": [...]}, {"icao": [...]}]`. The most specific match wins. With no match, `_generic` is used.

**Self-check.** When an aircraft loads, the plugin checks every dataref and command its profile uses, and lists any missing ones in `Log.txt`:

```
[XPCopilot] profile check: 3 datarefs/commands not found in this aircraft:
[XPCopilot]    missing command AirbusFBW/AbrkMed  (action AUTOBRAKE)
```

To correct a profile, use [DataRefTool](https://datareftool.com/) to find the right name, edit the JSON, and choose **Plugins > XPCopilot > Reload** (no restart needed).

## Building

Requirements: CMake 3.20+ and a C++17 compiler. The X-Plane SDK is downloaded automatically, or you can pass `-DXPSDK_DIR=...`.

```bash
# Windows (Visual Studio 2022)
cmake -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release

# Windows plugin cross-compiled from Linux (MinGW)
cmake -B build-win -DCMAKE_TOOLCHAIN_FILE=cmake/mingw-w64.cmake -DCMAKE_BUILD_TYPE=Release
cmake --build build-win

# macOS / Linux
cmake -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build
```

The ready-to-copy plugin folder is created in `build/XPCopilot/`. `scripts/package_windows.sh` builds the Windows zip, including the Vosk DLLs.

Tests (Linux) run with `cd build && ctest`:
- `xpc_tests`: number words, phrase parsing and conditions.
- `sim_harness`: a fake X-Plane that loads the real `.xpl` and flies a scripted takeoff and landing, checking every readback and callout.

## Architecture

```
X-Plane ──XPLM──▶ main.cpp ─▶ Copilot (orchestrator, flight loop, PTT command, menu)
                               ├─ voice/SpeechInput  mic (miniaudio) → Vosk (worker thread) → text
                               ├─ core/PhraseParser  text → intent {action, slots}   (phrases.json)
                               ├─ aircraft/ActionRunner  require → do → verify → reply (profile JSON)
                               ├─ aircraft/FlightPhase + Callouts  automatic calls
                               ├─ core/CrewChecks  engine start, flight control check, pitch trim
                               ├─ voice/Voice  text → WAV (clip / Piper / SAPI) → XPLMPlayPCMOnBus
                               └─ ui/CopilotWindow  header, flight profile, F/O now, checklists, settings, mini strip
```

All X-Plane calls happen on the main thread. Recognition and speech synthesis run on worker threads.

## Testing status

- Tested here: the unit tests, the data consistency check (`tests/check_data.py`), the end-to-end test against a fake X-Plane (with a test airport, TCAS traffic and a fake Piper), Piper synthesis with all four voices, and Linux and Windows (MinGW) builds.
- **Not yet tested:** the new aircraft in the real sim (their profiles are marked *UNVERIFIED* where names come from documentation), the TCAS traffic of IVAO / VATSIM / BeyondATC in a real session, and BetterPushback.
- **Known risk:** the Vosk Windows DLLs include `libstdc++-6.dll`. If another plugin loads a different copy, Vosk may fail to load. If that happens, the window shows "voice input OFF" and typed commands still work.

## Licenses

XPCopilot is © 2026 abdulkareem140, released under the [MIT License](LICENSE). Third-party components are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
