# API do Luminar

API REST em Express com MySQL e autenticação JWT por cookie. A aplicação agrupa os endpoints por domínio sob `/api`. A rota `GET /` apresenta informações da API.

## Configuração local

Na pasta `backend`, copie o modelo de configuração para `.env`.

```powershell
Copy-Item env.example .env
```

Em Bash, use `cp env.example .env`. Edite o arquivo com a conexão do MySQL e gere um segredo exclusivo para preencher `JWT_SECRET`.

```sh
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

| Variáveis | Configuração local |
| --- | --- |
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` | Conexão da conta MySQL com acesso ao banco da aplicação |
| `DB_NAME` | `luminar_api`, nome usado pelas migrations |
| `PORT` | `3002`, porta usada pelo frontend |
| `FRONTEND_ORIGIN` | `http://localhost:3000` |
| `JWT_SECRET`, `JWT_EXPIRES_IN` | Segredo gerado localmente e duração do token |
| `RESEND_API_KEY` | Chave do Resend usada na inicialização da API e no envio de e-mails |

### Banco de dados

Em um banco novo, execute os arquivos de [`migrations/`](migrations/) com uma conta MySQL que tenha permissão para criar o banco e as tabelas. Use a ordem dos nomes dos arquivos, com uma exceção. Execute `20260519_012_create_table_placas_solares.sql` imediatamente antes de `20260519_008_create_table_monitoramentos.sql` e pule a migration `012` quando chegar à sua posição original. A tabela de monitoramentos depende da tabela de placas solares.

O esquema inicial vem sem contas de demonstração. O cadastro público cria contas de cliente.

### Iniciar a API

Na pasta `backend`, execute `npm ci` e `npm run dev`. Com o ambiente local configurado, consulte `http://localhost:3002/`.

Consulte o [README principal](../README.md) para iniciar o frontend.
