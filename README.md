# 🍽️ Food Explorer

![React](https://img.shields.io/badge/React-18.2-61DAFB?logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-18+-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.18-000000?logo=express&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3-003B57?logo=sqlite&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)

Aplicação full-stack de cardápio digital com autenticação JWT, dois perfis de acesso (admin e cliente), CRUD completo com upload de imagens e busca inteligente por nome ou ingrediente.

> **[🚀 Ver Demo ao Vivo](https://foodexplorerrs.netlify.app/)**
>
> O back-end roda num plano gratuito que hiberna: o primeiro acesso pode demorar.

<p align="center">
  <img alt="Food Explorer Preview" src="./client/src/assets/images/foodexplorer.png" width="100%">
</p>

---

## Funcionalidades

- **Autenticação completa** — Cadastro, login e sessão persistente via JWT
- **Dois perfis de acesso** — Admin gerencia o cardápio; cliente navega e busca
- **CRUD de pratos** — Criar, editar, deletar pratos com imagem, categoria e tags de ingredientes
- **Busca inteligente** — Pesquisa unificada por nome do prato ou ingrediente (fallback com `INNER JOIN`)
- **Upload de imagens** — Multer com armazenamento em disco vinculado ao prato
- **Rotas protegidas** — Middleware em duas camadas (token válido → verificação de perfil admin)

---

## Tech Stack

### Client (`/client`)

| Tecnologia | Função |
|-----------|--------|
| React 18 | SPA com hooks e Context API para estado global de autenticação |
| Vite | Build tool com hot reload rápido |
| Styled Components | CSS-in-JS com escopo por componente |
| React Router DOM 6 | Três grupos de rotas separados por perfil (auth, app, admin) |
| Axios | HTTP client com injeção automática do token JWT |
| jwt-decode | Decode do token no client para determinar perfil |

### Server (`/server`)

| Tecnologia | Função |
|-----------|--------|
| Express | API RESTful com middlewares customizados |
| Knex | Query builder + migrations versionadas |
| SQLite | Banco relacional sem infraestrutura externa |
| bcryptjs | Hash de senhas |
| JWT | Tokens stateless com payload de perfil (`isAdmin`) |
| Multer | Upload de imagens com controle de extensão |
| PM2 | Gerenciamento de processo para produção |

---

## Decisões Técnicas

**Monorepo com client/server** — Front e back no mesmo repositório facilita onboarding, mantém versões sincronizadas e dá visão full-stack imediata a quem avalia o projeto.

**Context API em vez de Redux** — O estado global se resume a autenticação. Context API resolve sem complexidade extra de state manager.

**Rotas separadas por perfil** — Três grupos (`AuthRoutes`, `AppRoutes`, `AdminRoutes`) renderizados condicionalmente. O admin tem telas próprias que o cliente nunca vê — separação real, não botões escondidos com `{isAdmin && ...}`.

**Busca com fallback por ingrediente** — O controller primeiro busca por nome com `LIKE`. Se não encontra, faz `INNER JOIN` com a tabela de ingredientes. Busca unificada sem endpoint separado.

**Ingredientes como tabela separada** — FK com `onDelete CASCADE` em vez de string/JSON no prato. Permite busca relacional e garante integridade referencial.

**SQLite + Knex** — Escolha pragmática: demonstra modelagem relacional e migrations sem depender de servidor de banco externo. A troca para PostgreSQL seria uma mudança de config no Knex, não de código.

---

## Endpoints da API

| Método | Rota | Descrição | Auth |
|--------|------|-----------|------|
| `POST` | `/users` | Cadastro de usuário | — |
| `PUT` | `/users/:id` | Atualizar usuário | JWT |
| `POST` | `/sessions` | Login (retorna JWT) | — |
| `POST` | `/dishes` | Criar prato | Admin |
| `GET` | `/dishes` | Listar/buscar pratos | JWT |
| `GET` | `/dishes/:id` | Detalhes + ingredientes | JWT |
| `PUT` | `/dishes/:id` | Atualizar prato | Admin |
| `DELETE` | `/dishes/:id` | Remover prato | Admin |
| `PATCH` | `/dishes` | Upload de imagem | Admin |

---

## Modelo de Dados

```
users
├── id (PK, autoincrement)
├── name
├── email
├── password (bcrypt hash)
└── isAdmin (integer, default 0)

dishes
├── id (PK, autoincrement)
├── image
├── name
├── price (float)
├── description
├── category
└── user_id (FK → users.id)

ingredients
├── id (PK, autoincrement)
├── name
└── dish_id (FK → dishes.id, CASCADE)
```

---

## Estrutura do Projeto

```
food-explorer/
├── client/                  # Front-end React
│   ├── src/
│   │   ├── assets/          # Imagens e ícones
│   │   ├── components/      # 16 componentes reutilizáveis
│   │   ├── hooks/           # Context providers (auth, dish)
│   │   ├── pages/           # Telas por perfil (admin/ e cliente)
│   │   ├── routes/          # AuthRoutes, AppRoutes, AdminRoutes
│   │   ├── services/        # Configuração Axios
│   │   └── styles/          # Tema global
│   ├── package.json
│   └── vite.config.js
│
├── server/                  # Back-end Node.js
│   ├── src/
│   │   ├── config/          # JWT secret, Multer config
│   │   ├── controllers/     # Dishes, Users, Sessions, DishImage
│   │   ├── database/        # Knex migrations + conexão SQLite
│   │   ├── middlewares/      # ensureAuthenticated, verifyIsAdmin
│   │   ├── providers/       # DiskStorage para uploads
│   │   ├── routes/          # Definição de rotas
│   │   ├── utils/           # AppError
│   │   └── server.js        # Entry point
│   ├── package.json
│   └── knexfile.js
│
└── README.md
```

---

## Como Rodar Localmente

**Pré-requisitos:** Node.js 18+ e npm

### 1. Clone o repositório

```bash
git clone https://github.com/arturnery/food-explorer
cd food-explorer
```

### 2. Suba o servidor (back-end)

```bash
cd server
npm install
cp .env.example .env    # Configure AUTH_SECRET e PORT
npm run migrate
npm run dev
```

### 3. Suba o client (front-end)

```bash
cd ../client
npm install
npm run dev
```

> Acesse no navegador o endereço exibido no terminal (geralmente `http://localhost:5173`).

### Credenciais de teste

| Perfil | Email | Senha |
|--------|-------|-------|
| Admin | admin@email.com | 123456 |
| Cliente | Cadastre um novo usuário | — |

---

## O Que Aprendi

- Projetar e integrar front-end e back-end como aplicação full-stack funcional
- Implementar autenticação JWT completa: registro, login, persistência de sessão, rotas protegidas por perfil
- Modelar banco relacional com migrations versionadas e integridade referencial (FK + CASCADE)
- Separar responsabilidades com middlewares em camadas (auth → role check)
- Gerenciar uploads de arquivo integrados ao fluxo de CRUD
- Organizar componentes React de forma escalável com Styled Components e Context API

---

## Contato

**Artur Nery** — Desenvolvedor Full Stack

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/artur-matoso-nery-84a4971a9/)
[![Email](https://img.shields.io/badge/-Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:arturnery1997@gmail.com)
[![GitHub](https://img.shields.io/badge/-GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/arturnery)
