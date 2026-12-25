# The design of Runcil Agent

This document holds the decisions for the first versions of the agent. Nothing
in it is implemented. [vision.md](vision.md) says what the agent is for, and
this document says how it works. A decision can change until the code that
depends on it exists. A change needs an issue.

Names of settings, files, commands and metrics are here to make the rules
clear. The syntax of the settings file is not decided.

## Words

| Word | Meaning |
|---|---|
| Source | The Git repository that a machine follows |
| Release | A signed tag of the source, such as `production/42` |
| Track | The part of the tag before the number: `production` |
| Accepted release | The newest release that the machine verified and built |
| Applied release | The release of the last run, if that run ended with 0 and the settings are still the same |
| Program | What `runcil build` made from the entry scenario of a release |
| Look | A dry run of the program with `--exit-code` |
| Run | A run of the program that can change the machine |
| Cycle | Fetch, verify, build, and then a look or a run |

## The first version

- One source for each machine: a Git repository over SSH, or over HTTPS if
  everybody can read it.
- One track and one entry scenario for each machine.
- The machine builds the program itself, and the program runs as root.
- Linux with systemd.
- Two modes: `report` only looks, and `apply` also runs.
- A restart that a scenario asks for is reported. A person restarts the machine,
  and the agent goes on after it.

Two things come in the second version, and are described here because they shape
the rules: programs from CI (section 10), and restarts by the agent
(section 6.4).

```mermaid
flowchart TD
    W["Wait for the time of this machine"] --> F["Fetch the tags of the track"]
    F --> V["The newest release that is good and builds"]
    V -->|"a newer one: accept it"| Q
    V -->|"none, or the source is silent"| Q
    Q{"Mode apply, and the accepted release is not applied?"}
    Q -->|"yes"| R["Run"]
    Q -->|"no"| L["Look"]
    L -->|"it differs, and mode apply"| R
    L -->|"else"| O["Report"]
    R -->|"status 0"| L2["Look again"]
    R -->|"another status"| O
    L2 --> O
    O --> W
```

## 1. Trust

### 1.1. A release is a signed tag

A person or a job of CI signs a release:

```sh
git tag -s production/42 -m "nginx: more workers"
git push origin production/42
```

The machine accepts a tag only if all of this is true:

1. It is an annotated tag with a good SSH signature of a key in the file
   `signers` of the machine.
2. The name in the signed tag object is the name of the tag. `git verify-tag`
   does not compare the two. Without this rule, somebody who can write to the
   repository offers `production/42` again as `production/43`, or a release of
   the track `staging` as one of `production`.
3. The name is the track of the machine, a slash and a number without leading
   zeros.
4. The number is higher than that of the accepted release.
5. The tag points to a commit, and not to a tree or to another tag. The commit
   has no submodule and no pointer file of Git LFS. Both would unpack to
   something else than the author sees.
6. The files build into a program (section 3), and the machine finds its
   arguments (section 2).

Of several good tags the machine takes the one with the highest number, and
skips the ones between. A tag that breaks a rule is refused, and it does not
hide a good one below it.

**Git chooses the program that verifies by the text of the signature, not by its
settings.** With an OpenPGP signature in the tag it asks `gpg`, whatever
`gpg.format` says, and then the keyring of root would count. So the agent
accepts only the form of SSH, and sets the programs for the other forms to
`false`.

A signed commit on a branch would be simpler to make, and it is not enough. Its
signature does not say for which machines the commit is. It says nothing about
the order of two commits. And a forge that merges a pull request signs the
merge with its own key, so the machine would trust the forge.

### 1.2. No step back

The number only grows, so an old release with a good signature is not accepted
again. The accepted number and its commit are in a file of their own
(section 6.2). A tag with the accepted number and another commit is refused and
reported.

- **The first number comes with the installation.** A machine without an accepted
  release has nothing to compare with. Somebody who can write to the source could
  hide all new releases from it, and show an old one that still trusts a stolen
  key. So the installation gives the lowest number that the machine may accept.
  A change of the track gives one too.
