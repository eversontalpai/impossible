# Projeto Impossível

Sistema de encomendas, estoque e planejamento de produção para produtos fabricados ou preparados a partir de insumos. O foco inicial é alimentício, mas a mesma lógica vale para outros produtos com uma ficha de produção que define os insumos, as quantidades e o rendimento.

Para cada encomenda, a proposta é responder três perguntas: **quanto separar do estoque pronto, quanto produzir e quais insumos faltam comprar?** Se o estoque pronto cobrir o pedido, não é preciso planejar nova produção.

**Status:** base inicial do backend. Cadastro de produtos, insumos e fichas de produção (receitas, no caso de alimentos), controle de estoque, encomendas e lista de compras são funcionalidades planejadas.

## Tecnologias

- Java 25 e Spring Boot 4.2.0
- Maven Wrapper
- PostgreSQL 17 com Docker Compose
- Flyway para migrações do banco

## Como rodar localmente

Você precisa de Git, JDK 25 e Docker com Compose. Não é necessário instalar o Maven separadamente.

```bash
git clone https://github.com/eversontalpai/impossible.git
cd impossible
docker compose up -d postgresql
docker compose exec postgresql pg_isready -U postgres -d impossible_bd
./mvnw spring-boot:run
```

Se o PostgreSQL ainda não estiver aceitando conexões, aguarde alguns segundos e repita o comando `pg_isready` antes de iniciar a aplicação.

O Compose sobe apenas o banco. A aplicação roda fora do contêiner e, por padrão, conecta a `localhost:5432/impossible_bd`. A porta `5432` precisa estar livre. Os valores padrão de usuário e senha são exclusivos do ambiente local. Para usar outro banco ou credenciais, a aplicação lê `SPRING_DATASOURCE_URL`, `DB_USERNAME` e `DB_PASSWORD`.

O Flyway está habilitado para procurar migrações em `src/main/resources/db/migration`. Ainda não há scripts de migração versionados nesta versão.

## Testes

Com o PostgreSQL rodando e a partir da raiz do projeto:

```bash
./mvnw test
```

O teste inicial verifica se o contexto do Spring carrega. Ainda não há testes das regras de encomenda ou estoque. No Windows, use `mvnw.cmd` no lugar de `./mvnw`.

## Como parar

Encerre a aplicação com `Ctrl+C` e rode:

```bash
docker compose down
```

O volume `postgres_data` fica preservado.
