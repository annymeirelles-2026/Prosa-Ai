# Arquitetura de Automação & Agentes IA — Projeto prosa-ai-2026

## 1. Visão Geral da Infraestrutura
- **Provedor:** Hostinger VPS KVM 2 (`srv1872320.hstgr.cloud`)
- **IP Público:** `147.79.86.55` | **SO:** Ubuntu 24.04 LTS
- **Orquestrador:** Easypanel v2.38.0 (Docker Swarm + Traefik Reverse Proxy + SSL Let's Encrypt)
- **Capacidade:** 2 vCPU | 8 GB RAM | 100 GB NVMe

## 2. Topologia de Serviços (Stack)
1. **n8n (`prosa-ai-2026/n8n`):** Motor principal de orquestração e agentes IA (Porta interna `5678`).
2. **n8n-runner (`prosa-ai-2026/n8n-runner`):** Executor isolado de tarefas e códigos JS/Python.
3. **n8n-db (`prosa-ai-2026/n8n-db`):** Banco relacional PostgreSQL (persistência de fluxos, credenciais e memória de chat).
4. **evo-go (`prosa-ai-2026/evo-go`):** Gateway de integração WhatsApp (Evolution API).

## 3. Fluxo de Dados Ponta a Ponta
`WhatsApp Usuário` → `Evolution API (evo-go)` → `Webhook HTTPS (n8n)` → `Filtro If (Anti-Loop / Validação)` → `AI Agent (Google Gemini + Postgres Memory + Tools)` → `Formatador (Edit Fields)` → `Evolution API (Envio Resposta)`

## 4. Política de Backup e Continuidade
- **Snapshot VPS:** Semanal automático na Hostinger (recomenda-se upgrade para diário ao entrar o 1º cliente B2B ativo).
- **Backup Lógico de Fluxos:** Exportação semanal dos arquivos `.json` para repositório Git privado.
- **Retenção de Logs:** Expurgo automático após 7 dias (`168h`) configurado via `EXECUTIONS_DATA_PRUNE=true`.

## 5. Runbook de Incidentes Rápidos
- **Painel Easypanel indisponível:** Acessar Console Web na Hostinger e rodar `docker service update easypanel --force`.
- **Agente parou de responder:** Verificar status verde de `evo-go` e `n8n` no Easypanel → checar logs do fluxo no n8n (*Executions*) → validar cota da API Google Gemini.
