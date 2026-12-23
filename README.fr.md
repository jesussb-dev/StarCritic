<h1 align="center"><img src="docs/imagenes/cabecera.svg" alt="StarCritic" width="100%"></h1>

<p align="center"><strong>Critiques de films, de séries et de jeux vidéo, aspect par aspect</strong></p>

<p align="center">
  <a href="README.md"><img src="docs/imagenes/idiomas/en.svg" alt="English" height="32"></a>
  <a href="README.es.md"><img src="docs/imagenes/idiomas/es.svg" alt="Español" height="32"></a>
  <a href="README.fr.md"><img src="docs/imagenes/idiomas/fr-actual.svg" alt="Français" height="32"></a>
  <a href="README.de.md"><img src="docs/imagenes/idiomas/de.svg" alt="Deutsch" height="32"></a>
  <a href="README.pt.md"><img src="docs/imagenes/idiomas/pt.svg" alt="Português" height="32"></a>
</p>

Application de bureau pour critiquer des films, des séries et des jeux vidéo. Au lieu d'une note unique, chaque œuvre
est évaluée par **aspects** : histoire, bande-son, réalisation, jouabilité, conception des niveaux… et chacun a sa propre
moyenne. Elle se compose d'un client en Java Swing et d'un serveur Spring Boot avec MySQL. L'interface est en espagnol.

![Ouvrir Chernobyl, lire les critiques de son histoire et de sa réalisation, et en ajouter une](docs/imagenes/criticas.webp)

*Chaque aspect a ses critiques et sa moyenne. En ajouter une la met à jour aussitôt.*

## Pourquoi

Une note unique cache pourquoi une œuvre vous a plu. Une série peut avoir une bande-son brillante et une fin faible, et un
7 ne le dit pas. Dans StarCritic, vous écrivez sur un aspect précis sans toucher à la note des autres, et qui vous lit va
droit à ce qui l'intéresse.

C'était le projet de fin d'études d'une formation espagnole en développement d'applications (DAM).

## Ce qu'elle fait

- **Critiques par aspect.** Une note de 0 à 100 et un texte. Trois aspects valent pour tout (général, histoire et
  bande-son), six concernent les films et les séries, et six autres les jeux vidéo.
- **Recherche.** Films et séries d'[OMDb](https://www.omdbapi.com) et jeux vidéo de [RAWG](https://rawg.io), avec les
  œuvres ajoutées par l'administrateur.
- **Listes.** Quatre déjà prêtes (favoris, en attente, critiqués, et vus ou joués) et celles que vous créez. Elles
  s'exportent en CSV ou en PDF et s'importent depuis un CSV.
- **Statistiques.** Répartition des notes, origine des œuvres et les plus vues.
- **Critiques professionnels.** Tout utilisateur peut en faire la demande en envoyant un certificat en PDF. Leurs
  critiques ressortent parmi les autres.
- **Administration.** Examine les demandes, bannit des utilisateurs et met en avant, masque, modifie ou ajoute des œuvres.

### Recherche

![Chercher des films, puis des jeux vidéo](docs/imagenes/busqueda.webp)

*Le même champ de recherche pour les films, les séries et les jeux vidéo. L'étoile signale les œuvres mises en avant.*

### Listes

![Enregistrer Skyrim dans la liste en attente et ouvrir cette liste](docs/imagenes/listas.webp)

*Enregistrer une œuvre dans une liste depuis sa fiche, puis ouvrir la liste.*

### Statistiques

