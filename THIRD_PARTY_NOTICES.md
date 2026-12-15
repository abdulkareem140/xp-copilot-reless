# Third-party components

| Component | Version | License | Where |
|---|---|---|---|
| nlohmann/json | 3.11.3 | MIT (`third_party/LICENSE.nlohmann_json.txt`) | source + plugin |
| miniaudio | 0.11.21 | MIT-0 / public domain (end of `third_party/miniaudio.h`) | source + plugin |
| X-Plane SDK headers | 4.1.1 | BSD-style, Laminar Research / Sandy Barbour & Ben Supnik | build only |
| Vosk speech recognition (libvosk.dll and its MinGW runtime DLLs) | 0.3.45 | Apache 2.0, Alpha Cephei Inc. — https://github.com/alphacep/vosk-api | Windows package only |

The Vosk speech model and Piper voices are downloaded separately by the user and
carry their own licenses (see `models/README.txt`, `piper/README.txt`).
