# Workflow — standing instructions

> **Standing instructions for any AI agent working on this repo.** They are not suggestions and not
> per-session: they hold until this file says otherwise.
>
> **They live in the repo, not in agent memory**: memory is per machine and per install, so the
> rules drift apart; a tracked file travels with the clone. An agent with persistent memory saves
> one pointer to this file, not the rules. If the owner states a new rule, it is added *here*, in that session's commit: to section 3 if it holds
> for this repo only; if it holds for every repo, ask the owner, because it enters the standard
> first (`claude-config/prompts/WORKFLOW_STANDARD.md`) and reaches the repos from there.
>
> Sections 1-2 are the portable standard, identical across every repo that adopts it. Section 3 is
> the only project-specific part: it says what "automate it yourself" and "show the
> before and the after" concretely mean *here*.

---

## 1. Session and collaboration rules

1. **Never commit without explicit approval.** Do not run `git commit` (nor `--amend`) until the
   owner gives the OK for that session's work. Finish it, show the artifact of section 2 (or, for a
   change of documents alone, summarise the diff), then ask. Branches and edits need no approval.
   **That one OK closes the session** (2026-12-17): commit, push, pull request, merge into the
   integration branch, session branch deleted, as far as section 3 goes. «Ok, solo commit» stops
   at the commit. Production is never part of it.

2. **One branch per session.** Before starting implementation work, create a new branch from the
   branch that is active at the start of the session, or from the integration branch (section 3) if that
   one belongs to an earlier session. Check which one it is; never assume `master`/`main`.

3. **One commit per session.** Everything from a session is squashed into a single commit.

4. **Always answer in Italian** when working on this repo. This applies to the conversational
   channel; code, identifiers and comments stay in English. **Every tracked document is written in
   the repo's documentation language** (2026-11-01): English in the open repos, Italian where the
   repo's documentation is Italian (its WORKFLOW.md says which). In an English-language repo, Italian
   is reserved for the UI text a document quotes, page and feature names and the owner's own words, quoted as such. A guide still in the
   other language is rewritten when a session rewrites it anyway, never in a session of its own.

5. **Questions and proposals are asked interactively** (2026-09-11). A decision that is the owner's —
   which layers to build, on which surfaces, a wording — goes through the agent's interactive
   question tool, in groups of four, one topic at a time, multi-select where the options are not
   exclusive, the recommended option first; never a numbered list of questions in prose.

