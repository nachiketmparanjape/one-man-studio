# Studio standard: UI unslop (critic rubric + gate pass)

> **Purpose:** REFERENCE — the checklist that keeps AI-generated UI from looking AI-generated: the critic's rubric for design review, and the 2-minute pass in the verifier gate for any cut that touches UI.
> **Earns its place if:** a shipped screen has no filler badges, no vague headline, no weak CTA — and the critic's rounds catch them before the founder's phone does.
> **Owner:** Bramble. **Status:** living.
> **Last verified:** 2026-11-07.
> **Source:** Charles Liu, "20 Ways to Unslop AI Designs (in under 40 seconds)", Instagram/Facebook, 2026-11-07. Adopted 2026-11-07 by founder decision.
> **Companion (diagnostic only, not rules):** the same author's "20 AI Design Slop Indicators" (2026-11-03) lists tells — tags & pills, excessive italics, Instrument Serif, gradient backgrounds, bordered containers, ALL CAPS subtitles. Those are taste calls, not violations: good design uses gradients and bordered containers. Only the 20 ways below are the checklist.

## The checklist

Run it against every changed screen, top to bottom. Each item is a Before → After: name the violation, show the fix.

### 1. Cut the fluff
- Delete filler badges ("NEW", "AI-powered", version pills) unless the badge changes a decision.
- Drop redundant labels (a label that repeats what the control already says).
- Unitalicize random words in headers — italics earn their place or go.
- Remove embellishments and decorations that carry no information (squiggles, ASCII art, dithered fills, ornamental dividers).

### 2. Typography & hierarchy
- Monospace only where it means something (code, data, IDs) — never as a body font.
- Headlines specific, not vague: "Cited answers from papers", not "Curiosity, meet clarity". A headline must say what the thing does.
- Text contrast: body text must read at a glance on the real background, not just in the design tool.
- Wrap headlines properly — no orphaned single word on the last line, no mid-phrase break that changes the meaning.
- Tabular numerals for aligned numbers (prices, stats, tables) so columns line up.

### 3. Layout & structure
- One consistent design system per product — same spacing scale, same radii, same button styles on every screen.
- Enlarge the main feature so it is the visual focus; everything else gets out of its way.
- Group related elements with clear spacing; unrelated groups get more air, not a divider.
- Align by eye, not just by pixel grid — optical alignment beats mathematical alignment on real screens.

### 4. Product clarity
- Show the actual product UI instead of abstract graphics: the real screen, the real data, the real state — not a hero illustration of the idea.

### 5. Interaction & feedback
- Emphasize the primary CTA — one obvious next action per screen, visually dominant.
- One subtle accent color for key actions; everything else stays neutral.
- Icons consistent in style (one set, one weight, one size system) across the screen.
- Loading states for every async action — no dead tap, no silent wait.
- Animate useful feedback: button press states, success confirmations, count roll-ups. Motion must confirm something happened, not decorate.

### 6. Technical details
- Inner corner radius = outer corner radius minus padding. A card with 16px outer radius and 12px padding gets a 4px inner radius — concentric corners, every time.

## The critic loop

When Bramble critiques a design file, the critique runs this rubric in rounds until robust (founder instruction, 2026-10-21):
- Each round names every violation found, with its Before → After, and fixes it.
- Rounds continue until a full pass finds nothing — or the founder explicitly overrules an item for that screen, which is recorded, not silently skipped.
- The rubric is a checklist, not gospel: an item the design genuinely needs (e.g. a badge that changes a decision) stays, with the reason stated.

## The gate pass

For any cut that touches UI, the verifier gate includes a 2-minute unslop pass over the changed screens: run the checklist, fix what it catches, and report which items were checked. The pass is part of `testing.md`'s verifier-gate checklist. It never replaces the founder's phone test — it is what keeps slop from reaching the phone in the first place.
