# AGENTS.md

## Project overview

- This repository provides an assessment-only MCP server for Kubernetes cluster health, resource usage, networking, namespace summaries, and Argo CD status.
- It supports a stdio transport through `k8s_mcp_server_local.py` and a Streamable HTTP transport on port `8885` at `/messages` through `k8s_mcp_server_http.py`; see `Readme.md` for usage examples.
- HTTP also exposes `GET /health`.

## Setup and commands

```bash
uv sync --frozen
```

- Install Inspector optionally: `npm install -g @modelcontextprotocol/inspector`
- Run the local stdio server: `uv run python k8s_mcp_server_local.py`
- Inspect stdio: `mcp-inspector uv run python k8s_mcp_server_local.py`
- Run the HTTP server: `uv run python k8s_mcp_server_http.py`
- Inspect HTTP: `npx @modelcontextprotocol/inspector --transport http http://localhost:8885/messages`
- Smoke test HTTP: `bash test_mcp/vanilla-cmds.sh`
- Interactive protocol sample: `bash test_mcp/test-MCP-flow.sh`
- Make targets: `make localmcp`, `make remotemcp`, `make init-request`, `make tools-call`
- Container: `docker build -t k8s-mcp-server .`

- `pyproject.toml` has no test, lint, type-check, or format dependency groups/configuration.
- TODO: confirm the intended pytest, Ruff, Black, and mypy commands; do not invent CI commands.
- TODO: confirm a unit-test command; no Python test suite or test framework is currently present.

## Architecture

- `k8s_mcp_server_http.py`: FastMCP HTTP entry point, MCP tool declarations, health route, and async tool error wrapper.
- `k8s_mcp_server_local.py`: lower-level MCP SDK stdio entry point and six local tool implementations.
- `k8s_tools.py`: shared HTTP implementation and Kubernetes API logic for context management and assessment tools.
- `pyproject.toml`: Python `>=3.14`, package metadata, and runtime dependencies.
- `uv.lock`: locked dependency versions; keep it synchronized with dependency changes.
- `Dockerfile`: Python 3.14 HTTP image; copies only the HTTP entry point and `k8s_tools.py`.
- `k8s-resources/rbac.yaml`: read-only ServiceAccount, ClusterRole, and ClusterRoleBinding.
- `k8s-resources/k8s-mcp-resources.yaml`: namespace, HTTP Deployment, and Service; replicas are intentionally `1`.
- `k8s-resources/config`: kubeconfig data; treat as sensitive and do not commit or expose it.
- `test_mcp/mcp_spec.md`: brief MCP protocol flow notes.
- `test_mcp/test-MCP-flow.sh`: live HTTP/MCP session smoke flow.
- `test_mcp/vanilla-cmds.sh`: live HTTP health, initialize, tools/list, and tool-call commands.
- `Readme.md`: short user-facing transport and MCP usage documentation.

### Request flow

- HTTP: FastMCP receives `/messages`, dispatches `@mcp.tool` wrappers, and calls implementations in `k8s_tools.py`.
- STDIO: `Server.on_list_tools` and `Server.on_call_tool` dispatch tool names to implementations in `k8s_mcp_server_local.py`.
- Tool implementations initialize Kubernetes, then call synchronous Kubernetes Python client methods inside `asyncio.to_thread(...)` and format plain text results.
- HTTP tool exceptions are converted to `Error: <message>` by `_handle_tool_errors`; STDIO wraps dispatch failures in `CallToolResult(isError=True)`.

## Add a tool, resource, or prompt

### Add an HTTP tool

1. Implement the async assessment function in `k8s_tools.py`, following `get_cluster_info()` or `check_pod_health()` as examples.
2. Put synchronous Kubernetes calls in a nested `_fetch()` function and call it with `await asyncio.to_thread(_fetch)`.
3. Add an async wrapper in `k8s_mcp_server_http.py`; use `@mcp.tool(description=...)` and `_handle_tool_errors`.
4. Pass typed arguments explicitly and include `context: str | None = None` for tools that support one-off context overrides.
5. Export/import the implementation in the entry module and update `Readme.md` and live protocol scripts if the public tool list changes.
6. For a tool-specific context parameter, call `_init_kubernetes(context)` before API calls.

### STDIO tools

- Add a `Tool` entry to `list_tools()` and dispatch its name in `call_tool()` in `k8s_mcp_server_local.py`.
- Keep STDIO and HTTP behavior in sync only when the tool is intended to exist on both transports.