6. **Figures in tests are invented and round, never the owner's** (2026-10-12). A unit-test
   fixture, an E2E decoy or a seed carries amounts like 2500, 1120, 50: the owner's real data never
   enters the repo, not even as an expected value. A copy of real data that § 3 provides for the
   captures serves them only, and phase G removes it.
   **Nothing of the owner's real data in a tracked file or a commit message** (2026-09-20, 2026-10-15; code comments
   too since 2026-11-15): a draft, comment, critique, screenshot, fixture or example sentence takes
   invented figures and generic names, never an amount, holding, account, start date or family
   detail from the real data. A public repo has no exception; a private one may waive or narrow it
   only in § 3, with the owner's decision and its date. Public data that is not the owner's (a
   listed company's published accounts) is not the owner's data.

7. **After an audit or an analysis, stop and wait for the owner's go-ahead** (2026-10-19). An audit,
   a review or an analysis ends with the findings; no file changes until the owner has chosen which
   fixes to apply and in what order (through rule 5). The independent reading of section 2 is not
   such an audit: its fixes belong to the session.

8. **Dependencies: compare at session start, upgrade in a session of their own** (2026-10-26). If
   the repo has a lockfile, a session first installs from it with every server stopped (`npm ci`,
   `pnpm install --frozen-lockfile`; 2026-11-17: the audit reads the lock),
   then runs the package manager's audit and compares it with
   `doc/guide/dipendenze.md`, which records the date of the last audit, the framework version and
   every open advisory with the owner's decision. The answer is one line: «dipendenze: invariate
   dal <data>» or «N avvisi nuovi: …». A new advisory is written into the guide with its decision,
   asked through rule 5; nothing is upgraded in that session. An upgrade is a session on its own
   branch with its own verification; never `audit fix --force` or the command an advisory suggests:
   the version is chosen and installed by hand, preferring a release at least a few days old. A
   missing guide is created by the session that notices it (`TEMPLATES.md`). A repo without a
   lockfile skips this rule.

9. **`SESSION_NOTES.md` is the session's temporary container** (2026-10-26). A working file in the
   repo root, created at the start of the session and never committed. Before the documents step it
   ends with one block per thing learned: *Cosa* (what was done), *Perché* (the decision behind
   it), *Nota* (traps and measurements, dated), *Dove va a fine sessione* (`AGENTS.md`
   if it holds for the whole repo · `doc/guide/<tema>.md` if a domain lesson · `WORKFLOW.md` if a
   session rule · `CLAUDE.md` if project state · a comment at the right line if it is the why of one
   line). The documents step, which comes before the gates, writes every entry into its
   destination and deletes the file; a note that names no destination is lost. A `SESSION_NOTES.md` still on the
   remote means a session was not closed.

10. **The commit's «Model: … · effort …» line is never asked** (2026-11-18, 2026-12-17). A session
    that implements a spec writes the model and effort the spec names; without a spec it writes its
    own model, and the effort only if it knows it. The owner says so if they changed either.

---

## 2. Verification (*collaudo*)

The session that writes a change verifies it whole, before its single commit (2026-12-17). **Every
phase, A to G, is the agent's.** The owner reads one artifact at the end and answers: OK, or what to
change. This section says what must be true; the `collaudo` skill (`~/.claude/skills/collaudo/`)
holds the scripts and the page. Where the skill is missing (a cloud session), say so and follow this
section by hand.

### Five obligations

1. **You prepare the test data.** A throwaway script, never tracked, plants **decoy words** that
   exist nowhere else in the data (*fenicottero*, *ornitorinco*). Where a list changes: zero, one
   and many rows.

2. **Run the phases in a row**, without waiting for a go between them. Stop only for a step of the
   closed list in obligation 4: one step per message, with the exact command or page and its
   expected outcome.

3. **State the expected outcome before running, not after**: otherwise the reading bends to fit what
   happened.

4. **Automate every check.** Drive a real browser with a test identity, and verify against the
   database or the HTTP response, never the look of the page alone. See a new check fail once before
   you trust it. A guard takes the pair: one's own resource accepted, someone else's refused, same
   shape. **Only these steps are the owner's**: production · a real login (OAuth, MFA, a protected
   preview) · a real phone or device · a call to a paid model or service · paper · hardware or
   secrets. A spec names the step and its reason. A text that asks more of the owner is out of date:
   this list wins, and the session corrects it in the files it edits anyway.

5. **Show the before and the after in one artifact, then ask for the OK.** Before the first
   edit, capture on the starting code every screen that will change. At the end, capture them again
   with the same script, data, clock and widths. Use the copy of real data § 3 names, or fixtures
   when that copy lacks the state to show. With nothing visible, the pair is a measure or an answer,
   before and after. Captures of real data live only in the scratchpad and in the private artifact,
   never in a tracked file.

### The phases

| | Phase | What it establishes |
| --- | --- | --- |
| **A** | Invarianza | What worked before still works |
| **B** | Cambio di contesto | The new role or state is really active |
| **C** | Comportamento nuovo | It does what it must, and not what it must not |
| **D** | Sotto la UI | The same rules hold when the route is called directly |
| **E** | Casi negativi | Someone without rights is refused, with the right error |
| **F** | Prima e dopo | It looks, answers and reads right to the person who uses it |
| **G** | Ripristino | Configuration restored, fixtures and scripts removed |

Skip a phase that has no object, and say so. What a phase finds becomes a test. Phase F is three
checks:
- **Look**: open every pair yourself, beside probes for overflow, widths and console errors.
- **Use**: real clicks and keys on every control that changed. It answers, or says beside itself why
  it is off; a field keeps a long and a decimal value; the page holds still while content arrives;
  the time from click to answer is compared with the before.
- **Read**: list every new word, label and figure with what it counts. Recalculate each new figure
  from the raw data, not with the app's code. An agent that has not read the spec says what it
  understands. A rule of the owner's that the spec does not state becomes a question in the artifact,
  with the figure beside it: two at most.

**An anomaly blocks the commit**, even seen once: a wrong figure, a lost write, a control that does
not answer. Explain it and fix it, or put it at the top of the artifact for the owner to decide.
Never file it as a blind spot.

### The independent reading

