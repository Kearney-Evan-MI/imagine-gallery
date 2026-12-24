# Imagine Gallery

Personal library for Grok Imagine assets, consistent characters, prompts, and generation history.

**Live Gallery:**
https://kearney-evan-mi.github.io/imagine-gallery/

## Current Series: Green-Eyed Woman

Young woman with:
- Ash-brown / dark hair
- Vivid green eyes
- Fair freckled skin/chest
- Wide, joyful open-mouthed smile
- Outfit: turquoise/teal ribbed tank top + yellow skirt/shorts

### Key Assets (UUIDs from Grok Imagine)
- Original refs: `@8474ea85-0287-4877-a905-f0b848b40eea`, `@a4d36878-e1aa-4610-a567-0e1caf9e55fd`, `@6ef8dfcf-188a-48df-8f89-b3aae3867443`, `@0dce1ee3-8f0f-4363-a1e0-1a595f35a454`
- **Latest post set (2026-09-11):** `@ff0116d1-7647-49a9-a4a1-7c05b5e80c7f` — [Grok Imagine post](https://grok.com/imagine/post/ff0116d1-7647-49a9-a4a1-7c05b5e80c7f)
- Prior kneeling pose: `@6a1a0a3d-eca0-4f3b-b2f2-8752bdda856b` (and previous `@7f08a2b1-97cc-4d8e-bd88-62535eea6cc4`)

## Also active: New Forest Spunk

Hampshire / Solent outdoor lock (messy curly hair, freckles, soft smirk, heatwave jeans look). See `characters/new-forest-spunk/`.

## Autumn 2026 cast

Sixteen additional locks added 2026-10-08. Roster and bibles: `characters/README.md`.

Hampshire / Dorset / Wiltshire: Clare, Hannah, Ruth, Kate. West of Ireland: Niamh. Dutch: Marit, Sanne, Lotte, Fleur. Northern French: Élise, Camille, Léa. Alpine Italian: Giulia, Chiara, Marta, Elena.

Frame ids are in each bible. JPEGs are not in `docs/images/` yet, so the Pages site still renders the original two cards until those assets are dropped in.

## Add baseline images

Choose the reference image(s) for each character or baseline type and note the
character slug, which image is the baseline, and its source (for example, a
Grok Imagine post URL or frame ID). Record those details in the corresponding
`characters/<slug>/character-bible.md`; see [the roster](characters/README.md)
for existing slugs. A post link or frame ID identifies the source but does not
itself upload an image or display it in the gallery.

To supply images for someone else to add, attach them to a GitHub issue or
comment, or share accessible image links there, labeled with the slug and
baseline type. Only share images you have permission to publish; anything
committed under `docs/` or made public through a sharing link can be viewed by
others.

To add the images to the site yourself:

1. Download the image from its source and save an optimized JPEG or WebP copy.
   On GitHub, open `docs/images/`, choose **Add file → Upload files**, upload
   the copy, and commit it on a branch (or add it locally with Git). For the
   Green-Eyed Woman, original reference photos can also be kept separately in
   `characters/green-eyed-woman/refs/`; that folder is not published by Pages.
2. Edit `docs/index.html`: add a figure inside the relevant character section's
   `gallery-grid`, or replace its pending-media card with a figure. If the
   section has no `gallery-grid`, add one around the figure. Use a path
   relative to `docs/index.html`, for example:

   ```html
   <figure>
     <img src="images/character-baseline.jpg" width="800" height="533"
          alt="Character name, baseline portrait" loading="lazy">
     <figcaption>Character name — baseline portrait</figcaption>
   </figure>
   ```

   Replace the filename, dimensions, alt text and caption with the actual
   values. When replacing an existing image, remove or update any old
   `srcset` and `sizes` attributes so the browser does not select an old URL.
   Adding a file alone does not create a gallery card; the autumn cast cards
   currently link to bibles and also need HTML changes to show portraits.
3. Alternatively, use a publicly accessible **direct image URL** in `src`
   instead of uploading a web copy. A Grok post page or a Google Drive share
   page is not a direct image URL. For Drive, share the file with anyone with
   the link and use the file ID from its share URL in
   `https://drive.google.com/thumbnail?id=FILE_ID&sz=w800`. In an HTML
   attribute, write the ampersand as `&amp;`. Remote hosts can change or
   block access.
4. Preview the page using [Local preview](#local-preview) and check that each
   image loads, including in a private browser window for remote links. Merge
   the `docs/` changes into `main` to trigger the Pages deployment described
   below; refresh the live gallery after the workflow succeeds.

## How to use with Grok
1. Resolve input to the JSON Grok needs:
   `python3 scripts/resolve_grok_input.py "<uuid | @tag | grok.com/imagine URL | slug | name | skill>"`
2. Return the `grok_return` object unchanged (bible, `imagine_tags`, skills). Do not invent frame ids.
3. Tag those UUIDs / frame ids, or say “use the green-eyed woman from my imagine-gallery repo”
4. Re-upload the original 4 photos if needed for perfect face lock
5. Keep adding new generations here for version history
6. For restyles and phenotype-locked prompts, use the skills in `skills/` (start with `grok-input`, then `imagine-restyle`)
7. For the autumn cast, name the slug (`characters/kate-hampshire/`) rather than a UUID

Live catalog (GitHub Pages): https://kearney-evan-mi.github.io/imagine-gallery/grok.json

## Structure
- `characters/green-eyed-woman/` – bible, refs, prompts, gens
- `characters/new-forest-spunk/` – bible + version notes
- `characters/` – autumn 2026 roster (sixteen bibles)
- `sessions/` – dated chat logs
- `docs/` – GitHub Pages gallery source
- `skills/` – Grok Imagine prompt/restyle skills (canonical copies)
- `scripts/resolve_grok_input.py` – maps Grok input to the JSON payload Grok needs
- `docs/grok.json` – published catalog for Grok / Pages
- `integrations/grok-imagine-toolkit/` – imported xAI Grok Imagine image/video toolkit

## Prompt / restyle skills

The gallery now keeps the Imagine prompt cluster under `skills/`:

- `skills/grok-input` — resolve UUID / @tag / URL / slug into the JSON Grok should use
- `skills/imagine-restyle` — identity-locked restyle of an existing frame or prompt
- `skills/photoreal-phenotype-prompts` — new photoreal prompt with a regional lock
- `skills/pretty-women-photorealism` — pretty without plastic/filter faces
- `skills/pg13-topless-photorealism` — new PG-13 documentary generation
- `skills/pg13-topless-restyle` — PG-13 restyle of an existing adult frame

Copy a skill folder into a Grok session at `/home/workdir/.grok/skills/<name>/` to load it.

## Grok Imagine toolkit

The referenced `pattalkslaw-del/grok-imagine-toolkit` release is included under
`integrations/grok-imagine-toolkit/` as a disjoint subtree, so it does not
overwrite the gallery's existing files. Its upstream MIT license and usage
documentation are included alongside the scripts.

The import source is commit
[`1013da76c74de1e2aa9fcde3583ef38dd2531910`](https://github.com/pattalkslaw-del/grok-imagine-toolkit/commit/1013da76c74de1e2aa9fcde3583ef38dd2531910).
Run the toolkit commands from that directory and configure `XAI_API_KEY`
locally; do not commit credentials.

## Enabling / deploying the Gallery Site

The site is built from the static files in `docs/` and deployed by [`.github/workflows/pages.yml`](.github/workflows/pages.yml) on every push to `main` that touches `docs/` (or via **Actions → Deploy GitHub Pages → Run workflow**).

**One-time repo setting (required once):**
1. Repo → **Settings** → **Pages**
2. Under **Build and deployment** → **Source**: choose **GitHub Actions**
3. Save. The next successful `Deploy GitHub Pages` run publishes
   https://kearney-evan-mi.github.io/imagine-gallery/

> Note: Private repositories require a paid GitHub plan for GitHub Pages. If the site doesn’t appear, either make the repo public or upgrade the account.

## Gallery performance
The GitHub Pages site under `docs/` is tuned for mobile load speed:
- Responsive Drive **thumbnail** URLs (`srcset` + `sizes`) instead of full-file `uc?export=view` links
- `preconnect` to `drive.google.com` and `lh3.googleusercontent.com` without `crossorigin` (image requests are no-cors)
- Lazy-load + `fetchpriority="low"` on gallery images (they sit below the autumn cast grid)
- Explicit `width`/`height` and CSS `aspect-ratio` to avoid layout shift
- `content-visibility` / `contain` on below-the-fold cards only; no extra CSS fetch of `placeholder.png`

For the best results, replace remote images with optimized local WebP/JPEG files in `docs/images/`.

### Local preview
Open `docs/index.html` in a browser, or serve the folder:

```bash
python3 -m http.server --directory docs 8080
```
