<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/runcil-reverse.png">
    <img alt="Runcil" width="216" src=".github/assets/runcil.png">
  </picture>
</p>

<h1 align="center">Runcil Agent</h1>
<p align="center"><strong>Concept only.</strong> A proposed service for Linux hosts that pull scenarios from Git.</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/runi-512-dark.png">
    <img alt="Runi smiles in black sunglasses, with three gold spots on each cheek." width="240" src=".github/assets/runi-512.png">
  </picture>
</p>

<p align="center">
  <a href="docs/vision.md"><strong>Vision</strong></a>&nbsp;·
  <a href="docs/design.md"><strong>Design</strong></a>&nbsp;·
  <a href="#what-is-decided"><strong>Decisions</strong></a>&nbsp;·
  <a href="https://github.com/rnclang/runcil-agent/issues/1"><strong>Plan</strong></a>
</p>

> **There is no code, release, or installer yet.** Do not plan a deployment
> around Runcil Agent.

Someone edits a managed file on a server. Nothing has changed in Git.
How would the server notice?

Runcil Agent would fetch [Runcil](https://github.com/rnclang/rnclang)
scenarios and check the machine on a schedule, even when there is no new
commit. It could report the difference or run the scenario to restore the
file.

Runcil itself needs no agent. A person or a CI job can start `runcil`
locally or over SSH. To schedule runs today, see the
[systemd timer recipe and its limits](https://github.com/rnclang/runcil/blob/master/docs/pull.md).

## What it is for

- **Follow a repository.** Each machine would follow signed Git tags. CI
  would need no SSH access to the machines.
- **Detect drift.** A scheduled dry run would compare the machine with the
  desired state, even if the repository stayed the same.
- **Report or correct drift.** In `apply` mode, the agent would run the
  scenario to restore the desired state. In `report` mode, it would report
  differences without starting an apply run. Both modes require a
  [trusted source](docs/design.md#11-a-new-machine).
- **Work independently.** Each machine would use its last accepted release
  if the source became unavailable. The design requires no central server.

The [vision](docs/vision.md) describes the use cases. The
[design](docs/design.md) explains how a machine would verify a release,
schedule a run, and report the result.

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
