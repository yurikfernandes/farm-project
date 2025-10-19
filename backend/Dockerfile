FROM python:3.12-slim

# Define variáveis de ambiente para Python
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

# Define diretório de trabalho
WORKDIR /usr/src/app

# Instala Poetry
RUN pip install poetry

# Configura Poetry para não criar virtual environment (já estamos no container)
ENV POETRY_NO_INTERACTION=1 \
    POETRY_VENV_IN_PROJECT=1 \
    POETRY_CACHE_DIR=/tmp/poetry_cache

# Copia arquivos de dependências
COPY pyproject.toml poetry.lock ./

# Instala dependências (sem dependências de desenvolvimento)
RUN poetry install --only=main && rm -rf $POETRY_CACHE_DIR

# Copia o código da aplicação
COPY ./app ./app

# Cria usuário não-root para segurança
RUN adduser --disabled-password --gecos '' --shell /bin/bash user \
    && chown -R user:user /usr/src/app
USER user

# Expõe a porta (corrigido para 3001)
EXPOSE 3001

# Comando para executar a aplicação
CMD ["poetry", "run", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "3001"]