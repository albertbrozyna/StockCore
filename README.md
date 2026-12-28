# StockCore

A warehouse management system in .NET 10, designed around an unchangeable log of stock movements. It is also the project where I learned to work with Claude Code on something larger than a single prompt.

> **Work in progress:** 10 of the 23 planned tasks are done. The domain foundations exist, but there are no business endpoints yet, only a health check.

## The idea

In this design, nobody edits stock levels by hand. Every receipt, issue or transfer adds a movement to the log, and the current stock is calculated from it. A mistake is fixed with a correcting document, so the full history stays visible.

Planned scope: warehouse documents, lots and serial numbers, reservations, picking, stocktaking, alerts and support for many companies (tenants) in one database.

## What works today

- **Building blocks:** typed IDs, value objects such as `Quantity`, `Money` and `Barcode`, domain events and error handling
- **Catalog and tenants:** products with barcodes and unit conversions, categories, contractors, companies and document numbering
- **Application layer:** a small CQRS dispatcher with pipeline behaviors, written without MediatR
- **Persistence base:** an EF Core `DbContext` with tenant filters, audit interceptors and an outbox; table mappings and migrations are still to come
- **Tests:** 106 unit tests

## Learning to work with Claude Code

I started StockCore by hand in December 2025. In November 2026 I restructured it and moved to working with Claude Code, which wrote most of the current code. The point was to practise leading an AI agent through a project instead of asking for everything at once.

| Practice | How it looks here |
|---|---|
| Split the work into small tasks | [23 tasks](docs/PLAN_PRAC.md) with dependencies, grouped so that some can run in parallel |
| Give every task a written brief | [task files](docs/pakiet/pakiet/zadania) with the scope and the files to read |
| Keep one shared contract | [project conventions](docs/pakiet/pakiet/01_KONWENCJE_PROJEKTU.md) that win over any other document |
| Ask for a report, not only code | [reports](docs/raporty) list the result, deviations and open questions, and the next task starts from them |
| Write down the rules for the agent | [`CLAUDE.md`](CLAUDE.md): one task per commit, no invented features |
| Do not trust code that was not run | a task is done only after the build and tests pass |

The last rule matters: the [first task](src/RAPORT_T00.md) was written without a .NET SDK, and the build needed fixes afterwards.

## Stack

.NET 10, C# 14, ASP.NET Core, EF Core, PostgreSQL, xUnit, Docker. The API is a single project that combines vertical slices with domain-driven design.

```
src/src/Warehouse.Api/   the API: Domain, Application, Infrastructure
src/tests/               unit, integration and architecture test projects
docs/                    product, architecture, plan and task reports (in Polish)
```

## Running it

You need the .NET 10 SDK.

```bash
git clone https://github.com/albertbrozyna/StockCore.git
cd StockCore/src
dotnet test Warehouse.sln
dotnet run --project src/Warehouse.Api --urls http://localhost:5000
```

http://localhost:5000/health should return `{"status":"Healthy"}`. The database is not used yet.

## Next steps

Locations, stock movements and warehouse documents, then posting them to stock, database mappings and the first endpoints. Details: [roadmap](docs/ROADMAP.md) (in Polish).

## Author

[Albert Brożyna](https://github.com/albertbrozyna)
