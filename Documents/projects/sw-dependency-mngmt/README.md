# sw-dependency-mngmt

A tool to manage dependencies between teams in software development and delivery.

In a medium to large organization, features are spread across teams and software providers. This tool gives everyone a clear view of who depends on whom, what was promised, and when, and shows the impact when a dependency is late.

## Status

Early stage. See [intent.md](intent.md) for the purpose, definitions, goals and open questions.

## Core idea

A **dependency** is a commitment between teams: a provider team delivers a component, API or feature that a consumer team needs, by an agreed date on a specific environment.

## Planned capabilities

- Register dependencies, with a proposed delivery date
- Accept dependencies and commit to a date on a specific environment
- Inventory of dependencies per project, including which other teams depend on you
- Audit and traceability of every change
- Delivery risk visibility
- What-if scenarios simulating the delay of a dependency
- Integration with CI/CD checks

## Roles

- **Project Managers:** propose and accept dependencies
- **Team leads and release managers:** judge delivery risk
- **Dependency Manager:** oversees the process and reports
- **Security and compliance reviewers:** to be confirmed

## Getting started

Nothing to run yet. Open decisions are tracked in [intent.md](intent.md).
