# Workflow

Optional maintainer tooling. Contributors don't need it; [`CONTRIBUTING.md`](../CONTRIBUTING.md) and [`AGENTS.md`](../AGENTS.md) are all you need.

The maintainer works tickets with `/grmlin:ticket <issue> [--go]`. It comes from the Claude Code plugin [`grmlin`](https://github.com/grmlin/agent-skills), which describes how a ticket is planned, implemented and reviewed. This repo only keeps its specifics, in the profile [`workflow.md`](workflow.md); where the profile differs from the plugin, the profile wins. The workflow commits, pushes and opens the PR, but never merges.

```sh
claude plugin marketplace add grmlin/agent-skills
claude plugin install grmlin@grmlin --scope user
```
