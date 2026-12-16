## Data Processing Activities and Configurations

### Data Processing Activities

`fdri:DataProcessingActivity` is sub-classed from `prov:Activity` allowing it to reference an [`fdri:DataProcessingConfiguration`](https://nerc-ceh.github.io/fdri-ontology/#DataProcessingConfiguration) (sub-classed from `prov:Plan`) and an [`fdri:Agent`](https://nerc-ceh.github.io/fdri-ontology/#Agent) (sub-classed from `prov:Agent`) through a [qualified association](https://nerc-ceh.github.io/fdri-ontology/#provenance-and-activity.md), and allowing it to reference an [`fdri:ObservationDataset`](https://nerc-ceh.github.io/fdri-ontology/#ObservationDataset) (sub-classed from `prov:Entity`) through a [qualified usage](https://nerc-ceh.github.io/fdri-ontology/#provenance-and-activity.md).

An `fdri:DataProcessingActivity` is when an [`fdri:Agent`](https://nerc-ceh.github.io/fdri-ontology/#Agent) applies an [`fdri:DataProcessingConfiguration`](https://nerc-ceh.github.io/fdri-ontology/#DataProcessingConfiguration) to one or more input [`fdri:ObservationDataset`](https://nerc-ceh.github.io/fdri-ontology/#ObservationDataset) to generate or modify one or more output [`fdri:ObservationDataset`](https://nerc-ceh.github.io/fdri-ontology/#ObservationDataset).

```mermaid
---
  config:
    class:
      hideEmptyMembersBox: true
---
classDiagram
  class Plan["prov:Plan"]
  class DPConfig["fdri:DataProcessingConfiguration"]
  class Activity["prov:Activity"] {
    startedAtTime: xsd:dateTime
    endedAtTime: xsd:dateTime
  }
  class Association["prov:Association"]
  class Agent["prov:Agent"]
  class fAgent["fdri:Agent"]
  class DPActivity["fdri:DataProcessingActivity"]
  class Entity["prov:Entity"]
  class Usage["prov:Usage"]
  class Resource["dcat:Resource"]
  class Dataset["dcat:Dataset"]
  class ObsDataset["fdri:ObservationDataset"]
  Plan <|-- DPConfig
  Activity --> Association: prov_qualifiedAssociation
  Association --> Plan: prov_hadPlan
  Association --> Agent: prov_agent
  fAgent --|> Agent
  DPActivity --|> Activity
  Entity --> Activity: prov_wasGeneratedBy
  Entity --> Activity: fdri_wasModifiedBy
  Activity --> Usage: prov_qualifiedUsage
  Usage --> Entity: prov_entity
  Resource --|> Entity
  Dataset --|> Resource
  ObsDataset --|> Dataset
```

### Data Processing Configurations

To model data processing configurations, there are two broad options to consider depending on how such configuration information is mastered. If the configuration information is mastered and managed in the metadata store, then a structure is needed to represent individual configuration properties and their values. If the configuration is mastered and managed in an external system such as a source control repository, then it would be more sensible to only record a link to (a version of) that configuration rather than to try and reflect its content in the metadata store.

```mermaid
classDiagram
  class Plan["prov:Plan"]
  class DPConfig["fdri:DataProcessingConfiguration"]
  class DPConfigType["fdri:DataProcessingConfigurationType"]
  class IntDPConfig["fdri:InternalDataProcessingConfiguration"]
  class ExtDPConfig["fdri:ExternalDataProcessingConfiguration"]
  class Concept["skos:Concept"]
  class Activity["prov:Activity"]
  Plan <|-- DPConfig
  DPConfig --> DPConfigType: dct_type
  DPConfig <|-- IntDPConfig
  DPConfig <|-- ExtDPConfig
  DPConfigType --|> Concept
  Activity --> Plan: prov_hadPlan
```

An `fdri:DataProcessingConfiguration` may be soft-typed with an `fdri:DataProcessingConfigurationType` which is a concept drawn from a data processing configuration type controlled vocabulary.

There are two subclasses defined for `fdri:DataProcessingConfiguration`. `fdri:InternalDataProcessingConfiguration` resources store configuration properties and their values in the metadata store. `fdri:ExternalDataProcessingConfiguration` resources refer to a configuration file stored in a source control repository.

`fdri:DataProcessingConfiguration` is sub-classed from `prov:Plan` allowing it to be the target of the `prov:hadPlan` property on a `prov:Activity`. Such a `prov:Activity` would represent the execution of a processing run using the `fdri:DataProcessingConfiguration`.

### Internal Data Processing Configuration

The `fdri:InteralDataProcessingConfiguration` class provides a structure for keeping a complete historic record of the data processing methods applied to a data set. The configuration is modelled as a collection of items, each item representing a data processing method that is applied along with the arguments passed into that method. Methods and their parameters are modelled as SKOS concepts with the method concept having an additional property to relate the method to the parameters that it accepts.

```mermaid
---
  config:
    class:
      hideEmptyMembersBox: true
---
classDiagram
  direction LR
  class Plan["fdri:DataProcessingConfiguration"]
  class DPConfig["fdri:InternalDataProcessingConfiguration"]
  class COP["iop:Variable"]
  class EMFType["fdri:EnvironmentalMonitoringFacilityType"]
  class EMF["fdri:EnvironmentalMonitoringFacility"]
  class ConfigurationItem["fdri:ConfigurationItem"] {
    rawConfiguration: xsd:string
  }
  class DataProcessingConfigurationType["fdri:DataProcessingConfigurationType"]
  class Dataset["dcat:Dataset"]

  Plan <|-- DPConfig
  
  DPConfig --> EMF: fdri_appliesToFacility
  DPConfig --> EMFType: fdri_appliesToFacility
  DPConfig --> Dataset: fdri_appliesToDataset
  DPConfig --> ConfigurationItem: fdri_hadConfigurationItem
  DPConfig --> ConfigurationItem: fdri_hasCurrentConfigurationItem
  DPConfig --> DataProcessingConfigurationType: dct_type
```

An `fdri:InternalDataProcessingConfiguration` is used to capture a collection of configuration items that apply to part of the data processing pipeline.

The relation `fdri:appliesToFacility` relates a `fdri:DataProcessingConfiguration` to the `fdri:EnvironmentalMonitoringFacility` or `fdri:EnvironmentalMonitoringFacilityType` whose measurements are affected by the configuration.  The relation `fdri:appliesToDataset` relates an `fdri:DataProcessingConfiguration` to the dataset or datasets affected by the configuration.

> **NOTE**
> The use of `fdri:appliesToVariable` (not shown in the diagram above) to relate an `fdri:DataProcessingConfiguration` to the variable affected by the configuration is deprecated in favour of using  `fdri:appliesToDataset` and will be removed from the model.

The property `fdri:hasCurrentConfigurationItem` relates an `fdri:DataProcessingConfiguration` to one or more `fdri:ConfigurationItem`s, which provide the current set of configuration values for the processing. Each `fdri:ConfigurationItem` specifies a method (e.g. multiply, spike etc.); a property value (which may be a specific value or a min/max range); a `fdri:phenomenonInterval` which indicates the date range of the observations to be affected by the configuration item; and an `fdri:interval` which specifies the interval during which the configuration item applies. If `fdri:phenomenonInterval` is omitted, the configuration would be treated as applying to all observations processed during the `fdri:interval`

The relation `fdri:hadConfigurationItem` relates an `fdri:DataProcessingConfiguration` to the configuration items which were historically used by the configuration.

#### Configuration Item Structure

```mermaid
---
  config:
    class:
      hideEmptyMembersBox: true
---
classDiagram
  class PropertyValue["schema:PropertyValue"] {
    schema:value: rdfs:Literal
    schema:minValue: rdfs:Literal
    schema:maxValue: rdfs:Literal
    schema:valueReference: rdfs:Resource
    fdri:valueType: rdf:Resource
  }
  class ConfigurationItem["fdri:ConfigurationItem"] {
    rawConfiguration: xsd:string
  }
  class Param["fdri:ConfigurationParameter"]
  class Period["dcterms:PeriodOfTime"]
  class Method["fdri:DataProcessingMethod"]
  class Arg["fdri:ConfigurationArgument"]
  class ArgList["fdri:ConfigurationArgumentList"]
  class Flag["fdri:FlagValue"]
  class Concept["skos:Concept"]

  ConfigurationItem --> Method: fdri_method
  ConfigurationItem --> Period: fdri_interval
  ConfigurationItem --> Period: fdri_observationInterval
  ConfigurationItem --> Arg: fdri_argument
  ConfigurationItem --> Flag: fdri_operationFlag
  ConfigurationItem --> Flag: fdri_coreFlag
  Method --> Param: fdri_parameter
  Arg --> Param: fdri_parameter
  Arg --> PropertyValue: fdri_hasValue
  Arg --> ArgList: fdri_hasStructuredValue
  ArgList --> Arg: fdri_argument
  ConfigurationItem --> ConfigurationItem: dct_replaces
  Method --|> Concept-
  Param --|> Concept
```

An `fdri:ConfigurationItem` resource has:

* a required `fdri:method` property which specifies the configuration method
* a required `fdri:interval` property which specifies the processing data range during which the configuration item applies
* an optional `fdri:operationFlag` property which specifies which operational flag value should be used. This should be set for all correction, QC and infill configs.
* an optional `fdri:coreFlag` property which specifies which core flag value should be used. Currently intended for QC configs only, where we need to specify whether the core flag used should be "removed" or "suspicious". The processor will default to "removed" if not given.
* an optional `fdri:observationInterval` property which specifies the date range of the observations to which the configuration item applies
* zero or more `fdri:argument` properties that specify the arguments passed to the configuration method.
* an optional `dct:replaces` property which relates the `fdri:ConfigurationItem` to the preceding `fdri:ConfigurationItem` which it replaces
* an optional `fdri:rawConfiguration` string property which provides a JSON representation of the configuration item for use in the internal data processing pipeline.

An `fdri:ConfigurationArgument` resource has:

* a required `fdri:parameter` property which specifies the configuration parameter that the argument provides a value for.
* and one of:
  * a required `fdri:hasValue` property which specifies the value of the argument
  * a required `fdri:hasStructuredValue` property which specifies the value of the argument as a set of nested arguments. This can be used to represent structured values (a la JSON objects or Python dicts) that are passed to data processing methods.

An `fdri:PropertyValue` resource has:

* `schema:minValue` and `schema:maxValue` to denote a value range.
* `schema:value` to denote an single literal value.
* `schema:valueReference` to provide a value that is another concept (e.g. a value from a taxonomy)
* `fdri:valueType` to define the type of the value provided. If the value is a literal value or value range, then `fdri:valueType` should be the XML Schema Data-types identifier for the data-type of the value(s). If the value is a reference to another concept then `fdri:valueType` should be the IRI of the RDF class of that concept.

Both `fdri:DataProcessingMethod` and `fdri:ConfigurationParameter` are subclasses of `skos:Concept`.

`fdri:DataProcessingMethod` also has:

* an optional, repeatable property `fdri:parameter` which relates the method to the parameters that may be passed to the method. It is expected that each parameter specified in the `fdri:ConfigurationArgument` should be the same as one of the parameters specified on the data processing method used by the parent configuration.

> **QUESTION**
> Is configuration history managed at the individual configuration property level or at the whole configuration level?

### External Data Processing Configuration

```mermaid
---
  config:
    class:
      hideEmptyMembersBox: true
---
classDiagram
  class Plan["fdri:DataProcessingConfiguration"]
  class DPConfig["fdri:ExternalDataProcessingConfiguration"] {
    fdri:repository: xsd:anyURI
    fdri:repositoryPath: xsd:string
    dct:version: xsd:string
  }
  Plan <|-- DPConfig
```

When configuration information is mastered externally, the model for the configuration captures only the URI of the external repository that contains the configuration, the path within that repository to the configuration, and a version identifier that identifies the specific version of the configuration resource (e.g. a git commit hash or a tag if tag-based deployment is used). The `dct:type` property can be used to provide a more specific configuration type drawn from a SKOS concept scheme may be useful when processes use multiple configuration files for different purposes.