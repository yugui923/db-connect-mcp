# DevContainer requirements

| ID        | Area         | Requirement                                                                                                                                                      |
| --------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DEV-001` | Environment  | Ubuntu 24.04 runs as `vscode` with the project at `/workspace`.                                                                                                  |
| `DEV-002` | Network      | The container uses host networking.                                                                                                                              |
| `DEV-003` | Limits       | 12 GiB RAM, 12 GiB additional swap (24 GiB combined), 6 CPU cores, 4,096 PIDs, and 4 GiB shared memory.                                                          |
| `DEV-004` | Mounts       | The workspace and separate Claude/Codex state volumes are mounted; the Docker socket is not.                                                                     |
| `DEV-005` | Runtimes     | mise provides Python 3.14 and Node 24 globally and for the project; Checksum-pinned uv 0.13.7 and npm enforce seven-day release cooldowns.                                              |
| `DEV-006` | Tooling      | Common build, Git/GitHub, database-client, shell, inspection (including ripgrep), formatting, linting, typing, testing, and secret-scanning tools are installed. |
| `DEV-007` | Agents       | Claude Code and OpenAI Codex are installed through SFW-gated npm packages.                                                                                       |
| `DEV-008` | Lifecycle    | Only audited service and post-create setup runs automatically; project dependencies are not installed.                                                           |
| `DEV-009` | Databases    | PostgreSQL, MySQL, ClickHouse, and localhost SSH forwarding start automatically, use the test-suite host aliases, and pass container health checks.              |
| `DEV-010` | Supply chain | SFW gates npm and Python package installations; APT and ClickHouse packages use signed repositories and the seven-day cooldown.                                  |
