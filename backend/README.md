# Backend - FastAPI

Este é o backend da aplicação F.A.R.M Stack usando FastAPI.

## Configuração

1. Instale as dependências com Poetry:
```bash
cd backend
poetry install
```

2. Ative o ambiente virtual:
```bash
poetry shell
```

3. Execute o servidor de desenvolvimento:
```bash
poetry run uvicorn main:app --reload
```

## Estrutura do Projeto

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── models/
│   ├── routers/
│   └── database.py
├── pyproject.toml
└── README.md
```

## Tecnologias

- **FastAPI**: Framework web moderno e rápido
- **MongoDB**: Banco de dados NoSQL
- **Motor**: Driver assíncrono para MongoDB
- **Pydantic**: Validação de dados