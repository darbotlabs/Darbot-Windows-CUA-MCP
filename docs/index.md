# Darbot-Windows-MCP documentation

Darbot-Windows-MCP is a Python MCP server for Windows desktop automation. This
page is the repository's Markdown documentation entry point. There is no
documentation framework in the repository; [`index.html`](index.html) is a
dependency-free landing preview, not a generated documentation site.

> **Evidence status:** factual statements below were checked against revision
> `16be533bfdc51dea89eb126500f733c1a0248189`. Labels marked **Inferred design**
> describe the apparent relationship between source components, rather than a
> published API contract. See [Source evidence](#source-evidence).

## Safety and platform scope

The server launches applications, simulates input, reads UI state, captures
desktop images, and can execute PowerShell. Use it only in a trusted, controlled
environment. The Python package requires Python 3.13 or newer and the npm
manifest restricts the package to Windows (`win32`).

Non-Windows execution is deliberately limited: server initialization uses mock
implementations for Windows-only modules, and most desktop tools return a
message stating that Windows is required. `Wait-Tool` and `Scrape-Tool` are not
wrapped by that Windows guard.

**Evidence:** [`pyproject.toml`](../pyproject.toml),
[`package.json`](../package.json), [`main.py`](../main.py).

## Setup

### Prerequisites

- Windows for desktop interaction
- Python 3.13 or newer
- [uv](https://docs.astral.sh/uv/)
- An MCP client that can start a stdio server

### Install from source

```powershell
git clone https://github.com/darbotlabs/Darbot-Windows-MCP.git
cd Darbot-Windows-MCP
pip install uv
uv sync
```

The repository pins the interpreter in [`.python-version`](../.python-version)
and locks dependencies in [`uv.lock`](../uv.lock). You can instead run the
interactive setup and configuration helper:

```powershell
python setup_wizard.py
```

The wizard checks the platform, Python, and uv; synchronizes dependencies;
checks that the server imports; and can update an MCP client's JSON
configuration.

### Verify the server

```powershell
uv run python test_bug_bash.py
uv run python main.py
```

The second command starts the stdio MCP server and remains running until stopped.
The import-only smoke check is:

```powershell
uv run python -c "from main import mcp; print(mcp.name)"
```

### Package scripts

The native npm scripts are wrappers around Python/uv:

```powershell
npm test
npm run build
npm start
```

`npm test` verifies that `fastmcp` can be imported, `npm run build` runs
`uv build`, and `npm start` runs the MCP server.

## Quick start

1. Complete the setup above and stop the direct server run.
2. Add this server block to the configuration format supported by your MCP
   client. Replace the directory placeholder with the absolute checkout path.

   ```json
   {
     "mcpServers": {
       "darbot-windows-mcp": {
         "command": "uv",
         "args": [
           "--directory",
           "C:\\path\\to\\Darbot-Windows-MCP",
           "run",
           "main.py"
         ]
       }
     }
   }
   ```

3. Restart the client and confirm that the `darbot-windows-mcp` server is
   available.
4. Use `State-Tool` first to inspect the active desktop and obtain coordinates.
5. Use one action tool at a time, then call `State-Tool` again to verify the
   resulting UI state.

Typical configuration locations used by the repository's setup helper are:

| Client | Path selected by the helper |
| --- | --- |
| Claude Desktop on Windows | `%USERPROFILE%\AppData\Roaming\Claude\claude_desktop_config.json` |
| Gemini CLI | `%USERPROFILE%\.gemini\settings.json` |

Configuration file formats and locations are controlled by the client. The
helper emits the server block above; it does not define an additional
repository-specific configuration format.

## Architecture

### Extracted facts

- [`main.py`](../main.py) creates a `FastMCP` server named
  `darbot-windows-mcp`, registers the MCP tools, selects Windows or mock
  implementations at import time, and starts the server on the stdio transport
  through `mcp.run()`.
- On Windows, [`src/desktop/service.py`](../src/desktop/service.py) implements
  `Desktop`: it discovers and switches applications, executes PowerShell,
  captures desktop state, and delegates UI-tree processing.
- [`src/tree/service.py`](../src/tree/service.py) traverses the Windows UI
  Automation tree. It classifies interactive, informative, and scrollable
  controls and can build annotated screenshots.
- Data classes in [`src/desktop/views.py`](../src/desktop/views.py) and
  [`src/tree/views.py`](../src/tree/views.py) format desktop, application,
  control, coordinate, and scroll information.
- Filter sets and UI Automation control categories are source-level
  configuration in [`src/desktop/config.py`](../src/desktop/config.py) and
  [`src/tree/config.py`](../src/tree/config.py).

### Inferred design

The expected observation/action loop is:

```text
MCP client
  -> main.py tool function
  -> Desktop service
  -> Windows UI Automation / PowerShell / pyautogui / cursor helpers
  -> formatted result returned over MCP
```

`State-Tool` appears to provide the coordinates consumed by action tools such
as `Click-Tool`, `Type-Tool`, `Move-Tool`, `Scroll-Tool`, and `Drag-Tool`.
This is a workflow inferred from those implementations, not a separate public
orchestration API.

## Configuration

### MCP server configuration

The server entry point is `main.py`. The checked-in package and extension
manifests provide the same core command:

```text
uv --directory <repository> run main.py
```

Relevant files:

- [`pyproject.toml`](../pyproject.toml): Python version, dependencies, package
  metadata, and README.
- [`package.json`](../package.json): npm metadata plus install, start, test, and
  build wrappers.
- [`manifest.json`](../manifest.json): DXT-style desktop extension metadata and
  generated tool list.
- [`setup_wizard.py`](../setup_wizard.py): interactive dependency and MCP
  client configuration helper.
- [`validate_config.py`](../validate_config.py): configuration checks and
  optional client-file repair.

No environment variables are read by the server source. The constants in the two
source `config.py` files are the available checked-in behavioral tuning points.
Changing them requires editing source and is not represented in an external
configuration file.

## Tool reference

These names and parameters are extracted from the decorators and signatures in
[`main.py`](../main.py).

| Tool | Parameters | Behavior |
| --- | --- | --- |
| `Launch-Tool` | `name` | Fuzzy-match a Start-menu application and launch it |
| `Powershell-Tool` | `command` | Run an encoded, no-profile PowerShell command with a 25-second service timeout |
| `State-Tool` | `use_vision=false` | Return active/open apps and interactive, informative, and scrollable controls; optionally include an annotated screenshot |
| `Clipboard-Tool` | `mode`, `text` | Copy supplied text or retrieve clipboard text |
| `Click-Tool` | `loc`, `button`, `clicks` | Move and click at a coordinate pair |
| `Type-Tool` | `loc`, `text`, `clear=false` | Click a coordinate and type; optionally clear first |
| `Switch-Tool` | `name` | Fuzzy-match and foreground an open window |
| `Scroll-Tool` | `loc`, `type`, `direction`, `wheel_times` | Scroll vertically or horizontally |
| `Drag-Tool` | `from_loc`, `to_loc` | Drag between coordinate pairs |
| `Move-Tool` | `to_loc` | Move the cursor without clicking |
| `Shortcut-Tool` | `shortcut` | Press a list of keys as a hotkey |
| `Key-Tool` | `key` | Press one key |
| `Wait-Tool` | `duration` | Pause for a positive number of seconds |
| `Scrape-Tool` | `url` | Fetch an HTTP(S) URL and convert its HTML to Markdown |

All desktop-interaction tools are guarded on non-Windows systems. `Wait-Tool`
and `Scrape-Tool` use platform-independent code paths. A separate
`Screenshot-Tool` or `Shell-Tool` is not registered in `main.py`.

## Main workflows

### Inspect and interact

1. Call `State-Tool`.
2. Read the named controls and coordinates.
3. Invoke `Click-Tool`, `Type-Tool`, `Scroll-Tool`, or another action with a
   coordinate pair from that state.
4. Call `State-Tool` again to confirm the result.

### Launch and switch applications

1. Call `Launch-Tool` with an application name.
2. Call `State-Tool` after the application opens.
3. Use `Switch-Tool` when moving back to an already-open application.

Application matching is fuzzy rather than exact and depends on the Windows
Start-menu inventory or the currently discovered windows.

## Troubleshooting

Start with the maintained root [`TROUBLESHOOTING.md`](../TROUBLESHOOTING.md),
which covers uv/import problems, configuration locations, non-Windows
limitations, permissions, UI-element discovery, and runtime diagnostics.

Quick checks:

```powershell
python --version
uv --version
uv run python test_bug_bash.py
uv run python validate_config.py
```

- **`This tool requires Windows`**: the server is running without Windows UI
  Automation support; desktop tools cannot operate in that environment.
- **Client does not show the server**: validate JSON, use an absolute checkout
  path, and restart the MCP client.
- **No UI elements found**: make the target application visible and call
  `State-Tool` again.
- **PowerShell command times out**: the desktop service terminates PowerShell
  after 25 seconds; shorten or split the command.
- **Dependency or build command is unavailable**: install uv before running the
  `uv`-backed Python, npm, and build commands.

## Development checks

The checked-in package scripts expose:

```powershell
npm test
npm run build
```

No tracked pytest suite, lint configuration, Ruff configuration, or pre-commit
configuration is present in this revision. Existing `CONTRIBUTING.md` text that
names those tools is therefore not a reproducible check at this revision.
Python syntax can be checked without starting the server:

```powershell
python -m compileall -q main.py setup_wizard.py validate_config.py src
```

## Source evidence

| Topic | Extracted source | Revision evidence |
| --- | --- | --- |
| Package requirements and dependencies | [`pyproject.toml`](../pyproject.toml), [`.python-version`](../.python-version) | `16be533b` |
| Package commands and Windows scope | [`package.json`](../package.json) | `16be533b` |
| MCP registration, transport, platform fallback, and tools | [`main.py`](../main.py) | `16be533b` |
| Desktop operations and PowerShell behavior | [`src/desktop/service.py`](../src/desktop/service.py) | `16be533b` |
| UI-tree traversal and classification | [`src/tree/service.py`](../src/tree/service.py), [`src/tree/config.py`](../src/tree/config.py) | `16be533b` |
| State result models | [`src/desktop/views.py`](../src/desktop/views.py), [`src/tree/views.py`](../src/tree/views.py) | `16be533b` |
| Setup and client configuration | [`setup_wizard.py`](../setup_wizard.py), [`validate_config.py`](../validate_config.py) | `16be533b` |
| Existing diagnostics | [`test_bug_bash.py`](../test_bug_bash.py), [`TROUBLESHOOTING.md`](../TROUBLESHOOTING.md) | `16be533b` |

For a claim's exact line-level context, inspect the linked file at the named
revision. Re-run the checks after source changes because this evidence map is a
snapshot, not a generated reference.

## Publishing this documentation

No GitHub Pages workflow or repository-owned Pages action is tracked in this
revision. The static [`index.html`](index.html) is suitable for a future
authorized Pages deployment, but this change does not enable Pages, alter
repository visibility, or publish documentation. A Pages refresh must use the
repository's authorized toolbox action or an explicitly approved workflow.
