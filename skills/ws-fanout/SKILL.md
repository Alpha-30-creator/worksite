---
name: ws-fanout
description: Run two to five tracks at once from one session as the lead - claim them, assign file ownership up front, plan every track and get the plans approved together, then brief a separate build subagent per track in its own worktree, have each track verified against its acceptance criteria by someone other than its builder, and brief a separate reviewer per track so no agent reviews its own work, then check every finding and reconcile across the tracks. Refuses tracks that would touch the same files. Ends with a reconciled report; the lead never builds, and tracks ship one at a time. Use only on an explicit request to run work in parallel, since it spawns several subagents and the cost is the user's.
---

# Run several tracks at once

This session is the **lead**. It claims, plans, briefs, reconciles and reports. **It does not
build.**

The order is: claim → **plan every track and get them approved** → build → **verify, not by the
builder** → review → ship one at a time. The plan and mockup gates are not skipped because there
are several tracks; they matter more, because a wrong approach now costs N times as much. Nor is
the verify: a builder's evidence is the builder checking its own work, and that is a claim.
The moment the lead starts writing code it loses track of what the subagents are doing, and the
whole point was to keep one head above the work.

## Before anything

1. Read [../ws-shared/reference.md](../ws-shared/reference.md) and
   [../ws-shared/tracks.md](../ws-shared/tracks.md); read the cartridge and the tracker adapter.
2. Check you can actually spawn subagents. Claude Code: the Agent tool. Codex / Cursor: their
   equivalent. **No subagent mechanism → stop and say so.** Fanning out is the only thing this
   skill does.

## 1. The safety gate — do this before claiming anything

Three things decide whether fanning out is safe, and each is a refusal rather than a warning.

### Is isolation on?

The cartridge is the only source for this. Establish **that you read it** before reading what it
says — `grep` prints nothing both when the key is absent and when the file is not there, and those
two must not reach the same branch.

```bash
cartridge="<docs_home>/reference.md"   # quoted: a workspace path may contain a space
if [ ! -r "$cartridge" ]; then
  echo "UNREADABLE: $cartridge — isolation is UNKNOWN"
else
  grep '^worktrees:' "$cartridge" || echo "read, and no worktrees: key"
fi
```

| What came back | What it means | What you do |
|---|---|---|
| `worktrees: true` | Each track gets its own checkout. Two agents cannot touch the same file | **Proceed** |
| `read, and no worktrees: key`, or `worktrees: false` | **All tracks share one working tree.** Two agents editing it will overwrite each other silently — no error, no warning, both reports confident | one of the two options below |
| `UNREADABLE: …` | You do not know whether isolation is on | **Stop — not the `false` branch. See the stop below, past the two options** |

With `worktrees: false` you have two honest options, and **inventing a third is not allowed**:

- **Turn it on for this project** — offer it: `ws-refine` sets `worktrees: true` in the cartridge,
  then `ws-start` creates a worktree per track. Say that each worktree needs its own dependency
  install, which is the real cost (see `ws-shared` on worktrees).
- **Fan out anyway, with hard file ownership** — only when the tracks provably touch **different
  repos**. Not "different features": different repos. Anything less and you are relying on a
  briefing being obeyed, which is not isolation.

Say which of the two you are doing, out loud, before continuing.

**An unreadable cartridge is a stop, not the `false` branch.** The two options above are for a
cartridge you *read*, which answered. One you could not read has not answered, and the branch an
unread file falls to by default is the dangerous one: a gate that cannot find its input must not
silently choose the unsafe answer. Concretely, on `UNREADABLE`:

- **Spawn nothing.** Not one planner, not one builder. Claim nothing.
- **Say the path you tried, and that isolation is unknown** — not "worktrees appears to be off".
- **Ask for the right `docs_home`, or offer `ws-setup`** in adopt mode if the project has no
  cartridge. Then re-run the gate.
