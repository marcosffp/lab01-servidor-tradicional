<div align="center">
  <img src="images/banner.png" alt="Banner do projeto" width="100%" style="border-radius:12px" />
</div>

# Lab01 — Servidor Tradicional

> API REST de gerenciamento de tarefas construída para estudar, na prática, a **arquitetura cliente-servidor tradicional** (Coulouris et al., 2012): estado centralizado em um único processo, comunicação *request-reply* via HTTP e processamento síncrono das requisições. Projeto acadêmico — disciplina de Sistemas Distribuídos, PUC Minas.

---

## 🛠️ Stack

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-Auth-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Joi](https://img.shields.io/badge/Joi-Validation-F44250?style=for-the-badge)
![Helmet](https://img.shields.io/badge/Helmet-Security-49A078?style=for-the-badge)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)

---

## 📑 Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [Arquitetura](#-arquitetura)
- [Estrutura de pastas](#-estrutura-de-pastas)
- [Endpoints da API](#-endpoints-da-api)
- [Modelo de dados](#-modelo-de-dados)
- [Segurança](#-segurança)
- [Variáveis de ambiente](#-variáveis-de-ambiente)
- [Instalação e execução](#-instalação-e-execução)
- [Documentação do laboratório](#-documentação-do-laboratório)

---

## 📖 Sobre o projeto

Uma API de **gerenciamento de tarefas** (to-do list) com cadastro/login de usuários e CRUD de tarefas, usada como laboratório para observar — na prática — as características, vantagens e limitações do modelo cliente-servidor tradicional: um único processo Node.js, um único arquivo de banco SQLite e nenhum balanceamento de carga. As reflexões sobre os gargalos e pontos de falha dessa arquitetura estão documentadas em [`reflexao.md`](reflexao.md).

## 🏛️ Arquitetura

Monólito em camadas, com estado **centralizado** no processo Express e persistência em arquivo único (SQLite):

```
┌──────────────────────────────────────────────────────────┐
│                     Cliente (HTTP/JSON)                   │
└───────────────────────────┬───────────────────────────────┘
                            │  Request / Reply síncrono
┌───────────────────────────▼───────────────────────────────┐
│  server.js — Express App                                  │
│  helmet · cors · rate-limit · body-parser · logging       │
└─────────────┬──────────────────────────────┬──────────────┘
              ▼                              ▼
      routes/auth.js                  routes/tasks.js
      (registro, login)         (CRUD + estatísticas, autenticado)
              │                              │
              ▼                              ▼
   middleware/validation (Joi)   middleware/auth (JWT) + validation
              │                              │
              ▼                              ▼
        models/User.js                 models/Task.js
   (hash bcrypt, geração JWT)        (regras e serialização)
              │                              │
              └──────────────┬───────────────┘
                             ▼
                database/database.js
              SQLite — tasks.db (users · tasks)
```

## 📁 Estrutura de pastas

```
.
├── server.js                # bootstrap do Express, middlewares globais e rotas
├── config/database.js       # porta, segredo JWT e configuração de rate limit
├── database/
│   ├── database.js          # wrapper promisificado do SQLite + criação das tabelas
│   └── tasks.db             # arquivo do banco (gerado em runtime)
├── models/
│   ├── User.js              # hash de senha, comparação e geração de JWT
│   └── Task.js              # validação de domínio e serialização
├── middleware/
│   ├── auth.js              # validação do Bearer token (JWT)
│   └── validation.js        # schemas Joi (register, login, task)
├── routes/
│   ├── auth.js              # POST /register, /login
│   └── tasks.js             # CRUD de tarefas + /stats/summary
├── reflexao.md              # análise crítica da arquitetura tradicional
└── servidor_tradicional.md  # roteiro e fundamentação teórica do laboratório
```

## 🌐 Endpoints da API

### Autenticação — `/api/auth`

| Método | Rota        | Descrição                          | Corpo (JSON)                                                       |
|--------|-------------|------------------------------------|--------------------------------------------------------------------|
| POST   | `/register` | Cria um usuário e retorna um token | `email, username, password, firstName, lastName`                  |
| POST   | `/login`    | Autentica e retorna um token       | `identifier` (email ou username), `password`                      |

### Tarefas — `/api/tasks`

> Todas as rotas exigem o header `Authorization: Bearer <token>`.

| Método | Rota             | Descrição                                                   |
|--------|------------------|-------------------------------------------------------------|
| GET    | `/`              | Lista as tarefas do usuário (filtros opcionais `?completed=` e `?priority=`) |
| POST   | `/`              | Cria uma tarefa (`title`, `description`, `priority`)        |
| GET    | `/:id`           | Busca uma tarefa específica do usuário                      |
| PUT    | `/:id`           | Atualiza título, descrição, status e prioridade             |
| DELETE | `/:id`           | Remove uma tarefa                                            |
| GET    | `/stats/summary` | Totais de tarefas, concluídas, pendentes e taxa de conclusão |

### Utilitários

| Método | Rota      | Descrição                                  |
|--------|-----------|--------------------------------------------|
| GET    | `/`       | Informações do serviço e lista de endpoints |
| GET    | `/health` | Health check (status, uptime, timestamp)   |

Todas as respostas seguem o envelope `{ success, message?, data?, errors? }`.

## 🗄️ Modelo de dados

Banco SQLite (`database/tasks.db`), com tabelas criadas automaticamente na inicialização:

| Tabela  | Campos principais                                                                 |
|---------|-----------------------------------------------------------------------------------|
| `users` | `id (PK)`, `email`, `username`, `password (hash)`, `firstName`, `lastName`, `createdAt` |
| `tasks` | `id (PK)`, `title`, `description`, `completed`, `priority`, `userId (FK → users)`, `createdAt` |

## 🔒 Segurança

- **Senhas**: hash com `bcryptjs` (12 *salt rounds*)
- **Autenticação**: JWT *stateless*, expiração de 24h (`models/User.js`, `middleware/auth.js`)
- **Validação de entrada**: schemas `Joi` para registro, login e tarefas (`middleware/validation.js`)
- **Cabeçalhos HTTP**: `helmet`
- **Rate limiting**: até 1000 requisições / 15 min por IP (`express-rate-limit`)
- **CORS** habilitado para integração com clientes externos

## 🔑 Variáveis de ambiente

| Variável     | Descrição                          | Padrão            |
|--------------|------------------------------------|-------------------|
| `PORT`       | Porta em que o servidor escuta     | `3000`            |
| `JWT_SECRET` | Segredo usado para assinar os JWT  | `seu-secret-aqui` |

## 🚀 Instalação e execução

### Pré-requisitos
- Node.js 18+ e npm

### Passo a passo

```bash
# 1. Instale as dependências
npm install

# 2. (opcional) defina variáveis de ambiente
export PORT=3000
export JWT_SECRET="sua-chave-secreta"

# 3. Suba o servidor
npm run dev     # com nodemon (desenvolvimento)
npm start       # produção
```

O servidor inicia em `http://localhost:3000`, cria o arquivo `database/tasks.db` (se não existir) e expõe o health check em `http://localhost:3000/health`.

```bash
# Rodar a suíte de testes (Jest + Supertest)
npx jest
```

## 📚 Documentação do laboratório

- [`servidor_tradicional.md`](servidor_tradicional.md) — objetivos, fundamentação teórica e cenário do roteiro
- [`reflexao.md`](reflexao.md) — análise crítica sobre escalabilidade, pontos de falha, gargalos e o processo de atualização em produção dessa arquitetura

---

<div align="center">
  <img src="images/banner-institucional.svg" alt="PUC Minas" width="70%" />
</div>

<p align="center">Fonte do banner: <a href="https://github.com/joaopauloaramuni">João Paulo Carneiro Aramuni</a></p>