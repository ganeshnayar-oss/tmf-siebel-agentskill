# Requirements Document: AI Agent Skill for TMF Open API Design and Siebel Open Integration Mapping

## 1. Objective

Create a reusable AI Agent skill that enables an AI Agent, running on Codex or another agentic platform, to assist users in designing TMF Open API integrations for Siebel using Siebel Open Integration.

The skill shall allow users to describe, in natural language, the inbound TMF API or outbound TMF event they want to create for Siebel. The AI Agent shall use this skill to analyze the requested API capability, identify the relevant TMF Open API specification and resource model, determine the Siebel services or APIs required, recommend any TMF schema extensions needed for the requested use cases, and generate Siebel Open Integration-compatible JSONata expressions for mapping and transformation.

The scope of this effort is the reusable skill capability, not the underlying AI Agent framework. The skill shall define the domain knowledge, workflow, grammar or knowledge model, artifact templates, validation approach, and examples required for an AI Agent to perform TMF Open API design and Siebel Open Integration mapping work.

## 2. Background and Business Problem

Today, integration designers manually analyze TMF Open API specifications, Siebel capabilities, Siebel Open Integration constructs, business use cases, existing mappings, and enterprise extension patterns to determine how a TMF API or event should be implemented over Siebel.

For example, creating a TMF Product Order inbound API may require analysis of use cases such as order submission, order validation, multiple billing profiles, product configuration, appointment selection, and order status tracking. Some of these use cases may be supported by the standard TMF schema, while others may require TMF schema extensions or enterprise-specific mapping rules.

Similarly, creating a TMF Product Order outbound event from Siebel may require identification of the Siebel event source, triggering conditions, status transitions, event payload structure, and JSONata transformation logic required to produce the TMF event payload.

This process is time-consuming, dependent on specialized knowledge, and prone to inconsistency. A reusable AI Agent skill can reduce manual effort and improve design consistency by guiding the AI Agent through a governed, traceable, and validation-oriented workflow.

## 3. Conceptual Architecture

```text
User
  -> natural language request
AI Agent
  -> invokes specialized skill
TMF/Siebel Open Integration Skill
  -> applies grammar, knowledge model, examples, templates, and validation rules
Generated design artifacts
  -> reviewed and refined by user or architect
```

The user interacts with an AI Agent. The AI Agent uses this skill to perform specialized TMF Open API and Siebel Open Integration design tasks. The skill should be portable across agentic platforms, even if the first implementation is packaged for Codex.

## 4. Scope

### 4.1 In Scope

The skill shall support:

- Natural language requests for inbound TMF APIs implemented over Siebel.
- Natural language requests for outbound TMF events emitted from Siebel.
- Identification of relevant TMF Open APIs, resources, operations, and event models.
- Analysis of user-specified business use cases.
- Fit/gap assessment against standard TMF Open API schemas.
- Recommendation of TMF schema extensions when required.
- Identification of Siebel Open Integration services, Siebel APIs, business services, workflows, integration objects, business objects, or business components required to support the API or event.
- Generation of TMF-to-Siebel and Siebel-to-TMF mapping specifications.
- Generation of JSONata expressions compatible with Siebel Open Integration.
- Generation of validation rules, sample payloads, and traceability artifacts.
- Default human review of generated recommendations and artifacts, with configurable review policies.
- Grammar or knowledge model lookup before generating recommendations.
- Grammar or knowledge model update recommendations when new use cases, mappings, extensions, or Siebel implementation patterns are identified.

### 4.2 Out of Scope

The skill shall not include:

- Building a new AI Agent framework.
- Building a new agentic runtime or orchestration platform.
- Replacing enterprise architecture review or API governance.
- Deploying integrations directly into production without review.
- Guaranteeing accurate Siebel API selection when required Siebel metadata is unavailable.

## 5. User Interaction Requirements

The skill shall enable the AI Agent to accept natural language input such as:

```text
Create a TMF Product Order inbound API for Siebel that supports order submission, order validation, multiple billing profiles, product configuration, appointment selection, and order status tracking.
```

```text
Create a TMF Product Order outbound event from Siebel when an order is submitted, revised, cancelled, or completed.
```

