# Projeto #39: Construtor de Portfólio e Currículo Acadêmico

- **Modalidade:** Projeto de Exame / Recuperação (Valendo 100 pontos · Prazo: 10/12/2026 23:59)
- **Estudante:** Lucas Carneiro Schuindt
- **Turma:** 2B
- **Chave Única:** `E26-2B-E79C-960E-3AF1-2CE1`
- **URL_CLOUDFLARE:** `https://e26-2b-e79c-960e-3af1-2ce1.pages.dev` *(Atualize com a URL pública real do seu deploy na Cloudflare antes de abrir o Pull Request)*

---

## Especificação do Projeto

Desenvolva uma aplicação na qual o estudante preenche seus dados profissionais, formação, projetos desenvolvidos, habilidades técnicas e links de repositórios em formulários estruturados. O login via OAuth2 do Discord garante que o aluno possa editar e manter suas informações atualizadas no banco Cloudflare D1 ao longo do curso.

O diferencial do projeto no frontend é um motor de visualização em tempo real com seletor de temas CSS (ex: layout Clássico, Moderno em duas colunas, ou Minimalista). Além de gerar uma rota pública compartilhável (seu-app.pages.dev/?user=id) que renderiza o currículo lendo os dados da API, o sistema deve configurar regras CSS @media print para exportação direta em PDF nativo pelo navegador.

---

## Como Publicar esta Subpasta no Cloudflare Pages + D1 + Discord OAuth2

1. No painel da Cloudflare (**Workers & Pages** → **Create** → **Pages** → **Connect to Git**), selecione o seu fork do repositório `Avalia2026-2`.
2. Configure os parâmetros de build apontando para esta subpasta:
   - **Root directory (Diretório raiz):** `E26-2B-E79C-960E-3AF1-2CE1`
   - **Build command:** *(deixe em branco — HTML/CSS/JS puro)*
   - **Build output directory:** `public`
3. Crie o banco de dados D1 e aplique a migração inicial (no terminal do laboratório usando Scoop):
   ```powershell
   cd E26-2B-E79C-960E-3AF1-2CE1
   npx.cmd wrangler d1 create db-e26-2b-e79c-960e-3af1-2ce1
   # Copie o database_id gerado para o arquivo wrangler.jsonc e execute:
   npx.cmd wrangler d1 migrations apply DB --remote
   ```
4. **Vincule o Banco D1 ao seu Cloudflare Pages (Obrigatório para ativar env.DB):**
   - No painel da Cloudflare: acesse seu projeto Pages → **Settings** → **Functions** → **D1 database bindings**.
   - Clique em **Add binding**:
     - **Variable name:** `DB`
     - **D1 database:** selecione o banco que você criou (`db-e26-2b-e79c-960e-3af1-2ce1`).
5. **Configuração do Discord OAuth2 (Obrigatório para autenticação real):**
   - Acesse o **Discord Developer Portal** (https://discord.com/developers/applications) e crie uma nova Application.
   - Na aba **OAuth2**:
     - Copie o **Client ID** e gere o **Client Secret**.
     - Em **Redirects**, adicione a URL exata do deploy:
       `https://e26-2b-e79c-960e-3af1-2ce1.pages.dev/api/auth/discord/callback`
   - No painel do seu projeto no Cloudflare Pages:
     - Acesse **Settings** → **Environment variables**.
     - Adicione as variáveis de ambiente:
       - `DISCORD_CLIENT_ID`
       - `DISCORD_CLIENT_SECRET`
6. Atualize o campo **URL_CLOUDFLARE** no topo deste `README.md` com o endereço público gerado pela Cloudflare.
7. Na raiz do repositório, execute `node validar-local.mjs E26-2B-E79C-960E-3AF1-2CE1` para validar todos os critérios antes de fazer o commit e abrir o Pull Request.