- **Without the file, or with one that it cannot read, the agent does nothing**
  and reports that.

A team goes back by signing a new release on an old commit:

```sh
git tag -s production/43 -m "back to 41" production/41^{commit}
```

This takes as long as one `git push`. No commit has to be reverted first, so
the agent needs no command for a step back.

**There is one case where the old commit does not work.** If the key `tool` of
`runcil.yaml` changed in between, the machines that applied the bad release have
the new `runcil`, and the old commit does not build with it. They refuse the
release, and it is the bad one that stays. The team then signs a new commit: the
old scenarios with the present `tool`. So a release that changes `tool` should
change nothing else.

### 1.3. Keys

- `signers` has the form of `allowed_signers` of OpenSSH. Signatures of OpenPGP
  are not supported: they need a keyring and a second set of rules.
- The file comes with the installation. Later a scenario of the source can
  change it, like every other file of the machine.
- The only option of a line is `namespaces="git"`. A line with another one is
  refused. An end date such as `valid-before` would promise too much: Git
  compares it with the date in the tag, and who signs writes that date.
- **A key signs for one source.** A tag says for which track it is, and not for
  which repository. With one key for two sources, a release of the first one is
  good in the second one too, if the tracks have the same name.
- **A new key.** Release 57 is signed with the old key and adds the new one.
  Release 58 can be signed with the new key. A machine that was off for a month
  finds release 57 as the newest one that it can verify, runs it, and accepts
  58 in the next cycle. So the tags of a track are not deleted.
- **A stolen key.** A release that removes the key protects every machine that
  accepted it. A machine that was off until then still trusts the key, and
  accepts what the thief signed if the thief can also write to the source. A
  person has to change `signers` there first.

### 1.4. A refused release

The machine keeps its accepted release and works with it. The status names the
refused tag and the reason until a good release with a higher number comes. The
log has one line for each refused tag, not one for each cycle. The next cycle
looks at the tag again, because a key can have been added. It builds a release
again only with the waits of section 5.2, or at once if a setting or the version
of `runcil` changed since the last try.

### 1.5. What stays possible

| Attack or fault | What the machine can do |
|---|---|
| Somebody signs a bad release with a trusted key | Nothing. Who has a key controls the machine as root |
| The source holds new releases back, from one machine or from all | Report when the last fetch worked and which release is accepted. A monitor compares the machines |
| The source is not reachable | The same. The machine works with the accepted release |
| The forge gets a new host key | The same. No release can repair this after the change, so the new key goes into `known_hosts` with a release before it. Otherwise a person changes the file on each machine |
| The source sends an endless answer | End the fetch at a limit of time and of size |
| Two signed tags with one number, one for each half of the machines | Report the commit. A monitor compares it. Only somebody with a key can do this |
| A broken pack of Git meets a bug of Git in the part with root | `git index-pack --strict` checks the pack before it comes into the repository, and has limits of time and memory. `transfer.fsckObjects` is not enough: Git 2.43 does not use it for a bundle. Git needs its updates |

A look needs the same trust as a run. It performs processes with
`readOnly: true` and opens the secrets, so the agent never looks with a release
that it did not accept.

## 2. What belongs to a machine

### 2.1. The inventory of the source

The source has the inventory that a team also uses for runs over SSH. The
machine knows its own name, finds the host with this name, and gets the
arguments of this host:

```sh
runcil inventory args --inventory hosts.yaml --host web02 site.rcl
```

The agent does not read the inventory itself.

### 2.2. One entry scenario

The settings name one entry scenario, by default `site.rcl`. The scenario
decides what the machine gets. It knows the groups of its host through a
parameter of the type `Host`:

```rcl
import "./base.rcl" as base
import "./web.rcl" as web

param self: Host

base

web:
    when: "web" in self.groups
```

So the agent needs no file that maps groups to scenarios, and no order of
several scenarios. The language has both already. A run over SSH with the same
entry scenario does the same.

### 2.3. The name

- The name is a setting without a default. The host name is no default: it
  changes, and a copied disk has the name of its origin.
