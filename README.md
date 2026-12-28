# opencode-model-autodetect

An [OpenCode](https://opencode.ai) plugin that auto-detects models, context
windows, and modality capabilities from self-hosted OpenAI-compatible servers
(llama.cpp, and anything else that advertises `meta.n_ctx` in `/models`).

Point it at your server and forget it. No more `opencode.json` model entries
every time you rotate a quant, resize the context, or hot-swap a model:

- **Bare host or `/v1`** — `/v1/models` is tried first and its `/v1` base is used
  for completions, with a fallback to `${endpoint}/models` for servers that
  serve OpenAI-compatible models at the root.
- **One OpenCode model per `/models` entry**, using the server-advertised ID.
- **Context limit from `meta.n_ctx`** — resize with `-c` on llama.cpp and it
  shows up in OpenCode on the next poll, no config edits.
- **Input/output modalities** from `architecture.input_modalities` /
  `output_modalities` (vision models light up as vision models).
- **A stable alias ID** per server that always points at the currently-loaded
  model, so a favourite/reference like `llama/current` survives model swaps.
- **Bearer auth for a gated server** (`apiKey` / `--api-key`), so an endpoint
  that 401s an unkeyed `/models` — a hosted gateway, a space's front door —
  works as easily as an open one.
- **One server can claim the catalog default**, so OpenCode starts up on your
  local model without a `model` setting.
- **Live updates**: servers are re-polled (default every 60 s); adds, removes,
  and `n_ctx` changes propagate with a provider/model registry reload.

## Requirements

- OpenCode >= 2.3 (tested against 2.3.2; the plugin uses the `@opencode/plugin`
  provider/model transform API).
- A server exposing the OpenAI-compatible `GET /v1/models` (or `GET /models` on
  the root). The `n_ctx`, `architecture` and `status` fields are llama.cpp
  extensions; gateways that instead report `context_window`, `input`, `output`
  and `state` at the top level are read too. Without any of them the plugin
  still registers the models, just with catalog default limits and no
  loaded-model alias tracking.
- `install.sh` needs `bun`, `node`, or `deno` to write the server list;
  `install.ps1` needs only PowerShell.

## Install

The plugin is a single TypeScript file and runs identically on macOS, Linux and
Windows. Only the installer differs by platform — both keep the same
`auto-context.servers.json`, so you can move between them freely.

### macOS / Linux

One command — installs the plugin **and** registers your endpoint. No config
files to touch:

```sh
curl -fsSL https://raw.githubusercontent.com/cjdell/opencode-model-autodetect/main/install.sh \
  | bash -s -- add http://box.local:8080/v1
```

A server behind a bearer-token gate takes `--api-key` on the same line:

```sh
curl -fsSL https://raw.githubusercontent.com/cjdell/opencode-model-autodetect/main/install.sh \
  | bash -s -- add https://gateway.example.org/v1 myspace --api-key 'the-token'
```

Manage endpoints later the same way (save the script once, or re-run the curl):

```sh
install.sh add <endpoint> [providerID] [--api-key KEY]   # register a server
install.sh remove <endpoint>             # forget one
install.sh list                          # show what's registered
install.sh install                       # install/update the plugin file only
```

### Windows

PowerShell 5.1+ (ships with Windows). One line — installs the plugin **and**
registers your endpoint:

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/cjdell/opencode-model-autodetect/main/install.ps1))) add http://box.local:8080/v1
```

The same subcommands are available (`save install.ps1` once, or re-run the
`irm` line):

```powershell
.\install.ps1 add <endpoint> [providerID] [-ApiKey KEY]   # register a server
.\install.ps1 remove <endpoint>             # forget one
.\install.ps1 list                          # show what's registered
.\install.ps1 install                       # install/update the plugin file only
```

Both installers default to `~/.config/opencode/plugins/` (`$HOME\.config\opencode\plugins`
on Windows) and respect `OPENCODE_CONFIG_DIR`. `add` installs/updates
`auto-context.ts` there and keeps endpoints in `auto-context.servers.json`
next to it — the plugin watches that file, so new servers arrive on the next
poll without restarting OpenCode.

Restart OpenCode; the server's models show up in the picker. The provider ID
is derived from the hostname (`http://llama.int.example.org:8080/v1` →
`llama`); pass a second argument to override it. Including `/v1` is optional —
a bare host like `https://llm.ai.chrisdell.info` resolves to its
`/v1/models` catalog automatically.

### Manual install

Copy [`index.ts`](index.ts) into `~/.config/opencode/plugins/` (any name —
files there load automatically, no `opencode.json` entry needed) and
configure it with one of the sources below.

### As a `plugins` entry with options