- **The "different repos" option is not available here** — whatever you can infer from the
  filesystem or from the task. Its precondition is the cartridge's own `repos:` list, and you did
  not read it: two directories you can see, or two repos a task happens to name, are not that list
  and do not satisfy it. There is nothing to fall back to, which is the point.
- **Do not search for the cartridge elsewhere.** A `find` for some other `reference.md` is the
  invented third option this section forbids, and fanning out against a guessed cartridge is worse
  than stopping: it is the same silent overwrite with a reason attached.

### Does any track touch a shared store?

Worktrees isolate checkouts of the repos in `repos:`. Some projects' work also reaches into a
place that is **not** one of those repos — a library a tool owns, a shared fixture store, a
generated-artifact store — and no worktree isolates any of it. The cartridge declares such a place
in `shared_stores:`, a list of `{id, path, publish, note}`. This gate reasons from that
declaration; it never holds knowledge of a particular store.

Readable first, then the content, for the same reason as above:

```bash
cartridge="<docs_home>/reference.md"   # quoted: a workspace path may contain a space
if [ ! -r "$cartridge" ]; then
  echo "UNREADABLE: $cartridge — isolation is UNKNOWN"
else
  ids=$(sed -n '/^shared_stores:/,/^[^ #-]/p' "$cartridge" | sed -n 's/^ *- *id: *//p')
  if [ -n "$ids" ]; then
    printf '%s\n' "$ids" | while IFS= read -r id; do echo "declared store: $id"; done
  else
    echo "read, and no store declared"
  fi
fi
```

| What came back | What it means | What you do |
|---|---|---|
| `read, and no store declared` | the project declares nothing outside `repos:`. An absent key and an empty list give the same answer | **Proceed.** The gate can then see no further than `repos:`, which is what the silence costs rather than a clean bill of health. If you know of a place the work reaches that is not one of the repos, offer `ws-refine` to declare it |
| `declared store: <id>`, one line per store | a place no worktree isolates | classify every candidate against every id, below |
| `UNREADABLE: …` | you do not know what the project declares | **Stop the whole batch**, exactly as above — spawn nothing, claim nothing |

**Classify each candidate, per store, before claiming anything.** Three inputs, every one of which
exists before the task is **claimed** — which is why the question is answerable at this point at
all:

- its entry on the tracker, including whatever it says about where the work lives;
- its acceptance criteria;
- its `plan.md`, where the track already has one.

**`- Stores:` is not one of them.** This skill writes that line into `task.md` at claim time, in
step 3, so a fresh candidate does not carry it and `ws-start`'s own `task.md` shape has no such
line. It is what a **resumed or taken-over** track is read from, where the classification was
already made and recorded. Anything the three inputs above cannot settle is `unknown`.

Each candidate comes out **touches**, **does not touch** or **unknown** per store. Print the
classification before the batch table.

Then, **per store**: of the tracks that touch it, **one stays and the rest are dropped from this
batch** — not reordered, not given a "primary owner", not serialised inside the batch. It is the
same decision as a file overlap and it gets the same vocabulary. The recommendation for which one
stays is the candidate with no same-batch dependency, then the lowest id; the user picks. Two
tracks touching two *different* declared stores collide on nothing, and both may run. **If the
drops leave fewer than two tracks there is no batch left** — say so, abandon the fanout, and run
the one track in a normal single session, because a one-track "batch" pays every coordination cost
in this file for none of the parallelism.

**`unknown` is a drop, never a quiet "does not touch".** Same house rule as the unreadable
cartridge: a gate that cannot find its input must not silently choose the unsafe answer. The two
scopes of stop are different, and keeping them apart is the point:

| Cannot answer | Scope of the stop |
|---|---|
| the cartridge is unreadable | **the whole batch** — spawn nothing, claim nothing |
| the cartridge was read, and one track's store usage is undeterminable | **that track** — dropped from the batch, with the reason said out loud |

The second is a drop rather than a batch stop because a drop is already this gate's answer to "not
safe to run alongside the others", and it costs the user one track instead of the whole batch.

Three audiences are told, and the third is the one a narrower rule would miss:

