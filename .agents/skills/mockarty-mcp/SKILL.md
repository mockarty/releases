---
name: mockarty-mcp
description: Use Mockarty as an MCP testing and team workspace. Apply when an agent needs Mockarty product docs, mocks and recording, API collections, functional or load scripts, browser checks, contracts, test cases and plans, results, Tracker issues, or Space knowledge.
---

# Work in Mockarty over MCP

1. Call `current_namespace`. Identify the connected installation and active
   Space. For local mock requests, use the resolver URL it returns. A Desktop
   resolver can change ports. For other targets use the URL the user or the
   collection supplied.
2. Resolve the task from the product's own documentation. Call `search_docs`
   with what you want to do, then open the exact result with `read_product_doc`.
   Look up scripting helpers and import formats before drafting examples.
   Use `search_entities` for a saved name or issue key and `semantic_search`
   for related Space knowledge. Keep document and entity IDs for readback.
3. Inspect the live tool schema before writing. With a direct MCP client, call
   tools from its exposed catalogue. In Harness Code Mode use
   `mockarty_search_tools`, `mockarty_describe_tool` and
   `mockarty_execute_tool` with `{name, arguments}`. The selected Space, role,
   edition and available workers determine which operations are offered.

## Choose the workflow

| User intent | What to do | Evidence to return |
| --- | --- | --- |
| Make a dependency repeatable | Use `create_mock` and the appropriate protocol guide. For gRPC, resolve the registered contract and service before creating the mock. | Read the saved mock and show a `test_mock` result or an actual protocol response. |
| Reproduce browser traffic | Find the Recorder tools for the requested session. Review the capture before generating mocks or a collection. | Return the recording and generated objects, then show one replay. |
| Build a functional test | Use `create_collection` and `create_collection_request`, or discover the import tool for OpenAPI, Postman or cURL. Configure assertions and any pre-request or post-response script. | Run `run_collection` and read the saved result. Report passed and failed assertions and the reason for a failure. |
| Build a load test | Read the load-script or Scenario Builder guide, discover the validator, then use `save_perf_config`. Check how the configured load and script options combine. | For an authorized launch, use `run_perf_test`. Start with a small run on the approved target. Read progress and the terminal `get_perf_result`, including request counts, errors, and thresholds. |
| Check a web flow | Discover `ui_session_start`, `ui_session_inspect`, and the action and assertion tools. Use the actual browser target and stop the owned session when finished. | Return the observed result and the assertion that establishes it. |
| Verify an API contract | Resolve the contract and protocol, then discover the relevant schema, payload or mock validation tool. | Keep the report, including mismatches and the version of the contract. |
| Keep test coverage and schedule executions | Use `create_test_case` or the matching test-case tool. Resolve the relevant suite or plan, then use `run_test_plan` when a run is requested. | Read back the saved case, its steps and links, and the plan result when executed. |
| Track work or find context | Resolve the Tracker project and issue type before `issuetracker_issues_create`. Search Wiki, requirements or test evidence in the active Space before creating a duplicate. | Return the issue key or document link and any attached case or run ID. |

## Finish the request

- Keep questions and design-only tasks read-only. Use the requested Space and
  target for writes and runs. A Mockarty MCP token authenticates to Mockarty.
  A saved API request uses the target service's own authorization settings.
- If a tool or runner is unavailable, check the catalogue, current Space,
  and operation requirements. State the missing capability and any usable
  read-only result.
- A queued or accepted run is pending. Read back its terminal state. When a
  response is lost, use the accepted run or entity ID before repeating a write.
- Include the target, saved IDs, actual verdict and any remaining failure.
  Clean up only temporary objects you created when the user asked for a probe.

See [Connect an MCP client](../../../docs/MCP.md) for setup, a first prompt,
and troubleshooting.
