---
name: symfony-major-upgrade
description: Upgrade a Symfony application to a new major (or minor) version, e.g. 6.4 → 7.4 or 7.4 → 8.x, end to end - composer constraints and deprecations, third-party bundle majors, Flex recipe updates one commit per package with safe conflict resolution, checks in every environment (dev, staging, prod...), Doctrine migration namespace moves, and the merge request description with its deployment procedure. Use this skill whenever the user talks about upgrading or migrating Symfony, bumping symfony/* packages, running `composer recipes:update`, fixing outdated or conflicting Flex recipes, or writing the MR of a Symfony upgrade, even if they only ask for one of these steps.
---

# Symfony major upgrade

The goal is a branch where Symfony and its recipes are up to date, every environment still boots, and each change can be
reviewed on its own. Recipes are templates for new projects: the project's own configuration always wins, and the user
decides every real conflict. Talk to the user in their language; write code comments, commits and the MR in English.

Official Symfony upgrade guides: https://symfony.com/doc/current/setup/upgrade_major.html

## Before starting

1. Read the project instructions (`CLAUDE.md`, `AGENTS.md`, docs) and your memories for this project. They override this
   skill: forbidden databases, QA commands, commit format, accepted risks you must not re-flag.
2. Find the command runner and use it everywhere: Makefile targets (`make composer c="…"`, `make sf c="…"`),
   `docker compose exec php …`, or the Symfony CLI. Below, `<composer>` and `<console>` stand for it.
3. List the environments: `grep -rhoE "when@[a-z]+" config | sort -u`, plus the `APP_ENV` values in compose files and CI.
   Custom environments (e.g. `staging`) are where an upgrade breaks without anyone noticing in dev.
4. Check that `git status` is clean and that you are on a dedicated branch.
5. Ask where the user is: they may have done the package upgrade already and only need the recipes.

## Phase 1: Deprecations free

All deprecations, from the project code, must be removed before the major upgrade.

To find them, run `<console> debug:container --deprecations`, check the `deprecation` log channel, and the profiler. Check also in each environment, because some deprecations are only triggered in certain environments.

In some cases deprecation are in a third-party bundle, in this case check if the bundle could be upgraded on the current Symfony version (e.g. 6.4 → 7.4) without breaking the project :
  - If yes, upgrade it and check if the deprecation is gone.
  - If no, ask the user if they want to keep the bundle and live with the deprecation, or remove it from the project. You can prevent the user if a newer version of the
  bundle is compatible with the new Symfony version, so they could upgrade it after the Symfony upgrade.

## Phase 2: Composer packages

- Read the `UPGRADE-X.Y.md` / `CHANGELOG.md` of the components and bundles in use (`vendor/symfony/*/CHANGELOG.md`).
- Bump `extra.symfony.require` and the `symfony/*` constraints in `composer.json`.
- `<composer> update "symfony/*" <other packages> -W`.
- Upgrading the other packages with `<composer> update <package>`.
- Use lint tools and QA commands to check the project still boots and works in every environment.
- Commit: `chore: Upgrade to Symfony X.Y`.

## Phase 3: Flex recipes

`<composer> recipes -o` lists the outdated recipes. Handle them one package at a time, in list order:
`recipes:update` refuses to run on a dirty tree, so each package is committed before the next one.

### Loop for each package

1. `<composer> recipes:update <vendor/package>` (if the output looks empty, run it again unfiltered: the container may
   be down or `.env` may be broken, see "Docker pitfalls").
2. Give the files back to the host user if the container runs as root (see "Docker pitfalls").
3. Show the change: `git status --short --untracked-files=all`, `git diff HEAD -- . ':!symfony.lock'`, and the content
   of new files.
4. Classify the change:

   | Case | Example | Action |
   |---|---|---|
   | Harmless | schema header, comment, config removed because it is now the default, root-key move with the same values | verify, commit |
   | Root-key conflict | `framework.mailer` → `mailer:` | keep the project values under the new root key; auto-resolve only if the user agreed (offer "ok + auto" the first time) |
   | Clean merge that breaks the setup | duplicated markup, env not allowed, custom config dropped | stop, warn, propose |
   | Real conflict | the recipe replaces custom providers, handlers, connections | stop, warn, propose |

5. Verify what the recipe touches, in every environment when the config differs per environment:
   `<console> debug:config <extension> --env=<env>`, `<console> lint:container --env=<env>`, `debug:router`
   (save the output before and after to files and `diff` them), `debug:firewall`, `debug:scheduler`, `lint:twig`,
   `lint:yaml`. `debug:config` failing with "Unrecognized option" is the fastest way to catch a bad resolution.
6. Commit only that recipe's files and `symfony.lock`: `chore: Update <vendor/package> recipes`.

### What to check in each diff, even without conflict markers

- **Removed config**: confirm the value is the new default. Read the option in the bundle (`grep -n "'option_name'"`
  in `vendor/<package>/**/Configuration.php` or `*Bundle.php`) or run `debug:config` after the change. Watch defaults
  that depend on `kernel.debug`: they differ in a custom environment that runs with or without debug.
- **Env processors**: the recipe writes `%env(X)%` where the project uses custom Env Processors, `file:`, etc.
- **Custom environments**: `Kernel::getAllowedEnvs()` listing only `prod`, `dev`, `test` makes other environments throw at boot.
- **Bundle structure**: an option the recipe puts at a level the project does not use (DoctrineBundle:
  `profiling_collect_backtrace` at the `dbal` root is rejected when `connections:` is set; `identity_generation_preferences`
  at the `orm` root is rejected when `entity_managers:` is set).
- **Templates**: a recipe line added next to the project's equivalent (`importmap()` rendered twice), a whole layout
  replaced by the skeleton, scripts loaded from a CDN without `integrity`.
- **Logging**: handlers sent to `php://stderr` where the project logs to files (or the opposite).
- **Security**: providers, firewalls or `access_control` replaced by the template: the app would become public.
- **Moved files**: e.g. migrations to `src/Migrations` with a new namespace. Check the entrypoint, CI rules, QA paths and
  the database state; read `references/doctrine-migrations-namespace-move.md`.
