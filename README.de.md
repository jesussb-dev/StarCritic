<h1 align="center"><img src="docs/imagenes/cabecera.svg" alt="StarCritic" width="100%"></h1>

<p align="center"><strong>Kritiken zu Filmen, Serien und Videospielen, Aspekt für Aspekt</strong></p>

<p align="center">
  <a href="README.md"><img src="docs/imagenes/idiomas/en.svg" alt="English" height="32"></a>
  <a href="README.es.md"><img src="docs/imagenes/idiomas/es.svg" alt="Español" height="32"></a>
  <a href="README.fr.md"><img src="docs/imagenes/idiomas/fr.svg" alt="Français" height="32"></a>
  <a href="README.de.md"><img src="docs/imagenes/idiomas/de-actual.svg" alt="Deutsch" height="32"></a>
  <a href="README.pt.md"><img src="docs/imagenes/idiomas/pt.svg" alt="Português" height="32"></a>
</p>

Desktop-Anwendung für Kritiken zu Filmen, Serien und Videospielen. Statt einer einzigen Note wird jedes Werk nach
**Aspekten** bewertet: Handlung, Soundtrack, Regie, Spielbarkeit, Leveldesign … und jeder hat seinen eigenen
Durchschnitt. Sie besteht aus einem Client in Java Swing und einem Spring-Boot-Server mit MySQL. Die Oberfläche ist auf
Spanisch.

![Chernobyl öffnen, die Kritiken zu Handlung und Regie lesen und eine hinzufügen](docs/imagenes/criticas.webp)

*Jeder Aspekt hat eigene Kritiken und einen eigenen Durchschnitt. Eine neue Kritik aktualisiert ihn sofort.*

## Warum

Eine einzige Note verbirgt, warum dir etwas gefallen hat. Eine Serie kann einen brillanten Soundtrack und ein schwaches
Ende haben, und eine 7 sagt das nicht. In StarCritic schreibst du über einen bestimmten Aspekt, ohne die Note der anderen
zu verändern, und wer es liest, kommt direkt zu dem, was zählt.

Es war das Abschlussprojekt einer spanischen Berufsausbildung in Anwendungsentwicklung (DAM).

## Was sie kann

- **Kritiken nach Aspekt.** Eine Punktzahl von 0 bis 100 und ein Text. Drei Aspekte gelten für alles (allgemein, Handlung
  und Soundtrack), sechs für Filme und Serien und weitere sechs für Videospiele.
