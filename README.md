Lumi | Assistente Financeiro com MCP

Sobre o projeto

A Lumi é uma assistente financeira desenvolvida para responder perguntas em português sobre receitas, despesas, contas e movimentações financeiras.

O projeto foi desenvolvido como parte de um desafio prático da DIO, com foco em integração de ferramentas e Model Context Protocol (MCP).

Funcionalidades

Consulta de receitas e despesas.

Resumo financeiro mensal.

Movimentações por categoria.

Comparação entre períodos.

Diagnóstico financeiro.

Conversação em linguagem natural.

Arquitetura

Interface: Lovable.

Backend: integração com serviços financeiros.

Banco de dados: Supabase/Lovable Cloud.

Autenticação: sessão do usuário e políticas RLS.

Assistente: Lumi.

Integrações estudadas

Plaid Sandbox

Integração planejada para consultar dados bancários fictícios de teste, incluindo contas, saldos e transações.

Pluggy MCP

Servidor MCP utilizado para consultar a documentação oficial da API Pluggy.

Endpoint: https://mcp.pluggy.ai/mcp

Segurança

Credenciais devem permanecer no backend.

Dados financeiros devem respeitar o isolamento por usuário.

Dados de demonstração devem permanecer separados dos dados pessoais.

Segredos não devem ser versionados no GitHub.

Estado atual

A Lumi possui funcionalidades financeiras implementadas e testadas em ambiente de Preview.

A integração com a Plaid Sandbox ainda está pendente de implementação e validação.

Próximas etapas

Configurar as credenciais da Plaid Sandbox.

Implementar a consulta de contas, saldos e transações.

Integrar os dados ao chat Lumi.

Validar as respostas.

Publicar a aplicação e concluir as evidências do desafio.

Referências

https://plaid.com/docs/

https://docs.pluggy.ai/

https://modelcontextprotocol.io/

https://lovable.dev/