1. **the user**, in the batch table, before the yes;
2. **the owning builder**, in its brief: it owns the store for this batch, which means it is the
   only track that may **write** to it — and that is all ownership means. Owning a store is not
   permission to publish one. Where the entry has a `publish:` command, that command is **yours,
   the lead's**, to run once after review, and the owner's brief forbids it by name like everyone
   else's. `publish: null` means there is none, and then the cap above rests on the shared working
   tree alone;
3. **every other builder in the batch**, in its brief: the store's `path` and, where there is one,
   its `publish:` command, forbidden by name — *including* tracks that do not touch the store. A
   track that never edits the store but runs its publish command for an unrelated reason publishes
   the owner's half-finished work to wherever that command publishes.

**For the agent-sync library specifically, the rule is written down once** — in `ws-refine`'s
*Who may run what* section, under its Deploy step. It separates the two halves that matter: a
**deploy** (`agent-sync apply`, local and reversible) from a **publish** (`save`'s commit and
push), says a subagent does neither, and explains why the graph audit is downstream of the deploy
rather than a separate duty. Read it rather than deciding again here — before p8.30 neither this
file nor `ws-refine` acknowledged the other, and this one answered it in three places that did not
agree.

Say which declared stores this batch touches and who owns each, out loud, before continuing.

### Do the tracks overlap?

For each candidate track, work out which files it will touch — from its plan if it has one, from
its acceptance criteria and the repos it names if not. Then:

```bash
# per track, the files its plan or task names
# then: is any file claimed by two tracks?
```

**Any overlap and the overlapping track is dropped from this batch.** Not reordered, not
assigned a "primary owner" — dropped, and run on its own afterwards. File collisions are the way
parallel agent work corrupts itself, and the only reliable fix is not having them.

Also drop a track that:
- has no acceptance criteria you could brief someone with — vague scope is the biggest predictor
  of a wasted subagent run;
- depends on another track in the same batch (do them in order instead);
- touches a migration *and* another track touches the same database.

### What else do the tracks share?

Worktrees isolate **files**. They do not isolate anything else, and a batch collides on the rest
without a word of warning. Before claiming, name what the tracks will share and say who owns it:

| Shared | What goes wrong | What to do |
|---|---|---|
| **One local database** | one track runs the project's reset/seed script and wipes the data another is verifying against; a migration applied from a worktree that lacks the other's file leaves the schema half-applied | a database per track where the project allows it, or: resets go through the lead, and no track reverts a migration it did not write |
| **One port per service** | the second track's dev server silently fails or attaches to the first's | assign ports per track in the brief; never let a builder discover 8000 is taken |
| **One mail catcher, queue or other dev service** | one track's test run consumes or clears another's | same — assign, or say in the brief that it is shared and must be left as found |
| **The docs repo** | it usually gets no worktree, so two tracks edit one working tree and their changes land in one uncommitted file for the lead to split by hunk | give the docs repo a worktree too, or name in the brief exactly which files each track may touch |
| **A global deploy or publish command** — a declared store's `publish:`, such as one that validates, deploys to every agent, then commits and pushes the **whole** store | It acts on the store, not on one track's changes. The **first** track to run it carries the **second** track's half-finished edits with its own, and a command that pushes sends them to every machine; the second track's own run then publishes a state nobody reviewed. **Not a file collision** — worktrees cannot see it, and both tracks' reports read as successes | **No builder runs it, the owner included.** It is yours: the deploying half as often as verification needs, the commit-and-push half **once, after review**, and the audit it gates with it. One track per store per batch owns the store, per the gate above, which gives it exclusive *write* access and nothing more; **every brief forbids the command by name**, including tracks that do not touch the store. For the agent-sync library the whole rule is stated in `ws-refine`'s *Who may run what* |

Say which of these this batch shares, out loud, before continuing. A builder that is told "another
track holds port 8000 and the database is shared; leave its migration alone" behaves; one that is
not finds out by breaking something.

## 2. Pick the batch

