# 🤟 Sign Language to Speech

**A webcam-based fingerspelling prototype.** Show one hand to assemble A–Z letters into text, then press **Enter** to read it aloud. This project recognizes individual signs, not full sign-language sentences.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Webcam-5C3EE8?logo=opencv&logoColor=white)

## 🚀 Run locally

Use a computer with a webcam and audio output. Start with Python 3.11 for the pinned MediaPipe dependency.

```powershell
git clone https://github.com/aswathraj01/Sign-Language-to-Speech.git
cd Sign-Language-to-Speech
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirement.txt
.venv\Scripts\python.exe realtime_words_audio.py
```

On macOS or Linux, use `.venv/bin/python` in the last two commands. Run from the repository root so the script can find `model/sign_model.pkl`.

## 🎮 Webcam controls

| Action | Result |
| --- | --- |
| Hold a sign in view with one hand | Add the recognized letter to the text |
| Lower your hand briefly | Insert a space and apply spell correction |
| Show two hands | Pause recognition |
| Press **Enter** | Read the assembled text aloud |
| Press **Q** | Quit |

## 🔊 Speech options

**Offline by default:** `pyttsx3` uses your system's speech engine without sending text to a service. If webcam input works but you hear nothing, check your OS speech engine and audio output.

**Optional ElevenLabs voice:** Install `playsound` in the same environment and set `ELEVENLABS_API_KEY` in the environment you launch the script from. Never put the key in source or commit it. When enabled, the text you choose to speak is sent to ElevenLabs. If cloud audio is unavailable, the app falls back to offline speech.

## 🧪 Quick check

Run without the ElevenLabs variable. Confirm you can add a letter, press **Enter** to hear local speech, and press **Q** to close the webcam window.

## 🛠️ How it works

OpenCV reads the webcam. MediaPipe finds hand landmarks, and a scikit-learn model predicts a letter from them. A short prediction buffer smooths the output before text is assembled and read aloud.

Maintained by [Aswath Raj](https://github.com/aswathraj01).
