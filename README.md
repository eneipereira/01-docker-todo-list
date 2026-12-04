# Docker Todo List

Projeto de estudo da Trybe cujo foco é praticar comandos Docker, criar imagens
e orquestrar com Docker Compose uma aplicação Todo List já fornecida, composta
por frontend, backend e teste de saúde.

## Tecnologias

- Docker e Docker Compose
- Node.js e Express no backend
- React no frontend
- Persistência das tarefas em arquivos JSON

## Pré-requisitos

- Docker Engine
- Docker Compose

## Executar

A partir da raiz do projeto, construa as três imagens usadas pelo Compose:

```bash
cd docker
docker build -t todobackend ./todo-app/back-end
docker build -t todofrontend ./todo-app/front-end
docker build -t todotests ./todo-app/tests
docker-compose up -d
```

O frontend fica disponível em <http://localhost:3000> e a API em
<http://localhost:3001>. O serviço de testes executa o teste de saúde da
aplicação.

Para parar os serviços, a partir da pasta `docker`:

```bash
docker-compose down
```

## Testes

O serviço `todotests` executa os testes de saúde definidos em
`docker/todo-app/tests/e2e/health_status.test.js`. A configuração de testes
Jest da raiz depende de arquivos de avaliação que não estão presentes nesta
cópia do projeto.

## Estrutura

- `docker/docker-compose.yml`: orquestra frontend, backend e testes.
- `docker/docker-commands/`: exercícios com comandos Docker.
- `docker/todo-app/back-end/`: API Express e dados JSON.
- `docker/todo-app/front-end/`: aplicação React e configuração Nginx.
- `docker/todo-app/tests/`: teste de saúde executado no container.
