Welcome to the Apigee Business Templater Wiki!

## Base principles
- When exporting an Apigee proxy to a **feature**, this special logic is applied:
  - Policies in flows in an endpoint or target named **default** are applied to all endpoints and targets when the feature is used. Default endpoint and target flows are a way to say that policies should be added to all endpoints and targets in templates.
  - Policies in flows that **are not named default** are copied 1:1 into the feature, and then copied 1:1 to templates when applied. Non-default policy flows are specific and model a specific endpoint or target handling, and are not general.