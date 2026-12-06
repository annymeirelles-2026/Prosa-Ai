# Fluxos do n8n

Este diretório contém exports JSON dos fluxos de automação do n8n, versionados para revisão, histórico e recuperação. Mantenha os arquivos organizados por processo e evite incluir exports temporários.

## Padrão de nomenclatura

Use nomes em minúsculas, sem acentos e com hífens, neste formato:

```text
NNN-nome-do-processo-vMAJOR.MINOR.json
```

Exemplos: `001-atendimento-whatsapp-v1.0.json` e `002-qualificacao-leads-v1.2.json`. Preserve o identificador do fluxo; incremente a versão maior para mudanças incompatíveis e a menor para ajustes compatíveis. Registre alterações relevantes na descrição do commit ou na documentação do fluxo.

## Exportação semanal

1. Exporte semanalmente os fluxos ativos pelo n8n em formato JSON e salve ou atualize os arquivos correspondentes neste diretório.
2. Compare as alterações, confira se o JSON é válido e revise os diffs antes de commitar.
3. Remova ou anonimize dados de teste, informações pessoais e qualquer dado operacional que não seja necessário para documentar o fluxo.
4. Não versione credenciais, tokens, chaves, valores secretos ou dados de execução. Verifique cuidadosamente os exports antes de enviá-los ao Git.
5. Faça o commit em uma branch e submeta as alterações à revisão conforme o processo do repositório.

O export versionado é uma cópia para controle de mudanças; não substitui backups da VPS nem a política de continuidade descrita em [`../ARQUITETURA.md`](../ARQUITETURA.md).
