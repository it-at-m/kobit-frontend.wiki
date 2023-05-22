### About (English)
The API Gateway is designed to integrate with the Spring-Boot framework in the [kobit-backend](https://github.com/it-at-m/kobit-backend). Resources such as an SSO Keycloak, Backend URI, Database Connection, and AWS S3 Bucket can be managaed in the main [resources](https://github.com/it-at-m/kobit-frontend/tree/dev/apigateway/src/main/resources) folder of the API Gateway.

### Resource Variables
The following variables can be filled via a kubernetes OpenShift or Jenkins CI/CD in the resources [application.yml](https://github.com/it-at-m/kobit-frontend/blob/dev/apigateway/src/main/resources/application.yml) and [application-local.yml](https://github.com/it-at-m/kobit-frontend/blob/dev/apigateway/src/main/resources/application-local.yml) files: 

SSO:

`${REALM}, ${SSO_URI}, ${BACKEND_URI_PREDICATE}, ${BACKEND_URI_REWRITE_PATH}, ${KEYCLOAK_URI}, ${CLIENT_ID}, ${CLIENT_SECRET}`

Database:

`${DATABASE_ADDRESS}, ${DATABASE_USERNAME}, ${DATABASE_PASSWORD}`

Aws:

`${AWS_S3_BUCKET_NAME}, ${AWS_S3_ACCESS_KEY}, ${AWS_S3_SECRET_KEY}, ${AWS_S3_HOSTNAME}` 

<hr />

### Über (Deutsch)
Das API-Gateway ist für die Integration mit dem Spring-Boot-Framework im [kobit-backend](https://github.com/it-at-m/kobit-backend) konzipiert. Ressourcen wie SSO Keycloak, Backend URI, Datenbankverbindung und AWS S3 Bucket können im Hauptordner [resources](https://github.com/it-at-m/kobit-frontend/tree/dev/apigateway/src/main/resources) des API Gateways verwaltet werden.

### Ressourcen-Variablen
Die folgenden Variablen können über ein Kubernetes OpenShift oder Jenkins CI/CD in den Dateien [application.yml](https://github.com/it-at-m/kobit-frontend/blob/dev/apigateway/src/main/resources/application.yml) und [application-local.yml](https://github.com/it-at-m/kobit-frontend/blob/dev/apigateway/src/main/resources/application-local.yml) gefüllt werden: 

SSO:
${REALM}, ${SSO_URI}, ${BACKEND_URI_PREDICATE}, ${BACKEND_URI_REWRITE_PATH}, ${KEYCLOAK_URI}, ${CLIENT_ID}, ${CLIENT_SECRET}`

Datenbank:
${DATABASE_ADDRESS}, ${DATABASE_USERNAME}, ${DATABASE_PASSWORD}`

Aws:
`${AWS_S3_BUCKET_NAME}, ${AWS_S3_ACCESS_KEY}, ${AWS_S3_SECRET_KEY}, ${AWS_S3_HOSTNAME}` 

