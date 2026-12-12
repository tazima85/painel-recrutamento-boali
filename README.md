# Painel Lívia (Boali)

Painel estático (GitHub Pages) para visualizar os candidatos contatados pela Lívia — o agente de
triagem de WhatsApp da vaga de atendente da Boali. Chama a Edge Function `painel` do projeto
Supabase "LP Pedidos Boali".

## Como funciona

- Página única (`index.html`), sem build, hospedada no GitHub Pages.
- Login via Supabase Auth (email/senha) — a "publishable key" embutida no código não é segredo
  (é a chave pensada para rodar em front-ends públicos); quem controla o acesso de verdade é o
  login, validado pela própria Edge Function a cada chamada (restrita a um e-mail específico).
- Depois de autenticado, busca os candidatos via `GET /functions/v1/painel` com o token de acesso
  no header `Authorization`.

## Dar acesso a mais pessoas

1. Convide o novo usuário em **Authentication → Users → Add user → Send invitation** no projeto
   Supabase "LP Pedidos Boali" (ele recebe um e-mail e define a própria senha).
2. Adicione o e-mail à lista `EMAILS_PERMITIDOS` no início de
   `supabase/functions/painel/index.ts` (no repositório principal do projeto) e reimplante a
   function.

## Resetar a senha

Pelo próprio Supabase: **Authentication → Users**, selecione o usuário e envie um link de
redefinição de senha.