### Resources and prompts

- No MCP resources or prompts are registered currently.
- The `Prompts` section in `Readme.md` contains example user queries, not MCP prompt registrations.
- TODO: confirm the intended SDK pattern before adding resources or prompts.

## Kubernetes specifics

- Client: official `kubernetes` Python package; APIs include `CoreV1Api`, `AppsV1Api`, `NetworkingV1Api`, `CustomObjectsApi`, and `VersionApi`.
- HTTP external kubeconfig mode activates only when `KUBECONFIG` names an existing file; it loads `config.load_kube_config(config_file=..., context=...)`.
- HTTP otherwise tries in-cluster `config.load_incluster_config()`, then falls back to `config.load_kube_config(context=...)`.
- STDIO loads in-cluster config once, then falls back to `config.load_kube_config()`; it does not implement context switching.
- Namespace arguments select namespaced APIs; omitted namespace arguments generally query all namespaces or cluster-wide resources.
- External HTTP context switching is process-wide and in memory. `set_kubeconfig_context()` requires a valid external-kubeconfig context name.
- Context switching is unavailable in in-cluster mode. One-off `context` arguments override only that tool call.
- Deployment is pinned to one replica because MCP and active-context state are process-local.
- Supplied RBAC grants `get`/`list` only; it has no Kubernetes write verbs.
- Optional Istio and Argo CRDs are handled with missing-CRD/`ApiException` fallbacks.
- `get_resource_usage()` requires metrics-server and reports when metrics API `404` is returned.
- No mutating Kubernetes operations or confirmation/dry-run guards are implemented because the server is assessment-only.

## Code conventions

- Use Python 3.14 syntax and type annotations for public and helper functions.
- FastMCP HTTP functions are async wrappers; Kubernetes calls run synchronously in `asyncio.to_thread(...)`.
- Use snake_case names, triple-quoted docstrings, and private underscore helpers for module internals.
- FastMCP derives tool input schemas from Python annotations and defaults; keep signatures explicit and descriptions user-oriented.
- HTTP tools return human-readable `str`; STDIO tools return MCP `TextContent` sequences and `CallToolResult`.
- HTTP catches broad `Exception` at the MCP wrapper boundary and strings it; Kubernetes API code handles `ApiException` where a 404 or missing optional API is meaningful.
- Logging framework: TODO: confirm. Existing code primarily formats return strings and uses no structured logging module.
- Pydantic: no project models or Pydantic schema definitions are currently defined; MCP/FastMCP uses Python function annotations.

## Testing

- No pytest/unittest suite, fixtures, mocks, or CI workflow is present in the repository snapshot.
- Test live HTTP behavior against `http://localhost:8885/health` and `/messages` after starting the server.
- `bash test_mcp/vanilla-cmds.sh` includes a live MCP initialize/list/call flow and assumes a valid cluster configuration.
- TODO: confirm the project’s mocking convention before adding unit tests. There is currently no Kubernetes mock helper or fixtures module.
- Before committing: run HTTP smoke tests and the MCP Inspector flow against a disposable cluster or a cluster you are authorized to assess.
- For RBAC changes, apply `k8s-resources/rbac.yaml` to a test cluster and verify that read-only tools work.

## Boundaries

### Always

- Keep cluster-facing operations read-only: `get`/`list` and custom-object reads only.
- Preserve namespace and context argument behavior in HTTP tools.
- Use `asyncio.to_thread(...)` around synchronous Kubernetes client calls.
- Use the supplied read-only RBAC as the baseline and update docs/tests with public tool or schema changes.
- Keep secrets, kubeconfigs, tokens, and certificate data out of commits and diffs.

### Ask first

- Before adding mutations, write verbs, destructive Kubernetes actions, or confirmation/dry-run behavior.
- Before changing tool names, public argument schemas, transport paths, or context semantics.
- Before increasing HTTP replicas or changing session/context state architecture.
- Before adding dependencies or new lint/test/type-check tools.

### Never

- Never run destructive `kubectl` operations or Kubernetes write calls against a real cluster without explicit authorization.
- Never commit `k8s-resources/config`, kubeconfig credentials, bearer tokens, private keys, or cluster certificates.
- Never add create/patch/update/replace/delete/scale/cordon/drain/evict behavior without a separate, approved safety design.
- Never infer that a missing tool, resource, prompt, test, or quality command exists; mark it `TODO: confirm`.
