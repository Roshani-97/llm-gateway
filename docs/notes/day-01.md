### HTTP: What are the parts of an HTTP request and response? Use your /healthz curl output as the example.

- HTTP: An HTTP request contains a method, path, headers and optional body, while the response contains a status code, headers and body.

### Status codes: What's the difference between 4xx and 5xx? Why does that matter for a gateway that retries?

- Status codes: 4xx errors indicate client-side problems, while 5xx errors indicate server-side failures that may be temporary and worth retrying.

### Connection refused vs 404 vs timeout: How are they different, and which ones have a status code?

- Connection refused vs 404 vs timeout: Connection refused means the server isn't accepting connections, 404 means the requested endpoint wasn't found, and timeout means no response arrived in time; only 404 has an HTTP status code.

### async/await vs Qt: How is Python's event loop like Qt's? What happens if you call time.sleep() inside an async def?

- Python's event loop is similar to Qt's event loop because both manage multiple tasks and need to remain responsive without blocking. Calling time.sleep() inside async def blocks the event loop, while await asyncio.sleep() allows other asynchronous tasks to run.

### uv: What do pyproject.toml, uv.lock and .venv each do? Why is uv.lock committed but .venv isn't?

- pyproject.toml stores project configuration and dependency requirements, uv.lock records the exact dependency versions, and .venv contains the project's isolated Python environment. We commit uv.lock so everyone can reproduce the same environment, but not .venv because it contains locally installed packages that can be recreated using uv sync.

### CI: What does our workflow do on every push, and why does uv sync --locked matter?

- On every push, GitHub Actions installs dependencies, runs Ruff and pytest, while uv sync --locked ensures the environment matches uv.lock without silently changing dependency versions.