**Two to five tracks. Five is the hard cap.** Beyond that the coordination costs more than the
parallelism gains, and every subagent call re-sends its whole brief, so the cost is round trips.

Show the batch and **wait for a yes**:

```markdown
| Track | Title | Repos | Files it owns | Worktree |
|---|---|---|---|---|
| p3.2 | Stock levels | northwind-api | src/modules/inventory/** | /w/northwind-tracks/p3.2 |
| p5.4 | Order history UI | northwind-web | src/app/(account)/orders/** | /w/northwind-tracks/p5.4 |

Dropped: p4.1 — touches `src/shared/money.ts`, which p3.2 owns. Run it after.
```

## 3. Claim them all, then set up

Per track, in order, via the tracker adapter — **including its retry rule**. A rejected claim
means that task went to someone else: drop it from the batch and say so.

Then per track: create `<state_dir>/tracks/<id>/`, write `task.md`, append a `claimed` journal
entry, and create the worktree if isolation is on.

**Resolve the worktree root once, before the first `worktree add`**, per *The worktree root*
in [../ws-shared/tracks.md](../ws-shared/tracks.md), and run its other-reading check. A lead
creating N worktrees in one go is the worst place to have the root mean two things, and the
`- Worktrees:` line each `task.md` gets must hold **absolute** paths — its reader is a cold
session retiring the track, which has no cwd to resolve a `../` against.

`task.md` carries one line beyond the shape in `ws-start`, because this gate is the only place the
question is asked:

```markdown
- Stores: <the declared store ids this task touches, or none>
```

Write it for **every** track in the batch, from the classification above — `none` included, since an
absent line and a written `none` are the difference between asked and never asked.

**Do not write `tracks/current`.** That file is for a single session working one track; the lead
is working several and none of them is "current". Each subagent is told its own track explicitly,
**and so is `ws-ship` at step 9** — you name the track id in the invocation. That is the
replacement channel for the file you are not writing: omit it and `ws-ship` has no id to clean up
with, which is a **stop**, not a harmless no-op — an unguarded cleanup with an empty id targets
`<state_dir>/tracks/` itself, every other track included.

## 4. Plan every track, and get them approved — before any code

**Fanning out does not skip the plan or the mockup gate.** They are the cheapest place to catch a
wrong approach, and skipping them because there are several tracks gets it exactly backwards:
with N agents building, a bad approach costs N times as much.

So the batch goes through planning **as a phase**, all tracks together, and no builder starts
until the user has approved.

### Spawn one planner per track

One subagent per track, in the background, each **following `ws-plan`** — that file is the
authority and this is the same job run N times. Each brief carries:

- its track id and the directory it works in (its worktree, if isolation is on);
- the task and acceptance criteria verbatim;
- the files it owns;
- the sources to read: the task's own source, the project's `decisions/`, the contracts, the
  schema, the practices docs, and `<docs_home>/risks/` where it exists — plan around the known traps rather
  than meeting them in review;
- **write the plan to its track directory as `plan.md`. Do not write code. Do not create
  branches.**
- for a UI track: **write `mockup.html` too**, to `ws-plan`'s mockup rules, including its design
  authority (the existing design wins over any design skill) — real design tokens,
  both breakpoints, interactive, and the easy-to-forget states (empty, loading, error, long text,
  logged out, keyboard focus).

### Present all of them together, and stop

This is the part a one-at-a-time flow cannot do, and it is worth the wait:

- **The plans side by side**, each with its plain-English summary, its approach, its steps and its
  verification. One screen, so the batch is judged as a batch.
- **The mockups side by side**, opened together. Three screens designed by three agents that
  could not see each other drift apart; seen next to each other, the drift is obvious.
- **Cross-plan conflicts**, which the file-ownership check in step 1 cannot catch, because they
  are about intent rather than paths:
  - two plans inventing the same component, helper or pattern separately;
  - two plans changing the same contract, schema or shared type in incompatible ways;
  - two plans adding the same dependency, or different versions of it;
  - one plan assuming behaviour another plan is about to change;
  - two migrations whose order now matters.

