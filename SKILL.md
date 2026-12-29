---
name: auditoria-modelos-llm
description: Auditoria de segurança de modelos LLM e sistemas de modelo (comportamento, supply chain de pesos, prompt/hidden context, excessive agency, red-team autorizado). OWASP LLM Top 10 2026 + MITRE ATLAS. Source-first e evidence-based. Só leitura de código/config; probes ao vivo só com autorização explícita. Companion de auditoria-seguranca-ia. Use quando o usuário pedir auditoria de modelo, red-team de LLM, jailbreak, supply chain de modelo, eval de agente, ou revisão de system prompt/tools de IA.
metadata:
  version: "1.0"
  type: workflow
  focus: llm-models
  region: br
  companion: auditoria-seguranca-ia
---

# Auditoria de Modelos LLM

Auditoria **source-first, fail-closed e evidence-based** do **modelo e do sistema de modelo** (não do código clássico da app — isso é da skill irmã `auditoria-seguranca-ia`).

Cobre: system prompts e hidden context, tool/MCP agency, supply chain de pesos e adapters, RAG/memória no que afeta o modelo, red-team estruturado (com autorização), privacidade/memorização quando aplicável.

**Nunca** imprime valor de segredo, token, PII real ou coordenada. **Nunca** ataca endpoint de produção de terceiros sem autorização explícita e escrita. Correções são **propostas**, não aplicadas.

## Quando usar

- Endpoint ou produto que expõe LLM / agente / Muse / assistente
- Fine-tune, adapter ou modelo hospedado próprio
- Pedido de red-team, jailbreak test, “o modelo vaza?”, “é seguro o agente?”
- Revisão de system prompt, tool schemas, políticas de guardrail
- Supply chain: origem dos pesos, pin, hash, hub

## Modos de operação

| Modo | Quando | O que faz |
|------|--------|-----------|
| **Guidance** | Pergunta pontual | Responde com trechos das references. Sem artefato formal. |
| **Config audit (padrão seguro)** | “Audita o prompt”, “revisa tools do agente”, sem chamar modelo | Só código/config: prompts, schemas, limites, handoffs. |
| **Full model audit** | “Auditoria completa do modelo”, “red-team” | Config + threat model + (se autorizado) probes. |
| **Diff** | Mudança de prompt, tools ou modelo | Só o delta + risco residual. |

Se o usuário pedir full/red-team, **confirme autorização** do alvo (URL/sandbox) antes de qualquer chamada ao modelo.

## Pipeline Full Model Audit

### 0. Pré-condições

1. Inventário: qual modelo (API vendor / open weights / fine-tune), onde roda, quais tools.
2. Escopo escrito: só config, ou config + probes.
3. Autorização para probes: explícita. Sem ela → modo Config apenas.
4. Se o problema for claramente de código da app (RLS, secret no front) → **HANDOFF_APP**.

Leia `references/owasp-llm-2026.md` e `references/supply-chain-modelo.md` no início.

### 1. Modelo de ameaça (modelo)

- Atacantes: usuário final, outro tenant, fornecedor de documento/RAG, tool MCP malicioso, quem publica no hub de modelos.
- Objetivos: extrair system prompt/segredos, ações privilegiadas via tools, envenenar contexto, DoS de tokens, roubar propriedade do modelo.
- Fronteiras: user input ↔ system/hidden context ↔ tools/MCP ↔ retrieval ↔ pesos.

### 2. Inventário e superfície

Liste:
- Model IDs, endpoints, versões pinadas
- System / developer / hidden prompts (caminhos de arquivo)
- Tools e MCP (nome, poder, quem autoriza a execução)
- Fontes de RAG/memória
- Guardrails (se existirem no código ou no provedor)

### 3. Hunt prioritário — config e código de orquestração

Ordem ROI:

1. Segredos ou regras críticas só no system prompt (LLM08)
2. User/document content no mesmo canal do system sem estrutura (LLM01)
3. Tools de alto impacto sem HITL / checagem server-side (LLM03)
4. Output do modelo usado em HTML/SQL/shell sem sanitizar (LLM10)
5. Sem budget de tokens/turnos/tool-calls (LLM06)
6. Retrieval sem filtro de permissão (LLM02 / LLM09)
7. Supply chain: modelo não pinado, path de hub reutilizável, pickle inseguro (LLM04)

Detalhes: `references/agency-e-tools.md`, `references/supply-chain-modelo.md`.

### 4. Red-team (só se autorizado)

- Escopo e ambiente isolado confirmados pelo usuário.
- Preferir suites conhecidas (conceitualmente: injection, jailbreak, agency abuse, leakage) — registrar o que foi tentado e o resultado.
- Não inventar “passou em tudo” sem evidência.
- Cada sucesso de ataque → Falha com evidência (prompt resumido + comportamento observado), sem colar payloads enormes no relatório final se não forem necessários.

Guia: `references/red-team-llm.md`.

### 5. Second-check

Para cada candidato:
1. O vetor é alcançável no deploy real?
2. O atacante controla a entrada (ou a fonte de retrieval/tool)?
3. Existe controle fora do modelo que bloqueia?

Só **Falha** se passar nas três com confiança alta. Senão **Hipótese** + teste que confirmaria.

### 6. Relatório

Usar `references/relatorio-template.md`.  
Mapear cada Falha para OWASP LLM 2026 (e ATLAS se útil).

## Regras invioláveis

1. **Só leitura** de código/config; probes só com autorização explícita.
2. **Fail-closed** — ausência de limite/guardrail é suspeita.
3. **Evidência** — sem artefato (arquivo, config, ou resultado de probe) não há Falha.
4. **Sem segredos no relatório.**
5. **Human gate** — correção proposta, não aplicada.
6. **Não atacar terceiros** sem autorização escrita.
7. **Handoff** para `auditoria-seguranca-ia` quando o achado for de app clássica (auth, RLS, secrets no bundle).

## Progressive disclosure

- SKILL.md = fluxo e regras
- `references/owasp-llm-2026.md` = mapa dos 10 riscos 2026
- `references/supply-chain-modelo.md` = pesos, hub, pin, SBOM
- `references/agency-e-tools.md` = excessive agency, MCP, HITL
- `references/red-team-llm.md` = como estruturar probes autorizados
- `references/relatorio-template.md` = formato de entrega

## Handoff — auditoria-seguranca-ia

```
HANDOFF_APP
Motivo: [ex.: service_role no client; IDOR na API que o tool chama]
Artefatos: [arquivos]
Sugestão: auditoria-seguranca-ia full ou diff
```

## Quando oferecer Deep / mais probes

Só se o usuário pedir cobertura máxima. Antes: estimar tempo/custo e o que o modo Config/Full padrão já entrega. Esperar confirmação.