After the last change to the code, read-only agents that have not seen the conversation compare the
diff with every criterion, decision and shared contract of the spec, and look for who else reads the
data it changes. Another agent tries to refute each finding. Fix what stands, with its test, and have
the fixes read again, until a round finds no runtime defect; after three rounds, what is left goes to
the owner. The same commit moves what is still true into the guides and deletes the spec: no later
session retires it. A step left to production stays in the series index until it is done.

### The suite and every long run

**Documents first, suite last** (2026-11-22). Finish every edit, documents included, before the
gates. Change nothing in the repo while the suite runs; if a file changes after, run it again.
**One launcher, one waiter** (2026-12-17): the skill's `corsa.mjs` runs it in view in the Terminal
panel, output not redirected; its wait, in the background, ends when the run ends, dies, goes silent
or loses a service. Write no other wait. Reds that follow a dead service are not results.
**A browser suite on a shared backend gives each worker its own data** (2026-11-26): a database,
project or tenant picked by the worker's index and seeded alike. Specs name no backend or session by
literal (one helper does), read nothing another file wrote, wait on conditions and not on time; the
trace is kept only on a retry; the whole run uses a production build. The worker count is measured,
and a test green only at its retry is read like a red. § 3 carries the line `Browser tests: workers <N> ·
isolation <mechanism> · whole run <wall> on <date> (<tests> tests)`; `workers 1` gives its reason.
Nothing else runs on the machine while the suite is measured or gated.

### The artifact

One private page in plain words, checked at 1280 and 390 before it is shown, its link in the last
message. In this order: what is asked of the owner and what could go wrong · what changes, for whom
and from when · what needs the owner's eye (words, figures, look) · the pairs, most important first,
identical ones counted in one line · the defects found · the phases · **what was not covered, and who
covers it** · the steps left to the owner. If the owner asks for a change, capture again the pairs it
touches and update the same page: the capture and seeding scripts stay in the scratchpad until the commit.

### Closing

`node ~/.claude/processi-collaudo.mjs` is the first gate (2026-11-09): zero, or none starts. Close
only what this session started; another session's processes are never touched, unknown ones only on
the owner's yes. The outcome is one line in `CLAUDE.md`; the signals, with one line on the defects
found and by whom, go in the commit message. *A verification that was not recorded counts as not
done.*

---

## 3. What this means in THIS repo

The rules above are the standard. This section is the local translation of obligations 4 and 5 — it
changes from repo to repo and is the only part to rewrite when the tooling changes.

### The commands (installed on 2026-10-24 unless the column names a later spec; that spec's row is real once it is implemented)

| Purpose | Command | Since |
| --- | --- | --- |
| Collaudo count (first gate) | `node ~/.claude/processi-collaudo.mjs` — zero collaudo trees and forgotten services (the Next `dev`/`start` server), or the gates do not start (§ 2) | 2026-11-14 |
| Types | `pnpm typecheck` (`tsc --noEmit`) | 2026-10-24 |
| Lint + format | `pnpm lint` (`biome check .`; `pnpm lint:fix` to write) | 2026-10-24 |
| Unit tests | `pnpm test` (Vitest, `TZ=Europe/Rome` set by `vitest.config.ts`) | 2026-10-24 |
| Build | `pnpm build` (`next build --webpack`, kept for the service worker) | 2026-10-24 |
| Browser tests | `pnpm test:e2e` (Playwright on a production build on :3100, `file:e2e.db`; fake Blob and Anthropic behind `E2E_FAKE_SERVICES=1` since 2026-10-26, which also turns the rate limit off) | 2026-10-24 |
| Database | `pnpm db:generate`, `pnpm db:migrate`, `pnpm db:studio`, `pnpm db:seed` (the two seed users, with invented houses, supplies, bills and self-readings); `pnpm db:migrate:prod` (production, reads `.env.turso-prod`) | 2026-10-24 / 2026-10-25 |
| Market references | `pnpm riferimenti:update` (ARERA, writes `data/riferimenti/*.json`), `pnpm riferimenti:pun -- <AnnoYYYY.zip> [--prod]` (GME zip downloaded by hand; writes `local.db`, or production with `--prod`, which reads `.env.turso-prod`) | 08 |
| Blob housekeeping | `pnpm documents:prune` (dry run; `-- --delete` removes orphan files; `-- --prod` targets production through `.env.turso-prod`) | 2026-10-26 |
| Fixtures | `pnpm fixture:bills` (rewrites the synthetic bill PDFs in `tests/fixtures/bills/`) | 2026-10-26 |
| Icons | `pnpm icons` | 09 |

