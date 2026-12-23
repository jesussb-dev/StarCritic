<h1 align="center"><img src="docs/imagenes/cabecera.svg" alt="StarCritic" width="100%"></h1>

<p align="center"><strong>Reviews of films, series and video games, aspect by aspect</strong></p>

<p align="center">
  <a href="README.md"><img src="docs/imagenes/idiomas/en-actual.svg" alt="English" height="32"></a>
  <a href="README.es.md"><img src="docs/imagenes/idiomas/es.svg" alt="Español" height="32"></a>
  <a href="README.fr.md"><img src="docs/imagenes/idiomas/fr.svg" alt="Français" height="32"></a>
  <a href="README.de.md"><img src="docs/imagenes/idiomas/de.svg" alt="Deutsch" height="32"></a>
  <a href="README.pt.md"><img src="docs/imagenes/idiomas/pt.svg" alt="Português" height="32"></a>
</p>

Desktop application to review films, series and video games. Instead of a single score, each title is rated by
**aspects**: story, soundtrack, direction, gameplay, level design… and each one has its own average. It has a
Java Swing client and a Spring Boot server with MySQL. The interface is in Spanish.

![Opening Chernobyl, reading the reviews of its story and direction, and adding one](docs/imagenes/criticas.webp)

*Each aspect has its own reviews and its own average. Adding one updates it on the spot.*

## Why

A single score hides why you liked something. A series can have a brilliant soundtrack and a weak ending, and a 7
does not tell you that. In StarCritic you write about one specific aspect without changing the score of the others,
and whoever reads it goes straight to what they care about.

It was the final project of a vocational degree in application development (DAM, in Spain).

## What it does

- **Reviews by aspect.** A score from 0 to 100 and a text. Three aspects are common to everything (general, story and
  soundtrack), six are for films and series, and another six for video games.
