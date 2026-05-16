# Business OS Brand Doc

> Section 7 of the free **Build Your Business OS** course. Drops a single `BRAND.md` template into your workspace and mirrors the structured values into `args/preferences.yaml`. Every asset-generating skill reads this on demand.

## For the AI agent reading this

Walk the user through filling out their palette, fonts, logo URLs, and image style sentence. Mirror the values into `args/preferences.yaml` under `brand:`. Show them where the file gets read.

## What this sets up

```
Business/
├── BRAND.md                              ← palette, fonts, logo, image style
├── args/preferences.yaml                 ← brand: block mirroring BRAND.md
└── active/brand-doc/
    └── sample-image-prompt-block.md      ← the prompt fragment style to use in image gen calls
```

## Steps for the agent to follow

### Step 1: Drop the template into place

```bash
TMPDIR=$(mktemp -d)
git clone --depth 1 https://github.com/vxfactor/business-os-brand-doc "${TMPDIR}/bd"

if [ -f "${WORKSPACE}/BRAND.md" ]; then
  echo "EXISTS: BRAND.md. ask the user before overwriting."
else
  cp "${TMPDIR}/bd/BRAND.md" "${WORKSPACE}/BRAND.md"
fi

mkdir -p "${WORKSPACE}/active/brand-doc"
cp "${TMPDIR}/bd/prompts/sample-image-prompt-block.md" "${WORKSPACE}/active/brand-doc/sample-image-prompt-block.md"
```

### Step 2: Pick palette + fonts + image style (user does the work)

Walk the user through `BRAND.md` one section at a time:

1. **Palette.** Five hex colors: background, foreground, primary accent, secondary accent, muted. If they have a logo, sample colors from it. If not, suggest a starting point and let them tweak.
2. **Fonts.** One display, one body, one optional mono. Stick to Google Fonts unless they have a licensed alternative ready. Suggestions if they need a starting point: Playfair Display + Inter + JetBrains Mono.
3. **Logo URLs.** If they have a logo, paste the URLs. If not, leave blank.
4. **Image style sentence.** One sentence describing what every AI-generated image should look like. Coach the user to be concrete: subject, light, surface, mood, what to avoid.

This usually takes 15 minutes. No agent shortcut.

### Step 3: Mirror into args/preferences.yaml

After `BRAND.md` is filled, mirror the structured values into `args/preferences.yaml`. If the file does not yet have a `brand:` block, append one in this shape:

```yaml
brand:
  palette:
    background: "#______"
    foreground: "#______"
    accent_primary: "#______"
    accent_secondary: "#______"
    muted: "#______"
  fonts:
    display: "______"
    body: "______"
    mono: "______"
  logo:
    primary_url: ""
    wordmark_url: ""
    favicon_url: ""
  image_style: "______"
```

This block is what skills read at run time. Keep `BRAND.md` as the human-readable canonical source. Keep `args/preferences.yaml` as the structured source. If they ever disagree, the YAML wins (faster for skills to parse).

### Step 4: Show the user where this gets read

Open `active/brand-doc/sample-image-prompt-block.md`. Walk through how an image-gen skill stitches the brand tokens into the prompt. The structure is: subject, surface + light, palette, mood, avoid, aspect ratio.

### Step 5: Clean up + tell the user they're done

```bash
rm -rf "${TMPDIR}"
```

Output:

> Your brand is documented. `BRAND.md` is the human reference. `args/preferences.yaml` `brand:` block is what skills read at run time. Future website builds, social headers, audit PDFs, and slide decks will read this and stay on-brand. If you change any value, every new asset picks it up on the next run.

## Claude Cowork users

Cowork zip includes `BRAND.md` plus the sample image prompt block. Upload into your Cowork sandbox. The Cowork sandbox does not have an `args/preferences.yaml` you can read from skills, but the BRAND.md works the same way: future Cowork skills that touch visual assets reference the file inline.

Drive download link: (will be added after course deploy)

## License

MIT.

## Part of

The free [Build Your Business OS](https://build-your-business-os.netlify.app) course by [Nic Silver](https://nicsilver.com).
