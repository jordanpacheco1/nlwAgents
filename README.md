# NLW Agents

Projeto Full-Stack desenvolvido durante o evento Next Level Week (NLW) da Rocketseat. A aplicação consiste em um backend (API RESTful) e um frontend (React) para interação com um sistema de perguntas e respostas com salas.

## 🏛️ Arquitetura

O projeto é dividido em duas partes principais:

-   **`backend/`**: Serviço Node.js construído com Fastify, responsável pela lógica de negócio, gerenciamento de banco de dados com Drizzle ORM e comunicação com a API do Gemini.
-   **`frontend/`**: Aplicação web em React (Vite), utilizando TailwindCSS para estilização e TanStack Query para gerenciamento de estado do servidor.

Ambos os projetos utilizam **TypeScript** para tipagem estática e **Biome** para linting e formatação de código.

---

## 🚀 Backend

### Tecnologias Utilizadas

-   **Framework**: [Fastify](https://fastify.io/)
-   **ORM**: [DrizzleORM](https://orm.drizzle.team/) com [PostgreSQL](https://www.postgresql.org/)
-   **Validação**: [Zod](https://zod.dev/)
-   **IA**: [Google Gemini](https://ai.google.dev/)
-   **Containerização**: [Docker](https://www.docker.com/)

### Setup e Configuração

1.  **Navegue até a pasta do backend:**
    ```bash
    cd backend
    ```

2.  **Instale as dependências:**
    ```bash
    npm install
    ```

3.  **Inicie o banco de dados com Docker:**
    ```bash
    docker compose up -d
    ```
    Isso iniciará um container PostgreSQL com a extensão `pgvector`.

4.  **Configure as variáveis de ambiente:**
    Crie um arquivo `.env` na raiz da pasta `backend/`, baseando-se no exemplo ou nas variáveis necessárias para o projeto (conexão com o banco, chaves de API, etc.).

5.  **Execute as migrações do banco (opcional, se necessário):**
    ```bash
    npm run db:migrate
    ```

6.  **Inicie o servidor de desenvolvimento:**
    ```bash
    npm run dev
    ```
    O servidor estará disponível em `http://localhost:3333`.

---

## ✨ Frontend

### Tecnologias Utilizadas

-   **Framework/Lib**: [React](https://react.dev/) v19 com [Vite](https://vitejs.dev/)
-   **Estilização**: [TailwindCSS](https://tailwindcss.com/)
-   **Componentes**: [Shadcn/ui](https://ui.shadcn.com/) e [Radix UI](https://www.radix-ui.com/)
-   **Gerenciamento de Estado**: [TanStack Query (React Query)](https://tanstack.com/query/latest)
-   **Roteamento**: [React Router DOM](https://reactrouter.com/)
-   **Formulários**: [React Hook Form](https://react-hook-form.com/) com [Zod](https://zod.dev/)

### Setup e Configuração

1.  **Navegue até a pasta do frontend:**
    ```bash
    cd frontend
    ```

2.  **Instale as dependências:**
    ```bash
    npm install
    ```

3.  **Inicie o servidor de desenvolvimento:**
    ```bash
    npm run dev
    ```
    A aplicação estará disponível em `http://localhost:5173`.

## ⚙️ Configuração Geral

Para rodar o projeto completo, você precisará ter os dois ambientes (backend e frontend) rodando simultaneamente em terminais diferentes.