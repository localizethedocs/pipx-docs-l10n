# 環境變數

pipx has no user configuration file. Every setting is an environment variable, all of them optional. Run `pipx
environment` to print each variable as set in your environment, followed by the values pipx derives from them.

## 可設定的變數

| 變數                                      | 意義與默認值                                                                                                                                                                                                                                                                                                |
|-----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `PIPX_HOME`                             | Root directory for pipx virtual environments. Default: `platformdirs.user_data_path("pipx")` — Linux<br/>`~/.local/share/pipx`, macOS `~/Library/Application Support/pipx`, Windows `%LOCALAPPDATA%\pipx\pipx`.                                                                                       |
| `PIPX_BIN_DIR`                          | Directory for application entry-point symlinks. Default: `~/.local/bin`.                                                                                                                                                                                                                              |
| `PIPX_MAN_DIR`                          | Directory for man page symlinks. Default: `~/.local/share/man`.                                                                                                                                                                                                                                       |
| `PIPX_COMPLETION_DIR`                   | Directory for shell completion symlinks. Default: `~/.local/share`.                                                                                                                                                                                                                                   |
| `PIPX_GLOBAL_HOME`                      | 全域（`--global`）虛擬環境的根目錄。默認值：`/opt/pipx`。                                                                                                                                                                                                                                                               |
| `PIPX_GLOBAL_BIN_DIR`                   | 全域安裝的進入點目錄。預設值：`/usr/local/bin`。                                                                                                                                                                                                                                                                      |
| `PIPX_GLOBAL_MAN_DIR`                   | 全域安裝的手冊頁面目錄。默認值：`/usr/local/share/man`。                                                                                                                                                                                                                                                               |
| `PIPX_GLOBAL_COMPLETION_DIR`            | Shell completion directory for global installs. Default: `/usr/local/share`.                                                                                                                                                                                                                          |
| `PIPX_SHARED_LIBS`                      | Override the shared libraries directory. Ignored with `--global`. Default: `$PIPX_HOME/shared`.                                                                                                                                                                                                       |
| `PIPX_DEFAULT_PYTHON`                   | Python interpreter used when `--python` is not passed. Default: the interpreter running pipx<br/>(`sys.executable`); on Windows, unless pipx runs inside a venv, the `py` launcher's default Python or<br/>`python` on `PATH`.                                                                        |
| `PIPX_DEFAULT_BACKEND`                  | Backend for new venvs, `pip` or `uv`. Default: `uv` when uv 0.9.17 or newer is available, else `pip`.                                                                                                                                                                                                 |
| `PIPX_COOLDOWN`                         | Default for `--cooldown`: ignore index artifacts uploaded fewer than this many days ago, on `install`,<br/>`install-all`, `inject`, `upgrade`, `upgrade-all` and `run`. An explicit `--cooldown` wins, and<br/>`--cooldown 0` opts a single command out. A locked install ignores it. Default: unset. |
| `PIPX_FETCH_PYTHON`                     | When to fetch a standalone Python build: `always`, `missing`, or `never`. Default: `never`.                                                                                                                                                                                                           |
| `PIPX_FETCH_MISSING_PYTHON`             | `PIPX_FETCH_PYTHON=missing` 的已棄用別名。默認值：未設定。                                                                                                                                                                                                                                                           |
| `PIPX_DISABLE_SHARED_LIBS_AUTO_UPGRADE` | 設為真值即可略過自動升級共享程式庫。默認值：未設定。                                                                                                                                                                                                                                                                            |
| `PIPX_USE_EMOJI`                        | Set to `1`, `y`, `yes`, `t`, `true`, or `on` (case-insensitive) to force emoji output; any other<br/>value disables it. Default: enabled when the stderr encoding supports the emoji glyphs.                                                                                                          |
| `PIPX_MAX_LOGS`                         | Number of command logs to keep in the log directory, counting the current command's; pip and uv error logs<br/>share a separate limit of the same size. `0` acts like `1`. Logs of commands still running are kept.<br/>Default: `10`.                                                                |

#### NOTE
`USE_EMOJI` (unprefixed) is honored as a fallback when `PIPX_USE_EMOJI` is unset.

#### NOTE
pipx forwards the standard `PIP_*` environment variables (for example `PIP_INDEX_URL`) to pip, except that it
forces `PIP_USER=0` and `PIP_DISABLE_PIP_VERSION_CHECK=1`, drops `PIP_TARGET`, and defaults
`PIP_KEYRING_PROVIDER` to `subprocess`. See [Troubleshoot](../how-to/troubleshoot.html.md) if pip behaves
unexpectedly.

### Legacy fallback home

If a legacy home directory already exists on disk, pipx keeps its virtual environments there instead of the
`PIPX_HOME` default: `~/.local/pipx` on any platform, and `~\pipx` on Windows. These are used only when present
and when `PIPX_HOME` is unset. See [Configure paths](../how-to/configure-paths.html.md) to migrate off them.

On Unix, a pipx installation that manages itself recovers `PIPX_HOME` and `PIPX_DEFAULT_PYTHON` from its own
virtual environment when those variables are unset, and `PIPX_BIN_DIR` when pipx was launched through its exposed
link, so later shells stay attached to the same installation. A pipx installed with `--global` lives in the global
home (`PIPX_GLOBAL_HOME`, `/opt/pipx` by default) and recovers only `PIPX_DEFAULT_PYTHON`: without `--global`
it uses the per-user defaults, with `--global` the global ones. A custom `PIPX_GLOBAL_HOME` must be set for every
user who runs that pipx; otherwise it treats the global home as their own `PIPX_HOME`.

## Derived (read-only) values

`pipx environment` also reports the following values. pipx computes them from the settable variables and the
platform; they are reported, not set.

| Value                             | Meaning                                                                                  |
|-----------------------------------|------------------------------------------------------------------------------------------|
| `PIPX_LOCAL_VENVS`                | Directory holding the per-package virtual environments (`$PIPX_HOME/venvs`).             |
| `PIPX_LOG_DIR`                    | Directory holding command logs.                                                          |
| `PIPX_TRASH_DIR`                  | Staging directory for deletions on the same filesystem as the venvs.                     |
| `PIPX_VENV_CACHEDIR`              | `pipx run` 環境的快取目錄。                                                                      |
| `PIPX_STANDALONE_PYTHON_CACHEDIR` | Cache directory for downloaded standalone Python builds.                                 |
| `PIPX_RESOLVED_BACKEND`           | Backend pipx resolved for new venvs (`pip` or `uv`).                                     |
| `PIPX_BACKEND_SOURCE`             | Where the resolved backend came from: `env`, `auto-bundled`, `auto-path`, or `auto-pip`. |
| `PIPX_UV_BINARY`                  | pipx 使用的 uv 二進位檔路徑；若找不到，則為空。                                                             |
| `UV_CACHE_DIR`                    | 環境中的 `UV_CACHE_DIR` 值，會直接傳遞給 uv。                                                         |
