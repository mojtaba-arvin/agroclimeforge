# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the AgroClimeForge product concept. It is not an approved execution plan, technical specification, architecture, or release gate.

## Users and agricultural context

- Who is the primary user and buyer for farm-level climate-risk information?
- Which farming, orchard, and crop contexts should be considered first?
- Which decisions are most time-sensitive for intended users?
- Who interprets risk information, and who is responsible for a response?
- What lead time is useful for the decisions users actually make?

## Hazards and risk interpretation

- How should drought risk be defined for the intended crop and field contexts?
- Which flood hazards and exposure conditions are relevant?
- How should heat risk be interpreted for different agricultural contexts?
- Which frost conditions and crop-stage sensitivities matter?
- How should hazard severity, duration, probability, and uncertainty be communicated?
- Which forecast horizons and update expectations are useful?
- How should conflicting or changing hazard information be handled?

## Crop, field, and geographic context

- Which crop and field attributes are required to interpret risk?
- What geographic resolution is useful to users?
- Which regions and agricultural conditions should be supported?
- How should field boundaries, location context, and changes to farm information be handled?
- What data is available, who controls it, and what rights exist to use it?

## Response decisions and responsibility

- What kinds of agricultural response decisions should the product support?
- Which actions require human assessment or approval?
- What should happen when the information is uncertain, incomplete, or unavailable?
- How should the product avoid implying that a risk indicator is an instruction or guarantee?
- What evidence would show that the information is timely and useful?

## Privacy, security, and operational trust

- Which user, farm, field, and crop information is sensitive?
- What permissions, access boundaries, and data-retention expectations apply?
- How should tenant or customer boundaries be protected where multiple customers are supported?
- What audit information is needed for consequential actions?
- Which data rights, licensing, or jurisdictional restrictions apply to hazard and agricultural context data?

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. With authorized representative inputs, the described product context should provide the intended localized agricultural risk output and record relevant assumptions.
2. Outputs should be traceable to input sources and to the applicable versions of schemas, forecasting logic, or risk definitions, once those concepts are defined.
3. Missing, malformed, unauthorized, or stale inputs should be handled explicitly rather than producing fabricated risk results.
4. Access boundaries should prevent cross-customer data exposure, and sensitive actions should be auditable where relevant.
5. Human assessment or approval should remain in control for consequential agricultural decisions where appropriate.
6. Forecast and risk outputs should be evaluated against representative historical and observed conditions before any accuracy or impact claim is made.

## Evidence required before claims are made

Do not claim forecast accuracy, reliable hazard prediction, avoided crop loss, yield improvement, economic benefit, or production readiness without evidence appropriate to the exact claim, crop, region, time horizon, and hazard.

Useful evidence may eventually include representative crop/field fixtures, historical and observed hazard cases, expected risk interpretations, missing-data and uncertainty scenarios, repeatable evaluation procedures, security/privacy checks, and feedback from intended users. The exact evidence set and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. In particular, it does not choose a technology stack, weather or climate data provider, sensor, satellite source, geographic resolution, forecasting method, model, scoring algorithm, database, API, integration pattern, deployment platform, distribution form, or release process.

Those decisions should follow validated user needs, available data rights, representative crop/field scenarios, and measurable requirements rather than being inferred from this discovery note.