- Without a name, or with a name that the inventory does not have, the agent
  runs nothing and reports that.
- The agent makes the arguments again if a setting changed. So a corrected name
  works in the next cycle (section 5.1).
- A machine with a wrong name gets the arguments of another host. It gets no
  secret from that, because the secrets come from the machine (section 4).

## 3. Parts and rights

```mermaid
flowchart LR
    subgraph net["User runcil-fetch: network, no rights"]
        F["git fetch"]
    end
    subgraph adm["root: no network"]
        V["Verify and unpack"]
        S["Schedule, state, reports"]
        P["Start the program"]
    end
    subgraph bld["User runcil-build: no network, no rights"]
        B["runcil build"]
    end
    F -->|"a bundle of tags, through a pipe"| V
    V -->|"the files of the release, to read only"| B
    B -->|"the program, through a pipe"| P
    S --> P
    P --> M["The program in a unit of its own"]
```

| Part | User | Network | Writes |
|---|---|---|---|
| Fetch | `runcil-fetch` | Yes | A repository of its own |
| Service | root | No | `/var/lib/runcil-agent` |
| Build | `runcil-build` | No | A new empty directory for each build |
| Program | root | As the scenario needs | The machine |

- **Verification belongs to the part with root.** A part that says "this
  release is good" decides what runs as root. Another user for it would protect
  nothing.
- **The parts hand over bytes and no files.** The fetch and the build write their
  result to a pipe. The service reads it up to a limit of size and time, and
  writes its own file. So it never opens a path in a directory of another user,
  where a link could lead somewhere else.
- **The service never runs Git in a repository of another user.** The
  configuration of such a repository can start programs. The service imports the
  bundle into a repository that root owns, without hooks and without the
  configuration of the system.
- **`runcil build`, not `runcil run`.** The compiler does not run as root. The
  service keeps the SHA-256 of the program.
- **The agent calls commands**: `git`, `runcil` and those of systemd. It links
  no compiler. So it works with every version of `runcil` that has the options,
  and each command has its own limits.
- **Limits.** The fetch, the import and the build have a limit of time and of
  memory. The numbers are settings with defaults that come from measurements. The
  program of a scenario has only a limit of time: a package manager can need a
  lot of memory.
- **Old files.** The service removes them. It keeps the files and the program
  of the accepted release, and those of a run that is at work.

A program that runs as another user than root comes later.

## 4. Secrets

- The settings name a file on the machine for each secret. The program gets the
  path with `--secret-file` and reads the file itself, so the agent never has
  the value.
- The program says with `--describe` which secrets it has. It gets the options
  for these. A secret without a file in the settings stops the release before it
  is accepted, like one that does not build.
- A file that others than root can read is refused.
- Credentials of systemd are such files. The unit of the program loads them.
- The agent does not use the key `secrets` of the `runcil.yaml` in the source.
  An entry `command` there would let the source start a program as root before
  the first step.
- The settings name no command as a source of a secret in the first version.
- Vault comes in a later version. `runcil run` can start a built program with
  the secrets of a manifest, and log in to Vault with AppRole. The manifest is
  then a file of the machine that root owns.

## 5. The cycle

### 5.1. A run or a look

In the mode `apply` the cycle begins with a run as long as the accepted release
is not the applied one. This covers a new release, a try after a failure, a
release that came during a pause, and a change of the mode from `report` to
`apply`. Otherwise the cycle begins with a look. In the mode `report` there are
only looks.

**A change of the settings counts like a new release**: the waits end, the counts
of failures are 0, the arguments are made again, and no release is applied. So a
corrected name or a new path of a secret works in the next cycle. The agent
compares the digest of the settings with the one of the last cycle.

There is no setting "run every time".

After every run that ended with 0, the agent looks at once. This look has two
uses. It shows whether the scenario settles (section 7.2). And it is the
**baseline**: the steps that have work left right after a good run, such as a
process without `creates`, which a dry run cannot judge.

A later look has one of these answers:

