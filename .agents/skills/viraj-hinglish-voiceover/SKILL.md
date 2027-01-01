---
name: viraj-hinglish-voiceover
description: Renders a Hinglish reel voiceover in the ElevenLabs voice "Viraj - Energetic, Clear Narrator" (voice_id FmBhnvP58BK0vz65OOj7) using the creator's own settings, with free fallbacks (edge-tts hi-IN-MadhurNeural and en-IN-PrabhatNeural, or Gemini TTS) when there is no API key or no credits. Carries the measured script rules from the reel that uses this voice, a complete car-joke example with its render command, and a QC checklist. Use when an agent has to actually produce a 10 second Hinglish voiceover in Viraj's voice, not describe one.
---

# Viraj Hinglish voiceover

The voice is ElevenLabs **Viraj - Energetic, Clear Narrator**, Hindi, standard accent, narration. The same voice the AI-reels creator uses in his own reels. This skill is the execution half: it renders the audio.

Companion skill: `ai-voice-emotion-tags` holds the tag grammar, the prompt that adds tags to a script, and the full measured breakdown of the creator's reel. Read it when the job is writing the script. This file covers picking the exact voice, calling the API, the fallbacks, and checking the result.

## 1. Which Viraj

ElevenLabs has about 26 voices named Viraj. These are the ones that matter:

| VOICE | ID | LANGUAGE | USE IT WHEN |
| --- | --- | --- | --- |
| Viraj - Energetic, Clear Narrator | `FmBhnvP58BK0vz65OOj7` | Hindi, standard | **Default. This is the reel's voice.** Already in the user's workspace. |
| Viraj - Energetic and Confident | `bajNon13EdhNMndG3z05` | English, Indian accent | If the script is more English than Hindi. |
| Viraj - Confident and Natural | `fPIfC3elMLbN9tNwMXkw` | English, Indian accent | Calmer read, less punch. |
| Viraj - Viral Ad & Content | `pHG3exaXQt8bmTWbaVOs` | Hindi | Ad-style, harder sell, less like the reel. |

Why this one: the reel's player shows only "Viraj - v4", so the variant is not on screen. `FmBhnvP58BK0vz65OOj7` is the Hindi narrator Viraj (675K uses, top hit for the bare name) and it is the one already sitting in this user's ElevenLabs workspace.

Measured pitch, same method on both files (median f0 of voiced frames): reel 159 Hz, this voice rendered here 188 Hz. About three semitones higher. So it is the same family of voice but not sample-identical to the finished reel, which is expected: the reel is a cut with music, slowed punchline and loudness work. If someone insists on the exact reel timbre, test `bajNon13EdhNMndG3z05` first, then the ids above, and keep whichever lands closest on the same line.

## 2. The API call

Key comes from the environment, never from a file, never from this skill:

```
export ELEVENLABS_API_KEY=...   # set once, in the shell or the agent's env
```

Check the key before spending a request, and pick the model from the live list rather than trusting a hard-coded one (v4 is what the reel used; ids change):

```bash
curl -s -H "xi-api-key: $ELEVENLABS_API_KEY" https://api.elevenlabs.io/v1/models \
  | python3 -c "import json,sys; [print(m['model_id']) for m in json.load(sys.stdin)]"
```

Synthesise:

```bash
VOICE_ID=FmBhnvP58BK0vz65OOj7
MODEL=eleven_v3          # or the newest v3/v4 id the list returned

curl -s -X POST "https://api.elevenlabs.io/v1/text-to-speech/$VOICE_ID?output_format=mp3_44100_128" \
  -H "xi-api-key: $ELEVENLABS_API_KEY" \
  -H "Content-Type: application/json" \
  -d @- -o out.mp3 <<'JSON'
{
  "text": "[excited] Gaadi ka bonnet khola, engine ekdum saaf tha.\n[whispers] Par ek problem thi.\n[laughs] Clean karne wala mechanic abhi tak paida nahi hua.",
  "model_id": "eleven_v3",
  "voice_settings": {
    "stability": 0.06,
    "similarity_boost": 0.5,
    "style": 0,
    "use_speaker_boost": true,
    "speed": 1.0
  }
}
JSON
```

