# SoundCorePad

A lightweight soundboard to play audio directly into your microphone in games or Discord using hotkeys. Features a built-in voice changer and an audio recorder.

---

### Important: Audio Setup
The application strictly requires a virtual audio cable to function.
1. Click the "Download Cable" button directly in the application (or install any VB-CABLE manually).
2. Configure the devices in the interface:
   * Microphone (Input): Your real microphone.
   * Cable (Discord): Select CABLE Input.
   * Headphones (You): Your real headphones/speakers.
3. In Discord or your game settings, select CABLE Output as your input device (microphone).

---

### How to Use

* Adding Sounds: Drag and drop audio files (MP3, WAV) into the window, or select your sounds folder using the button at the bottom.
* Setting Hotkeys: Click the "Hotkey" button next to a sound and press your desired key.
* Voice Changer: Click the "Microphone" button at the top to configure effects (pitch, echo, distortion, EQ) and save your profile. You can assign hotkeys to profiles.
* Recording Sounds: Press F5 (hotkey can be changed) to open the recorder. It captures audio from your PC or microphone (with DSP effects applied), allows trimming, and saves it directly to your folder.
* Volume Mixer: Click the "Volume Mixer" button to quickly route audio from any running game or browser directly into your microphone.

---

### Known Issues (v1.0)
This is the first release of the application, so bugs, audio glitches, or crashes may occur.
* If the audio stops or stutters, re-select your devices in the drop-down lists to restart the audio engine.
* The Windows Volume Mixer only lists applications that have played audio in the last few seconds.
