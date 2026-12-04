# SSH access port from Codebrain: requirements

Status: requirements only. No code is in this branch.

Source: the Codebrain repository at commit `c5a5540` (`C:\Users\devmk\Documents\Projetos\codebrain`).
Target: this fork at `9bc65ff0` (`origin/main`).

Notation:

- `cb:<path>:<line>` is a file in Codebrain. `ob:<path>:<line>` is a file in this repository.
- **[Not confirmed]** marks a claim that this document did not prove in the code. The text says where
  the search was done.
- No secret value, key, or content of `~/.ssh`, `~/.aws` or `.env` is in this document. The examples
  use placeholders only.

## 1. What Codebrain does today

### 1.1 Data model

| Item | Location | Facts |
| --- | --- | --- |
| Public types | `cb:src/types/access-vault.ts:1-93` | `AccessCredentialKind` = `api-key`, `password`, `ssh-key-path` (line 2). `AccessSource` = `user` or `agent` (line 3). `AccessHost` has `hostname`, `port`, `username`, `credentialId`, optional `useSshConfig` and `ssmTunnel`, and `allowAgentAccess` (lines 30-43). `AccessCredential` has no secret field, only `hasSecret` (lines 20-28). `AccessCredentialInput.secret` is write-only (lines 45-52). |
| SSM tunnel config | `cb:src/types/access-vault.ts:12-17` | `instanceId`, `region`, `profile`, `localPort`. |
| Launcher limit | `cb:src/types/access-vault.ts:5` | `MAX_SSM_LAUNCHER_BYTES` = 64 KB. |
| Stored document | `cb:electron/main/services/access-vault.ts:57-60` | `{ version: 1, credentials: StoredCredential[], hosts: AccessHost[] }`. A stored credential adds `secret`. |
| Limits | `cb:electron/main/services/access-vault.ts:53-56` | Vault file 4 MB, secret 64 KB, 1000 items per list, AES-GCM AAD `CodeBrain/access-vault/v1`. |
| Public projections | `cb:electron/main/services/access-vault.ts:97-108` | `credentialMetadata` and `hostMetadata` copy named fields only. A secret never goes into a result. |

### 1.2 Storage and encryption of secrets

- One encrypted file `access-vault.enc` in Electron `userData`
  (`cb:electron/main/services/access-vault-runtime.ts:54`). It is not a database.
- Envelope encryption (`cb:electron/main/services/access-vault.ts:213-271`): each write makes a new
  random 32-byte key, encrypts the JSON with AES-256-GCM (12-byte IV, 16-byte tag, fixed AAD), and
  wraps the key with Electron `safeStorage.encryptString`. The key and plaintext buffers are zeroed in
  `finally`.
- Atomic write: a temporary file with mode `0600` and flag `wx`, `fsync`, then `rename`. The folder
  must not be a symbolic link (`access-vault.ts:254-264`).
- Read checks: no symbolic link, size limit, strict base64, IV and tag lengths, schema check of each
  item (`validateDocument`, `access-vault.ts:190-211`). Any failure gives `VAULT_CORRUPT` and the
  file is not changed (`access-vault.ts:236-238`).
- Secure backend gate (`access-vault.ts:162-176`): Windows DPAPI and macOS Keychain are accepted.
  On Linux only `gnome_libsecret` and `kwallet*` are accepted. `basic_text` and unknown backends lock
  the vault. There is no plaintext fallback.
- All operations run one at a time through a promise queue (`locked`, `access-vault.ts:179-183`).
- `.codebrain/access-vault*` is in `cb:.gitignore:87`.
- The `ssh-key-path` kind stores only an absolute path to a key file. The key file itself is not
  read or copied (`access-vault.ts:273-280`, UI text in
  `cb:src/components/central/AccessVaultSection.tsx:89`). The path check refuses relative paths,
  UNC paths on Windows, and the characters `\r \n $ % \` " < > |`.
- The `password` and `api-key` kinds are stored but never used to connect. A password host opens an
  interactive terminal where the user types the password (`access-vault.ts:410-412`, UI text
  `AccessVaultSection.tsx:89`).

### 1.3 Validation

- `validateSshEndpoint` (`access-vault.ts:86-95`): hostname is an IP or DNS labels (no SSH options),
  user matches `^[a-z_][a-z0-9_.-]{0,63}$`, port is 1-65535 with default 22.
- `validateSsmTunnel` (`access-vault.ts:109-122`): instance ID `i-` with 8 or 17 hex digits, AWS
  region pattern, profile `[a-zA-Z0-9_.@+-]`, local port 1-65535.
- Input objects with fields that are not permitted are refused (`fields`, `access-vault.ts:65-67`).
  An agent cannot send `allowAgentAccess` (`access-vault.ts:329`).

### 1.4 Agent permission model

- A new host and a new credential start with `allowAgentAccess: false` (`access-vault.ts:307`, `355`).
- `list({ source: "agent" })` returns only hosts and credentials that the user allowed
  (`access-vault.ts:282-290`).
- An agent can add or change a host (`upsertHost`, `access-vault.ts:326-361`). If the agent changes
  the route (hostname, user, port, credential, `useSshConfig` or SSM tunnel), the host loses agent
  access until the user allows it again (`routeUnchanged`, lines 342-345 and 355).