```text
Create a TMF Customer Management inbound API for Siebel to create and update customer accounts with contacts, billing account references, and address validation.
```

```text
Create a TMF Trouble Ticket outbound event from Siebel when a service request is created, updated, assigned, resolved, or closed.
```

The skill shall guide the AI Agent to ask clarification questions when the request is ambiguous, incomplete, or depends on missing enterprise-specific Siebel or TMF information.

## 6. Functional Requirements

### 6.1 Natural Language Interpretation

The skill shall enable the AI Agent to interpret natural language requests that describe desired TMF API capabilities, outbound event behavior, target Siebel behavior, and business use cases.

The interpretation shall identify:

- Whether the request is for an inbound API, outbound event, or both.
- The target TMF Open API, if stated or inferable.
- The requested business use cases.
- The expected business outcome.
- The required request, response, or event behavior.
- Any likely schema extensions or enterprise-specific rules.

### 6.2 TMF Open API Identification

The skill shall help the AI Agent identify the relevant TMF Open API based on the user's request. Examples include:

- TMF620 Product Catalog Management.
- TMF622 Product Ordering Management.
- TMF629 Customer Management.
- TMF632 Party Management.
- TMF637 Product Inventory Management.
- TMF641 Service Ordering Management.
- TMF642 Alarm Management.
- TMF646 Appointment Management.
- TMF648 Quote Management.
- TMF652 Resource Order Management.
- TMF656 Service Problem Management.
- TMF666 Account Management.
- TMF681 Communication Management.

The skill shall allow the AI Agent to use built-in TMF Open API knowledge for initial recommendations. If formal TMF OpenAPI, swagger, schema, or enterprise-specific TMF files are provided, the skill shall treat those files as authoritative for version-specific validation and artifact generation.

### 6.3 Inbound TMF API Design

For inbound TMF APIs, the skill shall guide the AI Agent to determine:

- The TMF API and version assumptions.
- The relevant operation or operations, such as create, retrieve, update, patch, delete, validate, or submit.
- The TMF resources involved.
- The required request payload structure.
- The expected response payload structure.
- The Siebel service or API sequence required to implement the inbound behavior.
- The request mapping from TMF payload to Siebel payload.
- The response mapping from Siebel payload to TMF payload.
- Error mapping between Siebel errors and TMF error structures.
- Required validation and enrichment logic.

### 6.4 Outbound TMF Event Design

For outbound TMF events, the skill shall guide the AI Agent to determine:

- The event-producing Siebel source, such as business service, workflow, business component, event framework, or integration object.
- The triggering condition, such as status change, object creation, object update, cancellation, completion, or assignment.
- The applicable TMF event type and event payload structure.
- The event field mapping from Siebel source data to TMF event data.
- Required status, reason code, lifecycle state, and timestamp mappings.
- Filtering rules for events that should or should not be published.
- Event correlation identifiers and external references.
- JSONata transformation logic for the outbound event payload.

### 6.5 Use Case Analysis

The skill shall support user-specified use cases as first-class inputs. Use cases shall drive:

- Lookup against the existing grammar or knowledge model.
- Identification of known use case patterns.
- Detection of new or unsupported use case patterns.
- TMF resource and operation selection.
- Siebel service selection.
- Extension decisions.
- Mapping rules.
- Validation rules.
- Sample payload generation.
- Traceability.

When a requested use case is not represented in the existing grammar or knowledge model, the skill shall guide the AI Agent to propose a structured update. The proposed update shall include the use case classification, related TMF API resources or events, required Siebel capabilities, expected mappings, extension implications, validation rules, examples, rationale, and human review status.

Example use cases for TMF Product Order may include:

- Submit product order.
- Validate product order before submission.
- Support multiple billing profiles.
- Capture product configuration.
- Capture appointment selection.
- Associate order items to billing accounts.
- Track order status.
- Revise order.
- Cancel order.
- Emit order status change events.

### 6.6 TMF Schema Fit/Gap and Extension Recommendation

The skill shall guide the AI Agent to determine whether the requested use cases are supported by the standard TMF schema.

