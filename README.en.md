# Moments Caption

[简体中文](README.md) | **English**

> Your photos. Your voice.

Moments Caption is an AI skill for writing captions for WeChat Moments. It learns how you express yourself from your previous posts, then uses your new photos and what you want to say to generate natural, personalized captions.

It is designed for people who struggle to find the right words, dislike generic AI-generated captions, or occasionally want to try a different way of writing.

## Features

- **Personal style learning:** Identify sentence length, tone, humor, emoji habits, and how your text relates to your photos. Summarize them in an editable Style Card.
- **Multiple-image understanding:** Both past and new posts can contain one photo, several photos, or a collage. Images are interpreted by post.
- **Intent-driven writing:** Describe what you want to express in a sentence or a few keywords; no draft is necessary.
- **Different writing approaches:** Get options that match your style, use fewer words, or try a different tone. You can also request just one caption.
- **Multilingual generation:** Chinese and English are the primary languages. Other languages, such as French, can be requested. Captions should be composed naturally in the target language rather than translating jokes word for word.
- **Feedback and refinement:** Revise captions based on feedback. Update the Style Card only when you explicitly want to adopt a new long-term preference.

## How it works

```text
Past posts ──► Style Card ─────┐
New photos ──► Visual clues ───┼──► Caption options ──► Select or refine
Your intent ─► Main idea ──────┘
```

Past posts tell the AI **how** you write. New photos provide visual clues. Your intent tells it **what** you want to say.

## Quick start

1. Download [SKILL.md](SKILL.md), attach it in an AI conversation that supports file and image inputs, and ask the AI to follow the skill. If your platform supports custom skills, you can also load it using that platform's installation process.
2. Start with two to five previous posts written by you and their corresponding photos. Alternatively, provide an existing Style Card.
3. Upload the photos for your new post and describe what you want to express.
4. Choose or revise a caption, or ask the AI to try another style.

Use the following input format:

```text
Past post 1: Original caption + associated photos
Past post 2: Original caption + associated photos
(Each post may contain multiple images.)

New post: All photos you plan to share
What I want to say: A sentence or a few keywords
Optional: Language, length, new style, topics to avoid
```

## Example

The following fictional example illustrates the approach.

- New photos: A few snapshots from outings, meetups, and walks.
- Intent: The semester is over; look back on the fun moments in between classes.
- Style preference: Short, self-deprecating captions, optionally ending with an emoji.

Possible captions:

| Approach | Example |
| --- | --- |
| In the user's style | Busy semester. Camera roll says otherwise🙃 |
| Shorter | Found plenty of free time |
| A different approach | Semester recap (extracurricular edition) |

Actual captions depend on each person's past posts, photos, and intent rather than reusing these examples. The English examples are localized, not literal translations of the Chinese ones.

## Privacy and boundaries

- No scraping of WeChat Moments, automatic posting, or intentionally saving original user photos.
- No invented relationships, locations, dates, or experiences.
- The Style Card contains transferable writing characteristics that users can confirm, edit, or save themselves.
- Data storage depends on the AI platform you use. Avoid uploading unnecessary sensitive information.

## Repository structure

```text
moments-caption/
├── README.md       # Chinese documentation (repository home)
├── README.en.md    # English documentation
└── SKILL.md        # Core skill instructions
```

## Project status

Currently available as a Markdown-based skill, not a standalone app or browser extension. Potential next steps include evaluating caption quality with more real-world examples, improving cross-language style transfer, and exploring a browser extension.
