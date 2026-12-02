# Brasa Hub — Site Institucional & Política de Privacidade

Página estática hospedada no GitHub Pages para apresentação do **Brasa Hub** (ecossistema **Totem de Autoatendimento + Maquininha Stone + Gestor de Pedidos & PDV**) e documentação legal exigida pela tela de consentimento OAuth do Google Drive.

## URLs Oficiais (`brasavivaoficial.com.br`)

- **Página inicial:** https://brasavivaoficial.com.br/
- **Política de Privacidade:** https://brasavivaoficial.com.br/privacidade.html
- **Termos de Uso:** https://brasavivaoficial.com.br/termos.html

## Deploy Automático

O deploy para o domínio customizado `brasavivaoficial.com.br` é automático via GitHub Actions (`.github/workflows/deploy-pages.yml`) a cada `push` na branch `main` (ou execução manual via `workflow_dispatch`).

O workflow valida a presença do arquivo `CNAME` com `brasavivaoficial.com.br` antes de publicar o artefato no ambiente `github-pages`, enquanto `CNAME` e `.nojekyll` na raiz mantêm compatibilidade tanto com GitHub Actions Pages quanto com o modo legado por branch.
