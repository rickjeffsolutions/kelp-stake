# KelpStake Compliance Specification
**Version:** 2.1.4 (last updated 2026-03-28, but honestly the NOAA section is still from like October)
**Maintainer:** @reidar (ping me before editing section 4, ask Fatima about the BC permits)

---

## Overview

This doc covers the regulatory submission formats, deadlines, and permit field requirements for coastal aquaculture operations tracked inside KelpStake. If you're reading this because something broke at 3am, scroll to Section 6 (Emergency Variance Filings).

There are THREE coastal authorities we currently support. There will eventually be five. See JIRA-3841.

---

## 1. Regulatory Authorities

| Code | Authority | Region | Portal |
|------|-----------|--------|--------|
| `NOAA-AQ` | NOAA Aquaculture Program | US Federal | https://apps-st.fisheries.noaa.gov |
| `DFO-CA` | Fisheries and Oceans Canada | CA Federal | https://www.dfo-mpo.gc.ca |
| `CDFW` | California Dept of Fish & Wildlife | CA State | https://wildlife.ca.gov |
| `WDFW` | Washington Dept of Fish & Wildlife | WA State | https://wdfw.wa.gov |
| `SFF-NO` | Statsforvalteren — Fiskeridirektoratet | Norway | https://www.fiskeridir.no |

> **TODO:** Add Maine DMR and BC MAFF. Dmitri said he has the MAFF field mappings somewhere but hasn't sent them. Blocked since January 14.

---

## 2. Permit Field Definitions

### 2.1 Core Fields (All Authorities)

Every submission requires these fields. No exceptions. CDFW will reject silently if `site_polygon_wkt` is malformed — took us three weeks to figure that out, see #441.

| Field Name | Type | Max Length | Notes |
|------------|------|------------|-------|
| `operator_license_id` | string | 32 | Issuing authority prefix required (e.g. `CDFW-2024-00481`) |
| `site_polygon_wkt` | string | 8192 | WKT format, NAD83, EPSG:4269 |
| `species_fao_code` | string[] | — | FAO 3-alpha codes only. "kelp" is not valid, use `MXX` |
| `biomass_estimate_mt` | float | — | Metric tons. Do NOT submit in lbs, WDFW will accept it and then complain later |
| `submission_date_iso` | date | — | ISO 8601. Include timezone offset. Don't ask. |
| `contact_primary_email` | string | 128 | Must match registered operator email |

### 2.2 NOAA-AQ Specific Fields

```
NOAA_AQ_PERMIT_FORM = "NOAA-AQU-3B-2023"
```

Extra required fields:
- `federal_waters_flag` (boolean) — if TRUE, triggers ESA Section 7 consultation. Budget 6–18 months. Sorry.
- `eis_reference_id` — Environmental Impact Statement ref. Leave blank only if `federal_waters_flag = FALSE`
- `tribal_consultation_status` — enum: `NOT_REQUIRED | PENDING | COMPLETE | WAIVED`
  - Note: `WAIVED` almost never applies. Ask your lawyer, not me.
- `cumulative_tonnage_3yr` — rolling 3-year total, metric tons

### 2.3 DFO-CA Specific Fields

Annoyingly, DFO uses a completely different coordinate system in their legacy portal. They say they support WGS84 but the validation rejects anything with more than 6 decimal places. Learned this the hard way — CR-2291.

- `dfo_licence_number` — format: `NL-AQ-YYYY-NNNN` or `BC-AQ-YYYY-NNNN`
- `pacific_region_flag` (boolean)
- `habitat_assessment_ref` — links to DFO SARA schedule
- `tidal_classification` — enum: `INTERTIDAL | SUBTIDAL | OFFSHORE`

### 2.4 CDFW Specific Fields

California is... California. Three extra portals, two of which are Flash-based. I'm not joking. The third one works fine.

- `california_coastal_act_exemption` (boolean)
- `ceqa_category` — enum: `EXEMPT | NEGATIVE_DECLARATION | EIR_REQUIRED`
- `local_coastal_program_ref` — string, references county LCP. Required if operating in Sonoma, Marin, or Mendocino.
- `ab_3030_buffer_zone_meters` — minimum 200. This changed in 2025. Update your old records if needed.

### 2.5 SFF-NO Specific Fields

Norwegian authority. Fatima handles most of this but here's the spec for reference. Note: their API actually works, refreshing change.

- `lokalitetsnummer` — 6-digit site registration number from Akvakulturregisteret
- `art_kode` — species code from Fiskeridirektoratets artsliste (e.g. `STORTARE`, `SUKKERTARE`)
- `produksjonsvolum_tonn` — production volume in metric tons
- `mtb_tildelt` — maximum allowed biomass, from permit
- `rapporteringsperiode` — format `YYYY-HH` (half-year), e.g. `2026-H1`

---

## 3. Submission Deadlines

> ⚠️ These dates are for standard annual renewals. Emergency and interim submissions have different windows. See Section 6.

| Authority | Submission Type | Annual Deadline | Notes |
|-----------|----------------|-----------------|-------|
| NOAA-AQ | Permit Renewal | March 1 | 90-day processing SLA. In practice: 4 months. |
| NOAA-AQ | Quarterly Report | 30 days post-quarter | Q4 due Jan 30 |
| DFO-CA | Licence Renewal | February 15 | DFO will NOT send reminders |
| DFO-CA | Annual Production Report | April 30 | |
| CDFW | Permit Renewal | January 31 | Late fee: $847/day. Not a typo. |
| CDFW | Mariculture Report | March 15 | Form CDFW-MARIC-2024 only. Old form rejected. |
| WDFW | Aquatic Farm Renewal | December 1 | For the following year |
| WDFW | Harvest Report | February 28 | |
| SFF-NO | Halvårsrapport | July 15 / Jan 15 | Semi-annual. Both deadlines are hard. |

