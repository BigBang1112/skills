# Skills

Skills that teach coding agents how I build .NET projects and write about them. They follow the open `SKILL.md` format and are made for Claude Code, Codex, and other agents that support it.

These are my own conventions, not general best practices. Fork the repository if yours differ.

## Skills

| Skill | Use it for |
| --- | --- |
| [csharp-style](.agents/skills/csharp-style/SKILL.md) | Naming, layout, comments, async, and logging in C# |
| [dotnet-repo-setup](.agents/skills/dotnet-repo-setup/SKILL.md) | New .NET repositories, with build files and CI to copy |
| [dotnet-testing](.agents/skills/dotnet-testing/SKILL.md) | Tests with TUnit on Microsoft.Testing.Platform |
| [dotnet-release](.agents/skills/dotnet-release/SKILL.md) | Versions and publishing to NuGet, GitHub Releases, and Docker |
| [mcp-server](.agents/skills/mcp-server/SKILL.md) | MCP servers and their tools |
| [readme](.agents/skills/readme/SKILL.md) | README files, with templates |
| [release-notes](.agents/skills/release-notes/SKILL.md) | Changelogs, commit messages, and pull requests |
| [writing-style](.agents/skills/writing-style/SKILL.md) | The voice of docs, app text, and replies |

## Install

### Claude Code

Run these inside Claude Code:

```text
/plugin marketplace add BigBang1112/skills
/plugin install skills@bigbang1112
```

Claude picks a skill when the task matches its description. You can also start one yourself, such as `/skills:readme`.

### Other agents

Copy the folders you want from [.agents/skills](.agents/skills) to `.agents/skills` in your project. Some agents read skills from a different folder, so check their documentation.

[AGENTS.md](AGENTS.md) has the general working rules that go with the skills. The plugin **doesn't install it**, so copy it to your project if you want them.

## License

The skills and their templates are licensed under [MIT](LICENSE).
