# Project Constitution: TMF/Siebel Open Integration Agent Skill

## Core Principles

### I. Skill, Not Agent Framework

This project delivers a reusable AI Agent skill, not a new agent framework or runtime. The skill must define the domain workflow, grammar or knowledge model usage, artifact templates, validation approach, and review behavior needed by an AI Agent to perform TMF Open API and Siebel Open Integration design work.

### II. Human Review By Default

Generated recommendations and artifacts must be routed for human review by default. Review behavior may be configured by policy, but high-impact decisions must remain reviewable unless explicitly overridden by an authorized policy.

High-impact decisions include TMF schema extensions, Siebel API or service selection, JSONata expressions intended for Siebel Open Integration, mapping specifications, grammar or knowledge model updates, security-sensitive fields, and non-standard implementation patterns.

### III. Grammar First, Then Generation

The skill must check the existing grammar or knowledge model before generating recommendations. Approved entries must be reused when applicable. New or materially different use cases, mappings, extensions, or Siebel implementation patterns must produce proposed grammar or knowledge model updates as reviewable artifacts.

### IV. Siebel Open Integration Compatibility

Generated JSONata expressions must be intended for Siebel Open Integration. Mapping outputs must distinguish TMF-to-Siebel request transformations, Siebel-to-TMF response transformations, and Siebel-to-TMF outbound event transformations.

### V. TMF Schemas Are Optional But Authoritative

The skill may use built-in TMF Open API knowledge for initial recommendations. When formal TMF OpenAPI, swagger, schema, or enterprise-specific TMF files are provided, they must be treated as authoritative for version-specific fields, constraints, and validation.

### VI. Traceability And Explainability

Every generated design decision must be traceable to the user request, use case, TMF artifact, Siebel artifact, mapping rule, JSONata expression, validation rule, and rationale or assumption.

### VII. Portability

The skill should be portable across Codex and other compatible agentic platforms. Platform-specific packaging should be separated from the underlying prompts, grammar, templates, contracts, examples, and validation workflow.

## Governance

Changes to the constitution require review and explicit approval. Feature specs, implementation plans, and task lists must reference these principles and identify any deviations.

