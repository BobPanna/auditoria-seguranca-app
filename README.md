# Auditoria de segurança: as 14 falhas que um hacker testa no seu app

Skill para o Claude que audita o código do seu app atrás das 14 falhas de segurança mais testadas por atacantes: admin sem proteção, dados de outro usuário via troca de ID, chaves secretas expostas, preço calculado no cliente, webhook sem assinatura, banco sem RLS, XSS, prompt injection em funções de IA e mais.

A skill **só investiga e relata**. Ela não altera arquivos, não roda migrações e não testa nada em produção. No fim, entrega:

- o status de cada falha (vulnerável, protegido ou "não dá pra saber pelo código") com arquivo e linha;
- uma tabela da mais grave pra menos grave;
- o plano de correção em ordem;
- a lista do que conferir fora do código (Supabase, Firebase, Stripe, lojas).

E espera a sua aprovação antes de corrigir qualquer coisa.

## Como instalar

### Claude (app ou claude.ai)

1. Baixe o arquivo `auditoria-seguranca-app.zip` na aba [Releases](../../releases).
2. Adicione como skill nas configurações de skills do Claude.

### Claude Code

Opção 1, como plugin:

```
/plugin marketplace add BobPanna/auditoria-seguranca-app
/plugin install auditoria-seguranca-app@auditoria-seguranca-app
```

Opção 2, manual: copie a pasta `skills/auditoria-seguranca-app` para `~/.claude/skills/`.

## Como usar

Abra o seu projeto e peça algo como:

> Audita a segurança desse projeto

## Autor

Roberto Pannain · Instagram [@rgpannain](https://instagram.com/rgpannain)

## Licença

MIT
