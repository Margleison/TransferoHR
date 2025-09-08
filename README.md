# TransferoHR

Sistema de gestão de recursos humanos desenvolvido em .NET 8 Web API com arquitetura limpa.

## Estrutura do Projeto

- **TransferoHR.Domain**: Entidades, enums, exceções e validadores
- **TransferoHR.Services**: Lógica de negócio e serviços
- **TransferoHR.Infra**: Acesso a dados e repositórios
- **TransferoHR.WebApi**: API controllers e configuração
- **TransferoHR.Test**: Testes unitários

## Tecnologias Utilizadas

- .NET 8
- Entity Framework Core
- MySQL
- AutoMapper
- Swagger/OpenAPI
- xUnit para testes

## Como Executar

1. Configure a string de conexão no `appsettings.json`
2. Execute as migrações: `dotnet ef database update`
3. Inicie a aplicação: `dotnet run --project src/TransferoHR.WebApi`
4. Acesse a documentação da API em: `https://localhost:7000/swagger`
