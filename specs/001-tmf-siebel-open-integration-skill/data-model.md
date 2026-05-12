# Data Model: TMF/Siebel Open Integration Agent Skill

## Entity: SkillInvocation

- `id`
- `userRequest`
- `integrationDirection`: `inbound-api`, `outbound-event`, or `both`
- `targetTmfApi`
- `targetTmfVersion`
- `createdAt`
- `reviewPolicy`

## Entity: UseCasePattern

- `id`
- `name`
- `description`
- `tmfApis`
- `tmfResources`
- `tmfEvents`
- `requiredSiebelCapabilities`
- `standardSchemaFit`
- `extensionImplications`
- `validationRules`
- `approvalStatus`
- `version`

## Entity: GrammarEntry

- `id`
- `sourcePhrasePatterns`
- `structuredIntent`
- `integrationDirection`
- `tmfApi`
- `tmfResourceOrEvent`
- `operation`
- `siebelCapabilities`
- `mappingPatterns`
- `extensionPatterns`
- `confidenceGuidance`
- `reviewStatus`
- `approvalStatus`
- `versionHistory`

## Entity: KnowledgeModelUpdate

- `id`
- `triggeringInvocationId`
- `reason`
- `proposedEntry`
- `affectedUseCases`
- `rationale`
- `reviewStatus`
- `approvalStatus`

## Entity: TmfArtifact

- `apiName`
- `apiVersion`
- `resource`
- `operation`
- `eventType`
- `fieldPath`
- `isStandard`
- `isExtension`
- `schemaSource`

## Entity: SiebelArtifact

- `artifactType`
- `name`
- `description`
- `operation`
- `fieldPath`
- `metadataSource`
- `confidence`

## Entity: MappingRule

- `id`
- `direction`
- `tmfFieldPath`
- `siebelFieldPath`
- `transformationSummary`
- `jsonataExpressionRef`
- `dataType`
- `cardinality`
- `required`
- `defaultValue`
- `validationRuleRef`
- `rationale`
- `confidence`
- `reviewStatus`

## Entity: JsonataArtifact

- `id`
- `name`
- `direction`
- `usageContext`
- `expression`
- `inputExample`
- `outputExample`
- `assumptions`
- `validationStatus`
- `reviewStatus`

## Entity: ReviewRecord

- `id`
- `artifactType`
- `artifactId`
- `reviewStatus`
- `reviewer`
- `decision`
- `comments`
- `decidedAt`