- An agent cannot connect with a `password` credential (`INTERACTIVE_AUTH_REQUIRED`, line 410).
- `openSsh` (`access-vault.ts:440-484`) reads the host, asks `approveAgentConnection` for an agent
  request, reads the host again, and refuses with `ACCESS_CHANGED` when the SHA-256 revision of host
  and credential changed during approval (line 465). Only one request can wait at a time
  (`SSH_BUSY`, line 452).
- In production, `approveAgentConnection` does not show a dialog. It returns
  `host.allowAgentAccess && credential.allowAgentAccess` (`access-vault-runtime.ts:58-59`). The UI
  calls this "bypass" (`AccessVaultSection.tsx:137`). The test "requires a fresh native approval on
  EVERY agent connection" (`cb:electron/main/services/access-vault.test.ts:226`) uses a mock callback.
  So a per-connection dialog exists as a seam, but the shipped build does not use it.

### 1.5 SSH command line

`connection()` (`access-vault.ts:403-438`) builds an argv for the system `ssh`. It never builds a
shell string.

- Isolated by default: `-F none`, `ProxyCommand=none`, `ProxyJump=none`. With `useSshConfig` the
  user's `~/.ssh/config` is used for the alias, identity and jump route, but the stored user and
  port still win.
- Always: `StrictHostKeyChecking=yes`, `PermitLocalCommand=no`, `ForwardAgent=no`, `ForwardX11=no`,
  `ClearAllForwardings=yes`, `ControlMaster=no`, `ControlPath=none`, `CanonicalizeHostname=no`,
  `ConnectTimeout=15`, `ServerAliveInterval=30`, `ServerAliveCountMax=3`, `BatchMode` yes for keys
  and no for passwords.
- Key path credential: the file must exist and must not be a symbolic link. Adds
  `IdentityAgent=none`, `IdentitiesOnly=yes`, `-i <path>` (lines 420-424).
- No credential: only the `ssh-agent` identities. `IdentityFile=none` stops the default key files.
- Ends with `-l <user> -p <port> -- <hostname>`. With SSM the target is `127.0.0.1` on the tunnel
  local port.
- Port forward (`access-vault.ts:441-447`, `466-472`): `-N -T -o ExitOnForwardFailure=yes`, `-L` or
  `-R` with `127.0.0.1:<listen>:127.0.0.1:<target>`. Both ends are loopback only. Password hosts
  are refused.
- Before a forward starts, the runtime runs `ssh -G` with the same argv and refuses the forward if
  the effective config has other or different forwards (`validateForwardConfiguration`,
  `access-vault-runtime.ts:16-26`, `75-82`).
- The binary is the system OpenSSH: `%SystemRoot%\System32\OpenSSH\ssh.exe` on Windows,
  `/usr/bin/ssh` or `/bin/ssh` elsewhere (`access-vault-runtime.ts:39-48`). Codebrain has no SSH
  library dependency. The only related dependency is `@lydell/node-pty` (`cb:package.json:41`).

### 1.6 Terminal panes

- `openSshPane` (`access-vault-runtime.ts:60-97`) starts the argv in a PTY pane with
  `ptyManager.spawn(..., { binary, args })`. The pane config keeps `sshHostId`, an argv signature,
  `sshTunnel` and `ownerPaneId` (line 91). It sends `pane:added` to the UI.
- Reuse: a live pane for the same host, same argv and same owner is returned with `reused: true`.
  A pane of another owner or another argv gives `SSH_IN_USE`. `forceNew` opens a second session
  (lines 62-73).
- An exited SSH pane stays in the pane list until somebody closes it
  (`cb:electron/main/index.ts:257-259`, `cb:packages/mcp/bridge/pane-handlers.js:621-623`).
- Agents type into the SSH pane with `pane_write`. The owner check (`shellWriteGuard`,
  `cb:packages/mcp/bridge/coordination/pane-safety.js:153`) lets only the owner pane write. The
  `interactiveInput` option writes raw input to an owned SSH pane that waits for input without a
  prompt (`pane-handlers.js:505-509`, `584-587`). The code says the owner ID is self-reported and is
  not authentication (`pane-safety.js:151-152`).
- The PTY test proves argv goes to the binary with no shell quoting
  (`cb:electron/main/pty-manager.test.ts:44-50`).

### 1.7 AWS SSM tunnels

- `startSsmTunnel` (`cb:electron/main/services/ssm-tunnel.ts:56-109`) runs
  `aws ssm start-session --document-name AWS-StartPortForwardingSession` with argv, no shell. It
  waits for `Port <n> opened for sessionId` on stdout, with a 25 s limit and retries for
  `TargetNotConnected` (2 s, 5 s).
- Error text from the AWS CLI is mapped to fixed codes (`tunnelError`, lines 40-54): target not
  connected, access denied, expired SSO, profile not found, plugin not found, local port in use. The
  raw CLI output never leaves the main process.
- The AWS CLI path on Windows is `Program Files\Amazon\AWSCLIV2\aws.exe`, and the Session Manager
  Plugin folder is added to `PATH` (lines 8-23).
- `loginAwsSso(profile)` runs `aws sso login --profile <p>` with a 180 s limit (lines 25-35). It
  opens the browser of this computer.
