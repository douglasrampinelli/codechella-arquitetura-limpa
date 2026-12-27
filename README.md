# CodeChella · Arquitetura Limpa em Java

API para cadastrar, listar, alterar e excluir usuários. O projeto usa esse fluxo para estudar como manter as regras de negócio separadas do transporte HTTP e da persistência.

**Java 17 · Spring Boot 3.2.2 · Spring Data JPA · PostgreSQL · Maven**

## Do HTTP ao banco

O ponto de entrada é [UsuarioController](src/main/java/br/com/alura/codechella/infra/controller/UsuarioController.java). A partir dele, acompanhe os casos de uso no [pacote da aplicação](src/main/java/br/com/alura/codechella/application/).

| Área | Responsabilidade |
| --- | --- |
| `domain` | Representação e regras do usuário |
| `application/usecases` | `CriarUsuario`, `ListarUsuarios`, `AlterarUsuario` e `ExcluirUsuario` |
| `application/gateways` | Contratos necessários aos casos de uso |
| `infra/controller` | Endpoints e representação HTTP com `UsuarioDto` |
| `infra/gateways` e `infra/persistence` | Implementações dos contratos e acesso ao banco |
| `config` | Configuração da aplicação |

Uma forma de explorar a separação das camadas é comparar o DTO recebido pela API com a entidade do domínio e com a representação persistida. Ao trocar a tecnologia de banco, quais dessas classes precisariam mudar?

## Execução local

Use JDK 17 e PostgreSQL em `localhost:5432`. Crie o banco `codechella_db` antes de iniciar. Confira o [application.properties](src/main/resources/application.properties) e forneça as credenciais por `SPRING_DATASOURCE_USERNAME` e `SPRING_DATASOURCE_PASSWORD` no ambiente de execução. Evite versionar credenciais pessoais.

Na raiz, escolha o comando adequado ao seu terminal.

| Operação | Linux ou macOS | PowerShell |
| --- | --- | --- |
| Conferir JDK e Maven | `sh mvnw -v` | `.\mvnw.cmd -v` |
| Rodar testes | `sh mvnw test` | `.\mvnw.cmd test` |
| Iniciar | `sh mvnw spring-boot:run` | `.\mvnw.cmd spring-boot:run` |

Os exemplos usam a porta padrão `8080`. Se já estiver ocupada, defina `SERVER_PORT` e ajuste os exemplos.

O projeto usa `spring.jpa.hibernate.ddl-auto=update`. Use um banco de desenvolvimento. Há também uma propriedade `hibernate.dialect` apontando para HSQL, embora o driver e a URL sejam de PostgreSQL. Em caso de erro de SQL, confira o dialeto efetivo escolhido pelo Hibernate.

## API

| Método | Caminho | Caso de uso |
| --- | --- | --- |
| POST | `/usuarios` | Criar |
| GET | `/usuarios` | Listar |
| PUT | `/usuarios/{cpf}` | Alterar |
| DELETE | `/usuarios/{cpf}` | Excluir |

### Exemplo de cadastro

Salve os dados fictícios em `usuario.json`. O campo `nascimento` usa o formato `AAAA-MM-DD`. O construtor de [Usuario](src/main/java/br/com/alura/codechella/domain/entities/usuario/Usuario.java) exige o CPF com pontos e hífen (`000.000.000-00`). A expressão regular confere o formato, sem validar os dígitos verificadores.

```json
{
  "cpf": "123.456.789-09",
  "nome": "Ana Exemplo",
  "nascimento": "1995-04-12",
  "email": "ana@example.org"
}
```

```bash
curl -i -X POST http://localhost:8080/usuarios -H "Content-Type: application/json" --data-binary @usuario.json
curl -i http://localhost:8080/usuarios
```

Confira se o usuário aparece na listagem. O GET lista todos os usuários. Para testar uma alteração, edite o nome em `usuario.json`, preserve o CPF do exemplo e execute:

```bash
curl -i -X PUT http://localhost:8080/usuarios/123.456.789-09 -H "Content-Type: application/json" --data-binary @usuario.json
curl -i http://localhost:8080/usuarios
```

O [adaptador JPA](src/main/java/br/com/alura/codechella/infra/gateways/RepositorioDeUsuarioJpa.java) usa o CPF da URL na busca e mantém o ID interno ao atualizar. Use um CPF existente. Se a busca falhar, a atualização devolve `null` ao controlador e a exclusão tenta acessar o ID de uma entidade ausente. Esses caminhos não implementam uma resposta 404 explícita.

## Testes e origem

Os [testes de domínio](src/test/java/br/com/alura/codechella/domain/entities/usuario/) são o ponto de partida para avaliar regras do usuário. O teste de contexto da aplicação pode precisar do PostgreSQL disponível.

Projeto de estudo de Clean Architecture da [Alura](https://www.alura.com.br/).
