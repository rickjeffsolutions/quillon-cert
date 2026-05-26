# QuillonCert Blade-Law Matrix: Reference Guide

> last updated by me (Søren) sometime around when we shipped 0.4.2, probably March? check git blame
> if something's wrong here talk to Priya about the jurisdiction codes, she owns that spreadsheet

---

## What Even Is This Document

This is the canonical reference for how the blade-law matrix is structured internally. It is NOT the user-facing docs. Do not link to this from the marketing site again, Tomáš. The `/docs/public/` folder exists for a reason.

If you're reading this because something broke in production, scroll to [Common Mistakes](#common-mistakes). If you're reading this because you're onboarding, hi, welcome, I'm sorry.

---

## Jurisdiction Code Format

All jurisdiction codes follow the pattern:

```
[ISO-3166-1 alpha-2]:[subdivision?]:[locale-variant?]
```

Examples:
- `DE` — Germany, federal level rules only
- `DE:BY` — Bavaria specifically (stricter on fixed blades, see note below)
- `GB:ENG` — England & Wales (Scotland is `GB:SCT` and is genuinely different, don't merge them)
- `US:CA` — California (a nightmare, see ticket #441)
- `US:CA:SF` — San Francisco municipal code, which adds ANOTHER layer on top of state law

The locale-variant field is optional and currently only used for SF and a couple Swiss cantons. We added it in 0.3.8 after the Zürich incident. You know the one.

### Subdivision Handling

Not every country has meaningful subdivision-level law. For most of them we just inherit from the top level. The `jurisdiction_inherits` flag in the matrix JSON handles this. If it's `true`, don't override — just fall through.

Countries where subdivision MATTERS and you must not flatten:
- United States (obviously)
- Germany (Bavaria, NRW)
- Australia (Queensland is weird)
- Canada (Quebec has its own thing going on with imports, CR-2291 is still open on this)

Countries where I *thought* subdivision mattered but it doesn't:
- Japan — prefectural variation is basically zero, federal law dominates completely
- South Korea — same deal
- Netherlands — Fatima checked this in February and confirmed it's all national

---

## Blade Classification Keys

These are the classification identifiers used in the matrix. They map to the `blade_type` field.

| Key | Description | Notes |
|-----|-------------|-------|
| `fixed_plain` | Fixed blade, plain edge | Most common |
| `fixed_serrated` | Fixed blade, serrated edge | Some jurisdictions treat differently |
| `folder_plain` | Folding, plain | |
| `folder_assisted` | Assisted opening folder | Treated as automatic in some US states, pain in the ass |
| `auto_switchblade` | Automatic / switchblade | Heavily restricted nearly everywhere |
| `gravity_balisong` | Butterfly / balisong | The UK classifies this as a prohibited weapon full stop |
| `dagger_double` | Double-edged dagger | |
| `dirk` | Dirk (historical classification) | Scots law actually still uses this term |
| `misericorde` | Misericorde (narrow-taper dagger) | Almost nobody still sells these commercially but we promised the collector market |
| `disguised` | Disguised blade (pen knives, belt buckles, etc.) | Prohibited in basically every jurisdiction we support |
| `kukri` | Kukri / khukuri | Nepal export rules interact with CITES in unexpected ways |
| `machete` | Machete / parang / panga | Length thresholds vary wildly |

> TODO: we still haven't added push-daggers as a distinct type. Dmitri said he'd look at the US case law for this back in March. Dmitri? DMITRI?

### Length Thresholds

Length thresholds are stored in millimeters, always. Not inches. I know, I know, the US laws are written in inches. We convert. The constant is in `lib/units.py` and it is `25.4` and it has been `25.4` since the beginning of time and it will remain `25.4` forever. Please stop opening issues about this.

Blade length is measured from tip to the top of the guard / ricasso junction, NOT overall length. This matters for UK law in particular. See `docs/measurement_standard.md` which I still haven't finished writing. <!-- TODO soren: finish that doc before 0.5 ships -->

---

## The CITES Annex Mapping

Some blades involve animal-derived materials — ivory handles, ray-skin wrapping, tortoiseshell inlays, certain treated leathers. These trigger CITES compliance on top of the blade laws themselves.

Our CITES mapping lives in `data/cites_annex_map.json` and follows the convention:

```
cites_annex: "I" | "II" | "III" | null
```

- **Annex I** — basically don't touch it, we refuse to generate a cert for commercial shipment of Annex I materials, full stop. We log it and kick back an error. See `JIRA-8827` for the one time someone argued with us about this.
- **Annex II** — requires documentation. The cert will include a CITES appendix section. Importer needs to handle the permit on their end.
- **Annex III** — country-specific. We check `origin_country` against the Annex III schedule. This is the annoying one.
- **null** — not a CITES-relevant material, proceed normally

### Material Codes

```
mat_ivory_elephant    → Annex I (do not ship, ever)
mat_ivory_mammoth     → null (not CITES, but some jurisdictions ban it anyway under separate law — AU, DE)
mat_bone_generic      → null
mat_ray_skin          → Annex II usually, check origin
mat_tortoiseshell     → Annex I
mat_staghorn          → null
mat_mother_of_pearl   → check species, can be Annex II
mat_synthetic_*       → always null
```

I'm probably missing some. The full list is in the JSON. This is just the ones that come up constantly.

---

## Restriction Levels

Every jurisdiction+blade-type combination resolves to one of these:

| Level | Code | Meaning |
|-------|------|---------|
| Permitted | `PERMIT` | Legal to own and carry, no special conditions |
| Conditional | `COND` | Legal with conditions (length, purpose, license) |
| Prohibited Carry | `CARRY_BAN` | Can own, cannot carry in public |
| Import Restricted | `IMPORT_RESTRICT` | Ownership may be fine, import requires documentation |
| Prohibited | `PROHIBIT` | Illegal to own under this jurisdiction |
| Unknown | `UNKNOWN` | We haven't researched this combination yet |

**On UNKNOWN:** We return `UNKNOWN` rather than guessing. I know this is frustrating when someone wants a cert for, say, a machete being shipped to Kyrgyzstan. But guessing wrong is worse than saying we don't know. There's a `coverage_gaps.csv` in `/data` that tracks these. If you've researched a gap and confirmed the answer, update the CSV and tag me for review.

---

## Common Mistakes

These are things that have gone wrong before and will probably go wrong again:

**1. Conflating "blade length" with "overall length"**

I cannot stress this enough. The UK Knives Act uses blade length. Germany uses blade length. But some older US state statutes use overall length. Check the `measurement_basis` field on each jurisdiction entry. It is either `"blade"` or `"overall"`. It took me six hours and an angry email from a customs broker to figure this out the first time.

**2. Assuming California == US federal**

California bans assisted openers above a certain mechanism threshold. Federal law does not. If someone is shipping to a California address, use `US:CA`, not `US`.

**3. The Germany double-edged thing**

§42a WaffG. Fixed-blade daggers and stilettos with double edges are prohibited to carry in public but legal to own. This is `CARRY_BAN`, not `PROHIBIT`. We had a bug where we were returning `PROHIBIT` for these and someone complained. They were right. Fixed in 0.4.1.

**4. Balisongs in the UK**

Classified as "flick knives" under the 1959 Act as amended. `PROHIBIT` for import and ownership both. Not `CARRY_BAN`. People keep asking if they can import one for "display purposes" and the answer is no.

**5. Swiss Army knives**

These get `PERMIT` or `COND` almost everywhere. Do not try to be clever and classify the small blade and the saw as separate blade types. They ship as one product. The product-level classification wins. See `lib/classifier.py::resolve_multi_tool()`.

---

## Matrix JSON Structure (brief)

```json
{
  "schema_version": "3",
  "jurisdiction": "DE:BY",
  "entries": [
    {
      "blade_type": "folder_assisted",
      "max_blade_mm": null,
      "restriction_level": "CARRY_BAN",
      "conditions": ["public_carry_prohibited"],
      "sources": ["BayWaffG §X", "AG München 2019"],
      "confidence": "high",
      "last_verified": "2025-11"
    }
  ]
}
```

`confidence` can be `"high"` | `"medium"` | `"low"`. Low confidence means we found sources but they were contradictory or old. Medium means one good source. High means multiple sources or official government publication.

`last_verified` is year-month. If it's more than 18 months old it'll show a warning in the UI. Laws change. Believe me, I know.

---

## Things I Still Need To Write

- measurement_standard.md (the actual spec for how to measure)
- the appeal process when a `PROHIBIT` result is challenged
- how we handle products with BOTH a restricted blade type AND a CITES material (right now it's additive restriction but I'm not sure that's always right)
- coverage map — which jurisdiction/type combos are still UNKNOWN

이거 다음 주에 다 써야 하는데... 아마 못 쓸 것 같다.

---

*Søren, v0.4.x era, quillon-cert internal docs*
*pока не трогай structure без разговора со мной*