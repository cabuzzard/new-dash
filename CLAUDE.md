# CLAUDE.md — new-dash

This repo is the new home for the identity kit and writer system. It starts from the
course process (Claude Code Club), applied to a Notion-based schema, with a writer
that reads the kit and creates content and downstream assets from it.

Read this file first, every session. It is the map: the four identity kits, what
each one holds, and the rules for changing them.

## The kit — four zones, one schema per zone

A hub's identity is four zones. Each zone is one schema. Every hub gets a blank
copy of each schema, filled from that hub's research. The four schemas together
are the kit.

### Soul — what the hub is for (2 fields, v1)

| Key | Type | Holds |
|---|---|---|
| `purpose` | string | Why this hub exists. |
| `stands_for` | string | What this hub stands for. |

### Design — how the hub looks (17 fields, v3)

| Key | Type | Holds |
|---|---|---|
| `palette` | object | Palette in hex, one value per token: bg, surface, ink, ink-head, ink-soft, line, sea, deep, deep-ink, accent, paper, primary, highlight, hero_tint, image_bg, contrast, ratio, dark_sections, gradients. |
| `typography` | object | Typefaces by slot: display, body, mono. Plus a type scale: body_leading, body_size, display_case, display_leading, display_tracking, display_weight, emphasis, h1_size, h2_size, h3_size, label_style, measure, numerals. |
| `spacing` | string | Spacing scale and rules. |
| `components` | array | Components and their look. |
| `image_direction` | object | How generated images should look: accents, background, camera, cast, composition, expressions, fill, framing, light, line, medium, mood, negative_space, palette_use, people, poses, props, representation, settings, shading, texture, wardrobe. |
| `format_recipes` | object | One short recipe per format: blog_thumb, carousel_slide, hero, offer_bg, signup, social_square, story, youtube_thumb, short_video. |
| `avoid` | object | What to avoid: colors, stock_ai, subjects, type, visual. |
| `register` | string | The look and mood the research implies. |
| `logo` | object | Logo text and logo asset. |
| `motion` | object | Motion for video: duration, easing, style. |
| `text_overlay` | object | Text-on-image rule: badge, headline_font, headline_size, highlight, max_words, position. |
| `risk` | string | The one aesthetic risk for this hub. |
| `layout` | object | Website layout: nav, hero, sections, footer, and responsive breakpoints (nav, hero, sections, footer, breakpoints). |
| `web_motion` | object | Website motion: transitions, hover states, scroll behavior — what moves and what stays still (transitions, hover, scroll). |
| `accessibility` | object | Accessibility rules: focus states and alt text rules (focus, alt_text). Contrast ratios live in the palette rule tokens. |
| `instagram_single` | object | Visual direction for an Instagram single post (1:1 square): layout grid, type on the image, safe zones, thumbnail readability, and the look (layout_grid, type, safe_zones, thumbnail, look). |
| `short_video_bg` | object | Visual direction for a short video background (16:9): framing, light, color treatment, props, motion, and no people in the background itself (framing, light, color, props, motion, people). |

### Voice — how the hub sounds (5 fields, v2)

| Key | Type | Holds |
|---|---|---|
| `tone` | string | How the hub talks. |
| `word_rules` | object | Words to use and words never to use (`use`, `never`). |
| `sentence_patterns` | array | Sentence patterns the hub writes in. |
| `structure` | string | How a piece is structured. |
| `writing_guide` | object | Writing guide: stated tone, point of view, words to use and words to avoid (`tone`, `pov`, `use`, `avoid`). |

### Audience — who the hub serves (7 fields, v1)

| Key | Type | Holds |
|---|---|---|
| `person` | string | Who the hub serves. |
| `wants` | array | What they want. |
| `pains` | array | What hurts. |
| `day` | string | A typical day for them. |
| `tried` | array | What they have already tried. |
| `yes_trigger` | string | What makes them say yes. |
| `never_say` | array | What never to say to them. |

31 fields in total across the four zones.

## Where the values live

The schema above is the shape. The values live in two places, and they must agree:

- **Notion is the database of record.** Filled values live on the hub's Research
  record. Each schema key maps to one Notion property (for example
  `image_direction` → "Photography Direction", `typography` → "Fonts",
  `avoid` → "Visual Avoid"). The full key→property mapping is the kit build's
  mapping table; consult it before writing any value.
- **The kit is 4 files per hub.** Once a hub's kit is populated and approved in
  Notion, its four zone files are generated from the record:
  `docs/kits/<hub-slug>/soul.md`, `design.md`, `voice.md`, `audience.md`.
  These are the working files the writer reads. They are generated from Notion,
  never hand-edited: if a value changes in Notion, the files are regenerated.

The live site is the master for design values. Where the kit and the live site
disagree, live wins; the losing value is preserved as a noted alternative, never
deleted.

## The schema is extensible — based on research

Schemas are additive: **new fields are appended with new keys; existing keys
are never renamed or repurposed.** That is the whole extensibility rule, and it
is what makes the schema safe to grow.

A field is added only when research justifies it. The sequence:

