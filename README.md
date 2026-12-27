# snipe

Logging into a server and reconfiguring it are two separate grants.

> **Not released yet.** The source code, documentation and signed release archives will be published in this repository with v0.1.0. To be notified, choose **Watch → Custom → Releases**.

A provisioning tool usually runs with the rights of whoever can log in and use sudo, and the playbook it sends passes through that account on the way. Whoever holds the login, or a script running under it, can read the playbook and its secrets, or swap it for another. snipe keeps the two grants apart. Each host keeps its own list of signing keys in `/etc/snipe/authorized_keys`, independent of SSH's `authorized_keys`, and its agent runs as root only what one of those keys signed.

**The signature binds a playbook to one host, one run and a short expiry.** It names the host key the controller verified when it connected, so an archive signed for one host is refused on another. It expires after 15 minutes by default, and the agent checks it before anything is extracted.

**The login user carries the playbook without reading it.** The archive is sealed to the host key, whose private half only root on the host can read, so the account that stages it sees its size and nothing else. What comes back is signed with the same key: a forged, replayed or missing answer is reported as unauthenticated, never as success.

![The path of a playbook: signed and sealed on the controller, carried unread by the SSH login user, verified and opened by the agent as root, and answered with a signature](docs/images/01-trust-boundary.svg)

## One controller, one agent, SSH and nothing else

The controller runs on your machine, on Linux or macOS. It assembles a playbook from YAML or from Go, signs and seals it, copies it with `scp`, and runs the agent through `sudo`, under an entry that allows that one binary and nothing else. The agent is a single static binary on the host. Nothing listens on a port, no daemon stays behind, and the host needs no Python. If the connection drops, the run goes on, and you reattach to it later.

## Where it stops

- **One host per invocation.** No inventory and no parallel runs; a fleet is your loop.
- **No rollback.** Actions are idempotent, but a playbook that fails partway leaves the host partway. Recovery is forward.
- **Remote hosts run systemd Linux:** Debian and Ubuntu with `apt`, Fedora and RHEL with `dnf` or `yum`. A playbook that needs another package manager or init system is refused before its first action. On macOS, snipe runs playbooks on the local machine only.
- **The sudoers entry must name the agent alone.** A login user with `NOPASSWD: ALL` can write the key store directly, and none of the above holds.
- **Root on the host is trusted with everything.** snipe protects the playbook from the login user and the network, not from the host's own root.

## What v0.1.0 brings

- **YAML playbooks**, applied to a host with `snipe apply` or run on the local machine with `snipe local`, and a Go API for building them in code, not yet frozen.
- **Packages, files, services and commands:** `apt`, `dnf` and `yum`; file content, uploads, templates, symlinks and directories; systemd services started, enabled and masked; commands and scripts with `only_if`, `unless` and `run_as`.
- **`pre:` and `post:` phases** that run on the controller, before packaging and after the remote run succeeded: build an artefact, fetch a secret, send a notification.
- **Signed key management.** Signing keys are added, revoked and rotated by signed operations. The first key arrives through a window the operator opens by hand and that closes itself, or on first boot through a cloud-init fragment, with no window at all.
- **Detach and reattach:** `snipe status`, `snipe attach --follow` and `snipe stop` for a run that outlived its connection.
- **An audit log** of every run on the host, which the login user cannot switch off.
- **Signed, reproducible releases**, with the agent built for Linux on amd64 and arm64 and verifiable against a published release key. They are built and signed on the maintainer's machine; no hosted CI builds or signs them.

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
