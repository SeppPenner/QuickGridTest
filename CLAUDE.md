# Project rules for Claude

## What this is

QuickGridTest is a minimal Blazor Web App that reproduces the issue `dotnet/aspnetcore#54644` with
`Microsoft.AspNetCore.Components.QuickGrid`. It exists as a repro, not as a product. `Readme.md`
points at the issue.

- `src/QuickGridTest/QuickGridTest.csproj`, `Microsoft.NET.Sdk.Web`, `TargetFramework` `net8.0`,
  references `Microsoft.AspNetCore.Components.QuickGrid` `8.0.3`.
- `src/QuickGridTest/Components/`: the Blazor components (`App.razor`, pages, layout).
- `.gitlab-ci.yml` and `GitVersion.yml`: the GitLab CI build. `src/docker-buildimage/`: the build
  image helpers.

## Build

```powershell
dotnet build src/QuickGridTest.sln -c Release
```

## Known quirks

- **This repo is pinned to `net8.0` on purpose.** It reproduces an aspnetcore issue against that
  exact framework and QuickGrid `8.0.3`. **Do not upgrade the target framework or the QuickGrid
  package**, that would destroy the repro. If a newer version is needed, it is a new, named change,
  not a routine bump.
- **It builds on GitLab CI** with the `sepppenner/dotnetsdk:8.0` image, the version comes from
  GitVersion.

## Releasing

There is no release and no changelog here, it is a repro repository. Just commit and push.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