When the standard schema is insufficient, the skill shall help the AI Agent recommend a TMF extension. The recommendation shall include:

- Resource or object to be extended.
- Extension field name.
- Data type.
- Cardinality.
- Example structure.
- Rationale.
- Mapping impact.
- Backward compatibility considerations.
- Human review status.

The skill shall distinguish between:

- Standard TMF fields.
- Existing enterprise extensions.
- Newly proposed extensions.
- Fields that should not be extended without architecture review.

### 6.7 Siebel Open Integration and Siebel API Discovery

The skill shall guide the AI Agent to identify the Siebel capabilities required to implement the requested TMF API or event.

Potential Siebel artifacts may include:

- Siebel Open Integration services.
- Siebel REST APIs.
- Siebel SOAP services.
- Siebel business services.
- Siebel workflows.
- Siebel integration objects.
- Siebel business objects and business components.
- Siebel data maps.
- Siebel event sources.
- Enterprise-specific integration services.

The skill shall generate recommendations with rationale and confidence levels. When multiple Siebel implementation paths are possible, the skill shall present alternatives and identify what additional metadata is needed to decide.

### 6.8 JSONata Generation for Siebel Open Integration

The skill shall generate JSONata expressions compatible with Siebel Open Integration.

JSONata expressions shall support:

- TMF request to Siebel request transformation.
- Siebel response to TMF response transformation.
- Siebel source data to TMF outbound event transformation.
- Field renaming.
- Nested object construction.
- Array handling.
- Cardinality transformation.
- Conditional mapping.
- Default values.
- Code and status normalization.
- Date and timestamp formatting.
- Null and missing value handling.
- Extension field population.
- Error payload mapping, where applicable.

The skill shall include comments or explanation outside the JSONata expression describing the mapping intent, assumptions, and any required lookup values.

### 6.9 Mapping Specification Generation

The skill shall generate a mapping specification for each relevant API operation or event.

Each mapping entry shall include:

- TMF field path.
- Siebel field path.
- Direction of mapping.
- Transformation logic.
- JSONata expression or expression reference.
- Data type.
- Cardinality.
- Required or optional status.
- Default value, if applicable.
- Validation rule, if applicable.
- Rationale or assumption.

### 6.10 Grammar or Knowledge Model

The skill shall rely on a structured grammar, ontology, or knowledge model to interpret natural language and map it to implementation intent.

The skill shall check the existing grammar or knowledge model before generating recommendations. If the requested use case, TMF pattern, Siebel capability, mapping rule, or extension pattern already exists, the skill shall reuse the approved model entry and preserve traceability to it.

If the requested use case or implementation pattern is new, incomplete, or materially different from existing model entries, the skill shall propose an update to the grammar or knowledge model. The update shall be treated as a reviewable artifact and shall not become an approved rule until accepted through the configured human review process.

The grammar or knowledge model shall capture:

- Integration direction: inbound API or outbound event.
- TMF API name.
- TMF API version, when known.
- TMF resource.
- TMF operation.
- TMF event type.
- Business use case.
- Required capability.
- Siebel domain object.
- Siebel API, service, workflow, or integration object.
- Mapping rule.
- Transformation rule.
- Validation rule.
- Extension requirement.
- Cardinality.
- Confidence level.
- Ambiguity markers.
- Review status.
- Approval status.
- Source use case or project reference.
- Version history.

Example structured interpretation:

```json
{
  "integrationDirection": "inbound",
  "tmfApi": "TMF622 Product Ordering Management",
  "useCases": [
    "Submit product order",
    "Support multiple billing profiles",
    "Capture appointment selection"
  ],
  "resource": "ProductOrder",
  "operation": "createProductOrder",
  "standardSchemaFit": "Partial fit",
  "extensionRequired": true,
  "extensionCandidate": "ProductOrderItem.billingProfileRef[]",
  "siebelCapabilitiesRequired": [
    "Validate order",
    "Query customer billing profiles",
    "Associate billing profile to order item",
    "Capture appointment",
    "Submit order"
  ],
  "jsonataRequired": true,
  "confidence": "Medium"
}
```

## 7. Input Requirements

The skill shall support the following inputs:

- Natural language description of the desired inbound TMF API or outbound TMF event.
- Business use cases to be supported.
- Target TMF Open API name, if known.
- Target TMF Open API version, if known.
- Integration direction, if known.
- Siebel Open Integration metadata, if available.
- Siebel API catalog or service metadata, if available.
- Siebel business service, workflow, integration object, business object, or business component descriptions, if available.
- Sample Siebel request and response payloads, if available.
- Sample TMF request and response payloads, if available.
- Existing enterprise mapping rules, if available.
- Existing TMF extensions or enterprise schema standards, if available.
- Lookup tables, status mappings, reason code mappings, and reference data, if available.

TMF OpenAPI, swagger, and schema files shall be optional. The AI Agent may use the skill's built-in TMF knowledge for initial analysis and recommendations. When formal schema files are provided, they shall be treated as the authoritative source for version-specific fields, constraints, examples, and validation.

## 8. Output Requirements

The skill shall enable the AI Agent to produce the following outputs:

- Identified integration direction: inbound API, outbound event, or both.
- Identified TMF Open API and version assumptions.
- Relevant TMF resources, operations, and event types.
- Supported use case analysis.
- Standard TMF schema fit/gap assessment.
- Recommended TMF schema extensions, if required.
- Recommended Siebel Open Integration services and Siebel APIs.
- TMF-to-Siebel mapping specification.
- Siebel-to-TMF mapping specification.
- JSONata transformation expressions for Siebel Open Integration.
- Validation rules.
- Error mapping rules.
- Sample TMF and Siebel request, response, or event payloads.
- Traceability matrix from use case to TMF operation or event, Siebel service, mapping rule, and JSONata expression.
- Assumptions, risks, and clarification questions.
- Confidence score for major recommendations.
- Human review status for generated artifacts, extensions, ambiguous mappings, and uncertain Siebel API selections.

## 9. Traceability Requirements

The skill shall maintain traceability across generated recommendations and artifacts.

Each design decision, mapping rule, or JSONata expression should be traceable to:

- User request.
- Business use case.
- TMF API.
- TMF resource, operation, or event.
- TMF standard field or extension field.
- Siebel service, API, business object, business component, workflow, or integration object.
- JSONata expression.
- Validation rule.
- Assumption or rationale.

## 10. Validation Requirements

The skill shall guide the AI Agent to validate generated artifacts where possible.

Validation should include:

- JSONata syntax validation.
- JSONata transformation testing against sample payloads.
- TMF payload structure validation.
- Siebel payload structure validation.
- Required field validation.
- Cardinality validation.
- Status and code mapping validation.
- Extension naming and placement validation.
- Identification of unmapped required fields.
- Identification of ambiguous mappings.
- Identification of missing Siebel metadata.

## 11. Governance Requirements

The skill shall guide the AI Agent to use human review by default for generated recommendations and artifacts.

Human review policy shall be configurable. By default, review shall be enabled. A user or enterprise administrator may configure the skill to reduce or disable review for selected low-risk outputs, but high-impact decisions shall always remain reviewable unless explicitly overridden by an authorized policy.

The AI Agent shall clearly identify whether each generated artifact is:

- Ready for human review.
- Approved.
- Rejected.
- Revised after review.
- Generated without review because review was disabled by policy.

The AI Agent shall always request or recommend review for:

- Generated TMF API or event design artifacts.
- Generated JSONata expressions intended for Siebel Open Integration.
- Generated mapping specifications.
- Proposed grammar or knowledge model updates.
- Proposed TMF schema extensions.
- Ambiguous Siebel API or service selection.
- Multiple possible implementation paths.
- Missing Siebel metadata.
- Missing required TMF fields.
- Non-standard mappings.
- Error mapping decisions.
- Security-sensitive fields.
- Business rules that cannot be inferred confidently.
- Use cases that may conflict with TMF conformance or enterprise API standards.

Each flagged item shall include rationale, confidence level, and recommended next action.

## 12. Non-Functional Requirements

The skill shall be:

