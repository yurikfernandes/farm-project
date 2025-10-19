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

# Configura Poetry para instalar no sistema Python
RUN poetry config virtualenvs.create false

# Copia arquivos de dependências
COPY pyproject.toml poetry.lock ./

# Instala dependências
RUN poetry install --only=main && \
    rm -rf $POETRY_CACHE_DIR

# Copia o código da aplicação
COPY ./src ./src

# Adiciona src ao PYTHONPATH
ENV PYTHONPATH=/usr/src/app/src:$PYTHONPATH

# Cria usuário não-root para segurança
RUN adduser --disabled-password --gecos '' --shell /bin/bash user \
    && chown -R user:user /usr/src/app
USER user

# Expõe a porta
EXPOSE 3001

# Comando para executar a aplicação
CMD ["poetry", "run", "uvicorn", "src.server:app", "--host", "0.0.0.0", "--port", "3001"]