Speech recognition model
========================

The plugin ships with the Vosk English model (vosk-model-small-en-us-0.15,
Apache 2.0, Alpha Cephei Inc.) in this folder, so voice commands work out of
the box.

Other models: any Vosk model works; put it in this folder and set "vosk_model"
in config.json. Keep to the "small" or "lgraph" models - they support the
command grammar that makes recognition far more reliable. Large models ignore
the grammar (free dictation).