- `stopSsmTunnel` kills the process tree (`taskkill /T /F` on Windows, process group elsewhere)
  (lines 111-120).
- `createSsmTunnelManager` (`cb:electron/main/services/ssm-tunnel-manager.ts:51-165`): one tunnel per
  `instance|region|profile|localPort|remotePort`. The tunnel belongs to the app, not to a pane, so it
  stays up when a pane closes. It restarts in the background with backoff 1, 3, 10, 30, 60 s
  (line 38). A background restart never opens the SSO browser (lines 86-89). Codes such as
  `SSM_ACCESS_DENIED` stop the retries (lines 111-114). A failed port probe does not kill a live
  tunnel (lines 137-142). Two hosts cannot share one local port (lines 129-132). `stopAll` runs on
  `before-quit` (`access-vault-runtime.ts:28-36`).
- `.bat` launcher import (`parseSshLauncher`, `access-vault.ts:124-155`; `importSsmLauncher`,
  lines 363-391): the file is read as data and never run. It must have exactly one `PROFILE` line, one
  `ssm start-session` line in a fixed shape, and `call :tunnel <instance> <region> <port> <name>`
  lines. Each entry updates only one existing host on `127.0.0.1` whose port and label match. It
  never grants agent access.

### 1.8 IPC

- Preload `codeBrainApp.accessVault` (`cb:electron/preload/index.ts:262-271`): `status`, `list`,
  `saveCredential`, `deleteCredential`, `saveHost`, `deleteHost`, `openSsh`, `loginSso`,
  `importSsmLauncher`. Type in `cb:src/types/access-vault.ts:83-93` and
  `cb:src/types/electron.d.ts:552`.
- Main handlers (`cb:electron/main/ipc/register-access-vault.ts:43-99`), channel prefix
  `accessVault:`. Each call checks that the sender is the main window main frame and that the frame
  URL is the exact packaged `index.html` or the exact loopback dev origin and path
  (`trustedRendererUrl`, lines 22-40; check at line 56). Delete needs `confirmed: true`. Errors are
  reduced to `{ ok:false, code, error }` with fixed text (lines 61-66).
- There is no IPC that reads or reveals a secret (test
  `cb:electron/main/ipc/register-access-vault.test.ts:41`).
- Registration: `cb:electron/main/ipc/register-all.ts:56`.

### 1.9 MCP tools for agents

Defined in `cb:packages/mcp/index.js:5254-5313`, wired in `cb:electron/main/services/mcp.ts:39-43` and
`cb:packages/mcp/bridge/access-handlers.js:4-18` (spread at `cb:packages/mcp/bridge.js:861`).

| Tool | Input | Effect |
| --- | --- | --- |
| `access_host_list` | none | Metadata of allowed hosts and credentials. |
| `access_host_save` | `id?`, `label`, `hostname`, `username`, `port?`, `credentialId?`, `useSshConfig?`, `ssmTunnel?` | Adds or changes a host. Cannot grant access. |
| `access_aws_sso_login` | `profile` | Starts `aws sso login` in the browser. Not tied to a stored host. |
| `access_ssh_open` | `hostId`, `callerPaneId?`, `newSession?` | Opens or reuses a visible SSH pane. Returns `paneId`, `interactive`, `reused`, `connectionState`. |
| `access_ssh_tunnel_open` | `hostId`, `callerPaneId?`, `direction`, `listenPort`, `targetPort` | Opens a loopback port forward in a pane. |

- All `access_*` tools are on in a new session, outside the tool groups (`index.js:5390-5398`).
- Errors are fixed text. A native exception never reaches the agent (`access-handlers.js:7-10`).

Other SSH tools, not tied to the vault (`cb:packages/mcp/bridge/remote-spawn-handlers.js`,
`cb:packages/mcp/index.js:4958-5007`):

- `remote_spawn_probe` and `remote_spawn_detect_clis` run `ssh -o BatchMode=yes <alias> ...` with the
  user's own `~/.ssh/config`, for any alias that matches `^[A-Za-z0-9._-]+$`. They do not check the
  vault. `remote_spawn_probe` returns `err.message` of `execFile` (line 102).
- `remote_spawn_parse_ref` parses `ssh://host/path`.

### 1.10 Interface

- Section "SSH e máquinas" in Central: `cb:src/views/home/CentralPage.tsx:7`, `26`, `178`, and a rail
  item at `cb:src/components/shell/NavRail.tsx:406-408`.
- `cb:src/components/central/AccessVaultSection.tsx`: status gate (lines 161-171, 243), host form with
  SSM fields, "Entrar no AWS SSO" button and `useSshConfig` check box (lines 98-159), credential form
  whose secret input is never filled from saved data and is cleared on submit (lines 53-96), `.bat`
  import (lines 200-219), open SSH and then show the pane (lines 221-235, 28-51), delete with inline
  confirmation (lines 186-198), reload on focus and visibility change (lines 171-180). All text is
  hard-coded Portuguese.

### 1.11 Agent skill

`cb:resources/role-skills/cb-ssh-operations/SKILL.md` and its `references/` tell the agent to find the
host with `access_host_list`, never guess hosts, keep `StrictHostKeyChecking`, never use `sshpass`
or a password in argv, and prepare rollback before a change.