- Portable: usable by an AI Agent running on Codex or another agentic platform.
- Explainable: recommendations must include rationale and assumptions.
- Configurable: enterprise-specific TMF, Siebel, and Siebel Open Integration rules should be supported.
- Reusable: approved mappings, examples, and grammar rules should be reusable for future APIs and events.
- Auditable: generated artifacts should include traceability and version information.
- Extensible: new TMF APIs, Siebel APIs, event patterns, and mapping rules should be addable over time.
- Governed: human review should be enabled by default, and high-impact design decisions should require review before adoption.
- Secure: sensitive Siebel metadata, credentials, and customer data must be handled according to enterprise security policies.
- Deterministic where possible: structured templates, validation rules, and approved examples should reduce variation in generated outputs.

## 13. Example: Inbound TMF Product Order API

### 13.1 User Request

```text
Create a TMF Product Order inbound API for Siebel that supports order submission, order validation, multiple billing profiles, product configuration, appointment selection, and order status tracking.
```

### 13.2 Expected Skill-Guided AI Agent Behavior

The AI Agent should identify TMF622 Product Ordering Management as the likely target TMF Open API. It should determine the relevant ProductOrder resources, operations, request payloads, response payloads, and status behavior.

The AI Agent should analyze each requested use case and determine whether the standard TMF622 schema supports it. If support for multiple billing profiles requires an extension, the AI Agent should recommend the extension location, structure, cardinality, and rationale.

The AI Agent should identify the Siebel Open Integration services, Siebel APIs, business services, workflows, integration objects, business objects, or business components needed to:

- Validate the incoming product order.
- Create or submit the Siebel order.
- Query and validate customer billing profiles.
- Associate billing profiles with order items.
- Capture product configuration.
- Capture appointment information.
- Retrieve or return order status.

The AI Agent should generate:

- Mapping specifications for TMF request to Siebel request.
- Mapping specifications for Siebel response to TMF response.
- JSONata expressions compatible with Siebel Open Integration.
- Extension recommendation, if required.
- Validation rules.
- Sample request and response payloads.
- Traceability from use case to TMF field, Siebel service, and JSONata expression.

## 14. Example: Outbound TMF Product Order Event

### 14.1 User Request

```text
Create a TMF Product Order outbound event from Siebel when an order is submitted, revised, cancelled, or completed.
```

### 14.2 Expected Skill-Guided AI Agent Behavior

The AI Agent should identify the applicable TMF Product Order event model and determine the required event payload structure.

The AI Agent should identify the Siebel source of the event, such as a business component update, workflow event, business service, or Siebel Open Integration event source.

The AI Agent should determine:

- Which Siebel status values correspond to submitted, revised, cancelled, and completed.
- Which status transitions should trigger outbound events.
- Which events should be filtered out.
- Which identifiers should be used for event correlation.
- Which Siebel fields should populate the TMF event payload.
- Which JSONata expressions are required to transform the Siebel event payload into the TMF event payload.

The AI Agent should generate:

- Event trigger design.
- TMF event payload mapping.
- Siebel-to-TMF JSONata transformation.
- Status mapping table.
- Event filtering rules.
- Sample outbound event payloads.
- Traceability from Siebel event source to TMF event field.

## 15. Success Criteria

The skill shall be considered successful if an AI Agent using it can:

- Accept a natural language request for a TMF inbound API or outbound event.
- Identify the relevant TMF Open API, resource, operation, or event.
- Analyze the requested business use cases.
- Determine whether standard TMF schema support is sufficient.
- Recommend TMF schema extensions when required.
- Identify the appropriate Siebel Open Integration services and Siebel APIs.
- Generate usable TMF-to-Siebel and Siebel-to-TMF mapping specifications.
- Generate valid JSONata expressions for Siebel Open Integration.
- Produce sample payloads and validation rules.
- Provide traceability from use case to TMF artifact, Siebel artifact, mapping rule, and JSONata expression.
- Check the grammar or knowledge model before generating recommendations.
- Propose grammar or knowledge model updates for new use cases or implementation patterns.
- Route generated artifacts through human review by default, while allowing review behavior to be configured by policy.
- Always identify uncertain or high-impact decisions as review candidates.
- Reduce manual analysis effort and improve consistency in TMF Open API design over Siebel.
