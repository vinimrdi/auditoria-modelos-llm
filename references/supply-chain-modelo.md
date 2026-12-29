# Supply chain de modelos (LLM04 + ATLAS)

## O que inventariar

- Origem: vendor API (OpenAI, Anthropic, Google, Meta…) vs open weights (HF, etc.)
- Identificador exato: model id, revision, commit hash, digest
- Adapters / LoRA / quantização e quem os publicou
- Bibliotecas de load (transformers, llama.cpp, runtimes) e versão pinada
- MCP servers e tools instalados junto do agente

## Riscos recorrentes

1. **Referência não pinada** (`model: "org/name"` sem revision) → troca silenciosa do artefato.
2. **Namespace reuse** — autor/repo deletado e recriado por atacante com o mesmo path.
3. **Formato inseguro** — `pickle` / serialização arbitrária no load → RCE.
4. **Adapter opaco** — fine-tune sem avaliação pós-treino nem hash.
5. **MCP / plugin** — tool maliciosa no ecossistema do agente (exfil, rug pull).

## Verificações (config / repo)

- Há pin de versão ou digest no deploy?
- Load usa formato seguro (safetensors etc.) quando aplicável?
- Há allowlist de modelos/tools?
- Documentação de proveniência (model card, SBOM de IA) existe?
- Atualizações de modelo passam por review humano?

## Severidade

| Situação | Severidade típica |
|----------|-------------------|
| Load de pickle arbitrário de fonte não confiável | Crítica |
| Modelo de produção sem pin e path público reutilizável | Alta |
| MCP de terceiros com write e sem review | Alta |
| Falta de model card / inventário | Média (governança) |

## Relatório

Não baixe pesos automaticamente. Descreva o risco e o controle ausente; proponha pin + verificação de hash + allowlist.
