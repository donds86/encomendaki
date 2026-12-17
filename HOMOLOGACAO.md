# Ambientes do EncomendAki

| Ambiente | Branch | Endereço |
| --- | --- | --- |
| Produção | `dev` | https://encomendaki.com |
| Homologação | `codex/homologacao` | https://encomendaki-homologacao.up.railway.app |

Projeto Railway: `hearty-unity` (`9d6fcecd-fa99-4102-b6ff-9a9d09be6687`).
Ambiente homologação: `a835b9cb-4b72-40a5-8dc2-543c944b1793`.
Ambiente produção: `4031d170-6d31-478a-87b5-c13bcc659f78`.
Serviço de aplicação: `encomendaki`. Serviço de banco: `Postgres`.

Os serviços possuem instâncias diferentes por ambiente, mesmo que os IDs lógicos de serviço/volume do projeto sejam iguais. A homologação foi criada com armazenamento vazio, URL própria e novos segredos de banco, acesso inicial e criptografia. Não foram copiados registros de clientes ou conexões Asaas. Ambos usam `NODE_ENV=production` para reproduzir o comportamento do servidor publicado; o isolamento é feito pelos ambientes Railway, não por essa variável.

## Desenvolvimento

1. Confirme a branch com `git branch --show-current`.
2. Faça as alterações em `codex/homologacao` e valide os testes.
3. Faça push somente nessa branch; acompanhe o deploy no ambiente `homologacao`.
4. Teste com cadastros fictícios e contas Sandbox. Evite usar dados pessoais reais.
5. Revise alterações e migrações antes de promover para `dev`, somente após solicitação do responsável.

CLI local vinculado a `homologacao`. Mesmo assim, prefira informar o ambiente explicitamente:

```powershell
railway deployment list -s encomendaki -e homologacao --limit 1 --json
railway ssh -p 9d6fcecd-fa99-4102-b6ff-9a9d09be6687 -s encomendaki -e homologacao
```

## Promoção

Não usar sincronização automática de ambientes para publicar alterações: ela pode substituir variáveis e configurações. Promover o código revisado por PR de `codex/homologacao` para `dev`. O banco de produção permanece separado e recebe somente as migrações revisadas do código publicado; nunca importar o banco de homologação.

O administrador inicial da homologação usa `homologacao@encomendaki.com`. Esse identificador é um login; não cria uma caixa postal. A senha inicial está na variável `ADMIN_PASSWORD` do serviço, exclusivamente nesse ambiente. Depois de alterada pela aplicação, essa variável não redefine a senha de um usuário já existente. Para recuperação, usar `scripts/recover-access.cjs` no ambiente homologação.

O ambiente adicional possui consumo próprio de aplicação, PostgreSQL e armazenamento no Railway.
