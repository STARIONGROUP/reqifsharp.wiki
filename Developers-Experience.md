We welcome contributions to ReqIFSharp: bug reports, documentation fixes and pull requests alike. Please read the [contribution guidelines](https://github.com/STARIONGROUP/reqifsharp/blob/development/.github/CONTRIBUTING.md). They explain how to make a pull request and which code style to follow.

## Build and test locally

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download). The libraries target `netstandard2.0`, the test projects target `net10.0`.

```shell
git clone https://github.com/STARIONGROUP/reqifsharp.git
cd reqifsharp
dotnet build ReqIFSharp.sln
dotnet test ReqIFSharp.sln
```

Run one test fixture, or collect coverage:

```shell
dotnet test --filter "FullyQualifiedName~ReqIFDeSerializerTestFixture"
dotnet test ReqIFSharp.sln --settings coverlet.runsettings
```

See [[Development Environment|Development-Environment]] for IDEs and the layout of the solution.

## Branches

`development` is the main branch: create your branch from it and send pull requests to it. `master` follows the latest release.

## Tickets and code review

GitHub [issues](https://github.com/STARIONGROUP/reqifsharp/issues) are used to report bugs and plan work. Every change is reviewed in a pull request.

## Changelog

Every change that affects users of the packages adds a line under `## [Unreleased]` in [CHANGELOG.md](https://github.com/STARIONGROUP/reqifsharp/blob/development/CHANGELOG.md), in the same pull request. The file follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/):

- Use the groups Added, Changed, Deprecated, Removed, Fixed and Security.
- Link the issue or pull request.
- Start lines that only concern ReqIFSharp.Extensions with "ReqIFSharp.Extensions:".
- Mark breaking changes with **Breaking:**.

## Contributor License Agreement

Before we can accept a code contribution, we ask contributors to sign the Contributor License Agreement (CLA) and send it digitally signed to s.gerene@stariongroup.eu. The CLAs are in the [CLA](https://github.com/STARIONGROUP/reqifsharp/tree/development/CLA) folder.

## Continuous integration

[GitHub Actions](https://github.com/STARIONGROUP/reqifsharp/actions) run on every push and pull request:

- **Build & Test & SonarQube**: build, unit tests, coverage and [SonarQube quality analysis](https://sonarcloud.io/project/overview?id=STARIONGROUP_reqifsharp)
- **CodeQL**: semantic code analysis to find security vulnerabilities
- **NuGet reference check**: checks the package references of the solution

## Code quality

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_reqifsharp&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_reqifsharp)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_reqifsharp&metric=coverage)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_reqifsharp)
[![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_reqifsharp&metric=code_smells)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_reqifsharp)
[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_reqifsharp&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_reqifsharp)
[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_reqifsharp&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_reqifsharp)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_reqifsharp&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_reqifsharp)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_reqifsharp&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_reqifsharp)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_reqifsharp&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_reqifsharp)
[![Technical Debt](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_reqifsharp&metric=sqale_index)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_reqifsharp)
[![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=STARIONGROUP_reqifsharp&metric=vulnerabilities)](https://sonarcloud.io/summary/new_code?id=STARIONGROUP_reqifsharp)

| Branch | Build status |
| --- | --- |
| master | ![Build Status](https://github.com/STARIONGROUP/reqifsharp/actions/workflows/CodeQuality.yml/badge.svg?branch=master) |
| development | ![Build Status](https://github.com/STARIONGROUP/reqifsharp/actions/workflows/CodeQuality.yml/badge.svg?branch=development) |
