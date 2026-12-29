<!--
SPDX-FileCopyrightText: Copyright Logically Magic Inc. <hello@logicallymagic.com>
SPDX-FileCopyrightText: Copyright Hamid Jahanzad <Hamid@Jahanzad.com>
SPDX-FileCopyrightText: Copyright Contributors to the Real8
SPDX-License-Identifier: Apache-2.0
-->

# Real8 - Value model and floorplan detection design

> Status: design of record for `real8-valuation` and `real8-floorplan`.
> Group-level architecture: `real8/DESIGN.md`.

## 1. Scope & Context

The valuation service and the floorplan service turn real estate input into
stated estimates and structured detections. Neither service computes in a
vacuum: both read their model definitions from registry rows provisioned by an
operator, so a re-trained model or a new detector is a row change, not a
release.

What the two services own:

- **Valuation** owns the regression coefficients per postal prefix, the
  appraisal record and the finance settings. It owns no board or listing rows.
- **Floorplan** owns the detection model registry, label sets, floorplan
  designs and recorded detections. It owns no image bytes; image objects live
  in Sentin8:Storage by key.

What they explicitly do NOT own:

- Listing and board data - `real8-listings` and `real8-mls`.
- Geocoded location - `real8-geo`.
- Object storage - `Sentin8:Storage`.
- Scheduling - `Sentin8:Cron`.

## 2. Valuation model

### Postal prefix matching

An address reduces to a postal code; the postal code is normalized to
uppercase alphanumeric characters. The appraisal matches the regression rows at
three tiers:

| Tier | Prefix length | Accuracy tier |
|---|---|---|
| Full | six characters | 3 |
| Forward sortation | five characters | 2 |
| Reduced | four characters | 1 |
| No match | - | 0 |

The first tier that has a row supplies the coefficients. Both the sale and
lease estimates use the tier that matched; a prefix is never mixed across the
two.

### Regression

A regression row carries a slope and an intercept per estimate kind. The
estimate is the linear evaluation:

```
estimate = intercept + slope * value
```

The `value` is the property tax for sale estimation and the square footage for
lease estimation. The service never extrapolates beyond the supplied value, and
an estimate with no regression row returns zero with an accuracy tier of zero.

### Input validation

An appraisal request is refused when the postal code is not six characters
after normalization, the tax is outside the accepted band, the square footage
is outside the accepted band, or the ratio of tax to square footage is outside
the accepted band. The bounds are part of the service configuration and are
returned with the refusal.

## 3. Floorplan detection

### Detector registry

A detector row carries its identity, the model family, the label set, the
recorded eval metrics, and the storage key of the model artifact. The model
artifact itself lives in Sentin8:Storage; the row names the key only.

### Detection

A detection record carries the design identity, the detector identity, the
detected label, the normalized bounding rectangle and a confidence. The label
must be in the detector's registered label set. A detection from an unknown
label is refused, not stored as an unlabelled row.

### Design

A design is the user's floorplan under edit. It carries the boundary polygon
and the room list as JSON. A detection points at one design.

## 4. Events

| Event | Producer | When |
|---|---|---|
| `real8:valuation:model:updated` | valuation | Regression rows loaded or replaced |
| `real8:valuation:appraisal:recorded` | valuation | An appraisal is stored |
| `real8:floorplan:detector:registered` | floorplan | A detector and its labels are registered |
| `real8:floorplan:detection:recorded` | floorplan | A detection is stored |

## 5. Acceptance scenarios

| ID | Scenario |
|---|---|
| VALUE-1 | An appraisal for a full postal prefix uses tier three. |
| VALUE-2 | An appraisal for a known five-character prefix uses tier two. |
| VALUE-3 | An appraisal for a known four-character prefix uses tier one. |
| VALUE-4 | An appraisal with no matching prefix returns zero with tier zero. |
| VALUE-5 | An appraisal with an out-of-band tax is refused. |
| FLOOR-1 | A detector with an empty label set is refused. |
| FLOOR-2 | A detection naming a label outside its detector is refused. |
| FLOOR-3 | Regenerating the seed profile leaves operator edits intact. |
