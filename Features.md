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
    default: { system.region.name }
  - name: VERTEX_MODEL_ID
    description: The LLM model id to use
    examples:
      - gemini-2.5-flash
      - gemini-2.5-pro
    default: gemini-2.5-flash
```