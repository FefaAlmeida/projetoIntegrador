# Interface do Luminar

Frontend em Next.js, React e Bootstrap. O App Router organiza as páginas públicas, a área do cliente e o painel administrativo nos grupos de rotas de [`src/app/`](src/app/).

Na pasta `frontend`, instale as dependências e inicie o servidor de desenvolvimento.

```sh
npm ci
npm run dev -- --port 3000
```

Acesse `http://localhost:3000`. As chamadas à API usam `http://localhost:3002/api` em [`src/api.js`](src/api.js). Inicie também o [backend](../backend/README.md#configuração-local) para acessar os recursos que dependem do servidor.

Para gerar a versão de produção, execute `npm run build`.
