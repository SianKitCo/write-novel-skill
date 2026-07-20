# Planning & steering docs — `author_brief`, `outline_md`, `style_guide`

Three novel-level documents steer a long story and are **re-read on every
`get_context`**, so a novel stays on-arc and in-voice over hundreds of chapters. They
answer three different questions — keep them distinct, don't blur one into another:

| Doc | Tool | Answers | Changes… |
|---|---|---|---|
| `author_brief` | `set_brief` | **what the story IS** | rarely (it's the anchor) |
| `outline_md` | `set_outline` | **what HAPPENS** | often (living beat-sheet) |
| `style_guide` | `set_style` | **HOW it's told** | rarely (voice contract) |

(Distinct again from `author_memory`, which is your private *working notes* — see
SKILL.md — and from the auto *story-so-far*, which the pipeline generates.)

## `author_brief` — the standing steer

The durable premise. Short, high-level, stable — the thing you re-read to remember what
you're really writing. Include:

- **Premise / logline** — the story in a sentence or two.
- **Genre & tone** — and the *feel* you're going for.
- **Audience** — who it's for.
- **Core themes** — what it's *about* underneath the plot.
- **Hard constraints** — the non-negotiables (setting era, canon rules, content limits,
  a recurring device). These are the guardrails you must not drift past.

Keep it tight. If it grows into a plot summary, you're leaking `outline_md` material into
it. Update it only when the fundamental nature of the story genuinely shifts.

## `outline_md` — the living beat-sheet

The plan of *what happens*, maintained as the story grows. This is where you keep the
story from sagging or drifting. Structure it as markdown:

- **Arcs / books** — the big movements, each with its dramatic question and payoff.
- **Per-chapter one-liners** — one line per planned chapter: the beat it must hit.
- **Setups & payoffs** — plant → pay off. Track the guns you've planted so they go off.
- **Escalation ladder** — each arc should raise the stakes over the last; note how.

Treat it as *living*: after writing a chapter, reconcile the outline — mark what's done,
adjust upcoming beats, add beats you've newly set up. Re-read it before each chapter and
write **to** the next beat, not wherever the pen wanders. A serial dies from a saggy
middle; the outline is your defence.

## `style_guide` — the voice contract

*How* the story is told — so the prose voice stays constant even across sessions and
context resets. Be concrete, not vague ("literary" says nothing). Specify:

- **POV & person** — e.g. third-limited on the protagonist; past tense.
- **Narrative distance & tone** — intimate vs. observational; wry, earnest, sombre.
- **Diction & register** — vocabulary level; the two-register split (literary narration
  vs. characters' colloquial/regional speech), if the setting calls for it.
- **Pacing & paragraphing** — sentence-rhythm habits; how scenes open and close.
- **Dos & don'ts** — concrete rules ("dialogue-forward; no narrated feelings; no Thai
  numerals") and ideally a **one- or two-sentence sample** of the target voice to anchor
  it.

Update it rarely — a changing voice mid-novel reads as a mistake. When you *do* refine
it, make sure the change is deliberate and applied consistently going forward.

## Cold-start order

At a new novel: rough `author_brief` first (what it is) → `style_guide` (how it sounds)
→ `outline_md` (at least Arc 1 beat-by-beat) → `define_entity` the main cast/locations
with `appearance_en` → write chapter 1. Then maintain `outline_md` and `author_memory`
as you go.
