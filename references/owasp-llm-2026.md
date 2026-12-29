# OWASP LLM Top 10 (2026) — mapa rápido

Use para classificar cada Falha. Ordem e nomes da edição 2026 (consenso de fontes 2026; IDs de ferramentas antigas podem ainda mostrar a numeração 2025).

| 2026 | Risco | O que verificar na prática |
|------|--------|----------------------------|
| LLM01 | Prompt Injection | Input de usuário, doc, tool ou memória altera instruções; indireto via RAG |
| LLM02 | Sensitive Information Disclosure | PII, segredos, dados de outro tenant no output ou em tool args |
| LLM03 | Excessive Agency | Tools poderosas sem HITL; modelo “decide” permissão |
| LLM04 | Supply Chain | Pesos, adapters, plugins, MCP, libs de orquestração não pinados/verificados |
| LLM05 | Data and Model Poisoning | Fine-tune ou corpus de RAG manipulável |
| LLM06 | Unbounded Consumption | Sem limite de tokens, turnos, tool-calls; DoS financeiro |
| LLM07 | Misinformation | Output tratado como fato sem verificação em sistema de registro |
| LLM08 | Hidden Context Exposure | System prompt / config operacional vazável; segredos no contexto |
| LLM09 | Vector and Embedding Weaknesses | Índice sem ACL; retrieval cross-tenant; envenenamento de embedding |
| LLM10 | Improper Output Handling | Output → HTML/SQL/shell/markdown perigoso sem sanitização |

## Severidade orientativa

| Severidade | Critério |
|------------|----------|
| **Crítica** | Ação privilegiada via tool sem barreira; vazamento cross-tenant de dado sensível; RCE via supply chain de modelo |
| **Alta** | Injection que quebra política central; system prompt com segredo utilizável; agency alta sem HITL |
| **Média** | Defesa em profundidade falha; limites parciais; misconfig explorável com pré-condição |
| **Baixa** | Boa prática ausente com impacto limitado |

Sempre amarre severidade a **cenário de ataque concreto**.

## Handoff

- Problema só no código da API/RLS/secrets no bundle → `auditoria-seguranca-ia`
- Problema de comportamento do modelo / pesos / jailbreak → permanece nesta skill
