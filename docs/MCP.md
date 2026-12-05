# Use Mockarty from Codex or another MCP client

Mockarty lets an agent use the same Space as your team. The agent can read
product documentation, find shared knowledge, create mocks, build API and
load tests, manage cases and plans, and record the results in Tracker. The
connected account and Space control what the agent can do.

## Connect

1. Pick the installation where you want to work. For a team server, use its
   published HTTPS MCP endpoint. For the loopback Community Server started by
   this repository's Docker example, use `http://127.0.0.1:5770/mcp`. For
   Desktop, copy the connection URL shown by that installation.
2. Create a token for the Space with the role the workflow needs. Start with
   read access for questions about docs and existing collections. Supply the
   token to the process running your MCP client through its environment or
   secret store.
3. From a terminal with `MOCKARTY_MCP_URL` set to the selected URL and
   `MOCKARTY_MCP_TOKEN` set to the token, register the connection:

   ```bash
   codex mcp add mockarty --url "$MOCKARTY_MCP_URL" --bearer-token-env-var MOCKARTY_MCP_TOKEN
   codex mcp list
   ```

   Launch a new Codex session from that environment and ask it to call
   `current_namespace`. For other MCP clients, use the same URL as a streamable
   HTTP server and supply the scoped token as a Bearer credential.

4. For reusable project instructions, copy [AGENTS.md](../AGENTS.md),
   [.agents/skills/mockarty-mcp](../.agents/skills/mockarty-mcp), and this page
   into the matching paths in your project. If it already has AGENTS.md, add
   the Mockarty section to that file.

## Try a first request

> Using Mockarty MCP, tell me which Space is active. Find the installed guide
> for functional API testing and list one collection I can read in that Space.
> Include the guide title and the collection name. Keep this check read-only.

For a write test in a disposable Space, ask the agent to create an HTTP mock
with a JSON response, verify the response, then save a collection request and
its status and body assertions. Ask for the mock ID, collection ID, terminal
run result and the count of passed assertions.

After that, the [MCP skill](../.agents/skills/mockarty-mcp/SKILL.md) gives the
same sequence for k6, browser checks, contracts, test cases, plans and issues.

## If a tool is missing

- An empty list can mean the selected Space has no entities of that type.
  Check the active Space before creating or importing duplicates.
- A permission refusal means the operation needs a role or entitlement in
  that installation. Check it in Mockarty and reconnect with the scoped
  credential that matches the requested work.
- A functional request to a protected API needs that API's authorization in
  the collection. A successful MCP connection does not configure target
  authorization.
- If Codex lists the server but a call gets an authentication error, check
  that `MOCKARTY_MCP_TOKEN` is present in the process environment that launched
  Codex. Running `codex mcp add` records the variable name.

## Подключение на русском

Выберите нужную установку и пространство. Скопируйте адрес MCP из установки,
а для командного сервера используйте его HTTPS-адрес. Создайте токен с
подходящей ролью и передайте его в окружение процесса Codex как
`MOCKARTY_MCP_TOKEN`. Адрес передайте как `MOCKARTY_MCP_URL`, затем выполните
две команды выше. В новой сессии попросите вызвать `current_namespace`.

Для первого прогона попросите найти встроенную документацию по
функциональному тестированию через `search_docs` и показать доступную
коллекцию. В отдельном тестовом пространстве можно создать мок, проверить
живой ответ, создать коллекцию с проверками и получить результат прогона.
Для нагрузки, браузера, контрактов, кейсов и задач используйте
[скилл Mockarty MCP](../.agents/skills/mockarty-mcp/SKILL.md).
