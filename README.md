# pet-api

API REST em Java e Spring Boot para gerenciar pets e seus donos, com MySQL. Cada pet pode ser enriquecido com os dados de um jogador buscados na [player-api](https://github.com/Daniel-Macedo-dev/player-api) (DynamoDB).

## Stack

- Java 25 (`java.version` do `pom.xml`)
- Spring Boot 3.5.5 (Web, Data JPA)
- MySQL
- Spring Cloud OpenFeign, para chamar a player-api
- Lombok
- Maven (wrapper incluído)

## Estrutura

O projeto Maven fica na pasta `pet_api/`. Pacote base: `com.daniel.pets`.

- `controller`: `PetController` (`/pet`) e `DonoController` (`/dono`)
- `business`: `PetService`, `DonoService`
- `client`: `PlayerClient` (Feign, aponta para `http://localhost:8081/player`)
- `dto`: `PetComPlayerDTO` e `PlayerDTO`
- `infrastructure/entities`: `Pet` (`nome`, `idade`, `peso`, `sexo`, dono) e `Dono` (`nome`, `email`, `telefone`, lista de pets)
- `infrastructure/repository`: repositórios JPA
- `Swagger/openapi.yaml`: especificação OpenAPI escrita à mão, na raiz do repositório

## Como rodar

Requisitos: JDK 25 e um MySQL local. O banco `pet_api` e as tabelas `pet_table` e `dono_table` são criados pelo Hibernate (`ddl-auto=update`); a URL e o usuário `root` com senha em branco estão em `pet_api/src/main/resources/application.properties`, e ajustar esses valores à sua instalação é necessário.

```bash
cd pet_api
./mvnw spring-boot:run        # Windows: .\mvnw.cmd spring-boot:run
```

A API sobe em `http://localhost:8080`. O endpoint `GET /pet/{id}/com-player` chama a player-api em `localhost:8081`, então ela precisa estar no ar.

## Endpoints

| Recurso | Rotas |
| --- | --- |
| Pet | `POST /pet`, `GET /pet`, `GET /pet/{id}`, `PUT /pet/{id}`, `PATCH /pet/{id}`, `DELETE /pet/{id}`, `GET /pet/{id}/com-player` |
| Dono | `POST /dono`, `GET /dono`, `GET /dono/{id}`, `PUT /dono/{id}`, `PATCH /dono/{id}`, `DELETE /dono/{id}` |
