# XPCopilot: a virtual First Officer for X-Plane 12

XPCopilot is a voice-controlled First Officer plugin for X-Plane 12.
Hold push-to-talk and give commands: *"gear up"*, *"flaps one"*, *"heading two seven zero"*, *"autopilot one on"*.
The F/O checks limits, carries out the action, verifies it, and reads it back. It also makes the standard callouts by itself (100 knots, V1, Rotate, Positive climb, 1000 to go, Spoilers, Reverse green, 70 knots).
A 3D First Officer sits in the right seat and reaches for the controls.

Everything runs offline, with no subscription.

## Download

**[Latest release →](../../releases/latest)**: download `XPCopilot-<version>-win64.zip`.

## Install (Windows)

1. Unzip and copy the `XPCopilot` folder to `X-Plane 12/Resources/plugins/`.
2. **Speech model:** download `vosk-model-small-en-us-0.15.zip` from https://alphacephei.com/vosk/models and unzip it into `XPCopilot/models/`.
3. Start X-Plane and bind a joystick button to **`XPCopilot/push_to_talk`**.
4. Optional: install a more natural voice with Piper. See `XPCopilot/piper/README.txt`.

Open the window from **Plugins > XPCopilot**. You can also type commands there.

## Supported aircraft

- ToLiss A319 / A320 / A321 / A330 / A340
- Default X-Plane airliners (generic profile)
- FlightFactor and Zibo 737: planned

## Reporting problems

Open an issue and attach the `[XPCopilot]` lines from `X-Plane 12/Log.txt`.

## License

[MIT](LICENSE). Third-party components: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