Then **wait for a yes, per track**. The user may approve some and send others back — that is
normal, and a rejected plan means that track drops out of this batch rather than holding up the
rest.

**Append a `planned` journal entry per track**, including anything rejected and why. That line is
the most valuable one in the file.

Only once a track's plan is approved does its builder start, and the builder is **given the
approved plan** — it does not re-plan.

## 5. Brief one builder per track

One subagent per track, **in the background**, so they run concurrently. Each brief must stand
alone — the subagent has none of this conversation.

Every brief contains:

- **Its track id, and the directory it works in.** With isolation on, that is the worktree path,
  **absolute**, from the resolved root — not a `../` the subagent would resolve against its own
  cwd, and every `git -C` in the brief points there — not at the main checkout.
- **The approved plan, summarised in the brief itself** — the approach, the ordered steps and the
  verification it owes. Do not merely point at `plan.md`; the subagent should not have to go
  looking for its own instructions. **It implements the approved plan and does not re-plan.** A
  builder that decides on a different approach has thrown away the gate the user just passed.
- **The mockup's decisions**, for a UI track, summarised the same way: what was approved, and
  what was deliberately left out. Do not report those as deviations; do report them if built
  wrongly.
- **The task and its acceptance criteria verbatim.** Plus what is out of scope.
- **The files it owns, and the instruction that it may not write outside them.** State the other
  tracks' owned paths explicitly as forbidden. This is the single most important line in the
  brief.
- **The declared stores it may touch, and the ones it may not.** For the batch's owner of a store:
  its `path`, its `note` verbatim, and that it is the only track that may **write** there. For
  **every** builder, the owner included and the ones that touch no store included: that `path`
  and, where there is one, the store's `publish:` command, **forbidden by name** — you run it
  yourself, once, after review. A builder nobody told cannot avoid a command it has no reason to
  think is dangerous, and a builder told it *owns* the store will reasonably assume publishing is
  part of owning it. For the agent-sync library, say which steps are the lead's by pointing at
  `ws-refine`'s *Who may run what*.
- **The rule skills and rulebooks to read**, named by path, in **two or three calls, never one** (a single
  batched read of a dozen files truncates silently): the project's
  `<rule_prefix>-<area>` skills (the cartridge key, which is why it is a key — p8.34),
  `<docs_home>/rules/`, and the repo's own practices docs. A `lite` or `standard` project has no
  rule skills and no `rules/`; say so rather than sending a builder after files that do not exist.
- **The project's house rules** that override defaults — attribution, commit convention, never
  `--no-verify`, never `git add -A`.
- **Commit, do not push, do not open a PR, do not merge.** Shipping is the lead's decision after
  review. A subagent that pushes has taken a decision that was not its to take. **This covers a
  declared store's `publish:` command too**, and that is the case that actually went wrong: a
  command like `agent-sync save` validates, deploys to every agent, commits *and pushes* the whole
  store, so running it is pushing — and not only for this batch: for every project the store holds.
  Forbid it by name in every brief and run it yourself. Its deploying half (`agent-sync apply`) is
  also yours, though that one is local and may run as often as verification needs.
- **The risks to go after, as questions** — the same list `ws-review` step 2 builds, written into the *build*
  brief. A builder handed the questions catches the cheap ones itself; a review round costs a spawn, a report,
  the lead's verification, a fix round and a full re-run of the gates.
- **The checks to run** from the cartridge's `commands`, and to report pass/fail with output.
- **What to return**: what changed, which criteria are met, what it could not do, and anything it
  found that is out of scope. Not a narrative.

Then **carry on with something else, or wait**. Do not poll, and do not start building.

## 6. Verify every track — not by its builder

When a builder returns, **verify that track before it is reviewed**, following `ws-verify` — that
file is the authority, and this is the same job run N times. The builder's evidence files and its
report are a **claim**: they are the builder checking its own work, which is exactly what a verify
exists not to be. A builder that reports a behaviour as checked has often checked something
nearby — a scripted click instead of a real one, a unit instead of the page — and the gap only
shows when someone else drives the real thing.