Python, same thing:

```python
import json, os, urllib.request
body = json.dumps({
    "text": script,
    "model_id": "eleven_v3",
    "voice_settings": {"stability": 0.06, "similarity_boost": 0.5, "style": 0,
                       "use_speaker_boost": True, "speed": 1.0},
}).encode()
req = urllib.request.Request(
    "https://api.elevenlabs.io/v1/text-to-speech/FmBhnvP58BK0vz65OOj7?output_format=mp3_44100_128",
    data=body, headers={"xi-api-key": os.environ["ELEVENLABS_API_KEY"],
                        "Content-Type": "application/json"})
open("out.mp3", "wb").write(urllib.request.urlopen(req).read())
```

The response is the audio itself. A non-200 returns JSON with `detail`; read it before retrying. 401 is a bad key, 402 is out of credits (go to section 5), 422 usually means a bad `voice_settings` field for that model.

Settings, and why:

| SETTING | VALUE | WHY |
| --- | --- | --- |
| stability | 0.06 | Low = expressive. The reel's whole point is a voice that acts. |
| similarity_boost | 0.5 | Close to the voice without going stiff. |
| style | 0 | The tags already do the styling. Style on top overacts. |
| use_speaker_boost | true | Keeps the voice forward over music and engine noise. |
| speed | 1.0 | Pace comes from the writing, not the slider. |

Tags only work on the v3 and newer models. On `eleven_multilingual_v2` the bracketed words get read out loud.

## 3. The script rules, as measured

These come from the creator's own reel (instagram.com/reel/DfNdev8tDeA, 62 s, 1 Nov 2026), measured off its audio, plus one render of this voice done for calibration.

- **Hinglish, Roman script.** English nouns stay English: AI, voice, reel, edit, prompt, engine, mechanic, model. Every verb and connective stays Hindi: kholo, bolo, dekho, kar lo, tha, thi.
- **Three to eight words per sentence.** One idea per sentence. No "because" or "so" joining two ideas.
- **Hook in five seconds: claim, question, punchline.** "Sab log AI reels bana rahe hain." / "par voice?" / "Ekdum robotic." Then one line promising proof. No hello, no setup.
- **The punchline gets its own line and it is the slowest line.** Put a full stop or "..." before it. Setup runs at 3.2-3.7 words a second; the punchline drops to about 1.5 and gets silence on both sides.
- **One tag per line, from `[excited]`, `[whispers]`, `[laughs]`.** Those three are the only ones the creator types. Never two tags together.
- **Short questions are the transitions.** "par voice?", "Dekha?", "ready?" Each one closes a block and opens the next, and the voice lifts on it for free.
- **Land the ending and stop.** Ask for the thing, then silence. No "toh chalo milte hain".

Length calibration for a 10 second clip: 16 to 20 words of script. Measured on this voice, 21 words with two line breaks ran 11.0 s, because each line break buys roughly a third of a second of silence. For a hard 10 s, write 16 to 18 words or set `speed` to 1.05.

## 4. Working example: a 10 second car joke

Script, exactly as it goes in the `text` field:

```
[excited] Gaadi ka bonnet khola, engine ekdum saaf tha.
[whispers] Par ek problem thi.
[laughs] Clean karne wala mechanic abhi tak paida nahi hua.
```

Render it:

```bash
cat > /tmp/car.json <<'JSON'
{"text":"[excited] Gaadi ka bonnet khola, engine ekdum saaf tha.\n[whispers] Par ek problem thi.\n[laughs] Clean karne wala mechanic abhi tak paida nahi hua.","model_id":"eleven_v3","voice_settings":{"stability":0.06,"similarity_boost":0.5,"style":0,"use_speaker_boost":true,"speed":1.0}}
JSON
curl -s -X POST "https://api.elevenlabs.io/v1/text-to-speech/FmBhnvP58BK0vz65OOj7?output_format=mp3_44100_128" \
  -H "xi-api-key: $ELEVENLABS_API_KEY" -H "Content-Type: application/json" \
  --data-binary @/tmp/car.json -o car_joke.mp3
ffprobe -v error -show_entries format=duration -of csv=p=0 car_joke.mp3
```

Measured on the real render of this exact script (ElevenLabs web app, same voice): 10.98 s total, the three lines coming in at 1.30 s, 1.54 s and 2.68 s of speech with 0.3-1.3 s of silence between them. It reads the Hinglish correctly, including "bonnet", "engine" and "mechanic", and never speaks a tag out loud.

If it runs long for a 10 s clip, cut the middle line ("Par ek problem thi.") or raise speed to 1.05. Do not cut the punchline.

## 5. Free fallbacks

Use these when there is no key, the plan is out of credits, or the API answers 402.

**Microsoft neural voices through edge-tts.** Free, no login, no character limit, and the closest free match to Viraj's register.

```bash
pip install --quiet edge-tts

# Hindi male, the closest free stand-in for Viraj
edge-tts --voice hi-IN-MadhurNeural --rate=+8% \
  --text "Gaadi ka bonnet khola, engine ekdum saaf tha. Par ek problem thi. Clean karne wala mechanic abhi tak paida nahi hua." \
  --write-media car_hindi.mp3

# Indian English male
edge-tts --voice en-IN-PrabhatNeural --rate=+8% \
  --text "..." --write-media car_english.mp3
```

edge-tts reads no tags. Get the pace contrast with punctuation instead: a full stop or "..." before the punchline, and `--rate=+8%` for the setup, then a second run at `--rate=-15%` for the punchline line alone, and join the parts with ffmpeg.

**Gemini TTS.** Free in AI Studio, handles Hindi and Hinglish, good for longer scripts. Ask for a Hindi male voice and put the delivery direction in the prompt, not in the text. Inside Instinct this is `tools speak`; outside it is the Gemini API `generateContent` with the TTS model and `responseModalities: ["AUDIO"]`.

Neither fallback is Viraj. If the job is "the reel's voice", say so plainly rather than shipping a substitute silently.

## 6. QC checklist

Run this on the rendered file before it goes on a clip.

- **Duration.** `ffprobe -v error -show_entries format=duration -of csv=p=0 out.mp3` comes in under the clip length. 10 s clip means under 10 s of audio.
- **The punchline is slower than the setup.** Listen to the last line. If it is not the slowest line, add "..." or a line break before it and render again.
- **No tag was spoken.** If you hear "excited" or "laughs" as words, the model is too old for tags. Switch to v3 or newer.
- **Every Hinglish word is pronounced right.** Words that fail: respell them phonetically and render only that line again. Common fixes: "v4" -> "vee four", "₹48,000" -> "adtalis hazaar".
- **No clipping and no long dead air at the head.** Trim the first 50 ms if it starts with a click.
- **The joke lands without the video.** Play the audio alone. If it is not funny alone, the words are wrong, not the voice.

## 7. Provenance

- Voice id read from the user's own ElevenLabs workspace (Voices page, voice thumbnail path `/voice/FmBhnvP58BK0vz65OOj7/`), 1 Jan 2027.
- Reel measured at instagram.com/reel/DfNdev8tDeA: 61.8 s, 159 Hz median f0, 29-30 speech blocks, setup 3.2-3.7 w/s, punchline ~1.5 w/s.
- Render test: the example script above, same voice, 10.98 s, transcript came back clean in Hindi.
- Settings (0.06 / 0.5 / 0 / speaker boost / speed 1.0) are the creator's, as published in his guide and repeated in `ai-voice-emotion-tags`.
