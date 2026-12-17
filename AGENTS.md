# deployed-on-a-prayer: notes for coding agents

## What the product is: Macaroni (read this first)

**Macaroni** is the product's name, and its line is **"Anything to cloud, as reviewed code."**
It started as "MaC, Migration as Code", but migration is only one thing it does, so don't
describe or brand it as a migration tool.

What it is, underneath: **a reviewed sequence of code run across different repos**, planned by
agents and executed by a deterministic runner. A pipeline is a list of steps (checks, scripts,
Terraform, data moves), each pinned to a reviewed commit in its own repo. Build checks it,
Rehearse runs all of it in a rehearsal environment and undoes it (and proves the undo), Deploy
runs exactly the rehearsed commits in production. Whatever that sequence builds, it gets the
same guarantees. So the use cases include, equally:

- migrating a service (the demo: ClaimsAdjudicationService from on-prem Oracle to AWS),
- standing up infrastructure on its own (networks, databases, queues, roles),
- launching a new service end to end (infra, code, deploy, access, smoke tests across repos),
- setting things up: IAM, tool access, service-to-service integrations.

When you write product copy, docs, UI text, prompts or pitches, say "Macaroni" and "pipeline"
and lead with "anything to cloud". Use "migration" only for a migration use case.

**Names that stay as they are** (they're identifiers, renaming them breaks things): the GitHub
org `MaC-aroni`, the Python package `backend/mac/`, the API prefix `/api/mac`, the spec file
`migration.yaml` and `apiVersion: mac/v0.x`, the `mac-migrations` repo, CLI `mise run mac ...`.
`MAC.md` and the design doc are hackathon-era context: their technical decisions still hold,
their "Migration as Code" framing doesn't.

**Website:** https://mac-aroni.com (landing page and a clickable demo of this console at
`/try`, running on recorded runs in the browser). It's hosted on Fly as the app
`mac-migration-as-code`, separate from this repo.


Hackathon project: FastAPI backend in `backend/`, React + Vite frontend in `frontend/`.
Prod is one Fly.io app at https://deployed-on-a-prayer.fly.dev: FastAPI serves `/api` and the
built frontend (see `Dockerfile`, `fly.toml`). Locally, `mise run dev` runs the frontend
against the live backend, and `mise run dev-local` runs both on this machine.

**First-time setup or a broken local environment:** follow `.claude/skills/setup-dev/SKILL.md`.

**The MaC runner** (`backend/mac/`) builds, rehearses and deploys `migration.yaml` pipelines.
Read `docs/runner.md` before changing it or writing a repo it runs. It must stay deterministic:
no model calls in `runner.py` or `executors.py`. Any step failing undoes everything. Run the
tests with `mise run test`.

