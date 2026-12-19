<p align="center">
  <img src="logo.png" alt="AgentDesk logo" width="512" />
  <br />
  <!-- repo-tagline:start -->
  <strong>🖥️ Interactive dashboard for launching and managing OpenCode agents ⚡</strong>
  <!-- repo-tagline:end -->
</p>

<p align="center">
  <a href="https://github.com/tsilva/agentdesk/actions/workflows/ci.yml?query=branch%3Amain"><img src="https://img.shields.io/github/actions/workflow/status/tsilva/agentdesk/ci.yml?branch=main&amp;label=CI" alt="CI workflow status on main" /></a>
  <a href="https://github.com/tsilva/agentdesk/blob/main/package.json"><img src="https://img.shields.io/badge/Bun-1.3.14-blue" alt="Bun 1.3.14" /></a>
  <a href="https://github.com/tsilva/agentdesk/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT license" /></a>
</p>

Maestro brings your OpenCode sessions into one local dashboard. Switch between Git repositories, review permission requests, follow live output and track token usage and cost.

## Get started

Set up OpenCode with an authenticated provider and use Bun 1.3.14.

```sh
git clone https://github.com/tsilva/agentdesk.git
cd agentdesk
bun install --frozen-lockfile
bun run dev --port auto
```

Open the URL printed by the server. Choose the folder that contains your repositories. The sidebar lists the repositories and their existing sessions.

Select a repository to start a session. Review permission requests before allowing a tool to act. When you switch sessions, each keeps its own messages.

[Configuration, session storage and development checks](docs/development.md)

## License

[MIT](LICENSE)
