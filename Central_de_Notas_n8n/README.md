# Central de Notas — n8n e Puppeteer

Projeto acadêmico de Low-Code da UniFECAF (2026), desenvolvido por Gustavo Soares Sanches Moraes.

## Objetivo
Automatizar o lançamento de notas a partir de uma planilha, aplicar regras acadêmicas e comunicar exceções pelo Google Chat.

## Tecnologias
- n8n (orquestração de workflows)
- JavaScript e Puppeteer (RPA no navegador Chromium)
- HTTP, JSON e webhooks do Google Chat

## Fluxo
1. Acionamento manual e download da planilha.
2. Extração e validação das notas entre 0 e 10; notas inválidas geram avisos individuais.
3. Separação por nota: a partir de 5 ou abaixo de 5.
4. Lançamento de notas no formulário web com Puppeteer.
5. Notificações de erro do robô e mensagem consolidada dos alunos em recuperação.

No teste acadêmico relatado da etapa de lançamento, foram processados 17 aprovados e 6 reprovados.

## Como configurar
Importe `workflow.json` no n8n. Instale o nó comunitário de Puppeteer e configure o Chromium. Substitua os endereços de exemplo da planilha, do formulário e dos webhooks por endpoints de teste autorizados. A planilha deve conter as colunas `Nome do aluno`, `Disciplina` e `Nota`. Use dados fictícios em demonstrações. Configure o webhook de modo seguro e não publique tokens, dados de alunos ou credenciais.

O arquivo publicado é uma versão sanitizada do fluxo acadêmico; exige configuração local antes da execução. Esta versão pública não foi reexecutada após a sanitização.