Gates before a commit, in this order: `node ~/.claude/processi-collaudo.mjs` (the collaudo count: zero, or nothing starts), then `pnpm typecheck && pnpm lint && pnpm test && pnpm build`,
then `pnpm test:e2e` (it builds its own production server: no dev server may run beside it). A red
one stops the session. pnpm is the package manager (`packageManager: pnpm@11.22.0`,
`corepack enable`); Node ≥ 22.

Browser tests: workers 2 · isolation one `e2e.db` shared, the seed users read-only, every writing test signs up its own user (paths in `tests/e2e/helpers.ts`) · whole run 2,1 min on 2026-11-28 (81 tests)

The suite and the whole Vitest run go through `corsa.mjs` (§ 2) without `--porte`: the suite starts
its own servers (:3100 and :3101), and the database is a file (2026-12-17).

### The isolated environment

- **Database**: `TURSO_DATABASE_URL="file:local.db"` in `.env.local` is the development database;
  unit and repository tests use a fresh temp **file** per test with the real migrations
  (`createTestDb()`, never `:memory:` — AGENTS.md § Gotchas); Playwright uses `file:e2e.db`
  rebuilt by its global setup. Production Turso is reached only through `.env.turso-prod`
  (gitignored, 2026-10-25), read by `pnpm db:migrate:prod` and by the scripts that take `--prod`
  (`riferimenti:pun`, `documents:prune`); never by exporting variables into the shell. Without
  `--prod` those scripts refuse a database URL that does not start with `file:`.
- **Blob**: development uses its own private store (`segnabollette-files-dev`, 2026-10-25), never the
  production one; tests and Playwright never touch Blob (fake store behind the container).
- **Anthropic**: tests and Playwright never call it (fake extractor behind the container, fixture
  extractions in `tests/fixtures/extractions/`). A real extraction happens only in a
  verification, after the owner's OK, with its estimated cost stated first (≈ 0,30 $ per bill
  with `claude-opus-5-5`); in the app an extraction starts only from the «Estrai» button, which
  shows the estimate.

### Test identities, and the before and after (obligations 4 and 5)

- `pnpm dev` on :3000 with `.env.local` (`SIGNUP_ENABLED="true"` locally). `pnpm db:seed` creates
  two seed users, `seed-a@example.test` and `seed-b@example.test`, password `seed-password-1`,
  with invented houses, supplies, bills and self-readings (round numbers, decoy words). The
  throwaway Playwright script of a verification logs in with `POST /api/auth/sign-in/email` (with an `Origin` header)
  and saves `playwright/.auth/<user>.json` (gitignored), then opens the page already
  authenticated. Isolation checks use the pair: seed A's resource (must open) and seed B's
  resource (must be refused) with the same request.