The skill says the SSM tunnel "is created when SSH opens and ends with it" (`SKILL.md:20`). The code
keeps the tunnel after the pane closes (`ssm-tunnel-manager.ts:1-12`, `access-vault-runtime.ts:84`).
The skill text is out of date.

### 1.12 Tests that describe the behavior

| File | Cases |
| --- | --- |
| `cb:electron/main/services/access-vault.test.ts` | 28 cases (lines 50-377): encryption round trip with no secret in results, no reset on a changed OS key, no plaintext fallback, sanitized crypto errors, concurrent writes, agent cannot grant access, route change revokes access, approval and revocation during approval, password stays interactive, key path rules, forwards, launcher import. |
| `cb:electron/main/services/access-vault-runtime.test.ts` | `ssh -G` forward check, bypass rule, pane registration, pane reuse and owner rule (lines 13-42). |
| `cb:electron/main/services/ssm-tunnel-manager.test.ts` | Reuse, background restart, no kill on one failed probe, SSO once on explicit connect, no SSO in background, backoff, stop on shutdown, one host per local port (lines 29-103). |
| `cb:electron/main/services/ssm-tunnel.test.ts` | Ready line, argv without shell, fail closed on exit, retry on `TargetNotConnected` (lines 16-33). |
| `cb:electron/main/ipc/register-access-vault.test.ts` | No reveal channel, sender and frame URL checks, delete confirmation, sanitized errors (lines 41-109). |
| `cb:packages/mcp/bridge/access-handlers.test.js` | Tools on at start, metadata only, no native error text, tunnel input validation (lines 7-38). |
| `cb:src/components/central/AccessVaultSection.test.tsx` | 14 UI cases (lines 41-209). |
| `cb:packages/mcp/bridge/pane-write.test.js`, `pane-close.test.js` | SSH pane input and close rules. |

### 1.13 Not SSH

`cb:electron/main/services/command-runner.ts` runs local commands for agents. It removes the SSH
agent and other variables from the child environment (`commandEnvironment`, lines 76-82). It does
not connect to a remote host. It is not part of this port.

`cb:docs/capabilities-audit.md:121` lists a reference app vault that imports `~/.ssh/config` and
turns secrets into terminal variables. Codebrain does not have that (`:206` lists it as a gap).

## 2. What OpenBot has today

| Area | Location | Fact |
| --- | --- | --- |
| Vault store | `ob:src/main/vault-store.ts:15-83` | One encrypted JSON file `openbot-vault-v1.json` (`ob:src/main/application-services.ts:628`, `2035`). Envelope `{ version: 1, record }`. Arrays `logins`, `cards`, `contacts`, `apiKeys`. `apiKeys` has a decoding default (line 73), which is the pattern for a new array. Not SQLite. |
| Vault kinds | `ob:packages/contracts/src/ipc-vault.ts:11` | `login`, `card`, `contact`, `apiKey`. Per-item agent scope `agents` (`vaultItemAllows`, line 28). |
| Secret cipher | `ob:src/main/secret-storage-cipher.ts:43-171` | `safeStorage`, and a fallback to a local key file `secret-storage.key` when the keyring is not available (lines 102-108). Codebrain refuses this case. |
| Vault on joined servers | `ob:src/main/team-api/route-vault.ts:42-101`, `ob:packages/contracts/src/team-protocol/vault-v1.ts` to `vault-v4.ts` | Team API routes with versioned capabilities, admin only (`requireAdmin`, line 101). Web client `ob:src/renderer/src/features/web-client/web-vault.ts`. Mobile `apps/mobile/src/features/servers/screens/server-vault-screen.tsx`. |
| Vault UI | `ob:packages/ui/src/features/vault/VaultPanel.tsx`, `ob:src/renderer/src/features/vault/ServerVaultPanel.tsx`, `vault-port.ts` | Shared SolidJS panel and renderer port. |
| Redaction | `ob:packages/logging/src/index.ts:70-87`, `ob:src/main/vault-service.ts:58` | `registerSecretValue` and `replaceSecretValueGroup("vault", ...)`. The PEM private key pattern is redacted (`ob:packages/logging/src/redaction.test.ts:66`). |
| Agent secrets as files | `ob:src/backend/agent-api-keys.ts:51-334`, `ob:src/backend/openbot-tools.ts:754-790` | API keys are files under `userData/agent-api-keys`. The agent gets a path, never the value. |
| Agent tools | `ob:src/backend/openbot-tools.ts:286`, `ob:src/backend/agent/openbot-tool-router.ts` | OpenBot tool list and router. |
| Terminal | `ob:src/main/agent-terminals.ts:153-305`, `ob:src/main/ipc/terminal-handlers.ts:36-53`, `ob:packages/contracts/src/ipc-endpoints.ts:1078-1084`, `ob:src/renderer/src/features/terminal/AgentTerminalPane.tsx` | One user PTY per agent, in the agent workspace, `@lydell/node-pty` 1.1.0 (`ob:package.json:702`). Main window only. No `serverId`: local only. Agents do not type into it. |
| Approvals | `ob:docs/architecture/structure.md` (State ownership), `AttentionRegistry` | Permission levels Workspace only, Ask first, Full access. |
| Managed skills | `ob:resources/managed-skills/` | `openbot-data`, `openbot-site-hosting`, `openbot-skill-creator`. |
| SSH today | `git grep -i -w ssh` in `src`, `packages`, `scripts` | Only i18n text for server install, redaction tests, and hosting scripts. No SSH host store. |
| License | `ob:package.json:11` | `PolyForm-Noncommercial-1.0.0`. |

