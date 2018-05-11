## Version 2.0.0

In this version, the builder pattern was introduced for the enrichment models in the Discovery service. This changes the way these models are constructed. Below is an example of switching from the old `NluEnrichmentSemanticRoles` model to the new one. Changes to the other affected models (`EnrichmentOptions`, `NluEnrichmentEmotion`, `NluEnrichmentEntities`, `NluEnrichmentFeatures`, `NluEnrichmentKeywords`, `NluEnrichmentSentiment`) will follow the same pattern.

```java
// before
IBMDiscoveryV1Models.NluEnrichmentSemanticRoles semanticRoles
  = new IBMDiscoveryV1Models.NluEnrichmentSemanticRoles();
semanticRoles.setEntities(true);
semanticRoles.setKeywords(true);
semanticRoles.setLimit(5);
```

```java
// now
IBMDiscoveryV1Models.NluEnrichmentSemanticRoles semanticRoles
  = new IBMDiscoveryV1Models.NluEnrichmentSemanticRolesBuilder()
  .entities(true);
  .keywords(true);
  .limit(5)
  .build();
```

This pattern should also be consistent with the way other models are typically built up in the SDK.