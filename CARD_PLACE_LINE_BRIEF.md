# Brief: gallery proposal card — replace quip with place line

Owner picked **Option 1 (place line)** on the 2026-12-02 mockup round.
Replace the cheesy quip "The rooftop, the ring, the yes" with the factual
place line everywhere it appears. NOTHING else changes.

## Exact edits (4 occurrences, 2 files)

### 1. pages/gallery.html (~line 159, the proposal card subtitle)

```
- <p>The rooftop, the ring, the yes</p>
+ <p>Ponce City Market · Atlanta</p>
```

### 2. pages/gallery-proposal.html (3 meta tags: description, og:description,

twitter:description — lines ~13, ~19, ~37)

```
- content="The rooftop, the ring, the yes — Kendra & Nando's proposal at Ponce City Market."
+ content="Kendra & Nando's proposal at Ponce City Market in Atlanta."
```

All three meta tags get the SAME new sentence. Do not touch og:title /
twitter:title (they don't contain the quip).

## Constraints

- Do not modify any other file, style, or markup.
- The middle dot `·` in the card line is intentional (U+00B7).
- Verify with `bun run build` (bun is NOT on bash PATH — absolute path
  `C:/Users/glyph.DESKTOP-F8K8CPE/.bun/bin/bun.exe`). Build must pass with
  the standard invariant line (101 restored / 34 absolutized).
- Do NOT run the dev server on port 3000 (occupied).
- Commit on this branch with message:
  `content: proposal card place line (replaces quip)` — push the branch,
  NEVER merge to main, NEVER deploy.
