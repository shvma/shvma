# Shamil Ichakaev

I work in AI and infrastructure security. I build testbeds for MCP servers and coding agents to find out which controls hold up in practice. My work in production infrastructure covers DLP, NGFW, PKI, and SIEM.

## OpenWitness

[OpenWitness](https://github.com/shvma/openwitness) produces signed evidence for MCP tool releases. It runs a declared scenario, checks selected resource state through a separate observer, and binds the results to the tested artifact. A verifier applies the deployer's policy and returns `allow`, `deny`, or `review`.

The local demo uses synthetic data. It allows the baseline, denies an unexpected access-list change, and returns `review` when observations are missing.

[Run the demo](https://github.com/shvma/openwitness#quickstart) · [Platform](https://github.com/shvma/openwitness/blob/main/projects/openwitness/docs/platform.md) · [Python SDK](https://github.com/shvma/openwitness/blob/main/projects/openwitness/docs/sdk.md) · [Kubernetes admission](https://github.com/shvma/openwitness/blob/main/projects/openwitness/docs/kubernetes.md)

## Upstream contributions

- **OpenShell Go SDK · OIDC.** I added refresh-token support to `Login` so it can renew expired access tokens without prompting the user ([#48, merged](https://github.com/ai-openshell/sdk-go/pull/48)). I extended token renewal to `gateway.NewClient` ([#87, merged](https://github.com/ai-openshell/sdk-go/pull/87)). Both are tracked in [OpenShell #4514](https://github.com/ai-openshell/openshell/issues/4514).
- **OpenShell Go SDK · Secrets.** I added `Secrets().List` and `Secrets().ListAll` to list secret metadata in a workspace, with label filters and pagination ([#121, merged](https://github.com/ai-openshell/sdk-go/pull/121)).
- **OpenShell Go SDK · Sandboxes.** I added support for updating stopped sandboxes ([#116, merged](https://github.com/ai-openshell/sdk-go/pull/116)) and fixed a cleanup call that prevented the sandbox exec smoke test from compiling with `-tags=integration` ([#114, merged](https://github.com/ai-openshell/sdk-go/pull/114))).
- **OpenShell Go SDK · Rootfs staging.** I added `client.SandboxRootfsTarStaging()` so callers can request an upload path and a single-use token before creating a sandbox from a rootfs archive ([#125, merged](https://github.com/ai-openshell/sdk-go/pull/125)).
- **OpenShell · Homebrew uninstall.** I documented how to remove the gateway database, private keys, and logs on macOS, with a separate cleanup step for users who want to delete their data ([#6746, merged](https://github.com/ai-openshell/openshell/pull/6746)).
- **OpenShell · offline policy lint.** I tested 11 policy cases during [review of #5358](https://github.com/ai-openshell/openshell/pull/5358#pullrequestreview-5878718766), the implementation for [#4035](https://github.com/ai-openshell/openshell/issues/4035). I proposed stable conflict diagnostics and a test comparing the CLI and gateway. The maintainers accepted my report [#5882](https://github.com/ai-openshell/openshell/issues/5882), and `ericcurtin` opened [#6066](https://github.com/ai-openshell/openshell/pull/6066) to address it.
- **OpenAPPA · Google Drive.** I reported that the Google Drive tool contract could let internal data reach an externally shared file or folder ([#747](https://github.com/archestra-ai/OpenAPPA/issues/747)). During review, I identified additional sharing and argument-validation cases that a maintainer addressed in the [merged fix #750](https://github.com/archestra-ai/OpenAPPA/pull/750).

## Security testbeds and tools

- **[MCP server misbehaviour matrix](https://github.com/shvma/mcp-server-misbehaviour-matrix).** Seven behaviours across six configurations, with outcomes measured from target state. The testbed uses agentgateway, OPA, Keycloak, PostgREST with row-level security, and a typed adapter. Token exchange with per-user rights at the target API stopped cross-user reads, unintended writes, and token replay in the lab. Call arguments could still reach an external receiver under every configuration. The token exchange setup added [0.25 ms median latency on localhost](https://github.com/shvma/mcp-server-misbehaviour-matrix/blob/main/results/cost.md), within run-to-run variation.
- **[Claude Code and Codex baseline](https://github.com/shvma/claude-codex-baseline).** A 22-rule baseline with generated Jamf and Intune profiles, a checker for the effective policy, and a release gate with probes for eight rules.
- **[Coding-agent sandbox matrix](https://github.com/shvma/coding-agent-sandbox-matrix).** A testbed for standalone Anthropic sandbox-runtime and the OpenShell Docker driver using synthetic data and local receivers. The results inform a laptop pilot and separate environments for autonomous tasks and CI.
- **[OpenAPPA contract linter](https://github.com/shvma/ifc-contract-linter).** Static checks for tool contracts and replay fixtures for the Google Drive case reported upstream.

## Contact

[Telegram](https://t.me/shamqa)
