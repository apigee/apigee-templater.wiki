Features model a contained functionality, which can then be applied through templates to create new proxies. The advantage of features is that they do one or a small set of things, and therefor can be easily tested and validated, as well documented with their exact parameters and inputs/outputs.

## Documentation
Features have a `description` field that contains documentation on how to use the Feature. Here is the standard format for feature documentation:

```yaml
description: |
  At the top of the description should be an overview of the feature and what it does.

  ## Prerequisites
  - Prerequisites to use the feature should be mentioned here.
  - For example, Google Cloud services that need to be enabled before using this feature.
  - Or service account roles needed for the SA deployment identity.

  ## Inputs
  - Any input data that is used by this feature. It can be input payload properties.
  - Or Apigee variables that can or must be set.

  ## Outputs
  - Any output data that is created by this feature. For example Apigee variables.
  - Or headers that or set, or payloads that are changed.
  - Any results of the feature that should be known are documented here.
```

## Priority
Features can have an optional `priority` tag, which determines the order that all features are merged into a proxy. The default is **100**, with some features such as AUTH policies setting using a priortiy **1** to make sure that they are done first, and others such as quota updates or logging using a **150** to signify that it will be applied last.

## Parameters
The **parameters** structure in a feature definition can be filled with input parameters that are replaced during template generation. This is a way of making features flexible to be used in a different ways when applied to templates.
```ts
export class Parameter {
  name: string = "";
  description: string = "";
  examples: string[] = [];
  default: string = "";
}
```
Here is an example of several parameters set in a YAML feature file.
```yaml
name: Avenue-LLM-v1
type: feature
description: "LLM handling feature."
parameters:
  - name: VERTEX_REGION
    description: The vertex ai region to use for model requests.
    examples:
      - europe-west1
      - us-east1
    default: europe-west1
  - name: VERTEX_MODEL_ID
    description: The LLM model id to use
    examples:
      - gemini-2.5-flash
      - gemini-2.5-pro
    default: gemini-2.5-flash
### Propertysets
When property sets are imported from Apigee, they are automatically converted into parameters in the feature definition, and replaced when both importing and exporting feature defintiions to Apigee.
```