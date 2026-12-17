# EncomendAki — desenvolvimento e publicação

- Trabalhe na branch `codex/homologacao` (ou em uma branch de funcionalidade derivada dela).
- O Railway `homologacao` acompanha `codex/homologacao`, com PostgreSQL e credenciais próprios.
- O Railway `production` acompanha `dev`. Push em `dev` publica para clientes reais.
- Não faça push/merge em `dev`, nem altere variáveis, serviços, domínios ou dados de `production`, para tarefas de desenvolvimento/homologação. Promova alterações somente quando o usuário solicitar sua publicação em produção.
- Em comandos Railway, informe explicitamente `-e homologacao` e o serviço alvo; confirme o ambiente antes de executar operações no banco.
- Use apenas dados fictícios na homologação. Não copie dados ou credenciais de produção; integrações financeiras devem usar Sandbox.
- Execute os testes pertinentes (`npm test` para mudanças de regras, APIs ou persistência) antes de publicar na homologação.
- Consulte `HOMOLOGACAO.md` para os identificadores e o fluxo de promoção.