![Graphiques de l'origine des œuvres, de la répartition des notes et des plus vues](docs/imagenes/estadisticas.webp)

*Elles sont visibles sans se connecter.*

### Administration

![Mettre un film en avant et ouvrir une demande de critique avec son PDF](docs/imagenes/administrador.webp)

*L'administrateur met un film en avant et ouvre le certificat d'une personne qui demande à être critique.*

Les images ont été enregistrées avec la base de données d'exemple. OMDb et RAWG y sont remplacés par un substitut local
qui renvoie ces mêmes œuvres, et Cloudflare R2 par MinIO. Le certificat est inventé.

## Qui peut faire quoi

| | Sans compte | Inscrit | Administrateur |
|---|---|---|---|
| Parcourir, chercher, lire les critiques et les statistiques | Oui | Oui | Oui |
| Écrire des critiques, tenir des listes, demander à être critique | Non | Oui | Oui |
| Gérer les utilisateurs, les œuvres et les demandes | Non | Non | Oui |

Un **critique professionnel** est un utilisateur inscrit dont la demande a été acceptée.

## Comment elle est faite

| Partie | Dossier | Avec |
|---|---|---|
| Client | `StarCritic/` | Java Swing, FlatLaf, JFreeChart, JasperReports et PDFBox |
| Serveur | `StarCritic_Server/` | Spring Boot 4, JPA/Hibernate, API REST en HTTPS |
| Base de données | `StarCritic/src/main/resources/serverDocs/` | MySQL : le schéma avec des données d'exemple, et 1 000 critiques de plus pour les essais |
| Fichiers | — | Cloudflare R2 avec le SDK AWS S3 : certificats et images des œuvres propres |

Le client ne parle qu'au serveur : les clés des services externes et la base de données y restent.

## Installation

Il faut **JDK 21** ou plus récent (testé avec le 25), **Maven** et **MySQL** (testé avec le 8.4). Les commandes
s'exécutent depuis la racine du dépôt.

**1. Base de données.** Crée `star_critic` avec des œuvres, des utilisateurs et des critiques d'exemple :

```bash
mysql --default-character-set=utf8mb4 -u root -p < StarCritic/src/main/resources/serverDocs/create_database.sql
```

**2. Certificat.** Le client ne fait confiance qu'au certificat du serveur : créez votre propre paire au lieu d'utiliser
celle du dépôt :

```bash
rm StarCritic_Server/src/main/resources/keystore.p12 StarCritic/src/main/resources/truststore.p12
keytool -genkeypair -alias starcritic -keyalg RSA -keysize 2048 -validity 365 -storetype PKCS12 \
  -keystore StarCritic_Server/src/main/resources/keystore.p12 -storepass changez-moi \
  -dname "CN=localhost" -ext "SAN=dns:localhost,ip:127.0.0.1"
keytool -exportcert -alias starcritic -keystore StarCritic_Server/src/main/resources/keystore.p12 \
  -storepass changez-moi -file starcritic.cer
keytool -importcert -noprompt -alias starcritic -file starcritic.cer -storetype PKCS12 \
  -keystore StarCritic/src/main/resources/truststore.p12 -storepass changez-moi
```

**3. Serveur.** Créez `StarCritic_Server/src/main/resources/application.properties`, que git ignore :

```properties
server.port=8443
server.ssl.enabled=true
server.ssl.key-store=classpath:keystore.p12
server.ssl.key-store-type=PKCS12
server.ssl.key-store-password=changez-moi
server.ssl.key-alias=starcritic

spring.datasource.url=jdbc:mysql://localhost:3306/star_critic
spring.datasource.username=root
spring.datasource.password=VOTRE_MOT_DE_PASSE
spring.jpa.hibernate.ddl-auto=none
spring.servlet.multipart.max-file-size=100MB
spring.servlet.multipart.max-request-size=100MB

omdb.api.key=VOTRE_CLE
omdb.api.url=http://www.omdbapi.com/
rawg.api.key=VOTRE_CLE
rawg.api.url=https://api.rawg.io/api/games

cloudflare.endpoint=http://localhost:9000
cloudflare.access-key=VOTRE_CLE
cloudflare.secret-key=VOTRE_CLE
cloudflare.bucket.certificaciones=certificaciones
cloudflare.bucket.contenido-local=contenidos-locales
```

**4. Client.** Dans `StarCritic/src/main/resources/config.properties` :

```properties
API_BASE_URL=https://localhost:8443/api
TRUSTSTORE_PATH=truststore.p12
TRUSTSTORE_PASSWORD=changez-moi
```

**5. Compiler et démarrer**, le serveur d'abord :

```bash
mvn -f StarCritic_Server/pom.xml package
mvn -f StarCritic/pom.xml package

java -jar StarCritic_Server/target/StarCritic_Server-1.0-SNAPSHOT.jar
java -jar StarCritic/target/StarCritic-1.0-SNAPSHOT-all.jar      # dans un autre terminal
```

N'envoyez pas dans git les fichiers des étapes 2 à 4 avec vos vrais mots de passe.

### Services externes

| Service | Pour quoi | Sans lui |
|---|---|---|
| Clés d'[OMDb](https://www.omdbapi.com/apikey.aspx) et de [RAWG](https://rawg.io/apidocs) | La recherche, les affiches et la fiche de chaque œuvre | L'accueil montre les titres sans affiche et leur fiche ne se charge pas ; leurs critiques s'ouvrent |
| Cloudflare R2, ou un autre stockage compatible S3 | Les certificats des critiques et les images des œuvres propres | On ne peut ni les envoyer ni les voir ; le reste fonctionne |

R2 a besoin de deux *buckets*, avec les noms indiqués dans `application.properties`.

## Premiers pas

1. **Créez votre compte** dans « Iniciar Sesión » → « Registrarse ». Les utilisateurs d'exemple servent à remplir les
   critiques : on ne peut pas se connecter avec eux.
2. **Ouvrez une œuvre**, appuyez sur « Ver críticas… », choisissez un aspect et appuyez sur « Hacer critica ».
3. **Pour essayer l'administration**, changez le rôle de votre utilisateur et reconnectez-vous :

   ```sql
   UPDATE star_critic.usuario_registrado SET rol = 'ADMINISTRADOR' WHERE nombre_usuario = 'VOTRE_UTILISATEUR';
   ```

## Limites

- **Seulement pour votre ordinateur ou un réseau de confiance.** L'API du serveur ne demande pas de session : quiconque
  atteint le port peut lire et modifier les données. Ne l'exposez pas telle quelle sur Internet.
- Testée sous Linux. Il n'y a de tests automatiques que pour l'import de listes depuis un CSV :
  `mvn -f StarCritic/pom.xml test`.

## Auteur

Jesús Santos Baquero ([@jesussb-dev](https://github.com/jesussb-dev)). Les titres, affiches et images appartiennent à leurs
propriétaires et viennent d'OMDb et de RAWG.
