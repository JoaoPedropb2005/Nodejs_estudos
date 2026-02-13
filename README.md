# 📹 API REST de Vídeos - Node.js

Uma API REST simples e eficiente para gerenciar vídeos, desenvolvida com **Node.js** e **Fastify**.

## 🎯 Sobre o Projeto

Esta aplicação implementa um CRUD (Create, Read, Update, Delete) completo para gerenciar vídeos. Utiliza um banco de dados em memória para armazenamento rápido e sem complexidade de configuração, sendo perfeita para estudos e prototipagem.

## 🚀 Tecnologias Utilizadas

- **Node.js** - Runtime JavaScript
- **Fastify** (v5.7.4) - Framework web rápido e de baixo overhead
- **JavaScript (ES Modules)** - Sintaxe moderna com suporte a módulos

## 📋 Pré-requisitos

- Node.js v18+ instalado
- npm ou yarn

## 🔧 Instalação

1. Clone ou navegue até o repositório:
```bash
cd Nodejs_estudos
```

2. Instale as dependências:
```bash
npm install
```

## ▶️ Como Executar

### Modo Produção
```bash
npm start
```

### Modo Desenvolvimento (com reload automático)
```bash
npm run dev
```

O servidor iniciará na porta **3333**:
```
http://localhost:3333
```

## 📡 Endpoints da API

### 1️⃣ Criar Vídeo
**POST** `/videos`

Cria um novo vídeo no sistema.

**Request Body:**
```json
{
  "title": "Nome do Vídeo",
  "description": "Descrição do vídeo",
  "duration": "180"
}
```

**Response:** 
- Status: `201 Created`
- Body: Vazio

---

### 2️⃣ Listar Vídeos
**GET** `/videos`

Lista todos os vídeos cadastrados. Suporta busca por título.

**Query Parameters:**
- `search` (opcional) - Filtra vídeos por título

**Exemplos:**
```
GET http://localhost:3333/videos
GET http://localhost:3333/videos?search=node
```

**Response:**
```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "title": "Node.js Basics",
    "description": "Esse é o primeiro video",
    "duration": "180"
  }
]
```

---

### 3️⃣ Atualizar Vídeo
**PUT** `/videos/:id`

Atualiza os dados de um vídeo existente.

**Path Parameters:**
- `id` - UUID do vídeo

**Request Body:**
```json
{
  "title": "Novo Título",
  "description": "Nova descrição",
  "duration": "240"
}
```

**Response:** 
- Status: `204 No Content`
- Body: Vazio

---

### 4️⃣ Deletar Vídeo
**DELETE** `/videos/:id`

Remove um vídeo do sistema.

**Path Parameters:**
- `id` - UUID do vídeo

**Response:** 
- Status: `204 No Content`
- Body: Vazio

---

## 🧪 Testando a API

### Usando o arquivo HTTP incluído
O projeto inclui o arquivo `routes.http` com exemplos de requisições. Se você usar a extensão **REST Client** do VS Code, poderá executar as requisições diretamente no editor.

### Exemplos com cURL

**Criar vídeo:**
```bash
curl -X POST http://localhost:3333/videos \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Meu Vídeo",
    "description": "Descrição do vídeo",
    "duration": "180"
  }'
```

**Listar vídeos:**
```bash
curl http://localhost:3333/videos
```

**Listar com busca:**
```bash
curl "http://localhost:3333/videos?search=node"
```

**Atualizar vídeo:**
```bash
curl -X PUT http://localhost:3333/videos/seu-id-aqui \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Título Atualizado",
    "description": "Nova descrição",
    "duration": "240"
  }'
```

**Deletar vídeo:**
```bash
curl -X DELETE http://localhost:3333/videos/seu-id-aqui
```

## 📁 Estrutura do Projeto

```
Nodejs_estudos/
├── server.js              # Arquivo principal - configuração do Fastify e rotas
├── database-memory.js     # Classe de banco de dados em memória
├── routes.http           # Exemplos de requisições HTTP para testes
├── package.json          # Dependências e scripts do projeto
└── README.md             # Este arquivo
```

## 🗂️ Descrição dos Arquivos

### `server.js`
Arquivo principal da aplicação. Configura o servidor Fastify e define todas as rotas CRUD para gerenciar vídeos.

### `database-memory.js`
Implementa a classe `DatabaseMemory` que gerencia vídeos em memória usando uma estrutura `Map`. Fornece métodos para:
- `list(search)` - Listar vídeos com filtro opcional
- `create(video)` - Criar novo vídeo
- `update(id, video)` - Atualizar vídeo existente
- `delete(id)` - Remover vídeo

### `routes.http`
Arquivo contendo exemplos de requisições HTTP. Pode ser testado com extensões como REST Client do VS Code.

## 💡 Conceitos Aprendidos

Este projeto demonstra:
- ✅ Criação de um servidor HTTP com Fastify
- ✅ Implementação de API REST com operações CRUD
- ✅ Armazenamento de dados em memória
- ✅ Uso de UUIDs para identificação única
- ✅ Manipulação de parâmetros de rota e query
- ✅ Status HTTP apropriados
- ✅ Módulos ES6 em Node.js

## 📝 Scripts Disponíveis

- `npm start` - Iniciar servidor em modo produção
- `npm run dev` - Iniciar servidor em modo desenvolvimento com hot reload
- `npm test` - Executar testes (não configurado)

## ⚠️ Notas Importantes

- Os dados são armazenados **em memória**, portanto são **perdidos ao reiniciar** a aplicação
- Ideal para desenvolvimento, testes e aprendizado
- Para produção, considere usar um banco de dados real (PostgreSQL, MongoDB, etc.)

## 👨‍💻 Autor

Projeto de estudos em Node.js desenvolvido por JoaoPedropb2005

## 📄 Licença

ISC
