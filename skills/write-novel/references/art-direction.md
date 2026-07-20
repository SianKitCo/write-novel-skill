# Art direction — `art_style` and `appearance_en`

You (the author) control two English visual fields that drive **all** later image
generation: the novel-level **`art_style`** and each entity's **`appearance_en`**.
Get these right and every render — portrait, design sheet, story shot, cover — stays
on-model. Get them wrong and the image model fights itself. You never trigger the
renders (they're human-gated and cost money); you only seed these fields.

## How the fields are used (mental model)

- `art_style` is **prepended to every image prompt** — portraits, entity/location
  design sheets, per-shot story images, and the cover. It is a *global* seed, so
  anything in it leaks into *every* image.
- Per-shot prompts then add the **scene** (what's happening, where) plus the
  `appearance_en` of each entity present. That injection is deterministic — the
  pipeline does it, not you.
- The studio trims `art_style` slightly for reference sheets (drops story lighting;
  keeps human/face phrasing for character cards). You can't rely on that trimming to
  fix a bad `art_style` — write it right at the source.

## Rule 1 — `art_style` is STYLE, not SCENE

The single most common mistake: writing `art_style` as a *description of a scene*
(a populated landscape) instead of a *rendering style*. Because it's prepended to
every prompt, scene content bleeds into images that should be clean — e.g. a
single-character portrait card ("plain uncluttered background, no other people")
gets a full misty-valley farm jammed behind the subject, and the model gets
contradictory instructions.

**Keep `art_style` to these clauses only:**

- **Medium / technique** — "warm, cinematic semi-realistic illustration", "documentary
  realism with gentle painterly warmth", brushwork, line quality.
- **Palette** — the recurring colour family ("misty blue-white, pine greens, dawn-gold,
  terracotta earth").
- **Light / mood** — "soft golden highland light", "fresh, cold-country mood".
- **A short setting *flavour* clause** — one phrase evoking place ("the uplands of Phu
  Rua, Loei"), NOT an inventory of objects.
- **Negatives** — "no fantasy gloss, no anime/manga sheen, no glossy CGI, no text,
  letters, numbers, watermarks or logos."

**Do NOT put in `art_style`:** lists of objects/props (terraced fields, wooden houses,
pickups, temples, specific crops), specific characters, actions, weather events,
time-of-day *narrative*, or anything that describes *one particular picture*. All of
that belongs in the **per-shot** prompt, where it's supposed to vary shot to shot.

Litmus test: read `art_style` and ask "could this describe a close-up portrait, a wide
landscape, AND a still-life of one object equally well?" If yes, it's style. If it only
fits a landscape, you've written a scene — cut it back.

## Rule 2 — `appearance_en` is the face/consistency backbone

Each character/location/item entity carries `appearance_en`: a **timeless, plot-free
English physical description**. This is what keeps a face looking like the same person
across every chapter and render.

- **Physical only** — build, height, age look, hair, eyes, skin, habitual clothing,
  distinguishing marks. For locations: layout, materials, defining features.
- **No actions, no scene, no plot, no emotion-of-the-moment.** Not "smiling as she
  harvests" — just "a Thai woman in her 60s, thin, sun-weathered, salt-and-pepper hair
  in a low bun, sleeveless inner shirt under an old cotton cardigan, pha-thung sarong."
- **Effectively write-once.** Fill it when the entity first matters; then leave it
  alone. Rewriting it every chapter destroys the very consistency it exists for.
- **English**, even though the prose is Thai — it's the image model's language.

### Evolving a look over time — don't rewrite, version it

If a character's on-screen look genuinely changes at a story point (an injury/scar,
aging across a time-skip, a new signature outfit), that's a **character version**, not
an edit to the base `appearance_en`. Versions carry a `from_seq` (the chapter the new
look starts at) and their own portrait, and the reader picks the right one by chapter.
Adding/rendering versions is a studio action — as the author, note the change in
`author_memory` and tell the human; keep the base `appearance_en` stable.

## Rule 3 — write for the whole cast up front

At cold start, `define_entity` every main character and key location with a solid
`appearance_en` *before* they first appear in prose. An entity introduced in a chapter
with no `appearance_en` renders as a generic stand-in and drifts. Seed the look, then
write the scene.

## Quick checklist before you set these

- `art_style`: style/palette/mood/negatives only — no object inventory, no characters.
- `appearance_en`: timeless, physical, plot-free, English, one per entity, stable.
- A visible in-story look change → a character version + a note to the human, not a
  rewrite of `appearance_en`.
- Names in prose exactly match the glossary (see the main SKILL.md).
