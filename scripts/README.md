# Scripts de operação

Este diretório é destinado a futuros utilitários para apoiar a operação da VPS Hostinger e dos serviços gerenciados pelo Easypanel, como n8n, n8n-runner, PostgreSQL (`n8n-db`) e Evolution API (`evo-go`).

Possíveis usos:

- manutenção e verificações de saúde dos serviços;
- automação e validação de backups e restaurações;
- monitoramento de disponibilidade, recursos e espaço em disco;
- tarefas operacionais documentadas e reproduzíveis.

Antes de adicionar um script, documente objetivo, pré-requisitos, parâmetros, permissões necessárias, impacto e procedimento de reversão. Prefira execução segura e idempotente; evite comandos destrutivos sem confirmação explícita.

**Segurança:** não inclua credenciais, tokens, chaves privadas, endereços ou dados sensíveis embutidos nos scripts. Leia segredos de mecanismos seguros do ambiente, valide entradas e não registre valores confidenciais nos logs. Revise e teste as alterações antes de executá-las na VPS.
