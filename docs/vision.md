# The vision of Runcil Agent

This document describes an idea. Nothing in it is implemented. It says what the
agent should do, where its limits are, and which questions the design has to
answer. It sets no configuration format, no protocol and no public interface.

Words such as "expected" and "can" mark a direction, not a decision. The
decisions are in [design.md](design.md).

## The problem

Today a Runcil run has somebody who starts it. A person runs `runcil` from a
laptop, or a CI job runs it over SSH. This fits a deployment, and it leaves
three gaps:

- **Between two runs nobody looks.** A manual change on a machine stays until
  the next run, and nobody knows about it.
- **The starting side needs access to every machine.** A CI job that manages a
  hundred machines holds keys for a hundred machines.
- **A machine that is off misses the run.** Somebody has to notice and repeat
  it.

`runcil run --remote` does not close these gaps. It
[moves one run to another machine](https://github.com/rnclang/runcil/blob/master/docs/run.md#a-run-that-goes-on-without-this-computer),
where the run survives a lost connection. Somebody still starts it, and it ends
with the scenario.

## Principles

1. **The agent organizes runs and does nothing else to the machine.** It
   decides what runs and when, starts it, and keeps the result. The program of
   the scenario makes every change to the managed state.
2. **One meaning.** A scenario does the same when a person runs it and when the
   agent runs it. A scenario needs no change for the agent.
3. **One direction of dependencies.** The agent depends on the compiler and on
   what a built program offers. The language, the compiler, the runtime and the
   standard library do not depend on the agent.
4. **Each machine works by itself.** A central server is not required. If a
   source is not reachable, the machine should keep the last scenarios that it
   accepted.
5. **The source is replaceable.** Git is the first one. The other parts of the
   agent see a set of scenarios with a revision, not a Git repository.
6. **Safe before convenient.** The agent runs with the rights to change a
   machine, and it runs without a person who watches. If it cannot verify what
   it got, it does not run it.

## Expected parts

```mermaid
flowchart LR
    git[Git repository] --> source
    ci[Artifacts of a CI job] -.-> source
    subgraph machine[Managed machine]
        subgraph agent[Runcil Agent]
            source[Source] --> prepare[Preparation]
            prepare --> schedule[Schedule and reconciliation]
            schedule --> report[Reports]
        end
        compiler[runcil compiler]
        program[Program of the scenario, with the runtime]
        state[Packages, files, services]
        prepare -->|asks for a build| compiler
        compiler --> program
        schedule -->|starts| program
        program -->|changes| state
        program -->|events and exit status| report
    end
    report --> out[Logs, metrics, OpenTelemetry]
```

**Source.** Looks for a new revision, gets it, and checks that it comes from a
place that the machine trusts. The first source is Git. A machine can have
several sources later, for example a base for all machines from one team and an
application from another.

**Preparation.** Turns a revision into programs that can run. Two ways are
expected:

- *Build on the machine.* The agent asks the compiler for a program. The
  machine then needs `runcil` with its
  [toolchain](https://github.com/rnclang/runcil/blob/master/docs/build.md#the-toolchain).
  An error of the check stops the revision before anything changes.
- *Built elsewhere.* A CI job builds the programs and signs them. The machine
  verifies the signature and needs no compiler. This fits small machines and
  teams that want to test exactly the program that will run.

**Schedule and reconciliation.** Starts the programs: after a new revision, and
again after some time without one. It keeps two runs from overlapping, limits
how long a run takes, and decides what happens after a failure.

**Drift detection.** Runs a scenario as a
[dry run](https://github.com/rnclang/rnclang/blob/master/spec/dry-run.md) and
reports what a run would change. A machine can stay in this mode, so that the
agent only reports.

**Reports.** Collects the results of the runs for the system log, for metrics,
and for a person who asks about the state of the machine.

## What Runcil has already

The agent should start from what exists. This list is about the compiler and
the runtime today, not about the agent.

| Need of the agent | What exists |
|---|---|
| A program without other needs on the machine | [`runcil build`](https://github.com/rnclang/runcil/blob/master/docs/build.md) |
| To know whether work is left, without changing anything | `--dry-run --exit-code` ([tool.md](https://github.com/rnclang/rnclang/blob/master/spec/tool.md#dry-run)) |
| To follow a run | `--events json` ([events.md](https://github.com/rnclang/rnclang/blob/master/spec/events.md)) |
| A record of what a run changed | [The record of a run](https://github.com/rnclang/rnclang/blob/master/spec/tool.md#the-record-of-a-run) |
| Traces and logs in a central place | `--otlp` ([otlp.md](https://github.com/rnclang/rnclang/blob/master/spec/otlp.md)) |
| Secrets that are not in the source | [The sources of secrets](https://github.com/rnclang/rnclang/blob/master/spec/secrets.md) |

What Runcil does not have: signed programs of scenarios, and a way to say which
scenarios belong to which machine without a person who starts them. The design
has to say which of these belong to the agent and which would help without it.

## A cycle of the agent

This is the expected order of one cycle. Each step can end it.

1. Look for a new revision in the source. If the source does not answer, go on
   with the last accepted revision and report the problem.
2. Verify the revision. If this fails, keep the last accepted one.
3. Build the programs, or verify the ones that a CI job built.
4. Make a dry run, if the machine is set to report first or to report only.
5. Run the programs, one run at a time.
6. Keep the result, report it, and wait for the next cycle.

## Use cases

**A group of similar servers.** Twenty web servers follow one repository. A
merged pull request changes the configuration of nginx, and each server picks
it up at its next cycle. The CI job checks the scenario and has no access to
the servers.

**Machines that are not always reachable.** Devices in shops or offices are
behind NAT and are sometimes off. Each one catches up when it is back.

**Reports about drift only.** A team manages production with runs that a person
starts. The agent on each machine makes a dry run every hour and reports manual
changes. It never changes anything.

**Programs from CI.** A company does not allow compilers on production
machines. Its CI job builds and signs the programs, and the machines run only
what has a valid signature.

**One machine.** A person keeps the setup of a home server in a repository and
wants the server to follow it, without a CI system.

## Limits

The agent is not meant to be:

- a central console, an inventory service or a database of machines;
- a replacement for `runcil run`, which stays the way for a single run and for
  a scenario that works on several machines in an order;
- a scheduler for any job, such as cron;
- a second language for the configuration of machines.

## What a design has to consider

**Not every scenario fits a repeated run.** An operation such as `file` or
`package` changes only what differs. A command does its work every time unless
the scenario says when it is needed. A scenario with such a step never settles:
each cycle repeats it, and each dry run reports work. The agent has to make
this visible.

**A dry run does not see everything.** A step can depend on a value that only a
run produces, and the dry run reports it as unknown. "Drift", "no drift" and
"cannot say" are three different answers.

**Who can write to the source controls the machine.** This makes the source a
part of the security of every machine that follows it. The design needs an
answer to a stolen account, to an old revision with a valid signature, and to a
source that shows different content to different machines.

**Rights.** Many scenarios need root. The part that talks to the network does
not. The design should say which part has which rights.

**Secrets.** The agent should pass secrets from the place that holds them to
the program that needs them, and keep no copy. They must not appear in its logs
and reports.

**Changes to the agent itself.** A scenario can update the agent, restart its
service or restart the machine. The run must not be lost, and the agent must
not start it from the beginning without end.

**Many machines at the same time.** Without a central server nothing stops a
bad revision after the first machine. Different branches or tags for groups of
machines, and different times for a cycle, are possible answers.

## Questions

These questions were open when this document was written. [design.md](design.md)
answers all but the last one.

| Question | Answer |
|---|---|
| How does a machine know which scenarios of a source are for it, and with which parameters? | [Section 2](design.md#2-what-belongs-to-a-machine) |
| Which signature does a revision or a prebuilt program need, and how does a machine get the keys that it trusts? | [Sections 1](design.md#1-trust), [10](design.md#10-programs-from-ci) and [11](design.md#11-a-new-machine) |
| What does the agent do after a failed run: try again, wait longer each time, or stop until a new revision comes? | [Section 5.2](design.md#52-failed-runs-and-failed-looks) |
| What happens when a person runs a scenario while the agent is at work? | [Section 5.4](design.md#54-one-run-at-a-time) |
| What does the agent do with things that a scenario no longer names? | [Section 7.3](design.md#73-things-that-a-scenario-no-longer-names) |
| How does the agent call the compiler: as a command, or as a library? | [Section 3](design.md#3-parts-and-rights) |
| How does the agent get its own updates? | [Section 6.3](design.md#63-updates-of-the-agent-and-of-runcil) |
| Which other sources are useful: an archive over HTTPS, an object store, a registry of container images? | Open. It belongs to the time after the first release |

A new question needs an issue before the code that depends on it. The
[umbrella issue](https://github.com/rnclang/runcil-agent/issues/1) has the
order of the work.
