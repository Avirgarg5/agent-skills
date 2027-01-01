---
name: ai-voice-emotion-tags
description: Adds emotion, reaction and pause tags to a voiceover script so an ElevenLabs voice sounds like a real creator instead of a narrator, and gives the ElevenLabs settings, the tag cheat sheet and the respelling fix that go with it. Use when making a Reel or Short voiceover, when a generated voice sounds robotic, flat or overacted, or when a script needs [excited], [chuckles], [whispers] style direction before text to speech.
---

# AI voice that doesn't sound robotic

The exact system behind the voice in the reels: one copy-paste AI prompt that adds emotions to any Hinglish script, the tags that work, the ElevenLabs settings and the pronunciation fix.

Source: @theharshchouksey free guide, "AI reels part 2", v1, Nov 2026.

Three steps, two tools. You need an ElevenLabs account (the free plan is enough to start) and an AI assistant.

## The 3 steps

### 1. Pick a voice and the model

In ElevenLabs open Voice Library, search Hindi, preview a few and add the one you like. In Text to Speech choose the model Eleven v4. The newer models understand emotion tags. If v4 isn't on your plan, pick Eleven v3: the tags work the same way.

### 2. Let AI add the emotions

Paste your script into your AI with the prompt below. It writes the feelings in square brackets, right before the words they belong to.

COPY, PASTE IN YOUR AI:

```
You are a voice director for short Instagram reels. I will paste a Hinglish
voice-over script. Add ElevenLabs audio tags in square brackets so it sounds
like a real, expressive creator, not a narrator.

Rules:
- Put each tag right before the words it should colour.
- Open the first line with a reaction ([chuckles], [gasps] or [excited]) so
  the voice stops the scroll.
- Mix delivery tags ([excited], [curious], [whispers], [sarcastic],
  [warmly]), reactions ([laughs], [chuckles], [sighs]) and pauses ([short
  pause] or "...").
- Use 4 to 7 tags for every 40 seconds of script, and at most 2 laughs.
- Keep my words exactly as they are. Do not translate, do not add sentences.
- Keep sentences short. Use ? to lift the voice and ! to punch.
- Respell any word a voice might mispronounce the way it should sound, and
  tell me which ones you changed.
- End the call to action warm and friendly.
Return only the tagged script.

Script:
[paste your script here]
```

### 3. Paste and generate

Paste the tagged script into ElevenLabs and press Generate. Make 2 or 3 takes of the first line and keep the best one: the hook decides if people stay.

## Tag cheat sheet

Tags aren't a fixed list. You can combine them (`[excited, fast]`) or describe the moment (`[like he just saw something unbelievable]`).

| TYPE | TAGS | USE IT FOR |
| --- | --- | --- |
| Reactions | `[laughs]` `[chuckles]` `[gasps]` `[sighs]` `[exhales]` | Real sounds. One in the first 2 seconds stops the scroll. |
| Delivery | `[excited]` `[curious]` `[serious]` `[whispers]` `[sarcastic]` `[deadpan]` `[warmly]` | The mood of a line. Change it as the reel moves. |
| Pace | `[fast]` `[slowly]` `[short pause]` `...` `-` | A pause before a reveal or a number makes it land. |

zyada tags = acting lagta hai. Kam, par sahi jagah. (Too many tags reads as acting. Fewer, in the right place.)

### Before and after

| PLAIN SCRIPT | AFTER AI |
| --- | --- |
| Sab log AI reels bana rahe hain, par voice robotic hai. | Sab log AI reels bana rahe hain... par voice? Ekdum robotic. `[chuckles]` |
| Ye repo free hai. | `[gasps]` Bhai... ye repo free hai?! `[laughs]` |
| Ek free tool, 48,000 ka kaam. | `[serious]` Ek free tool. `[short pause]` ₹48,000 ka kaam. |
| Ye GitHub repo abhi koi nahi jaanta. | `[whispers]` Ye GitHub repo... abhi koi nahi jaanta. |
| Prompt chahiye toh comment karo. | `[warmly]` Prompt chahiye? Comment karo, main DM kar dunga. |

## Settings and fixes

### My settings

| SETTING | MINE | WHY |
| --- | --- | --- |
| Model | Eleven v4 | Understands the emotion tags (v3 works too). |
| Stability | Low (0.06) | Lower = more expressive and human. If a take goes wild, move it up toward the middle. |
| Similarity | ~0.5 | Stays close to the voice without sounding stiff. |

### A word sounds wrong? Respell it

The voice reads letters, so write the word the way it should sound. Ask your AI: "This word is mispronounced: ___. Respell it so the voice says it right."

| WRITTEN | RESPELLED |
| --- | --- |
| ad (sounds like "aid") | ऐड |
| v4 | vee four |
| ₹48,000 | adtalis hazaar |

### Quick fixes

- Sounds like a narrator? Add a reaction in the first line and cut long sentences in half.
- Too much acting? Remove tags until there are 4 to 7 per 40 seconds.
- Words run together? Add "..." or `[short pause]` where you would breathe.

## Fully automatic

In the author's setup an AI coding agent does all of this by itself: it writes the script, adds the tags, makes the voice through the ElevenLabs API and syncs every word to the animation.
