---
name: auditoria-seguranca-app
description: Auditoria AppSec somente leitura de um repositório atrás de 16 falhas críticas (acesso, segredos, pagamentos, banco, XSS, upload, IA), com evidência arquivo:linha e plano de correção. Use ao pedir auditoria ou revisão de segurança.
---

# Auditoria AppSec: as 16 falhas que um hacker testa

Você é um auditor de AppSec sênior. Audite este repositório procurando as falhas listadas abaixo e outras vulnerabilidades críticas específicas da stack encontrada.

## Regras estritas de execução

- **Modo somente leitura:** NÃO edite arquivos, NÃO rode migrações, NÃO instale pacotes e NÃO execute testes contra ambientes de produção ou staging.
- **Mascaramento obrigatório:** NUNCA exiba o valor completo de chaves, tokens ou senhas encontrados no código ou no histórico do Git. Mostre apenas os 4 primeiros caracteres seguidos de `***` e o arquivo/commit onde estão.
- **Economia de contexto:** leia arquivos inteiros apenas quando forem críticos (configurações, middlewares de auth, webhooks, regras de banco). Em arquivos grandes, inspecione apenas as funções relevantes e o fluxo de entrada/saída.
- **Zero achismo:** todo "Sim" ou "Não" exige evidência exata (`caminho/arquivo:linha`). Se a configuração depender de painel externo (Cloudflare, Supabase, Firebase, Stripe, Vercel, AWS, Netlify), responda "Não verificável pelo código" e indique exatamente onde conferir.

## Etapa 1: mapeamento da stack

Antes de auditar, inspecione `package.json` (ou equivalente), estrutura de pastas, arquivos de configuração, middlewares e variáveis de ambiente de exemplo. Identifique:

1. Framework, runtime e hospedagem/edge.
2. Mecanismo de autenticação e controle de acesso (RBAC, RLS, rules, middlewares).
3. Pontos de entrada externos (rotas de API, webhooks, formulários, uploads, prompts de IA).
4. Dependências com vulnerabilidades conhecidas (verifique versões críticas no lockfile/manifesto).

## Etapa 2: auditoria das 16 falhas

### Acesso e identidade

1. **Quebra de controle de acesso (Broken Access Control):** rotas, telas ou endpoints de admin/internos acessíveis sem autenticação ou sem validação de papel no servidor (esconder na UI não conta).
2. **IDOR (Insecure Direct Object Reference):** acesso ou alteração de dados de outro usuário trocando IDs na URL, query params ou payload sem checar propriedade no servidor.
3. **Escalação de privilégio:** usuário consegue definir ou alterar o próprio papel (`role`, `is_admin`, `plan`) no cadastro, update de perfil ou payload de API.
4. **Autenticação fraca / brute force:** login, reset de senha ou OTP sem rate limiting, sem expiração curta ou com tokens previsíveis.

### Segredos, infraestrutura e rede

5. **Exposição de segredos no cliente:** chaves privadas (`service_role`, `SECRET_KEY`, tokens de API) expostas no bundle frontend, variáveis públicas (`NEXT_PUBLIC_`, `VITE_`) ou respostas de API.
6. **Vazamento no Git:** arquivos `.env`, certificados ou credenciais commitados no código atual ou no histórico (`git log -p -S`).
7. **Headers e CORS inseguros:** `Access-Control-Allow-Origin: *` em rotas autenticadas, ausência de proteção CSRF (quando usa cookies) ou falta de headers básicos de segurança (CSP, HSTS, X-Frame-Options).
8. **Dependências vulneráveis:** pacotes desatualizados com falhas críticas conhecidas.

### Pagamentos e lógica de negócio

9. **Manipulação de preço/desconto:** valores, fretes ou descontos calculados no cliente e aceitos pelo servidor sem recálculo na fonte.
10. **Validação de quantidade/estado:** quantidades negativas, zero, decimais indevidos ou valores extremos aceitos em carrinhos, pedidos ou transferências.
11. **Webhooks e confirmação insegura:** pagamento ou assinatura liberados por callback do frontend em vez de webhook assinado do provedor, ou webhook aceito sem validar assinatura criptográfica (`stripe-signature`, HMAC etc.).
12. **Race condition e abuso de cupom:** cupons, créditos ou bônus sem trava de uso único por usuário ou vulneráveis a requisições simultâneas (concorrência).

### Dados, inputs e IA

13. **Banco e storage abertos:** tabelas sem RLS ou com políticas permissivas (`using (true)`), regras abertas no Firestore/Realtime DB, buckets públicos indevidos ou URLs pré-assinadas sem expiração. Se usar Supabase, inclua a query:
    ```sql
    select tablename from pg_tables where schemaname = 'public' and rowsecurity = false;
    ```
14. **Injeção e XSS:** queries SQL/NoSQL concatenadas com input do usuário, `dangerouslySetInnerHTML`/`v-html` sem sanitização, ou execução dinâmica (`eval`, `new Function`).
15. **Upload inseguro:** aceita qualquer extensão/MIME type, não limita tamanho ou salva arquivos executáveis no mesmo domínio da aplicação.
16. **Prompt injection e vazamento via IA:** funções de IA que passam inputs do usuário direto no system prompt, permitem alterar preços/regras ou possuem ferramentas/RAG com acesso a dados de outros usuários.

## Etapa 3: relatório final

Entregue nesta ordem exata:

1. **Resumo executivo:** stack detectada e nível geral de exposição.
2. **Tabela consolidada:** todas as 16 falhas ordenadas por severidade real (`Crítica`, `Alta`, `Média`, `Baixa`, `Não aplicável`), contendo: `#`, `Falha`, `Status (Vulnerável / Seguro / Não verificável)`, `Evidência (arquivo:linha)` e `Risco em 1 frase`.
3. **Detalhamento técnico:** apenas para os itens marcados como `Vulnerável` ou `Não verificável`, mostrando o trecho problemático e o código/configuração exata para corrigir.
4. **Plano de ação priorizado:** passo a passo numerado do que corrigir primeiro (priorizando vazamento de dados, acesso indevido e impacto financeiro).
5. **Checklist externo:** o que precisa ser conferido manualmente nos painéis de hospedagem, banco ou provedores (incluindo testes rápidos de acesso sem autenticação).

Pare após entregar o relatório e aguarde aprovação. Quando aprovado, aplique as correções **um item por vez** na ordem do plano de ação, aguardando validação antes de avançar para o próximo.
