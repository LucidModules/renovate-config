# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) presets for projects built on the
[LucidModules Docker images](https://hub.docker.com/u/lucidmodules). Public, so every Renovate runner can read
it without a token. It holds rules only: no secrets, no runner.

## Presets

Projects extend **`default`** only; it combines the presets below in the right order:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["https://raw.githubusercontent.com/LucidModules/renovate-config/master/default.json"]
}
```

The raw URL avoids GitHub API rate limits on shared CI IPs.

### `default`

`lucidmodules-images`, then `security`. The order matters: `enabledManagers` is replaced, not merged, so
`security` (which adds `composer` and `npm`) must come last.

### `lucidmodules-images`

Keeps pinned `lucidmodules/*` image tags up to date:

- finds `lucidmodules/<image>:<tag>` in `.gitlab-ci.yml`, compose files and Dockerfiles, and Dockerfile `ARG`s
  marked with a comment on the line above:
  ```dockerfile
  # renovate: image=lucidmodules/docker-laravel-php
  ARG DOCKER_LARAVEL_PHP_VERSION=8.5.13-frankenphp1.13.6
  ```
- compares `docker-laravel-php` tags (`8.5.13-frankenphp1.13.6`) by PHP version, then FrankenPHP version;
- compares `docker-magento2-php-new-relic` tags (`8.3.37-12.13.0.43`) by PHP version, then New Relic agent version;
- puts **patch** updates in one MR per project, for a Maintainer to merge (automerge is off for now);
- puts **minor/major** updates (PHP 8.5 → 8.6, Composer 2.10 → 2.11) in a separate MR that waits for review;
- proposes only tags already published, with no cooldown, because these images *are* the security fix.

### `security`

Composer and npm **security fixes only**, no ordinary version bumps:

- checks `composer.lock` and `package-lock.json` against the [OSV](https://osv.dev) advisory database and opens
  one MR per vulnerable package, updated to the lowest fixed version, labelled `security`, once that version
  is **at least 24 hours old**;
- OSV covers **direct dependencies only**, and it learns about PHP advisories days after Packagist (it copies
  them from the GitHub Advisory Database once GitHub has reviewed them). So **lock file maintenance** runs every
  day before 04:00 UTC: it refreshes both lock files within the existing version constraints and picks up
  fixed releases whether or not OSV knows the advisory yet. The project's daily `composer audit` (Packagist) is
  the alarm;
- a Maintainer merges both.
- **waiting times** keep a freshly compromised release out of the lock files; most are found and pulled
  within hours or days:
  - **Composer: 24 hours**, in security-fix MRs and in lock file maintenance. PHP libraries handle requests on
    the live server, so a known hole is the bigger risk. In lock file maintenance the wait is set in each
    project's `composer.json`, not here: Renovate can't pass an age limit to Composer, but Composer 2.11+
    enforces its own: `"config": { "policy": { "cooldown": { "period": "24 hours" } } }`. A project without
    that setting gets **no** Composer wait there.
  - **npm: 7 days** in lock file maintenance. Renovate runs npm with `--before=<7 days ago>`, so it takes no
    npm package, direct or indirect, published in the last 7 days. npm gets its own lock file maintenance MR
    (*npm lock file maintenance*): Renovate takes a branch's settings from its first update, and in a shared
    branch Composer's would come first, so npm would run without `--before`.
  - **npm security-fix MRs: 24 hours.** Renovate has one waiting time for all fix MRs
    (`vulnerabilityAlerts.minimumReleaseAge`, forced over every package rule), and Composer sets it. Such an MR
    takes the fixed version and whatever npm pulls in with it at 24 hours old. OSV opens them for direct npm
    dependencies only; review them before merging.
  - A fix that is too new isn't proposed yet (no branch, no MR). If every unvulnerable Composer version is
    younger than 24 hours, `composer update` in lock file maintenance fails until one is old enough.
- **dev tools** whose findings change in minor and patch releases (PHPStan and its extensions, Rector, Pint,
  Infection, phpat, Scribe, phpinsights, Pest type coverage, TypeScript, Prettier, ESLint and its plugins,
  knip, Playwright) are pinned to **exact versions** in each project, so lock file maintenance never changes
  them and a new rule can't turn the security MR red. They are upgraded in their own MR, one per package
  manager (*dev tools (Composer)*, *dev tools (npm)*), on the **1st of each month**, once a release is
  **7 days old**; majors get a separate MR. A person fixes any new findings and merges. A security fix for
  one of these tools still comes as a normal security MR after 24 hours. When a project adds such a tool,
  pin it and add its name to the rule in `security.json`.
- turns on the **Dependency Dashboard**: one issue per project, kept up to date by Renovate. It lists advisories
  that have **no fix yet**, and has a checkbox to run lock file maintenance **now** instead of waiting for the next morning
  (tick it, then run the runner pipeline or wait for its next run).

Renovate rebuilds `package-lock.json` with **npm 10** (`constraints.npm`), the npm in the Node 22 images the
projects build with, so lock files come from the same npm as `npm ci` in CI. npm 12.2.3 refuses tarballs
bundled inside registry packages (`EALLOWREMOTE`, fixed upstream in npm/cli#9818 but not released), which made
every npm lock file maintenance fail. Move this together with the projects' Node image.

Renovate downloads PHP/Composer/Node from GitHub to rebuild the lock files, so runners need a github.com token
(`RENOVATE_GITHUB_COM_TOKEN`). Advisories with no fix are not reported here; the project's audit job does that.

## Runners

Renovate itself runs elsewhere: one runner per AWS account, each with its own least-privilege CI runner
and GitLab token. This repo holds only the rules they share.

## Changing a preset

A change here affects every project on every runner at its next run. Validate before merging:

```sh
docker run --rm -v "$PWD":/w -w /w --entrypoint renovate-config-validator renovate/renovate:<version> *.json
```

## `deploy.json`: deploy MRs in infra repos

For OpenTofu/Terraform repos that pin an app's release tag. Mark every pin of an
app with a comment on the line above:

```hcl
# renovate: deploy=<group>/<app>
app_image_tag = "v0.65.0"
```

and extend the preset in the infra repo's `renovate.json`:

```json
{ "extends": ["https://raw.githubusercontent.com/LucidModules/renovate-config/master/deploy.json"] }
```

When the app project gets a new `vX.Y.Z` tag, Renovate opens one MR per folder that pins the app,
*Deploy <group>/<app> vX.Y.Z (<folder>)*, so staging and prod are merged and deployed separately. Only the
custom regex manager is enabled, so providers and modules are left alone.

A **patch** release pinned in a folder named `prod-<app>` (an app's own prod root) merges itself once the MR
pipeline passes. Merging only lands the pin: the infra repo's CI decides whether it deploys without a person.
Every other deploy MR (staging, shared roots, minor and major releases) waits for a human. For automatic merges
the Renovate account needs the right to merge to the infra repo's default branch.
The Renovate service account of the infra repo's group needs **Reporter** on the app project to read its tags.

Test locally (extraction only) by using the preset's contents as `renovate.json` in a scratch copy: a relative
`"extends": ["./deploy.json"]` is rejected in repository config.

## `official-images.json`: Docker official images

Part of `default.json`. Keeps Docker's official images (node, postgres, redis, docker, …) current where they are
pinned:

- `public.ecr.aws/docker/library/<image>:<tag>` in `.gitlab-ci.yml` and compose files (CI pulls official images
  from ECR Public: no Docker Hub rate limit on the CodeBuild IPs, no GitLab quota);
- `FROM <image>:<tag>` / `FROM ${DOCKER_HUB}/<image>:<tag>` in Dockerfiles (e.g. the Node stage that builds the
  front-end).

Rules: third-party, so a release must be **7 days old** before an MR; patch and minor updates of all official images
in a project come in **one MR** (*official Docker images*); a **major** gets its own MR; **postgres, redis, mysql,
mariadb** get no major MRs at all, because test services must match the version production runs (upgrade them
together with production by hand). Versions are looked up on Docker Hub (same images and digests as ECR Public,
plus the release dates the 7-day rule needs; ECR Public has none).
