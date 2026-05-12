# Implementation Plan: TMF/Siebel Open Integration Agent Skill

**Spec**: `spec.md`  
**Requirements Source**: `requirements-source.md`  
**Constitution**: `/Users/GNAYAR/Documents/TMF Open API Agent/.specify/memory/constitution.md`  
**Status**: Draft

## Technical Context

The implementation will define a reusable AI Agent skill for TMF Open API and Siebel Open Integration design. The skill should be usable in Codex and portable to other agentic platforms by separating domain workflow and templates from platform packaging.

The first implementation should produce structured Markdown and JSON artifacts. It does not need to execute Siebel Open Integration or deploy APIs.

## Constitution Check

- Skill, not agent framework: Passed.
- Human review by default: Passed.
- Grammar first, then generation: Passed.
- Siebel Open Integration compatibility: Passed.
- TMF schemas optional but authoritative: Passed.
- Traceability and explainability: Passed.
- Portability: Passed.

## Proposed Artifact Structure

```text
tmf-siebel-open-integration-skill/
  SKILL.md
  templates/
    inbound-api-design.md
    outbound-event-design.md
    mapping-spec.md
    jsonata-artifact.md
    review-record.md
    knowledge-model-update.md
  schemas/
    knowledge-model.schema.json
    skill-output.schema.json
    review-policy.schema.json
  examples/
    tmf622-product-order-inbound.md
    tmf622-product-order-outbound-event.md
  validators/
    jsonata-validation-guide.md
```

## Implementation Phases

### Phase 1: Skill Workflow

Create the skill instructions that guide the AI Agent through:

- Request classification.
- Grammar or knowledge model lookup.
- TMF API/resource/event identification.
- Use case analysis.
- Siebel capability discovery.
- TMF schema fit/gap assessment.
- Mapping and JSONata generation.
- Validation and traceability.
- Human review routing.
- Proposed grammar/model updates.

### Phase 2: Templates And Contracts

Create reusable templates and schemas for:

- Inbound API design.
- Outbound event design.
- Mapping specification.
- JSONata artifact.
- Review record.
- Grammar or knowledge model entry.
- Grammar or knowledge model update.

### Phase 3: Examples

Create worked examples for:

- TMF622 Product Order inbound API.
- TMF622 Product Order outbound event.
- New use case causing a proposed knowledge model update.

### Phase 4: Validation Guidance

Define validation guidance for:

- JSONata syntax and sample transformation testing.
- Required TMF and Siebel field coverage.
- Cardinality checks.
- Status and reason code mapping.
- Extension field placement.
- Review policy compliance.

## Data Model Summary

See `data-model.md` for the structured entities and relationships used by the skill.

## Contracts

Contracts are defined in:

- `contracts/skill-output-contract.md`
- `contracts/knowledge-model.schema.json`
- `contracts/review-policy.schema.json`
- `contracts/jsonata-artifact.schema.json`

## Risks

- Siebel API selection can be inaccurate without enterprise metadata.
- TMF schema assumptions can vary by version.
- JSONata compatibility depends on the Siebel Open Integration runtime.
- Grammar/model updates may become noisy without strong review discipline.

## Mitigations

- Treat user-provided schemas and metadata as authoritative.
- Mark assumptions and confidence levels explicitly.
- Require review by default.
- Keep grammar/model updates proposed until approved.
- Validate generated JSONata against sample payloads.
