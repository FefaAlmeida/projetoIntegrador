<img src="frontend/public/logo-luminar-removebg-preview.png" alt="Luminar" width="180">

# Luminar Energia Solar

Projeto integrador do curso técnico em Desenvolvimento de Sistemas. O Luminar reúne a solicitação de orçamentos, o acompanhamento de instalações solares e o atendimento ao cliente em uma única aplicação.

| Área | O que oferece |
| --- | --- |
| Site público | Apresentação da empresa, formulário de contato e solicitação de orçamento |
| Área do cliente | Acompanhamento de instalações e monitoramento, pagamentos e chamados |
| Painel administrativo | Gestão de orçamentos, instalações, técnicos, chamados e financeiro |

## Como rodar localmente

Você precisa de Node.js 22 ou 24, npm e um servidor MySQL. Execute os comandos abaixo a partir da raiz do repositório.

1. Instale as dependências do backend e do frontend.

   ```sh
   npm ci --prefix backend
   npm ci --prefix frontend
   ```

2. [Configure o backend e prepare o banco MySQL](backend/README.md#configuração-local).
3. Abra dois terminais e execute um comando em cada um.

   | Serviço | Comando | Endereço |
   | --- | --- | --- |
   | API Express | `npm run dev --prefix backend` | `http://localhost:3002` |
   | Frontend Next.js | `npm run dev --prefix frontend -- --port 3000` | `http://localhost:3000` |

A configuração local usa `localhost` nos dois serviços para permitir a autenticação por cookie.

## Estrutura do repositório

- [`frontend/`](frontend/README.md) contém as páginas e os componentes em Next.js, React e Bootstrap.
- [`backend/`](backend/README.md) contém a API REST em Express, a autenticação e as migrations do MySQL.
