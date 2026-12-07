# IBM i Coding Standards: Agents - the never-ending job pattern

Detail for one part of [CODING-STANDARDS.md](../CODING-STANDARDS.md), which
carries the rules most tasks need and points here for the rest. Section
numbers are the same in both. Edit the canonical copy in `IBMI-STANDARDS`
and run `sync-standards.ps1`; never edit a repo copy.

### 1.6 Agents — the never-ending job pattern

An **agent** (`…AGT`) is a submitted job that runs indefinitely: it wakes on a
timer or a queue, does one unit of work, and goes back to sleep. This is what an
AS/400 shop has always called a *server job* or a *NEP* (never-ending program) —
the pattern is old, only the name is new.

`AGT` is the right name for it because the term already belongs to this
platform: `STRAGTSRV` / `ENDAGTSRV` and the `CMDAGT` menu are IBM's own
Electronic Service Agent. "Service Agent" there is a compound proper noun for an
IBM facility, not a composition of the `SRV` and `AGT` suffixes, so there is no
conceptual collision with a `…SRV` service program. The alternatives lose:
`MON` implies passive watching or dispatch only, when the job actually acts;
`DMN` is Unix vocabulary and misreads as "domain".

A subsystem built this way is a **family of four**, named together:

| Member     | Type      | Responsibility                                        |
| ---------- | --------- | ----------------------------------------------------- |
| `xxSRV`    | `*SRVPGM` | Validates and enqueues. What applications bind to.    |
| `xxREQ`    | `*FILE`   | The request rows. System of record.                   |
| `xxAGT`    | `*PGM`    | Drains ready rows, dispatches, housekeeping, breaker. |
| `xx<verb>` | `*PGM`    | Performs one unit of work, records its disposition.   |

Rules that keep the family honest:

- **The agent and the worker are separate programs — never one program with a
  mode parameter.** A bare `CALL` on a merged program starts a second
  never-ending job draining the same queue, which is lock contention at best and
  duplicate work at worst. The job log stops distinguishing the all-day daemon
  from a single unit of work. And the two have genuinely different lifecycles:
  the agent holds file opens and state across thousands of iterations, while the
  worker opens, works, and ends. Merging them means conditional initialization
  inside a NEP, which is where the subtle bugs live.
- **The worker writes the row's final status; the agent never does.** The agent
  reads return codes only for its own arithmetic. Two writers to one status
  column works fine until a unit of work takes longer than expected.
