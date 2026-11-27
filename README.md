# Helpdesk — Sistema de Gerenciamento de Chamados

> **Status: Em desenvolvimento.**
> Este projeto está em construção e sua estrutura, funcionalidades e documentação poderão sofrer alterações ao longo do desenvolvimento.

Sistema full-stack de gerenciamento de chamados de suporte técnico. A aplicação oferece um ambiente de atendimento no qual administradores gerenciam técnicos e serviços, técnicos atendem aos chamados atribuídos a eles e clientes solicitam serviços e acompanham seus atendimentos.

A solução contempla gerenciamento de usuários e permissões, controle de serviços e chamados, autenticação, validação de dados, integração entre front-end e back-end e testes automatizados.

## Objetivos do projeto

- Desenvolver uma aplicação full-stack integrada por meio de uma API própria.
- Implementar autenticação com JWT e controle de acesso baseado nos perfis de usuário.
- Aplicar regras de negócio para gerenciamento de usuários, serviços e chamados.
- Trabalhar com banco de dados relacional e gerenciamento de migrações.
- Validar dados de entrada e implementar testes automatizados.
- Construir uma interface responsiva seguindo o conceito Mobile First e o layout de referência do Figma.
- Disponibilizar a aplicação por meio de deploy do front-end e do back-end.

## Tecnologias

As tecnologias previstas para o desenvolvimento são:

**Front-end**

- React
- TypeScript
- Vite
- Tailwind CSS

**Back-end**

- Node.js
- Express.js
- TypeScript
- PostgreSQL
- Knex
- Zod
- JWT

**Testes, ambiente e ferramentas**

- Jest
- Supertest
- Docker e Docker Compose
- ESLint
- Prettier
- Git e GitHub

## Funcionalidades previstas

A aplicação contará com três perfis de acesso: Administrador, Técnico e Cliente. Cada perfil terá permissões e funcionalidades específicas.

### Administrador

- Criar, listar e editar contas de técnicos.
- Criar, listar, editar e desativar serviços.
- Listar, editar e excluir contas de clientes.
- Visualizar todos os chamados e suas informações.
- Alterar o status dos chamados.

### Técnico

- Editar o próprio perfil e adicionar uma imagem de perfil.
- Visualizar os chamados atribuídos a ele.
- Adicionar serviços a um chamado durante o atendimento.
- Alterar o status do chamado para **Em atendimento** ou **Encerrado**.

### Cliente

- Criar, editar e excluir a própria conta.
- Adicionar uma imagem de perfil.
- Consultar os técnicos disponíveis.
- Criar chamados selecionando um técnico e pelo menos um serviço.
- Visualizar o histórico dos próprios chamados.

### Chamados e serviços

- Relacionar cada chamado a um cliente e a um técnico responsável.
- Permitir a inclusão de vários serviços em um mesmo chamado.
- Exibir os valores individuais dos serviços e o valor total do chamado.
- Manter os serviços desativados nos chamados existentes, impedindo sua seleção em novos chamados.
- Trabalhar com os status **Aberto**, **Em atendimento** e **Encerrado**.

## Estrutura do projeto

O repositório utiliza uma estrutura organizada em dois projetos independentes: `backend` e `frontend`.

```text
helpdesk-fullstack/
├── .github/
│   └── workflows/
│       └── pages.yml
├── .husky/
│   └── pre-commit
├── backend/
│   ├── public/
│   ├── src/
│   │   ├── app.ts
│   │   └── server.ts
│   ├── .env.example
│   ├── eslint.config.mjs
│   ├── package-lock.json
│   ├── package.json
│   └── tsconfig.json
├── frontend/
│   ├── public/
│   │   └── favicon.png
│   ├── src/
│   │   ├── App.tsx
│   │   ├── app.module.css
│   │   ├── global.css
│   │   └── main.tsx
│   ├── .nvmrc
│   ├── eslint.config.js
│   ├── index.html
│   ├── package-lock.json
│   ├── package.json
│   ├── tsconfig.app.json
│   ├── tsconfig.json
│   ├── tsconfig.node.json
│   └── vite.config.ts
├── .editorconfig
├── .gitattributes
├── .gitignore
├── .prettierignore
├── .prettierrc
└── LICENSE
```

_A estrutura representa o estágio inicial do projeto e será atualizada conforme novos módulos, funcionalidades e configurações forem adicionados._

## Como executar localmente

### Pré-requisitos

- Node.js
- npm
- PostgreSQL
- Docker e Docker Compose (para execução do ambiente conteinerizado)

### 1. Clonar o repositório

```bash
git clone https://github.com/SEU-USUARIO/helpdesk-fullstack.git
cd helpdesk-fullstack
```

### 2. Instalar as dependências

Back-end:

```bash
cd backend
npm install
```

Front-end:

```bash
cd ../frontend
npm install
```

### 3. Configurar as variáveis de ambiente

Na pasta `backend`, utilize o arquivo `.env.example` como referência para criar seu arquivo `.env` e preencher as configurações necessárias para o ambiente local.

```bash
cd backend
```

```bash
cp .env.example .env
```

As variáveis necessárias serão documentadas conforme a configuração do banco de dados, da autenticação e dos demais serviços.

**Importante:** arquivos `.env` não devem ser enviados ao repositório. Utilize os arquivos de exemplo para documentar as variáveis necessárias sem expor informações sensíveis.

### 4. Executar a aplicação

Os comandos de execução, migração do banco de dados e inicialização do ambiente Docker serão documentados após a configuração dos respectivos scripts e serviços.

Consulte os arquivos `package.json` de cada aplicação para acompanhar os scripts disponíveis durante o desenvolvimento.

## Testes

A aplicação contará com testes automatizados utilizando Jest e Supertest.

A cobertura planejada inclui:

- Autenticação e autorização.
- Usuários e permissões de cada perfil.
- Cadastro e gerenciamento de serviços.
- Criação e gerenciamento de chamados.
- Regras de negócio e validações dos principais fluxos.

As instruções para execução dos testes serão adicionadas após a configuração do ambiente de testes.

## Deploy

O projeto prevê a publicação independente do front-end e do back-end.

| Aplicação | Plataforma        | Link     |
| --------- | ----------------- | -------- |
| Front-end | Vercel ou Netlify | Em breve |
| Back-end  | Render            | Em breve |

Os links públicos serão adicionados após a conclusão dos respectivos deploys.

## Documentação

A documentação específica de cada aplicação será disponibilizada em seus respectivos diretórios:

- [Back-end](./backend/README.md) — instalação, configuração, arquitetura, banco de dados, autenticação, endpoints e testes.
- [Front-end](./frontend/README.md) — instalação, configuração, estrutura, funcionalidades e integração com a API.

## Licença

Este projeto está sob a licença definida no arquivo [LICENSE](./LICENSE).
