# Known errors

## Checkout review (2026-12-18)

A running API alone does not establish worker/index readiness. Google OAuth origin and callback configuration must match the intended deployment. Model credentials belong in local or managed runtime configuration.

Use the cited tests and current source contract to reproduce a reported failure. Record the observed symptom, exact boundary, confirmed cause, correction and target verification when a new incident is established.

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
