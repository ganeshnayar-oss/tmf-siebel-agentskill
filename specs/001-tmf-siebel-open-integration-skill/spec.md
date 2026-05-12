# Feature Specification: TMF/Siebel Open Integration Agent Skill

**Feature Branch**: `001-tmf-siebel-open-integration-skill`  
**Created**: 2026-05-12  
**Status**: Draft  
**Input**: `/Users/GNAYAR/Documents/TMF Open API Agent/requirements.md`  
**Requirements Source**: `requirements-source.md`

## User Scenarios And Testing

### Primary User Story

As an integration designer, I want to describe a TMF inbound API or outbound event in natural language so that an AI Agent can use a reusable skill to identify the relevant TMF artifacts, determine required Siebel Open Integration services or Siebel APIs, produce mapping specifications, generate JSONata expressions, and route the resulting design artifacts for human review.

### Scenario 1: Create Inbound TMF Product Order API

**Given** a user asks to create a TMF Product Order inbound API for Siebel  
**And** the request includes use cases such as order submission, order validation, multiple billing profiles, product configuration, appointment selection, and order status tracking  
**When** the AI Agent invokes the skill  
**Then** the skill identifies TMF622 Product Ordering Management as the likely TMF API  
**And** checks the grammar or knowledge model for matching use case patterns  
**And** determines standard schema fit or extension needs  
**And** recommends the Siebel Open Integration services or Siebel APIs required  
**And** generates mapping specifications and JSONata expressions  
**And** marks the artifacts as ready for human review by default.

### Scenario 2: Create Outbound TMF Product Order Event

**Given** a user asks to create a TMF Product Order outbound event from Siebel  
**And** the event should be emitted when an order is submitted, revised, cancelled, or completed  
**When** the AI Agent invokes the skill  
**Then** the skill identifies the applicable TMF event model  
**And** determines Siebel event source candidates and triggering conditions  
**And** maps Siebel status transitions to TMF event payload fields  
**And** generates Siebel-to-TMF JSONata transformation expressions  
**And** marks event design, mapping, JSONata, and status mapping artifacts as ready for human review.

### Scenario 3: New Use Case Updates Knowledge Model

**Given** a user provides a use case that is not represented in the approved grammar or knowledge model  
**When** the skill analyzes the request  
**Then** it proposes a structured grammar or knowledge model update  
**And** includes classification, TMF resources or events, Siebel capabilities, mappings, extension implications, validation rules, examples, and rationale  
**And** does not treat the proposed update as approved until it passes human review.

## Functional Requirements

- **FR-001**: The skill shall accept natural language requests for inbound TMF APIs and outbound TMF events implemented over or emitted from Siebel.
- **FR-002**: The skill shall classify each request as inbound API, outbound event, or both.
- **FR-003**: The skill shall identify the relevant TMF Open API, resource, operation, event type, and version assumptions.
- **FR-004**: The skill shall check the grammar or knowledge model before generating recommendations.
- **FR-005**: The skill shall reuse approved grammar or knowledge model entries when they match the requested use case or implementation pattern.
- **FR-006**: The skill shall propose reviewable grammar or knowledge model updates when a new use case, mapping, extension, Siebel capability, or implementation pattern is identified.
- **FR-007**: The skill shall analyze user-specified use cases as first-class design inputs.
- **FR-008**: The skill shall assess whether the standard TMF schema supports each requested use case.
- **FR-009**: The skill shall recommend TMF schema extensions when standard TMF support is insufficient.
- **FR-010**: The skill shall identify Siebel Open Integration services, Siebel APIs, business services, workflows, integration objects, business objects, or business components required for the requested capability.
- **FR-011**: The skill shall generate TMF-to-Siebel and Siebel-to-TMF mapping specifications.
- **FR-012**: The skill shall generate JSONata expressions compatible with Siebel Open Integration.
- **FR-013**: The skill shall support JSONata generation for inbound request mapping, inbound response mapping, outbound event payload mapping, error mapping, conditional transformation, defaults, arrays, cardinality, status normalization, timestamp formatting, and extension fields.
- **FR-014**: The skill shall generate sample TMF and Siebel request, response, or event payloads when enough structure is known.
- **FR-015**: The skill shall generate validation rules for required fields, cardinality, code mappings, extension placement, and unmapped fields.
- **FR-016**: The skill shall maintain traceability from user request to use case, TMF artifact, Siebel artifact, mapping rule, JSONata expression, validation rule, and rationale.
- **FR-017**: The skill shall route generated artifacts for human review by default.
- **FR-018**: The skill shall support configurable human review policies.
- **FR-019**: The skill shall always identify high-impact or uncertain decisions as review candidates unless an authorized policy explicitly overrides review.
- **FR-020**: The skill shall treat provided TMF schema files as authoritative over built-in TMF knowledge.
- **FR-021**: The skill shall be portable across Codex and other compatible agentic platforms.

## Key Entities

- **Skill Invocation**: A single user request processed by the AI Agent using the skill.
- **Use Case Pattern**: A reusable representation of a business capability such as multiple billing profiles or outbound order status event.
- **Grammar Entry**: Approved or proposed knowledge model item that maps natural language intent to structured TMF and Siebel implementation intent.
- **TMF Artifact**: TMF API, resource, operation, schema field, extension, event type, or payload structure.
- **Siebel Artifact**: Siebel Open Integration service, Siebel API, business service, workflow, integration object, business object, or business component.
- **Mapping Rule**: A field-level or object-level rule connecting TMF and Siebel payload structures.
- **JSONata Artifact**: A Siebel Open Integration-compatible JSONata expression with usage context and assumptions.
- **Review Record**: Status and rationale for human review of generated artifacts.

## Acceptance Criteria

- The skill can convert an inbound TMF Product Order request into a structured design package.
- The skill can convert an outbound TMF Product Order event request into a structured event design package.
- The skill checks existing grammar or knowledge model entries before making recommendations.
- The skill proposes reviewable grammar or knowledge model updates for new use cases.
- The skill generates mapping specs and JSONata expressions with traceability.
- Human review is default-on and visible in generated artifact status.

## Assumptions

- Enterprise Siebel metadata may be unavailable during early design and may be added later.
- TMF OpenAPI or schema files may be unavailable; built-in TMF knowledge is acceptable for initial recommendations.
- Generated JSONata must be validated against examples before production adoption.
- Human review is part of the normal workflow, not an exception path.

## Open Questions

- Where will approved grammar or knowledge model entries be stored?
- What approval roles can accept grammar/model updates?
- What exact Siebel Open Integration metadata format will be available?
- Which JSONata runtime/version constraints apply in the target Siebel Open Integration environment?
- Should the skill create files directly, return artifacts in chat, or support both?
