# WorkoutAPI - Desafio de Código

Este repositório contém uma API para gerenciamento de treinos (Workout), desenvolvida com **Python**, **FastAPI**, **SQLAlchemy**, **Alembic** e **Docker**

## 🚀 Status e Propósito
Este é um projeto de **estudo e desenvolvimento contínuo**. Ele está sendo construído como parte de um desafio de código e é constantemente atualizado conforme novos conhecimentos são adquiridos.
> **Nota:** Mudanças estruturais e refatorações podem ocorrer com frequência à medida que novas funcionalidades e melhores práticas são implementadas.

---

## 🛠️ Tecnologias Principais
* **Python 3.12+**
* **FastAPI** (Web Framework)
* **Poetry** (Gerenciador de dependências e ambiente)
* **PostgreSQL** (Banco de dados via Docker)
* **SQLAlchemy** (ORM)
* **Alembic** (Migrações de banco de dados)

---

## 📦 Gerenciamento de Dependências (Poetry)
Este projeto utiliza o **Poetry** em vez do `venv` tradicional ou `requirements.txt`. O Poetry garante que todas as dependências estejam sincronizadas e evita conflitos de versão.

**Para instalar as dependências:**
```bash
# Certifique-se de ter o poetry instalado: pip install poetry
poetry install

Para rodar o projeto:
Bash

poetry run uvicorn workout_api.main:app --reload
```

## 🐘 Banco de Dados e Docker

O projeto utiliza um banco de dados Postgres rodando em um container Docker.
1. Subindo o Banco

Certifique-se de que o Docker está rodando e inicie o serviço do banco de dados:
```Bash

docker-compose up -d

```

## 2. Migrações (Atenção!)

Sempre que iniciar o ambiente ou baixar atualizações do código, você deve rodar as migrações do Alembic para garantir que as tabelas existam e estejam atualizadas no container:
```Bash

poetry run alembic upgrade head
```

📌 Observações de Desenvolvimento

  Ambiente Virtual: O Poetry cria seu próprio ambiente virtual automaticamente.

  Erros de Tabela: Caso encontre erros de UndefinedTableError, verifique se o comando de migração acima foi executado com sucesso.

  Pydantic Settings: O projeto utiliza pydantic-settings para gestão de variáveis de ambiente.

Licença: Este projeto é para fins educacionais.
