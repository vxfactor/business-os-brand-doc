# Brand

Your single brand reference. Skills that generate visual artifacts (websites, image headers, audit PDFs, slide decks, social graphics) read this file before producing anything visual.

The point is to keep every visual artifact recognizably you, without copy-pasting brand specs into every prompt.

---

## Palette

Five colors. One background, one foreground, one primary accent, one secondary accent, one muted utility color.

| Token | Hex | Use |
|---|---|---|
| `background` | `#______` | Main canvas color |
| `foreground` | `#______` | Body text + most UI elements |
| `accent_primary` | `#______` | Buttons, headings, the eye-catcher |
| `accent_secondary` | `#______` | Highlights, callouts, second-tier accent |
| `muted` | `#______` | Borders, subtitles, dividers |

Rules:

- Never invent a sixth accent color. If you need a sixth slot, reuse one of the five at a different opacity.
- No pure black (`#000000`) and no pure white (`#FFFFFF`) unless that is genuinely the right call. Warm off-black + soft off-white usually reads better.

## Fonts

Two or three. Each one with a clear role.

| Token | Family | Role |
|---|---|---|
| `font_display` | `____` | Headlines + hero text |
| `font_body` | `____` | Body text + most prose |
| `font_mono` (optional) | `____` | Code blocks + monospace UI elements |

Rules:

- Stick to one display, one body, one optional mono. Three fonts max.
- Pick fonts available on Google Fonts unless you have a specific licensed alternative ready to install.

## Logo

- **Primary logo URL:** `____`
- **Wordmark variant URL** (text only, no symbol): `____`
- **Favicon URL** (32x32): `____`

If you do not yet have a logo, leave the URLs blank. A wordmark in your display font on the primary accent color works for early stages.

## Image style

One sentence describing what every AI-generated image for your brand should look like. This sentence gets dropped into Wavespeed / DALL-E / Midjourney prompts so the output stays on-brand.

Write the sentence the way you would describe it to a photographer: subject, light, surface, mood, what to avoid.

> Example: "Surrealist editorial collage, warm cream paper background, hand-cut texture, coral and gold accents, no people in frame, no glassy 3D renders, no neon gradients."

**Your image style sentence:** `____`

---

## How skills use this file

Asset-generating skills (website, social header, audit PDF, slide deck) read this file at start and feed the relevant tokens into the underlying generator. If you change a hex value here, every new asset picks it up.

A separate sample image-prompt block at `prompts/sample-image-prompt-block.md` shows the paragraph format that goes into image-gen calls.
