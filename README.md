# FinClara — Painel de Controle de Custo de Vida e Gestão Financeira Pessoal (PT-BR)

Aplicação web completa para controle financeiro pessoal em português do Brasil (`R$` e `DD/MM/AAAA`), com processamento 100% local no navegador de extratos, faturas e boletos, regra antiduplicidade, visões diária/mensal/anual, gestão de cartões e relatório mensal automatizado.

## Como Publicar Grátis no GitHub Pages

### Opção 1: Pelo navegador (sem instalar Git)
1. Acesse https://github.com/new e crie um repositório (ex.: `financas-pessoais`), deixando como **Public** (o GitHub Pages gratuito funciona em repositórios públicos; seus dados financeiros **nunca** ficam no repositório, apenas no navegador de quem acessa).
2. Na tela do repositório recém-criado, clique em **uploading an existing file**.
3. Abra a pasta `financas-pessoais` no seu computador e **arraste todo o conteúdo** (`index.html`, `favicon.svg`, `manifest.webmanifest`, `.nojekyll`, `css/`, `js/`, `README.md`) para a área de upload do GitHub.
4. Clique em **Commit changes** (na branch `main`).
5. No repositório, vá em **Settings → Pages**.
6. Em **Build and deployment → Source**, selecione **Deploy from a branch**, escolha a branch `main` e a pasta `/ (root)`, e clique em **Save**.
7. Aguarde ~1 minuto e acesse o link gerado em `https://<seu-usuario>.github.io/financas-pessoais/`.

### Opção 2: Via Git (linha de comando)
```bash
cd financas-pessoais
git init
git branch -M main
git add .
git commit -m "Publicar FinClara no GitHub Pages"
git remote add origin https://github.com/<seu-usuario>/financas-pessoais.git
git push -u origin main
```
Depois, ative **Settings → Pages** escolhendo **GitHub Actions** (o workflow `.github/workflows/pages.yml` já está pronto) ou **Deploy from a branch (`main` / `/ (root)`)**.

## Privacidade dos Dados
- Todos os lançamentos, cartões, orçamentos e extratos importados ficam armazenados **exclusivamente no navegador** (**IndexedDB**).
- Nenhum dado pessoal é enviado para o GitHub ou para servidores externos.
- O arquivo `.gitignore` bloqueia automaticamente backups `finclara-backup-*.json` e arquivos `.ofx`, `.csv`, `.pdf` caso você use Git.
- Use **Categorias & Backup → Exportar Backup Completo (JSON)** para guardar cópias de segurança ou transferir seus dados entre computador e celular.

## Uso Local (Opcional)
- **Servidor local Windows:** dê duplo clique em `iniciar-painel.bat` para abrir em `http://localhost:8765/`.
- **Abertura direta:** dê duplo clique em `index.html`.
