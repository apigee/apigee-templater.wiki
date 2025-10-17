Welcome to the Apigee Business Templater Wiki!

## Rules
- When exporting an Apigee proxy to a **feature**, this special logic is applied:
  - Policies in flows in an endpoint or target named **default** are applied to all endpoints and targets when the feature is used. Default endpoint and target flows are a way to say that policies should be added to all endpoints and targets in templates. 
```