Important differences:

- OpenBot agents run their own shell through their provider with `danger-full-access`
  (root `AGENTS.md`, Non-negotiable). An agent can run `ssh` now. The Codebrain permission flags are
  a policy and a hygiene guard, not isolation. Codebrain says the same
  (`cb:resources/role-skills/cb-ssh-operations/references/connection.md:12`).
- OpenBot has no pane that an agent types into. The Codebrain `pane_write` flow has no equivalent.

## 3. Functional requirements

Each requirement has an acceptance criterion (AC). "Host computer" means the computer that runs the
agents: this computer, or the joined server.

### Inventory and credentials

- **RF-01 Store SSH hosts.** The user can add, edit and delete an SSH host with a label, hostname or
  IP, user, port (default 22), optional credential, optional "use local SSH config" mode, and an
  optional SSM tunnel.
  AC: an E2E script adds, edits and deletes a host and reads the list after each step. The list shows
  the change. A restart keeps it.
- **RF-02 Validate endpoints.** Hostname, user, port, instance ID, region, profile and local port use
  the same rules as `cb:access-vault.ts:86-122`. Unknown fields are refused.
  AC: the E2E script sends `-oProxyCommand=x` as hostname, `root;id` as user, port 0 and port 65536,
  and an extra field. Each call fails with a known error code. Nothing is saved.
- **RF-03 Store SSH credentials.** Kinds: key path and password. A secret is write-only. An edit
  with an empty secret keeps the saved value. API keys stay in the existing Vault `apiKey` kind.
  AC: no IPC result, Team API response, tool result, log line or export has the secret. The E2E
  script saves a credential with a known marker value and searches all of these outputs for it.
- **RF-04 Key path rules.** A key path is absolute, is a local file, is not a symbolic link, and has
  none of the refused characters. OpenBot does not read or copy the key file.
  AC: the E2E script tries a relative path, a UNC path, a path with `$`, a symbolic link and a missing
  file. Each one fails. A valid path saves.
- **RF-05 Delete rules.** A credential that a host uses cannot be deleted. Delete needs an explicit
  confirmation in the UI.
  AC: delete of a linked credential fails with `CREDENTIAL_IN_USE`. The UI shows a confirm step.
- **RF-06 Encryption.** Hosts and credentials are encrypted at rest with the OpenBot secret cipher.
  A file that cannot be decrypted is not replaced or reset. The user decides a reset.
  AC: the E2E script corrupts the file. The service reports "unreadable" and the file bytes stay the
  same.

### Agent access

- **RF-07 Off by default.** A new host and a new credential are not available to agents. Only a person
  can allow them, per agent or for all agents (Vault `agents` scope).
  AC: after create, the agent tool list is empty. After the user allows one agent, only that agent
  sees the host.
- **RF-08 Agent edits revoke access.** An agent can add or change a host, but it cannot grant access.
  A route change by an agent removes agent access.
  AC: the E2E script allows a host, changes its hostname through the agent tool, and the host is then
  not available to agents.
- **RF-09 Agent tools.** OpenBot tools `list_ssh_hosts`, `save_ssh_host` and `open_ssh` (names to be
  decided) with metadata only. `open_ssh` returns what the agent needs to connect (see RF-11), never a
  secret.
  AC: the tools are in `ob:src/backend/openbot-tools.ts` and the router. The E2E script calls each
  one and checks the result JSON has no secret field.
- **RF-10 Approval on connect.** An agent connection follows the agent permission level. At Ask
  first it waits for a person in `AttentionRegistry`. At Full access the allowed host connects with no
  card. The service reads the host again after approval and refuses a change (`ACCESS_CHANGED`).
  AC: the E2E script revokes the host while the approval waits. The connection fails.

### Connection

- **RF-11 Hardened OpenSSH argv.** OpenBot builds the argv of section 1.5 for the system OpenSSH,
  never a shell string. Host key check stays `StrictHostKeyChecking=yes`. A password credential is
  never passed to a process.
  AC: the E2E script connects to a test `sshd` with a key, and fails against a host whose key is not in
  `known_hosts`.
- **RF-12 Agent connection path.** Decide one (see Q-02): (a) the tool returns the argv and the agent
  runs it in its own shell with `BatchMode=yes`; or (b) the host computer runs the command and
  returns bounded output; or (c) both.
  AC: an agent in a dev instance runs `uname -a` on the test host through the chosen path.
- **RF-13 User terminal.** The user can open an SSH session for a host in a visible terminal. A
  password host is interactive. The user types the password.
  AC: on the desktop, "Open SSH" starts a terminal that shows the remote prompt.
- **RF-14 Port forwards.** Local and remote forwards bind to `127.0.0.1` on both ends. Password hosts
  are refused. `ssh -G` must show only the requested forward.
  AC: the E2E script opens a local forward to a test HTTP server on the host and reads it. An extra
  `LocalForward` in the config makes the call fail with `SSH_UNSAFE_FORWARD`.
