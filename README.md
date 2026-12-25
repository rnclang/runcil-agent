# Runcil Agent

> **Status: concept.** There is no code, no release and nothing to install.
> Do not plan a deployment around this project yet. The repository holds the
> idea and its limits, so that the work can start from them later.

Runcil Agent is a planned service that keeps a machine in the state that
[Runcil](https://github.com/rnclang/rnclang) scenarios describe. It runs on
the machine that it manages. It gets the scenarios from a source such as a Git
repository, runs them on a schedule, and reports what it found and changed.

Runcil itself needs no agent. A person or a CI job starts `runcil`, which runs
a scenario on this machine or over SSH, and that stays the usual way. The agent
is for machines that should follow a repository without somebody who starts
each run.

## What it is for

- **Machines follow a repository.** A change that is merged reaches the
  machines, and no CI job needs SSH access to them.
- **Machines return to their state.** The agent runs the scenarios again also
  when the source did not change, so a manual change on a machine does not stay
  unnoticed.
- **Drift is visible.** The agent can look without changing anything, and
  report how a machine differs from its scenarios.
- **No control server.** Each machine works by itself. It needs its source,
  and nothing else has to be up.

[docs/vision.md](docs/vision.md) describes the expected parts and the use cases,
and [docs/design.md](docs/design.md) says how the agent works.

A machine can follow a repository today without the agent, with a timer of
systemd: see [the recipe](https://github.com/rnclang/runcil/blob/master/docs/pull.md)
and its limits.

## What belongs where

| Component | Its work |
|---|---|
| Language | Says what a scenario means |
| Compiler, the `runcil` command | Checks a scenario and builds it into a program |
| Runtime, a part of every built program | Executes the scenario and reports each step |
| Standard library | Says how to manage packages, files, services and the rest |
| **Agent** | Decides what runs on the machine and when, starts it, and keeps track of the results |

The agent uses the other components and does not repeat their work. It has no
language of its own for the state of a machine, does not interpret scenarios,
and does not manage a package or a file by itself. The other components do not
depend on the agent and do not know about it.

## What is decided

- The agent pulls. Nothing has to connect to the machine from outside.
- A central server is not required.
- Git is the first source. The design must leave room for others.
- The first system is Linux. Others can follow.
- The preferred language of the implementation is Rust, as in the compiler and
  the runtime.
- A machine accepts only signed tags with a number that grows.
- The inventory of the source and one entry scenario say what a machine gets.
- The part with the network, the compiler and the part with root are separate.
- The program of a scenario runs in a unit of its own, so it outlives a restart
  of the agent.

[docs/design.md](docs/design.md) has the rules and their reasons. The syntax of
the settings file is not decided.

## Progress

The [umbrella issue](https://github.com/rnclang/runcil-agent/issues/1) holds
the expected parts of the work and their order. No date is set. The language
and the compiler are on the way to their release 0.1, and the agent will build
on them.

## Related repositories

- [rnclang/rnclang](https://github.com/rnclang/rnclang): the specification of
  the language and the [standard library](https://github.com/rnclang/rnclang/tree/master/std).
- [rnclang/runcil](https://github.com/rnclang/runcil): the `runcil` command,
  which checks, formats, lints, runs and builds scenarios.
- [rnclang/runtime](https://github.com/rnclang/runtime): the runtime that every
  built program contains.

## Contributing

[CONTRIBUTING.md](CONTRIBUTING.md) says how to take part. At this stage a
description of your case helps most: which machines you have, how they get
their configuration today, and what goes wrong.

## License

[MIT](LICENSE)