| Answer | When | Mode `apply` |
|---|---|---|
| `none` | The status is 0 | Report |
| `differs` | A step has a difference, or a step has work left that the baseline does not have | Run |
| `unknown` | Work is left, but only in steps of the baseline, and none has a difference | Report |

The status of the program alone is not enough. A step `exec` with `creates` whose
file somebody removed gives the status 5, "cannot say", like a process that never
says when it is needed. The first one needs a run, and the second one must not
restart or deploy something every half hour. The baseline tells them apart.

**Drift in a step of the baseline is not repaired** until there is a run for
another reason. The agent cannot see it, because the dry run cannot. The status
names these steps, and a metric has their number. The author can give such a step
a guard, `creates` or a check of its own, and then it leaves the baseline.

Without a baseline the status decides: 0 is `none`, 4 is `differs`, and 5 is
`unknown`. This is so in the mode `report`, which has no runs, and after a run
whose look failed.

**A look that fails** leads to one run in the mode `apply`: somebody can have
removed a file that a later step reads, and a run makes it again. If the look
after this run fails too, no further run comes for this reason until there is a
new release. The answer is `unknown`, with the error.

### 5.2. Failed runs and failed looks

- The next try comes after 2 minutes. The wait doubles with each failure, up to
  6 hours.
- After 5 failures in a row the machine is reported as stuck. The tries go on,
  because a mirror that was down comes back.
- A new release starts at once and with a count of 0.
- After the status 2 the machine is reported as stuck at once: the arguments or
  the secrets are wrong. The tries go on with the same waits, and they cost
  little, because nothing runs before the program knows its arguments.
- Looks have a count of their own, with the same numbers. A look that comes to
  its end sets it to 0, whatever its answer is. So a few failed looks in a year
  do not add up, and a look that always fails is seen although the runs succeed.

### 5.3. Handlers

A failed run can leave handlers that were notified and did not run. The agent
keeps them until a run ends with 0, and not only from the last run to the next
one. A second run can fail before it comes to the scope of such a handler, and
then its own record does not name it.

| Since the last good run | The next run gets |
|---|---|
| Records with lines `handler`, all of the same program | `--run-handlers` with the positions of all of them |
| The same, and a new release came since then | `--run-handlers all` |
| A record without a last line: the program was killed, or the machine went down | `--run-handlers all` |
| None of these | No such option |

A position fits only the program that wrote it, and a program does not say which
handlers it has. So a new release gets `all`.

With `all`, a handler can restart a service that nobody changed. After a loss of
power the service started a moment before anyway. A handler that must not run
without need has a guard of its own.

### 5.4. One run at a time

