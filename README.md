# Jornal Paroquial — projeto inicial

Projeto com dois ambientes:
- `public/`: jornal público, sem login.
- `admin/`: painel com autenticação, publicações, fotos, links, configurações e criação de administradores.

## 1. Configurar o Supabase
1. Crie um projeto em https://supabase.com.
2. Abra `public/config.js` e substitua `COLE_A_URL_DO_SUPABASE` e `COLE_A_CHAVE_ANON_PUBLICA` pelos dados de Project Settings → API.
3. No SQL Editor, execute todo o arquivo `supabase/schema.sql`.
4. Em Authentication → Users, crie o primeiro usuário administrador.
5. Copie o UUID do primeiro usuário e execute no SQL Editor:
   `insert into public.admins(user_id,email) values ('UUID_DO_USUARIO','email@exemplo.com');`
6. Publique a Edge Function `create-admin` (pasta `supabase/functions/create-admin`) e configure os secrets padrão do projeto. Supabase CLI:
   `supabase functions deploy create-admin`
7. Hospede a pasta `public` e a pasta `admin` no mesmo domínio, preservando a estrutura. A página pública fica em `/public/` e o painel em `/admin/`.

## 2. Teste local
Para testar, use um servidor local (não abra os arquivos diretamente com `file://`):
`python -m http.server 8000`
Abra `http://localhost:8000/public/` e `http://localhost:8000/admin/`.

## 3. O que já está implementado
- Site público responsivo, inspirado na referência visual enviada.
- Cabeçalho, imagem principal, atalhos, avisos, horários, pastorais, eventos e contatos.
- Filtros de categoria.
- Painel de login.
- Criar, editar, publicar/despublicar e excluir comunicados.
- Upload de fotografias.
- Configuração de WhatsApp e redes sociais pelo painel.
- Criação de novos administradores por Edge Function protegida.
- Banco de dados com políticas RLS.

## 4. Personalizações pendentes
Os perfis reais do Instagram, Facebook, WhatsApp, horários das missas e fotos oficiais precisam ser inseridos no painel. A imagem principal atual é uma fotografia ilustrativa de banco de imagens; substitua por uma fotografia autorizada da igreja ou da comunidade para a versão final.

## Segurança
- Nunca coloque `SUPABASE_SERVICE_ROLE_KEY` no `public/config.js` ou em qualquer arquivo servido ao navegador.
- Não habilite cadastro público de usuários no Supabase.
- O primeiro administrador deve ser criado manualmente no Supabase; depois, administradores existentes podem criar novos acessos pelo painel.
