# XPCopilot: a virtual First Officer for X-Plane 12

XPCopilot is a voice-controlled First Officer plugin for X-Plane 12.
Hold push-to-talk and give commands: *"gear up"*, *"flaps one"*, *"heading two seven zero"*, *"autopilot one on"*.
The F/O checks limits, carries out the action, verifies it, and reads it back. It also makes the standard callouts by itself (100 knots, V1, Rotate, Positive climb, 1000 to go, Spoilers, Reverse green, 70 knots).

It does the **F/O's own work**: after landing it disarms the spoilers, retracts the flaps, switches the lights and starts the APU, and it offers each checklist at the right moment (*"Before takeoff checklist?"* while you taxi, *"After landing checklist?"* after you vacate). Say *"start the APU"*, *"lined up"* or *"flows off"* any time.

It also reads the **checklists** with you (*"before start checklist"*): it reads each item, you answer, and it checks the aircraft. If the parking brake isn't set, it says *"Check parking brake"*.

Everything runs offline, with no subscription.

![Checklists tab](images/checklists.png)

## Download

**[Latest release →](../../releases/latest)**: download `XPCopilot-<version>-win64.zip`.

## Install (Windows)

1. Unzip and copy the `XPCopilot` folder to `X-Plane 12/Resources/plugins/`.
2. Voice recognition is built in, with no extra download.
3. Start X-Plane and open **Plugins > XPCopilot > Settings**. Click **Set key** and press your push-to-talk key, or **Set button** and press a joystick button.
4. In the same tab, choose the First Officer's voice, speed and volume, a *Headset / radio* or *Clean* sound, and where it plays (*Cockpit*, *Copilot radio* or *Windows sound*). If you hear nothing, click **Test voice** and try another output.

Open the window from **Plugins > XPCopilot**. You can also type commands there. Settings are saved automatically.

![Settings tab](images/settings.png)

## Supported aircraft

- ToLiss A319 / A320 / A321 / A330 / A340
- Default X-Plane airliners (generic profile)
- FlightFactor and Zibo 737: planned

## Reporting problems

Open an issue and attach the `[XPCopilot]` lines from `X-Plane 12/Log.txt`.

## License

[MIT](LICENSE). Third-party components: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
