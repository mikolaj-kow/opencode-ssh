# opencode-ssh (V2-first fork)

Merged fork: [`bedasrv/opencode-ssh`](https://github.com/bedasrv/opencode-ssh) as the feature base
(SSHFS workspaces, PTY channels, tests, CI) plus the compatibility work of
[`baysao/opencode-ssh`](https://github.com/baysao/opencode-ssh): stable plugin dependency pins,
a shared V1/V2 tool surface, and a parity test proving both entrypoints expose the same tools.
Upstream is [`snez/opencode-ssh`](https://github.com/snez/opencode-ssh).

It runs shell commands through a persistent SSH ControlMaster using host aliases from
`~/.ssh/config`; OpenCode itself does not need to be installed on the remote host.

## Install

Install from the branch, not from an exact revision, so OpenCode and OpenChamber can update it:

```sh
opencode plugin add github:<your-account>/opencode-ssh#main
```

For a local checkout during development:

```sh
npm install --prefix ~/.config/opencode --install-links /path/to/opencode-ssh
```

and add `"./node_modules/opencode-ssh"` to the `plugins` array in
`~/.config/opencode/opencode.jsonc`. A configured local path must be a **directory**, not a
single `.ts` file. The singular `plugin` key shown in older docs is the v1 spelling; use
`plugins` on OpenCode v2.

## Updates

`opencode plugin check` and `opencode plugin update` work on the git-spec install; OpenChamber's
built-in plugin update button uses the same mechanism. Local paths and exact commit pins are
skipped. Keep the `#main` spec (or a tag you move) to benefit from updates.

## V1 / V2 entrypoints

The default export is `{ id, server, setup }`: OpenCode v2 calls `setup(ctx)` and registers
`ssh_connect`, `ssh_disconnect` and the `ssh_channel_*` tools with `ctx.tool.transform`, wraps
`shell`/`bash` with `ctx.tool.hook("execute.before")`, and injects remote-mode instructions with
`ctx.session.hook("context")`. The legacy `server()` entrypoint is kept for OpenCode 1.18.29+
and shares the same helpers; `setupV2()` is exported as a named alias. V1 is legacy weight only —
the `@opencode-ai/plugin` dependency is type-only and pinned to a stable release.

Contexts that do not expose the v2 tool hooks no-op safely and return a cleanup function.
`node-pty` (used only by PTY channels) is approved through `allowScripts` in `package.json`;
if you remove PTY channels, drop that dependency too.

## Usage

Ask the model to connect to an alias, for example:

```text
Connect to myHost
```

The model calls `ssh_connect`. Both `ssh_connect` and `ssh_disconnect` are first-class direct tools (`options.codemode: false` with a declared output schema), so call them directly — not through Code Mode `execute`. They return structured results, and failures surface as tool errors carrying the real error message instead of a generic "Tool execution failed". After connection, the shell tool hook rewrites every shell command using that OpenCode session's persistent ControlMaster. This is not dependent on prompt instructions. Remote commands start in the SSH login shell's working directory; OpenCode's local workdir is stripped from remote shell calls rather than translated to a remote `cd`. Use `ssh_disconnect` or ask to return local to close it.

### Interactive channels

Use `ssh_channel_open` with a validated SSH alias to create a persistent interactive terminal. Use `ssh_channel_read` and `ssh_channel_write` for UTF-8 terminal text (including control characters and NUL; this is not arbitrary binary transport), `ssh_channel_resize` for viewport changes, `ssh_channel_status` for state, and `ssh_channel_close` when finished. Channel writes are limited to 64 KiB after UTF-8 encoding. The plugin owns a real PTY running `ssh -tt`, so nested `ssh`, `telnet`, `picocom`, serial consoles, and `docker exec -it` can run without wrappers. Output is bounded to 64 KiB and reads return a cursor plus dropped-byte count. Channels persist across prompts while the plugin process remains alive; they are not recoverable after a plugin restart.

## SSH setup

### SSHFS workspaces (certified legacy `server()` mode)

The legacy plugin also provides an `sshfs` workspace adapter. The local machine must have `sshfs`, FUSE, and the OpenSSH `sftp` client available; the plugin never installs these prerequisites. Configure a final-host OpenSSH alias in `~/.ssh/config` (including any `ProxyJump` there) and use an absolute POSIX project path on that host. Workspace metadata accepts the alias and path only—no `user@host`, passwords, private keys, or inline hop strings.

When OpenCode creates the workspace, the adapter performs a non-mutating SFTP directory preflight, allocates a private plugin-owned local mount under the user's cache, starts SSHFS through the configured alias with `BatchMode=yes` and no password prompts, verifies the mount, and returns that private mount as the OpenCode local workspace target. Normal `read`, `write`, `edit`, `glob`, `grep`, VCS, and LSP operations therefore use the mounted directory. The original local project directory is not mounted over.

For a ready SSHFS mount, `shell` and legacy `bash` commands are routed through a per-session SSH ControlMaster and run in the matching final-host remote directory. Repeated shell/workspace binds reuse a successful per-session ControlMaster health check for up to 1000 ms by default, then run `ssh -O check` again; a failed recheck follows the existing reconnect/cleanup path. This is only a local latency optimization: ordinary shell-only connect behavior is unchanged, and the workspace remains fail-closed. The mount root and safe descendants map to corresponding remote paths; paths outside the managed mount, removed mounts, failed preflights, and unverified mounts fail closed rather than falling back to local execution. Workspace mode does not disable local filesystem tools. The explicit `ssh_connect`/`ssh_disconnect` mode remains separate and shell-only: it routes shell commands remotely but rejects local workspace tools as before.

Telnet, serial, console, `picocom`, and other PTY-only endpoints are not filesystem workspaces and cannot be offered to SSHFS. Use the persistent channel tools for those endpoints. SSHFS workspace cleanup is owner-scoped: disposal and workspace removal unmount the tracked mount, terminate and await the owned SSHFS process, and remove only private local state. Unmount or verification errors remain fail-closed and may require retry; the plugin does not claim that a live SSHFS mount has been run on every host.

OpenCode remains installed and runs locally; no OpenCode process is started on the final SSH host. The certified workspace registration is on the legacy `server()` surface. The native promise `setupV2()` export remains available only for runtimes exposing its tested custom-tool API and does not claim native workspace registration when that root workspace API is unavailable.

Use an SSH key or an SSH agent. Password prompts and `sshpass` are intentionally unsupported; master startup uses `BatchMode=yes`, so a missing key or passphrase fails fast instead of hanging. Every `ssh` invocation passes `-F ~/.ssh/config` explicitly when that file exists, so an overridden process `HOME` cannot silently switch OpenSSH to a different config.

Interactive channels use the plugin-owned `node-pty` process transport. The child receives a minimal environment containing the configured home, PATH, terminal type, SSH agent socket, and locale values; unrelated OpenCode service variables are not inherited. PTY state is process-local and is intentionally not recovered after plugin restart.

```sshconfig
Host myHost
    HostName 192.0.2.10
    User username
    ServerAliveInterval 60
```

Ensure the public key is in the remote user's `~/.ssh/authorized_keys` and verify `ssh myHost` works before using the plugin.

## Development and releases

Install the locked dependencies and run the same checks used by GitHub Actions:

```sh
npm ci
npm run typecheck
npm test
npm run build
```

CI runs on pushes and pull requests targeting `master` across Node.js 20 and 22. It also verifies that the checked-in `dist/src` artifacts are reproducible and that the npm package contains only the intended runtime files.

The release workflow publishes a tagged package after the full CI workflow passes. To publish, configure an `NPM_TOKEN` GitHub Actions secret for the repository, then push a tag matching the version in `package.json`, for example `v2.0.0`.

## Files

Shell file commands such as `cat`, `tee`, `find`, and remote `grep` run on the server. Both OpenCode shell tool names, `shell` and legacy `bash`, are rewritten through the ControlMaster while remote mode is active. In v2, local workspace tools may be removed from the session context; in legacy mode, `read`, `write`, `edit`, `patch`, `apply_patch`, `glob`, and `grep` are rejected at execution time, including when a stale tool list attempts to invoke them. Disconnect to restore local tools.

Control sockets are kept in a private `~/.ssh/opencode-ssh` directory whose `0700` mode is enforced on every connect (symlinked socket directories are refused). Socket names are collision-resistant, and sockets are removed when a session disconnects or the plugin is cleaned up. Deleting an OpenCode session disconnects it as well. Stale sockets are discarded and healthy masters are reused.

## Troubleshooting

- `Invalid SSH host`: use a host alias or hostname containing only letters, numbers, `.`, `_`, `:`, or `-`; shell metacharacters are rejected.
- Connection failure: run `ssh -v myHost` manually and check key, agent, hostname, and SSH config settings.
- Permission denied for the socket directory: ensure the home directory and `~/.ssh` are writable by the current user.
- Commands still run locally: confirm the v2 plugin is installed in the active config and that `ssh_connect` completed successfully.