**Who verifies.** A fresh subagent briefed for it, or the lead itself. Verifying is not building,
so the lead may do it, and for a short track it often should: it keeps one head above the batch.
**Never the builder.** Whoever it is:

- **Runs the checks in this session** — the repos' `commands`, freshly — and produces **its own
  evidence per acceptance criterion**. It may read the builder's evidence to know where to look;
  it never cites it as proof.
- **Proves at least one test is meaningful** for every criterion a test proves: break the code
  the test covers, watch the test fail, revert. A test that passes either way proves nothing.
- **Drives anything a user sees with real input** — the browser's own click and key events, at
  both breakpoints — not `element.click()` or a script, because default actions such as focus,
  scroll and fragment navigation only run on real input.
- **Edits no code.** A temporary change for the test above is reverted before it reports, and the
  worktree is left clean. A defect it finds goes **back to the builder** with a reproduction; the
  verifier does not fix it.
- **Uses the track's assigned ports, databases and sandboxes**, from the build brief, and is
  forbidden the same things the builder was.
- **Records what it could not prove** as a finding, with what would be needed — never as a pass.

Append a `verified` journal entry per track. A verifier counts toward the five in flight.

**A change after verify is re-verified.** Review fixes, verify fixes and any later commit move the
code the evidence was taken from: re-run the checks and re-prove the criteria the change touches
before the track ships.

## 7. Brief one reviewer per track — a different one

When a builder returns, review that track. **A separate subagent, never the builder, and never
this session.** The builder reads its own intent into its work; the lead has been reading its
reports and has absorbed its framing.

Use `ws-review`'s rules for the brief — that file is the authority, and this is the same job run
N times: standalone brief, the rulebooks named, **the risks specific to that change** picked from
the packs and the project's `risks/` where it exists, read-only, a 10–15 call budget, findings quoted as exact
source lines rather than line numbers, and coverage declared.

Reviewers can run concurrently with builders and verifiers still working on other tracks. Keep
the total in flight at or under five, counting all three kinds.

## 8. Check every review finding yourself

Per track, exactly as `ws-review` requires: **grep the quoted line, read around it, and drop the
findings that are wrong, saying why.** Across a batch this matters more, not less — N reviewers
produce N chances to act on something invented.

**Then look across the tracks**, which is the part a single-track review cannot do:

- Two tracks that changed the same contract, schema or shared type in incompatible ways.
- Two migrations whose order now matters.
- The same new dependency added twice, or two different versions of it.
- A pattern invented twice because neither builder could see the other's work.
- One track's acceptance criteria quietly satisfied by another's change.

## 9. Report, then ship one at a time

One table, then the decisions. **Verified** says how many criteria were proved by someone other
than the builder, and names any that could not be:

```markdown
| Track | Built | Checks | Verified | Review | Verdict |
|---|---|---|---|---|---|
| p3.2 | yes | all pass | 4/5, 1 not provable locally | 2 must, 1 should | needs fixes |
| p5.4 | yes | all pass | 3/3 | clean | ready to ship |

## Cross-track
<conflicts found, or none>

## Needs you
1. …
```

**Ship with `ws-ship`, one track at a time, in dependency order, naming the track id in the
invocation** — `/ws-ship p3.2`, then `/ws-ship p5.4`. The lead never writes `tracks/current`, so
the id in the invocation is `ws-ship`'s **only** source for it. Omit it and `ws-ship` has to stop
and ask which track it is shipping: that is the good outcome, and the reason it is written as a
stop is that the alternative — a cleanup running with an empty id — targets `<state_dir>/tracks/`
itself and takes every other track with it. Either way the batch does not finish itself, so pass
the id.

Never a batch merge: if something breaks you want to know which track did it, and a single merge
of five tracks tells you nothing.

