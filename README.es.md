<h1 align="center"><img src="docs/imagenes/cabecera.svg" alt="StarCritic" width="100%"></h1>

<p align="center"><strong>Críticas de películas, series y videojuegos, aspecto por aspecto</strong></p>

<p align="center">
  <a href="README.md"><img src="docs/imagenes/idiomas/en.svg" alt="English" height="32"></a>
  <a href="README.es.md"><img src="docs/imagenes/idiomas/es-actual.svg" alt="Español" height="32"></a>
  <a href="README.fr.md"><img src="docs/imagenes/idiomas/fr.svg" alt="Français" height="32"></a>
  <a href="README.de.md"><img src="docs/imagenes/idiomas/de.svg" alt="Deutsch" height="32"></a>
  <a href="README.pt.md"><img src="docs/imagenes/idiomas/pt.svg" alt="Português" height="32"></a>
</p>

Aplicación de escritorio para hacer críticas de películas, series y videojuegos. En vez de una sola nota, cada obra se
valora por **aspectos**: historia, banda sonora, dirección, jugabilidad, diseño de niveles… y cada uno tiene su propia
media. Son un cliente en Java Swing y un servidor en Spring Boot con MySQL. La interfaz está en español.

![Abrir Chernobyl, leer las críticas de su historia y su dirección, y añadir una](docs/imagenes/criticas.webp)

*Cada aspecto tiene sus críticas y su media. Al añadir una, se actualiza al momento.*

## Por qué

Una sola nota esconde por qué te gustó algo. Una serie puede tener una banda sonora brillante y un final flojo, y un 7
no lo cuenta. En StarCritic escribes sobre un aspecto concreto sin mover la nota de los demás, y quien lee va directo a
lo que le importa.

Fue el proyecto final del ciclo de Desarrollo de Aplicaciones Multiplataforma (DAM).

## Qué hace

- **Críticas por aspecto.** Una puntuación de 0 a 100 y un texto. Tres aspectos valen para todo (general, historia y
  banda sonora), seis son de películas y series, y otros seis, de videojuegos.
