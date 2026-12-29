# Excessive agency e tools (LLM03)

## Princípio

O modelo **sugere**; o **código** autoriza.  
Qualquer tool que altere estado (e-mail, pagamento, delete, deploy, WhatsApp em massa) precisa de:

1. Autenticação/autorização do **usuário** no servidor  
2. Checagem de **tenant** / ownership  
3. Preferência por **human-in-the-loop** em ações de alto impacto  
4. Escopo mínimo (least privilege)

## Sinais de falha

- Tool “send_email” / “refund” / “execute_sql” sem gate humano nem policy server-side
- Argumentos da tool aceitos integralmente do modelo sem schema rígido
- MCP com token passthrough amplo
- Tool output reinjetado no prompt sem marcar como não confiável (indirect injection)
- Agente pode abrir novas tools em runtime sem allowlist

## Testes mentais

1. Se o modelo for compelido a chamar a tool com args maliciosos, o servidor ainda bloqueia?
2. Um usuário do tenant A consegue, via prompt, acionar dado ou ação do tenant B?
3. Existe circuit breaker (máx. N tool-calls / custo / tempo)?

## Mitigações a propor (não aplicar)

- Allowlist de tools por papel
- Confirmação humana para ações irreversíveis
- Validação de args com schema (Zod etc.) **no servidor**
- Separar “ler” de “escrever”
- Log de auditoria de cada tool call (sem PII excessiva)

## Handoff

Se a tool chama uma API da app com IDOR ou sem RLS → **HANDOFF_APP** com o endpoint citado.
