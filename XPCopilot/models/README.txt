Speech recognition model
========================

The plugin ships with the Vosk English model (vosk-model-small-en-us-0.15,
Apache 2.0, Alpha Cephei Inc.) in this folder, so voice commands work out of
the box.

Other models: any Vosk model works; put it in this folder and set "vosk_model"
in config.json. Keep to the "small" or "lgraph" models - they support the
command grammar that makes recognition far more reliable. Large models ignore
the grammar (free dictation).

Bigger model: "XPCopilot-<version>-voice-model-large.zip" on the release page holds
vosk-model-en-us-0.22-lgraph (Apache 2.0, Alpha Cephei Inc.). Unzip it into this folder,
then pick it in Settings > Microphone > Model. It is slower and not always better: on the
recorded test voices the small model understood more. Run Settings > Microphone > Train
my voice with each and keep the one that understands you best.
