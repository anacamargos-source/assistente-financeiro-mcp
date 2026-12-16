# Lumi | Assistente Financeiro com MCP

## Sobre o projeto

A Lumi é uma assistente financeira desenvolvida para responder, em português, perguntas sobre receitas, despesas e movimentações financeiras registradas pelo usuário.

O projeto foi desenvolvido como parte de um desafio prático da DIO, com foco em integração de ferramentas e Model Context Protocol (MCP).

## Funcionalidades implementadas

- Consulta de receitas e despesas registradas.
- Resumo financeiro mensal.
- Movimentações por categoria.
- Comparação entre períodos, quando há dados disponíveis.
- Diagnóstico financeiro com pontos positivos, pontos de atenção e oportunidades.
- Conversação em linguagem natural.

## Arquitetura atual

- Interface: Lovable.
- Backend e banco de dados: Supabase / Lovable Cloud.
- Autenticação: sessão do usuário e políticas de segurança por linha (RLS).
- Assistente: Lumi.

Os lançamentos apresentados atualmente são registros manuais em reais (BRL). O resultado líquido dos lançamentos não representa saldo bancário.

## Integrações e estudo de MCP

### Plaid Sandbox

A integração com a Plaid Sandbox está planejada, mas ainda não foi implementada nem validada nesta versão.

### Pluggy MCP

O servidor MCP da Pluggy foi utilizado no ambiente de desenvolvimento para consultar a documentação oficial da API.

Endpoint: https://mcp.pluggy.ai/mcp

A consulta à documentação via MCP não significa que contas bancárias estejam conectadas à Lumi.

## Evidências do projeto

### Tela principal

![Tela principal da Lumi](PaginaInicial.jpeg)

### Conversas e diagnóstico financeiro

![Evidência de conversa 1](Conv1.jpeg)

![Evidência de conversa 2](Conv2.jpeg)

## Segurança e transparência

- Credenciais e segredos não devem ser incluídos no repositório.
- Dados financeiros devem respeitar o isolamento por usuário.
- Dados de demonstração devem permanecer separados dos dados pessoais.
- A versão atual não possui conexão com bancos, Plaid ou Pluggy.
- O diagnóstico considera apenas os lançamentos registrados e não comprova saldo bancário ou dinheiro disponível.

## Estado atual e próximas etapas

A Lumi possui funcionalidades financeiras implementadas e testadas em ambiente de Preview.

Para concluir o desafio, ainda é necessário implementar e validar a integração com a Plaid Sandbox, testar a consulta de contas, saldos e transações e publicar a aplicação.

## Referências

- https://plaid.com/docs/
- https://docs.pluggy.ai/
- https://modelcontextprotocol.io/
- https://lovable.dev/
