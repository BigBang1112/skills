# dotnet-release

Teaches a coding agent to version, package, and publish .NET projects from GitHub Actions.

- NuGet packages and tools through trusted publishing
- Desktop apps with Velopack, as a draft GitHub Release
- Docker images

[publish.yml](assets/publish.yml) is a workflow template for NuGet packages. The agent tags or publishes **only when you ask for it**.

Try it with "Prepare the 1.2.0 release".

## Install

```sh
npx skills add BigBang1112/skills --skill dotnet-release --skill dotnet-repo-setup --skill dotnet-testing --skill changes-writing
```
