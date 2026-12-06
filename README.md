# Prosa Aí

A **Prosa Aí** é uma consultoria de automação B2B que cria agentes inteligentes de atendimento via WhatsApp. O projeto combina automação de processos, integração com sistemas e inteligência artificial para oferecer conversas ágeis, consistentes e humanizadas.

## Stack e fluxo de dados

```mermaid
flowchart LR
    A[Cliente no WhatsApp] --> B[Evolution API · evo-go]
    B -->|Webhook HTTPS| C[n8n · orquestração e agente IA]
    C <--> D[Google Gemini · geração de respostas]
    C <--> E[PostgreSQL · n8n-db · dados e memória]
    C <--> F[n8n-runner · execução isolada]
    C --> B
    B --> A
    G[Hostinger VPS KVM 2] -. hospeda .-> H[Easypanel]
    H -. gerencia os serviços .-> B
    H -. gerencia os serviços .-> C
    H -. gerencia os serviços .-> D
    H -. gerencia os serviços .-> E
    H -. gerencia os serviços .-> F
```

**Resumo:** a mensagem chega pelo WhatsApp e pela Evolution API, é encaminhada ao n8n por webhook HTTPS e passa por validações e pelo agente de IA. O agente pode consultar o Gemini, a memória/dados no PostgreSQL e ferramentas executadas pelo n8n-runner. A resposta retorna pelo n8n e pela Evolution API ao WhatsApp. Os serviços são hospedados na VPS e gerenciados pelo Easypanel. Consulte [ARQUITETURA.md](./ARQUITETURA.md) para detalhes da infraestrutura, backups e operação.

## Estrutura do repositório

- [ `workflows/` ](./workflows/) — exports versionados dos fluxos do n8n.
- [ `scripts/` ](./scripts/) — futuros utilitários de manutenção, backup e monitoramento.
- [ `prompts/` ](./prompts/) — system prompts versionados dos agentes de IA.
- [ `ARQUITETURA.md`](./ARQUITETURA.md) — visão técnica e runbook da infraestrutura.

## Boas práticas de segurança

- **Nunca faça commit de credenciais, senhas, tokens ou chaves de API**, incluindo credenciais do Google Gemini, Evolution API e PostgreSQL.
- Arquivos `.env`, chaves privadas, dumps de banco e logs locais são ignorados pelo Git. Essa proteção é uma camada de prevenção, não substitui revisão antes do commit.
- Ao exportar fluxos do n8n ou preparar backups, revise e remova dados de credenciais, dados pessoais, payloads e informações operacionais sensíveis antes de versionar.
- Use o gerenciador de credenciais do n8n e variáveis/segredos configurados no ambiente de implantação para fornecer valores sensíveis. Restrinja acesso e faça rotação de qualquer segredo exposto.
