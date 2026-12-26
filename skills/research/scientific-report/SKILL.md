---
name: scientific-report
description: Write a physics fitting report — a model fitted to measurements across a sample series (e.g. Co/Ru/Co MOKE + MR + FMR + spin-diode vs Ru thickness), usually produced by /autoresearch. Use when the user asks to write up, report, or update the results of a fit or compare hypotheses.
---

# Scientific report (physics fitting)

## When to use

Results of a model fit must be presented: a physical model, one or more measurement types, a sample series (thickness, temperature, angle…), competing hypotheses. Typical source: an `/autoresearch` run. Not for literature notes (/note) or running fits (/autoresearch).

Reference case: Pt/Co/Ru/Co, Ru wedge 0.05–1.48 nm, coupled macrospins (J1, J2, Ku, easy axis) fitted to polar MOKE, MR, FMR dispersion and VDC lineshapes; DMI vs no-DMI hypotheses.

## Inputs

Read everything before writing:
- Run dirs `autoresearch/*/`. List every file first; names and nesting vary between runs:
  - all `*.tsv` (e.g. `fit-results-fmr.tsv`, `round2-ild.tsv`) and everything in `results/`, at any depth
  - fit scripts, and all figures under `output/` and `results/`, at any depth
  - `handoff.json`, `evals-summary.md` and earlier `REPORT*` files, if present; often absent, so never rely on them alone
  - Several rounds or archived results for one fit → say which one the report uses and why.
- Raw data and the experimentalist's notes (file conventions, what was measured where, bad runs).
- Previous reports of this session — needed for model deviations (§2) and comparisons.

Every number traces to a file or script output. Not in a file → not in the report.

## One report per model

- **Significant model change** (new physical term, new coupling form, different measurement model) → **new report** (new doc tab / new file).
- **Same model**, different parameters / constraints / hypotheses → **same report**, one Findings subsection per variant (§3).
- Claude Docs connector available → a doc tab per report. Otherwise `REPORT-<short-name>.md` next to the results, figures beside it.
- Amending a report (clarification, user answer to §6) → edit in place, add `**Update (<date>):** <what changed>` where it changed, @-mention the user.

## Structure (fixed — diagram + six sections, this order)

```
# <System>: <what this experiment tests>
<date> · <author>
<libraries,simulation-packages used>

## 0. Model at a glance   (diagram)
## 1. Hypotheses
## 2. Model
## 3. Findings
### 3.1 <H1 label>: <one-line description>
### 3.2 <H2 label>: ...
## 4. Comparison
## 5. Limitations and open questions
## 6. Assumptions and possible contradictions
```

### 0. Model at a glance

First thing in the report, before any text: one scientific schematic of the model and how this experiment changes it. A reader must see what is modelled and what H0, H1… vary without reading further.

Must show:
- **Physical system**: the stack / sample as layers or blocks (e.g. Pt | Co₁ | Ru(t) | Co₂), with the control variable marked (t_Ru wedge).
- **Model objects and couplings**: e.g. macrospins m₁, m₂, coupling J1/J2 between them, anisotropy Ku with easy axis per layer, external field H, current j, rf drive, torques (DL/FL) and which layer they act on.
- **Measurement geometry**: field and current directions with angles (e.g. j at 40° to H), which observable each measurement reads (MOKE → m_z, MR/VDC → m·j, FMR → resonance).
- **What each hypothesis changes**: the tested term drawn in a distinct colour or dashed, labelled with its hypothesis label (H1: D·(m₁ × m₂) between layers; H2: H_DMI on Co₁ only). Baseline elements in neutral colour.
- **Fixed / shared / free**: marked on the parameters (legend or symbol), consistent with §2 and §3.
- One-sentence caption: what the diagram shows and the key change under test.

How:
- Claude Docs → a drawn widget diagram (`topic.diagram`). Otherwise SVG/PNG next to the report (matplotlib, TikZ or hand-written SVG), embedded at the top.
- Only elements that exist in the implemented model. No decorative physics that the code does not simulate.
- Same symbols and labels as §1–§3. Readable in light and dark themes.
- Model significantly changed → new report, new diagram. Hypothesis added later → update the diagram, not just the text.

### 1. Hypotheses

The key ask of the experiment: what specific variation is tackled. Full, not a one-liner.

| Label | Hypothesis | What changes vs baseline | How it is tested (data, observable, success criterion) |
|---|---|---|---|
| H0 | baseline, e.g. no DMI | — | joint fit of MOKE, MR, FMR, VDC; per-dataset error |
| H1 | interlayer DMI along z | + D·(m1 × m2) per thickness | same data; gain vs H0 at equal budget; D smooth in t_Ru |

