# Third-party components

| Component | Version | License | Where |
|---|---|---|---|
| nlohmann/json | 3.11.3 | MIT (`third_party/LICENSE.nlohmann_json.txt`) | source + plugin |
| miniaudio | 0.11.21 | MIT-0 / public domain (end of `third_party/miniaudio.h`) | source + plugin |
| X-Plane SDK headers | 4.1.1 | BSD-style, Laminar Research / Sandy Barbour & Ben Supnik | build only |
| Vosk speech recognition (libvosk.dll and its MinGW runtime DLLs) | 0.3.45 | Apache 2.0, Alpha Cephei Inc. — https://github.com/alphacep/vosk-api | Windows package only |
| Vosk English model vosk-model-small-en-us-0.15 | 0.15 | Apache 2.0, Alpha Cephei Inc. — https://alphacephei.com/vosk/models | Windows package only |
| MakeHuman base mesh, body targets, skeleton, weights and eye mesh (used to build `figure/fo_pilot.obj` and `fo_pilot.png`) | 1.x assets | CC0 1.0 (public domain), MakeHuman team / Data Collection AB — https://github.com/makehumancommunity/makehuman | plugin (3D figure) |

Piper voices (optional) are downloaded separately by the user and carry their own
licenses (see `piper/README.txt`).
