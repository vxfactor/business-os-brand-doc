# Sample Image Prompt Block

The block of text that gets prepended to any AI image generation prompt to keep the output on-brand. Read `BRAND.md` first, then build a paragraph in this shape.

## Structure

```
Subject + composition: [what the image is about]
Surface + light: [paper, texture, lighting style]
Palette: [warm cream background, coral accent, gold secondary, espresso text]
Mood: [editorial, surrealist, calm, minimal. pick the words that fit your brand]
Avoid: [glassy 3D renders, neon gradients, generic stock-photo aesthetics, AI-cliché composition]
Aspect ratio: [16:9 / 1:1 / 4:5. based on the use case]
```

## Concrete example

```
Subject: a vintage radio set sliced open to reveal blooming flowers inside, midway through a paper-cut collage transition.
Surface + light: warm cream paper texture, soft directional daylight from upper-left, slight grain.
Palette: cream background #F5F1EE, coral accent #F24B2E, espresso #3D2B1F for text and hard edges, gold #C17817 for small highlights.
Mood: surrealist editorial, calm but with one sharp surprise. No people in frame.
Avoid: glassy 3D renders, neon gradients, generic stock-photo composition, busy backgrounds.
Aspect ratio: 16:9.
```

## How skills use this block

`/website` hero image generation, `/social-header`, `/audit-outreach` cover art, `/carousel` slide visuals. all of them read `BRAND.md`, build a paragraph like the one above with the brand-specific tokens substituted, and prepend it to the underlying image model's prompt.

If you change a token in `BRAND.md`, the new prompt block picks it up on the next image gen call.
