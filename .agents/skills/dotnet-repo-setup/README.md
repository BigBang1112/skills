# dotnet-repo-setup

Teaches a coding agent to set up a .NET repository, or tighten an existing one, so that the build enforces the rules.

- Solution layout and a short `PLAN.md` for decisions
- Pinned SDK, central package versions, analyzers, and warnings as errors
- CI for GitHub Actions

The build files are in [assets](assets), ready to copy. Replace `App` with your solution name.

Try it with "Create a new .NET solution for a desktop app".

## Install

```sh
npx skills add BigBang1112/skills --skill dotnet-repo-setup --skill dotnet-testing
```
