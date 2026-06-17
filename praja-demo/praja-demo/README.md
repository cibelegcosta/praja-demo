# Prajá Conecta — site + demonstração

Site institucional estático. Entrada: `index.html`.

## Arquivos
- index.html          → SITE da Prajá Conecta (página principal, pública)
- dia5.html           → protótipo Pacote Dia 5 (linkado na seção Demonstração)
- interfaces.html     → protótipo Interfaces sob medida (linkado na seção Demonstração)
- vercel.json         → URLs limpas

O site (index.html) linka os dois protótipos na seção "Demonstração".

## Deploy na Vercel — 3 caminhos

### A) Mais rápido (drag-and-drop)
1. vercel.com/new
2. Arraste a pasta inteira
3. Deploy → URL pronta

### B) Via GitHub (melhor para atualizar)
1. Suba esta pasta para um repositório (ex.: praja-conecta-site)
2. Vercel → New Project → importe o repositório → Framework "Other" → Deploy

### C) CLI
    npm i -g vercel
    cd praja-demo
    vercel

## Domínio
Vercel → Project → Settings → Domains → adicionar `prajaconecta.com.br`
(e `www`) e seguir o apontamento DNS.