Labels H0, H1… are used verbatim in every later section.

### 2. Model

Only what this experiment adds or changes — not the whole standard model.
- One line naming the base model (e.g. "two coupled macrospins, as in <previous report>").
- The tested term(s) in detail: equation (display LaTeX), every symbol defined with unit and bounds, which layer it acts on, how it enters energy/field/torque/signal. E.g. for DMI: how it was implemented, not how the macrospin was.
- **Implementation quirks**: non-standard library code, custom implementations, workarounds, bugs found and fixed (name the file/function/commit).
- **Deviations from earlier experiments in this session**: what differs and why.

### 3. Findings

One subsection per hypothesis / parameter tweak / model variant, each mapped to a label from §1. **Every subsection uses the identical layout** so subsections compare at a glance:

```
### 3.k Hk: <description>
**Tests:** Hk from §1.
**Changed vs H0:** <exactly what differs — term added, constraint, bound, data subset>.
**Assumed / fixed:** <parameters held fixed with values + units, shared parameters + form>.

<Result in 1–2 sentences with numbers.>

<Figures: complete fitting series — every measurement type, every sample, data vs fit.
 Same panel layout, axes and sample order in every subsection.>

| Sample (t_Ru, nm) | J1 (mJ/m²) | J2 (mJ/m²) | Ku1 | Ku2 | θ1 | φ1 | θ2 | φ2 | <tested param> | ... |
<Same columns in every subsection; tested parameter column shows "—" where not in this hypothesis.>

<Parameters vs control variable figure, same axes in every subsection.>

**Fit quality:** | Dataset | Mean error | Typical (→ score 1) |
```

Rules:
- **Repeat** graphs and parameter tables for every variant. Never "same as above" or "only the changed panel".
- No measurement at a sample (or nearest > tolerance, e.g. 0.05 nm) → blank panel with a note. Never pair data and simulation from different samples silently.
- Fitted values with odd signs or sizes are flagged in the text.

### 4. Comparison

- One table, all hypotheses as rows: score per dataset, number of free parameters, physical plausibility (smooth trend? sign flips? matches literature?).
- Which fits best and why. Best score ≠ best answer: a fit with lower error but unphysical parameters is not recommended — say so.
- Extra parameters are compared at equal optimiser budget. Small gain + scattered values = noise absorbed, not evidence.
- Caveats on the recommendation.

### 5. Limitations and open questions

- Conditions under which each hypothesis holds: model approximations (macrospin, uniform states), calibrations taken as given, effective vs physical parameters, weakly constrained parameters, features not reproduced.
- What the measurements cannot see (e.g. intralayer DMI in uniform-state data) → "no evidence" is not evidence of absence; name the measurement that could tell.
- Literature comparison of key fitted quantities, sources tagged *opened* / *snippet* / *from memory*.
- Questions for the user / experimentalist, each with why the answer matters.

### 6. Assumptions and possible contradictions

Bullets. Critical assumptions and places where the work may not match what was asked:
- "You asked for X; I took it as X′ and implemented <how>. If you meant X, <what changes>."
- Interpretation choices made without asking (geometry, angles, which data counted, tolerances).
- Anything from the prompt not done, done differently, or contradicted by the data.

When the user answers, amend the report (Update line) and rerun affected fits if needed.

## Evidence rules (non-negotiable)

### NEVER

- **Never make up data.** No invented measurements, parameter values, literature numbers, error bars or figure points. Missing → say "not measured" / "not available" / blank panel.
- **Never extrapolate or interpolate** beyond the measured samples or field/frequency range. No "J1 at 0.70 nm would be…" from neighbouring points, no fit curve drawn past the data, no trend extended to unmeasured thickness. Model predictions outside the data are labelled **prediction, untested** and kept out of Findings.
- **Never pair data and simulation from different samples** without saying so (tolerance, e.g. 0.05 nm, stated).
- **Never present a snippet or memory value as checked**, and never cite a source not actually opened as if read.
- **Never hide a bad result.** Worst-fitting samples, failed hypotheses, crashed or discarded runs stay in the report.
- **Never claim evidence from a gain that is within noise** or from parameters that flip sign between neighbouring samples.
- **Never silently change the ask.** If the data, model or time cannot deliver what the user asked, do not substitute something close and present it as the answer.

### ALWAYS

