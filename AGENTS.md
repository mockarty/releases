# Working with Mockarty

Use the configured Mockarty MCP server for testing, shared work and product
knowledge. Read the [Mockarty MCP skill](.agents/skills/mockarty-mcp/SKILL.md)
for workflows and [MCP setup](docs/MCP.md) for connection help.

1. Check `current_namespace` before changing Mockarty data. Keep the selected
   Space, role and target through readback. Confirm a scope only when the
   request or connection leaves it ambiguous.
2. For questions about Mockarty or building something in Mockarty, start with
   `search_docs` and `read_product_doc`. Use `search_entities` or
   `semantic_search` for saved cases, collections, Wiki pages and Tracker
   issues. Use repository tools when the user asks you to work on code or files.
3. Choose the workflow that fits the requested evidence. A mock supplies a
   dependency, a collection checks functional behavior, a load script measures
   performance, a browser test checks an interaction, a test case tracks
   coverage, and a Tracker issue records follow-up.
4. Read back each accepted operation by ID. Report a run from its terminal
   result. Keep credentials in the client environment and save target
   credentials only through the approved authorization settings.
