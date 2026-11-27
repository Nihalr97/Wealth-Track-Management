# WealthTrack backend architecture

## Current scope

WealthTrack starts as one deployable ASP.NET Core Web API organized using
Clean Architecture. All five projects target .NET 10 (`net10.0`).
There are no business features, database connections, migrations, microservices,
containers, message brokers, or cloud resources yet.

`src/Frontend` is reserved for Angular 21, TypeScript, and SCSS. It contains
only a Git placeholder; no Angular project or Node.js dependencies exist yet.

## Project responsibilities

| Project | Responsibility |
| --- | --- |
| WealthTrack.Domain | The future home of entities, value objects, domain rules, and domain events. It has no project or NuGet dependencies. |
| WealthTrack.Application | The future home of use cases, application workflows, DTOs, and interfaces for external capabilities. Depends only on Domain. |
| WealthTrack.Infrastructure | Future implementations of application interfaces, including SQL Server persistence and external integrations. Depends on Domain and Application. No database configuration exists yet. |
| WealthTrack.Api | The HTTP entry point and composition root. Registers services and maps controllers; it will translate HTTP requests into application use cases. Depends on Application and Infrastructure. |
| WealthTrack.UnitTests | xUnit tests for isolated domain behavior once it exists. Initially references only Domain. No placeholder tests remain. |

The API uses `AddControllers()` and `MapControllers()`, not minimal API
endpoints. Its Controllers directory is intentionally empty. The default weather
example and HTTP request file were removed. Requests currently have no matching
application endpoints and normally return 404; this is intentional.

The three class libraries are intentionally empty. The generated `Class1`
files were removed rather than inventing premature abstractions.

The test project retains only the test SDK, xUnit, and the Visual Studio test
adapter from the template. The optional coverage collector was removed.
OpenAPI was disabled during scaffolding to avoid adding an unnecessary package.

## Dependency direction

Arrows mean compile-time project references:

```text
Application    -> Domain
Infrastructure -> Domain, Application
Api            -> Application, Infrastructure
UnitTests      -> Domain
Domain         -> nothing
```

Dependencies point inward toward the domain. The API references Infrastructure
so the composition root can eventually connect application interfaces to concrete
implementations using dependency injection. Controllers should call application
use cases, not infrastructure implementations directly.

At runtime, an application use case may call a persistence interface implemented
in Infrastructure. This does not reverse the compile-time dependency: the
interface belongs to an inner layer, while Infrastructure implements it.

## Why Domain must not depend on Infrastructure

Business rules must not require SQL Server, Entity Framework Core, HTTP, Kafka,
or a cloud SDK to compile or run. An outward reference would couple those rules
to implementation details and could create circular dependencies.

Keeping Domain independent makes its behavior testable without a database,
allows infrastructure implementations to change without rewriting core rules,
and keeps framework concerns out of the domain model. Persistence abstractions
should be introduced only when a real use case needs them.

## Possible evolution into microservices

Keep the application as one deployment until actual requirements justify
distribution. As features emerge, organize them around business capabilities
and bounded contexts, rather than treating these four layers as four services.

When a bounded context needs independent scaling, ownership, or deployment:

1. Establish its explicit application contracts and data ownership.
2. Extract its domain, application, infrastructure, and API components into an
   independently deployable service, preserving inward dependencies internally.
3. Give the service ownership of its data; avoid shared database tables and
   cross-service references to internal domain models.
4. Use versioned HTTP contracts for synchronous calls or integration events for
   asynchronous communication. Introduce Kafka only when messaging is needed.
5. Address distributed transactions, retries, idempotency, eventual consistency,
   authentication, and observability explicitly.
6. Add Docker, CI/CD, cloud deployment, and Kubernetes when operational needs
   justify them; none is required for the initial layered application.

Clean Architecture helps isolate responsibilities, but does not automatically
make a system ready for microservices.

## Setup commands explained

The parent folder was inspected with `Get-ChildItem -Force` before creation.
`dotnet --info` confirmed SDK 10.0.400 was installed.
`git rev-parse --show-toplevel` confirmed the parent was not a Git repository.
`dotnet new webapi --help`, `dotnet new xunit --help`, and
`dotnet new sln --help` checked the installed template options.
No existing files or Git configuration were overwritten.

The commands below describe the initial scaffold; do not rerun creation commands
over an existing checkout. PowerShell execution used a fail-fast wrapper around
`dotnet` so subsequent steps would stop if a command failed.

### Solution and projects

