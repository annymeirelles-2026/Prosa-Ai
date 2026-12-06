# Prompts dos agentes

Este diretório é destinado ao versionamento dos system prompts usados pelos agentes de IA, como atendimento via WhatsApp e qualificação de leads. O histórico permite revisar mudanças de comportamento e relacioná-las às versões dos fluxos do n8n.

## Organização sugerida

Use arquivos Markdown com nomes descritivos em minúsculas e hífens, por exemplo:

- `atendimento-whatsapp.md`
- `qualificacao-de-leads.md`

Em cada arquivo, registre propósito, escopo, instruções do agente, tom de voz, limites, critérios de transferência para atendimento humano e data/versão da revisão. Separe instruções estáveis de configurações específicas de cada implantação.

Não inclua chaves, tokens, credenciais, dados pessoais reais ou conteúdo confidencial de clientes nos prompts. Use exemplos fictícios ou anonimizados e revise as alterações para evitar instruções conflitantes, exposição de dados ou promessas que o agente não possa cumprir.
