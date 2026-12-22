# myTask

Gerenciador de tarefas com quadros, listas e comentários, feito em dupla como projeto acadêmico entre agosto e outubro de 2025.

## O que faz

- Cadastro e login de usuários, com opção de continuar conectado.
- Criação de quadros e pesquisa por título ou motivo.
- Listas com tarefas dentro de cada quadro.
- Comentários nas tarefas.

## Tecnologias

- **Front-end:** React, TypeScript, Vite, Tailwind CSS, React Router, React Hook Form e Zustand
- **API:** Node.js, Express, Prisma, PostgreSQL, JWT, bcrypt e Zod

## Quem fez o quê

- **Henrique Laroque:** telas de login e cadastro, cabeçalho, menu lateral, contexto do usuário, configuração inicial da API, visual da criação de quadros e a primeira versão das rotas de administração.
- **Lucas Fernandes:** a maior parte da API, os quadros, as listas, as tarefas, os comentários e o painel de administração.

## Como rodar

Você precisa do Node.js e de um banco PostgreSQL.

### API

```bash
cd api
npm install
```

Crie o arquivo `api/.env`:

```env
DATABASE_URL="postgresql://usuario:senha@localhost:5432/mytask"
JWT_KEY="uma-chave-secreta"
```

```bash
npx prisma migrate dev
npm run dev
```

A API abre em `http://localhost:3000`.

### Front-end

Em outro terminal:

```bash
cd front
npm install
```

Crie o arquivo `front/.env`:

```env
VITE_API_URL=http://localhost:3000
```

```bash
npm run dev
```

## Limitações conhecidas

- O painel e as rotas de administração existem no código, mas ainda não estão ligados às rotas principais do front e da API.
- O `index.html` aponta para `main.tsx`, e o arquivo se chama `Main.tsx`. No Windows funciona, mas no Linux é preciso igualar os nomes.
