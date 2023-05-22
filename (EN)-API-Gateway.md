### About
The API Gateway is designed to integrate with the Spring-Boot framework in the [kobit-backend](https://github.com/it-at-m/kobit-backend). Resources such as an SSO Keycloak, and Backend URI can be managaed in the main [resources](https://github.com/it-at-m/kobit-frontend/tree/dev/apigateway/src/main/resources) folder of the API Gateway.

### Resource Variables
The following variables can be filled via a kubernetes OpenShift or Jenkins CI/CD in the resources [application.yml](https://github.com/it-at-m/kobit-frontend/blob/dev/apigateway/src/main/resources/application.yml) and [application-local.yml](https://github.com/it-at-m/kobit-frontend/blob/dev/apigateway/src/main/resources/application-local.yml) files: 

SSO:

`${REALM}, ${SSO_URI}, ${BACKEND_URI_PREDICATE}, ${BACKEND_URI_REWRITE_PATH}, ${KEYCLOAK_URI}, ${CLIENT_ID}, ${CLIENT_SECRET}`