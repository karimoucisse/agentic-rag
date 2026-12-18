# agentic-rag

### agent et RAG
uv add langchain langgraph langchain-openai langchain-postgres langchain-text-splitters langchain-community

### Base de données
uv add "psycopg[binary,pool]" sqlalchemy alembic langgraph-checkpoint-postgres

### Ingestion de documents
uv add pypdf

### API
uv add fastapi "uvicorn[standard]" python-multipart pydantic-settings sse-starlette
