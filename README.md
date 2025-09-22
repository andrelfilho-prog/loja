
# Loja Crochê (exemplo)

Projeto pronto para deploy na Vercel (Vite + React + função serverless para calcular frete dos Correios).

## Como subir (resumo)
1. Crie repositório no GitHub e envie estes arquivos.
2. Conecte o repositório no Vercel (New Project → escolher repo).
3. Na Vercel, crie variável de ambiente `CEP_ORIGEM` com o CEP da sua loja (ex: 40010000). Se não criar, o CEP padrão é `40010000`.
4. Clique em Deploy — o site roda automaticamente.

## Testando localmente
- Requisitos: Node.js (>=16).
- Instalar dependências: `npm install`
- Rodar em dev: `npm run dev`
- Atenção: a função serverless (`/api/frete`) não será executada pelo Vite localmente por padrão. Para desenvolvimento local completo, use um proxy ou rode a função com um pequeno servidor (ou use o Vercel CLI `vercel dev`).

## O que está pronto
- Frontend: `src/App.jsx` com seleção de produtos e campo CEP.
- API: `api/frete.js` que chama o serviço dos Correios e retorna resultados para PAC e SEDEX com nomes legíveis.

## Trocar produtos / CEP de origem
- Produtos: editar `src/App.jsx` (array `produtosExemplo`).
- CEP de origem: ajustar `CEP_ORIGEM` via variável de ambiente no Vercel ou diretamente em `api/frete.js` (não recomendado em produção).
