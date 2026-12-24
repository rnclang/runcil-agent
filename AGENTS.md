# AGENTS.md

This repository holds the concept of Runcil Agent, a service that keeps a
machine in the state that Runcil scenarios describe. These are the rules for
every change, for people and for coding agents.

## The stage of the project

The project is a concept. Do not add code, a configuration format, a
protocol, or a public interface before the issue that decides it is closed.
A document says what is decided, what is only expected, and what is open. It
does not describe a feature as if it existed.

## Where work happens

Work on a branch that starts at `origin/master`, in a linked worktree when
several changes are in progress. Do not touch changes that are not yours.
`master` accepts only squash merges of pull requests.

## Before the change

1. Every pull request closes at least one existing issue.
2. Make the smallest complete change.

## Boundaries

- The specification in [rnclang/rnclang](https://github.com/rnclang/rnclang)
  decides what a scenario means. The command in
  [rnclang/runcil](https://github.com/rnclang/runcil) compiles scenarios, and
  [rnclang/runtime](https://github.com/rnclang/runtime) runs them. The agent
  uses them and does not repeat their work.
- Those three projects do not depend on the agent. If the agent needs
  something from one of them, propose it there as a feature that is useful
  without the agent, and link the issue here.

## Text

Use plain American English in code, comments, documentation, issues, and pull
requests: short sentences, concrete nouns, active voice.

## Pull request descriptions

Use [the template](.github/pull_request_template.md), keep its headings, and
start with `Summary`. Describe the complete difference to `master`. Say which
checks passed, failed, or did not run.

### Before and after diagram

Every pull request has a simple fenced Mermaid diagram in `Expected outcome`
with the parts `Before` and `After (with this PR)`, showing the same scenario.
For internal changes, show what changes for a contributor.
