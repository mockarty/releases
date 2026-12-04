---
name: mockarty-mcp
description: Use Mockarty MCP to create API mocks, build and run HTTP collections and load scripts, manage test cases and issues, and verify results in the selected Space.
---

# Work in Mockarty over MCP

1. Read `current_namespace` to confirm the active Space and the actual runtime
   URL. Keep that Space for the workflow. Use the resolver address it returns or
   the exact target supplied by the user.
2. Discover the tool for the operation. When a client exposes the Mockarty
   gateway, use `mockarty_search_tools`, `mockarty_describe_tool`, and
   `mockarty_execute_tool` with `{name, arguments}`. When the native catalogue
   exposes the tool directly, inspect its schema and invoke it by name.
3. For usage questions, search the installed guides with `search_docs`; open
   `read_product_doc` when you need additional context. Read back durable
   product state after a write.

| Requested work | Start here | Verify |
| --- | --- | --- |
| Mock a service | `create_mock` | Use `test_mock` with the saved ID and Space. Check the actual body or protocol verdict. |
| Create an API suite | `create_collection`, then `create_collection_request` | Run `run_collection`. Inspect failed requests and assertions in the saved result. |
| Create a load script | Discover the load script validation or Scenario Builder tools, then `save_perf_config` | Validate before saving. For an authorized run, start with one virtual user and inspect the saved request counts, failed requests and thresholds. |
| Write test cases | Discover test case and, when needed, suite tools using the selected Space | Read the saved case back by its ID and check its steps. |
| Track work | Discover `issuetracker_projects_list` and `issuetracker_issues_create` | Resolve the requested project and issue type, then read the saved issue by its returned key. |

Keep reference and drafting calls read-only. Use the target service's configured
credentials for HTTP runs. The Mockarty MCP connection authenticates to Mockarty.
Preserve IDs if a response is interrupted and check the original result before
repeating any write.
