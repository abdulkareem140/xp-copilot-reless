# XPCopilot: a virtual First Officer for X-Plane 12

XPCopilot is a voice-controlled First Officer plugin for X-Plane 12.
Hold push-to-talk and give commands: *"gear up"*, *"flaps one"*, *"heading two seven zero"*, *"autopilot one on"*.
The F/O checks limits, carries out the action, verifies it, and reads it back. It also makes the standard callouts by itself (100 knots, V1, Rotate, Positive climb, 1000 to go, Spoilers, Reverse green, 70 knots).

It does the **F/O's own work**: after landing it disarms the spoilers, retracts the flaps, switches the lights and starts the APU, and it offers each checklist at the right moment (*"Before takeoff checklist?"* while you taxi, *"After landing checklist?"* after you vacate). Say *"start the APU"*, *"lined up"* or *"flows off"* any time.

Like a real F/O it **confirms the runway** with you (*"Runway two seven left, confirm?"*), warns you if you line up on the wrong one, and **checks for traffic** on final and on the taxiways. The traffic it sees comes from X-Plane's TCAS, so it includes IVAO, VATSIM and BeyondATC traffic whenever their client shows it in the sim.

It **monitors like a real Pilot Monitoring**: *"Speed"*, *"Sink rate"*, *"Bank angle"*, *"Localizer"*, *"Glideslope"*, *"One thousand, stabilized"*. It sets STD and QNH at the transition altitude and level, handles a rejected takeoff (*"stop"*), and takes or gives the controls (*"your controls"* / *"my controls"*).

**You are the captain.** The F/O asks before he acts (*"After landing items?"*, never while you are still on the runway), waits for you to call the checklists, and speaks up when something is wrong: *"Captain, flaps not set"*, *"Captain, gear not down"*. In an **emergency** he calls the failure and offers the checklist (*"Engine fire, engine one." "Engine fire checklist?"*), reads the ECAM actions on the ToLiss A320, sets 7700 on *"mayday"* and finds the *"nearest airport"*. Always follow your aircraft's own QRH and ECAM.

Say *"go around"* and it sets the go-around flaps, calls *"Positive climb"* and re-arms its flows. It also tunes the radios (*"com one one two one decimal five"*, *"squawk four two one seven"*, *"q n h one zero one three"*), gives the departure and approach **briefings**, starts **BetterPushback** (*"push back"*) and makes cabin announcements.

On the ground it works with you like a real Pilot Monitoring: it **watches the engine start** (*"Start valve open"*, *"N2 rising"* ... *"Engine two stabilized"*, or *"Captain, hung start"*), calls each stop of the **flight control check** (*"Full up"*, *"Full left rudder"* ... *"Flight controls checked"*), **reads the pitch trim** and compares it with yours, **checks the takeoff speeds** against the FMS (*"V1 one four two, rotate one four five, V2 one four nine, flex sixty. Checked"*) and starts the chrono on the takeoff roll.

It also reads the **checklists** with you (*"before start checklist"*): it reads each item, you answer, he confirms *"Check"* and checks the aircraft. If the parking brake or the beacon isn't set, he says so and sets it himself.

Everything runs offline, with no subscription. The F/O speaks with a natural neural voice; four are included (American or British, male or female).

![Crew tab](images/crew-1.10.png)

## The window

The **Crew** tab shows the flight profile with your aircraft on it (gate, taxi, takeoff, climb, cruise, descent, approach, landing), the key numbers (groundspeed, QNH, V1/VR/V2, trim; altitude and vertical speed in the air), **what the F/O is doing now** (the checklist item he is reading, the check he is waiting for), the ground checks with a tick when done, and the conversation. Type a command or use **Hold to talk**.

The **Checklists** tab shows your progress through all the normal checklists and the one being read. The header has **pop out** (for a second screen), **minimize** and **close**. Minimized, it becomes a small strip with the flight profile, the F/O's state and the elapsed time:

![Minimized](images/mini-1.10.png)

![Checklists tab](images/checklists-1.10.png)

## Download

**[Latest release →](../../releases/latest)**: download `XPCopilot-<version>-win64.zip` (about 300 MB: the voices and voice recognition are included).

## Install (Windows)

1. Unzip and copy the `XPCopilot` folder to `X-Plane 12/Resources/plugins/`.
2. Voice recognition is built in, with no extra download.
3. Start X-Plane and open **Plugins > XPCopilot > Settings**. Click **Set key** and press your push-to-talk key, or **Set button** and press a joystick button.
4. On the **Voice** page, pick one of the four voices, then the speed and volume, a *Headset / interphone* or *Clean* sound, and where it plays. Click **Test voice** to hear it.
5. On the **Microphone** page, click **Test mic** and say a command to check it hears you. The **Flows & callouts** page turns the F/O's flows, checklist offers and runway and traffic calls on or off.

### Updates with SkunkCrafts Updater

From version 1.6.0, [SkunkCrafts Updater](https://forums.x-plane.org/index.php?/forums/topic/292710-skunkcrafts-updater-standalone-client/) finds XPCopilot by itself (the folder has a `skunkcrafts_updater.cfg`). Install the zip once, and the updater brings each new version. It downloads only the files that changed. It never touches your `config.json`, `settings.json` or `crash.txt`.

Open the window from **Plugins > XPCopilot**. You can also type commands there. Settings are saved automatically.

![Settings tab](images/settings-1.10.png)

## Supported aircraft

- ToLiss A319 / A320 / A321 / A330 / A340
- Zibo 737-800 and LevelUp 737 NG
- FlightFactor 777
- Rotate MD-11 / MD-11F
- Boeing 747-8
- Diamond DA62
- Default X-Plane airliners (generic profile)

If something doesn't work on one of these, please report it (see below).

## Reporting problems

Open an issue and attach the `[XPCopilot]` lines from `X-Plane 12/Log.txt`.
If X-Plane crashes, also attach `X-Plane 12/Resources/plugins/XPCopilot/crash.txt` if it exists: it says where the crash happened.


## License

[MIT](LICENSE). Third-party components: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
