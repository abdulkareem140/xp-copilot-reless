# Third-party components

| Component | Version | License | Where |
|---|---|---|---|
| nlohmann/json | 3.11.3 | MIT (`third_party/LICENSE.nlohmann_json.txt`) | source + plugin |
| miniaudio | 0.11.21 | MIT-0 / public domain (end of `third_party/miniaudio.h`) | source + plugin |
| X-Plane SDK headers | 4.1.1 | BSD-style, Laminar Research / Sandy Barbour & Ben Supnik | build only |
| Vosk speech recognition (libvosk.dll and its MinGW runtime DLLs) | 0.3.45 | Apache 2.0, Alpha Cephei Inc. — https://github.com/alphacep/vosk-api | Windows package only |
| Vosk English model vosk-model-small-en-us-0.15 | 0.15 | Apache 2.0, Alpha Cephei Inc. — https://alphacephei.com/vosk/models | Windows package only |

| Piper text-to-speech (piper.exe, piper_phonemize.dll) | 2023.11.14-2 | MIT, Michael Hansen — https://github.com/rhasspy/piper | Windows package only |
| ONNX Runtime (onnxruntime.dll) | 1.14.1 | MIT, Microsoft — https://github.com/microsoft/onnxruntime | Windows package only |
| eSpeak NG (espeak-ng.dll, espeak-ng-data) | 1.52 | GPL-3.0-or-later — source: https://github.com/rhasspy/espeak-ng | Windows package only |
| libtashkeel model | — | MIT — https://github.com/mush42/libtashkeel | Windows package only |

Piper, ONNX Runtime and eSpeak NG are separate programs that XPCopilot starts
as a process (`piper/piper.exe`); they are not linked into the plugin. eSpeak NG
is free software under the GNU GPL version 3 or later; its complete source code
is available at the address above, and the GPL text is at
https://www.gnu.org/licenses/gpl-3.0.txt.

## Bundled voices (`piper/voices/`)

Each voice has its model card next to it (`<voice>.MODEL_CARD.txt`).

| Voice | Speaker / dataset | License |
|---|---|---|
| American male — `en_US-joe-medium` | Joe, https://github.com/OHF-Voice/voice-datasets | CC0 1.0 (public domain) |
| American female — `en_US-kristin-medium` | Kristin, LibriVox recordings | Public domain |
| British male — `en_GB-northern_english_male-medium` | OpenSLR 83, Google "Crowdsourced high-quality UK and Ireland English Dialect speech data set" | CC BY-SA 4.0 — https://creativecommons.org/licenses/by-sa/4.0/ |
| British female — `en_GB-cori-medium` | Cori, OpenSLR 109, NVIDIA "Hi-Fi Multi-Speaker English TTS Dataset" | CC BY 4.0 — https://creativecommons.org/licenses/by/4.0/ |

The voice models were trained by the Piper project (Michael Hansen and
contributors) and are distributed from https://huggingface.co/rhasspy/piper-voices.
The only change made to them: five unused two-letter entries were removed from
each `.onnx.json` so this Piper version can read it (`scripts/fix_piper_voice.py`).
