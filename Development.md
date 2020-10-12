### Setup / Installation
1. Make sure you have the latest Oracle JDK from [here](https://github.ibm.com/coligo/api-server/tree/main/pkg/apiserver/swagger).
2. Download IBM's openapi-sdkgen, following the steps [here](https://github.ibm.com/CloudEngineering/openapi-sdkgen#installation). Move to this directory (don't worry, it's ignored).

### Generation
1. Download the Code Engine API Swagger (swagger.json) from [here](https://github.ibm.com/coligo/api-server/tree/main/pkg/apiserver/swagger). Move to this directory (don't worry, it's ignored).
2. Run the following command to generate the SDK:
```
./openapi-sdkgen/openapi-sdkgen.sh generate -g ibm-go -i swagger.json -c sdkgen_config.json
```
This will generate the SDK Client and tests in the `ibmcloudcodeenginev1` folder.

3. Run `go test ./...` to build and test the generated code.