- **The before and the after** (2026-12-17) are captured by the `collaudo` skill on that server
  and that seed, at 390 × 844 first and at 1280 (the suite's `mobile` and `desktop` projects). In
  the plan, `accesso` is the sign-in form itself (email and password, no OAuth, no MFA):
  `{ "url": "/accedi", "passi": [["scrivi", "Email", "seed-a@example.test"], ["scrivi", "Password",
  "seed-password-1"], ["clic", "Accedi"]] }`. The pages: `/`, `/forniture`, `/forniture/<id>`,
  `/bollette`, `/bollette/<id>`, `/bollette/<id>/modifica`, `/bollette/nuova`, `/bollette/carica`,
  `/bollette/importa`, `/bollette/da-rivedere`, `/bollette/revisione/<id>`, `/letture`,
  `/impostazioni`, `/accedi`, `/registrati`.
- **Out of reach of a capture**: a real extraction (a paid call; the fakes are in
  `doc/guide/estrazione.md` § 12) and what only a phone does (below).

### The owner's steps here

The closed list of § 2, obligation 4, as it falls in this repo (2026-12-17):

- **Production**: merging into `main` (it deploys: Branches, below); `pnpm db:migrate:prod`, before
  the merge that needs the new schema; a script run with `--prod`; what a spec measures in
  production after its merge. The session runs a production command only on the owner's yes to
  that command.
- **A real phone**: camera capture on Android and iPhone (since 2026-10-26), installing the PWA and
  the offline queue on a real device (with spec 09): a probe cannot press "Add to Home Screen".
- **A paid call**: a real extraction (≈ 0,30 $ per bill with `claude-opus-5-5`), its estimated cost
  stated first (The isolated environment, above).
- **One more, the owner's decision of 2026-10-24**: the yearly GME zip of the PUN is downloaded by
  hand (the GME terms of use forbid an automated download); the session runs the import on the
  path the owner gives.

### Inspecting real data state

`pnpm db:studio` on `local.db`; a throwaway `tsx` script with `createDb({ url: 'file:local.db' })`
(never `src/lib/db/client.ts`, which is server-only); in
production a throwaway `tsx` script with `loadProductionTarget()` and `createDb`, `SELECT` only,
printing counts and ids, never the owner's names or emails (2026-10-25). Blob: `vercel blob list --prefix users/`
on the store of the environment in question. Never judge an outcome from the page alone when a
row can be read.

### Branches

`main` is the default and the integration branch **and production** (a merged PR deploys, since 2026-10-25).
One branch per spec (`feature/NN-slug`, named in the spec header), one squashed commit, one PR to
`main`; the monthly ARERA refresh (spec 08) uses `feature/riferimenti-<YYYY-MM>`. No `develop`, no
preview deployments: the ignored build step of `vercel.json` skips the build of every branch other
than `main` (verification runs locally, and in production after the merge).
**The owner's «ok» stops at the pull request, opened** (2026-12-17): commit, push, PR. The merge is
the owner's, or the session's when the owner writes «ok, unisci» (`gh pr merge <n> --merge`: a
merge commit, like every spec so far, `git log origin/main --merges`). The next session deletes
the merged branch. A fix found after the merge goes on its own branch `fix/<slug>`, one squashed
commit and a PR, like any change to `main` (2026-10-25: the `ignoreCommand` fix `4b5ee0a` went to
`main` directly, a one-off the owner accepted).

### Where things are recorded

- **SESSION_NOTES.md**: untracked scratch file in the root, created at the start of every session
  and deleted at its end. Before the OK is asked it ends with one block per thing learned or
  decided: *Cosa* (what was done) · *Perché* (the decision behind it) · *Nota* (traps and
  measures, each with its date) · *Dove va a fine sessione* (AGENTS.md if it holds for the whole
  repo · `doc/guide/<tema>.md` if it is a domain lesson · WORKFLOW.md if it is a session rule ·
  CLAUDE.md if it is project status · a comment on the right line if it is the why of a line).
  Every item is written to its destination before the file is deleted.
- **What a spec owes to production is the owner's, after the merge** (2026-10-24, specs 05–09;
  revised 2026-10-25; amended 2026-12-17, the owner's decision on the method): a session has one
  commit, made before the merge, and no closing commit. The production steps a spec names (a
  migration before the merge, an import, the closing measure) are given to the owner one per
  message, with the expected outcome, while the session is still open. What is left stays in the
  spec's row of `doc/v1/00-INDICE.md § 5` (in `CLAUDE.md` → Latest once the series is closed): the
  next session takes it out when it finds it done, and writes outcome and gotchas where they belong.
- **The outcome of a verification** goes in `CLAUDE.md § Current Status → Latest`, one line, and
  replaces the previous entry; the session's signals (test counts, E2E runs, skipped phases) go in
  the commit message. During the v1 series the same status is written in `doc/v1/00-INDICE.md § 5`
  (the spec's file leaves with the commit, 2026-12-17).
- **`Draft Release Temp.md`** (public repo: the session that changes the app maintains it): a GitHub
  Release draft that accumulates until the owner tags. Model: title `# Draft release`, a quote
  line with the date range, then groups per area of the app in navigation order (Casa, Bollette,
  Letture, Forniture, Impostazioni, Import, Riferimenti di mercato, PWA, Deploy), each a bullet
  list of `- Added/Fixed/Improved …`, two sentences at most, user-facing English, no file names,
  no owner data, never that a spec was done. Ceiling 60,000 characters.
- **Nothing of the owner's data in a tracked file, commit message or PR** (rule 1.6, no exception:
  public repo). No real bill, POD, PDR, invoice number, supplier account, address or amount: bill
  fixtures are synthetic and generated (`pnpm fixture:bills`), test numbers invented and round.
  Real bills used in a verification stay outside the repo (`Downloads\bollette-campione\` or the
  owner's own files) and leave no trace in the database after phase G.
