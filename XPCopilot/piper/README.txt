Piper neural voices
===================

The Windows download already contains Piper and four voices; pick one in
XPCopilot > Settings > Voice:

  American male (Joe)              en_US-joe-medium                    CC0
  American female (Kristin)        en_US-kristin-medium                public domain
  British male (Northern English)  en_GB-northern_english_male-medium  CC BY-SA 4.0
  British female (Cori)            en_GB-cori-medium                   CC BY 4.0

Layout:
  piper/piper.exe (+ its DLLs and espeak-ng-data)   the Piper program
  piper/voices/<id>.onnx + <id>.onnx.json           one voice each
  piper/voices/voices.json                          names shown in Settings

More voices: download both the .onnx and the .onnx.json file of any Piper
voice from https://huggingface.co/rhasspy/piper-voices and put them in
piper/voices/. They show up in Settings by file name after an X-Plane restart.
Note: this Piper version (2023.11.14-2) needs single-character phonemes; for
voices published since 2025, delete the five two-letter entries ("aɪ", "aʊ",
"ɔɪ", "eɪ", "oʊ") from "phoneme_id_map" in the .onnx.json file.

Mac / Linux: download Piper for your system from
https://github.com/rhasspy/piper/releases and unzip it into this folder so that
piper/piper exists, then add voices as above.

Without Piper the copilot uses the Windows voice (SAPI), macOS "say" or Linux
espeak-ng. Log.txt shows "voice backend: piper: ..." when Piper is used.
