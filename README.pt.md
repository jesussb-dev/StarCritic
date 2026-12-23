<h1 align="center"><img src="docs/imagenes/cabecera.svg" alt="StarCritic" width="100%"></h1>

<p align="center"><strong>Críticas de filmes, séries e videojogos, aspeto a aspeto</strong></p>

<p align="center">
  <a href="README.md"><img src="docs/imagenes/idiomas/en.svg" alt="English" height="32"></a>
  <a href="README.es.md"><img src="docs/imagenes/idiomas/es.svg" alt="Español" height="32"></a>
  <a href="README.fr.md"><img src="docs/imagenes/idiomas/fr.svg" alt="Français" height="32"></a>
  <a href="README.de.md"><img src="docs/imagenes/idiomas/de.svg" alt="Deutsch" height="32"></a>
  <a href="README.pt.md"><img src="docs/imagenes/idiomas/pt-actual.svg" alt="Português" height="32"></a>
</p>

Aplicação de ambiente de trabalho para fazer críticas de filmes, séries e videojogos. Em vez de uma única nota, cada obra
é avaliada por **aspetos**: história, banda sonora, realização, jogabilidade, desenho de níveis… e cada um tem a sua
própria média. É composta por um cliente em Java Swing e um servidor em Spring Boot com MySQL. A interface está em
espanhol.

![Abrir Chernobyl, ler as críticas da história e da realização, e acrescentar uma](docs/imagenes/criticas.webp)

*Cada aspeto tem as suas críticas e a sua média. Ao acrescentar uma, atualiza-se logo.*

## Porquê

Uma única nota esconde o motivo por que gostou de algo. Uma série pode ter uma banda sonora brilhante e um final fraco, e
um 7 não o diz. No StarCritic escreve sobre um aspeto concreto sem mexer na nota dos outros, e quem lê vai direto ao que
lhe interessa.

Foi o projeto final de um curso profissional espanhol de desenvolvimento de aplicações (DAM).

## O que faz

- **Críticas por aspeto.** Uma pontuação de 0 a 100 e um texto. Três aspetos servem para tudo (geral, história e banda
  sonora), seis são de filmes e séries, e outros seis, de videojogos.
