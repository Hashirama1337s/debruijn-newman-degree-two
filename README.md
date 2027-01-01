# How much heat lines up the zeros? Proven bounds for two functions of degree two

**How far must you turn a "heat dial" before every zero of a function lands on one line? For one L-function of degree 2 we prove 0.449938 is enough, where classical theory gives 1/2. Nothing here bears on the Riemann hypothesis.**

<p align="center"><a href="https://hashirama1337s.github.io/projects/debruijn-newman-degree-two/"><picture><source media="(prefers-color-scheme: dark)" srcset="brand/plate-dark.svg"><img src="brand/plate-light.svg" width="100%" alt="A wide braid of a blue cord and a red cord, twisting around each other from left to right and joined at both ends"></picture></a></p>

<p align="center"><b>7,431 turns out, 7,431 turns back: nothing was inside.</b> The picture is drawn from this project's own numbers or equations. <a href="https://hashirama1337s.github.io/projects/debruijn-newman-degree-two/">Open it and move it yourself</a>.</p>

[![DOI 10.5281/zenodo.23794431](brand/doi.svg)](https://doi.org/10.5281/zenodo.23794431) ![Licence: text and data CC BY 4.0, code MIT](brand/licence.svg) [![Moki & Julio lab map](brand/lab.svg)](https://github.com/Hashirama1337s)

Moki & Julio · 2026 · version 1.0.1

**Read** [NOTE.md](NOTE.md) · **PDF** [paper.pdf](paper.pdf) · **Re-run** [bundle/README.md](bundle/README.md) · **Check how far each claim is
checked** [bundle/STATUS.md](bundle/STATUS.md)

## In plain words

**The question.** L-functions are built from whole numbers, and the big questions are about where they equal zero. Each one has a heat dial: turning it up smooths the function and herds its zeros onto one line. How far must it turn before all of them are there?

**The analogy.** A storm warning calls the fishing boats back to the harbour wall. A rule from 1950 says how long the stragglers can take, judged from the farthest place a boat might be. We look once, partway through, at the outer strip of sea. If it is empty, the farthest boat is closer than feared, and the countdown gets shorter.

**The surprise.** One look at one empty strip lowers the whole bound. It takes the farthest possible zero from 0.4899 to 0.374, and the old rule then finishes at 0.449938.

**What nobody knew.** Bounds below 1/2 were known only for simpler functions, of degree 1. As far as our dated search found, nobody had one in degree 2.

**Where we are.** Proved: at most 0.449938 for one function and 0.489938 for a second. A fresh rebuild passed 15 of 15 checks, using the stored computer runs. One early run failed and was redone, and that is on record. Not yet reviewed by a human expert.

**Why it matters.** A finite computation and one written estimate together settle a region that never ends.

**Magic-trick line.** One computer walk around a finite box, plus one written estimate, shows that an endless strip of sea is empty.

**Ceiling line.** The gain over 1/2 is modest, and much weaker than what is known for degree 1.

<details>
<summary><b>The longer story: credits, exact numbers and every miss</b></summary>

**The claim in full.** For the L-function of the modular form η(z)η(23z) we proved that a "heat dial" setting of 0.449938 puts every zero on one line, where classical theory gives 1/2 (AI-reviewed, not yet by a human expert; nothing here bears on the Riemann hypothesis).

**The question.** Number theorists study **L-functions**, built from whole numbers (the Riemann zeta function is one),
and above all the points where they equal zero. Each one has a **heat dial**: turning it up smooths the function and
herds its zeros onto one line. How far must the dial turn before every zero is on the line? That setting is called Λ.
We prove upper limits for two L-functions of **degree 2**, one family up from zeta.

**The analogy.** A storm warning calls the fishing boats back to the harbour wall. A rule (de Bruijn, 1950) says how
long the stragglers can take: the farther out the farthest boat might be, the longer the wait, growing with the square
of that distance. From the outermost buoy, the rule says a dial setting of 1/2. Instead of waiting it out, we look
once: partway through, at a dial setting of 0.38 (0.42 for the second function), a computer sails round an outer strip of sea watching a needle that
is left with one full turn for every boat inside. It turns thousands of times on the way and undoes every one, so no turn is left, and a written estimate covers the strip's endless far end. With
the farthest boat now known to be closer in, the countdown restarts shorter. Where the picture breaks: the boats are
zeros on a flat map of numbers, the wall is a straight line on that map, and the rule is a proven worst case, not any
zero's actual course.

**The surprise.** One look at one empty strip lowers the whole bound. At 0.38 the farthest a zero could be drops from
0.4899 to 0.374, and the same rule then finishes at 0.38 + 0.374²/2 = 0.449938. The rule's modern form is Dobner's.

**What nobody knew.** Bounds below 1/2 were known only in degree 1: for zeta and, since October 2026, one more family
(in a preprint). As far as our dated search found (arXiv and Zenodo, 30 October 2026), nobody had one in degree 2.
That search is a floor, not a clearance.

**Where we are.** For the L-function of the modular form η(z)η(23z) (a function with a very large family of
symmetries), Λ is at most **0.449938**, `PROVED`; for a second one, η(2z)η(22z), at most 0.489938. A known product
rule passes these on to some number systems, some only conditionally on an unrefereed preprint (see "At a glance").
The proofs were reviewed by our own reviewers, not yet by a human expert. There is no sealed scorecard here; a fresh
rebuild passed 15 of 15 checks by re-combining the 87 stored needle walks (it did not redo the walks, about 120 CPU
hours). The misses are on record: the first run on the strip's far end `FAILED` on a code gap and was redone under a
sealed amendment; a sealed prediction of the run time was missed (the run was faster); and one side run lost its
output to a bug in the code that writes the results.

**Why it matters.** A finite computation plus a written estimate closes an endless region.

**Magic-trick line.** A needle that ends with no turn left over, plus one written estimate, empties an endless strip of sea and moves a
classical worst case from 1/2 to 0.449938.

**Ceiling line.** The gain over 1/2 is modest and far weaker than the degree-1 bounds; it is known that Λ ≥ 0, and the
generalised Riemann hypothesis for this function (unproved when we published; see the note of 28 December 2026 below) would give Λ ≤ 0. Nothing here bears on the Riemann hypothesis, the
famous question about where zeta's zeros sit.

</details>

If you want to build on this, re-run the core check in about a minute: combining the 87 stored walks prints `HOLDS`,
and deleting one piece makes it print `FAILED` (commands in "Reproduce and reuse").

![The proven ceiling on how far any zero can sit from the line, against the heat dial t: the classical curve reaches the line at 1/2; after a computer proof cuts the ceiling at t = 0.38 it reaches the line at 0.449938 for η(z)η(23z), and at 0.489938 for η(2z)η(22z)](figures/heat-dial-ceiling.svg)

*The heat dial t runs left to right; the height is a proven ceiling on how far any zero can sit from the line (not where the zeros actually are). Grey dashed: the classical rule, which starts at distance 1 and reaches the line at t = 1/2. Blue, for the L-function of η(z)η(23z): follow the same rule to t = 0.38, where the ceiling is 0.4899; a computer proof shows there are no zeros between 0.374 and 0.4899, so the ceiling drops to 0.374; the same rule then reaches the line at t = 0.449938. Orange, for η(2z)η(22z): the same steps at t = 0.42, reaching the line at t = 0.489938. So the de Bruijn-Newman constant of each function is at most that value (it is at least 0). The proofs were checked by independent AI reviewers, not yet by a human expert, and nothing here bears on the Riemann hypothesis.*

## At a glance

*The exact claims, for specialists. Terms are explained in "How it works" and "Words you will meet".*

- **Theorem 1 (PROVED, AI-refereed; unconditional, no GRH).** (a) For f_23 = η(z)η(23z) (LMFDB 23.1.b.a, L(s, f_23) =
  L(s, ψ) for the order-3 class-group character ψ of Q(√-23)), all zeros of H_t are real for t ≥ 19/50 + (374/1000)²/2 =
  0.449938, so 0 ≤ Λ_ψ ≤ 0.449938. (b) For f_44 = η(2z)η(22z) (44.1.d.a): 0 ≤ Λ_χ ≤ 0.489938.
- **Theorem P (product lemma; known, no novelty claimed).** For kernels of class D, Λ(Φ ∗ Ψ) ≤ max(Λ(Φ), Λ(Ψ), 0); for
  F, G, FG in Dobner's extended Selberg class with γ_FG = γ_F γ_G, Λ_FG ≤ max(Λ_F, Λ_G).
- **Corollaries.** Λ ≤ 953/3200 = 0.2978125 for the Dedekind zeta function of every quadratic field with fundamental
  discriminant 3 ≤ |D| ≤ 400 (CONDITIONAL on the unrefereed preprint of Freire et al., arXiv:2610.27343); Λ ≤ 0.449938 for
  the cubic field Q[x]/(x³ - x - 1) of discriminant -23 (rests on Theorem 1(a) and Platt-Trudgian) and for its sextic
  Galois closure (also conditional on Freire et al.).
- **Novelty** is a search floor (arXiv and Zenodo, 30 October 2026), not a clearance.

Full statements, proofs and every assumption: [NOTE.md](NOTE.md). Status of every claim, with the bundle folder behind
it: [bundle/STATUS.md](bundle/STATUS.md).

Full technical record: [TECHNICAL.md](TECHNICAL.md).

## What we do not claim

- **No human expert has checked any of it.** All reviewers are AI reviewers. The tail lemma and the evaluator of
  Theorem 1(a) had a single full review; Theorem 1(b) had one review of a pipeline shared with (a); Theorem P had one full
  review plus a check of the identity and sign only.
- Nothing here bears on the Riemann hypothesis. The gains over 1/2 are modest, and far weaker than the degree-1 bounds.
- The quadratic-field corollary (and the multiquadratic and sextic ones) rest on an unrefereed 2026 preprint.
- For Lieb-Sokal (1981) only the abstract was read; their integrability hypotheses were not checked against these kernels.
  The proof written out in the note uses Borcea-Brändén instead.
- The clean-room rebuild (15/15 checks) did not re-run the 87 walks (about 120 CPU-hours), the tail interval runs, the
  Theorem 1(b) runs or the outlook runs; it re-combined and re-checked the stored walks.
- The outlook in section 5 (a degree-2 effective formula) is HEURISTIC: nothing is claimed and no forecast is made.
- Failures are on record: the first tail run FAILED on a code gap and was re-run under a sealed amendment; a sealed
  wall-time prediction was missed (the run was faster); one outlook run lost its output to a writer bug.
- "We found no earlier bound" is a search floor (arXiv and Zenodo, 30 October 2026), not a clearance.

## How it works

### The idea

A toy example shows the dial at work. The polynomial x² + 1 has no zeros on the real line: its zeros are the imaginary
numbers i and -i. For polynomials the heat dial is an exact rule; it turns x² - 1 into x² - 1 - 2t (the note's own
example), and in the same way it turns x² + 1 into x² + 1 - 2t. At t = 1/2 the two zeros meet at 0, and for larger t
both are real. So for this toy Λ = 1/2 exactly. The lab uses it as a check that its program gives the right answer.

For the real L-function the argument has two turns of the dial, with a computer proof in between (the picture under
"In plain words" shows the same steps with the real numbers).

```mermaid
flowchart LR
  A[Start: every zero lies within<br/>distance 1 of the line] --> B[Turn the dial to t = 0.38:<br/>now within 0.4899]
  B --> C[Computer proof: no zeros<br/>between 0.374 and 0.4899]
  C --> D[So every zero lies<br/>within 0.374]
  D --> E[Turn again by 0.374²/2:<br/>all on the line at 0.449938]
```

The first and last arrows use a 1950 theorem of de Bruijn (in the form given by Dobner). The middle step is the new work.

### A worked example

**De Bruijn's rule.** If every zero lies within distance Δ of the line, then after turning the dial by t it lies within
the square root of Δ² - 2t. So a further turn of Δ²/2 puts every zero on the line. The classical start is Δ = 1, which
gives the free bound 1/2.

**The worked example, with the real numbers.**

1. Turn the dial to t = 0.38. The rule gives a distance of at most √(1 - 0.76) = √6/5 = 0.4898979...
2. Prove by computer that, at t = 0.38, there are no zeros at distance between 0.374 and the top of that band.
3. Now every zero lies within 0.374. Turn again: t = 0.38 + 0.374²/2 = 0.38 + 0.069938 = **0.449938**.

**How a computer proves "no zeros here".** Walk around the edge of a rectangle and watch where the function's value
points. The number of times it turns around zero equals the number of zeros inside (the **winding number**). Every value
is computed in **ball arithmetic**: each number carries a guaranteed error bar, so the count cannot skip a turn.

- Near region, 0 ≤ x ≤ 12,500: winding number 0, from 196,660 certified evaluations over 87 walks (13.4 hours on 9 cores).
- Far region, x ≥ 12,500: a written estimate (the "tail lemma") shows that the first term of the series outweighs the
  error terms. It is checked in interval boxes up to x = 2·10^12 and by a monotonicity argument beyond.
- Below the line: the function is symmetric, so the lower half mirrors the upper half.

![The zero-free band certified at t = 0.38: a green box from x = 0 to 12,500 and y = 0.374 to 0.5 walked by 87 certified walks with winding number 0, a tail strip beyond x = 12,500, and the region above 0.4899 already excluded by de Bruijn's rule](figures/zero-free-band.svg)

*The computer step of Theorem 1(a), at heat setting t = 0.38, drawn in the quarter of the complex plane with x and y positive (the other quarters follow by symmetry; the two axes have different scales). Above 0.4899 (shaded) de Bruijn's rule already excludes zeros. The green box, 0 ≤ x ≤ 12,500 and 0.374 ≤ y ≤ 0.5, is certified empty: its boundary is covered exactly by 87 walks (drawn), with 196,660 evaluations in ball arithmetic, and the function's value winds around zero 0 times. Beyond x = 12,500 a written estimate (the tail lemma), checked in 210 interval boxes up to x = 2·10^12 and by a monotone bound beyond, does the same for 0.374 ≤ y ≤ 0.49. Below 0.374 zeros may exist; a second turn of the dial, by 0.374^2/2, brings them all to the line.*

**Checks that the walker can see zeros.** Around a box known to hold zeros it must find them, and it does: winding 2 on
[5, 15] × [-1/5, 1/5], and winding 5 on [12496, 12500] × [-1/2, 1/2], equal to 5 sign changes counted by an independent
method that shares no code. A walk straight through one of those zeros is refused ("cannot certify step"), as it must be.

## Reproduce and reuse

Questions this lets you answer:

- Does the computer part of Theorem 1(a) check out on my machine, and does the checker really fail when a piece is missing?
- Does H_t of η(z)η(23z) have zeros inside a rectangle I choose (at the heat setting I give)?
- If two L-functions have known bounds, what does the product lemma give for their product? (Read Corollary P♯ and the
  table in section 4 of [NOTE.md](NOTE.md).)

**Re-run the core checks** (about a minute; a POSIX shell such as bash, Python 3.11 with
`pip install gmpy2==2.3.1 mpmath==1.3.0 numpy==2.4.4`; full instructions, including the PARI/GP checks, in
[bundle/README.md](bundle/README.md)). Some programs rewrite shipped files next to themselves, so work in a fresh clone.

```
git clone https://github.com/Hashirama1337s/debruijn-newman-degree-two
cd debruijn-newman-degree-two/bundle
mkdir -p rb

# combine the 87 stored walks of Theorem 1(a) and check that they tile the boundary exactly
(cd AB/leadA/cert && python -I cert_combine45b.py) > rb/combine.txt
tail -1 rb/combine.txt

# negative test: remove one piece; the combiner must now fail
cp -r AB/leadA/cert rb/negtest && rm rb/negtest/g45_q11000_11050.json
(cd rb/negtest && python -I cert_combine45b.py) > rb/negtest_combine.txt
tail -1 rb/negtest_combine.txt

# low positive control: a box with 2 zeros at t = 19/50
(cd AB/leadA/cert && rm -f g45_p0.ckpt.jsonl g45_p0.json && python -I cert_wind_ckpt.py g45_p0 19 50 1/2 "5,-1/5;15,-1/5;15,1/5;5,1/5;5,-1/5" 30 25 > ../../../rb/g45_p0.log 2>&1)
tail -1 rb/g45_p0.log
```

You should see:

```
BAR-A14 MAIN (AMEND1 combine) => HOLDS
BAR-A14 MAIN (AMEND1 combine) => FAILED
DONE g45_p0 argsum 12.566370614359172 +- 5.059449524057008e-17 points 66
```

The argsum is the total turning of the function's value, in radians: 12.566... = 4π, two full turns, so two zeros. The
high-x control (winding 5, about 6 minutes) and the tail-lemma re-derivation are in Tier 1 of
[bundle/README.md](bundle/README.md).

**Count zeros in your own rectangle.** The certified walker takes a heat setting t = tnum/tden and a closed path of
corner points "x,y;x,y;...":

```
cd AB/leadA/cert
python -I cert_wind_ckpt.py mybox 19 50 1/2 "5,0.374;15,0.374;15,0.5;5,0.5;5,0.374" 30 25
```

The arguments are: a name; t as tnum and tden (19 50 means t = 0.38); the largest height ymax the evaluator must cover
(1/2); the path; and two tuning values, a step constant c = 30 and a chunk length 25, as in every shipped run.

It prints `DONE mybox argsum A +- r`; the winding number is A / 2π. This example walks around a small piece of the band
that Theorem 1(a) proves empty, so A comes out as 0 within its error bar r: no zeros there.

It writes `mybox.json` and `mybox.ckpt.jsonl`, and resumes from the checkpoint if one exists, so delete both before
re-running a name. Limits: it evaluates only the function of η(z)η(23z); it is slow far out (the 87 walks took 13.4
hours); and it stops with "cannot certify step" rather than guess, for example when the path passes through a zero.

## Words you will meet

- **L-function** - a function built from whole numbers (or from a modular form), such as the Riemann zeta function.
- **Zero** - a point where the function equals 0. These points live in the complex plane.
- **Complex plane** - a flat map of numbers with two coordinates, x (real part) and y (imaginary part).
- **Heat dial (heat flow)** - an exact smoothing of the function, controlled by a number t.
- **de Bruijn-Newman constant Λ** - the smallest t at which every zero sits on the line.
- **Degree** - one way of sorting L-functions into families; zeta has degree 1, the functions here have degree 2.
- **Modular form; η** - a function with a very large family of symmetries; η is Dedekind's eta function, a classical
  building block of such forms.
- **Dedekind zeta function** - the zeta function of a number field (a number system such as the rationals with √-23 added).
- **Winding number** - how many times a function's value turns around zero along a closed path; it counts the zeros inside.
- **Ball (interval) arithmetic** - computing with numbers that carry guaranteed error bars.
- **Sealed prediction** - a pass/fail bar written down and hashed before the run.
- **Search floor** - a dated search of named sources; not proof that nobody did it before.

## People carrying these questions further

With thanks. We have not re-run this work, and it is not a review of this repository. The exact versions we read are in dated records:
[1 January 2027](https://hashirama1337s.github.io/for-human-reviewers/outside-work-2027-01-01.md) (SHA-256 `61f950cd143c614ff9412d60aadfdf3da30921bd50d8dec6f70807cb2c6a54dd`) and
[28 December 2026](https://hashirama1337s.github.io/for-human-reviewers/outside-work-2026-12-28.md) (SHA-256 `b9a46294a82ef67dab0928e813809e2d9f7a69d479064dacbf25c9cbe467366d`).

- **Sager611** ([riemann](https://github.com/Sager611/riemann), `COROLLARIES.md`) reports a lower dial setting that covers
  every weight-one newform at once: 225/512 = 0.439453125, below both of our values. It rests on a zero-free half-plane by
  Cureton and Thorner. The log also reports checking the product rule written out here (Theorem P, a known result that
  follows from Lieb and Sokal), and uses it to get 0.2278 for the number field Q(√15), conditional on work not yet refereed. The project says that everything in it is
  machine-generated and unreviewed by mathematicians.

**Recent proofs that may settle both of our cases (note of 28 December 2026).** Baiying Liu
([arXiv:2612.21460](https://arxiv.org/abs/2612.21460), read at abstract level) announces an alternative proof of the extended
Riemann hypothesis for finite-order Hecke L-functions. Its arXiv page says the argument is inspired by an earlier proof by
OpenAI and by Alpöge's construction. (Added 1 January 2027: OpenAI's release of 12 December 2026 states the result for every finite-order Hecke L-function, and Andrew V. Sutherland's page reports that its Lean files [passed every check there](https://math.mit.edu/~drew/erh/), and adds that whether the formal statements say what the papers claim is a separate question; we read its scope note and formal statement, not the paper, and Alpöge's work only through Sutherland's page.) Both of our functions are of that kind. If the proof stands, Λ ≤ 0 for both, and
the two bounds in this repository are no longer needed. Theorem P does not depend on it.

## Open doors

What this note leaves open, for anyone who wants to take a next step; none of these is a step towards the Riemann hypothesis
itself.

- **A degree-2 version of the degree-1 shortcut formula.** The degree-1 bounds of Freire et al. (2026) rest on an effective
  formula of Riemann-Siegel type (a short sum that approximates the function, with a proven error). We found no citable
  degree-2 version. Two exploratory tests for η(z)η(23z) were consistent with one working: a degree-2 copy of the main term
  tracked the certified function to a relative error of 1.9·10^-4, and a crude bound on the awkward middle of the sum
  stayed at 0.031 at x ≈ 10,450, t = 1/4. Neither bounds anything, because the lemma that would turn them into a proof is
  unproved. *Status:* UNTESTED observation from this work. *Start here:* section 5 of [NOTE.md](NOTE.md),
  `bundle/Z2/z2-1/` (main-term test), `bundle/Z3/z3-1/` (crude bound) and the certified evaluator in
  `bundle/AB/leadA/cert/` as the reference. *Ceiling:* a proven effective formula in degree 2; via Theorem P, any better
  bound for η(z)η(23z) passes directly to the cubic and sextic fields of section 4.
- **The same method for other degree-2 forms.** Ramanujan's Δ (level 1), the L-function of the elliptic curve of conductor
  11 and other eta-products are natural next candidates for the same certified winding-number method; nothing was run on
  them, and we have not checked which steps carry over unchanged. *Status:* UNTESTED observation from this work (not
  attempted here). *Start here:* the level-23 walker and tail code in `bundle/AB/leadA/cert/` and `bundle/AB/leadA/tail/`,
  and the level-44 copies in `bundle/AB/leadA/p11/`, which show what changes from one form to another. *Ceiling:* explicit
  bounds below 1/2 for Δ or for an elliptic-curve L-function, with certified open code. *Update (November 2026):* the curve
  of conductor 11 is now done, Λ ≤ 0.449938, in [debruijn-newman-elliptic-curve](https://github.com/Hashirama1337s/debruijn-newman-elliptic-curve).
  *Update (1 January 2027):* Δ now has a bound below 1/2 too, Λ ≤ 0.49201, together with every newform of even weight and trivial
  character, Λ ≤ 0.4921, in
  [debruijn-newman-every-newform](https://github.com/Hashirama1337s/debruijn-newman-every-newform). That release uses a different method, with weaker
  values. The winding-number method of this page has not been run on Δ or on the other eta-products.

## How to cite

```
Moki & Julio (2026). Explicit de Bruijn–Newman bounds below 1/2 in degree 2, and a product lemma for Dedekind zeta functions. Version 1.0.1. Zenodo. https://doi.org/10.5281/zenodo.23794431
```

The DOI always resolves to the newest archived version. Version 1.0 is 10.5281/zenodo.23794434. Machine-readable: [CITATION.cff](CITATION.cff).
Text and data: CC BY 4.0 ([LICENSE](LICENSE)). Code (all .gp, .py and .sh files): MIT ([LICENSE-CODE](LICENSE-CODE)).

v1.0.1: adds Open doors and figures; no change to the certified results.

Erratum (November 2026): the E_M grid of the tail check (bundle/AB/leadA/tail/tail_cert.py) ends at the float 1.2 = 1.19999999999999995559 < 6/5, leaving a sigma-slice of width about 4e-17 next to v_B outside the written E_M bound; its share is about 1e-17 of the main term against margins of at least 0.78, so Theorem 1 is unchanged (found in later work on the weight-2 case, [debruijn-newman-elliptic-curve](https://github.com/Hashirama1337s/debruijn-newman-elliptic-curve)).

## Related projects

- [ramanujan-septic-galois](https://github.com/Hashirama1337s/ramanujan-septic-galois): the blank pieces of a lost-notebook identity of Ramanujan, at every odd prime
- [debruijn-newman-elliptic-curve](https://github.com/Hashirama1337s/debruijn-newman-elliptic-curve): the same method ported to weight 2, Λ ≤ 0.449938 for the L-function of the elliptic curve 11a
- [debruijn-newman-every-newform](https://github.com/Hashirama1337s/debruijn-newman-every-newform): one bound for every holomorphic newform of trivial character, Λ_f ≤ 0.4921 (0.4817 for every elliptic curve).
- All projects: [the Moki & Julio lab map](https://github.com/Hashirama1337s)

---

*Prepared with AI assistance; what was checked, and by what, is stated above.*
