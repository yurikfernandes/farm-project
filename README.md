# Farm Project

F.A.R.M Stack: FastAPI + React + MongoDB

Uma aplicação full-stack moderna usando FastAPI para o backend, React para o frontend, e MongoDB como banco de dados.

## Estrutura do Projeto

```
farm-project/
├── backend/     # FastAPI + Python (Poetry)
│   ├── app/
│   ├── pyproject.toml
│   ├── poetry.lock
│   └── README.md
├── frontend/    # React + JavaScript (npm/yarn)
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── README.md
└── README.md
```

## Configuração e Execução

### Backend (FastAPI)
```bash
cd backend
poetry install
poetry shell
poetry run uvicorn main:app --reload
```

### Frontend (React)
```bash
cd frontend
npm install
npm start
```

### MongoDB
Certifique-se de ter o MongoDB rodando localmente ou configure uma conexão remota.

## Tecnologias

### Backend
- **FastAPI**: Framework web moderno e rápido para Python
- **MongoDB**: Banco de dados NoSQL
- **Motor**: Driver assíncrono para MongoDB
- **Pydantic**: Validação de dados
- **Poetry**: Gerenciamento de dependências

### Frontend
- **React**: Biblioteca JavaScript para interfaces
- **Axios**: Cliente HTTP para consumir APIs
- **React Router**: Roteamento no frontend
- **Material-UI**: Componentes de interface

## Desenvolvimento

1. Clone o repositório
2. Configure e execute o backend (veja `backend/README.md`)
3. Configure e execute o frontend (veja `frontend/README.md`)
4. Acesse a aplicação em `http://localhost:3000`