1. **Research reveals a gap.** The kit build or the writer needs a value the
   schema has no field for. The gap is named, with the research behind it.
2. **Propose the extension.** New key, type, description, which zone it belongs
   to, and the research that justifies it. One field at a time.
3. **Evan approves.** Explicit yes, per extension. No approval, no new field.
4. **Add the property.** The new property goes onto the Notion Research record,
   the schema outline in this file gains the field, and the schema version
   bumps. The kit files gain the field.
5. **Blank stays blank.** A new field starts blank until research fills it.
   The writer never invents a value for a new field, and a blank field is an
   unfinished field, not a done one.
6. **Record it.** Extensions are numbered, dated, and operator-approved, the
   way the Dec 3 extensions were (E1–E11: writing_guide, the extra palette
   tokens, image_direction, format_recipes, avoid, register, logo, motion,
   text_overlay, risk). The record is the history; the schema itself carries
   no history, only the current fields.

Research is the only justification for a new field. A field exists because
research showed the writer needs it — never because someone guessed a field
might be useful.

## How the system works

The flow, in order:

1. **The course process builds the kit.** The identity process, as taught, fills
   the four zones from the hub's research. Prompts are verbatim from the course;
   do not adapt, shorten, or reinterpret them.
2. **The kit lives in Notion and in the 4 files.** Populated, approved,
   verified by read-back. A value is not done until the read-back matches.
3. **The writer reads the kit and creates content from it** — plus all its
   downstream assets: posts, carousels, captions, threads, videos, thumbnails.
   The writer adheres to all four zones. A draft that violates a zone fails
   and is rewritten, not shipped. The pre-flight safety check runs before
   anything goes out.
4. **The kit updates by addition.** A new idea or a new keyword routes to the
   fields it touches, the relevant prompts re-run, the updates stage as drafts,
   Evan approves, the worker writes them, and the 4 files regenerate. Addition
   grows the identity; it never overwrites approved values without a fresh
   approval, and it never replaces the kit wholesale.

## The MD check

The MD is the process MD — the identity and design prompting processes and
the kit rules. It lives in Notion (a complete copy of the MD and its sub-files,
unless the Notion page directs Claude to the process files in the repo). The
worker consults it on every call: the consult instruction is written into
every worker call, and every prompt the worker sends to Claude starts by
consulting the MD. Anytime code is working in this repo, check all worker
calls and make sure each one carries an MD check. A call without one is not
done.

## How to return an approval

When a Notion write (or any write) needs Evan's approval, do not ask "do you
want me to draft it?" — present the draft itself, spelled out exactly, so he
can approve or edit it in one step. An approval that does not show the exact
values is not an approval.

For each write, show:

1. **Record:** the exact Notion record — hub, database, record name.
2. **Field:** the exact Notion property name.
3. **New value:** the exact text that will be entered, word for word.
4. **Replaces:** the current value in that field, so he can see what changes.
   If the field is blank, say so.
5. **After approval:** what happens next (write to Notion, verify by read-back,
   regenerate the kit file from Notion).

Format it as a block, one field per block:

```
Record: [hub] Research record — [record name]
Field: [Notion property name]
New value:
[exact value, word for word]
Replaces:
[current value, or "blank"]
```

Rules:

- Never present an approval without the exact values. "The mapping needs
  approval" is not an approval — the mapping itself, spelled out, is.
- Never ask permission to draft. Draft it, show it, let him approve or edit.
- One block per field. If several fields, list each separately.
- If a value is blank or unknown, say so explicitly. Never invent a value to
  fill a gap.
- If the write depends on an unresolved question (for example, a Keywords
  contradiction), say so in one line — but still show the exact values.

## Rules — do not break these

- Every worker call carries an MD check (see above). A call without one is
  unfinished — add the check before anything else.
- No value is written to Notion until Evan approves that row. A schema
  extension must be recorded first (step 6 above).
- Approvals show the exact fields and values (see "How to return an
  approval"). Never ask permission to draft — show the draft.
- Blank stays blank. If a field has no source, it stays blank — never invent
  a value.
- Nothing posts, publishes, or sends.
- Skills execute in Claude Code. The UI never claims to run a skill in the
  browser. Copy-paste is the flow.
- The writer reads the hub's 4 kit files, generated from the Notion record.
  The writer never reads the global MD files or the schema shape files for
  values.
- Do not rename or repurpose any Notion property.
- Build one piece at a time and check each piece as you go.

## Process sources — here, in this repo

The process this repo runs is written down in `docs/`: the identity process
(`docs/identity-prompting-process-2026-12-04.md`), the design-system process
(`docs/design-system-prompting-process-2026-12-04.md`), the hub-refresh prompt
sequence (`docs/skool-sweep/hub-refresh-prompt-sequence-2026-12-04.md`), the
schemas (`docs/schemas/`), and the schema-build records (`docs/schema-build/`).
The schemas and the process docs are the worker's MD: every worker call
consults them (see "The MD check" above). The build plan for the console and
the writer was the members-console master prompt in the old dash repo — the
console is now the Prompting Kit tab on `index.html`, built Dec 4.
