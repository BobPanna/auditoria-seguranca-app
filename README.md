# Auditoria AppSec: as 16 falhas que um hacker testa no seu app

Skill para o Claude que audita o código do seu app atrás das 16 falhas de segurança mais testadas por atacantes: controle de acesso quebrado, IDOR, escalação de privilégio, segredos expostos, vazamento no Git, CORS e headers, dependências vulneráveis, preço manipulado, webhook sem assinatura, race condition em cupom, banco sem RLS, injeção e XSS, upload inseguro, prompt injection e mais.

A skill trabalha em **modo somente leitura**: não altera arquivos, não roda migrações, não instala pacotes e não testa nada em produção ou staging. Chaves e senhas encontradas aparecem mascaradas (só os 4 primeiros caracteres). No fim, entrega:

- resumo executivo com a stack detectada;
- tabela das 16 falhas por severidade, com status e evidência `arquivo:linha`;
- detalhamento técnico com a correção exata;
- plano de ação priorizado;
- checklist do que conferir nos painéis externos (Supabase, Firebase, Stripe, Vercel, Cloudflare, AWS).

Depois espera a sua aprovação e corrige um item por vez.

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
