### Maven Installation

Set the environment variables for `MAVEN_HOME` to `C:\Program Files\apache-maven-3.8.1`

![image](https://user-images.githubusercontent.com/53316058/216993641-0e07e3d5-3bb7-465b-851f-3decfc97d169.png)

Go into the root part of the project and install the dependencies via `mvn install`.

### Node.js Installation

Add the environment variables in Path to `C:\Program Files\nodejs\`

![image](https://user-images.githubusercontent.com/53316058/216993799-362eb803-8dd0-4198-9e3b-91a787f64639.png)

Downgrade to the correct npm version: `npm install -g npm@8.15.0`

### IntelliJ Local Environment Configuration

First under Run click on Edit Configurations:

![image](https://user-images.githubusercontent.com/53316058/217601107-2f36efb8-054c-44ab-8227-a6ece60bb785.png)

Create a new application with the name Kobit-APIGateway:

![create_application](https://user-images.githubusercontent.com/53316058/217593831-10f5be8b-c30d-480c-a230-8885fdba7f3e.JPG)

Add the path to your JAVA JRE 11:

![java_jre](https://user-images.githubusercontent.com/53316058/217595028-342ad606-f3c2-488f-849e-9b7279b12f99.JPG)

Then fill with JAVA main class as follows`de.muenchen.kobit.ApiGatewayApplication`

![image](https://user-images.githubusercontent.com/53316058/217598838-36bdf011-0359-4505-946d-46edbbb6af79.png)

Add the Spring profile `-Dspring.profiles.active=local` with Modify Options and Add VM options:

![image](https://user-images.githubusercontent.com/53316058/217602229-695f77e4-5f15-4585-b5ae-eded3c3b99f0.png)

Set the working directory to the entire frontend: `C:\user\your_username\projects\kobit\kobit-frontend`

Finally add the following environment variables:

For SSO:

`BACKEND_URI_PREDICATE=/api/kobit-backend-service/**;`

`BACKEND_URI_REWRITE_PATH=/api/kobit-backend-service/(?<urlsegments>.*), /$\{urlsegments};`

`CLIENT_ID=YOUR_SSO_CLIENT_ID;`

`KEYCLOAK_URI=YOUR_KEYCLOAK_URI;`

`KEY_URI=YOUR_SSO_KEY_URI;`

`SSO_URI=YOUR_SSO_URI;`

`REALM=YOUR_REALM;`


For Database:

`DATABASE_ADDRESS=YOUR_DATABASE_ADDRESS;`

`DATABASE_USERNAME=YOUR_DATABASE_USERNAME;`

For AWS S3 Bucket:

`AWS_S3_BUCKET_NAME=YOUR_AWS_S3_BUCKET_NAME;`

`AWS_S3_ACCESS_KEY=YOUR_AWS_S3_ACCESS_KEY;`

`AWS_S3_SECRET_KEY=YOUR_AWS_S3_SECRET_KEY;`

`AWS_S3_HOSTNAME=YOUR_AWS_S3_HOSTNAME;`

### Frontend Vue.js Kickstarter-GUI

Project setup

`npm install`

Compiles and hot-reloads for development

`npm run serve`

Compiles and minifies for production

`npm run build`

Run your tests

`npm run test`

Lints and fixes files

`npm run lint`

Customize configuration
: See [Configuration Reference](https://cli.vuejs.org/config/).