- **Search.** Films and series from [OMDb](https://www.omdbapi.com) and video games from [RAWG](https://rawg.io),
  together with the titles added by the administrator.
- **Lists.** Four that come ready-made (favourites, pending, reviewed, and watched or played) and any you create. They
  are exported to CSV or PDF and imported from CSV.
- **Statistics.** Spread of scores, where the titles come from and the most viewed ones.
- **Professional critics.** Any user can apply by sending a PDF certificate. Their reviews stand out from the rest.
- **Administration.** Reviews the applications, bans users, and features, hides, edits or adds titles.

### Search

![Searching for films and then for video games](docs/imagenes/busqueda.webp)

*The same search box for films, series and video games. The star marks featured titles.*

### Lists

![Saving Skyrim to the pending list and opening that list](docs/imagenes/listas.webp)

*Saving a title to a list from its page, and opening the list.*

### Statistics

![Charts of where titles come from, the spread of scores and the most viewed](docs/imagenes/estadisticas.webp)

*They can be seen without logging in.*

### Administration

![Featuring a film and opening a critic application with its PDF](docs/imagenes/administrador.webp)

*The administrator features a film and opens the certificate of someone applying to be a critic.*

The images were recorded with the sample database. OMDb and RAWG were replaced by a local stand-in that returns those
same titles, and Cloudflare R2 by MinIO. The certificate is made up.

## Who can do what

| | No account | Registered | Administrator |
|---|---|---|---|
| Browse, search, read reviews and see statistics | Yes | Yes | Yes |
| Write reviews, keep lists, apply to be a critic | No | Yes | Yes |
| Manage users, titles and applications | No | No | Yes |

A **professional critic** is a registered user whose application has been accepted.

## How it is made

| Part | Folder | With |
|---|---|---|
| Client | `StarCritic/` | Java Swing, FlatLaf, JFreeChart, JasperReports and PDFBox |
| Server | `StarCritic_Server/` | Spring Boot 4, JPA/Hibernate, REST API over HTTPS |
| Database | `StarCritic/src/main/resources/serverDocs/` | MySQL: the schema with sample data, and another 1,000 reviews to test with |
| Files | — | Cloudflare R2 through the AWS S3 SDK: certificates and images of own titles |

The client only talks to the server: the keys of the external services and the database stay there.

## Installation

You need **JDK 21** or later (tested with 25), **Maven** and **MySQL** (tested with 8.4). Run the commands from the
root of the repo.

**1. Database.** Creates `star_critic` with sample titles, users and reviews:

```bash
mysql --default-character-set=utf8mb4 -u root -p < StarCritic/src/main/resources/serverDocs/create_database.sql
```

**2. Certificate.** The client only trusts the server's certificate, so create your own pair instead of using the one in
the repo:

```bash
rm StarCritic_Server/src/main/resources/keystore.p12 StarCritic/src/main/resources/truststore.p12
keytool -genkeypair -alias starcritic -keyalg RSA -keysize 2048 -validity 365 -storetype PKCS12 \
  -keystore StarCritic_Server/src/main/resources/keystore.p12 -storepass change-this \
  -dname "CN=localhost" -ext "SAN=dns:localhost,ip:127.0.0.1"
keytool -exportcert -alias starcritic -keystore StarCritic_Server/src/main/resources/keystore.p12 \
  -storepass change-this -file starcritic.cer
keytool -importcert -noprompt -alias starcritic -file starcritic.cer -storetype PKCS12 \
  -keystore StarCritic/src/main/resources/truststore.p12 -storepass change-this
```

**3. Server.** Create `StarCritic_Server/src/main/resources/application.properties`, which git ignores:

```properties
server.port=8443
server.ssl.enabled=true
server.ssl.key-store=classpath:keystore.p12
server.ssl.key-store-type=PKCS12
server.ssl.key-store-password=change-this
server.ssl.key-alias=starcritic

spring.datasource.url=jdbc:mysql://localhost:3306/star_critic
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD
spring.jpa.hibernate.ddl-auto=none
spring.servlet.multipart.max-file-size=100MB
spring.servlet.multipart.max-request-size=100MB

omdb.api.key=YOUR_KEY
omdb.api.url=http://www.omdbapi.com/
rawg.api.key=YOUR_KEY
rawg.api.url=https://api.rawg.io/api/games

cloudflare.endpoint=http://localhost:9000
cloudflare.access-key=YOUR_KEY
cloudflare.secret-key=YOUR_KEY
cloudflare.bucket.certificaciones=certificaciones
cloudflare.bucket.contenido-local=contenidos-locales
```

**4. Client.** In `StarCritic/src/main/resources/config.properties`:

```properties
API_BASE_URL=https://localhost:8443/api
TRUSTSTORE_PATH=truststore.p12
TRUSTSTORE_PASSWORD=change-this
```

**5. Build and start**, the server first:

```bash
mvn -f StarCritic_Server/pom.xml package
mvn -f StarCritic/pom.xml package

java -jar StarCritic_Server/target/StarCritic_Server-1.0-SNAPSHOT.jar
java -jar StarCritic/target/StarCritic-1.0-SNAPSHOT-all.jar      # in another terminal
```

Do not commit the files from steps 2 to 4 with your real passwords.

### External services

| Service | What for | Without it |
|---|---|---|
| [OMDb](https://www.omdbapi.com/apikey.aspx) and [RAWG](https://rawg.io/apidocs) keys | Search, posters and each title's page | The home page shows titles without a poster and their page does not load; their reviews do open |
| Cloudflare R2, or another S3-compatible storage | Critics' certificates and images of own titles | Neither can be uploaded or viewed; the rest works |

R2 needs two buckets, with the names in `application.properties`.

## Getting started

1. **Create your account** in “Iniciar Sesión” → “Registrarse”. The sample users are there to fill in the reviews: you
   cannot log in with them.
2. **Open a title**, press “Ver críticas…”, choose an aspect and press “Hacer critica”.
3. **To try the administration**, change your user's role and log in again:

   ```sql
   UPDATE star_critic.usuario_registrado SET rol = 'ADMINISTRADOR' WHERE nombre_usuario = 'YOUR_USER';
   ```

## Limits

- **Only for your own computer or a trusted network.** The server's API does not ask for a session: whoever can reach
  the port can read and change the data. Do not expose it to the Internet as it is.
- Tested on Linux. There are automatic tests only for importing lists from CSV:
  `mvn -f StarCritic/pom.xml test`.

## Author

Jesús Santos Baquero ([@jesussb-dev](https://github.com/jesussb-dev)). Titles, posters and images belong to their
owners and come from OMDb and RAWG.