- **Hard evidence only.** Every number traces to a data file, fit output or script run in this session; every claim points to the figure or table that shows it. No file → not in the report.
- **Separate measured / fitted / derived / predicted / interpreted.** Say which one each statement is. Speculation is marked as speculation, in §5, never in §3.
- **Physical plausibility beats best score.** Lowest error with unphysical parameters → reported as the lower bound, not recommended.
- **Compare key fitted quantities to literature**, with the mismatch factor and ranked explanations (calibration, artefact, model form, new physics last).
- **State what the measurement cannot see.** Then "no evidence for X" is expected, not evidence of absence.
- **Shared physics is shared.** Parameters of an interface identical across samples are shared; per-sample freedom is flagged as absorbing model error.
- **Fixed / shared / free is explicit** for every parameter, with units and bounds.

### If the user asks for something the evidence cannot support

E.g. a fit at a thickness with no data, a conclusion the data does not reach, a "better" fit that needs unphysical parameters, a figure for a measurement that does not exist:
1. Say so plainly in chat and in §6: what was asked, why the evidence does not support it.
2. Offer what *can* be done (which measurement, which data, which test would decide it).
3. If a model prediction is still useful, give it clearly labelled **prediction, not data**, outside Findings.
4. Do not quietly fill the gap to satisfy the request.

## Language and naming

Use canonical names so every statement can be checked against the user's notes, the data files and the code. Applies to the report **and** to experiment code (scripts, variables, function names, config keys, column headers, figure labels).

Priority when choosing a name:
1. **The user's words**: the names the user and the experimentalist use (prompt, notes, file names, previous reports). E.g. user says "J1", "Ku", "VDC lines", "polar" → use exactly those.
2. **The library's names**: the parameter and function names of the simulation library in use (e.g. cmtj `J1`, `J2`, `Ku`, `Ms`, `alpha`, `Hdl`, `Hfl`, `hoe_direction`). Report parameter = library argument, so a value in a table can be pasted into code.
3. **Notation from papers discussed with the user** (or standard literature symbols), only when 1 and 2 have no name. Every such symbol is cited at first use: "Λ, effective RKKY period (McKinnon & Heinrich, PRB 104, 024422)", and listed in the §2 name-mapping table with its source. Use the paper's exact symbol and definition; if the definition is adapted (sign, units, normalisation), say how.

Rules:
- **Never invent symbols or abbreviations** (no new `b_FL`, `f_b`, `κ`, "ear features" unless the user or library already uses them). If a new quantity is truly needed, define it once in §2 with its equation and its code name, and say it is new.
- **One name per thing** across diagram, text, tables, figure legends, file names and code. No synonyms (not "interlayer exchange" in one place and "J1" in another without linking them once).
- **Map names when sources differ**: if user, library and literature disagree, add a short table in §2 — user name | library name | symbol | unit | source (citation for paper symbols) — and use the user's name in prose.
- **Units as the library or data files store them** (e.g. Oe vs A/m, mJ/m² vs J/m²); conversions stated once.
- **Hypothesis labels** (H0, H1…) and sample names (e.g. `0.97 nm`, `R_1001`) exactly as in §1 and the data files.
- **Code mirrors the report**: variables, function names and output columns use the same canonical names, so a reader can grep a report term and find the code that produced it.

## Writing style

- Lead sentence of each section = the result with its number.
- Specific numbers with units; sentences < 25 words; no unexplained jargon; every equation symbol defined.
- Same names for parameters and hypotheses everywhere (text, tables, legends).
- Figures: labelled axes with units, data as points, model as lines, caption = takeaway. Follow /dataviz.
- End with `Code:` naming the scripts that produce every table and figure.

## Self-check before handing over

- [ ] Model diagram at the top: system, couplings, geometry, each hypothesis's change highlighted and labelled.
- [ ] All six sections present, in order.
- [ ] Names match the user's words and library parameters; no invented symbols; one name per thing in report and code.
- [ ] Every §3 subsection maps to a §1 label and states *Changed vs H0* and *Assumed / fixed*.
- [ ] Every §3 subsection has the full figure set and parameter table, same layout and columns.
- [ ] Significant model change → this is a separate report.
- [ ] §4 recommends the physically sound fit, not only the lowest score, with caveats.
- [ ] §6 lists every interpretation of the user's ask.
- [ ] Every number traces to a file or script output; nothing made up.
- [ ] No extrapolation or interpolation beyond measured samples/ranges; predictions labelled as such, outside §3.
- [ ] Requests the evidence cannot support are flagged in §6, not quietly filled.
