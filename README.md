# Farm Project

F.A.R.M Stack: FastAPI + React + MongoDB + Docker

Uma aplicação full-stack moderna de gerenciamento de tarefas (To-Do Lists) usando FastAPI para o backend, React para o frontend, MongoDB como banco de dados, tudo orquestrado com Docker.

## 📋 Sobre o Projeto

Este projeto foi desenvolvido como parte de um curso para demonstrar a integração completa da stack F.A.R.M (FastAPI, React, MongoDB) com containerização Docker. O foco principal foi entender como as tecnologias se conectam e como gerenciar um ambiente de desenvolvimento full-stack moderno.

**Funcionalidades:**
- ✅ Criar, visualizar e deletar listas de tarefas
- ✅ Adicionar, marcar e remover itens das listas
- ✅ Interface React responsiva
- ✅ API RESTful com FastAPI
- ✅ Persistência de dados no MongoDB Atlas
- ✅ Ambiente totalmente containerizado

## 🏗️ Estrutura do Projeto

```
farm-project/
├── backend/           # FastAPI + Python (Poetry)
│   ├── src/
│   │   ├── server.py  # Aplicação principal
│   │   └── dal.py     # Data Access Layer
│   ├── Dockerfile     # Container do backend
│   ├── pyproject.toml # Dependências Poetry
│   └── poetry.lock    # Lock file
├── frontend/          # React + JavaScript
│   ├── src/
│   │   ├── App.js     # Componente principal
│   │   ├── ListTodoLists.js
│   │   └── ToDoList.js
│   ├── package.json   # Dependências npm
│   └── public/
├── compose.yaml       # Orquestração Docker
├── .gitignore        # Arquivos ignorados
└── .env              # Variáveis de ambiente (não versionado)
```

## 🚀 Execução com Docker

### Pré-requisitos
- Docker e Docker Compose instalados
- Arquivo `.env` com as variáveis de ambiente

### Configuração do .env
Crie um arquivo `.env` na raiz do projeto:
```env
MONGODB_URI=mongodb+srv://user:password@cluster.mongodb.net/database_name
DEBUG=true
```

### Executar a aplicação
```bash
# Clonar o repositório
git clone <repository-url>
cd farm-project

# Iniciar todos os serviços
docker-compose up --build

# Ou apenas backend e frontend
docker-compose up --build backend frontend
```

### URLs de Acesso
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:3001
- **Swagger Docs**: http://localhost:3001/docs

## 🛠️ Tecnologias Utilizadas

### Backend
- **FastAPI**: Framework web moderno e rápido para Python
- **MongoDB**: Banco de dados NoSQL (MongoDB Atlas)
- **Motor**: Driver assíncrono para MongoDB
- **PyMongo**: Driver oficial MongoDB para Python
- **Pydantic**: Validação de dados e serialização
- **Poetry**: Gerenciamento de dependências Python
- **Uvicorn**: Servidor ASGI para FastAPI

### Frontend
- **React**: Biblioteca JavaScript para interfaces de usuário
- **Axios**: Cliente HTTP para consumir APIs
- **React Icons**: Biblioteca de ícones
- **Create React App**: Configuração e build tools

### DevOps
- **Docker**: Containerização da aplicação
- **Docker Compose**: Orquestração de múltiplos containers
- **Python 3.12**: Versão do Python utilizada
- **Node.js 22**: Runtime JavaScript para o frontend

## 🔧 Desenvolvimento

### Backend Local (sem Docker)
```bash
cd backend
poetry install
poetry shell
poetry run uvicorn src.server:app --host 0.0.0.0 --port 3001 --reload
```

### Frontend Local (sem Docker)
```bash
cd frontend
npm install
npm start
```

## 📚 Aprendizados

Este projeto foi uma excelente oportunidade para:
- Entender a integração entre FastAPI e React
- Trabalhar com MongoDB Atlas na nuvem
- Configurar ambientes Docker para desenvolvimento
- Gerenciar dependências com Poetry e npm
- Implementar comunicação entre containers
- Configurar proxies para desenvolvimento local

## 🤝 Contribuições

O código base foi desenvolvido como parte de um material de curso, com adaptações e configurações personalizadas para Docker e ambiente de desenvolvimento.