```jsonc
// opencode.json
{
  "plugin": [
    ["/path/to/opencode-model-autodetect/index.ts", {
      "servers": [
        { "endpoint": "http://box.local:8080/v1", "providerID": "llama" },
        { "endpoint": "https://gateway.example.org/v1", "providerID": "myspace", "apiKey": "the-token" }
      ],
      "apiKey": "the-token",
      "pollSeconds": 30
    }]
  ]
}
```

## Configuration

Servers are read from the first source that provides them:

1. A `servers` array in the plugin options (`plugins` entry in opencode.json).
2. `AUTO_CONTEXT_SERVERS` — a JSON array in the shape below.
3. `AUTO_CONTEXT_ENDPOINT` — a single endpoint URL; the provider ID is derived
   from the hostname (override with `AUTO_CONTEXT_PROVIDER_ID`). Handy in
   containers: `-e AUTO_CONTEXT_ENDPOINT=http://host.docker.internal:8080/v1`.
4. An `auto-context.servers.json` file next to the plugin file (what
   `install.sh` / `install.ps1` maintain).
5. Otherwise the plugin idles and retries the environment/file sources on
   every poll.

`auto-context.servers.json` (see [`servers.example.json`](servers.example.json)):

```json
[
  {
    "endpoint": "http://box.local:8080/v1",
    "providerID": "llama",
    "name": "My box",
    "stableID": "current",
    "setDefault": true
  },
  {
    "endpoint": "https://gateway.example.org/v1",
    "providerID": "myspace",
    "apiKey": "the-token"
  }
]
```

Per-server fields (all optional unless noted):

| Field        | Meaning                                                                                                       | Default            |
| ------------ | ------------------------------------------------------------------------------------------------------------- | ------------------ |
| `endpoint`   | **Required.** Server base URL; `/v1` is optional and auto-detected.                                             | —                  |
| `providerID` | **Required.** Catalog provider ID — the prefix in model references (`llama/qwen3-32b`).                        | —                  |
| `name`       | Display name in pickers.                                                                                        | `providerID`       |
| `stableID`   | Alias ID kept pointing at the server's currently-loaded model; `""` disables the alias.                        | `"current"`        |
| `setDefault` | Make this server's alias the catalog default. Only the first server with this set wins.                        | first server only  |
| `apiKey`     | Bearer token sent as `Authorization: Bearer …` on the probe and handed to the provider for completions.         | the `apiKey` option |

Top-level options: `apiKey` — the default token for every server that names
none; `pollSeconds` — the re-probe interval for every server (minimum 5, default
60). `AUTO_CONTEXT_API_KEY` is the environment form of the same default, and
`--api-key` / `-ApiKey` is the installer's form of the per-server one.

A server that names no key sends **no** `Authorization` header at all — not an
empty `Bearer `. `install.sh` writes the file holding a token `chmod 600`.

## How it works

- Probes `${endpoint}/v1/models` first (or `${endpoint}/models` if the config
  already ends in `/v1`), falling back to the other base if it returns no usable
  models. A 401/403 stops the fallback, so a gated API is never masked by a
  public root endpoint. Each entry becomes an OpenCode model under a synthetic
  openai-compatible provider whose `baseURL` is the base that answered.
- `meta.n_ctx` becomes the model's context limit (falling back to a top-level
  `context_window` for gateways that report it there). The output limit is
  clamped to a quarter of the detected context (minimum 1024) so a small
  self-hosted window still leaves room for the prompt.
- Entries with `status.value === "loaded"` (or a top-level `state === "loaded"`)
  are the "loaded" model; the server's `stableID` alias is registered to point
  at it and sends requests as its ID. This keeps references like `llama/current` stable across llama.cpp
  alias changes (`--model` swaps, `-a` renames). Set `stableID` to an actual
  model ID (e.g. `"r9700-current"`) to make that model the catalog default.
- The transforms only rebuild the registry when something actually changed, so
  an idle server costs one HTTP GET per poll. Failed probes log one warning per
  distinct problem rather than repeating on every poll.

## Troubleshooting

- **No models appear**: the endpoint must answer `GET .../models` with
  `{"data": [...]}`; check with `curl https://your-host/v1/models`. If your
  server exposes a non-OpenAI `/models` at the root, register the `/v1` base
  explicitly. Unreachable servers are retried each poll — start llama.cpp
  first, models arrive on their own.
- **A 401 is not an unreachable server**: a gated endpoint answers and refuses
  at the same time, so add the token (`--api-key`, `apiKey`, or
  `AUTO_CONTEXT_API_KEY`) and the models arrive on the next poll. The plugin
  warns once with the failing URL and status so a missing key is visible.
- **`@opencode/plugin` not found**: the import is provided by the OpenCode
  plugin runtime (>= 2.3). If you typecheck this file standalone, add
  `@opencode/plugin` as a devDependency.
- **Models show but requests fail**: llama.cpp must actually have the model
  loaded (`/status` or `/props`); detected-but-not-loaded models are listed
  with their advertised IDs and may 404 until loaded.

## License

MIT
