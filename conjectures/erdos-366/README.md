# Erdős #366 — a 2-full n with n+1 3-full (Erdős, 1976)

Are there any 2-full n such that n+1 is 3-full? (n is 2-full — powerful — if
p | n implies p² | n; n+1 is 3-full if p | n+1 implies p³ | n+1.) Erdős
[Er76d, p.31; ErGr80, p.68]. Both known near-misses run in the *reversed*
order — 8 = 2³ is 3-full with 9 = 3² 2-full, and Golomb's 12167 = 23³ with
12168 = 2³·3²·13² — so the question as literally stated has **zero** known
examples, and by OEIS A060355 no consecutive powerful pair of any kind exists
in (12168, 10²²]. The fault line for a session: the witness is a single
integer pair checkable by factorization in milliseconds, the 3-full side is
enumerable in O(X^{1/3}) — ~10⁸ values to 10²⁴, measured at roughly 2
CPU-hours in the 2026-08-09 scoping — and even a miss moves the certified
census frontier 10²² → 10²⁴.

**Status:** active
**Sessions:** none yet (scaffolded 2026-08-12; selection rationale in the
workspace research note `docs/research/2026-08-12-ai-tractable-conjectures.md`,
outside this repository)

## Results

| Claim | Label | Where |
|---|---|---|
| *none yet* | | |

See [`NOTE.md`](NOTE.md) for statements and proofs, [`WRITEUP.md`](WRITEUP.md)
for the session narrative including what failed. (Neither exists yet — this
directory is a pre-session scaffold.)

## Scripts

| file | what it does | cost | headline output |
|---|---|---|---|
| *none yet* | | | |

Run from inside this directory:

```bash
cd conjectures/erdos-366 && python3 <script>.py
```

## Data and certificates

| file | produced by | what it is |
|---|---|---|
| *none yet* | | |

## Known defects and open threads

- No computation has been run yet. Planned attack: enumerate 3-full m ≤ 10²⁴
  (O(X^{1/3}) ≈ 10⁸ values), test m±1 for 2-fullness in exact integer
  arithmetic; positive control battery = the 39 known A060355 terms below
  10²² (Donovan Johnson's b-file) reproduced before any new claim;
  dual-implementation agreement on the 3-full enumeration.
- The `powerful-progressions` directory (2026-08-05 session) holds adjacent
  sieving machinery for powerful numbers; per repo rules it cannot be
  imported sideways — anything reused moves to `tools/` first or gets
  reimplemented here.

## Prior work

Verified against primary sources on 2026-08-12:

- **erdosproblems.com/366** (page last edited 2026-07-16, status
  `verifiable`): records (8,9), Golomb's (12167, 12168) [Go70], and the
  A060355 bound 10²².
- **Conditional results only.** Turturean (discussion thread, 2026-04-14,
  AI-assisted; incorporated into the page text): abc implies only finitely
  many examples; Sothanaphan notes it "could be folklore", citing
  Aktaş–Murty. A claimed *partial, conditional* proof (proof-claims thread,
  fefemath/"Theofil Xeff", 2026-07-22, AI-assisted, claimed Lean-verified):
  assuming Baker's *explicit* abc conjecture, any example has
  n < 10^16136778163 — the submission itself states "This does not solve
  the problem." The unconditional question is untouched.
- **No resolving literature.** arXiv 2025–26 nearest misses, none on this
  question: arXiv:2507.16828 (triplets around cubes), arXiv:2503.21485
  (three consecutive powerful), arXiv:2605.06697 (APs of consecutive
  powerful). The Gemini Erdős sweep (arXiv:2601.22401) does not list #366.
- **OEIS A060355** (consecutive powerful pairs): 39 terms below 10²²,
  b-file by Donovan Johnson — the positive control set and the census to
  extend.
