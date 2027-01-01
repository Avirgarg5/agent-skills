---
name: voiceover-engines
description: Registry of 100% free, open-source voiceover (TTS) engines and neural voices for Instagram Reels & YouTube Shorts across Hindi, Punjabi, English, Indian regional, and global languages.
---

# Voiceover Engines Registry (`~/.voiceover-venv`)

Virtualenv: `/home/antigravity/.voiceover-venv/bin/python`

## 1. rany2/edge-tts (`edge-tts`)
- Repo: https://github.com/rany2/edge-tts
- Install: `pip install -U edge-tts`
- Features: 70+ languages, neural voices, SRT subtitle export (`--write-subtitles`).
- Configured default voices:
  - **Hindi (main):** `hi-IN-MadhurNeural` (male), `hi-IN-SwaraNeural` (female)
  - **English (India & US/UK Reels):** `en-IN-PrabhatNeural`, `en-IN-NeerjaNeural`, `en-US-AndrewMultilingualNeural`, `en-US-AvaMultilingualNeural`, `en-US-BrianMultilingualNeural`, `en-US-EmmaMultilingualNeural`
  - **Other Indian & global locales (`--list-voices`):** Gujarati (`gu-IN`), Marathi (`mr-IN`), Bengali (`bn-IN`), Tamil (`ta-IN`), Telugu (`te-IN`), Kannada (`kn-IN`), Malayalam (`ml-IN`), Nepali (`ne-NP`), plus global locales.

## 2. AI4Bharat/IndicF5 (`IndicF5`)
- Repo: https://github.com/AI4Bharat/IndicF5
- Install: `pip install git+https://github.com/ai4bharat/IndicF5.git`
- Languages (11 Indian languages):
  - **Primary:** Punjabi (`pa`), Hindi (`hi`)
  - **Additional:** Assamese, Bengali, Gujarati, Kannada, Malayalam, Marathi, Odia, Tamil, Telugu.

## 3. AI4Bharat/Indic-TTS & huggingface/parler-tts (`parler-tts` / `ai4bharat/indic-parler-tts`)
- Repos: https://github.com/AI4Bharat/Indic-TTS, https://github.com/huggingface/parler-tts
- Install: `pip install git+https://github.com/huggingface/parler-tts.git`
- Languages (emotion/tone-prompted voiceover):
  - 21 official languages: Hindi, English, Assamese, Bengali, Bodo, Dogri, Gujarati, Kannada, Konkani, Maithili, Malayalam, Manipuri, Marathi, Nepali, Odia, Sanskrit, Santali, Sindhi, Tamil, Telugu, Urdu
  - Plus: Punjabi, Kashmiri, Chhattisgarhi.

## 4. hexgrad/kokoro (`kokoro>=0.9.4`, `soundfile`, `espeak-ng`)
- Repo: https://github.com/hexgrad/kokoro
- Install: `pip install -U kokoro>=0.9.4 soundfile` (with system `espeak-ng`)
- Languages: English & Hindi (`lang_code='h'`) fast short-form narration.

## 5. OHF-Voice/piper1-gpl (`piper-tts` + `rhasspy/piper-voices`)
- Repo: https://github.com/OHF-Voice/piper1-gpl
- Offline Hindi ONNX models:
  - `hi/hi_IN/rohan/medium`
  - `hi/hi_IN/pratham/medium`
  - `hi/hi_IN/priyamvada/medium`
- Plus multilingual packs from `rhasspy/piper-voices`.

## 6. pndurette/gTTS (`gTTS`)
- Repo: https://github.com/pndurette/gTTS
- Install: `pip install -U gTTS`
- Role: Instant zero-config fallback.
- Languages: Punjabi (`lang='pa'`), Hindi (`lang='hi'`), English (`lang='en'`), and all other supported languages.
