# Tech Challenge - FIAP Cloud Games - 10NETT - Grupo 30 - Fase 2

## Sumário 📝

- Documentos
	- [Instruções TC Fase 2](./docs/TC-NETT-FASE-2.md)
	- [Processo de Colaboração](./docs/PROCESSO-COLABORACAO.md)
	- [Fluxos](./docs/FLUXOS.md)
- [Como rodar o projeto localmente](#como-rodar-o-projeto-localmente)
	- [Pré-requisitos](#pre-requisitos)
	- [Executando a aplicação](#executando-a-aplicacao)
- [Estrutura de pastas de cada repositório](#estrutura-de-pastas-de-cada-repositorio)
- [Como Adicionar migrações e atualizar banco de dados](#como-adicionar-migracoes-e-atualizar-banco-de-dados)

---

<a id="como-rodar-o-projeto-localmente"></a>
## Como rodar o projeto localmente ▶️

<a id="pre-requisitos"></a>
### Pré-requisitos ⚙️

- .NET 8 SDK instalado na sua máquina. Você pode baixar o .NET SDK [aqui](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).
- Git instalado na sua máquina. Você pode baixar o Git [aqui](https://git-scm.com/downloads).
- Docker instalado na sua máquina. Você pode baixar o Docker [aqui](https://www.docker.com/get-started).
- DBeaver ou outro cliente de banco de dados compatível com SQL Server. Você pode baixar o DBeaver [aqui](https://dbeaver.io/download/).
- Se você pretende rodar com Kubernetes, você pode:
	- Instalar o Minikube localmente. Você pode seguir as instruções [aqui](https://minikube.sigs.k8s.io/docs/start/).
	- Ou usar o Docker Desktop que já vem com o Kubernetes integrado. Você pode seguir as instruções [aqui](https://docs.docker.com/desktop/kubernetes/).

<a id="executando-a-aplicacao"></a>
### Executando a aplicação ▶️

1. Crie uma pasta para agrupar os repositórios e navegue até ela no terminal.
	``` bash
	mkdir 'tech-challenge-fase-2'
	cd '.\tech-challenge-fase-2\'
	```

2. Clonar os repositórios (crie uma pasta e clone todos dentro dela):
	``` bash
	git clone https://github.com/FIAP-10NET-Grupo-30/cloud-games-fase-2-orchestration.git
	git clone https://github.com/FIAP-10NET-Grupo-30/cloud-games-fase-2-users.git
	git clone https://github.com/FIAP-10NET-Grupo-30/cloud-games-fase-2-catalog.git
	git clone https://github.com/FIAP-10NET-Grupo-30/cloud-games-fase-2-notifications.git
	git clone https://github.com/FIAP-10NET-Grupo-30/cloud-games-fase-2-payments.git
	```

3. Navegar até o diretório de orquestração:
	``` bash
	cd .\cloud-games-fase-2-orchestration\
	```

4. Configurar as variáveis de ambiente

	Criar um arquivo `.env` na raiz do diretório de orquestração baseado no arquivo `.env.example` e configurar as variáveis de ambiente conforme necessário.
	> Obs: não comite o arquivo `.env` no controle de versão, pois ele pode conter informações sensíveis.

	Configurar o `client-secrets` de cada microsserviço. Para facilitar, rode o script abaixo para cada microsserviço:
	``` bash
	# service_name = users|catalog|payments|notifications
	.\scripts\open-user-secrets.ps1 service_name
	```

	> Obs: siga as configurações contidas no `environment` do respectivo `docker-compose.{users|catalog|payments|notifications}.yaml`.

5. Subir os containers com Docker Compose

	Rodar o script para subir todos os Docker Composes:
	``` bash
	.\scripts\docker-compose-commands.ps1 up
	```

	Se precisar parar os containers, rode:
	``` bash
	.\scripts\docker-compose-commands.ps1 down
	```

	Se precisar ver os logs de algum docker-compose específico, rode:
	``` bash
	# compose_name = infra|users|catalog|payments|notifications
	.\scripts\docker-compose-commands.ps1 logs compose_name
	```

6. Acessar as ferramentas e serviços:

	Acessar o DBeaver e conectar ao SQL Server:
	- Host: localhost
	- Porta: 1433
	- Usuário: sa
	- Senha: (Senha configurada na key `SQL_PASSWORD` do `.env`)
		> Obs: os bancos de dados serão criados automaticamente na primeira execução dos microsserviços, junto com as tabelas e dados iniciais (seed).

	Acessar o RabbitMQ Management:
	- URL: http://localhost:15672
	- Usuário: (Usuário configurado na key `RABBIT_USER` do `.env`)
	- Senha: (Senha configurada na key `RABBIT_PASS` do `.env`)

	Acessar o Grafana:
	- URL: http://localhost:3000
	- Usuário: (Usuário configurado na key `GRAFANA_USER` do `.env`)
	- Senha: (Senha configurada na key `GRAFANA_PASSWORD` do `.env`)
		> Obs: será necessário configurar o Data Source do Loki manualmente na primeira vez que acessar o Grafana.

	Acessar o Swagger de cada microsserviço:
	- `Users API`: http://localhost:5000/swagger/index.html
		> Usar o endpoint `/api/Auth/login` para gerar o token JWT com os dados do administrador criado no seed.
	- `Catalog API`: http://localhost:5001/swagger/index.html
		> Usar o token JWT obtido no `Users API`

---

<a id="estrutura-de-pastas-de-cada-repositorio"></a>
## Estrutura de pastas de cada repositório 📁

```
├── cloud-games-fase-2-orchestration/		# Orquestração com Docker Compose e Kubernetes
│ ├── docs/
│ │ ├── Fluxos/								# Pasta de fluxos
│ │ ├── FLUXOS.md							# Sumário dos fluxos
│ │ ├── PROCESSO-COLABORACAO.md				# Processo de Colaboração
│ │ └── TC-NETT-FASE-2.md					# Instruções do Tech Challenge Fase 2
│ │
│ ├── k8s/									# Manifests do Kubernetes
│ │
│ ├── scripts/
│ │ ├── docker-compose-commands.ps1			# Script para gerenciar os Docker Composes
│ │ ├── manage-migrations.ps1				# Script para gerenciar migrações
│ │ └── open-user-secrets.ps1				# Script para abrir o user-secrets de cada microsserviço
│ │
│ ├── .env									# Arquivo de variáveis de ambiente (não comitado)
│ ├── .env.example							# Exemplo de arquivo de variáveis de ambiente
│ ├── docker-compose.infra.yaml				# Arquivo Docker Compose para infraestrutura
│ ├── docker-compose.users.yaml				# Arquivo Docker Compose para microsserviço de Usuários
│ ├── docker-compose.catalog.yaml			# Arquivo Docker Compose para microsserviço de Catálogo
│ ├── docker-compose.payments.yaml			# Arquivo Docker Compose para microsserviço de Pagamentos
│ ├── docker-compose.notifications.yaml		# Arquivo Docker Compose para microsserviço de Notificações
│ └── README.md
│
├── cloud-games-fase-2-users/				# Microsserviço de Usuários
│ ├── .config/
│ │ └── dotnet-tools.json					# Configurações de ferramentas do .NET CLI (EF Core)
│ │
│ ├── docs/
│ │
│ ├── k8s/									# Manifests do Kubernetes
│ │
│ ├── src/
│ │ ├── Fiap.CloudGames.Api/				# Camada de API
│ │ ├── Fiap.CloudGames.Application/		# Serviços de aplicação e casos de uso
│ │ ├── Fiap.CloudGames.Domain/				# Entidades, Value Objects, Enums e Interfaces
│ │ └── Fiap.CloudGames.Infrastructure/		# Implementações de persistência e integrações externas
│ │
│ ├── tests/
│ │ └── Fiap.CloudGames.Tests/				# Testes Unitários
│ │
│ ├── .dockerignore							# Arquivo para ignorar arquivos no build do Docker
│ ├── .editorconfig							# Configurações do Editor
│ ├── .gitattributes						# Configurações do Git
│ ├── .gitignore							# Arquivo para ignorar arquivos no Git
│ ├── Dockerfile							# Arquivo Dockerfile para build da imagem
│ ├── cloud-games-fase-2-users.sln			# Solução do Visual Studio
│ └── README.md
│
├── cloud-games-fase-2-catalog/				# Microsserviço de Catálogo
│ ├── .config/
│ │ └── dotnet-tools.json					# Configurações de ferramentas do .NET CLI (EF Core)
│ │
│ ├── docs/
│ │
│ ├── k8s/									# Manifests do Kubernetes
│ │
│ ├── src/
│ │ ├── Fiap.CloudGames.Api/				# Camada de API
│ │ ├── Fiap.CloudGames.Application/		# Serviços de aplicação e casos de uso
│ │ ├── Fiap.CloudGames.Domain/				# Entidades, Value Objects, Enums e Interfaces
│ │ └── Fiap.CloudGames.Infrastructure/		# Implementações de persistência e integrações externas
│ │
│ ├── tests/
│ │ └── Fiap.CloudGames.Tests/				# Testes Unitários
│ │
│ ├── .dockerignore							# Arquivo para ignorar arquivos no build do Docker
│ ├── .editorconfig							# Configurações do Editor
│ ├── .gitattributes						# Configurações do Git
│ ├── .gitignore							# Arquivo para ignorar arquivos no Git
│ ├── Dockerfile							# Arquivo Dockerfile para build da imagem
│ ├── cloud-games-fase-2-catalog.sln		# Solução do Visual Studio
│ └── README.md
│
├── cloud-games-fase-2-payments/			# Microsserviço de Pagamentos
│ ├── .config/
│ │ └── dotnet-tools.json					# Configurações de ferramentas do .NET CLI (EF Core)
│ │
│ ├── docs/
│ │
│ ├── k8s/									# Manifests do Kubernetes
│ │
│ ├── src/
│ │ ├── Fiap.CloudGames.Worker/				# Camada de Worker
│ │ ├── Fiap.CloudGames.Application/		# Serviços de aplicação e casos de uso
│ │ ├── Fiap.CloudGames.Domain/				# Entidades, Value Objects, Enums e Interfaces
│ │ └── Fiap.CloudGames.Infrastructure/		# Implementações de persistência e integrações externas
│ │
│ ├── tests/
│ │ └── Fiap.CloudGames.Tests/				# Testes Unitários
│ │
│ ├── .dockerignore							# Arquivo para ignorar arquivos no build do Docker
│ ├── .editorconfig							# Configurações do Editor
│ ├── .gitattributes						# Configurações do Git
│ ├── .gitignore							# Arquivo para ignorar arquivos no Git
│ ├── Dockerfile							# Arquivo Dockerfile para build da imagem
│ ├── cloud-games-fase-2-payments.sln		# Solução do Visual Studio
│ └── README.md
│
└── cloud-games-fase-2-notifications/		# Microsserviço de Notificações
  ├── .config/
  │ └── dotnet-tools.json					# Configurações de ferramentas do .NET CLI (EF Core)
  │
  ├── docs/
  │
  ├── k8s/									# Manifests do Kubernetes
  │
  ├── src/
  │ ├── Fiap.CloudGames.Worker/				# Camada de Worker
  │ ├── Fiap.CloudGames.Application/		# Serviços de aplicação e casos de uso
  │ ├── Fiap.CloudGames.Domain/				# Entidades, Value Objects, Enums e Interfaces
  │ └── Fiap.CloudGames.Infrastructure/		# Implementações de persistência e integrações externas
  │
  ├── tests/
  │ └── Fiap.CloudGames.Tests/				# Testes Unitários
  │
  ├── .dockerignore							# Arquivo para ignorar arquivos no build do Docker
  ├── .editorconfig							# Configurações do Editor
  ├── .gitattributes						# Configurações do Git
  ├── .gitignore							# Arquivo para ignorar arquivos no Git
  ├── Dockerfile							# Arquivo Dockerfile para build da imagem
  ├── cloud-games-fase-2-notifications.sln			# Solução do Visual Studio
  └── README.md
```
```
├── src/
│ ├── Fiap.CloudGames.Api/                      # Camada de API
│ ├── Fiap.CloudGames.Worker/                   # Camada de Worker (No lugar da API, caso não seja necessária interação com Usuário)
│ ├── Fiap.CloudGames.Application/              # Serviços de aplicação e casos de uso
│ ├── Fiap.CloudGames.Domain/                   # Entidades, Value Objects, Enums e Interfaces
│ └── Fiap.CloudGames.Infrastructure/           # Implementações de persistência e integrações externas
├── tests/
│ └── Fiap.CloudGames.Tests/                    # Testes
├── k8s/										# Manifests do Kubernetes
└── docs/                                       # Documentos
```

---

<a id="como-adicionar-migracoes-e-atualizar-banco-de-dados"></a>
## Como Adicionar migrações e atualizar banco de dados 🛠️

Abra o terminal e navegue até o diretório de orquestração:
``` bash
cd .\cloud-games-fase-2-orchestration\
```

Script para adicionar uma nova migração:
``` bash
# service_name = users|catalog|payments|notifications
.\scripts\manage-migrations.ps1 service_name add "MigrationName"
```

Script para atualizar o banco de dados:
``` bash
# service_name = users|catalog|payments|notifications
.\scripts\manage-migrations.ps1 service_name update
```

Script para remover a última migração (que esteja pendente de atualização no banco de dados):
``` bash
# service_name = users|catalog|payments|notifications
.\scripts\manage-migrations.ps1 service_name remove
```