- **Pesquisa.** Filmes e séries do [OMDb](https://www.omdbapi.com) e videojogos do [RAWG](https://rawg.io), juntamente com
  as obras que o administrador acrescenta.
- **Listas.** Quatro que já vêm feitas (favoritos, pendentes, com crítica, e vistos e jogados) e as que criar.
  Exportam-se para CSV ou PDF e importam-se de CSV.
- **Estatísticas.** Distribuição das pontuações, origem das obras e as mais vistas.
- **Críticos profissionais.** Qualquer utilizador pode candidatar-se enviando um certificado em PDF. As suas críticas
  destacam-se das restantes.
- **Administração.** Revê as candidaturas, bane utilizadores e destaca, oculta, altera ou acrescenta obras.

### Pesquisa

![Pesquisar filmes e depois videojogos](docs/imagenes/busqueda.webp)

*A mesma pesquisa para filmes, séries e videojogos. A estrela assinala as obras em destaque.*

### Listas

![Guardar Skyrim na lista de pendentes e abrir essa lista](docs/imagenes/listas.webp)

*Guardar uma obra numa lista a partir da sua ficha, e abrir a lista.*

### Estatísticas

![Gráficos da origem das obras, da distribuição das pontuações e das mais vistas](docs/imagenes/estadisticas.webp)

*Podem ver-se sem iniciar sessão.*

### Administração

![Destacar um filme e abrir uma candidatura a crítico com o seu PDF](docs/imagenes/administrador.webp)

*O administrador destaca um filme e abre o certificado de quem quer ser crítico.*

As imagens foram gravadas com a base de dados de exemplo. Em vez do OMDb e do RAWG há um substituto local que devolve
essas mesmas obras, e em vez do Cloudflare R2, o MinIO. O certificado é inventado.

## Quem pode fazer o quê

| | Sem conta | Registado | Administrador |
|---|---|---|---|
| Ver obras, pesquisar, ler críticas e estatísticas | Sim | Sim | Sim |
| Escrever críticas, ter listas, candidatar-se a crítico | Não | Sim | Sim |
| Gerir utilizadores, obras e candidaturas | Não | Não | Sim |

Um **crítico profissional** é um utilizador registado cuja candidatura foi aceite.

## Como está feito

| Parte | Pasta | Com |
|---|---|---|
| Cliente | `StarCritic/` | Java Swing, FlatLaf, JFreeChart, JasperReports e PDFBox |
| Servidor | `StarCritic_Server/` | Spring Boot 4, JPA/Hibernate, API REST por HTTPS |
| Base de dados | `StarCritic/src/main/resources/serverDocs/` | MySQL: o esquema com dados de exemplo, e mais 1000 críticas para testes |
| Ficheiros | — | Cloudflare R2 com o SDK do AWS S3: certificados e imagens das obras próprias |

O cliente só fala com o servidor: as chaves dos serviços externos e a base de dados ficam lá.

## Instalação

São precisos o **JDK 21** ou posterior (testado com o 25), o **Maven** e o **MySQL** (testado com o 8.4). Os comandos
executam-se a partir da raiz do repositório.

**1. Base de dados.** Cria `star_critic` com obras, utilizadores e críticas de exemplo:

```bash
mysql --default-character-set=utf8mb4 -u root -p < StarCritic/src/main/resources/serverDocs/create_database.sql
```

**2. Certificado.** O cliente só confia no certificado do servidor, por isso crie o seu próprio par em vez de usar o do
repositório:

```bash
rm StarCritic_Server/src/main/resources/keystore.p12 StarCritic/src/main/resources/truststore.p12
keytool -genkeypair -alias starcritic -keyalg RSA -keysize 2048 -validity 365 -storetype PKCS12 \
  -keystore StarCritic_Server/src/main/resources/keystore.p12 -storepass mude-isto \
  -dname "CN=localhost" -ext "SAN=dns:localhost,ip:127.0.0.1"
keytool -exportcert -alias starcritic -keystore StarCritic_Server/src/main/resources/keystore.p12 \
  -storepass mude-isto -file starcritic.cer
keytool -importcert -noprompt -alias starcritic -file starcritic.cer -storetype PKCS12 \
  -keystore StarCritic/src/main/resources/truststore.p12 -storepass mude-isto
```

**3. Servidor.** Crie `StarCritic_Server/src/main/resources/application.properties`, que o git ignora:

```properties
server.port=8443
server.ssl.enabled=true
server.ssl.key-store=classpath:keystore.p12
server.ssl.key-store-type=PKCS12
server.ssl.key-store-password=mude-isto
server.ssl.key-alias=starcritic

spring.datasource.url=jdbc:mysql://localhost:3306/star_critic
spring.datasource.username=root
spring.datasource.password=A_SUA_PALAVRA_PASSE
spring.jpa.hibernate.ddl-auto=none
spring.servlet.multipart.max-file-size=100MB
spring.servlet.multipart.max-request-size=100MB

omdb.api.key=A_SUA_CHAVE
omdb.api.url=http://www.omdbapi.com/
rawg.api.key=A_SUA_CHAVE
rawg.api.url=https://api.rawg.io/api/games

cloudflare.endpoint=http://localhost:9000
cloudflare.access-key=A_SUA_CHAVE
cloudflare.secret-key=A_SUA_CHAVE
cloudflare.bucket.certificaciones=certificaciones
cloudflare.bucket.contenido-local=contenidos-locales
```

**4. Cliente.** Em `StarCritic/src/main/resources/config.properties`:

```properties
API_BASE_URL=https://localhost:8443/api
TRUSTSTORE_PATH=truststore.p12
TRUSTSTORE_PASSWORD=mude-isto
```

**5. Compilar e arrancar**, primeiro o servidor:

```bash
mvn -f StarCritic_Server/pom.xml package
mvn -f StarCritic/pom.xml package

java -jar StarCritic_Server/target/StarCritic_Server-1.0-SNAPSHOT.jar
java -jar StarCritic/target/StarCritic-1.0-SNAPSHOT-all.jar      # noutro terminal
```

Não envie para o git os ficheiros dos passos 2 a 4 com as suas palavras-passe verdadeiras.

### Serviços externos

| Serviço | Para quê | Sem ele |
|---|---|---|
| Chaves do [OMDb](https://www.omdbapi.com/apikey.aspx) e do [RAWG](https://rawg.io/apidocs) | A pesquisa, os cartazes e a ficha de cada obra | A página inicial mostra os títulos sem cartaz e a ficha não carrega; as críticas abrem |
| Cloudflare R2, ou outro armazenamento compatível com S3 | Os certificados dos críticos e as imagens das obras próprias | Não se podem enviar nem ver; o resto funciona |

O R2 precisa de dois *buckets*, com os nomes de `application.properties`.

## Primeiros passos

1. **Crie a sua conta** em «Iniciar Sesión» → «Registrarse». Os utilizadores de exemplo servem para preencher as
   críticas: não se pode entrar com eles.
2. **Abra uma obra**, carregue em «Ver críticas…», escolha um aspeto e carregue em «Hacer critica».
3. **Para experimentar a administração**, mude a função do seu utilizador e volte a iniciar sessão:

   ```sql
   UPDATE star_critic.usuario_registrado SET rol = 'ADMINISTRADOR' WHERE nombre_usuario = 'O_SEU_UTILIZADOR';
   ```

## Limites

- **Só para o seu computador ou uma rede de confiança.** A API do servidor não pede sessão: quem chegar à porta pode ler e
  alterar os dados. Não a exponha à Internet tal como está.
- Testado em Linux. Só há testes automáticos da importação de listas a partir de CSV:
  `mvn -f StarCritic/pom.xml test`.

## Autor

Jesús Santos Baquero ([@jesussb-dev](https://github.com/jesussb-dev)). Os títulos, cartazes e imagens pertencem aos seus
donos e vêm do OMDb e do RAWG.
