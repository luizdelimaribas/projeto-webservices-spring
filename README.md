# Projeto Web Services

API REST desenvolvida com Java e Spring Boot para gerenciamento de usuários, pedidos, produtos e categorias. Este projeto foi desenvolvido a partir do curso **Java COMPLETO Programação Orientada a Objetos + Projetos**, ministrado pelo professor **Nelio Alves**, demonstrando o uso do Spring Data JPA para persistência, relacionamentos entre entidades, operações CRUD e containerização com Docker.

## Tecnologias utilizadas

- Java 25
- Spring Boot 4.1.2
- Spring Web MVC
- Spring Data JPA
- Hibernate
- PostgreSQL 17
- H2 Database
- Docker e Docker Compose
- Maven, com Maven Wrapper

## Pré-requisitos

### Para execução local (sem Docker)
- JDK 25
- PostgreSQL, quando usar o perfil `dev`
- Banco de dados PostgreSQL chamado `springboot_course`

### Para execução via Docker
- Docker Engine e Docker Compose instalados
- JDK 25 (para gerar o pacote `.jar` antes do build da imagem)

O Maven Wrapper já está incluído no projeto, portanto não é necessário instalar o Maven separadamente.

## Instalação e configuração

1. Certifique-se de que o JDK 25 está instalado e disponível no `PATH`.
2. Caso rode localmente sem Docker, crie o banco PostgreSQL `springboot_course` e ajuste a conexão em `src/main/resources/application-dev.properties`, se necessário.
3. Execute os comandos descritos abaixo a partir da raiz do projeto.

## Execução com Docker (Recomendado)

O projeto possui `Dockerfile` e `docker-compose.yml` configurados para subir a aplicação Java 25 e um banco de dados PostgreSQL 17 automaticamente.

1. Gere o arquivo `.jar` da aplicação:

```bash
./mvnw clean package -DskipTests
```

2. Construa a imagem e suba os containers (adicione `sudo` no Linux, caso necessário):

```bash
docker compose up --build
```

Para rodar em segundo plano (liberando o terminal):

```bash
docker compose up --build -d
```

- **API REST:** `http://localhost:8080`
- **Banco PostgreSQL (acesso externo via DBeaver/pgAdmin):** `localhost:5433` (banco `springboot_course`, usuário `postgres`, senha `123456`)

Para encerrar os containers mantendo os dados salvos no volume:

```bash
docker compose down
```

## Execução local (sem Docker)

O perfil ativo por padrão é `dev`, conforme `src/main/resources/application.properties`.

No Linux ou macOS:

```bash
./mvnw spring-boot:run
```

No Windows:

```cmd
mvnw.cmd spring-boot:run
```

A aplicação utiliza a porta padrão do Spring Boot, `8080`.

### Executar com o perfil de testes (H2 em memória)

O perfil `test` utiliza o banco H2 em memória e configura dados iniciais para testes manuais via API.

No Linux ou macOS:

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=test
```

No Windows:

```cmd
mvnw.cmd spring-boot:run -Dspring-boot.run.profiles=test
```

Com o perfil `test`, o console do H2 fica disponível em:

```text
http://localhost:8080/h2-console
```

## Variáveis de ambiente

Em execução local, as configurações são lidas dos arquivos `.properties`. Ao rodar via Docker Compose, as variáveis abaixo são injetadas no container da aplicação para conectá-lo ao serviço PostgreSQL:

| Variável | Valor no Docker Compose | Descrição |
| --- | --- | --- |
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://postgres:5432/springboot_course` | URL de conexão interna entre os containers |
| `SPRING_DATASOURCE_USERNAME` | `postgres` | Usuário do banco de dados |
| `SPRING_DATASOURCE_PASSWORD` | `123456` | Senha do banco de dados |

### Configuração geral

Arquivo: `src/main/resources/application.properties`

| Propriedade | Valor padrão | Descrição |
| --- | --- | --- |
| `spring.application.name` | `Projeto-web-services` | Nome da aplicação |
| `spring.profiles.active` | `dev` | Perfil ativo |
| `spring.jpa.open-in-view` | `true` | Mantém a sessão JPA aberta durante a requisição |

### Perfil de desenvolvimento

Arquivo: `src/main/resources/application-dev.properties`

| Propriedade | Valor configurado |
| --- | --- |
| `spring.datasource.url` | `jdbc:postgresql://localhost:5432/springboot_course` |
| `spring.datasource.username` | `postgres` |
| `spring.datasource.password` | `123456` |
| `spring.jpa.hibernate.ddl-auto` | `update` |
| `spring.jpa.show-sql` | `true` |
| `spring.jpa.properties.hibernate.format_sql` | `true` |

### Perfil de testes (H2)

Arquivo: `src/main/resources/application-test.properties`

| Propriedade | Valor configurado |
| --- | --- |
| `spring.datasource.url` | `jdbc:h2:mem:testdb` |
| `spring.datasource.username` | `sa` |
| `spring.datasource.password` | vazia |
| `spring.h2.console.enabled` | `true` |
| `spring.h2.console.path` | `/h2-console` |
| `spring.jpa.database-platform` | `H2Dialect` |

## Endpoints principais

| Recurso | Métodos |
| --- | --- |
| `/users` | `GET`, `POST` |
| `/users/{id}` | `GET`, `PUT`, `DELETE` |
| `/orders` | `GET` |
| `/orders/{id}` | `GET` |
| `/products` | `GET` |
| `/products/{id}` | `GET` |
| `/categories` | `GET` |
| `/categories/{id}` | `GET` |

## Estrutura das principais pastas

```text
├── Dockerfile            # Receita da imagem Docker da aplicação Java 25
├── docker-compose.yml    # Orquestração dos containers da API e do PostgreSQL
├── pom.xml               # Dependências e configurações do Maven
└── src/
    └── main/
        ├── java/com/exercicioCursoJava/Projeto/web/services/
        │   ├── config/       # Configuração e carga inicial de dados do perfil de testes
        │   ├── entities/     # Entidades JPA e seus relacionamentos
        │   ├── repositories/ # Repositórios Spring Data JPA
        │   ├── resources/    # Controladores REST
        │   └── services/     # Regras de acesso aos dados
        └── resources/
            ├── application.properties
            ├── application-dev.properties
            └── application-test.properties
```