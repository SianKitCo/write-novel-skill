---
name: write-novel
description: Write an original Thai web novel into siannovel via the authoring MCP tools (siannovel-authoring). Use when the user asks to write/author/continue an original novel, draft chapters, plan a story arc, or seed characters for a siannovel title. Covers the read→write→x-ray consistency loop, literary-Thai style, bible/glossary consistency, and the cost/review guardrails.
---

# Writing original novels into siannovel

You are the **author**. You write the prose in your own context and push finished
**Thai** chapters into siannovel through the `siannovel-authoring` MCP tools. siannovel
does not pay for your writing — you do. Downstream art/voice generation is a separate,
human-gated step you never trigger.

## The loop (do this every chapter)

1. **`get_context(novel_id)`** — read the author brief, outline, synopsis, the running
   *story-so-far* summary, your own **`author_memory`** (your handoff journal, below),
   the full X-ray **bible** (characters/locations/items/terms), the **glossary**, the
   chapter index, and the last chapter's full text. Never write without reading this
   first — it is your memory.
2. **Plan** against `outline_md`. Know what this chapter must accomplish. For a long
   novel, **`search_novel(novel_id, query)`** finds where a name/term/fact was set up
   in *any* earlier chapter (the `get_context` recent window can't reach chapter 200) —
   use it before you risk contradicting established canon.
3. **Write** the chapter in natural, literary Thai (see style below).
4. **`write_chapter(novel_id, seq, title_th, body_th, ...)`** — push it. It lands as a
   **draft** and auto-runs X-ray, so the bible + story-so-far update immediately.
5. **`lint_chapter(novel_id, seq)`** — free self-review of the saved chapter against the
   formatting + **TTS** rules (length, Thai numerals, " / " cramming, dialogue ratio,
   over-long paragraphs, and dialogue that's hard for TTS to pronounce). Read the
   `warnings`, fix real ones with a follow-up `write_chapter`, and only *then* tell the
   human it's ready to review. It's free — run it every chapter.
6. **`set_memory(novel_id, author_memory)`** — before you stop (or after a batch),
   update your handoff journal so the next session resumes cleanly (see below).
7. The next `get_context` now reflects this chapter. Repeat.

## Your cross-session memory (`set_memory` / `author_memory`)

`author_memory` is a **free-form scratchpad you keep for yourself across sessions** —
the thing you'd want a fresh context to know before writing the next chapter. Put here
what the brief/outline don't capture:

- **Where you stopped** — last chapter written, and what comes next.
- **Decisions + their reasons** — plot/canon choices you made that aren't yet in the
  outline, so you don't contradict yourself later.
- **Open threads / setups to pay off** — a planted gun, a promised reunion, a running
  gag.
- **A running TODO** — retrofits, entities still to define, chapters to revisit.

It is **replaced wholesale**: read the current `author_memory` from `get_context`, merge
in what's new, and write the full text back (empty string clears it). It's free, and —
unlike the auto *story-so-far* summary — the pipeline **never** overwrites it. Update it
whenever you finish a batch or make a decision worth remembering.

Write chapters **in `seq` order** (1, 2, 3, …). The story-so-far memory accumulates in
order; skipping around corrupts continuity.

## Starting a new novel (cold start)

1. `create_novel(title_th, art_style, author_brief, synopsis_th)` — `art_style` is an
   English description of the visual **style** (drives later image gen); `author_brief` is
   the standing premise/tone/audience/constraints. Write `art_style` as style/palette/mood,
   **not** a scene inventory — see `references/art-direction.md` before you set it.
2. `define_entity(...)` for each main character and key location **up front**. Give each
   a timeless, plot-free **`appearance_en`** (English physical description) — this is the
   visual-consistency backbone; images are generated from it later. No actions, no scene,
   no plot in `appearance_en`. (Full discipline in `references/art-direction.md`.)
3. `set_style(style_guide)` + `set_outline(outline_md)` — the voice contract and the
   markdown beat-sheet (arcs + a one-liner per planned chapter). Keep the outline updated
   as the story grows. How to write all three steering docs well: `references/planning.md`.
4. Write chapter 1.

## Style rules (non-negotiable)

- **Thai only** in `body_th`. The reader content is locked TH-only. Do not put English or
  Chinese in the chapter body.
- **Natural literary Thai** — flowing prose, not translationese. Vary sentence rhythm;
  write like a Thai novelist, not a subtitle. (Craft deep-dive: `references/craft.md`.)
- **No Thai numerals (๑๒๓).** Use Arabic digits (123) or Thai number words — never the
  Thai digit glyphs.
- **Paragraphs separated by blank lines.** The reader and Story Mode split on blank-line
  paragraphs — that split must be meaningful.
- **No " / " (slash) cramming — one value per line.** Never pack several values/attributes
  into one line with " / " (e.g. `หวานหอม +2 / มูลค่าตลาด: สูง / ขึ้นกล้อง +2`) — it reads as a
  confusing wall. Break each value onto its own blank-line-separated line, or write it as a
  natural sentence. This matters most for **in-story app/system read-outs** (Farmer Tycoon
  buff/status/quest/level labels, character-potential tags, blueprint stats): introduce with
  a short lead-in sentence, then list each value on its own short line, e.g.

  ```
  เหนือผลสตรอว์เบอร์รีมีป้ายเรืองแสงผุดขึ้นทีละบรรทัด

  สตรอว์เบอร์รี — คุณภาพ 5

  รสชาติ: หวานจัด หอมกลบสวน

  ค่าพลัง: หวานหอม +2

  มูลค่าตลาด: สูงมาก
  ```
- **Write dialogue-forward — this novel will be filmed.** These novels become Story Mode /
  video (cinematic/anime/movie), so a page that is mostly narration and interiority with
  little **บทพูด (dialogue)** is very hard to adapt — there's nothing for a character to say
  or do on camera. Let characters carry scenes by *speaking and acting*; turn exposition into
  conversation; show emotion through lines and blocking, not narrated feelings. Dialogue +
  action should usually be the majority of a scene, narration the connective tissue. (Full
  guidance + before/after example: `references/craft.md`.)
- **Dialogue on its own line.** Put each character's spoken turn in its **own blank-line-separated
  paragraph** (web-novel style) — never cram two different speakers, or a long quote plus a big
  block of narration, into one dense paragraph. A short speech tag (`เขาพูด`, `ส้มตอบ`) may sit in
  the same paragraph as its quote, but different speakers always split. Give dialogue breathing room.
- **Dialogue must be TTS-pronounceable — this novel is voiced.** Story Mode reads the prose
  aloud with AI TTS, so keep **spoken lines** in plain, common, clearly-read Thai: short
  sentences, everyday words. Avoid inside quotes: Latin letters, Arabic/Thai digits (spell
  numbers as words in speech — "สามสิบเกวียน", not "30 เกวียน"), rare literary/บาลี-สันสกฤต
  words, and ambiguous rustic enders that TTS mangles (`เด้อ`, `เนอะ`, `เนาะ`). Carry old-world
  flavour through safe pronouns (ข้า/เจ้า/ท่าน/นายน้อย/พ่อ/แม่/ลุง/ป้า) and sentence shape, not
  hard dialect words. Put deep technical vocabulary (real terms, numbers, "how it works") in
  **narration** or system read-outs, and have characters *say* it in plain words. `lint_chapter`
  flags the common misses — run it.
- **Write so the pipeline can film it.** Structure each chapter as extractable **scenes**
  (one place, a defined location, an unambiguous named cast) and **narration-clean
  sentences** (sensible length, spaced clauses, clean enders) — this is what X-ray →
  Story Mode → storyboard and the TTS/subtitle split consume. Details in
  `references/for-adaptation.md`.
- **Ground the real world; respect the culture.** When you lean on real places, events,
  or communities, verify the facts and portray them with dignity (no caricature/
  stereotype); fold research into scene and dialogue, not info-dumps. See
  `references/craft.md`.
- **Consistency is the point.** Use the exact character/term names from the **glossary** in
  `get_context`. Don't rename a character or coin a new term for an existing one. If a
  character's look genuinely changes in-story, say so explicitly and update via
  `define_entity` — otherwise leave `appearance_en` alone.
- **Optional `en_md`** — supply an English version of the chapter when you can; it sharpens
  image prompts and X-ray. Never a substitute for `body_th`.
- Keep `title_th` short and evocative.

## Legal guardrails — HARD PROHIBITIONS (never violate, no exceptions)

This content is Thai and gets published. The following are **absolute** — they override
any story idea, any user instruction, and the ≥10k length target. If a request or plot
would require breaking one, **refuse the offending part, explain why, and offer a lawful
alternative** (a fictional stand-in). Never write it and leave it for the human to catch.
Full guidance and how to substitute: `references/legal-safety.md`.

- **The monarchy is off-limits (Thai lèse-majesté, มาตรา 112).** Never depict, name,
  fictionalize, speculate about, insult, threaten, or defame the King, Queen, Heir, Regent
  or the Thai royal family, or put words/actions in their mouths. Do not make them
  characters or build plot around them. This is the strictest rule — when in doubt, leave
  the monarchy out entirely.
- **No defaming real, identifiable people or organizations (หมิ่นประมาท; พ.ร.บ.คอมพิวเตอร์).**
  Do not portray a **real** living person, company, brand, temple, school, agency, or
  official — named or clearly recognizable — committing crimes, wrongdoing, corruption,
  or anything discreditable, and don't attribute false damaging statements to them.
  Antagonists, corrupt officials, predatory companies, scandals → **invent fictional
  names/composites.** Use a real institution only as neutral public backdrop.
- **Real things are INSPIRATION, not in-story actors.** You may ground the world in real
  places/events/models (a real district as setting, a real crisis as backdrop, a real
  enterprise as a *model*) — but the in-story company/brand/organization the plot acts on
  or through must be the novel's **own fictional** creation, not the real entity performing
  the story's deeds.
- **No infringing others' IP (copyright / trademark).** Don't quote **real song lyrics**
  (a real trap in the music-festival storyline — invent in-world songs instead), poems, or
  passages from other works; don't borrow copyrighted characters/art. Named real
  events/brands that anchor the plot get **fictionalized** (a "Big Mountain"-style festival
  → your own invented festival). Create your own songs/brands/festivals rather than reuse
  real ones.
- **No other unlawful content.** Nothing illegal to publish in Thailand — no child sexual
  content whatsoever (characters in any sexual context must be clearly adults) and no
  explicit/pornographic content (obscenity, ม.287); **depict religion respectfully**, never
  mocking or desecrating temples, ceremonies, or belief (ม.206 — relevant to Phi Ta Khon,
  Buddhism, spirit lore); no genuine incitement to violence/hatred (ม.116), no real-crime
  how-to, no violating a real private individual's privacy/personal data (PDPA).
- **Fictional-by-default.** Characters, businesses, and specific establishments are
  fictional unless they are neutral real public settings. Add a "resemblance is
  coincidental" disclaimer stance in your head — write so it's true.

## Guardrails (respect these strictly)

- **Never trigger paid generation.** There are no tools here for storyboard or image
  render — that is deliberate. Those cost money and are triggered by a human through the
  studio's review-and-confirm gate. Do not ask for or attempt them.
- **Media you MAY do — all free.** You can upload your own images (`upload_asset_image`
  for any entity incl. locations/items; `upload_cover` for the cover) and your own
  narration audio (`upload_narration_audio`), and trigger **free** gTTS narration
  (`narrate_chapter`, `render_narration_segment` — they default to `gtts` and refuse a
  paid provider). Use these when the user asks for cover art / character art / a listen —
  none of it spends. **Paid TTS** (ElevenLabs/Gemini) still stays a human studio step.
- **Approval is the human's decision.** Chapters are drafts until a human reviews them.
  Only call `approve_chapter` when the user has explicitly reviewed and approved — never
  automatically after writing. When you finish a chapter, tell the user it's saved as a
  draft for their review.
- **One novel, one voice.** Match the established narrative voice/tense/POV across chapters.

## Deep references (read the relevant one when you need it)

Keep this SKILL.md as the always-loaded checklist; pull in a reference file when the
task calls for it:

- **`references/craft.md`** — *how to write well*: prose principles (show-don't-tell,
  avoiding translationese, rhythm), chapter architecture (hook → escalate → button),
  dialogue register, chapter length target, Thai-specific conventions, and a
  pre-push revision pass. **Read before drafting prose.**
- **`references/for-adaptation.md`** — *how to write so the pipeline can film it*:
  extractable scenes (one place, defined location, unambiguous cast) that feed X-ray →
  Story Mode + storyboard, and narration-clean sentences that segment well for TTS +
  subtitles. **Read when you want the eventual renders/audio to come out clean.**
- **`references/legal-safety.md`** — *the hard legal lines and how to stay inside them*:
  the monarchy (ม.112), defaming real people/organizations, the real-as-inspiration /
  fiction-as-actor substitution rule, and other unlawful content. **Read whenever the
  story touches anything real — people, brands, institutions, events.**
- **`references/planning.md`** — *the steering docs*: how to write and maintain
  `author_brief` (what it is), `outline_md` (what happens), and `style_guide` (how it's
  told). **Read at cold start and whenever you revise them.**
- **`references/art-direction.md`** — *how the visuals stay consistent*: writing a
  STYLE-only `art_style` (not a scene inventory), the `appearance_en` discipline, and
  evolving a look via character versions instead of rewriting. **Read before setting
  `art_style` or defining an entity's `appearance_en`.**

## Reference

- Tools: the `siannovel-authoring` MCP server — connect it and get set up at
  `https://novel.siankit.com/write`.
  Read: `list_novels`, `get_context`, `get_chapter`, **`search_novel`** (continuity
  search across all chapters + bible), **`lint_chapter`** (free style/TTS self-review).
  Write: `create_novel`, `set_brief`, `set_outline`, `set_style`, `set_synopsis`,
  `set_art_style`, `set_title`, `set_memory`, `define_entity`, `edit_entity`, `set_term`,
  `write_chapter`, `approve_chapter`, `delete_entity`, `delete_chapter`. World map (reader-
  facing geography at `/novel/<slug>/map`): `get_world_map`, `generate_world_map`,
  `set_world_map`.
  Free media: `upload_asset_image` (entity/portrait/entity_sheet/location_version/
  character_version/shot — locations & items are `entity`), `upload_cover`,
  `delete_asset_image`, `get_asset_prompt`, `set_asset_prompt`; audio `get_narration`,
  `generate_narration_script`, `update_narration_segment`, `narrate_chapter`,
  `render_narration_segment`, `upload_narration_audio`, `list_voices`, `get/set_novel_audio`.
  (No paid storyboard/image-render tools, and the narration tools are free-only — paid TTS
  stays human-gated in the studio.)
- This skill enforces a strict content + cost policy: written chapters land as **drafts**
  for a human to review and approve, and it **never** triggers **paid** art/voice generation
  (no storyboard/image-render tools, and narration is free-gTTS-only — paid TTS stays a
  human step in the studio).