```powershell
dotnet new sln --name WealthTrack --format sln --output 'D:\Research Project\WealthTrack'
Set-Location -LiteralPath 'D:\Research Project\WealthTrack'

dotnet new webapi --name WealthTrack.Api --output 'src\Backend\WealthTrack.Api' --framework net10.0 --use-controllers --no-openapi --no-restore
dotnet new classlib --name WealthTrack.Domain --output 'src\Backend\WealthTrack.Domain' --framework net10.0 --no-restore
dotnet new classlib --name WealthTrack.Application --output 'src\Backend\WealthTrack.Application' --framework net10.0 --no-restore
dotnet new classlib --name WealthTrack.Infrastructure --output 'src\Backend\WealthTrack.Infrastructure' --framework net10.0 --no-restore
dotnet new xunit --name WealthTrack.UnitTests --output 'tests\WealthTrack.UnitTests' --framework net10.0 --no-restore
```

- `new sln` creates the solution container, not an executable.
  `--format sln` explicitly selects the conventional format instead of .NET 10's
  default `.slnx` format.
- `Set-Location` makes subsequent paths relative to the new WealthTrack root.
- `new webapi` generates the ASP.NET Core host, startup pipeline, logging
  configuration, and local launch profiles. `--use-controllers` selects
  controller routing, and `--no-openapi` omits OpenAPI support and its package.
- Each `new classlib` creates a separate library assembly for its layer.
- `new xunit` creates a test assembly with xUnit and test-runner dependencies.
- `--name` sets the project name; `--output` sets its location;
  `--framework net10.0` explicitly targets .NET 10.
- `--no-restore` defers dependency downloads until the solution build, after
  template cleanup. No additional application packages were added.

### Solution membership and references

```powershell
dotnet sln WealthTrack.sln add 'src\Backend\WealthTrack.Api\WealthTrack.Api.csproj' 'src\Backend\WealthTrack.Domain\WealthTrack.Domain.csproj' 'src\Backend\WealthTrack.Application\WealthTrack.Application.csproj' 'src\Backend\WealthTrack.Infrastructure\WealthTrack.Infrastructure.csproj' 'tests\WealthTrack.UnitTests\WealthTrack.UnitTests.csproj'

dotnet add 'src\Backend\WealthTrack.Application\WealthTrack.Application.csproj' reference 'src\Backend\WealthTrack.Domain\WealthTrack.Domain.csproj'
dotnet add 'src\Backend\WealthTrack.Infrastructure\WealthTrack.Infrastructure.csproj' reference 'src\Backend\WealthTrack.Domain\WealthTrack.Domain.csproj' 'src\Backend\WealthTrack.Application\WealthTrack.Application.csproj'
dotnet add 'src\Backend\WealthTrack.Api\WealthTrack.Api.csproj' reference 'src\Backend\WealthTrack.Application\WealthTrack.Application.csproj' 'src\Backend\WealthTrack.Infrastructure\WealthTrack.Infrastructure.csproj'
dotnet add 'tests\WealthTrack.UnitTests\WealthTrack.UnitTests.csproj' reference 'src\Backend\WealthTrack.Domain\WealthTrack.Domain.csproj'
```

`sln add` includes all five projects in solution-level builds.
Each `add ... reference` writes a project reference into the first project's
`.csproj`, establishing the dependency direction shown above. These commands do
not add NuGet packages.

After generation, the sample classes, weather endpoint, and empty test were
removed. Git placeholders preserve the otherwise empty Controllers and Frontend
directories. The root `.gitignore` excludes IDE state, build artifacts, Node.js
and Angular caches, and common local secret files while keeping dependency
lockfiles and portable VS Code configuration trackable. Ignore rules are not a
substitute for secret scanning.

The first build encountered an unreachable private package source inherited
from this machine's NuGet configuration. The solution-local `NuGet.Config`
clears inherited package sources for WealthTrack and selects only nuget.org.
This keeps restores independent of unrelated private feeds without changing
user-level or machine-level configuration.

### Build and test

From the WealthTrack root:

```powershell
dotnet build WealthTrack.sln --configuration Release
dotnet test 'tests\WealthTrack.UnitTests\WealthTrack.UnitTests.csproj' --configuration Release --no-build --no-restore
```

`build` restores required dependencies, compiles all five projects, and writes
Release artifacts under their ignored `bin` and `obj` directories.
`test` checks that the xUnit runner can load the compiled test project without
rebuilding or restoring again. There are intentionally no tests yet, so a
no-tests-discovered message is expected; it is not evidence of tested business
behavior. Add meaningful tests when the first domain behavior is introduced.

The solution lives in the existing Git repository (`origin` on GitHub); no Git
configuration was modified. The scaffold was committed on `main`.
