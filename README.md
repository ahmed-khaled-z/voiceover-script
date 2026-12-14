# voiceover-script

A Claude Code skill (step 1 of the idea → video pipeline, with [`motion-graphics-video`](https://github.com/ahmed-khaled-z/motion-graphics-video) as step 2) that turns a one-line idea into a ready-to-record **Egyptian Arabic voiceover script** for an AI text-to-speech tool, plus the visual notes needed to build a motion-graphics video on top of the audio.

Built for **Tota Tota** (personalised children's storybooks, `tota-tota.com`), but the brief and structure work for any product; only [`tota-tota.md`](tota-tota.md) is brand-specific.

## What you get

Three blocks, each ready to copy:

| Block | Goes to | Contents |
|---|---|---|
| **A) Voice description** | TTS "voice / style" field | One English paragraph: gender, age, Cairene accent, warmth, energy, pace, energy arc |
| **B) Script** | TTS text field | Numbered short lines, each `[style tag] سطر بالمصري`, with pause tags and TTS-safe spelling |
| **C) Visual notes** | You, then the video step | One on-screen note per line, naming real assets and the exact word each key visual lands on |

A full real example (recorded, and made into a video) is in [`examples/tota-tota-promo.md`](examples/tota-tota-promo.md).

## Video styles

The script is written for the style the video will use (the video skill keeps a kit per style):

| Style | Script shape |
|---|---|
| `hero-ad` (default) | 30–45 s story; visual notes describe illustrated scenes; no on-screen words beyond CTA, domain, step numbers |
| `kinetic` | 15–25 s, 5–7 punchy lines; each visual note gives the on-screen headline («…», 5 words max) and the photo cut-outs. Example: [`examples/tota-tota-kinetic.md`](examples/tota-tota-kinetic.md) |

Name it in the idea (`/voiceover-script إعلان كينيتك 20 ثانية عن كتاب يوسف`), or the default is used.

## Install

```bash
git clone https://github.com/ahmed-khaled-z/voiceover-script.git ~/.claude/skills/voiceover-script
```

Claude Code picks it up on the next session.

## Use

Give it the idea, in Arabic or English:

```text
/voiceover-script إعلان 30 ثانية عن كتاب يوسف في وادي الديناصورات
```

It also triggers on its own when you ask for a script, ad, voiceover or explainer (اسكربت، إعلان، فويس أوفر).

Anything the idea leaves out takes a default, listed in one line at the end of the output:

| Field | Default |
|---|---|
| Type | Promo (sells), or explainer when the idea is "how X works" |
| Audience | Egyptian parents of kids 3–10, mostly moms, on Instagram/TikTok/Facebook |
| Length | 30–45 s, sized at ~2 spoken words per second |
| CTA | Order from the site, domain spoken in Arabic letters |
| Offer | None; prices and discounts appear only when you give them |

## Workflow

1. Run the skill with the idea and review the script.
2. Paste **A** as the voice description and **B** as the text into a TTS tool. The skill ends its output with these options:
   - **Google AI Studio** (`aistudio.google.com/generate-speech`, free, tested): A in *Style instructions*, B in the text box, pick a voice, download the `.wav`.
   - **ElevenLabs** (Eleven v3 reads the `[tags]` inline): paste B, choose a library voice that matches A.
   - **OpenAI TTS** (`openai.fm`): A as the instructions, B with the `[tags]` removed.
3. Send the audio file back to Claude: the companion skill [`motion-graphics-video`](https://github.com/ahmed-khaled-z/motion-graphics-video) builds a 1080×1920 video synced word for word to it, using the visual notes as the storyboard.

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The instructions Claude follows: brief, writing rules, output format |
| `tota-tota.md` | Brand facts: product, domain pronunciation, book titles, colours, video pipeline |
| `examples/tota-tota-promo.md` | Approved `hero-ad` reference script with timing |
| `examples/tota-tota-kinetic.md` | `kinetic` reference script (not yet recorded) |

## Adapting to another brand

Replace `tota-tota.md` with your product's facts and change the **Product** and **Audience** defaults in `SKILL.md`. The writing rules and output format stay the same.
