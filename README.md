# API Controle Financeiro

API em C# e ASP.NET Core para um sistema de controle financeiro. A versão publicada inclui consulta a registros de auditoria, uma operação de recuperação de registro e processamento de notificações de domínio em segundo plano.

## Como executar com Docker

Com Git e Docker Compose instalados, clone o repositório:

```bash
git clone https://github.com/caio-arthur/api-controle-financeiro.git
cd api-controle-financeiro
```

Crie um arquivo `.env` na raiz com os valores de exemplo abaixo. A senha é fictícia e serve apenas para o banco local da demonstração. `database` é o nome do serviço PostgreSQL na rede do Compose.

```dotenv
ASPNETCORE_ENVIRONMENT=Development
DATABASE_PROVIDER=PostgreSQL
DB_HOST=database
DB_PORT=5432
DB_NAME=controle_financeiro
DB_USER=app_local
DB_PASSWORD=senha_ficticia_local
```

```bash
docker compose up --build
```

Abra [http://localhost:8080/swagger](http://localhost:8080/swagger). Use `GET /api/auditoria` e clique em **Try it out** para consultar os registros. Em um banco local recém-criado, a lista pode estar vazia até que existam registros de auditoria.

## Auditoria e processamento em segundo plano

O [controller de auditoria](src/API/Controllers/AuditoriaController.cs) encaminha a consulta ao MediatR. A recuperação de um registro também pode ser explorada em `POST /api/auditoria/{id}/recuperar-registro`, com um identificador válido do ambiente de teste.

O [worker de Outbox](src/API/Workers/Outbox/ProcessadorOutboxBackgroundService.cs) lê mensagens pendentes do PostgreSQL em lotes, em ordem de criação. Ele publica notificações internas pelo MediatR e marca o processamento no banco. Falhas de processamento ficam registradas na mensagem.

## Arquitetura

| Camada | Responsabilidade |
| --- | --- |
| [Domain](src/Domain) | Entidades e regras de domínio |
| [Application](src/Application) | Comandos, consultas e contratos de aplicação |
| [Infrastructure](src/Infrastructure) | Persistência com Entity Framework Core e PostgreSQL |
| [API](src/API) | Controllers, Swagger, configuração e workers |

A solução usa .NET 9, Clean Architecture, CQRS, MediatR e Gridify.

## Execução sem Docker e migrações

Com o SDK .NET 9 e um PostgreSQL acessível, defina `ConnectionStrings__DefaultConnection` no ambiente com a conexão do banco local e rode `dotnet run --project src/API`. Consulte a URL exibida no terminal para acessar o Swagger.

Para gerar uma migração com a ferramenta `dotnet-ef` 9, use:

```bash
dotnet ef migrations add NomeDaMigracao --project src/Infrastructure --startup-project src/API --output-dir Migrations
```
