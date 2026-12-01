# Acesso administrativo do proprietário

## Estado neste repositório

O acesso administrativo **ainda não foi provisionado nem verificado**. O proprietário indicou `saldanhajonatan712@gmail.com` como e-mail administrativo pretendido, mas o código/ambiente ainda não contém:

- URL de um app Zite publicado;
- conta de autenticação ou registro desse e-mail em **License Admins**;
- conta de autenticação, senha inicial ou link de convite;
- configuração de e-mail para envio de convites ou recuperação.

Não há credenciais a entregar neste repositório. Não publique senhas, links de convite, tokens ou chaves privadas em arquivos, issues, logs, commits, releases ou artefatos do GitHub.

## Dados que o proprietário deve registrar após configurar

Preencha esta seção somente após confirmar os valores no console Zite e testar o acesso:

- **Painel:** `https://<URL-publicada-do-app>/admin`
- **E-mail administrativo pretendido:** `saldanhajonatan712@gmail.com` (ainda não cadastrado; confirme que este é o endereço final antes de provisionar)
- **E-mail administrativo cadastrado:** `<preencher após cadastrar exatamente o mesmo e-mail na autenticação e em License Admins>`
- **Configuração da senha:** `<fluxo de convite/configuração inicial confirmado no provedor de autenticação>`
- **Recuperação:** `<fluxo e endereço de recuperação confirmados no provedor de autenticação>`
- **Data e resultado do teste de acesso e geração de licença:** `<registrar após o teste>`

Esses campos não são credenciais. Não substitua por valores presumidos.

## Provisionamento seguro

1. Publique o app **Mix Aura Tune** no Zite e copie a URL HTTPS exibida pelo Zite. O app ainda não está publicado. O ID de app usado pelo plugin não confirma, por si só, a URL pública do painel.
2. No provedor de autenticação do app, convide/crie a conta para `saldanhajonatan712@gmail.com` (ou outro endereço que o proprietário confirme antes da publicação). Use o fluxo oficial de senha inicial do provedor, com uma senha aleatória, forte e exclusiva, e exija troca no primeiro acesso quando o provedor oferecer essa opção.
3. Na tabela Zite **License Admins**, crie um registro com o campo `email` definido para o mesmo endereço da conta autenticada, por exemplo `saldanhajonatan712@gmail.com`. O backend faz trim e comparação sem diferenciar maiúsculas/minúsculas; é o campo `email` do registro, não um papel arbitrário, que concede acesso.
4. Se a integração de e-mail estiver configurada, envie o convite ou link de configuração pelo provedor. Se não estiver, gere o convite/link de uso único no console de autenticação e entregue-o ao proprietário por um canal privado aprovado. Não envie uma senha em texto puro por GitHub ou por este repositório.
5. Confirme no console do provedor que a recuperação de senha está habilitada e use apenas o fluxo oficial de recuperação. Se o provedor não suportar senha temporária com troca obrigatória e recuperação segura, não coloque o painel em produção até configurar um provedor que suporte esses controles; não implemente armazenamento de senha próprio como atalho.
6. Abra `https://<URL-publicada-do-app>/admin`, entre com a conta do proprietário e confirme que o painel carrega sem erro de acesso negado.
7. Crie uma licença de teste para um e-mail controlado pelo proprietário, confirme que ela aparece na lista e revogue-a em seguida. Só considere a administração validada após esse teste.
8. Registre os dados não secretos acima nesta página e no README do repositório, e mantenha qualquer material de convite temporário fora do GitHub.

Não existe uma conta administrativa inicial automática no código-fonte. A primeira autorização é concedida explicitamente ao incluir o e-mail do proprietário em **License Admins**; não remova essa proteção nem crie uma rota pública de bootstrap.

## Como gerar chaves de compradores

Depois de validar o acesso, entre em `/admin`, use **Gerar licença**, informe o e-mail do comprador e o limite de dispositivos e clique em **Gerar**. A chave completa só aparece nessa operação; copie-a e envie-a ao comprador por um canal privado. O servidor guarda apenas o hash. Para uma licença existente, **Nova chave** invalida a chave anterior e revela a nova somente uma vez.

O envio automático de chaves de compradores por e-mail não está implementado/configurado no projeto recebido.
