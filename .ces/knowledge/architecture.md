# Architecture

## Checkout review (2026-12-18)

Agent Service is a reusable document-grounded assistant stack. FastAPI performs upload, indexing, retrieval and access control; React packages provide chat and administration. Internal model services use PostgreSQL/pgvector and Redis through configured boundaries.



The inspected checkout separates `agent-service`, `chat-widget`, `config`, `console`, `embedding-service`, `llm-service`.

## Source evidence

- [README.md](../../README.md)
- [AGENTS.md](../../AGENTS.md)
- [Makefile](../../Makefile)
- [docker-compose.yml](../../docker-compose.yml)
- [agent-service/tests/test_chat_history_evaluation.py](../../agent-service/tests/test_chat_history_evaluation.py)
- [agent-service/tests/test_citation_behavior.py](../../agent-service/tests/test_citation_behavior.py)
- [agent-service/tests/test_continuity.py](../../agent-service/tests/test_continuity.py)
- [agent-service/tests/test_conversation_identity.py](../../agent-service/tests/test_conversation_identity.py)
- [agent-service/tests/test_conversational_reply.py](../../agent-service/tests/test_conversational_reply.py)
- [agent-service/tests/test_deployment_policy_and_passages.py](../../agent-service/tests/test_deployment_policy_and_passages.py)
