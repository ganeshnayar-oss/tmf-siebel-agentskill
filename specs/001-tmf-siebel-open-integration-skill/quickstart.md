# Quickstart: Using The TMF/Siebel Open Integration Agent Skill

## 1. Start With A Natural Language Request

Example inbound request:

```text
Create a TMF Product Order inbound API for Siebel that supports order submission, order validation, multiple billing profiles, product configuration, appointment selection, and order status tracking.
```

Example outbound request:

```text
Create a TMF Product Order outbound event from Siebel when an order is submitted, revised, cancelled, or completed.
```

## 2. Classify The Request

The skill classifies the request as:

- Inbound TMF API.
- Outbound TMF event.
- Both inbound API and outbound event.

## 3. Check Grammar Or Knowledge Model

The skill checks whether the requested use cases and patterns already exist in the approved grammar or knowledge model.

If a match exists, it reuses the approved pattern.

If no match exists, it proposes a reviewable knowledge model update.

## 4. Generate Design Artifacts

The skill produces:

- TMF API/resource/event identification.
- Use case analysis.
- TMF schema fit/gap assessment.
- Siebel artifact recommendations.
- Mapping specification.
- JSONata expressions for Siebel Open Integration.
- Validation rules.
- Sample payloads when possible.
- Traceability matrix.

## 5. Route For Review

Generated artifacts are marked as ready for human review by default.

Review may be reduced or disabled by policy, but high-impact items remain review candidates unless explicitly overridden by an authorized policy.

