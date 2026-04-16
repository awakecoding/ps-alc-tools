# PowerShell AssemblyLoadContext (ALC) Tools

A centralized reference repository for resources on PowerShell **AssemblyLoadContext (ALC)** — the .NET mechanism used to isolate binary module dependencies and prevent "DLL hell" in PowerShell sessions.

## Background: The Problem

When you import multiple PowerShell binary modules that depend on different versions of the same assembly, .NET can only load one version of that assembly into a given load context. This causes `FileLoadException` or `FileNotFoundException` errors that vary depending on import order, PowerShell version, and which code paths are executed first.

ALCs (introduced in .NET Core 1.0) allow modules to load their dependencies into a **separate, isolated context**, shielded from the default PowerShell context. This is the most robust solution available for PowerShell 6+.

---

## Official Documentation

| Resource | Description |
|---|---|
| [Resolving PowerShell module assembly dependency conflicts](https://learn.microsoft.com/en-us/powershell/scripting/dev-cross-plat/resolving-dependency-conflicts?view=powershell-7.5) | Main Microsoft Docs reference — covers why conflicts occur, quick fixes, the ALC pattern, and what doesn't work |
| [Understanding `System.Runtime.Loader.AssemblyLoadContext`](https://learn.microsoft.com/en-us/dotnet/core/dependency-loading/understanding-assemblyloadcontext) | .NET conceptual deep-dive: versioning rules, isolation model, shared dependencies, type-conversion issues |
| [Managed assembly loading algorithm](https://learn.microsoft.com/en-us/dotnet/core/dependency-loading/loading-managed) | How .NET Core resolves managed assemblies — essential for understanding when and why the `Resolving` event fires |
| [Assemblies in .NET](https://learn.microsoft.com/en-us/dotnet/standard/assembly/) | Foundational overview of .NET assemblies, identity, versioning, and loading |
| [Best practices for assembly loading (.NET Framework)](https://learn.microsoft.com/en-us/dotnet/framework/deployment/best-practices-for-assembly-loading) | Relevant if you need to support Windows PowerShell 5.1 / .NET Framework alongside .NET 6+ |
| [How the runtime locates assemblies (.NET Framework)](https://learn.microsoft.com/en-us/dotnet/framework/deployment/how-the-runtime-locates-assemblies) | .NET Framework assembly probing and binding mechanics |
| [Redirecting assembly versions (.NET Framework)](https://learn.microsoft.com/en-us/dotnet/framework/configure-apps/redirect-assembly-versions) | Binding redirects — a workaround that does **not** work well in PowerShell modules (documented here for completeness) |

---

## Blog Posts & Articles

### Rob Holt — PowerShell Team
- **[Resolving PowerShell Module Assembly Dependency Conflicts](https://devblogs.microsoft.com/powershell/resolving-powershell-module-assembly-dependency-conflicts/)** (Microsoft Dev Blogs, June 2020)
  The canonical write-up by a PowerShell Team engineer. Covers the full spectrum from quick fixes to the ALC Cmdlets+Engine bridge pattern, with complete C# and PowerShell build script examples. Also includes the `Assembly.LoadFile()` side-by-side approach and why Application Domains don't work.

### Emanuel Palm — PipeHow
- **[Resolving PowerShell Module Conflicts](https://pipe.how/get-assemblyloadcontext/)** (PipeHow, October 2021)
  Hands-on walkthrough: reproduces a real conflict using `Az.Storage` + a custom module, then solves it step-by-step with a `DependencyAssemblyLoadContext` + `IModuleAssemblyInitializer`. Companion code: [PalmEmanuel/PSAssemblyLoadContext](https://github.com/PalmEmanuel/PSAssemblyLoadContext).

### Further Reading
- [When does a .NET assembly dependency get loaded?](https://weblog.west-wind.com/posts/2012/Nov/03/Back-to-Basics-When-does-a-NET-Assembly-Dependency-get-loaded) — Rick Strahl
- [Versioning limitations in .NET](https://codeblog.jonskeet.uk/2019/06/30/versioning-limitations-in-net/) — Jon Skeet
- [Deep dive into .NET Core primitives](https://natemcmaster.com/blog/2017/12/21/netcore-primitives/) — Nate McMaster
- [Assembly binding redirect, how and why?](https://stackoverflow.com/questions/43365736/assembly-binding-redirect-how-and-why) — Stack Overflow

---

## Talks & Presentations

| Speaker | Event | Resource |
|---|---|---|
| Jordan Borean | PSConfEU 2025 | [Demo code — `ALC/` folder](https://github.com/jborean93/PSConfEU-2025-Solo/tree/main/ALC): five progressive solutions from `AssemblyLoadResolver` → `ScriptALC` → `ALCResolver` → `ALCLoader`, including a PowerPoint deck (`PSConfEU-2025-ALC.pptx`) and diagram file |
| Emanuel Palm | PSConfEU 2023 | [YouTube recording](https://www.youtube.com/watch?v=KV3D2wP_Uug): ALC-based module isolation with a slightly different angle than the blog post pattern |

---

## Sample Code & Reference Implementations

### Minimal / Tutorial Examples

| Repo | Author | Notes |
|---|---|---|
| [ModuleDependencyIsolationExample](https://github.com/rjmholt/ModuleDependencyIsolationExample) | Rob Holt (PowerShell Team) | Before/after migration example; `old/` shows a naive module, `new/` shows ALC isolation. Also covers .NET Framework fallback and PowerShell Standard. |
| [PowerShell-ALC-Samples](https://github.com/daxian-dbw/PowerShell-ALC-Samples) | Dongbo Wang (PowerShell Team) | Two documented scenarios: (1) `Resolving-Event-with-ALC` for .NET 3.1+; (2) `Targeting-NetStandard2.0` for modules that cannot reference `AssemblyLoadContext` directly |
| [PSAssemblyLoadContext](https://github.com/PalmEmanuel/PSAssemblyLoadContext) | Emanuel Palm | Companion code for the PipeHow blog post; wraps `Azure.Storage.Blobs` in a custom ALC to coexist with `Az.Storage` |

### Production Implementations

These are actively maintained (or informative archived) modules that use custom ALCs to isolate their dependencies. Reading their load context implementation alongside their module initializer is one of the best ways to learn production patterns.

| Repo | Author | ALC file | Pattern | Notes |
|---|---|---|---|---|
| [PSOpenAD](https://github.com/jborean93/PSOpenAD) | Jordan Borean | [`LoadContext.cs`](https://github.com/jborean93/PSOpenAD/blob/main/src/PSOpenAD/LoadContext.cs) | **ALCLoader** (singleton) | Cross-platform Active Directory module. Static `Initialize()` loads the module assembly directly into the custom ALC — no `Resolving` event hook needed. Migrated in [PR #67](https://github.com/jborean93/PSOpenAD/pull/67) (Aug 2023). This is the same pattern Jordan Borean teaches as "Solution 4" in his PSConfEU 2025 workshop. |
| [PowerShellEditorServices](https://github.com/PowerShell/PowerShellEditorServices) | PowerShell Team | [`PsesLoadContext.cs`](https://github.com/PowerShell/PowerShellEditorServices/blob/master/src/PowerShellEditorServices.Hosting/Internal/PsesLoadContext.cs) | **Resolving event** | ALC used by the official PS VS Code extension. Checks `$PSHOME` before loading from the dependency directory; includes `IsSatisfyingAssembly()` version logic. |
| [PSBicep/BicepNet](https://github.com/PSBicep/BicepNet) | SimonWåhlin, Emanuel Palm et al. | *(see repo)* | **Core/PS split** | ALC wrapper isolating all Bicep SDK assemblies. Archived (merged into [PSBicep/PSBicep](https://github.com/PSBicep/PSBicep)) but still a useful reference for the two-assembly `Core`/`PS` split pattern. |

---

## Community Discussions & RFCs

| Link | Summary |
|---|---|
| [PowerShell/PowerShell #11571](https://github.com/PowerShell/PowerShell/issues/11571) | Discussion on implementing ALCs within PowerShell itself |
| [PowerShell/PowerShell #12920](https://github.com/PowerShell/PowerShell/issues/12920) | Module isolation discussion — the Rob Holt post invites contributors here |
| [PowerShell/PowerShell #12052](https://github.com/PowerShell/PowerShell/issues/12052) | `Assembly.LoadFile()` doesn't load into the default ALC — explains the type-identity trap |
| [RFC0043 (Withdrawn) — Loading Module Into Isolated ALC](https://github.com/PowerShell/PowerShell-RFC/blob/master/X-Withdrawn/RFC0043-Loading-Module-Into-Isolated-AssemblyLoadContext.md) | Proposed (then withdrawn) RFC for built-in module ALC isolation in PowerShell |
| [dotnet/runtime #13471](https://github.com/dotnet/runtime/issues/13471) | .NET runtime discussion on side-by-side assembly loading solutions |

---

## Key Concepts Cheatsheet

| Concept | Summary |
|---|---|
| **Default ALC** | `AssemblyLoadContext.Default` — where PowerShell, its dependencies, and all modules load into by default. One version of each assembly name allowed. |
| **Custom ALC** | Subclass `AssemblyLoadContext` and override `Load(AssemblyName)` to redirect dependency loading to a private directory. Available in .NET Core / .NET 5+ only. |
| **`IModuleAssemblyInitializer`** | PowerShell interface; implement `OnImport()` to run code when your module is imported. Used to subscribe to the `Resolving` event. |
| **`IModuleAssemblyCleanup`** | Companion interface; implement `OnRemove()` to unsubscribe from events and prevent memory leaks when the module is removed. |
| **`Resolving` event** | `AssemblyLoadContext.Default.Resolving` fires when the default ALC fails to find an assembly. Hook your custom ALC here to intercept and load from your `Dependencies/` directory. |
| **Cmdlets + Engine split (bridge pattern)** | Separate the module into two assemblies: `Module.Cmdlets.dll` (loaded by PowerShell into the default ALC, contains `Cmdlet` subclasses + the ALC initializer) and `Module.Engine.dll` (loaded into the custom ALC, contains all dependency-touching logic). The Engine assembly acts as the bridge. |
| **`Assembly.LoadFile()` trap** | `LoadFile()` loads into a *separate, unnamed* ALC — but those assemblies are visible to PowerShell's type resolution code. This causes duplicate type identity errors (`Type 'Foo' cannot be converted to type 'Foo'`). Do **not** use it for dependency isolation. |
| **Type identity issues** | Two ALCs can hold different `Assembly` instances for the same assembly name. Types from each are incompatible even if identically named. Solve by sharing types through the default ALC or by using shared interfaces. |
| **`Dependencies/` subdirectory** | Placing dependency assemblies in a subfolder (not the root module directory) prevents PowerShell's default probing from auto-loading them into the default ALC, ensuring your custom ALC gets control. |

---

## Contributing

Found a useful resource, blog post, talk, or real-world module using ALCs? Pull requests are welcome. Please include a short description of what the resource covers and why it's relevant to PowerShell module authors.
