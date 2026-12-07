# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

**chapterscript.com**, the developer-facing home of two open source projects by
**Step Into Vision** (https://stepinto.vision): the **ChapterScript** format (an open JSON format for
immersive, interactive spatial experiences) and the **ChapterPlayer** runtime
(the open source Swift runtime that plays them on Apple Vision Pro).

Hostinger deploys `main` from `StepIntoVision/chapterscript-com`. The HTML,
CSS, and JavaScript need no build step. All internal links are root-relative.
The homepage form requires PHP and MariaDB. GitHub Pages cannot run it.
Keep credentials outside the public directory and Git. See the [README](README.md)
for local previews, Hostinger setup, and the browser console test.

Sister sites, each with its own look (do not borrow their themes):
maestrostud.io (dark indigo storybook, Fraunces) and implement.studio (warm
ivory editorial).

## Design tokens (in `:root` of `assets/css/site.css`)

Dark slate terminal aesthetic:

- Backgrounds: `--bg #0b0e14`, `--panel #11161f`, `--panel-2 #151b26`
- Borders: `--border rgba(255,255,255,.08)`, `--border-strong rgba(255,255,255,.14)`
- Text: `--ink #e6edf3`, `--dim #8b98a9`, `--faint #5b6675`
- Accents: `--mint #56d4a0` (primary: links, CTAs), `--blue #7aa2f7` (secondary)
- Syntax colors for code panels: `--syn-key` (blue), `--syn-str` (mint),
  `--syn-num` (amber), `--syn-comment` (faint)
- Fonts: `--font-display` Space Grotesk, `--font-body` Inter, `--font-mono`
  JetBrains Mono (used prominently: eyebrows, labels, nav wordmark, buttons)

Use the CSS variables, not literal hex, for anything new. The brand is
type-only: the wordmark is "chapterscript" in JetBrains Mono with the
"script" half in mint (`chapter<span class="accent">script</span>`). There is
no logo image.

## Naming rules (strict)

- **ChapterScript** and **ChapterPlayer** are exactly-cased, always.
- **Maestro appears in exactly one place**: the homepage footer link "Maestro,
  the authoring suite" → maestrostud.io (restored 2026-08-12 by request). No
  other Maestro mentions or maestrostud.io links anywhere; page copy stands
  alone as the open source home, with the footer "A Step Into Vision project"
  linking stepinto.vision (was Implement until 2026-11-04; the repos live in
  the StepIntoVision GitHub org).
- NEVER use these strings anywhere: "Chapter Vision", "Chapter Studio",
  "Vision Studio", "SharedVisions" (one word), "Afterburn", "MaestroKit",
  "chapterengine".
- **"Shared Visions" (two words, title case) is PUBLIC**: it is the immersive
  documentary named in the #story origin section (announced 2026-08-12 by
  request). The two-word documentary title is fine; the one-word internal
  codename above is not.
- Do not invent APIs, license names, version numbers, or benchmark claims.
- GitHub links point at https://github.com/StepIntoVision/ChapterScript and
  .../ChapterPlayer (live repos, exact casing; moved from mike-bundy 2026-11-04,
  the old URLs redirect).
- Reference content on /format.html and /player.html was verified against the
  actual packages in ~/code/ChapterScript and ~/code/ChapterPlayer (2026-08-12).
  When the format or runtime changes, re-verify against the source before
  editing claims; don't extend the reference from memory.

## Copy style

Developer-voiced, confident, precise. No hype-words. At most 1 to 3 em dashes
across the whole page; prefer periods, commas, colons. No "isn't just X, it's
Y" constructions. Title pattern: "ChapterScript — an open format for spatial
stories".

## Behavior rules

- The page must look right with JS disabled: `.reveal` content is visible by
  default; JS adds `html.reveal-enabled` (only when motion is allowed) before
  anything is hidden. Keep that true for anything new.
- `prefers-reduced-motion` is honored everywhere: no reveals, no smooth
  scroll. Keep it that way.
- Wide code blocks scroll horizontally inside their panel (`overflow-x: auto`);
  the page body never scrolls sideways.

## Verification (run after any change)

```bash
cd "$(git rev-parse --show-toplevel)"

# no forbidden strings (must print nothing)
grep -rni "chapter vision\|chapter studio\|vision studio\|sharedvisions\|afterburn\|maestrokit\|chapterengine" \
  index.html format.html player.html 404.html README.md assets/css/*.css assets/js/*.js

# exact casing of the two project names (must print nothing)
grep -rn "Chapterscript\|chapterScript\|ChapterScript\b" index.html | grep -v "ChapterScript" ; \
grep -rn "Chapterplayer\|chapterPlayer" index.html 404.html README.md

# every internal href resolves
grep -rhoE 'href="/[^"]*"' index.html format.html player.html 404.html | sed 's/href="//;s/[?#"].*$//' | sort -u | \
  while read u; do [ "$u" = "/" ] || [ -f ".$u" ] || echo "MISSING: $u"; done

# every anchor href has a matching id
grep -oE 'href="#[^"]*"' index.html | sed 's/href="#//;s/"//' | sort -u | \
  while read a; do grep -q "id=\"$a\"" index.html || echo "MISSING ANCHOR: #$a"; done

# Use the local preview from the README, or set SITE_URL to the Herd URL.
curl -s -o /dev/null -w "%{http_code}\n" "${SITE_URL:-http://127.0.0.1:8080/}"
```
