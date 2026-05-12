# Research Notes: TMF/Siebel Open Integration Agent Skill

## Decision: Deliver A Skill Rather Than An Agent Framework

The user will interact with an AI Agent, but the project deliverable is the reusable skill that gives the agent TMF/Siebel Open Integration expertise.

**Rationale**: This keeps the project portable across Codex and other agentic platforms.

## Decision: Human Review Is Default-On

Generated artifacts are reviewable by default. Review may be configured, but high-impact decisions remain review candidates unless an authorized policy overrides review.

**Rationale**: TMF extensions, Siebel API selections, JSONata mappings, and knowledge model updates can affect production integrations and enterprise API governance.

## Decision: Grammar/Knowledge Model Is A Governed Asset

The skill checks existing grammar/model entries before generating recommendations. New patterns become proposed updates, not automatically approved rules.

**Rationale**: This allows the skill to learn new use cases while preserving governance and consistency.

## Decision: TMF Schemas Are Optional But Authoritative

The skill can use built-in TMF knowledge when formal schema files are unavailable. Provided schemas override model knowledge.

**Rationale**: Early design should not be blocked, but implementation-grade outputs need version-specific validation.

## Decision: JSONata Is Generated For Siebel Open Integration

JSONata outputs must include usage context, direction, assumptions, examples, and review status.

**Rationale**: A JSONata expression alone is not enough for an implementation designer to trust or validate the mapping.

