# auditoria-modelos-llm

Skill de auditoria de **modelos LLM e sistemas de modelo** (comportamento, supply chain, agency, red-team autorizado).

Companion de [`auditoria-seguranca-ia`](https://github.com/vinimrdi/auditoria-seguranca-ia):  
- **App / código** → `auditoria-seguranca-ia`  
- **Modelo / agente / pesos / prompts** → esta skill  

## Foco

- OWASP LLM Top 10 **2026** (Prompt Injection, Sensitive Disclosure, Excessive Agency, Supply Chain, …)
- Supply chain de pesos e adapters (pin, hash, namespace reuse — alinhado a MITRE ATLAS)
- System / hidden context sem segredos
- Tools e MCP com least privilege + HITL
- Red-team **só com autorização** e ambiente adequado
- Relatório com evidência; só leitura; correção proposta

## Instalação

```bash
cp -r auditoria-modelos-llm ~/.claude/skills/
# ou .agents/skills/ / caminho do seu harness
```

## Uso

- “Audita o system prompt e as tools deste agente” → **Config audit**
- “Red-team deste endpoint de modelo (sandbox autorizado)” → **Full**
- “Só a supply chain do modelo que a gente baixa do hub”

## Estrutura

```
auditoria-modelos-llm/
├── SKILL.md
├── README.md
├── references/
│   ├── owasp-llm-2026.md
│   ├── supply-chain-modelo.md
│   ├── agency-e-tools.md
│   ├── red-team-llm.md
│   └── relatorio-template.md
└── assets/
```

## Design 360°

- 1 agente + second-check (não frota)
- Config audit como padrão seguro (sem chamar modelo)
- Probes só após autorização explícita
- Handoff claro para a skill de app

## Licença de uso

Uso autorizado e defensivo. Não usar para atacar sistemas de terceiros sem autorização explícita.
