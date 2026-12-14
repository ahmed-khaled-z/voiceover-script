---
name: voiceover-script
description: Write a ready-to-record Egyptian Arabic voiceover script (voice description + tagged lines + visual notes) for a TTS tool, from an idea, in the video style the user picks (hero-ad or kinetic). Use when the user asks for a script, voiceover, promo/ad, or explainer video script (اسكربت، إعلان، فويس أوفر).
---

# Voiceover script

Turn the user's idea into a script they paste straight into a TTS tool (Google Gemini Flash TTS: a voice description plus an inline style tag per line), then bring the audio back for a motion-graphics video.

## 1. Fill the brief

Pull these from the idea; take the default for anything missing and list every assumption in one short line at the end:

| Field | Default |
|---|---|
| Type | **promo** (ad that sells) — or **explainer** if the idea is "how X works" / teaching |
| Video style | **hero-ad** (illustrated scenes) — or **kinetic** (big headline words + real photo cut-outs) when the user names it or asks for a short punchy/typography ad. Styles are listed in `motion-graphics-video`'s `SKILL.md` |
| Product | Tota Tota — read [`tota-tota.md`](tota-tota.md) for facts, URL, and claims |
| Audience | Egyptian parents of kids 3–10, mostly moms, scrolling Instagram/TikTok/Facebook |
| Length | 30–45 s (`kinetic`: 15–25 s) |
| CTA | order from the site, domain spoken |
| Offer | none — never invent a discount or price |

**Word budget:** ~2 spoken words per second (a 95-word script ran 47 s). Size the script to the length before writing.

## 2. Write it

Voice: casual Masri, warm, a real parent talking to a friend. Never Modern Standard Arabic and never an announcer reading. Short sentences, one breath or one idea per line, no tongue-twisters.

**Promo** arc: hook (first 3 s, emotional question or scroll-stopping moment) → the idea → how it works in ≤3 steps → emotional payoff (the child's reaction, a keepsake) → short CTA with the domain.
**Kinetic** (style) arc, 15–25 s: hook line that works as a headline on its own → the photo-becomes-hero moment → the real book → one payoff exclamation → CTA with the domain. Every line carries one short phrase (2–5 words) that will be on screen; write that phrase so it reads well without the rest of the line. 5–7 lines, ~2–3 s each.
**Explainer** arc: hook (the problem or question) → the answer in plain steps, one step per line → why it matters → soft CTA.

TTS-proofing:
- English words, numbers and the domain written as they are spoken, in Arabic letters (`توتا توتا دوت كوم`, `واحد`، `اتنين`، `تلاتة`).
- Tashkeel only on words the TTS could misread (`الحَدّوتة`، `بيِغامر`).
- Pause tags (`[pause 0.5s]`) where a beat should land: before the reveal, before the payoff.
- Style tags change across the script (curious → excited whisper → warm and tender → playful → confident and upbeat on the CTA). Never the same tag on more than two lines in a row.

## 3. Output

[`examples/tota-tota-promo.md`](examples/tota-tota-promo.md) is a recorded, approved `hero-ad` script: match its register, line length and tag variety. For `kinetic`, also follow [`examples/tota-tota-kinetic.md`](examples/tota-tota-kinetic.md) for line length and the headline notes.

Exactly three sections, each in its own fenced block so it copies clean:

**A) VOICE DESCRIPTION**: one English paragraph pasteable as-is: gender, age, accent (Cairene Egyptian Arabic), warmth, energy, pace, and how the energy moves from start to end.

**B) SCRIPT**: numbered lines, each `[style tag] سطر بالمصري`. Tags in English, text in Arabic. Nothing else in this block: no visual notes, no headings, since the whole block goes into the TTS.

**C) VISUAL NOTES**: same numbering, one line per script line: what is on screen at that moment, naming real assets where they exist (book covers, logo, site images from `tota-tota.md`) and flagging the exact word a key visual should land on. First line of the block: `Style: hero-ad` or `Style: kinetic`, so the video step knows which kit to use.
- **hero-ad:** no captions or subtitles: on-screen text is limited to the CTA, the domain, and step numbers.
- **kinetic:** each note starts with the headline in guillemets and the word to accent, then the cut-outs and doodles: `«بطل الحكاية.» accent بطل; two kids cut out from below on "الحكاية"; star + heart`. Headlines are the key phrase of the line, never the whole line. Example: [`examples/tota-tota-kinetic.md`](examples/tota-tota-kinetic.md).

Done when: the word count fits the length budget, every line has a tag and a visual note, the style line is present (and for `kinetic`, every note has a headline of 5 words or fewer), and the assumptions line is present.

## 4. Record it

After the three blocks, tell the user where to generate the voice (in Arabic, short). Default to Gemini; mention the others only as alternatives.

| Tool | Cost | How the blocks go in |
|---|---|---|
| **Google AI Studio** (Gemini TTS), `https://aistudio.google.com/generate-speech`. Tested default | Free with a Google account | Single-speaker mode. **A** in *Style instructions*, **B** in the text box (tags stay inline). Pick a voice (male: Charon, Puck, Fenrir; female: Kore, Aoede, Leda), Run, download the `.wav` |
| **ElevenLabs**, `https://elevenlabs.io` | Free tier with monthly credits, paid plans | Eleven v3 model reads `[excited]`-style tags inline: paste **B**. No style field: pick a voice from the library that matches **A** |
| **OpenAI TTS** playground, `https://www.openai.fm` | Free demo; API is paid | **A** in *Vibe / instructions*, **B** in the text with the `[tags]` removed (it reads them aloud) |

Tips to give with it: generate the whole script in one take so the voice stays the same; if one line sounds wrong, regenerate the full take rather than stitching; keep the file as `.wav`.

Then offer: "ابعتلي الصوت لما يجهز وأعمل عليه الموشن جرافيك." The audio goes to the `motion-graphics-video` skill.
