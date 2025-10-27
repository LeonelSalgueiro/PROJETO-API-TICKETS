# Projeto API Tickets

API simples para gerenciamento de tickets (chamados) construída com Node.js puro (sem frameworks). Armazena os dados em um arquivo JSON (`src/database/db.json`).

## Visão geral

- Autor: Leonel Salgueiro
- Linguagem: JavaScript (ES Modules)
- Entrada principal: `src/server.js`
- Porta padrão: `3333`

## Tecnologias

- Node.js (ES Modules)
- API HTTP nativa (`node:http`)
- Persistência em arquivo JSON (classe `Database` em `src/database/database.js`)

## Estrutura do projeto

Principais arquivos e pastas:

- `src/server.js` — cria o servidor e liga os middlewares
- `src/routes/` — definição das rotas da API
- `src/controllers/tickets/` — controllers (create, index, update, updateStatus, remove)
- `src/middlewares/` — `jsonHandler.js` e `routeHandler.js`
- `src/database/` — `database.js` e `db.json` (dados persistidos)
- `src/utils/` — utilitários (`parseRoutePath`, `extractQueryParams`)

## Como rodar

Pré-requisitos: Node.js (versão compatível com ES Modules — Node 14+ recomenda-se 16+).

No Windows PowerShell, na raiz do projeto:

```powershell
# instalar dependências (não há dependências adicionais no package.json além do Node)
# iniciar em modo desenvolvimento (recarregamento com --watch)
npm run dev
```

O servidor ficará escutando na porta `3333`.

## Endpoints

A API expõe rotas para criar/listar/atualizar/fechar/excluir tickets. Todas respondem e esperam JSON.

- POST /tickets
  - Cria um ticket
  - Body (JSON):
    ```json
    {
      "equipment": "Nome do equipamento",
      "description": "Descrição do problema",
      "user_name": "Nome do usuário"
    }
    ```
  - Resposta: 201 com o ticket criado (contendo `id`, `status`, `create_at`, `updated_at`).

- GET /tickets
  - Lista tickets. Suporta filtro por status via query string: `/tickets?status=open`
  - Retorna array de tickets.

- PUT /tickets/:id
  - Atualiza campos do ticket (ex.: `equipment`, `description`)
  - Body (JSON):
    ```json
    {
      "equipment": "Teclado",
      "description": "Descrição atualizada"
    }
    ```
  - Resposta: 200 (vazio) se sucesso.

- PATCH /tickets/:id/close
  - Fecha o ticket e registra solução
  - Body (JSON):
    ```json
    { "solution": "Descrição da solução aplicada" }
    ```
  - Resposta: 200 (vazio) se sucesso.

- DELETE /tickets/:id
  - Remove o ticket indicado
  - Resposta: 200 (vazio) se sucesso.

## Como as rotas funcionam (breve)

- `src/routes/tickets.js` define os métodos, caminhos e controllers.
- `src/utils/parseRoutePath.js` converte caminhos com `:id` em regex com captura de grupos nomeados; `routeHandler` usa essa regex para extrair `params` e `query`.
- `src/middlewares/jsonHandler.js` lê o body da request e atribui `request.body` (ou `null` se JSON inválido) e adiciona o header `Content-Type: application/json`.
- `src/database/database.js` contém a classe `Database` que lê/escreve `db.json` e expõe métodos `insert`, `select`, `update`, `delete`.

## Observações sobre persistência

- Os dados são gravados em `src/database/db.json` usando `fs/promises`.
- A classe `Database` persiste automaticamente após `insert`, `update` e `delete`.
- O arquivo `db.json` já contém alguns registros de exemplo.

## Exemplos de requisição (curl / PowerShell)

# Criar ticket (PowerShell)
```powershell
$body = '{"equipment":"Teclado","description":"Teclado não funciona","user_name":"João"}'
Invoke-RestMethod -Method Post -Uri http://localhost:3333/tickets -Body $body -ContentType 'application/json'
```

# Listar tickets
```powershell
Invoke-RestMethod -Method Get -Uri http://localhost:3333/tickets
```

## Próximos passos / melhorias sugeridas

- Adicionar validação de entrada para os controllers (campos obrigatórios).
- Retornar códigos e mensagens de erro mais descritivas quando operações falharem (ex.: 404 ao atualizar/deletar id inexistente).
- Adicionar testes automatizados (jest/minitest) e scripts npm para `start` e `test`.
- Considerar usar um framework (Express/Fastify) ou banco real para produção.

## Licença

ISC — conforme `package.json`.

---