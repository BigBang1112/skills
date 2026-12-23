---
name: dotnet-11
description: Use and migrate to .NET 11 and C# 15 - union types, closed hierarchies, new library APIs for processes, JSON, streams, HTTP and validation, Runtime Async, SDK commands, Blazor changes, and breaking changes. Use when writing or reviewing code that targets net11.0, when moving a project to it, or when something behaves differently after the upgrade.
---

# .NET 11

.NET 11 is released and C# 15 is its default language version. Prefer what it has built in over a new package or a hand-written helper, but don't rewrite working code just to use it.

For a new repository use the `dotnet-repo-setup` skill. Other areas have their own pages: [ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/release-notes/aspnetcore-11), [Blazor](https://learn.microsoft.com/en-us/aspnet/core/release-notes/aspnetcore-11?view=aspnetcore-11.0#blazor), [EF Core](https://learn.microsoft.com/en-us/ef/core/what-is-new/ef-core-11.0/whatsnew), [Windows Forms](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/whats-new/net110), [WPF](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/whats-new/net110).

## Before a change

1. Check the target frameworks, `LangVersion`, and the SDK in `global.json`.
2. In a library with older targets, keep them all working. Put .NET 11 APIs behind `#if NET11_0_OR_GREATER`.
3. Look up exact signatures in the linked pages. Samples written for a preview may use names that changed.

## C# 15

[Documentation](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-15)

| Need | Use |
| --- | --- |
| A value that is one of several unrelated types | `union` |
| A base type with a fixed set of derived types | `closed` |
| Capacity or comparer in a collection expression | `[with(...), ..items]` |
| Leave or continue an outer loop | A label with `break outer;` or `continue outer;` |
| An indexer on a type you don't own | An indexer in an `extension` block |

```cs
public sealed record Saved(string Path);
public sealed record Rejected(string Reason);

public union SaveResult(Saved, Rejected);

var message = result switch
{
    Saved saved => $"Saved to {saved.Path}",
    Rejected rejected => rejected.Reason,
};

HashSet<string> names = [with(StringComparer.OrdinalIgnoreCase), .. input];
```

- Leave out the `_` arm when switching over a union or a closed type. The compiler then warns (`CS8509`) when a new case isn't handled.
- **A `default` union has no case**, so the switch above throws on it. Watch for unset fields and array items.
- A `closed` class is already abstract, and only its own assembly can derive from it. Seal the derived types or close them too, otherwise others can still derive from those.
- `union` and `closed` need types that only .NET 11 has, so they **don't compile for older targets**. The other three do with `LangVersion` 15.
- The new memory safety rules are a preview. Don't turn them on unless asked.

## Libraries

[Documentation](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/libraries)

| Need | Use |
| --- | --- |
| Run a program and read its output | `Process.RunAndCaptureTextAsync` |
| Start a program and leave it running | `Process.StartAndForget`, with `StartDetached` to outlive the terminal |
| Find a process that may be gone | `Process.TryGetProcessById` |
| Pass a string or memory as a `Stream` | `StringStream`, `ReadOnlyMemoryStream` |
| Zstandard compression | `ZstandardStream` in `System.IO.Compression` |
| Compress a request body | `GZipCompressedContent`, `BrotliCompressedContent`, `ZstandardCompressedContent` |
| SRV, MX, or TXT records | `Dns.ResolveSrvAsync` and similar, `DnsResolver` for your own servers |
| Join that keeps unmatched items | `LeftJoin`, `RightJoin`, `FullJoin`, all returning tuples |
| Compare items by a key | `EqualityComparer<T>.Create(x => x.Key)` |
| Validation that needs I/O | `AsyncValidationAttribute` with `Validator.ValidateObjectAsync` |
| Options validation that needs I/O | `IAsyncValidateOptions<T>` |

```cs
var result = await Process.RunAndCaptureTextAsync("git", ["status", "--porcelain"], cancellationToken: cancellationToken);

if (result.ExitStatus.ExitCode != 0)
{
    throw new InvalidOperationException($"git failed: {result.StandardError}");
}
```

`CompositeMLKem`, `Hpke`, and the `TlsSession` types are experimental. Don't suppress their diagnostics unless the task is about them.

### JSON

- A union is written as the plain value of its case, without `$type`. When more cases are JSON objects, add `[JsonUnion]` with `JsonUnionTypeStructuralClassifier`, otherwise they can't be told apart when reading.
- For a `closed` type, set `InferClosedTypePolymorphism = true` on `[JsonSourceGenerationOptions]` or `[JsonPolymorphic]` instead of listing every `[JsonDerivedType]`. The discriminator is then the type name, so **renaming a type breaks saved data**. List the types yourself when the JSON is stored or public.
- `JsonSerializer.SerializeAsyncEnumerable` with `topLevelValues: true` writes JSON Lines.
- `[JsonNamingPolicy]` and `[JsonIgnore(Condition = ...)]` work on a whole type.

## Runtime Async

[Documentation](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/runtime#runtime-async)

The runtime can handle `async` methods itself, which gives cleaner live stack traces and less overhead. It is **off by default** in your own code. Turn it on for `net11.0` only, because older targets fail to build with it:

```xml
<PropertyGroup Condition="'$(TargetFramework)' == 'net11.0'">
  <Features>$(Features);runtime-async=on</Features>
</PropertyGroup>
```

Do this only when asked or when measurements show a gain. The code stays the same.

## SDK

[Documentation](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/sdk)

```sh
dotnet run -e LOG_LEVEL=Debug
dotnet new slnf --parent-solution App.slnx --name Tests
dotnet sln Tests.slnf add tests/App.Tests/App.Tests.csproj
dotnet test --timeout 90s --maximum-failed-tests 5
dotnet format app.cs
```

- `dotnet test` options for the whole run need Microsoft.Testing.Platform and go before `--`.
- File-based apps can be split with `#:include helpers.cs`, which also takes a `.dll`.
- The MSBuild server now stays running between commands. Set `DOTNET_CLI_USE_MSBUILD_SERVER=false` if it causes trouble.
- For the same container digest on each publish, set `SOURCE_DATE_EPOCH`.

## Blazor

Read the Blazor page linked at the top before using a new feature, and the [migration guide](https://learn.microsoft.com/en-us/aspnet/core/migration/100-to-110?view=aspnetcore-11.0) before an upgrade. These are easy to miss:

- `QuickGrid` sorts and pages with links instead of buttons. Update CSS and tests that look for `button.col-title` or `nav button`.
- **`VaryByUser` on `CacheView` doesn't cover permissions or claims.** Keep authorization outside the cached content, or vary by it too.
- CSRF protection is automatic, but removing `UseAntiforgery` also stops tokens in static SSR forms. Never turn protection off to fix a failing form post.
- `AnchorMode` and `ItemComparer` of `QuickGrid` are experimental (`ASP0030`).
- `Virtualize` renders 15 extra items on each side by default (it was 3), `QuickGrid` still 3.

## Moving to .NET 11

Read the [breaking changes](https://learn.microsoft.com/en-us/dotnet/core/compatibility/11) for the areas the project uses. The build doesn't report most of these:

| Area | What changed |
| --- | --- |
| Hardware | x64 needs `x86-64-v2` (CPUs since about 2013), Windows on Arm64 needs `LSE` |
| Numbers | `(decimal)1.23` keeps the exact binary value, so write `1.23m`. `Math.Round` with digits gives correct results that may differ from before |
| Casts | `float` and `double` to `byte`, `short`, or `char` stop at the limits instead of wrapping |
| Hosting | `RunAsync` throws when a `BackgroundService` fails, so the app exits with an error code |
| Configuration | An empty string from `AddConfiguration` overrides an earlier value |
| Callbacks | `ChangeToken.OnChange` with an `async` lambda now waits for it before listening again |
| Time | `Environment.TickCount64` on Windows no longer counts sleep |
| Mutexes | Named mutexes on Unix belong to the current user. In a container with an unknown user ID, set `XDG_RUNTIME_DIR` |
| Archives | ZIP and TAR checksums are verified, so a damaged file throws. An empty `GZipStream` still writes a header |
| TLS | A server no longer downloads missing intermediates of client certificates |
| NativeAOT | Native libraries on Unix get a `lib` prefix, `UseNativeLibPrefix` turns it off |
| Containers | Local publishing prefers `wslc` on Windows and `container` on macOS, `LocalRegistry` picks another |

- Remove packages that restore reports with `NU1510`, they are part of the framework now. Keep them for older targets.
- Replace `IStartupValidator` with `IAsyncStartupValidator` (`SYSLIB0066`). Don't register one class as both.
- Don't change expected numbers in a failing test before checking that the new result is the correct one.

## Before finishing

Build every target framework and run the tests on each. Report the ones you couldn't run, and any behavior change from the table that affects the project.
