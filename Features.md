## Parameters
- The **parameters** structure in a feature definition can be filled with input parameters that are replaced during template generation. This is a way of making features flexible to be used in a different ways when applied to templates.
```ts
export class Parameter {
  name: string = "";
  description: string = "";
  examples: string[] = [];
  default: string = "";
}
```
- Here is an example