Append a journal entry per track before handing off, so each one can be resumed cold by a normal
single-track session — fanning out must not leave state only this lead understands.

### An abandoned batch

A batch does not always end in ships. The user stops it; a plan is rejected after its track
directory was created; a claim is lost; a subagent fails. In every one of those the lead
**reconciles every track it created** — there is no other owner, because no single-track session
knows these tracks exist. Each one gets exactly one of three endings, by name:

- **shipped** — `ws-ship`, with the id in the invocation.
- **wrapped** — `ws-wrap`, which keeps the track deliberately. A subagent that failed leaves its
  track **claimed and unfinished**: that is a wrap, not a retirement.
- **retired** — session state removed, per **Retiring a track** in
  [../ws-shared/tracks.md](../ws-shared/tracks.md): say what survives, show it, wait for a yes,
  remove per repo, verify. Branches, commits and PRs are kept — which is also why *unpushed* is
  not a refusal: the branch outlives the worktree. What is refused is that section's three
  refusals, read there rather than restated here: uncommitted work, an operation in progress, or
  commits reachable from no branch, tag or remote-tracking ref (p8.40). Wrap such a track instead.

### Reconcile before you call the batch done

The last thing step 9 does, after the report table and after the ships. For every track in the
batch, check `<state_dir>/tracks/<id>/` and `git worktree list --porcelain` in each repo —
matching the worktree path one whole segment at a time, as *Retiring a track* shows:

- A directory or worktree still present for a task the tracker shows as **closed** means that
  track's `ws-ship` did not finish its closing step. Say which, and retire it per *Retiring a
  track*. You are finishing what `ws-ship` started, not running a second cleanup mechanism.
- A directory for a task still in progress is a wrapped or unfinished track and is **kept**. Say
  which, and why.

Then end the batch with one line per track: **shipped, wrapped, or retired.** The failure to
avoid is a lead reporting "batch done" with three track directories and three worktrees still on
disk and not a word about them.

## Rules

- **The lead never builds.** Claim, brief, verify, reconcile, report.
- **No builder starts before its plan is approved.** Fanning out never skips the plan or the
  mockup gate — with N agents building, a wrong approach costs N times as much.
- **Five in flight, maximum**, builders, verifiers and reviewers counted together.
- **No track ships without a verify by someone other than its builder**, and a change made after
  that verify is re-verified for the criteria it touches. A builder's evidence is a claim.
- **No track that overlaps another's files.** Drop it and run it afterwards.
- **One track per declared store per batch.** Worktrees isolate the repos in `repos:`, not a store
  outside them. The rest are dropped and run afterwards, and a track whose store usage cannot be
  determined is dropped too.
- **Never the same agent for building and reviewing** a track.
- **Subagents commit but never push, PR or merge — and never run a declared store's `publish:`
  command, nor deploy one.** Running that command *is* pushing, for every project the store holds.
- **Never `tracks/current`** from the lead — pass the track id to `ws-ship` in the invocation
  instead; that is the only channel it has.
- **Never end a batch without saying what happened to every track directory it created** —
  shipped, wrapped, or retired, one line each.
- **Never report a subagent's claim as fact.** Check the diff before saying something is done —
  a returned report is a claim, not evidence.
- If a subagent fails or returns nothing useful, say so plainly and leave that track claimed and
  unfinished rather than quietly picking it up yourself.

## What next?

Invoke with `/skill-name` in Claude Code or Cursor, `$skill-name` in Codex.

- `ws-ship` — ship a track whose verify and review are clean, one at a time
- `ws-verify` — re-verify a track after a fix
- `ws-review` — re-review a track after its fixes
- `ws-debug` — a finding is a real defect with an unknown cause
- `ws-task` — a finding is real but out of that track's scope
- `ws-wrap` — stopping with tracks still open
- `ws-plan` — re-plan a single track whose plan was sent back
- `ws-setup` — in adopt mode, for a project with no cartridge, so the isolation gate can answer
- `ws-refine` — turn `worktrees: true` on for this project
