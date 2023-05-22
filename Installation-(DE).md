### Maven-Installation

Setzen Sie die Umgebungsvariablen für `MAVEN_HOME` auf `C:\Programmdateien\apache-maven-3.8.1`

![image](https://user-images.githubusercontent.com/53316058/216993641-0e07e3d5-3bb7-465b-851f-3decfc97d169.png)

Gehen Sie in den Wurzelbereich des Projekts und installieren Sie die Abhängigkeiten über `mvn install`.

### Node.js Installation

Fügen Sie die Umgebungsvariablen im Pfad zu `C:\Programmdateien\nodejs\` hinzu

![image](https://user-images.githubusercontent.com/53316058/216993799-362eb803-8dd0-4198-9e3b-91a787f64639.png)

Downgrade auf die richtige npm-Version: `npm install -g npm@8.15.0`

### Konfiguration der lokalen IntelliJ-Umgebung

Klicken Sie zunächst unter Run auf Edit Configurations:

![image](https://user-images.githubusercontent.com/53316058/217601107-2f36efb8-054c-44ab-8227-a6ece60bb785.png)

Erstellen Sie eine neue Anwendung mit dem Namen Kobit-APIGateway:

![create_application](https://user-images.githubusercontent.com/53316058/217593831-10f5be8b-c30d-480c-a230-8885fdba7f3e.JPG)

Fügen Sie den Pfad zu Ihrer JAVA JRE 11 hinzu:

![java_jre](https://user-images.githubusercontent.com/53316058/217595028-342ad606-f3c2-488f-849e-9b7279b12f99.JPG)

Füllen Sie dann die JAVA-Hauptklasse wie folgt`de.muenchen.kobit.ApiGatewayApplication`

![image](https://user-images.githubusercontent.com/53316058/217598838-36bdf011-0359-4505-946d-46edbbb6af79.png)

Fügen Sie das Spring-Profil `-Dspring.profiles.active=local` mit Modify Options und Add VM options hinzu:

![image](https://user-images.githubusercontent.com/53316058/217602229-695f77e4-5f15-4585-b5ae-eded3c3b99f0.png)

Setzen Sie das Arbeitsverzeichnis auf das gesamte Frontend: `C:\benutzer\Ihr_Benutzername\projects\kobit\kobit-frontend`

Schließlich fügen Sie die folgenden Umgebungsvariablen hinzu:

Für SSO:

`BACKEND_URI_PREDICATE=/api/kobit-backend-service/**;`

BACKEND_URI_REWRITE_PATH=/api/kobit-backend-service/(?<urlsegments>.*), /$\{urlsegments};`

`CLIENT_ID=IHRE_SSO_CLIENT_ID;`

`KEYCLOAK_URI=IHRE_KEYCLOAK_URI;`

KEY_URI=IHRE_SSO_KEY_URI;`

`SSO_URI=IHRE_SSO_URI;`

`REALM=IHR_REALM;`


Für Datenbank:

`DATABASE_ADDRESS=IHRE_DATABASE_ADDRESS;`

DATENBANK_BENUTZERNAME=IHR_DATENBANK_BENUTZERNAME;`

Für AWS S3 Bucket:

`AWS_S3_BUCKET_NAME=IHR_AWS_S3_BUCKET_NAME;`

`AWS_S3_ACCESS_KEY=IHR_AWS_S3_ACCESS_KEY;`

`AWS_S3_SECRET_KEY=IHR_AWS_S3_SECRET_KEY;`

`AWS_S3_HOSTNAME=IHR_AWS_S3_HOSTNAME;`

### Frontend Vue.js Kickstarter-GUI

Projekt einrichten

`npm install`

Kompiliert und lädt im laufenden Betrieb für die Entwicklung

`npm run serve`

Kompiliert und minifiziert für die Produktion

`npm run build`

Führt Ihre Tests aus

`npm run test`

Linkt und korrigiert Dateien

`npm run lint`

Anpassen der Konfiguration
: Siehe [Konfigurationsreferenz] (https://cli.vuejs.org/config/).
