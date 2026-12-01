# SystemX — Sistema de Gestão de Biblioteca

![Java 21](https://img.shields.io/badge/Java-21-orange)
![HTML5](https://img.shields.io/badge/HTML5-E34F26)
![CSS3](https://img.shields.io/badge/CSS3-1572B6)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E)
![Docker](https://img.shields.io/badge/Docker-supported-2496ED)

Protótipo de um sistema web de gerenciamento de biblioteca desenvolvido pelo squad **SystemX** para a disciplina de **Projeto e Engenharia de Software**.

A aplicação reúne operações de acervo, leitores, empréstimos e funcionários, com autenticação e permissões por perfil.

## Demonstração

- **Aplicação web:** https://sistem-x.vercel.app/
- **API:** https://systemx-yk02.onrender.com
- **Health check:** https://systemx-yk02.onrender.com/api/health

## Funcionalidades

- **Autenticação e perfis:** administrador, funcionário e visualizador (somente leitura).
- **Leitores:** cadastro, consulta, edição e desativação segura.
- **Livros e acervo:** cadastro e manutenção dos livros, com controle de exemplares disponíveis, emprestados e danificados.
- **Empréstimos:** registro, consulta por status, cancelamento antes da retirada, devolução e histórico por leitor.
- **Renovação:** uma prorrogação de 14 dias, permitida antes do vencimento.
- **Condição dos exemplares:** registro de danos, reparos e supervisão administrativa.
- **Funcionários:** gestão de contas internas, restrita ao administrador.

As regras incluem prazo padrão de 14 dias e limite de três empréstimos simultâneos por leitor.

## Tecnologias

- Backend: **Java 21**
- Interface: **HTML5, CSS3 e JavaScript** sem frameworks
- Persistência atual: arquivo JSON local
- Modelagem relacional documentada: **MySQL** (`database/schema.sql`)
- Deploy: Docker, Render e Vercel

## Como executar localmente

### Pré-requisitos

- JDK 21
- Bash

### 1. Clone o repositório

```bash
git clone https://github.com/vfflinux/SystemX.git
cd SystemX
```

### 2. Configure as credenciais

Copie o modelo de variáveis de ambiente e edite os valores:

```bash
cp .env.example .env
```

O arquivo `.env.example` contém as variáveis para os perfis administrador, funcionário e visualizador. Use senhas próprias e não compartilhe nem versione credenciais reais.

### 3. Compile e inicie o servidor

```bash
chmod +x run.sh
./run.sh
```

O servidor inicia por padrão na porta **8080**. Para escolher outra porta:

```bash
./run.sh 9090
```

Acesse a aplicação em http://localhost:8080 (ou na porta escolhida) e o health check em `/api/health`.

## Executar com Docker

Com Docker instalado e o arquivo `.env` configurado:

```bash
docker build -t systemx-biblioteca .
docker run --rm -p 8080:8080 --env-file .env systemx-biblioteca
```

Depois, acesse http://localhost:8080.

## Estrutura do projeto

```text
SystemX/
├── src/br/com/systemx/biblioteca/
│   ├── model/          # Entidades e enums
│   ├── repository/     # Acesso e persistência de dados
│   ├── service/        # Regras de negócio e autenticação
│   ├── web/            # Servidor HTTP e endpoints da API
│   └── Main.java       # Inicialização do backend
├── web/
│   ├── css/            # Estilos
│   ├── js/             # Lógica da interface
│   ├── index.html      # Aplicação web
│   └── config.js       # Configuração da API
├── database/schema.sql # Modelo relacional MySQL
├── .env.example       # Modelo de configuração
├── Dockerfile
├── render.yaml
└── run.sh
```

## Persistência e banco de dados

A aplicação Java atual mantém os dados em `data/systemx-db.json`. O arquivo `database/schema.sql` documenta o modelo relacional MySQL do projeto; ele não é necessário para iniciar o protótipo.

## Deploy

O repositório inclui `Dockerfile` e `render.yaml` para implantação do backend em serviços compatíveis com Docker, como o Render. Configure no ambiente de hospedagem as variáveis de credenciais listadas em `.env.example`. A interface também está publicada na Vercel.

## Casos de uso

| Casos | Área |
|---|---|
| UC01 | Autenticação e controle de acesso |
| UC02–UC05 | Cadastro e gestão de leitores |
| UC06–UC09 | Cadastro e gestão de livros |
| UC10–UC14 | Empréstimos, devoluções, prorrogações e consultas |
| UC15 | Condição e manutenção de exemplares |
| UC16 | Gestão de funcionários |

## Contexto acadêmico

Projeto desenvolvido em conjunto pelo squad **SystemX** para a disciplina de **Projeto e Engenharia de Software**.