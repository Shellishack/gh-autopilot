# gh-autopilot

Claude Code plugin that turns a GitHub repository into an autonomous development pipeline: it watches issues, dispatches agents (Claude Code or otherwise) to implement them, and opens PRs without requiring a developer to touch code.

## Vision

Developers (or non-developers) interact with the project only by filing issues and reviewing PRs. `gh-autopilot` listens for new issues on a configured repo, spins up an agent to work on each one, and reports back through GitHub's normal mechanisms (PRs, issue comments). The role of the human collapses to *goal-setting* and *review*.

## Shape of the project

`gh-autopilot` ships as a **Claude Code plugin**, meaning:

- An **MCP server** users install into Claude Code, exposing tools to configure which repos to watch, inspect agent runs, and trigger work manually.
- A set of **skills** that ship alongside the MCP server, giving Claude (and the dispatched agents) the right playbooks for issue triage, branching, PR creation, etc.

The plugin should be installable via Claude Code's standard plugin mechanism — the user should not need bespoke setup beyond pointing it at a repo and providing a GitHub token.

## What lives here

This is a fresh repo. Stack and structure are not yet decided — when implementing, prefer the simplest thing that makes the MCP server + skills installable as a Claude Code plugin. Update this file with concrete commands (build, test, run) once the stack is chosen.

## Out of scope

- A user-facing UI — `gh-autopilot` is headless; it operates through GitHub itself (issues, PRs, comments) and through Claude Code's plugin surface.
- Hosting / running agents on remote infrastructure — initial target is local execution driven from the user's Claude Code instance.
- Non-GitHub platforms (Gitea, GitLab, etc.) — the design should not preclude them, but GitHub is the only initial target.
