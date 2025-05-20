# Branching conventions

The staged release approach is used in this repository.

Essentially, the `main` branch always remains as a fully functioning version of the application. Changes and updates are pushed to and from the `staging` branch, and then merged into `main`. Similar to an app store, merging to main is pushing a working update. Only the assigned member should push these releases to the main branch. There should never be commits on main, only merges.

![Diagram](https://www.mermaidchart.com/raw/f07120ad-1836-4378-9ee3-0589166597e9?theme=light&version=v0.1&format=png)

## Guide

- `main` a working update of the application.
- `staging` the development copy of the application.
- `topic/*` a branch for large undertakings that are completely decoupled from main features.
- `debug/*` a branch for working on complicated fixes.
- `refactor/*` hopefully never needed, but keeps a clean record of timestamped refactors.

**Conventional names enforced by actions workflow:**

- All branches must be `staging` or `main`, or start with `topic/`, `debug/`, or `refactor/`.
- Branches must only contain lowercase letters, numbers, and dashes (-), with no spaces.
