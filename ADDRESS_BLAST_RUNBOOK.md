# Address-blast runbook (operator procedure)

How to mint per-guest RSVP/address links from the guest list, hand them out,
and track responses. This is the PROCEDURE doc — the feature spec lives in
`GUEST_TRACKING_BRIEF.md`. **Secrets never go in this repo** (it is public):
`DATABASE_URL` and the admin key live in each operator's own secrets storage.

## Inputs

- `guests.csv` — NAMES ONLY, one row per guest/household. **Never commit it**
  (real names/phones are private; keep it outside the repo, e.g. a personal
  secrets folder). The import accepts a names-only list; phones are not used —
  guests are texted manually from the couple's own phones.

## Minting links (run ONCE)

```
bun scripts/import_guests.mjs --sync
```

Hard rules — each of these has bitten us before:

1. **Both env vars are required**: `SITE_URL=https://thedavilaswedding.parallel5.com`
   and `DATABASE_URL`. Use the full `https://` site URL so generated links are
   correct.
2. **The `bun` runtime is required** — `node` dies with `ERR_MODULE_NOT_FOUND`
   (the db module imports the `bun` package).
3. **Run the import exactly ONCE per guest set.** Re-running mints NEW tokens,
   which silently breaks every link already texted to guests. There is no
   un-do; if you re-run, you must re-text every guest their new link.
4. The script writes `guest_tokens.csv` into the **repo root** — move it out
   (secrets folder) immediately. The repo is public and gitignored, but don't
   leave it lying in the working tree either.
5. A failed run can still leave a `guest_tokens.csv` behind (it writes the CSV
   before the sync step). If the first attempt fails, DELETE that CSV before
   re-running — a stale file handed to the couple = dead links texted to real
   guests (this actually happened in round 1).
6. When sharing links with the couple, regenerate from the CURRENT data only:
   the last-run CSV or a fresh DB query of `guest_tokens`. Never forward an
   older copy of the CSV.

Output row format: `name,who,token,link,message` — `message` is the
ready-to-send SMS text for that guest (send it as-is).

## Tracking responses

- `GET /api/addresses.csv` with the admin bearer key — address submissions,
  joined with `texted_by`.
- `GET /api/guests` (admin) — every token with `texted_by` + `responded`
  status. Cross-reference against `guest_tokens.csv` to see who still needs a
  text or a nudge.
- RSVP responses: `GET /api/rsvps.csv` (admin).

## Current test state (round 2, 2026-11-22)

- Round 1 links were stale (stale-CSV handout, rule 5) — dead, ignore.
- Round 2 test tokens: Zach `gr62ejde`, Kendra `m2uvnzvb` (both validated).
  Before the REAL blast: confirm both test submissions landed
  (`/api/guests` → `responded:true`), then decide keep-or-wipe the test rows.
- The live `guest_tokens` table currently holds ONLY these test rows. The real
  import runs once when the final `guests.csv` is ready.