- **RF-15 One session per host and owner.** A second open request reuses a live session, or opens a
  new one when asked. Exited sessions stay visible until closed.
  AC: two open calls return the same session ID with `reused: true`. A call with `newSession` returns
  another ID.

### AWS SSM

- **RF-16 SSM tunnel.** A host with an SSM config starts or reuses an app-owned tunnel before SSH.
  The tunnel restarts with backoff, never opens SSO in the background, and stops at app quit.
  AC: the E2E script uses a fake `aws` binary on `PATH` that prints the ready line and exits on cue.
  The tunnel restarts. At quit no child process is left.
- **RF-17 SSO login.** The user can start `aws sso login` for a profile that a stored host uses.
  AC: the call starts the CLI with argv `sso login --profile <p>` and no shell.
- **RF-18 Launcher import.** The user can import a `.bat` launcher as data. It updates only matching
  loopback hosts and never grants agent access.
  AC: the E2E script imports a sample file and checks the counts of imported and skipped entries.

### Joined servers and clients

- **RF-19 Remote management.** Host and credential management works on a joined server through the
  Team API, for owners and admins, gated by a new optional capability.
  AC: `scripts/team-api-routes-e2e.ts` (or a new sibling) calls each route. A host without the
  capability hides the UI.
- **RF-20 Web client and mobile.** The web client shows the same SSH section. Mobile shows the host
  list, add, edit, delete and agent access in Server settings. The terminal is not on mobile.
  AC: each client lists, adds and deletes a host on a dev host.

## 4. Non-functional requirements and constraints

- **NF-01 Trust boundary.** New IPC goes through `packages/contracts/src/ipc-endpoints.ts`, a
  `src/main/ipc/ssh-access-handlers.ts` registrar with decoded payloads, a `bridgeGroup` in the
  preload with decoders in `src/preload/ssh-access-decoding.ts`, and the preview mock. Terminal-type
  calls use `authorizedHandler` with the main renderer check, as `ob:src/main/ipc/terminal-handlers.ts:40-42`
  does. There is no reveal endpoint. Rule: root `AGENTS.md` Non-negotiable, `ob:src/main/AGENTS.md`
  Trust boundary, `ob:src/main/ipc/AGENTS.md`, `ob:src/preload/AGENTS.md`. Vitest is permitted for the
  sender check and the preload decoding.
- **NF-02 Secret redaction.** Each saved password goes into `replaceSecretValueGroup`, as the Vault does
  (`ob:src/main/vault-service.ts:58`). Errors from `ssh`, `aws` and the OS keyring are mapped to fixed
  codes. Raw output of a failed connect is not logged. Diagnostics and exports have no secret. Rule:
  root `AGENTS.md` Non-negotiable, `ob:docs/architecture/change-rules.md` rule 10. Vitest is permitted.
- **NF-03 Data and migrations.** Option A (recommended, Q-01): new arrays in the Vault record or a
  separate encrypted JSON file with the `VaultStore` pattern. No SQLite change. A downgrade must not
  drop the data (see R-03). Option B: a new SQLite table. Then the rules of `ob:src/backend/AGENTS.md`
  apply: a new contiguous migration (next file after `0074-channel-work-indexes.ts`), the schema
  history entry, data-preservation fixtures for each released schema, and rollback, retry, downgrade
  and integrity coverage. Secrets stay encrypted with the secret cipher either way.
- **NF-04 Joined servers.** The SSH process runs on the host computer, because the host network, key
  files and `known_hosts` are there. Ship in one change: a Team API route
  `ob:src/main/team-api/route-ssh-access.ts` with `requireAdmin`, a new optional capability at the end of
  `TEAM_CAPABILITY_REGISTRY` with `V10`, the `remote` branch of each IPC handler, the web client and
  mobile. Parts that stay local need a reason in the PR:
  - The interactive user terminal: the current terminal group has no remote path
    (`ob:packages/contracts/src/ipc-endpoints.ts:1078-1084`, no `serverId`). Streaming a PTY over the
    Team API is a new protocol feature. **[Not confirmed]** that no PTY stream exists in the Team API;
    searched `ob:packages/contracts/src/team-protocol/current.ts` for "terminal" only.
  - AWS SSO login opens a browser on the host computer. On a VPS nobody can finish it.
  - `.bat` import reads a local file. The client can read it and send the text to the host route.
  Rule: root `AGENTS.md` Joined servers, `ob:packages/contracts/AGENTS.md`.
- **NF-05 Effect 4.** The service uses `Effect.fn`, `Context.Service`, `Schema.TaggedError`, a
  `Semaphore` for writes (as `ob:src/main/vault-store.ts:102`), and `Effect.tryPromise` at process and
  file adapters. SSM tunnel children are tied to finalizers and to a teardown entry with an explicit
  ordinal in `ob:src/main/application-services.ts` (as `agentTerminals: 20.75`, line 652). Rule: root
  `AGENTS.md` Effect, `ob:src/main/AGENTS.md` Ownership and lifecycle.
