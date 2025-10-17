## Sample CLI calls
Here are examples for using the `apigee-templater` CLI commands to create features and templates, as well as convert existing Apigee proxies and shared flows into features and templates.

```sh
# install the Apigee Templater CLI
npm i -g apigee-templater

# convert an Apigee Shared Flow cloud-logger-v1 in the org apigee-prod13 into a feature.
abt -i apigee-prod13:cloud-logger-v1 -o Ops-Cloud-Logger-v1.yaml -f feature

# go to the test data directory in the cloned repository
cd test/templates

# convert an apigee proxy ZIP into a template in YAML format
abt -i SimpleProxy-v1.zip -o SimplyProxy-v1.yaml -f template
```