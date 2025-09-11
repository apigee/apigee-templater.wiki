Welcome to the Apigee Templater wiki!

## Sample REST calls
```sh
# go to the test data directory in the cloned repository
cd test/templates

# import and convert an Apigee proxy ZIP to JSON
curl -X POST "http://localhost:8080/apigee-templater/templates?name=SimpleProxy-v1" \
	-H "Content-Type: application/octet-stream" \
	-H "Accept: application/json" \
	--data-binary "@SimpleProxy-v1.zip"

# import and convert a JSON proxy to Apigee ZIP
curl -X POST "http://localhost:8080/apigee-templater/templates?name=SimpleProxy-v1" \
	-H "Accept: application/octet-stream" \
	-H "Content-Type: application/json" \
	--data-binary "@SimpleProxy-v1.json" \
	-o "SimpleProxy-v1.zip"

# import feature to server
cd ../features
curl -X POST "http://localhost:8080/apigee-templater/features?name=auth-apikey-header" \
	-H "Content-Type: application/json" \
	-H "Accept: application/json" \
	--data-binary "@auth-apikey-header.json"

# add feature to template
curl -X POST "http://localhost:8080/apigee-templater/templates/SimpleProxy-v1/features/auth-apikey-header" \
	-H "Accept: application/json"

# remove feature from proxy
curl -X DELETE "http://localhost:8080/apigee-templater/templates/SimpleProxy-v1/features/auth-apikey-header" \
	-H "Accept: application/json"
```

## Sample CLI commands
```sh
# convert an apigee proxy ZIP into a template in YAML format
npx apigee-templater -f SimpleProxy-v1.zip -n SimpleProxy-v1 -o yaml
```