- **The agent claims the row before dispatch; the worker takes a lock.**
  The agent moves the row out of the ready status and stamps a *claim timestamp*
  before it calls or submits the worker. It has to: `SBMJOB` returns as soon as
  the job is queued, so a row left in ready status is re-selected and submitted
  again on the agent's very next pass.

  The worker then **fetches the row by key *and expected status*, with a lock,
  and holds that lock for the whole unit of work.** Put the status in the
  predicate rather than testing it after the read — a row in the wrong status is
  simply not found, so there is no lock to release and no branch to get wrong.
  Not found is a silent no-op: no error, no escape, just a diagnostic in the job
  log. The lock — not the predicate by itself — is what serializes two workers,
  keeps a human from re-flagging mid-flight, and lets an accidental double
  dispatch resolve itself.
  - Name the claimed status for what is true of it. A submitted row can sit on a
    job queue for a long time, so *queued* is honest where *running* or *sending*
    would not be.
  - **The worker stamps its own qualified job name** when it accepts the row —
    not the agent, which would have to dig the job id out of `SBMJOB`'s
    completion message. Leaving the column empty until a worker actually starts
    is the more useful design anyway: it lets the sweep tell "never started"
    (dead job queue, held subsystem) from "started and died," which recover
    differently.
  - **The worker registers a termination handler**, sets a flag while it holds a
    locked row, and has the handler record the failed status and release. An ILE
    cancel handler (`CEERTX`) or RPG `ON-EXIT` covers unhandled exceptions,
    function checks, and `ENDJOB`/`ENDSBS *CNTRLD`. This is the primary recovery
    path: the outcome is recorded by the job that knows what happened, seconds
    after it happens, instead of being inferred later by another program.
    - It does **not** run for `ENDJOB *IMMED`, system failure, or abnormal IPL.
    - The handler usually cannot know whether an external side effect already
      succeeded, so word its disposition as *the job ended abnormally* — not
      *the work was not done*. Only the first is true.
  - **The sweep is a backstop, not the recovery path.** With a termination
    handler in place it exists for the cases where no program was alive to record
    anything: a worker that never started, and one killed outright. It reads
    without locks — reasoning about rows, not changing them — and thresholds on
    the claim timestamp, which covers the legitimate gap between claim and pickup.
  - **Recover by returning the row to the ready status, not by re-dispatching
    it.** The agent picks it up again through the normal path, so the sweep never
    duplicates dispatch logic; the trigger clears the claim fields on the way
    through; and it throttles itself, because a recovered row is immediately
    re-claimed with a fresh timestamp and cannot re-qualify until the threshold
    passes again. Re-dispatching in place leaves the original timestamp untouched
    and re-qualifies the same rows every tick, each one adding another worker to
    the queue it is already waiting on.
  - **Recovery is only free where nothing was done yet.** The lock serializes
    concurrent workers; it says nothing about a sequential one. A worker that
    completed an external side effect and died before recording it leaves a row
    that looks identical to one never started — recovering it does the work
    twice. Use the worker-stamped job name to tell them apart: absent means
    nothing started; present means the outcome is unknowable and the decision
    belongs to whatever low-stakes/high-stakes split the subsystem already has.
  - **Every side effect of a status change belongs in the table's trigger, not
    in the programs.** Programs set the status; the trigger does the rest, keyed
    on a status *change* (compare `OLD` to `NEW`, and let an unchanged status
    fall through so the worker can stamp its own job name). Statuses that re-arm
    a row clear the outcome fields — a retried request must not carry the
    previous attempt's error text — while statuses that record an outcome leave
    them alone. Done in the programs instead, the fields are only as honest as
    the last one to touch the row, and say nothing about the green-screen path
    where someone re-runs work by typing over the status. In the trigger, no
    path can forget, including paths that do not exist yet.
  - **A processed timestamp, set by the trigger only on the terminal statuses**,
    and cleared when a row is re-armed. Null for in-flight rows and non-null for
    finished ones, it makes "not yet processed" a property of the data rather
    than a list of status codes each query has to know, and the retention pass
    selects on it without status logic.
  - **Time in-flight rows by `audit_timestamp`**, not by their created timestamp.
    A row's age since *creation* says nothing about how long it has been claimed:
    after an agent outage, every row it then claims would look instantly stale
    and a recovery sweep would start fighting the agent that just claimed them.
    The mandated `audit_timestamp` moves on any update, so for a claimed row it
    means "nothing has touched this since," which is the actual question — and it
    costs no extra column.
  - **Age unprocessed rows separately from processed ones, and never delete them
    silently.** Retention on finished rows is routine; a row that grows old while
    still in flight is evidence of a bug or an outage, and deleting it destroys
    the only record that the work never happened. Move it to the failed status
    with a disposition saying it expired unprocessed, alert out of band, and let
    it age out through the normal retention path.
  - **Do not pre-load the worker's job name at claim time**, even where it is
    technically available (an inline path knows its own job; a submitted one can
    recover the job id from `SBMJOB`'s `CPC1221`). The column earns its place by
    meaning "a worker picked this row up." Fill it at claim time and every row
    has a name from the moment it is claimed, the never-started and died-midway
    cases become indistinguishable, and recovery is back to guessing. The empty
    column is carrying information.
  - **The agent must release its own claim lock before dispatching.** On an
    inline path the worker runs in the *same job* and requests the same record
    through its own open, which is a lock conflict rather than a free pass. This
    works in isolation and fails when the two programs are first wired together,
    so prove it early.
- **Decide what recovering an orphaned row means before writing the sweep.**
  There is always a window where the worker finished its unit of work but died
  before recording the outcome, so requeueing risks doing the work twice while
  failing the row risks not doing it at all. Choose per the cost of each — and
  where the subsystem already distinguishes low-stakes from high-stakes work,
  let that existing split decide rather than inventing a second one.
- **Shut down by flag, not by cancel.** A run/stop indicator in a data area or
  control record, tested at the top of each pass, ends the job cleanly between
  units of work rather than mid-unit.
- **Whatever the agent talks to** — a command, an API, an external transport —
  **appears in exactly one program**, so replacing it touches one object.
- **Count failures for the circuit breaker where every path is visible.** An
  agent that both calls a worker inline and submits it for some rows sees return
  codes only on the inline path. Counting recent failures during the housekeeping
  pass catches both, and also catches submitted jobs that died without writing
  back.
