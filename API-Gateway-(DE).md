### Über
Das API-Gateway ist für die Integration mit dem Spring-Boot-Framework im [kobit-backend](https://github.com/it-at-m/kobit-backend) konzipiert. Ressourcen wie SSO Keycloak, und Backend URI können im Hauptordner [resources](https://github.com/it-at-m/kobit-frontend/tree/dev/apigateway/src/main/resources) des API Gateways verwaltet werden.

### Ressourcen-Variablen
Die folgenden Variablen können über ein Kubernetes OpenShift oder Jenkins CI/CD in den Dateien [application.yml](https://github.com/it-at-m/kobit-frontend/blob/dev/apigateway/src/main/resources/application.yml) und [application-local.yml](https://github.com/it-at-m/kobit-frontend/blob/dev/apigateway/src/main/resources/application-local.yml) gefüllt werden: 

SSO:

`${REALM}, ${SSO_URI}, ${BACKEND_URI_PREDICATE}, ${BACKEND_URI_REWRITE_PATH}, ${KEYCLOAK_URI}, ${CLIENT_ID}, ${CLIENT_SECRET}`