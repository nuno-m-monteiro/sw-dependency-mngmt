# Intent

## Purpose

Build a tool that supports the effective management of dependencies across software development and delivery.

## Definition

A **dependency** is a commitment between teams: one team (the provider) delivers a component, API or feature that another team (the consumer) needs, by an agreed date on a specific environment.

## Problem

To deliver software in a medium to large organization, features are spread between different teams or different software providers.
It's crucial to have a clear view of the current dependencies and to simulate the impact of not having them solved when expected.
Without a clear view of them, teams struggle with:

- Not knowing what a project actually depends on, directly and transitively
- Version drift between projects, environments or teams
- Risky upgrades that break builds or releases
- Delivering software components or applications that depend on other components or APIs from other contributors/teams

## Goals

- Give a clear, up-to-date inventory of dependencies per project
- Manage the updates of the dependencies, ensuring audit and traceability
- Make delivery risk visible
- Support safe, repeatable upgrades
- Create what-if scenarios simulating the delay of delivering a dependency
- Fit into the delivery process (for example CI/CD checks) rather than sit beside it

## Non-goals (for now)

- Package-level analysis of libraries (outdated, vulnerable or unmaintained packages, licence checks)

## Users

- Project Managers who add dependencies and propose an expected delivery date for each one
- Project Managers who accept those dependencies and commit to a specific date on a specific environment
- Team leads and release managers who need to judge delivery risk
- Security and compliance reviewers (to be confirmed)
- A Dependency Manager role, responsible for overseeing the whole process and reporting

## Open questions

- Which languages and ecosystems come first (npm, PyPI, Maven, NuGet, others)?
- Which data sources for vulnerabilities and licences?
- Single repo or many repos / an organisation-wide view?
- What does "effective" mean here: fewer incidents, faster upgrades, audit readiness?

## Success looks like

A team can see all dependencies they have on their projects, as well as the other teams that depend on them.
