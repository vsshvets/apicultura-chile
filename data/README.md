# 📊 Data

**One flat CSV with every course. Opens in Sheets or Excel.**

**Last verified: 26 July 2026**

---

## 📄 [all-courses.csv](all-courses.csv) — 14 rows

Every beekeeping course and training option found in Chile with a 2026 or rolling intake, plus the ENAPI event.

## 📋 Column reference

| Column | Meaning |
|---|---|
| `rank` | 1–14, my ordering **for our specific situation** — one hive at Pichilemu, hobby, limited time. Not a quality ranking. |
| `tier` | `do` = recommended · `addon` = cheap supplement · `ruled-out` = good course, wrong fit for us |
| `course` | Course name as the provider writes it, in Spanish |
| `provider` | Institution running it |
| `start_date` / `end_date` | ISO format. **Blank means rolling enrolment or no published date.** |
| `format` | `event` · `hybrid` · `in-person` · `online async` · `online+field` · `semi-presencial` |
| `city` / `region` | Where the in-person part happens. Blank for fully online. |
| `km_from_pichilemu_approx` | ⚠️ **Rough estimate, not measured.** Indicative only — check Maps. `0` for online. |
| `cost_clp` | Main tuition (*arancel* or *valor del curso*), Chilean pesos |
| `extra_fee_clp` | Separate *matrícula* or *inscripción* fee where one is charged on top |
| `total_cost_clp` | `cost_clp` + `extra_fee_clp`. **Use this one for comparisons** — several providers advertise only the arancel. |
| `hours` | Total course hours where published |
| `level` | Level as the provider describes it |
| `beginner_ok` | `yes` / `no` — whether someone with zero experience can enrol. `no` on the U. de Chile health course means a hard prerequisite of 2 years' experience. |
| `practical` | `yes` / `no` — is there hands-on work with live hives |
| `fit_verdict` | One line on why it's ranked where it is |
| `page` | Relative path to the full write-up in this repo |
| `url` | The provider's own page — the source for everything in the row |

## ⚠️ Notes and caveats

- 💰 **All prices are CLP per person**, as published on 26 July 2026. Confirm before paying.
- 🟡 **Apimedicina's dates are approximate.** Their site says only *"un domingo de septiembre por definir"*; I put `2026-09-01`/`2026-09-30` as a month placeholder. Do not treat those as real dates.
- 🟡 **Aldea del Encuentro's price** is from listings rather than the live site. Pair price is $40.000 each, not reflected in `cost_clp`.
- 🎟️ **UC Temuco's `total_cost_clp` is the full price.** Early-bird tiers cut it to $175.000, $187.500 or $200.000 plus matrícula, three places at each.
- 🆓 **ENAPI's `cost_clp` is `0`** for entry to the event. Specialised courses inside it may charge separately.
- 📅 **Blank dates are meaningful** — they mean rolling enrolment (Agroconsultar, Aldea del Encuentro) or genuinely no published date (FAVET, Crate Capacita).

## 🔄 How to regenerate

Hand-compiled from the providers' own pages on 26 July 2026 — no scraper, no pipeline. Every `url` is the primary source for its row. To refresh, open each URL and re-read it; the whole set takes about an hour.

---

[← Back to the main page](../README.md) · [Sources](../sources.md)