- **New files** (`AGENTS.md`, `.symfony.local.yaml`...): ask whether to keep them; they can contradict the project's
  tooling or its `CLAUDE.md`.
- **`.env`**: new variables (`APP_SHARE_DIR`, `DEFAULT_URI`...). You may not be allowed to read it: tell the user which
  recipe changed it.

For a target in Symfony 8.x, read `references/symfony-8.2-recipes.md`: it lists what each recipe changed during a real
7.4 → 8.2 upgrade and the traps found.

### Reporting a conflict

Keep it short and decidable, then wait for the answer:

```
Recipe 9/24, symfony/mailer: conflict, I stop here. 8/24 committed (last: bb32b68).

Conflict in config/packages/mailer.yaml:
- yours: framework.mailer.dsn = '%env(docker_secret:MAILER_DSN)%'
- recipe: root key `mailer:` (new form in 8.2), with '%env(MAILER_DSN)%'

Proposed: root key, keep your Docker secret.
  mailer:
      dsn: '%env(docker_secret:MAILER_DSN)%'

Next step: answer "ok" (or "ok + auto" to let me resolve this kind of conflict alone and list them at the end).
```

Give options (A/B/C, "ours"/"theirs"/"union") with a recommendation when there is a real choice, and say what breaks if
the recipe version were taken as is.

### Resolving

- Remove the markers with an edit that keeps the project version, the recipe version or the union. Check with
  `git diff HEAD -- <file>` that only the intended lines changed (an empty diff means "ours" exactly).
- `git restore` and `git rm -f` may be denied by the permission system: edit the file by hand instead, or give the user
  the command to run with `! <command>`.
- `.env`: if you cannot read or edit it, the user resolves it. Then check that no marker is left without printing the
  content: `grep -c '^<<<<<<<\|^=======$\|^>>>>>>>' .env`.

## Docker pitfalls (Symfony Docker / FrankenPHP template)

- The php container runs as root: files written by composer or the console become `root:root`, and the user cannot
  edit them. `recipes:update` also writes `.git/objects` as root, so `git add` fails with "insufficient permission for
  adding an object". After each recipe update:
  `docker compose exec -T php sh -c 'find .git config src templates public migrations -user root -exec chown <uid>:<gid> {} +'`
  (`<uid>:<gid>` from `id -u` / `id -g` on the host).
- Conflict markers in `.env` break every `docker compose` command (Compose parses `.env`). Until it is resolved, use
  `docker compose --env-file /dev/null exec …`.
- If the container is stopped, ask the user before `make up` / `docker compose up --build`: the entrypoint can run
  migrations or other steps that the user wants to watch.
- The entrypoint usually runs `doctrine:migrations:migrate` on start: a change to the migrations path or namespace must
  be reflected there, and in the database state before the deployment.
- Read-only checks against the app's own dev database are fine when the project allows them. Never touch other
  databases from the session. To validate a write query, run it where it matches 0 rows, or run its
  `SELECT` part only.

## Phase 4: final checks

1. `<composer> recipes -o` lists nothing.
2. Project QA (e.g. `make qa`): `lint:twig`, `lint:yaml`, QA tools, `composer audit`, and `importmap:audit` with AssetMapper. Fix what they report.
3. `<console> lint:container --env=<env>` for every environment.
4. No root-owned file left in the project:
   `find . \( -path ./vendor -o -path ./var -o -path ./.git \) -prune -o -user root -print`.
5. Update the version in the project docs (`CLAUDE.md`, `docs/`, `README`): one `docs:` commit.
6. Recap for the user: the commits, the conflicts resolved alone, and what they still have to check (an `.env` change
   you could not read, visual changes, the deployment procedure).

## Phase 5: merge request description

Write it in English, in a temporary directory (the session scratchpad), not in the project, and give the absolute path.
If the user has to run something at deployment, prefer a manual procedure in the MR over one-shot lines in the
entrypoint: one-shot code needs a second release to be removed.

```markdown
# Upgrade Symfony A.B → X.Y

## Content
- `<hash>`: Symfony X.Y and its dependencies.
- Flex recipe updates, one commit per package (`chore: Update <package> recipes`).
- Other commits worth a mention.

## What changes
- **Topic**: what changes for the developers or the deployment, one bullet per topic (moved files, root keys,
  allowed environments, new defaults, removed options, new security settings).

## Deployment procedure (required)   <- only if needed
Why it is needed, then numbered steps per environment, the commands to copy, how to check, how to roll back.
```

