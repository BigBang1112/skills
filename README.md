# Skills

Skills that teach coding agents how I build .NET projects and write about them.

These are my own conventions. Fork the repository if yours differ.

## Skills

| Skill | Use it for |
| --- | --- |
| [csharp-style](.agents/skills/csharp-style/SKILL.md) | Naming, layout, comments, async, and logging in C# |
| [dotnet-repo-setup](.agents/skills/dotnet-repo-setup/SKILL.md) | New .NET repositories, with build files and CI to copy |
| [dotnet-testing](.agents/skills/dotnet-testing/SKILL.md) | Tests with TUnit on Microsoft.Testing.Platform |
| [dotnet-release](.agents/skills/dotnet-release/SKILL.md) | Versions and publishing to NuGet, GitHub Releases, and Docker |
| [dotnet-11](.agents/skills/dotnet-11/SKILL.md) | .NET 11 and C# 15 features and migration |
| [mcp-server](.agents/skills/mcp-server/SKILL.md) | MCP servers and their tools |
| [readme](.agents/skills/readme/SKILL.md) | README files, with templates |
| [changes-writing](.agents/skills/changes-writing/SKILL.md) | Commit messages, pull requests, and changelogs |
| [writing-style](.agents/skills/writing-style/SKILL.md) | The voice of docs, app text, and replies |

## Install

Run this from the project where you want to use the skills. You'll need Node.js 22.20 or newer for the [Skills CLI](https://github.com/vercel-labs/skills#quick-start).

```sh
npx skills add BigBang1112/skills
```

Choose the skills you want and the agents that should use them. Add `-g` to install them across projects.

Some skills rely on others, so install these together:

| Skill | Also install |
| --- | --- |
| `readme` | `writing-style` |
| `dotnet-release` | `changes-writing`, `dotnet-repo-setup` |
| `dotnet-repo-setup` | `dotnet-testing` |

For a manual install, copy the skill folders you want from [.agents/skills](.agents/skills) into the skills directory your agent reads. Keep each folder intact so its templates are available too.

### Install as a plugin

The `skills` plugin installs the whole collection. Run these commands inside Claude Code or GitHub Copilot CLI.

```text
/plugin marketplace add BigBang1112/skills
/plugin install skills@bigbang1112
```

For Codex, run these in your terminal.

```sh
codex plugin marketplace add BigBang1112/skills
codex plugin add skills@bigbang1112
```

In Cursor, open **Customize**, import `https://github.com/BigBang1112/skills` using **From GitHub Repository**, then install `skills`.

Copy [AGENTS.md](AGENTS.md) to your project if you also want the general working rules.

## License

The skills and their templates are licensed under [MIT](LICENSE).
