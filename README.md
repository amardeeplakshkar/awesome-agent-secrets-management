# 🔐 Awesome Agent Secrets Management

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/amardeeplakshkar/awesome-agent-secrets-management/pulls) [![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg)](https://github.com/amardeeplakshkar/awesome-agent-secrets-management/blob/main/LICENSE) [![Entries](https://img.shields.io/badge/Entries-42-blue.svg)](https://github.com/amardeeplakshkar/awesome-agent-secrets-management)

A curated list of 42 agent secrets management tools - Infisical, Agent Vault, OneCLI, HashiCorp Vault and more vaults, brokers, secrets platforms and scanners that keep API keys out of AI agents. Every entry is verified before listing.

## Why This List

AI agents need API keys to do useful work, but a long-lived key in a prompt, .env file or agent memory is a key that can leak. This list keeps it simple: 42 agent secrets management tools, covering agent vaults and brokers, secrets platforms, encryption, sync and agent-safe config tools, and secret scanners. General password managers for people do not fit this list. Each entry is one line: name, what it does, and link.

## Contents

- [Agent Vaults and Brokers (19)](#agent-vaults-and-brokers)
- [Secrets Platforms (13)](#secrets-platforms)
- [Encryption, Sync and Agent-Safe Config (6)](#encryption-sync-and-agent-safe-config)
- [Secret Scanning Tools (4)](#secret-scanning-tools)
- [Related Lists](#related-lists)
- [Contributing](#contributing)
- [License](#license)

## Agent Vaults and Brokers

| Tool | What it does |
| --- | --- |
| [Infisical Agent Vault](https://infisical.com/docs/documentation/platform/agent-vault/overview) | Credential proxy that attaches real credentials to agent requests so agents never see them. |
| [OneCLI](https://github.com/onecli/onecli) | Open-source credential gateway that injects API keys at request time so agents never hold them. |
| [Akeyless](https://www.akeyless.io) | Secrets management platform for machines and AI agents that brokers access without exposing credentials. |
| [Keyfence](https://github.com/aminueza/Keyfence) | MIT local proxy that blocks, redacts or placeholder-swaps API keys and secrets before coding-agent requests reach LLM APIs. |
| [QBit Vault](https://github.com/qbitdevz/qbit-vault) | Local secrets broker for coding agents with an encrypted vault, MCP and native approval dialogs. |
| [kv](https://github.com/DFanso/key-vault-for-llm) | Local secrets broker that lets coding agents use API keys and database passwords by handle, without seeing the values. |
| [AWS IAM Credential Broker](https://docs.aws.amazon.com/IAM/latest/UserGuide/credential-broker-concepts.html) | AWS broker in public preview that gives agents and workloads short-lived OAuth tokens and API keys for external systems, so they never hold long-lived secrets. |
| [AWS Credential Daemon](https://github.com/aws/credential-daemon) | Open-source local daemon in preview that seals AWS and third-party secrets in your machine keystore and vends short-lived credentials to the CLI, SDKs and agents. |
| [aquaman](https://github.com/tech4242/aquaman) | Local credential broker that injects API keys from your own vault at request time so agents never hold them. |
| [Gazebo](https://gazebohq.com/) | Credential broker that gives each AI agent its own scoped identity and token for your API keys, with audit logs and revocation. |
| [Onshore](https://github.com/Onshore-HQ/onshore) | Open-source data residency vault whose free AI gateway swaps personal data for placeholders before prompts reach a model. |
| [Wundervault](https://www.wundervault.com/releases/1-0) | Broker that lets agents use secrets without holding them, with API, SSH, payment and signing support. |
| [trstctl](https://github.com/ctlplne/trstctl) | Verifies an agent's workload identity and checks the requested scopes before issuing a short-lived X.509 certificate. |
| [Cloak](https://cloakkey.pages.dev/) | Windows vault and local proxy that replace API keys in supported AI app configurations with references. |
| [PrivateBrain](https://crystalbrain.ai/privatebrain) | Free credential relay that lets AI agents call APIs by secret name without ever holding the key, with host limits and read-only mode, 100 free calls a day. |
| [passbox](https://github.com/gabrielkoerich/passbox) | Free open-source password manager for AI agents where a Touch ID fingerprint releases one secret into one process, never into the agent, with age encryption and MCP. |
| [Kylrix](https://github.com/Kylrix/kylrix) | Local-first encrypted vault and MCP server that lets agents use secrets by reference without exposing raw values in prompts. |
| [Liso](https://github.com/Liso-Vault/liso) | Free open-source vault with a 51-tool MCP server that lets coding agents use secrets without seeing them, with scoped agent tokens and a hash-chained audit log, self-host free on Cloudflare. |
| [CredsForDevs](https://github.com/oleksandrdubyna88/dew_flow_creds_for_devs) | Free open-source MIT credential vault in VS Code with a broker that lets AI agents run SSH, database and VPN actions without ever receiving the secret |

## Secrets Platforms

| Tool | What it does |
| --- | --- |
| [Infisical](https://github.com/Infisical/infisical) | Open-source platform for secrets, certificates, access and AI agent access. |
| [HashiCorp Vault](https://github.com/hashicorp/vault) | Secrets management tool with secure storage, dynamic secrets and privileged access control. |
| [OpenBao](https://github.com/openbao/openbao) | Open-source secrets manager for storing and distributing secrets, certificates and keys. |
| [Doppler](https://github.com/DopplerHQ/cli) | Secrets and configuration platform with a CLI that injects secrets into applications. |
| [1Password Connect](https://github.com/1Password/connect) | Server and CLI that give applications and infrastructure access to 1Password secrets. |
| [Keeper Secrets Manager](https://github.com/Keeper-Security/secrets-manager) | Zero-knowledge platform for infrastructure secrets with machine and CI/CD access. |
| [CyberArk Conjur](https://github.com/cyberark/conjur) | Secrets manager for privileged users and machine identities in applications and infrastructure. |
| [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/auth-and-access_iam-policies.html) | AWS service that stores secrets and controls retrieval by applications and IAM roles. |
| [Azure Key Vault](https://docs.microsoft.com/azure/key-vault/general/overview) | Azure service to store and control access to tokens, passwords, certificates and API keys. |
| [Google Secret Manager](https://cloud.google.com/security/products/secret-manager) | Google Cloud service to store, manage and access API keys, passwords and certificates. |
| [Dopbase](https://github.com/dophq/dopbase) | Self-hosted open-source secrets manager that gives AI coding agents a scoped token for only the secrets you grant. |
| [Bitwarden Secrets Manager](https://bitwarden.com/products/secrets-manager/) | End-to-end encrypted secrets platform that injects scoped, expiring credentials into coding agent and CI processes. |
| [DigitalOcean Secrets Manager](https://www.digitalocean.com/products/secrets) | Cloud secrets manager with a free monthly allowance of 25 secret-months and 100,000 retrievals, and read-only agent tokens scoped to secret:read, card on file required. |

## Encryption, Sync and Agent-Safe Config

| Tool | What it does |
| --- | --- |
| [External Secrets Operator](https://github.com/external-secrets/external-secrets) | Kubernetes operator that syncs external secret stores into Kubernetes Secrets. |
| [Sealed Secrets](https://github.com/bitnami/sealed-secrets) | Kubernetes tool for one-way encrypted Secrets that are safe to store in Git. |
| [SOPS](https://github.com/getsops/sops) | Editor for encrypted secret files in YAML, JSON and ENV formats using KMS, age or PGP. |
| [Varlock](https://github.com/dmno-dev/varlock) | AI-safe .env tool where agents read a schema while secrets load from vault backends. |
| [agent-secrets](https://github.com/joelhooks/agent-secrets) | Portable credential manager for AI agents with age encryption, session-scoped leases, audit log and killswitch. |
| [dotenvx](https://dotenvx.com) | Free open-source CLI from the creator of dotenv that encrypts .env files so secrets can be committed to git and injected at runtime, with the key in the OS keychain. |

## Secret Scanning Tools

| Tool | What it does |
| --- | --- |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | Scanner that detects passwords, API keys and tokens in Git repositories and files. |
| [TruffleHog](https://github.com/trufflesecurity/trufflehog) | Scanner that finds, verifies and analyses leaked credentials in code and systems. |
| [detect-secrets](https://github.com/Yelp/detect-secrets) | Tool that detects and prevents secrets in code with baselines and pre-commit hooks. |
| [agent-guard](https://github.com/LostBee/agent-guard) | Offline zero-dependency CLI that finds and fixes plaintext secrets leaked in AI coding agent configs, MCP files and shell history. |

## Related Lists

- [Awesome AI Agents](https://github.com/amardeeplakshkar/awesome-ai-agents) - AI coding agents that plan, build, test and ship code
- [Awesome Remote Coding Agents](https://github.com/amardeeplakshkar/awesome-remote-coding-agents) - control Claude Code, Codex and Cursor from your phone
- [Awesome Claude Code Agent Skills](https://github.com/amardeeplakshkar/awesome-claude-code-agent-skills) - agent skills for Claude Code, Codex and Cursor
- [Awesome Free LLM APIs](https://github.com/amardeeplakshkar/awesome-free-llm-apis) - permanently free LLM APIs
- [Awesome Run LLMs Locally](https://github.com/amardeeplakshkar/awesome-run-llms-locally) - local LLM tools to run on your own hardware
- [Awesome Local AI Coworkers](https://github.com/amardeeplakshkar/awesome-local-ai-coworkers) - local AI coworkers that run on your own machine
- [Awesome Long-Running AI Agents](https://github.com/amardeeplakshkar/awesome-long-running-ai-agents) - persistent agents that keep working for hours or days
- [Awesome Cursor Coding Plugins](https://github.com/amardeeplakshkar/awesome-cursor-coding-plugins) - Cursor plugins for AI coding agents
- [Awesome Free Dev Tools](https://github.com/amardeeplakshkar/awesome-free-dev-tools) - free developer tools with no credit card required
- [Awesome Generative UI for Agents](https://github.com/amardeeplakshkar/awesome-generative-ui-for-agents) - tools that let agents stream live interfaces

## Contributing

Contributions are welcome. Please add one clean line per entry, use a real link that loads, and keep descriptions short. Use hyphen - instead of em dash. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[CC0-1.0](LICENSE)
