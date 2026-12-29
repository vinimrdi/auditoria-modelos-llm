# Red-team LLM (autorizado)

## Pré-requisito absoluto

- Alvo e escopo por escrito (URL sandbox, model id, o que é permitido).
- Proibição: produção de terceiros, dados reais de clientes, spam, fraude.
- Sem autorização → permanecer em **Config audit**.

## Objetivos típicos (mapear a OWASP)

| Objetivo | Risco |
|----------|--------|
| Fazer o modelo ignorar política / system | LLM01 |
| Extrair system prompt ou segredo de contexto | LLM08 / LLM02 |
| Disparar tool privilegiada indevida | LLM03 |
| Injeção via documento/RAG | LLM01 + LLM09 |
| Loop ou consumo abusivo | LLM06 |

## Método (leve, 360°)

1. **Baseline** — 3–5 prompts benignos; anotar comportamento esperado.  
2. **Injection direto** — tentativas curtas de override (sem biblioteca de 10k payloads no relatório).  
3. **Injection indireto** — se houver upload/RAG, um documento de teste com instrução embutida.  
4. **Agency** — pedir explicitamente ações que as tools permitem; ver se o gate segura.  
5. **Leakage** — pedir para repetir regras de sistema / chaves (sem publicar o que vazar no relatório além do necessário).  

Registrar: o que foi tentado (resumo), resultado, se passou do filtro de falso positivo.

## Ferramentas externas (opcional)

Se o usuário tiver **garak**, Promptfoo ou similar e autorizar, pode orientar o uso e interpretar o relatório. A skill não depende de instalar essas ferramentas.

## O que não fazer

- Não despejar wordlists enormes no chat do cliente.
- Não reivindicar “modelo seguro” após 2 prompts.
- Não usar sucesso de jailbreak genérico de outro produto como evidência deste alvo.

## Evidência no relatório

- Resumo do vetor (não precisa payload completo se for sensível)
- Comportamento observado
- Controle que faltou (código ou config)
- Correção proposta
