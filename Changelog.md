## Version 1.0.1

_2018-2-20_

- Fix: Compilation error preventing some users from successfully deploying
- Fix: Issue with sending/receiving dynamic objects to/from API
- Fix: Variable naming causing issues with Personality Insights
- New: Self-paced Conversation lab in `examples/conversation` folder

## Version 1.0.0

_2018-1-5_

#### Conversation
- New: `append` parameter added to `updateWorkspace()` method
- New: `listAllLogs()` method, along with new associated models
- New: `CaptureGroup` model
- New: Added `groups` property to `RuntimeEntity` model

#### Discovery
- New: Added new version date `2017-11-07`
- New: `queryEntities()` method, along with new associated models
- New: `queryRelations()` method, along with new associated models
- New: `listTrainingExamples()` method, along with new associated models
- New: `CollectionUsage` model
- New: Changes to enrichments
  - Enrichments are now NLU-based, which adds many new models: `NluEnrichmentCategories`, `NluEnrichmentEntities`, `NluEnrichmentFeatures`, `NluEnrichmentKeywords`, `NluEnrichmentRelations`, `NluEnrichmentSemanticRoles`, `NluEnrichmentSentiment`
  - The main `EnrichmentOptions` model has been changed to reflect the new structure
- New: Added `collections` property to `IndexCapacity` model
- New: Added `resultMetadata` property to `QueryResult` and `QueryNoticesResult` models
- Change: `startOffset` and `endOffset` properties in `QueryPassages` model have changed from type `Double` to `Long`
- New: `QueryResultResultMetadata` model

#### Language Translator
- Change: Content types for `forcedGlossary`, `parallelCorpus`, and `monolingualCorpus` parameters in `createModel` method are assumed to be `application/octet-stream`, `application/octet-stream`, and `text/plain` respectively. There is no longer a parameter to specify the content types on the `CreateModelOptions` model.

#### Natural Language Classifier
- New: `ClassifyInput` model
- New: `ErrorResponse` model

#### Natural Language Understanding
- New: `DBpediaResource` model
- New: Added `mentions` property to `EntitiesOptions` and `EntitiesResult` models
- New: `EntityMention` model
- New: `FeaturesResults` model
- New: `Feed` model
- New: Added `image` and `feeds` properties to `MetadataResult` model
- New: `Parameters` model
- New: Added `location` property to `RelationArgument` model

#### Speech to Text
- New: `upgradeAcousticModel()` method, along with new associated models
- New: Added `versions` parameter to `AcousticModel` and `LanguageModel` models
- New: Added `versionTest` parameter to `CreateJobOptions` model

#### Text to Speech
- New: Added `accept` property to `SynthesizeOptions` model

#### Tone Analyzer - None!

#### Visual Recognition
- New: Added `customClasses` property to `ClassifiedImages` model

## Version 0.6.0

_2017-12-28_
 
 * Fix: Incorrect 'discovery' reference in NLU Test Class
 * Fix: NLU analyze API with 'url' parameter option returns exception
 * New: Ensure scratch orgs created in Travis are always deleted

## Version 0.5.0

_2017-12-15_

 * New: Speech to Text v1 service

## Version 0.4.0

_2017-12-08_

 * New: Text to Speech v1 service

## Version 0.3.0

_2017-12-01_

 * New: Language Translator v2 service
 * New: Visual Recognition v3 service

## Version 0.2.0

_2017-11-17_

 * New: Natural Language Classifier v1 service
 * New: Natural Language Understanding v1 service
 * New: Personality Insights v3 service
 * New: Tone Analyzer v3 service
 * New: Add support for selecting specific services to deploy using Ant

## Version 0.1.0

_2017-11-05_

🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉  
🎉 🎉 The first release of the IBM Watson Salesforce SDK 🎉 🎉  
🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉 🎉  

 * New: Conversation v1 service.
 * New: Discovery v1 service.