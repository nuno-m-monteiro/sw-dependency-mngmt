# Intent

## Purpose

Build a tool that supports the effective management of dependencies across software development and delivery.

## Problem

To deliver software, on a medium to large organization, we have features spreaded between diferent teams or diferent software providers.
It's crutial to have a clear view of the current dependencies and simulate the impact of not having them solved when is expected to.
Without a clear view of them, teams struggle with:

- Not knowing what a project actually depends on, directly and transitively
- Outdated or unmaintained dependencies
- Version drift between projects, environments or teams
- Risky upgrades that break builds or releases
- Delivering software components or applications that are dependent of other components or APIs from other contributors/teams


## Goals

- Give a clear, up-to-date inventory of dependencies per project
- Manage the updates of the dependencies, ensuring Audit and Traceability
- Make risk visible: outdated, vulnerable, unmaintained, incompatible licence
- Support safe, repeatable upgrades
- Fit into the delivery process (for example CI/CD checks) rather than sit beside it

## Non-goals (for now)

- Creating What-If scenarios simulating the delay of delivering a dependency

## Users

- Project Managers that add Dependencies and purpose an expected delivery date for that dependency
- Project Managers that accept those Dependencies and commit to a specific date on a specific environmen 
- Team leads and release managers who need to judge delivery risk
- Security and compliance reviewers (to be confirmed)
- A Dependency Manager role that is responsable for oversee the whole process and report  

## Open questions

- Which languages and ecosystems come first (npm, PyPI, Maven, NuGet, others)?
- Which data sources for vulnerabilities and licences?
- Single repo or many repos / an organisation-wide view?
- What does "effective" mean here: fewer incidents, faster upgrades, audit readiness?

## Success looks like

A team can see all dependencies they have on their projects as well as where they have also other dependee teams dependent on them.
