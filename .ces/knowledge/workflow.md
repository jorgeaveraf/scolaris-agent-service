# Workflow

## Checkout review (2026-12-18)

Follow README local setup and component manifests. Start the Compose worker profile for ingestion validation, then check GET /ready and a real authorized document round trip. Frontend builds are component-local.

Focused regression entry points include `agent-service/tests/test_chat_history_evaluation.py`, `agent-service/tests/test_citation_behavior.py`, `agent-service/tests/test_continuity.py`, `agent-service/tests/test_conversation_identity.py`, `agent-service/tests/test_conversational_reply.py`, `agent-service/tests/test_deployment_policy_and_passages.py`.

For CES maintenance, inspect `ces activation . --json`, read the relevant domain, update verified durable facts, run `git diff --check` and confirm scoped Git publication. Machine activation is registered independently for each checkout.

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
