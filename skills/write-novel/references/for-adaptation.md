# Writing for the adaptation pipeline (scenes, narration, subtitles)

These novels don't stop at text — the pipeline turns each chapter into **X-ray scenes →
Story Mode (backdrop + cast rail) → storyboard shots → narrated audio + burned
subtitles**. How you write directly decides how well that machinery works. None of this
costs you anything or triggers generation; it just makes the eventual (human-gated)
renders come out clean. Two disciplines: **write in extractable scenes**, and **write
narration-clean sentences**.

## 1. Write in extractable SCENES

X-ray reads the chapter as a **paragraph-indexed list** (the exact same blank-line
`paragraphs()` split the reader uses) and extracts **scenes**, each one:
`{para_start, para_end, location, title_th, cast[]}`. Those scenes drive Story Mode's
auto-advance, the location **backdrop**, and the **cast rail** (who's on screen). Write
so a scene is easy to cut out cleanly:

- **One scene = one place, one continuous moment.** Keep a scene in a single location.
  When the location or time jumps, **start a new paragraph** (blank line) and
  re-establish where we now are in its first line. Don't cram a location change or a
  time-skip into the middle of a paragraph — the scene splitter breaks on paragraph
  boundaries, so a mid-paragraph jump produces a muddled scene.
- **Anchor every scene to a DEFINED location.** The location resolves to a `location`
  entity (→ the Story Mode backdrop + storyboard `location_id`). `define_entity(kind=
  "location", …)` your recurring places up front, and name the place in the scene's
  opening so x-ray can resolve it. A scene set "somewhere" with no identifiable location
  renders with no backdrop.
- **Make the cast unambiguous.** `cast` is *every* character present — including someone
  who only replies or is referred to by pronoun. The extractor resolves names to entity
  ids via the lexicon, so **name the people in the scene using their exact glossary
  names/aliases** at least once (not pronouns only). If a character is present but never
  named or clearly referenced, they may be dropped from the cast rail.
- **Avoid montage/head-hopping within a paragraph.** Rapid "meanwhile… later… across
  town…" inside one block can't be split into distinct located scenes. Give each beat
  its own paragraph with its own place and people.
- **Paragraph breaks are meaningful** (already a hard rule) — here's *why*: reader
  paragraphs, scene ranges, and narration segments all index off the same split, so a
  lazy or missing blank line desyncs all three.

Gut check: could someone storyboard this chapter just from your paragraphs — knowing,
for each, *where* it is and *who* is there? If not, tighten the scene structure.

## 2. Write narration-clean sentences

The chapter is split into **narration segments** for TTS: each paragraph is packed into
**sentence-grouped spans** capped at ~`audio_chunk_chars`, each ending at a sentence
boundary; the reader then **highlights the exact playing span** and re-times the burned
subtitle against the audio. Thai prose often has no sentence-ending punctuation, so the
splitter also breaks on **spaces** and **paragraph ends**. Write so those breaks land
naturally:

- **Space your clauses the way Thai prose does.** Those spaces are the splitter's break
  points — clean, intentional spacing between sentences/clauses = clean segments = a
  precise subtitle highlight. Wall-of-text with no internal spacing forces awkward cuts.
- **Keep sentences to a sane length.** A single sentence longer than the cap gets
  hard-cut at the nearest space (or mid-text if there's none) — which reads and *sounds*
  broken. Break genuinely long sentences up.
- **Every sentence should stand alone as a caption.** It may be highlighted and spoken on
  its own, so each should be independently readable and make sense out of its neighbours'
  context.
- **Ellipses `…` and `ฯ` are sentence enders** — great for a dramatic beat, but each one
  forces a segment break, so don't sprinkle them everywhere or the narration stutters.
- **Write nothing the voice can't say.** The forbidden " / " read-out walls, long symbol
  strings, tables, or stray Latin/foreign words all read badly in TTS (the Thai-only body
  rule already helps). If an in-story app label must appear, keep it a short natural Thai
  line (see the system-read-out rule) — not a glyph soup.
- **Punctuate dialogue cleanly.** Close quotes and question marks help both segmentation
  and the spoken delivery land right.

Gut check: read a paragraph aloud. If you naturally pause somewhere the text gives the
splitter nothing to break on (no space, no ender, no paragraph end), add the breath.