---

## 4. Submission Formats

### 4.1 NOAA-AQ

Submissions via SAMS (Saltonstall-Kennedy) portal. XML only. Schema is NOAA-AQU-XSD-3B, available at their FTP... which goes down randomly on weekends.

```xml
<!-- example envelope, not complete — see /fixtures/noaa_sample_3b.xml -->
<AquacultureSubmission xmlns="urn:noaa:fisheries:aquaculture:3b">
  <SubmissionMeta>
    <FormVersion>NOAA-AQU-3B-2023</FormVersion>
    <OperatorLicenseId>...</OperatorLicenseId>
    <SubmissionDateISO>...</SubmissionDateISO>
  </SubmissionMeta>
  <SiteData>
    <!-- WKT goes in here, wrapped in CDATA. Don't forget CDATA. -->
    <SitePolygon><![CDATA[...]]></SitePolygon>
  </SiteData>
</AquacultureSubmission>
```

### 4.2 DFO-CA

REST API with JWT auth. Tokens expire in 3600s. The endpoint:

```
POST https://api.dfo-mpo-aq.gc.ca/v2/submissions
Authorization: Bearer <token>
Content-Type: application/json
```

Token endpoint is `https://auth.dfo-mpo-aq.gc.ca/oauth/token`. Client credentials flow. Our client ID lives in Vault at `secret/kelp-stake/dfo-ca/oauth`. Do NOT hardcode it. (Looking at you, commit a3f88bc.)

### 4.3 CDFW

Still a PDF form. Submitted via their eFILING portal. We generate the PDF from template `/templates/cdfw_maric_2024.pdf`. Field mapping is in `/src/compliance/cdfw_field_map.json`.

> TODO: CDFW said they're launching a REST API "sometime in 2026." I'll believe it when I see it.

### 4.4 SFF-NO (Fiskeridirektoratet)

JSON over HTTPS. Altinn3-based. Works surprisingly well.

```
POST https://platform.altinn.no/kelp/api/v1/rapporter
Ocp-Apim-Subscription-Key: <from vault>
```

Payload schema: `/schemas/sff_no_halvarsrapport_v3.json`

---

## 5. Validation Rules

These are enforced by our backend before we even attempt submission. Learned about most of them from rejection emails.

1. `biomass_estimate_mt` must be > 0 and < 50000. Anything over 50k requires a separate federal review form. No one has ever hit this limit but the validator will reject it silently. Added guard in JIRA-4102.
2. FAO codes must be from the current FAO ASFIS list (we snapshot this quarterly — `/data/fao_asfis_snapshot_2026Q1.csv`).
3. WKT polygons must close (first point == last point). PostGIS will catch this but let's catch it earlier.
4. `submission_date_iso` cannot be in the future. Sounds obvious. Someone tried. See Slack thread from Nov 22.
5. Norwegian `lokalitetsnummer` must pass a Luhn-variant checksum. Don't ask me why, it's in the Fiskeridirektoratet API docs page 34. Function is in `/src/compliance/no_validators.py` — не трогай это.
6. CDFW late fee clock starts at midnight Pacific. Do not submit at 11:59 PM Pacific and assume you're safe. The portal timestamps in UTC and their backend converts wrong. Submit by 10 PM Pacific to be safe. Maddening.

---

## 6. Emergency Variance Filings

If an operator needs to file outside the normal window (storm damage, regulatory emergency, etc.), each authority has its own process:

- **NOAA-AQ:** Email `aquaculture.permits@noaa.gov` with subject line `VARIANCE REQUEST — [LICENSE_ID]`. Attach Form NOAA-AQU-VAR-1. Response SLA: 10 business days. In practice: call them.
- **DFO-CA:** Fax. I know. Fax number is on their website. It changes. Check before you fax.
- **CDFW:** Online variance portal (actually works). `/variances/new` in the eFILING system. Filing fee: $250, non-refundable.
- **WDFW:** Call regional office directly. No online option. Numbers in `/docs/wdfw_contacts.md`.
- **SFF-NO:** Søknad om dispensasjon via Altinn. Same portal as regular submissions, different skjema type.

---

## 7. Known Issues / Open Items

- [ ] NOAA portal XSD changed quietly in December 2025. Our generated XML may fail validation for submissions after 2026-01-01. Need to diff the schemas. JIRA-5503, assigned to nobody apparently.
- [ ] DFO has two separate portals for Pacific vs Atlantic operators and the API docs only cover Atlantic. Fatima is dealing with this. Do not "help."
- [ ] CDFW `ab_3030_buffer_zone_meters` field was added to the PDF template but `/src/compliance/cdfw_field_map.json` hasn't been updated yet. Using hardcoded 200 as default. This is fine for now until it isn't. #509
- [ ] SFF-NO Altinn3 auth sometimes returns 502 on first request after long idle. Retry logic is in the client but only retries once. Should be three times. Simple fix, just haven't done it. 이거 나중에 고쳐야 함

---

*if something in this doc is wrong, it's probably the DFO section. or the CDFW dates. actually just check everything against the primary source before submitting, I wrote most of this at weird hours*