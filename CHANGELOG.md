# CHANGELOG

All notable changes to QuillonCert are documented here.

---

## [2.7.1] - 2026-04-03

- Hotfix for the CITES Appendix III auto-classification logic that was incorrectly flagging Meiji-era wakizashi as modern reproductions due to a steel composition threshold issue (#1337). This was causing real problems for a few auction house clients and I needed to get it out fast.
- Fixed a regression in the German weapons act (WaffG) parser that broke dopo dopo the §42a tanto geometry checks I added in 2.6.0 — ironic timing. The edge angle tolerance was being read in radians instead of degrees, which, yeah.
- Minor fixes

---

## [2.7.0] - 2026-02-14

- Rebuilt the provenance chain builder to support multi-leg auction histories where ownership transferred through jurisdictions with conflicting pre-1945 artifact export rules. Estate liquidators have been asking for this for months and it finally works well enough to ship (#892).
- The blade-law matrix now pulls live regulatory updates for 23 additional jurisdictions, including recent UAE and Singapore amendments. Coverage is at 194 jurisdictions total now, though a handful of the smaller ones are still on manual update cycles.
- Added a bulk CITES permit queue so dealers processing large estate lots don't have to submit one form at a time like animals (#441). There's a rate limiter in there too because I don't want to find out what happens when you hammer the CITES API at 3am.
- Performance improvements to the jurisdiction conflict resolver — the old version was doing something embarrassing with repeated provenance lookups that I'd rather not discuss.

---

## [2.6.2] - 2025-11-30

- Emergency patch for UK OGEL export certificate validation after the November 2025 rule update quietly changed the required supporting document field names. QuillonCert was generating technically invalid certificates for certain double-edged pieces and nobody caught it for about two weeks. Fixed now, added a schema diff check to hopefully catch this kind of thing earlier next time.
- Minor fixes and some cleanup in the PDF generation layer that was occasionally producing malformed provenance reports when the ownership chain exceeded 8 entries.

---

## [2.6.0] - 2025-09-08

- Overhauled the Germany WaffG compliance module to handle the expanded tanto and dagger geometry definitions that came into effect over the summer. The new edge-to-spine ratio thresholds are now configurable per-shipment if a client has a pre-existing dealer exemption on file (#774).
- Added support for INTERPOL's Works of Art unit flagging database — QuillonCert now checks submitted blade descriptions and provenance records against the stolen cultural property list before generating any export paperwork. Probably should have done this earlier honestly.
- First pass at a museum loan workflow that generates the right combination of temporary import/export permits for multi-stop international exhibitions. It covers the common cases; edge cases are still a bit manual.