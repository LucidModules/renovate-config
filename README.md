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
- puts **patch** updates in one MR per project, for a Maintainer to merge (automerge is off for now);
- puts **minor/major** updates (PHP 8.5 → 8.6, Composer 2.10 → 2.11) in a separate MR that waits for review;
- proposes only tags already published, with no cooldown, because these images *are* the security fix.

### `security`

Composer and npm **security fixes only**, no ordinary version bumps:

- checks `composer.lock` and `package-lock.json` against the [OSV](https://osv.dev) advisory database and opens
  one MR per vulnerable package, updated to the lowest fixed version, labelled `security`, with no cooldown
  (a known vulnerability shouldn't wait);
- OSV covers **direct dependencies only**, and it learns about PHP advisories days after Packagist (it copies
  them from the GitHub Advisory Database once GitHub has reviewed them). So **lock file maintenance** runs every
  weekday before 04:00 UTC: it refreshes both lock files within the existing version constraints and picks up
  fixed releases whether or not OSV knows the advisory yet. 85% of releases of our dependencies land Monday to
  Friday, so Monday's run covers the weekend. The project's daily `composer audit` (Packagist) is the alarm;
- a Maintainer merges both.
- turns on the **Dependency Dashboard**: one issue per project, kept up to date by Renovate. It lists advisories
  that have **no fix yet**, and has a checkbox to run lock file maintenance **now** instead of waiting for the next weekday morning
  (tick it, then run the runner pipeline or wait for its next run).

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