- **Búsqueda.** Películas y series de [OMDb](https://www.omdbapi.com) y videojuegos de [RAWG](https://rawg.io), junto
  con las obras que añade el administrador.
- **Listas.** Cuatro que ya vienen hechas (favoritos, pendientes, reseñados, y vistos y jugados) y las que crees. Se
  exportan a CSV o PDF y se importan desde CSV.
- **Estadísticas.** Reparto de las puntuaciones, origen de las obras y las más vistas.
- **Críticos profesionales.** Cualquier usuario puede solicitarlo enviando un certificado en PDF. Sus críticas destacan
  sobre las demás.
- **Administración.** Revisa las solicitudes, banea usuarios y destaca, oculta, modifica o añade obras.

### Búsqueda

![Buscar películas y después videojuegos](docs/imagenes/busqueda.webp)

*El mismo buscador para películas, series y videojuegos. La estrella marca las obras destacadas.*

### Listas

![Guardar Skyrim en la lista de pendientes y abrir esa lista](docs/imagenes/listas.webp)

*Guardar una obra en una lista desde su ficha, y abrir la lista.*

### Estadísticas

![Gráficos con el origen de las obras, el reparto de puntuaciones y lo más visto](docs/imagenes/estadisticas.webp)

*Se pueden ver sin iniciar sesión.*

### Administración

![Destacar una película y abrir una solicitud de crítico con su PDF](docs/imagenes/administrador.webp)

*El administrador destaca una película y abre el certificado de quien quiere ser crítico.*

Las imágenes están grabadas con la base de datos de ejemplo. En lugar de OMDb y RAWG hay un sustituto local que devuelve
esas mismas obras, y en lugar de Cloudflare R2, MinIO. El certificado es inventado.

## Quién puede hacer qué

| | Sin cuenta | Registrado | Administrador |
|---|---|---|---|
| Ver obras, buscar, leer críticas y estadísticas | Sí | Sí | Sí |
| Escribir críticas, tener listas, solicitar ser crítico | No | Sí | Sí |
| Gestionar usuarios, obras y solicitudes | No | No | Sí |

Un **crítico profesional** es un usuario registrado cuya solicitud se ha aceptado.

## Cómo está hecho

| Parte | Carpeta | Con |
|---|---|---|
| Cliente | `StarCritic/` | Java Swing, FlatLaf, JFreeChart, JasperReports y PDFBox |
| Servidor | `StarCritic_Server/` | Spring Boot 4, JPA/Hibernate, API REST por HTTPS |
| Base de datos | `StarCritic/src/main/resources/serverDocs/` | MySQL: el esquema con datos de ejemplo, y otras 1.000 críticas para hacer pruebas |
| Archivos | — | Cloudflare R2 con el SDK de AWS S3: certificados e imágenes de las obras propias |

El cliente solo habla con el servidor: las claves de los servicios externos y la base de datos se quedan allí.

## Instalación

Hacen falta **JDK 21** o posterior (probado con el 25), **Maven** y **MySQL** (probado con el 8.4). Las órdenes se
ejecutan desde la raíz del repo.

**1. Base de datos.** Crea `star_critic` con obras, usuarios y críticas de ejemplo:

```bash
mysql --default-character-set=utf8mb4 -u root -p < StarCritic/src/main/resources/serverDocs/create_database.sql
```

**2. Certificado.** El cliente solo se fía del certificado del servidor, así que crea tu propia pareja en vez de usar la
del repo:

```bash
rm StarCritic_Server/src/main/resources/keystore.p12 StarCritic/src/main/resources/truststore.p12
keytool -genkeypair -alias starcritic -keyalg RSA -keysize 2048 -validity 365 -storetype PKCS12 \
  -keystore StarCritic_Server/src/main/resources/keystore.p12 -storepass cambia-esto \
  -dname "CN=localhost" -ext "SAN=dns:localhost,ip:127.0.0.1"
keytool -exportcert -alias starcritic -keystore StarCritic_Server/src/main/resources/keystore.p12 \
  -storepass cambia-esto -file starcritic.cer
keytool -importcert -noprompt -alias starcritic -file starcritic.cer -storetype PKCS12 \
  -keystore StarCritic/src/main/resources/truststore.p12 -storepass cambia-esto
```

**3. Servidor.** Crea `StarCritic_Server/src/main/resources/application.properties`, que git ignora:

```properties
server.port=8443
server.ssl.enabled=true
server.ssl.key-store=classpath:keystore.p12
server.ssl.key-store-type=PKCS12
server.ssl.key-store-password=cambia-esto
server.ssl.key-alias=starcritic

spring.datasource.url=jdbc:mysql://localhost:3306/star_critic
spring.datasource.username=root
spring.datasource.password=TU_CONTRASEÑA
spring.jpa.hibernate.ddl-auto=none
spring.servlet.multipart.max-file-size=100MB
spring.servlet.multipart.max-request-size=100MB

omdb.api.key=TU_CLAVE
omdb.api.url=http://www.omdbapi.com/
rawg.api.key=TU_CLAVE
rawg.api.url=https://api.rawg.io/api/games

cloudflare.endpoint=http://localhost:9000
cloudflare.access-key=TU_CLAVE
cloudflare.secret-key=TU_CLAVE
cloudflare.bucket.certificaciones=certificaciones
cloudflare.bucket.contenido-local=contenidos-locales
```

**4. Cliente.** En `StarCritic/src/main/resources/config.properties`:

```properties
API_BASE_URL=https://localhost:8443/api
TRUSTSTORE_PATH=truststore.p12
TRUSTSTORE_PASSWORD=cambia-esto
```

**5. Compilar y arrancar**, primero el servidor:

```bash
mvn -f StarCritic_Server/pom.xml package
mvn -f StarCritic/pom.xml package

java -jar StarCritic_Server/target/StarCritic_Server-1.0-SNAPSHOT.jar
java -jar StarCritic/target/StarCritic-1.0-SNAPSHOT-all.jar      # en otra terminal
```

No subas a git los ficheros de los pasos 2 a 4 con tus contraseñas de verdad.

### Servicios externos

| Servicio | Para qué | Sin él |
|---|---|---|
| Claves de [OMDb](https://www.omdbapi.com/apikey.aspx) y [RAWG](https://rawg.io/apidocs) | La búsqueda, los carteles y la ficha de cada obra | La portada enseña los títulos sin cartel y su ficha no carga; sus críticas sí se abren |
| Cloudflare R2, u otro almacén compatible con S3 | Los certificados de los críticos y las imágenes de las obras propias | No se pueden subir ni ver; el resto funciona |

R2 necesita dos *buckets*, con los nombres de `application.properties`.

## Primeros pasos

1. **Crea tu cuenta** en «Iniciar Sesión» → «Registrarse». Los usuarios de ejemplo están para rellenar las críticas: no
   se puede entrar con ellos.
2. **Abre una obra**, pulsa «Ver críticas…», elige un aspecto y pulsa «Hacer critica».
3. **Para probar la administración**, cambia el rol de tu usuario y vuelve a iniciar sesión:

   ```sql
   UPDATE star_critic.usuario_registrado SET rol = 'ADMINISTRADOR' WHERE nombre_usuario = 'TU_USUARIO';
   ```

## Límites

- **Solo para tu equipo o una red de confianza.** La API del servidor no pide sesión: quien llegue al puerto puede leer y
  cambiar los datos. No la abras a Internet tal como está.
- Probado en Linux. Solo hay pruebas automáticas de la importación de listas desde CSV:
  `mvn -f StarCritic/pom.xml test`.

## Autor

Jesús Santos Baquero ([@jesussb-dev](https://github.com/jesussb-dev)). Los títulos, carteles e imágenes son de sus dueños
y vienen de OMDb y RAWG.
