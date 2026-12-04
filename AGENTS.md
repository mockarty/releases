# Working with Mockarty

Use the configured Mockarty MCP server for operations in Mockarty. Check the
active Space with `current_namespace` before changing data. Confirm the Space
and role whenever a task crosses between Local, a team server, or Cloud.

Read this Skill when working with Mockarty tools
[Mockarty MCP](.agents/skills/mockarty-mcp/SKILL.md).

For a question about using Mockarty, check embedded product guides with
`search_docs`. Open a result with `read_product_doc` for the exact slug. When the
guides answer the question, report the answer and cite the guide. Use repository
tools when the user requests work on files or an implementation.

For a requested write, use the intended Space and the narrowest token that
permits that action. Keep credentials in the client environment. Verify each
accepted write by reading back its ID or its terminal run result. Ask only when
the intended Space, target, or operation is genuinely ambiguous.
