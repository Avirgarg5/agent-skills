---
name: ai-voice-emotion-tags
description: Adds emotion, reaction and pause tags to a voiceover script so an ElevenLabs voice sounds like a real creator instead of a narrator, and gives the ElevenLabs settings, the tag cheat sheet, the respelling fix and the measured delivery pattern of the creator's own reel. Use when making a Reel or Short voiceover, when a generated voice sounds robotic, flat or overacted, or when a script needs [excited], [chuckles], [whispers] style direction before text to speech.
---

# AI voice that doesn't sound robotic

The exact system behind the voice in the reels: one copy-paste AI prompt that adds emotions to any Hinglish script, the tags that work, the ElevenLabs settings and the pronunciation fix.

Source: @theharshchouksey free guide, "AI reels part 2", v1, Nov 2026, plus his own reel of 1 Nov 2026 that demos the guide.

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

## What the creator's voice actually does

Measured from his own reel (instagram.com/reel/DfNdev8tDeA, 1 Nov 2026, 62 seconds, 632 likes, 1,550 comments). The reel is the demo of this guide, so it is the real pattern, not theory. The on-screen script in it is the same tagged example as the before-and-after table above.

### The setup on screen

- Voice: ElevenLabs **Viraj**, on **v4**, on the **free plan**. The player on screen reads "Viraj - v4".
- The tags he types on screen are only three: `[excited]`, `[whispers]`, `[laughs]`.
- His own tagged example, as shown: `[excited] Sab log AI reels bana rahe hain... [whispers] par voice? [laughs] Dekha?`
- Nothing else on the voice. No stability tweaking on screen, no extra direction. The tags carry it.

### The shape of the 62 seconds

| TIME | WHAT IT IS |
| --- | --- |
| 0:00-0:04 | The problem, said flat, then the punchline |
| 0:05-0:18 | Proof: he says the reel was made by no editor, plays the robotic line, then the same line done right |
| 0:19-0:48 | Three steps, each opened with "Step one / two / three" |
| 0:54-1:01 | The ask: comment a keyword, follow, DM promised |
| 1:01-1:02 | Silence. No outro, no sign-off |

### Pace: fast through setup, slow on the punchline

Words per second, measured off the audio:

| LINE | TIME | RATE |
| --- | --- | --- |
| "Sab log AI reels bana rahe hain." | 0:00-0:01.9 | ~3.7 w/s |
| "par voice?" (after a 0.3 s gap) | 0:02.2-0:03.1 | 2.2 w/s |
| "Ekdum robotic." | 0:03.1-0:04.4 | **~1.5 w/s, the slowest line in the reel** |
| [pause 0.42 s, the longest mid-reel pause] | 0:04.4-0:04.8 | |
| "Yeh awaaz bhi AI hai." | 0:04.8-0:06.7 | 2.6 w/s |
| "Farq sun lo. Normal AI voice aisi lagti hai." | 0:07.0-0:09.9 | 3.4 w/s |
| "Ek Hindi voice choose karo aur model mein v4 lo, aur haan, free plan pe bhi ye ho jata hai." | 0:21.1-0:27.7 | 3.2 w/s |
| "Spelling waise likh de jaise bolna hai, aur mere setup mein ye sab AI khud karta hai." | 0:48.7-0:53.9 | **~3.7 w/s, the fastest sustained run** |

The rule this gives you: **slow the words that are the joke, speed the words that are instructions.** Every how-to line runs at 3.2-3.7 w/s and never pauses inside itself. The punchline drops to half that and gets silence on both sides.

### The hook: claim, question, punchline, then prove

1. "Sab log AI reels bana rahe hain." A flat statement everyone agrees with.
2. "par voice?" One second, two words, the voice drops.
3. "Ekdum robotic." Said slowly, and it is the only line in the reel that is slowed down.
4. 0.42 seconds of nothing.
5. "Yeh awaaz bhi AI hai. Farq sun lo." The twist: the voice you are listening to has the same problem.

Under five seconds, and he has not explained anything yet. That is the hook: problem, punchline, then a promise to prove it, and the proof is the next 13 seconds.

### The A/B is the whole argument

At 0:07 he says the flat line as the "normal AI voice". At 0:13 he says "Same line, sahi tareeke se" and then repeats it word for word, only the delivery changed. On screen a sticker reads "same line!".

He never describes what is different. He plays it twice. If a reel has to teach delivery, make it do this: say the bad version, name it, say the good version, and let the two sit next to each other.

### Questions are the turn signal

Six questions in 62 seconds, each 1-3 words, each closing one block and opening the next:

"par voice?" (0:02) - "Aur yeh?" (0:12) - "Dekha?" (0:38) - "voice ready?" (0:45) - "Koi word galat bole?" (0:46) - "prompt chahiye?" (0:56)

A short question is the cheapest transition there is, and the voice lifts on it for free. Use one wherever the script would otherwise say "ab" or "next".

### The laugh is a beat with room around it

At 0:36 he says "Excited." At 0:37 "whisper." At 0:38 "Dekha?" and then about two seconds of actual laughing, followed by "Sach mein hansa." He comments on his own laugh so the viewer knows it was the model and not him.

Two things to copy: give `[laughs]` two clear seconds and do not talk over it, and land it after a question, so the laugh answers the question. "Dekha?" then laughing is stronger than laughing then explaining.

### Hinglish: nouns stay English, grammar stays Hindi

English, never translated: AI, reels, voice, robotic, editor, same line, step one / two / three, ElevenLabs, Hindi voice, model, v4, free plan, script, brackets, excited, whisper, laughs, paste, ready, spelling, setup, prompt, comment, follow, DM.

Hindi, always: every verb and connective. "ElevenLabs kholo", "voice choose karo", "script do aur bolo", "likh dega", "galat bole", "follow kar lena", "dikhata hoon".

- Steps are counted in English: "Step one", not "pehla step".
- The model is spoken "v four", not spelled out letter by letter.
- He never swaps an English tech noun for a Hindi one, and never speaks a full English sentence either. The mix is the voice.
- "aur haan" is his one stock connector for tacking on a bonus point ("and yes, the free plan works too"). One per reel is enough.

### Sentences: one idea, three to eight words

30 speech blocks in 62 seconds, so a new beat every two seconds. No sentence joins two ideas with "because" or "so". The only long line is the deliberate bonus clause at 0:21, and even that is two short halves said fast.

### The ending

1. "Mera emotion wala prompt chahiye?" A question that names the thing they want.
2. "Comment karo VOICE aur follow kar lena." Keyword in capitals, and follow is bundled into the same breath as the comment, so it costs the viewer nothing extra.
3. "Main DM kar dunga." The reward, last.
4. Then he stops. 0.7 seconds of silence to the end. No "toh chalo milte hain", no waving off.

### Checklist before you generate

- Does the first line name a problem in under 2 seconds?
- Is the punchline the slowest line in the script?
- Is there a real pause after it, not a comma?
- Are the how-to lines running fast with no pause inside them?
- Does every block end on a short question?
- Is the laugh after a question, with 2 seconds of room?
- Are the English nouns still English and the verbs still Hindi?
- Does it end on the ask and then stop?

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
- Everything at the same speed? Pick the punchline and slow only that line, then speed up every instruction line.

## Fully automatic

In the author's setup an AI coding agent does all of this by itself: it writes the script, adds the tags, makes the voice through the ElevenLabs API and syncs every word to the animation.
