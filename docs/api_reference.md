# QuillonCert REST API Reference

**Version:** 2.3.1 (last updated: 2026-05-14, see changelog — actually no, see Marta's notes because I never updated the changelog)
**Base URL:** `https://api.quilloncert.io/v2`

> ⚠️ v1 endpoints still live but deprecated since Jan 2026. Stop using them. Seriously, Ryo, stop.

---

## Authentication

All requests require a Bearer token in the `Authorization` header. Get your token from the dashboard or ask Lena to provision one manually if the dashboard is still broken (it was broken as of last Thursday).

```
Authorization: Bearer <your_api_token>
```

API keys are scoped to either `read`, `write`, or `admin`. Most of the permit endpoints need `write`. The jurisdiction matrix endpoints need `admin` and honestly that's probably the right call given how badly things went in March.

---

## Endpoints Overview

| Method | Path | Description |
|--------|------|-------------|
| GET | `/permits/{id}` | Fetch a single permit record |
| POST | `/permits` | Submit a new permit application |
| PATCH | `/permits/{id}` | Update a pending permit |
| DELETE | `/permits/{id}` | Revoke a permit (admin only) |
| GET | `/provenance/{blade_id}` | Full provenance chain for a blade |
| POST | `/provenance` | Register new provenance record |
| GET | `/jurisdictions` | List all supported jurisdictions |
| GET | `/jurisdictions/{code}/matrix` | Get legality matrix for a jurisdiction |
| POST | `/classifications/lookup` | Classify a blade type |
| GET | `/health` | Basic healthcheck — returns 200 if we're alive |

---

## Permits

### GET `/permits/{id}`

Fetch a permit by its UUID. Returns full permit object including status, blade classification, and export/import flags.

**Path Parameters**

| Parameter | Type | Required | Notes |
|-----------|------|----------|-------|
| `id` | UUID string | yes | |

**Request**

```http
GET /v2/permits/e7a3f1c2-0048-4b9a-b37d-9901dc2a1f88
Authorization: Bearer oai_key_xT8bM3nK2vP9qR5wL7yJ4uA6cD0fG1hI2kM
```

**Response 200**

```json
{
  "id": "e7a3f1c2-0048-4b9a-b37d-9901dc2a1f88",
  "status": "approved",
  "created_at": "2026-03-11T09:42:00Z",
  "updated_at": "2026-04-02T14:17:33Z",
  "applicant": {
    "entity_id": "org_881fcc",
    "name": "Holst Edged Goods B.V.",
    "country": "NL"
  },
  "blade": {
    "classification": "misericorde",
    "sub_type": "rondel",
    "overall_length_mm": 317,
    "blade_length_mm": 241,
    "single_edged": false,
    "crossguard": false
  },
  "jurisdictions": {
    "origin": "NL",
    "destination": "DE",
    "transit": ["BE"]
  },
  "permit_number": "QC-2026-NL-004419",
  "expires_at": "2027-03-11T00:00:00Z",
  "notes": "Approved pending physical inspection receipt — see CR-2291"
}
```

**Response 404**

```json
{
  "error": "permit_not_found",
  "message": "No permit with that ID exists or you lack read access to it."
}
```

---

### POST `/permits`

Submit a new permit application. Blade classification is inferred server-side based on the dimensions and feature flags you provide. If we get it wrong, use `/classifications/lookup` first and pass the result in. We've been getting dirk/baselard mixed up since the v2 migration and I'm not proud of it. TODO: fix the classifier before Tomáš notices. (#441)

**Request Body**

```json
{
  "applicant_entity_id": "org_881fcc",
  "blade": {
    "manufacturer": "Holst Edged Goods B.V.",
    "model_ref": "HEG-R17",
    "overall_length_mm": 317,
    "blade_length_mm": 241,
    "single_edged": false,
    "crossguard": false,
    "point_type": "acute",
    "materials": ["carbon_steel", "bone_handle"]
  },
  "jurisdictions": {
    "origin": "NL",
    "destination": "DE",
    "transit": ["BE"]
  },
  "purpose": "collector_transfer",
  "quantity": 1,
  "estimated_value_eur": 2400
}
```

**Response 201**

```json
{
  "id": "b2c9e8a1-ffaa-4d12-9f6e-11ac0332bdef",
  "status": "pending_review",
  "permit_number": "QC-2026-NL-004477",
  "estimated_review_days": 5,
  "message": "Application received. Jurisdiction DE currently has a 5-day SLA for rondel sub-type. Don't ask why, ask Berlin."
}
```

**Response 422**

```json
{
  "error": "classification_ambiguous",
  "message": "Blade dimensions match multiple classifications. Submit via /classifications/lookup first.",
  "candidates": ["dirk", "baselard"]
}
```

---

### PATCH `/permits/{id}`

Update fields on a permit that's still in `pending_review` or `awaiting_docs` state. Once approved or denied you can't touch it — submit a new one. This confused half our early customers so I'm writing it in bold: **you cannot edit an approved permit.**

Partial updates accepted. Only include fields you want to change.

**Request Body (example — updating purpose and adding a note)**

```json
{
  "purpose": "museum_loan",
  "applicant_notes": "Correcting original submission — this is for the Rijksmuseum exhibition, not a private sale."
}
```

**Response 200** — returns full updated permit object (same schema as GET).

**Response 409**

```json
{
  "error": "permit_not_editable",
  "message": "Permit is in 'approved' state and cannot be modified.",
  "permit_status": "approved"
}
```

---

### DELETE `/permits/{id}`

Revoke a permit. Requires `admin` scope. Irreversible. Seriously, Pavel burned us in staging twice — irreversible.

**Response 204** — no body.

**Response 403**

```json
{
  "error": "insufficient_scope",
  "required_scope": "admin"
}
```

---

## Provenance

Provenance chains track custody history for individual blades. Useful for antique pieces, museum loans, inheritance documentation. The chain is append-only and cryptographically linked (Merkle-ish, don't @ me, Dmitri, it's fine for our use case).

### GET `/provenance/{blade_id}`

Returns the full custody chain from registration to present.

**Request**

```http
GET /v2/provenance/blade_7f2a9c01
Authorization: Bearer oai_key_xT8bM3nK2vP9qR5wL7yJ4uA6cD0fG1hI2kM
```

**Response 200**

```json
{
  "blade_id": "blade_7f2a9c01",
  "classification": "dirk",
  "chain_length": 3,
  "registered_at": "2021-06-04T11:00:00Z",
  "entries": [
    {
      "seq": 1,
      "custodian": "Mackinnon Arms Ltd.",
      "country": "GB",
      "date": "2021-06-04",
      "type": "origin",
      "notes": "Original maker registration"
    },
    {
      "seq": 2,
      "custodian": "Voss Antiquitäten GmbH",
      "country": "DE",
      "date": "2023-09-18",
      "type": "sale",
      "permit_ref": "QC-2023-GB-001102"
    },
    {
      "seq": 3,
      "custodian": "Rijksmuseum",
      "country": "NL",
      "date": "2025-11-01",
      "type": "loan",
      "permit_ref": "QC-2025-DE-008811",
      "notes": "Long-term exhibition loan, renewed annually"
    }
  ],
  "chain_hash": "sha256:a1f9c3b872de0441f2c69a5b..."
}
```

---

### POST `/provenance`

Register a new provenance entry. You must hold a valid permit covering this transfer, or the endpoint will reject the request. Yes, this is intentional. No, I won't add a bypass flag. Stop asking.

**Request Body**

```json
{
  "blade_id": "blade_7f2a9c01",
  "custodian_entity_id": "org_museum_rkm",
  "transfer_date": "2025-11-01",
  "transfer_type": "loan",
  "permit_ref": "QC-2025-DE-008811",
  "notes": "Exhibition: Blades of the Low Countries, 1200–1600"
}
```

**Response 201**

```json
{
  "seq": 3,
  "blade_id": "blade_7f2a9c01",
  "chain_hash": "sha256:a1f9c3b872de0441f2c69a5b...",
  "message": "Provenance entry recorded."
}
```

---

## Jurisdictions

### GET `/jurisdictions`

Returns list of all currently supported jurisdiction codes with names and basic capability flags. We support ~60 jurisdictions as of May 2026. Full matrix data is behind the `/matrix` sub-endpoint because some of those payloads are enormous — looking at you, California.

<!-- TODO: once JIRA-8827 is resolved, add the `last_regulation_update` field here -->

**Response 200 (truncated)**

```json
{
  "jurisdictions": [
    { "code": "DE", "name": "Germany", "has_blade_length_limits": true, "permits_dirk": false },
    { "code": "NL", "name": "Netherlands", "has_blade_length_limits": true, "permits_dirk": true },
    { "code": "GB", "name": "United Kingdom", "has_blade_length_limits": true, "permits_dirk": false },
    { "code": "US-CA", "name": "California (US)", "has_blade_length_limits": true, "permits_dirk": false },
    { "code": "CZ", "name": "Czech Republic", "has_blade_length_limits": false, "permits_dirk": true },
    { "code": "JP", "name": "Japan", "has_blade_length_limits": true, "permits_dirk": false }
  ],
  "total": 61,
  "as_of": "2026-04-30"
}
```

---

### GET `/jurisdictions/{code}/matrix`

Full legality matrix for a jurisdiction. Returns per-classification status, length limits, permit requirements, and notes. Some entries have caveats that are basically mini-essays — Marta wrote most of them and they're accurate, I've just not reformatted them yet.

**Path Parameters**

| Parameter | Type | Notes |
|-----------|------|-------|
| `code` | string | ISO 3166-1 alpha-2, or ISO 3166-2 for sub-national (e.g. `US-CA`) |

**Response 200 (example: `GET /v2/jurisdictions/DE/matrix`)**

```json
{
  "jurisdiction": "DE",
  "name": "Germany",
  "last_updated": "2026-01-15",
  "classifications": {
    "dirk": {
      "status": "prohibited",
      "carry_permitted": false,
      "transfer_permitted": false,
      "notes": "§42a WaffG. Prohibited by form, not by length. Collector exemptions exist but are narrow and require Waffenbehörde registration."
    },
    "misericorde": {
      "status": "restricted",
      "carry_permitted": false,
      "transfer_permitted": true,
      "max_blade_length_mm": null,
      "permit_required": true,
      "notes": "Transfer permitted under §40 with QuillonCert permit. Carry prohibited."
    },
    "baselard": {
      "status": "restricted",
      "carry_permitted": false,
      "transfer_permitted": true,
      "max_blade_length_mm": null,
      "permit_required": true
    },
    "bollock_dagger": {
      "status": "prohibited",
      "notes": "Same as dirk. Don't try it."
    }
  },
  "general_notes": "Germany is strict. The WaffG is not ambiguous — if in doubt, permit first, ship never."
}
```

---

## Classifications

### POST `/classifications/lookup`

Given blade dimensions and features, returns our best-match classification with confidence score. Use this before submitting permits if you're not 100% sure what you have. The confidence score below 0.7 means you should probably get a human to look at it — email support@quilloncert.io or ping Ryo directly if it's urgent.

<!-- nota bene: Ryo hates getting pinged directly. но что поделаешь -->

**Request Body**

```json
{
  "overall_length_mm": 317,
  "blade_length_mm": 241,
  "single_edged": false,
  "crossguard": false,
  "point_type": "acute",
  "grip_style": "tapered",
  "historical_period_hint": "medieval"
}
```

**Response 200**

```json
{
  "classification": "misericorde",
  "sub_type": "rondel",
  "confidence": 0.91,
  "alternatives": [
    { "classification": "dirk", "confidence": 0.06 },
    { "classification": "baselard", "confidence": 0.03 }
  ],
  "feature_flags": {
    "likely_antique": true,
    "double_edged": true,
    "no_guard": true
  },
  "notes": "High confidence rondel misericorde. The lack of crossguard and acute taper are diagnostic."
}
```

---

## Errors

Standard error envelope used across all endpoints:

```json
{
  "error": "snake_case_error_code",
  "message": "Human-readable explanation.",
  "detail": {}
}
```

Common error codes:

| Code | HTTP Status | Notes |
|------|-------------|-------|
| `unauthorized` | 401 | Bad or missing token |
| `insufficient_scope` | 403 | Token lacks required scope |
| `permit_not_found` | 404 | |
| `classification_ambiguous` | 422 | Use `/classifications/lookup` |
| `jurisdiction_unsupported` | 422 | We don't cover that jurisdiction yet |
| `permit_not_editable` | 409 | Permit is in a terminal state |
| `rate_limited` | 429 | 300 req/min per token, 3000/min per org — these limits are from 2024 and we haven't revisited them, probably fine |
| `internal_error` | 500 | Something broke on our end. Check status.quilloncert.io |

---

## Rate Limits

300 requests/minute per API token. 3000/minute per org. Limits applied via a sliding window. If you're hitting these in production, talk to us — we have enterprise tiers that Lena can provision.

Response headers on every request:

```
X-RateLimit-Limit: 300
X-RateLimit-Remaining: 287
X-RateLimit-Reset: 1748307600
```

---

## Changelog (API)

**v2.3.1** (2026-05-14) — added `sub_type` to classification response, fixed rondel/cinquedea disambiguation bug that was embarrassing everyone

**v2.3.0** (2026-04-01) — `/classifications/lookup` promoted from beta. `historical_period_hint` field added. Japan jurisdictions expanded.

**v2.2.x** — don't look at this, it was a rough quarter

**v2.1.0** (2025-09-12) — initial provenance chain endpoints

**v2.0.0** (2025-06-01) — full rewrite, v1 deprecated