- The agent starts one look or one run at a time.
- Against a person who starts `runcil run` on the machine only a lock helps that
  the program itself takes: [runtime#63](https://github.com/rnclang/runtime/issues/63).
  It has to cover the session `local`, because all programs of the agent work
  there. A program of the agent that finds the lock taken is no failure. The
  agent tries again after a minute.
- Without that lock, the person pauses the agent first, and ends the pause after
  their own run. The command `pause` waits for the end of a look or a run that
  is at work.

### 5.5. A pause

`runcil-agent pause` stops looks, runs and restarts for 4 hours, or for the time
that the command names, at most 30 days. There is no pause without an end: a
forgotten one is drift that nobody sees. The command takes a reason, which the
status shows. A pause has a file of its own, so it survives a restart of the
machine and an update of the agent. It does not end a run that is at work, but
the command returns only after the end of that run. Only root can set and end a
pause. The agent goes on to fetch, to verify and to build.

### 5.6. Times

| Setting | Default |
|---|---|
| Time between two cycles | 30 minutes |
| Limit for a look | 10 minutes |
| Limit for a run | 1 hour |

Each machine has its own moment inside the time between two cycles. It comes
from the name of the machine, so it stays the same.

The limits are properties of the unit of the program, `RuntimeMaxSec` and
`TimeoutStopSec`, so systemd enforces them. This works too if the run itself
removed the agent, or installed one that does not start. At the limit the program
gets the termination signal, and its hooks run. After that systemd ends what is
left.

## 6. A run that outlives the agent

### 6.1. A unit for each run

The program is not a child of the agent. The agent starts it in a transient unit
of systemd with a name that has the id of the run. A restart of the agent does
not touch that unit. When the program ends, the unit writes the exit status into
the directory of the run.

Before the start, the agent writes down what it starts. After its own start it
looks at the last run first:

| The directory of the run and the unit | The agent |
|---|---|
| A status | Takes it as the end of the run |
| No status, and the unit is active | Follows the run |
| No status, no active unit, and nothing from the program | The program did not start. This is no failure, and the cycle begins again |
| No status, no active unit, and events of the program | Takes the run as killed: a failure, and section 5.3 |

If systemd refuses to start the unit, that is a failure with the stage `start`.
The agent never starts a second program while the unit of the first one is active.

### 6.2. Files

| Below `/etc/runcil-agent` | Content |
|---|---|
| Settings | The address of the source, the track, the name, the mode, times, paths of secrets |
| `signers` | The trusted keys |
| `known_hosts` | The host key of the forge |
| The key for reading | For a private repository |

| Below `/var/lib/runcil-agent` | Content |
|---|---|
| `accepted` | One line: the tag and the commit of the accepted release, or the lowest number from the installation |
| `pause` | One line: the end and the reason of a pause |
| `restart` | One line: the release that asked for a restart, the boot id then, and the number of restarts since the last good run |
| `state` | The applied release, the digest of the settings, the baseline, the counts of failures, the next try, the pending handlers |
| `source` | The repository of the service |
| `releases/NUMBER` | The files of a release, its arguments and its program |
| `runs/ID` | For a run or a look, what was started: the release, the reason, the digest of the program, the boot id. Then the events, the output and the status |
| `records` | The records that the programs write |

- `accepted`, `pause` and `restart` keep their form in all versions of the agent,
  so that no update and no older version of the agent loses them.
- `state` has a version. An agent that does not know the version sets the file
  aside, reports that, and begins with an empty one. No release is applied then,
  so the next cycle begins with a run, with `--run-handlers all`. A pending
  restart comes first (section 6.4).
- Every file is written as a new file and renamed.

### 6.3. Updates of the agent and of runcil

Both come from the source: a scenario installs a package. The agent does not
update itself and fetches no compiler.

- The run that installs a new agent goes on, because it has its own unit.
- A scenario can remove the agent or install one that does not start. Nothing on
  the machine repairs that. A monitor sees that the time of the last cycle is
  old.
- The key `tool` of `runcil.yaml` says which versions of `runcil` a project
  accepts. A release that asks for another version does not build. So a new
  version needs two releases: the first one, 57, installs it, and the second one,
  58, asks for it. A machine that sees both at once refuses 58, because it does
  not build, and takes 57. In the next cycle 58 builds.

### 6.4. A restart of the machine

A scenario asks for a restart with `reboot`: the program ends with the status 6.
The restart is then pending. The agent writes down the release, the boot id and
the number of restarts since the last good run. The pending handlers are kept as
after a failure.

- **While the restart is pending**, the agent makes no look and no run of this
  release. A new release runs, and replaces the request.
- **After the restart** the machine has another boot id, whoever restarted it. The
  request is then fulfilled, and the rules of section 5 go on. The release that
  asked is not applied, so the cycle begins with a run.
- **That run takes the accepted release.** Mostly it is the one that asked, and
  gets the pending handlers by their positions. If a new one was accepted in the
  meantime, for example during a pause, that one runs with `--run-handlers all`.
  So the agent needs no program of an older release.
- **A pause and the mode `report`** hold this run back like every other one.
- **A limit.** After 3 restarts without a run that ended with 0 between them, the
  machine is stuck and nothing runs until there is a new release or a change of
  the settings. A `reboot` without a guard asks every time, and this ends it.

**In the first version a person restarts the machine.** The status and the
metrics show that a restart is pending.

**In the second version the agent can do it**, if the settings allow it: always,
or in a window of time each day. The default stays "never".

```mermaid
sequenceDiagram
    participant P as Program
    participant A as Agent
    participant M as Machine
    A->>P: run
    P-->>A: status 6
    A->>A: write down the release, the handlers, the boot id, the count
    Note over A: wait for the window, and for the end of a pause
    A->>M: restart
    M-->>A: the agent starts, with another boot id
    A->>P: run the accepted release with the pending handlers
    P-->>A: status 0
```

If the machine still has the old boot id 10 minutes after the agent asked for the
restart, the agent reports that and asks again in the next window. This counts as
one of the 3.

**Runs of a person** are not included. For `runcil run --remote` the status 6
stays the whole answer: the person restarts the machine and runs the scenario
again. Their secrets come from their computer, so the agent could not start the
second run anyway.

## 7. Drift

### 7.1. Three answers

Section 5.1 has the rules for `none`, `differs` and `unknown`. The report has for
each step with work left its position, its operation, and the thing that it
manages, as the events name it.

A diff can be large. It stays in the events of the look, in the directory of the
look, which only root can read. The log and the metrics have no diffs. The
program has already removed values that are not public.

### 7.2. A scenario that does not settle

If the look right after a good run finds a difference, nobody had time to change
the machine by hand. The scenario does not settle. Two steps that write one file
in different ways are an example. The answer is `differs`, and the agent also
reports the scenario as unsettled, with the steps.

Such a scenario must not run in every cycle. The wait before the next run doubles
with each run that ends like this, from the time between two cycles up to 6
hours. Drift in another step is then repaired later than usual, but it is
repaired. A look without a difference ends this state. So a service that was only
slow to start is no lasting mark.

### 7.3. Things that a scenario no longer names

The agent removes nothing. `state: "absent"` in the scenario removes a thing. In
a later version the agent compares the things that the looks of two releases
name, and reports those that the new one no longer has.

## 8. Reports

| For | What |
|---|---|
| A person on the machine | `runcil-agent status`, as text or as JSON |
| The system log | One line for each event of a cycle, and the progress of each run with its id |
| Metrics | A text file for the exporter of the machine |
| Traces | The program sends its own run with `--otlp`, if the settings name a collector |
| An audit | The records of the programs |

Each run gets the labels `release`, `commit`, `reason` and `run`, with
`--run-label`. So they are in the record and in the traces. The runs before and
after a restart have the same label `run`.

### 8.1. Values

The file of metrics has the text form of Prometheus. `runcil-agent status --json`
prints one object with the same values, under the names without the prefix
`runcil_agent_`. In addition it has the texts that metrics do not have: the reason
of a refusal, the steps, the reason of a pause.

| Metric | Value |
|---|---|
| `runcil_agent_last_cycle_timestamp_seconds` | When the last cycle ended |
| `runcil_agent_last_fetch_timestamp_seconds` | When the source last answered |
| `runcil_agent_last_success_timestamp_seconds` | When a look or a run last ended without an error |
| `runcil_agent_last_run_timestamp_seconds` | When a run last ended with 0, or 0 |
| `runcil_agent_accepted_release` | The number of the accepted release |
| `runcil_agent_applied_release` | The number of the applied release, or 0. In the mode `report` it stays 0 |
| `runcil_agent_refused_release` | The number of the newest refused tag above the accepted one, or 0 |
| `runcil_agent_info{track, commit, mode}` | Always 1. `commit` is that of the accepted release |
| `runcil_agent_drift{answer="none"}`, `"differs"`, `"unknown"` | 1 for the answer of the last look, 0 for the others |
| `runcil_agent_unknown_steps` | The number of steps that the last look could not judge |
| `runcil_agent_unsettled` | 1 if the scenario does not settle, else 0 |
| `runcil_agent_failures{of="run"}`, `{of="look"}` | Failures in a row |
| `runcil_agent_stuck` | 1 or 0 |
| `runcil_agent_paused_until_timestamp_seconds` | The end of a pause, or 0 |
| `runcil_agent_restart_pending` | 1 or 0 |

A monitor tells the machines apart like this:

| The machine | What it shows |
|---|---|
| Is well | The applied release is the accepted one, `none` or `unknown`, no failures. In the mode `report` nothing is applied, so such a machine never counts as well for a gate |
| Differs | `differs` |
| Is stuck | `runcil_agent_stuck` is 1 |
| Refuses a release | The refused release is not 0 |
| Has an old source | The last fetch is old, or the accepted release is lower than on the others |
| Is paused | The end of the pause is not 0 |
| Is off, or has no agent that works | The last cycle is old, or there is no file |

### 8.2. Rules

- The agent opens no port and sends no metrics itself.
- No metric has a label with a position, a path or a message. The status has
  them.
- If a cycle ends before a run, no record exists. The status and the log then
  have the stage, `fetch`, `verify`, `build` or `start`, and the reason.
- The agent keeps the events of the last look, and those of every look that led
  to a run, as long as the run itself. Runs are removed after 90 days.

## 9. Many machines

**A ring is a track.** The machines of the first ring follow `canary`, and all
others follow `production`:

```mermaid
flowchart LR
    M["A merged commit"] -->|"CI signs"| C["canary/118"]
    C --> C1["2 machines"]
    C1 -->|"metrics"| O["Monitor"]
    O --> G{"CI asks: have both applied 118, and are they well for an hour?"}
    G -->|"yes, CI signs the same commit"| P["production/57"]
    G -->|"no"| X["Nothing happens"]
    P --> P1["100 machines, each at its own moment"]
```

- **The gate is outside of the agent.** The job of CI asks a monitor. An agent
  never asks about other machines. A machine that reports nothing is not well,
  or a ring passes while half of it is off.
- **A stop.** A new release on the old commit stops a ring (section 1.2). A
  machine that did not get the bad release yet skips it, because it takes the
  highest number. If the bad release changed `tool`, the old commit is not enough
  (section 1.2). A pause stops one machine.
- **Another ring for a machine** is a change of the setting for the track. The
  numbers of two tracks are not compared, so the change also gives the lowest
  number of the new track (section 1.2). If it does not, the agent does nothing
  and reports that.
- **No second track to fall back to.** If its track has no good release, the
  machine works with the accepted one.
- **One machine without CI** follows one track, and a person signs its releases.
- **The key in CI.** A job that signs has a key that controls the machines. If
  the forge can start this job with a changed workflow, who controls the forge
  controls the machines. A team that does not want that lets a person sign the
  release for the large ring.

## 10. Programs from CI

This is the second version. The rest of the agent stays as it is: a release is
still a signed tag, and only the preparation differs.

1. The job of CI builds the program for each target, and makes the arguments for
   each host with `runcil inventory args`.
2. It writes an index: the path and the SHA-256 of each of these files.
3. It puts the files on a server for downloads.
4. It signs the tag. The message has a line with the SHA-256 of the index.
5. The machine verifies the tag, gets the index and its own two files, and
   compares the digests.

The server needs no trust, because the signed tag covers every byte through the
index. The number of the tag also covers "no step back". The manifest of
`runcil build --manifest` is one of the files, for a person who wants to know
what the program was built from.

A machine uses one of the two ways. A setting says which one. A small machine
needs no `runcil` and no toolchain then. Systems without glibc need this way,
because the toolchain does not run there.

In both ways the source has to hold the packages of the project in
`.runcil/packages/`. The part that builds has no network.

If a file of a release is missing or has another digest, the machine refuses the
release, like one that does not build.

## 11. A new machine

A machine needs five things before its first cycle:

| Thing | Who writes it | If it is wrong |
|---|---|---|
| The name | The scenario that installs the agent, from the inventory. On an image, the first boot | The inventory does not have it: nothing runs. It has it, for another host: the machine gets the arguments of that host |
| `signers` | The installation | No release is accepted |
| The lowest number (section 1.2) | The installation | Without it nothing runs. If it is too high, no release is accepted |
| The address, the track and `known_hosts` | The installation | The fetch fails, or finds no release |
| The key for reading, for a private repository | The installation, or the machine makes it | The fetch fails |

**With a person.** A team that has an inventory runs a scenario over SSH. It
installs the package, writes the five things and starts the service.

**Without a person.** An image has the package and everything except the name. A
script of the first boot writes the name, for example from the data of the cloud.
The lowest number is that of the day when the image was made. So a team that
withdraws a key also makes a new image.

- **The first mode is `report`.** The first cycles only look. Then a person, or
  the installation, sets `apply`. No release can set it, because the agent runs
  none. An installation for new machines can set `apply` at once.
- **`report` is no protection from the source.** A look performs processes with
  `readOnly: true` as root, and that they change nothing is only what the author
  says. So the source has to be trusted in this mode too.
- **`report` is for a beginning, not for years.** Everything that comes with a run
  does not come then: a new key in `signers`, a new host key of the forge, a new
  `runcil`, a new agent. After the first change of a key or of `tool` the machine
  refuses every release, and the metrics show it. Who keeps a machine in this mode
  has to update these four in another way.
- **Access to the source** gives no right over a machine, and a source has no
  secrets. So one key for all machines is acceptable, and simple for images. A
  key for each machine is better where a person installs it: a lost machine then
  loses access alone. The agent sees only a file with a key. The person or a job
  of the team adds the public half to the forge, and the agent does not talk to
  its API. A login over HTTPS is not in the first version.
- **The host key of the forge** comes with the installation. The agent does not
  accept an unknown one. A wrong server could not give the machine a scenario,
  but it could hold releases back.
- **`runcil-agent check`** does the first part of a cycle: it reads the
  settings, fetches, verifies, builds, and makes the arguments. It says which of
  the five things is wrong, and runs nothing.
- **The way back.** Removing the package stops the service and removes the
  program, but not a run that is at work. Removing it completely also takes the
  settings, the keys, the state and the two users. What the scenarios made stays.
  Who added the key for reading to the forge removes it there.

## 12. What the design needs from the other projects

The specification has all of these but the lock. The `runcil` command does not
have them yet:

| Part | Used in |
|---|---|
| The status 5 of a dry run. The runtime has it, and `runcil` gets it with the next packs | 5.1 |
| `--run-handlers` with positions, and `--run-label` ([runcil#700](https://github.com/rnclang/runcil/issues/700)) | 5.3, 8 |
| The name of the thing that a step manages ([runcil#706](https://github.com/rnclang/runcil/issues/706)) | 7.1 |
| The key `tool` of `runcil.yaml` ([runcil#702](https://github.com/rnclang/runcil/issues/702)) | 6.3 |
| `--describe` ([runcil#700](https://github.com/rnclang/runcil/issues/700)) | 4 |
| Secrets of a manifest for a built program ([runcil#701](https://github.com/rnclang/runcil/issues/701)) | 4, a later version |
| A lock that a program takes on its machine ([runtime#63](https://github.com/rnclang/runtime/issues/63)) | 5.4 |

## 13. Tests

The tests on real systems need at least these cases:

- a tag without a signature, with an unknown key, with an OpenPGP signature of a
  key that root trusts, with another name inside, with an old number, and with the
  accepted number and another commit;
- a machine without a lowest number, and one that changes its track;
- a new key while the machine is off for several releases;
- a source that does not answer, that never ends its answer, and a part for the
  fetch that sends something else than a bundle;
- a release that does not build, and a release that installs the version of
  `runcil` for the next one, both seen at once;
- a look with each of the three answers, a file of `creates` that somebody
  removed, a look that always fails, and a scenario that does not settle;
- two failed runs in a row with a pending handler of the first one;
- a restart of the agent before the start of the program, and of the agent and
  the machine in the middle of a run;
- a release that comes during a pause, also while a restart is pending, and a
  change from `report` to `apply`;
- a way back over a release that changed `tool`;
- a corrected name, and a path of a secret that was missing;
- a run that removes the agent and then hangs;
- an update of the agent by a run of the agent;
- `reboot` with a guard and without one, and a restart that did not happen;
- a run of a person while the agent is at work;
- an installation with a person and one from an image, and the way back.