- **Suche.** Filme und Serien aus [OMDb](https://www.omdbapi.com) und Videospiele aus [RAWG](https://rawg.io), zusammen
  mit den vom Administrator hinzugefügten Werken.
- **Listen.** Vier sind schon da (Favoriten, ausstehend, bewertet sowie gesehen und gespielt), dazu alle, die du anlegst.
  Sie lassen sich als CSV oder PDF exportieren und aus CSV importieren.
- **Statistiken.** Verteilung der Punktzahlen, Herkunft der Werke und die meistgesehenen.
- **Professionelle Kritiker.** Jeder Benutzer kann sich mit einem Zertifikat als PDF bewerben. Ihre Kritiken heben sich
  von den anderen ab.
- **Verwaltung.** Prüft die Bewerbungen, sperrt Benutzer und hebt Werke hervor, blendet sie aus, ändert sie oder fügt
  sie hinzu.

### Suche

![Erst Filme und dann Videospiele suchen](docs/imagenes/busqueda.webp)

*Dasselbe Suchfeld für Filme, Serien und Videospiele. Der Stern markiert hervorgehobene Werke.*

### Listen

![Skyrim in der Liste der ausstehenden Werke speichern und diese Liste öffnen](docs/imagenes/listas.webp)

*Ein Werk von seiner Seite aus in einer Liste speichern und die Liste öffnen.*

### Statistiken

![Diagramme zur Herkunft der Werke, zur Verteilung der Punktzahlen und zu den meistgesehenen](docs/imagenes/estadisticas.webp)

*Sie sind ohne Anmeldung zu sehen.*

### Verwaltung

![Einen Film hervorheben und eine Kritiker-Bewerbung mit ihrem PDF öffnen](docs/imagenes/administrador.webp)

*Der Administrator hebt einen Film hervor und öffnet das Zertifikat einer Person, die Kritiker werden möchte.*

Die Bilder wurden mit der Beispieldatenbank aufgenommen. OMDb und RAWG sind durch einen lokalen Ersatz vertreten, der
dieselben Werke zurückgibt, und Cloudflare R2 durch MinIO. Das Zertifikat ist erfunden.

## Wer darf was

| | Ohne Konto | Registriert | Administrator |
|---|---|---|---|
| Stöbern, suchen, Kritiken und Statistiken lesen | Ja | Ja | Ja |
| Kritiken schreiben, Listen führen, sich als Kritiker bewerben | Nein | Ja | Ja |
| Benutzer, Werke und Bewerbungen verwalten | Nein | Nein | Ja |

Ein **professioneller Kritiker** ist ein registrierter Benutzer, dessen Bewerbung angenommen wurde.

## Wie sie gebaut ist

| Teil | Ordner | Mit |
|---|---|---|
| Client | `StarCritic/` | Java Swing, FlatLaf, JFreeChart, JasperReports und PDFBox |
| Server | `StarCritic_Server/` | Spring Boot 4, JPA/Hibernate, REST-API über HTTPS |
| Datenbank | `StarCritic/src/main/resources/serverDocs/` | MySQL: das Schema mit Beispieldaten und weitere 1.000 Kritiken zum Testen |
| Dateien | — | Cloudflare R2 über das AWS-S3-SDK: Zertifikate und Bilder eigener Werke |

Der Client spricht nur mit dem Server: Die Schlüssel der externen Dienste und die Datenbank bleiben dort.

## Installation

Du brauchst **JDK 21** oder neuer (getestet mit 25), **Maven** und **MySQL** (getestet mit 8.4). Führe die Befehle im
Hauptordner des Repos aus.

**1. Datenbank.** Legt `star_critic` mit Beispielwerken, -benutzern und -kritiken an:

```bash
mysql --default-character-set=utf8mb4 -u root -p < StarCritic/src/main/resources/serverDocs/create_database.sql
```

**2. Zertifikat.** Der Client vertraut nur dem Zertifikat des Servers. Erstelle also dein eigenes Paar, statt das aus dem
Repo zu verwenden:

```bash
rm StarCritic_Server/src/main/resources/keystore.p12 StarCritic/src/main/resources/truststore.p12
keytool -genkeypair -alias starcritic -keyalg RSA -keysize 2048 -validity 365 -storetype PKCS12 \
  -keystore StarCritic_Server/src/main/resources/keystore.p12 -storepass bitte-aendern \
  -dname "CN=localhost" -ext "SAN=dns:localhost,ip:127.0.0.1"
keytool -exportcert -alias starcritic -keystore StarCritic_Server/src/main/resources/keystore.p12 \
  -storepass bitte-aendern -file starcritic.cer
keytool -importcert -noprompt -alias starcritic -file starcritic.cer -storetype PKCS12 \
  -keystore StarCritic/src/main/resources/truststore.p12 -storepass bitte-aendern
```

**3. Server.** Lege `StarCritic_Server/src/main/resources/application.properties` an; git ignoriert die Datei:

```properties
server.port=8443
server.ssl.enabled=true
server.ssl.key-store=classpath:keystore.p12
server.ssl.key-store-type=PKCS12
server.ssl.key-store-password=bitte-aendern
server.ssl.key-alias=starcritic

spring.datasource.url=jdbc:mysql://localhost:3306/star_critic
spring.datasource.username=root
spring.datasource.password=DEIN_PASSWORT
spring.jpa.hibernate.ddl-auto=none
spring.servlet.multipart.max-file-size=100MB
spring.servlet.multipart.max-request-size=100MB

omdb.api.key=DEIN_SCHLUESSEL
omdb.api.url=http://www.omdbapi.com/
rawg.api.key=DEIN_SCHLUESSEL
rawg.api.url=https://api.rawg.io/api/games

cloudflare.endpoint=http://localhost:9000
cloudflare.access-key=DEIN_SCHLUESSEL
cloudflare.secret-key=DEIN_SCHLUESSEL
cloudflare.bucket.certificaciones=certificaciones
cloudflare.bucket.contenido-local=contenidos-locales
```

**4. Client.** In `StarCritic/src/main/resources/config.properties`:

```properties
API_BASE_URL=https://localhost:8443/api
TRUSTSTORE_PATH=truststore.p12
TRUSTSTORE_PASSWORD=bitte-aendern
```

**5. Bauen und starten**, zuerst den Server:

```bash
mvn -f StarCritic_Server/pom.xml package
mvn -f StarCritic/pom.xml package

java -jar StarCritic_Server/target/StarCritic_Server-1.0-SNAPSHOT.jar
java -jar StarCritic/target/StarCritic-1.0-SNAPSHOT-all.jar      # in einem anderen Terminal
```

Committe die Dateien aus den Schritten 2 bis 4 nicht mit deinen echten Passwörtern.

### Externe Dienste

| Dienst | Wofür | Ohne ihn |
|---|---|---|
| Schlüssel für [OMDb](https://www.omdbapi.com/apikey.aspx) und [RAWG](https://rawg.io/apidocs) | Suche, Plakate und die Seite jedes Werks | Die Startseite zeigt Titel ohne Plakat und ihre Seite lädt nicht; ihre Kritiken lassen sich öffnen |
| Cloudflare R2 oder ein anderer S3-kompatibler Speicher | Zertifikate der Kritiker und Bilder eigener Werke | Beides lässt sich weder hochladen noch ansehen; der Rest funktioniert |

R2 braucht zwei Buckets mit den Namen aus `application.properties`.

## Erste Schritte

1. **Lege dein Konto an** unter „Iniciar Sesión“ → „Registrarse“. Die Beispielbenutzer füllen nur die Kritiken: Mit
   ihnen kann man sich nicht anmelden.
2. **Öffne ein Werk**, klicke auf „Ver críticas…“, wähle einen Aspekt und klicke auf „Hacer critica“.
3. **Um die Verwaltung auszuprobieren**, ändere die Rolle deines Benutzers und melde dich neu an:

   ```sql
   UPDATE star_critic.usuario_registrado SET rol = 'ADMINISTRADOR' WHERE nombre_usuario = 'DEIN_BENUTZER';
   ```

## Grenzen

- **Nur für den eigenen Rechner oder ein vertrauenswürdiges Netz.** Die API des Servers verlangt keine Anmeldung: Wer den
  Port erreicht, kann die Daten lesen und ändern. Stelle sie so nicht ins Internet.
- Unter Linux getestet. Automatische Tests gibt es nur für den Import von Listen aus CSV:
  `mvn -f StarCritic/pom.xml test`.

## Autor

Jesús Santos Baquero ([@jesussb-dev](https://github.com/jesussb-dev)). Titel, Plakate und Bilder gehören ihren
Eigentümern und stammen aus OMDb und RAWG.