**The company knowledge base** (the fictional Prayerwell Health's Confluence docs) is drafted
in `demo-data/confluence/` and published with `mise run mac publish-knowledge demo-data/confluence`.
The agents plan migrations from it and cite it, so it must agree with the demo pipeline;
`backend/tests/test_knowledge.py` checks that. Change both together.

**The agents** (graph, planner, guide writer, code writer) are in `docs/agents.md`. Keep their
rules in code (citations, documented repos only, the code writer's limits), not only in prompts.

**Working on the UI?** Read `UI.md` first.

**The UI talks to the runner only through `/api/mac`** (`backend/app/mac_api.py`), whose
contract is `docs/api.md`. Keep that doc in sync when you change the API. The server enforces
the run rules; the UI shows its answers instead of re-implementing them.

## Repo and team

- Repo: https://github.com/MaC-aroni/deployed-on-a-prayer (public, in the MaC-aroni org).
  Clone with `gh repo clone MaC-aroni/deployed-on-a-prayer`.
- Maintainers (repo admins): ob1-can-obi, Elathius, Zafeer-R. **Every merge to `main` deploys to
  prod** (`.github/workflows/deploy.yml`); maintainers can also re-run it by hand (Actions → Deploy).
  The deploy restarts the machine at once: runs in flight are cut off (pipelines are undone, agent
  runs fail), so merge between runs.
- PRs need no review: anyone with write access merges once CI passes.
- Only ob1-can-obi has access to the Fly app, so API key values and Fly problems go to them.

## Rules

- **HARD RULE, no exceptions: every change goes through a branch and a PR into `main`.**
  This applies to everyone (humans and coding agents, maintainers included) and to every
  change, however small (typos, docs, config, hotfixes).
  - Never commit or push directly to `main`, and never force-push it.
  - If you are on `main`, create a branch first (`git checkout -b <type>/<short-name>`),
    commit there, push it, and open a PR with `gh pr create --base main`.
  - If a direct push to `main` is attempted or has happened, stop and tell a maintainer
    instead of "fixing" it with a force-push.
  - No review is needed: merge the PR once CI passes.
- **Read `plan.md` before starting work.** It logs every change the team needs to adapt to.
  If your PR changes how others work (setup, commands, conventions, the spec or runner
  behaviour, things removed), add an entry at the top of its "Entries" in the same PR,
  and update its "Current state" table if that changed.
- Don't add AI attribution to commits: no `Co-Authored-By: Claude ...` (or any other agent)
  trailer, and no "Generated with ..." lines in commit messages.
- Never put API keys in code, and never commit `.env` files. New keys: add the name to
  `backend/.env.example` and tell the user to send the value to ob1-can-obi,
  who manages the Fly secrets.
- Run tools through mise (`mise run ...`, `mise exec -- <cmd>`) so the versions pinned in
  `mise.toml` are used.
- Python dependencies: edit `backend/requirements.in`, then `mise run lock`. Never hand-edit
  `backend/requirements.txt`. The lock is universal, so it covers every OS.
- The frontend calls the backend only through relative `/api/...` URLs. Vite forwards them
  to `BACKEND_URL`, which `scripts/dev.py` sets. Don't hardcode backend hosts or ports.
- All backend routes go under `/api`. Every other path serves the frontend, so new pages are
  added in `frontend/src/App.jsx`.
- CI must pass before a PR can merge: `python -m ruff check --select E9,F63,F7,F82 .` and an import
  of `app.main` in `backend/`, `npm run build` in `frontend/`, and a gitleaks secret scan.

## Cross-platform code

Teammates develop on macOS and Windows; CI and prod (Fly, Docker) run Linux. Code must work
on all three, and passing on one laptop proves nothing about the others.

- **File name case:** macOS and Windows ignore case, Linux doesn't. An import of
  `./home.jsx` for `Home.jsx` works locally and breaks CI and prod. Match case exactly in
  every import, `open()`, static file path and URL to a file. When renaming only the case
  of a file, use `git mv`, or git on macOS/Windows won't notice.
- **Paths:** build them with `pathlib.Path` in Python and `path.join` in Node, anchored to
  the file (`Path(__file__).resolve().parent`), not the current directory. Never hardcode
  `/` or `\` separators, absolute paths like `/Users/...` or `C:\...`, or `~`.
- **Scripts:** write tooling in Python (stdlib only, like `scripts/`) and expose it as a
  `mise.toml` task. No bash or PowerShell scripts, and no shell-only syntax (`&&` chains,
  `export`, `$VAR`) in `package.json` scripts.
- **Subprocesses:** pass argument lists, not shell strings (`subprocess.run([...])`, not
  `shell=True`). Find executables with `shutil.which`, since `npm` is `npm.cmd` on Windows.
  A virtualenv's programs are in `.venv/bin` on macOS/Linux and `.venv\Scripts` on Windows.
- **Files:** open text files with `encoding="utf-8"`, since Windows defaults to another
  encoding. Line endings are normalized to LF by `.gitattributes`; don't fight it.
- **Packages:** before adding a dependency, check that it supports Windows. If it doesn't,
  add an environment marker in `requirements.in` (for example `; sys_platform != "win32"`)
  and make the code work without it.
- **Environment variables:** read them in code (`os.environ`, `process.env`) or `.env`
  files. Don't document commands that set them inline (`FOO=1 cmd` doesn't work on Windows).
- **Ports and hosts:** use `localhost` and the existing ports (backend 8000, frontend 5173).
  Fly serves on 8080 inside the container.