- **NF-06 Interface text.** All Codebrain Portuguese text becomes `@openbot/i18n` keys. Main errors use
  `sourceText(key)`. Shared UI uses `useText()`. Rule: root `AGENTS.md` Interface text,
  `ob:docs/i18n.md`.
- **NF-07 No comments.** The Codebrain code has many comments. The port has none. The reasons go to
  the PR and to `docs/`. Rule: root `AGENTS.md` Comments.
- **NF-08 Tests.** E2E scripts under `scripts/` that drive the real service and write a JSON report
  under `.openbot-build/`, such as `scripts/ssh-access-e2e.ts` with a local `sshd` and a fake `aws`.
  Vitest only for the trust boundary, redaction and a migration (if option B). The Codebrain unit tests
  become E2E checks or are dropped. Rule: root `AGENTS.md` Tests.
- **NF-09 License.** Keep PolyForm Noncommercial 1.0.0. The recommended design uses the system
  OpenSSH and the AWS CLI as external programs, so it adds no dependency. If an SSH library is chosen:
  `ssh2` 1.17.0 is MIT (npm registry metadata, read on 2026-12-04). Its dependencies are `asn1` and
  `bcrypt-pbkdf`, with optional `cpu-features` and `nan`. **[Not confirmed]** the licenses of these
  four; only the `ssh2` registry entry was read. `ssh2` also has an install script, which is a native
  build risk. Rule: root `AGENTS.md` Non-negotiable.
- **NF-10 Shared UI.** The SSH panel goes in `packages/ui/src/features/vault/` or a new
  `packages/ui/src/features/ssh-access/` with typed props. The renderer adapter calls a
  `ssh-access-port.ts`. No phone layout in desktop or web. Rule: `ob:packages/ui/AGENTS.md`, root
  `AGENTS.md` Phone screens.
- **NF-11 Privacy.** SSH and SSM connect from the host computer to hosts that the user names. Update
  `PRIVACY.md` if review decides this is new outbound data. **[Not confirmed]** whether `PRIVACY.md`
  already covers commands that agents run; not searched.
- **NF-12 Release notes.** Each PR adds `changelog.d/<branch>.md`, and
  `apps/mobile/changelog.d/<branch>.md` for the mobile part. The notes say that a joined server must
  also be on the new version.

## 5. Map from Codebrain to OpenBot

| Codebrain | OpenBot target | Note |
| --- | --- | --- |
| `cb:src/types/access-vault.ts` | `ob:packages/contracts/src/ipc-ssh-access.ts` (types, limits, validation) and a team-protocol codec file `ssh-access-v1.ts` | Validation beside the contract, change rule 2. |
| `cb:electron/main/services/access-vault.ts` (store, crypto) | `ob:src/main/ssh-access/ssh-access-store.ts` on `SecretCipher` and `writeJsonFileAtomically`, or new arrays in `ob:src/main/vault-store.ts` | Do not port the Codebrain crypto: OpenBot has a cipher. |
| `access-vault.ts` (validation, permission, argv) | `ob:src/main/ssh-access/ssh-access-service.ts`, `ssh-command.ts` | Effect service. |
| `cb:electron/main/services/access-vault-runtime.ts` (`openSshPane`, `ssh -G`) | `ob:src/main/ssh-access/ssh-sessions.ts` on `@lydell/node-pty`, beside `ob:src/main/agent-terminals.ts` | OpenBot terminals are per agent today. |
| `ssm-tunnel.ts`, `ssm-tunnel-manager.ts` | `ob:src/main/ssh-access/ssm-tunnel.ts`, `ssm-tunnels.ts` | Teardown with ordinal. |
| `cb:electron/main/ipc/register-access-vault.ts` | `ob:src/main/ipc/ssh-access-handlers.ts` and an `sshAccess` group in `ipc-endpoints.ts` | The trusted URL check is already in `ob:src/main/trusted-ipc.ts`. |
| `cb:electron/preload/index.ts:262-271` | `bridgeGroup(IPC_ENDPOINTS.sshAccess, ...)` and `ob:src/preload/ssh-access-decoding.ts` | |
| none | `ob:src/main/team-api/route-ssh-access.ts`, capability `ssh-access-v1` | New. |
| `cb:packages/mcp/index.js:5254-5313`, `cb:electron/main/services/mcp.ts:39-43` | `ob:src/backend/openbot-tools.ts`, `ob:src/backend/agent/openbot-tool-router.ts`, tool guidance | OpenBot tools, not a separate MCP server. |
| `cb:packages/mcp/bridge/pane-handlers.js` (`pane_write` to SSH pane), `pane-safety.js` | **No equivalent.** | OpenBot agents do not type into terminals. See RF-12. |
| `cb:packages/mcp/bridge/remote-spawn-handlers.js` | **Not ported** (recommended) | Not tied to the vault. An agent can run `ssh` in its shell. |
| `cb:src/components/central/AccessVaultSection.tsx`, `CentralPage.tsx`, `NavRail.tsx` | `ob:packages/ui/src/features/ssh-access/SshAccessPanel.tsx`, renderer adapter in `ob:src/renderer/src/features/ssh-access/`, an entry in Server settings next to Vault | React to SolidJS rewrite. |
| none | `ob:src/renderer/src/features/web-client/web-ssh-access.ts`, mobile screens in `apps/mobile/src/features/servers/` | New. |
| `cb:resources/role-skills/cb-ssh-operations/` | `ob:resources/managed-skills/openbot-ssh/` or tool guidance text | Fix the SSM tunnel text (section 1.11). |
| `cb:electron/main/services/command-runner.ts` | **Not ported** | Not SSH. |
| Codebrain unit tests | `ob:scripts/ssh-access-e2e.ts`, `ob:scripts/team-api-routes-e2e.ts` additions, Vitest for IPC sender and redaction only | |

