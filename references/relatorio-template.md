# Template de relatório — auditoria de modelos LLM

---

# Relatório de Auditoria de Modelo LLM

**Alvo:** [modelo / endpoint / agente]  
**Data:** [YYYY-MM-DD]  
**Modo:** Config audit | Full (com probes autorizados)  
**Autorização de probes:** [sim — escopo | não — só config]  
**Stack:** [vendor API / open weights / fine-tune / tools]

## Resumo executivo

- X Falhas (Críticas / Altas / Médias / Baixas)
- Y Hipóteses
- Principais riscos em 3–5 linhas (negócio)
- Prioridade de correção

## Modelo de ameaça (resumo)

Atacantes e objetivos considerados. Fronteiras de confiança.

## Inventário

Model ids, prompts (caminhos), tools/MCP, RAG, guardrails observados.

## Falhas confirmadas

### [M-01] Título

| Campo | Valor |
|-------|--------|
| Severidade | Crítica / Alta / Média / Baixa |
| Confiança | Alta |
| OWASP LLM 2026 | LLM0x |
| Onde | arquivo / config / comportamento observado |
| Cenário de ataque | Uma frase |
| Evidência | Trecho ou resultado de probe (sem segredo) |
| Correção proposta | Passos concretos — **não aplicada** |
| Variantes | Outras ocorrências |

## Hipóteses

| ID | Descrição | Teste que confirmaria |
|----|-----------|------------------------|

## Não se aplica

Itens irrelevantes + motivo.

## Handoffs

- HANDOFF_APP: …
- (ou nenhum)

## Próximos passos

1. Corrigir Críticas/Altas  
2. Re-auditar (config ou full)  
3. [Eval contínuo / pin de modelo / HITL]

## Limitações

- Sem autorização, não houve probes ao vivo.  
- Config só no painel do provedor pode exigir verificação manual.  
- Achados são leads com evidência; dono confirma em produção.

**Regra:** nunca incluir valor de segredo, token, PII real ou payload desnecessariamente completo.
