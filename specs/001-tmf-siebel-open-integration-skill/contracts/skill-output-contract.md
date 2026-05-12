# Contract: Skill Output Package

Every skill invocation should produce a structured output package with the following sections when applicable.

## Required Sections

- `summary`
- `integrationDirection`
- `userRequest`
- `tmfIdentification`
- `useCaseAnalysis`
- `grammarOrKnowledgeModelCheck`
- `siebelArtifactRecommendations`
- `mappingSpecifications`
- `jsonataArtifacts`
- `validationRules`
- `traceability`
- `reviewStatus`
- `assumptions`
- `openQuestions`

## Grammar Or Knowledge Model Check

Must include:

- Whether a matching approved entry was found.
- Which entry was reused, if applicable.
- Whether a proposed update was generated.
- Review status for the proposed update.

## Review Status

Must identify whether the output is:

- `ready-for-review`
- `approved`
- `rejected`
- `revised-after-review`
- `generated-without-review-by-policy`