## 6. Risks

- **R-01 Isolation claim.** Agents have full shell access, so they can read a key file that a host
  points to, or run `ssh` without OpenBot. Agent access flags are guidance, not a security boundary.
  The UI and docs must not claim more.
- **R-02 Weaker keyring rule.** OpenBot falls back to a key file when the keyring is not available
  (`ob:src/main/secret-storage-cipher.ts:102-108`). Codebrain locks instead. Using the OpenBot cipher
  keeps one rule in the app but stores SSH passwords under that fallback on such Linux systems.
- **R-03 Downgrade data loss.** If SSH data goes into the Vault record, an older release can decode the
  record and write it back without the new arrays. **[Not confirmed]** how Effect 4 `Schema.Struct`
  in `ob:src/main/vault-store.ts` treats unknown keys on decode and encode; the decoder options were not
  read. A separate file avoids this risk.
- **R-04 No per-connection dialog in Codebrain.** The shipped Codebrain build connects with no prompt
  after the first grant (`cb:access-vault-runtime.ts:58-59`). Mapping to OpenBot permission levels
  changes that behavior at Ask first.
- **R-05 Ungated tools in Codebrain.** `access_aws_sso_login` takes any profile, and `remote_spawn_*`
  use any alias. A direct port would keep these gaps.
- **R-06 Platform paths.** The SSH and AWS binary paths are fixed per OS. A Linux VPS server, macOS
  with Homebrew `ssh`, and Windows without the OpenSSH feature need tests.
- **R-07 Protocol space.** A new capability must go at the end of the registry with `V10`. Protocol 9
  and older lists are full (`ob:packages/contracts/AGENTS.md`).
- **R-08 Upstream drift.** This is a fork. A large new feature in shared files (`ipc-endpoints.ts`,
  `openbot-tools.ts`, `application-services.ts`) can conflict with upstream merges.

## 7. Open questions

Each question has a recommendation.

- **Q-01 Storage.** Vault record, separate encrypted file, or SQLite table? Recommendation: a separate
  encrypted JSON file with the `VaultStore` pattern (no migration, no downgrade loss, same cipher and
  redaction). The brief expected a SQLite table; the existing Vault is not SQLite.
- **Q-02 Agent connection path (RF-12).** Recommendation: (a) return a hardened argv and the key path,
  and the agent runs it in its own shell. It fits how OpenBot agents work and needs no new process
  owner. Add (b) later only if agents need password hosts, which they cannot use anyway.
- **Q-03 Keyring rule (R-02).** Use the OpenBot fallback, or lock SSH data when the keyring is basic?
  Recommendation: use the OpenBot cipher for consistency, and show the fallback state in the panel.
- **Q-04 Password credentials.** Codebrain stores passwords that nothing uses. Keep the kind?
  Recommendation: keep it only as a Vault `login` link, or drop it. Do not add a new unused secret.
- **Q-05 SSM scope.** Port SSM tunnels and the `.bat` import in the first release? Recommendation: a
  later PR. They are Windows and AWS specific.
- **Q-06 Terminal on joined servers.** Accept "local only" for the user SSH terminal, with the reason
  in NF-04? Recommendation: yes for the first release.
- **Q-07 Language of this document.** It follows the repository rule (Simplified Technical English).
  Tell if a Portuguese copy is needed.

## 8. Proposed pull requests

1. **Contracts and store.** `ipc-ssh-access.ts` types and validation, the store (per Q-01), the
   Effect service with CRUD and permissions, redaction, i18n keys for errors. E2E: CRUD, validation,
   corruption, no secret in outputs.
2. **Desktop IPC and UI.** `sshAccess` IPC group, preload decoders, preview mock, shared SolidJS panel,
   Server settings entry. Vitest for the sender check and decoders. Storybook story.
3. **Connection and user terminal.** Argv builder, `known_hosts` rules, user SSH terminal, port
   forwards with the `ssh -G` check. E2E against a local `sshd`.
4. **Agent tools.** OpenBot tools, router, permission level and approval, managed skill or guidance.
   E2E with a dev agent on the test host.
5. **Joined servers.** Team API route and capability, `remote` IPC branches, web client, mobile
   screens. Team API E2E.
6. **AWS SSM (optional).** Tunnel manager, SSO login, launcher import, teardown. E2E with a fake `aws`.

Each PR has release notes, focused checks only, and the list of surfaces it touches.

## 9. What was not checked

- No code was run in either repository. All facts come from reading the source.
- Codebrain behavior on macOS and Linux was not checked.
- The release tags of this fork were not available locally (`git tag --list "v*"` is empty), so it is
  not known whether migration `0074` is released.
- The transitive licenses of `ssh2` (NF-09) and the Effect 4 decoder options (R-03) are not confirmed.
