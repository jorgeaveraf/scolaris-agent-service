# Conventions

## Checkout review (2026-12-18)

Keep deployment-specific behavior in configuration. Protect source documents and administration through OIDC/access rules. Use isolated local environment files for model and Google credentials.

Portable CES content is limited to the root routing instructions, `.ces/repository.json` and the six knowledge domains. `.ces/private/` is locally excluded by CES. Global model configuration and machine registry remain in the user CES home.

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
