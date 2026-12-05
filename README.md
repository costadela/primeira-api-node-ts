#  Tarefas API

API REST simples para gerenciar uma lista de tarefas, feita com **Node.js**, **TypeScript** e **Express**.
Foi meu primeiro projeto de back-end: serviu para praticar rotas, parâmetros, middlewares e a separação em camadas (rotas → controller).

![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![License](https://img.shields.io/badge/licença-MIT-green)

![Requisição POST no Insomnia](assets/insomnia-post.png)

---

## ✨ Funcionalidades

- CRUD completo de tarefas (listar, buscar, criar, atualizar e excluir)
- Validação do campo obrigatório `nome`, com respostas `400` e `404` claras
- Middleware global que registra o horário de cada requisição
- Rotas de estudo para mostrar **query params**, **route params** e **request body**

## 🛠️ Tecnologias

| Ferramenta | Uso |
|---|---|
| [Node.js](https://nodejs.org/) | Ambiente de execução |
| [TypeScript](https://www.typescriptlang.org/) | Tipagem estática |
| [Express 5](https://expressjs.com/) | Framework HTTP |
| [ts-node-dev](https://github.com/wclr/ts-node-dev) | Recarrega o servidor automaticamente em desenvolvimento |
| [Insomnia](https://insomnia.rest/) | Testes manuais das rotas |

## 🚀 Como executar

**Pré-requisitos:** Node.js 18+ e Yarn.

```bash
# 1. Clone o repositório
git clone https://github.com/costadela/primeira-api-node-ts.git

# 2. Entre na pasta
cd primeira-api-node-ts

# 3. Instale as dependências
yarn

# 4. Inicie o servidor em modo de desenvolvimento
yarn dev
```

A API fica disponível em **http://localhost:3333**.

## 🏗️ Estrutura do projeto

```
src/
├── controllers/
│   └── TarefaController.ts   # Regras de negócio e array de tarefas em memória
├── routes.ts                 # Mapeia cada URL para um método do controller
└── server.ts                 # Configura o Express e sobe o servidor
```

O fluxo de uma requisição é: `server.ts` → `routes.ts` → `TarefaController`.

## 📌 Endpoints

### CRUD de tarefas

| Método | Rota | Descrição | Body | Respostas |
|---|---|---|---|---|
| `GET` | `/tarefas` | Lista todas as tarefas | – | `200` |
| `GET` | `/tarefa/:index` | Busca uma tarefa pela posição | – | `200`, `404` |
| `POST` | `/tarefa` | Cria uma tarefa | `{ "nome": "..." }` | `201`, `400` |
| `PUT` | `/tarefa/:index` | Atualiza uma tarefa | `{ "nome": "..." }` | `200`, `400`, `404` |
| `DELETE` | `/tarefa/:index` | Exclui uma tarefa | – | `200`, `404` |

> `:index` é a posição da tarefa na lista, começando em `0`.

### Rotas de estudo

Rotas só para demonstrar os conceitos do Express:

| Método | Rota | O que demonstra |
|---|---|---|
| `GET` | `/inicio-demo` | Rota básica |
| `GET` | `/busca` | Query params  |
| `GET` | `/tarefas-demo/:id` | Route params |
| `POST` | `/tarefas-demo` | Leitura do body em JSON |

## 🧪 Exemplos de uso

**Criar uma tarefa**

```bash
curl -X POST http://localhost:3333/tarefa \
  -H "Content-Type: application/json" \
  -d '{ "nome": "Estudar TypeScript" }'
```

Resposta `201`:

```json
["Estudar Node JS", "Estudar JavaScript", "Estudar TypeScript"]
```

**Buscar uma tarefa que não existe**

```bash
curl http://localhost:3333/tarefa/99
```

Resposta `404`:

```json
{ "message": "Tarefa não encontrada" }
```

## 🚧 Limitações e próximos passos

- [ ] Os dados ficam **em memória** e somem quando o servidor reinicia. Próximo passo: usar um banco de dados
- [ ] Trocar o índice do array por um `id` único em cada tarefa
- [ ] Ler a porta de uma variável de ambiente (`PORT`)
- [ ] Adicionar testes automatizados

## 👤 Autor

Feito por **[@costadela](https://github.com/costadela)**. 
