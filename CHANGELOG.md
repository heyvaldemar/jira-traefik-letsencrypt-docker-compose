# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **`atlassian/jira-software:11.3.15` moved to `atlassian/jira-software:12.0.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.8.45] - 2026-12-29

### Security

- **`atlassian/jira-software:11.3.15` was rebuilt upstream**; the pin moved from `sha256:c68e6ec81751…` to `sha256:76621ce3e4cd…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.44] - 2026-12-20

### Security

- **`atlassian/jira-software:11.3.15` was rebuilt upstream**; the pin moved from `sha256:81c145f68f27…` to `sha256:c68e6ec81751…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.43] - 2026-12-19

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:3b20550d48c2…` to `sha256:dc4093953f10…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.42] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:a1e9a176df27…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.41] - 2026-12-16

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:91b9edc40277…` to `sha256:3b20550d48c2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.40] - 2026-12-15

### Security

- **`atlassian/jira-software:11.3.15` was rebuilt upstream**; the pin moved from `sha256:660beaa3dbe8…` to `sha256:81c145f68f27…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.39] - 2026-12-13

### Security

- **`atlassian/jira-software:11.3.15` was rebuilt upstream**; the pin moved from `sha256:4c82079bdee2…` to `sha256:660beaa3dbe8…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.38] - 2026-12-12

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`atlassian/jira-software:11.3.15` was rebuilt upstream**; the pin moved from `sha256:8c57d52e89e9…` to `sha256:4c82079bdee2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.37] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [1.8.36] - 2026-12-06

### Security

- **`atlassian/jira-software:11.3.15` was rebuilt upstream**; the pin moved from `sha256:b12786fe57cb…` to `sha256:8c57d52e89e9…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.35] - 2026-12-03

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

- **`atlassian/jira-software:11.3.14` moved to `atlassian/jira-software:11.3.15`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.8.34] - 2026-11-29

### Security

- **`atlassian/jira-software:11.3.14` was rebuilt upstream**; the pin moved from `sha256:28e767c52805…` to `sha256:f497de76fd89…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.33] - 2026-11-26

### Security

- **`atlassian/jira-software:11.3.14` was rebuilt upstream**; the pin moved from `sha256:1ed6415aedfd…` to `sha256:28e767c52805…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.32] - 2026-11-25

### Changed

- **`atlassian/jira-software:11.3.13` moved to `atlassian/jira-software:11.3.14`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:10f9e886f772…` to `sha256:91b9edc40277…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.31] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.30] - 2026-11-21

### Security

- **`atlassian/jira-software:11.3.13` was rebuilt upstream**; the pin moved from `sha256:8c1d10d2ceb5…` to `sha256:9ea678c0d623…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.29] - 2026-11-20

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:5a407822929c…` to `sha256:10f9e886f772…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.28] - 2026-11-15

### Security

- **`atlassian/jira-software:11.3.13` was rebuilt upstream**; the pin moved from `sha256:5ee1d0c989cb…` to `sha256:8c1d10d2ceb5…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.27] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:1aac5b49cefd…` to `sha256:5a407822929c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.26] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.8.25] - 2026-11-08

### Security

- **`atlassian/jira-software:11.3.13` was rebuilt upstream**; the pin moved from `sha256:a478a0a443f1…` to `sha256:5ee1d0c989cb…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.24] - 2026-11-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:92627e6a99f7…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:1149d80408a6…` to `sha256:1aac5b49cefd…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.23] - 2026-11-06

### Changed

- **`atlassian/jira-software:11.3.12` moved to `atlassian/jira-software:11.3.13`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:92627e6a99f7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.22] - 2026-11-06

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:40e8c839f86c…` to `sha256:1149d80408a6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.21] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.20] - 2026-11-01

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:64b99032e218…` to `sha256:40e8c839f86c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.19] - 2026-11-01

### Security

- **`atlassian/jira-software:11.3.12` was rebuilt upstream**; the pin moved from `sha256:0490664fa4d3…` to `sha256:089cca2df501…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.18] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.17] - 2026-10-30

### Security

- **`atlassian/jira-software:11.3.12` was rebuilt upstream**; the pin moved from `sha256:51bed00cb0b2…` to `sha256:0490664fa4d3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.16] - 2026-10-28

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:baa22e6286bf…` to `sha256:64b99032e218…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.15] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`atlassian/jira-software:11.3.12` was rebuilt upstream**; the pin moved from `sha256:6ba5a19a97d8…` to `sha256:51bed00cb0b2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.14] - 2026-10-27

### Fixed

- **The Jira container's memory limit could not hold its own heap.** Since 1.2.0 (2026-09-02) `JIRA_MEMORY_LIMIT` defaulted to 2g while the heap defaults to 4G minimum and 8G maximum. The kernel kills a container that passes its limit, so Jira in real use would be OOM-killed long before its heap reached the size it was given. CI did not see it: it runs a 1G to 3G heap with nobody using Jira. The default is now 10g, the 8G heap plus a quarter for what the JVM keeps outside it. If you lower the heap in `.env`, lower the limit with it; a limit you already set in `.env` is untouched.

## [1.8.13] - 2026-10-25

### Security

- **`atlassian/jira-software:11.3.12` was rebuilt upstream**; the pin moved from `sha256:4ced90f7f3a3…` to `sha256:6ba5a19a97d8…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.12] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.11] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:c99dd5066e98…` to `sha256:baa22e6286bf…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.10] - 2026-10-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:c961aa287d86…` to `sha256:c99dd5066e98…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.9] - 2026-10-18

### Security

- **`atlassian/jira-software:11.3.12` was rebuilt upstream**; the pin moved from `sha256:611ad013d198…` to `sha256:4ced90f7f3a3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.8] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.7] - 2026-10-11

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

### Security

- **`atlassian/jira-software:11.3.12` was rebuilt upstream**; the pin moved from `sha256:0850cf22b851…` to `sha256:611ad013d198…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.6] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.5] - 2026-10-08

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:7e2070cf6ad0…` to `sha256:c961aa287d86…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.4] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.3] - 2026-10-06

### Changed

- **`atlassian/jira-software:11.3.11` moved to `atlassian/jira-software:11.3.12`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:724292da1f2e…` to `sha256:7e2070cf6ad0…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`atlassian/jira-software:11.3.11` was rebuilt upstream**; the pin moved from `sha256:17a1822143e8…` to `sha256:58acf26c7b91…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.8.2] - 2026-10-04

### Security

- **`atlassian/jira-software:11.3.11` was rebuilt upstream**; the pin moved from `sha256:4ce9c84d0945…` to `sha256:17a1822143e8…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.1] - 2026-09-27

### Security

- **`atlassian/jira-software:11.3.11` was rebuilt upstream**; the pin moved from `sha256:4046f4a668a4…` to `sha256:4ce9c84d0945…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.0] - 2026-09-26

### Added

- **Traefik's timeouts on the HTTPS entry point can be set from `.env`.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT`
  default to Traefik's own values (60s, 0s, 180s), so nothing changes unless
  you set them. Traefik reads its static configuration from one source, here
  the command in the compose file, and an override file can only replace that
  command whole; a variable is the way to tune it and keep taking updates.
  The same change was asked for in the [Keycloak template](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose), and every template in the fleet gets it at once.

## [1.7.9] - 2026-09-25

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:dfbbb0ad8cab…` to `sha256:724292da1f2e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.8] - 2026-09-23

### Fixed

- **The restore scripts had never been run by CI, and could not have been.**
  They carried the database name, user and backup directory as literals, found
  their containers with a name filter that misses them under any `-p` but the
  default. The data restore ran `docker exec -it`, which refuses to start
  without a terminal, and cleared the directory with `rm -rf dir/*`, which
  leaves every dotfile of the newer state in place. Both scripts now take every
  path, name and credential from the running backups container, accept the
  backup file name as an argument, stop the application while they work and
  start it again whatever happens, and CI runs them: a marker written after a
  backup must be gone once that backup is restored, for the database and for
  the application data.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [1.7.7] - 2026-09-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.6] - 2026-09-20

### Security

- **`atlassian/jira-software:11.3.11` was rebuilt upstream**; the pin moved from `sha256:6e4795fa808e…` to `sha256:4046f4a668a4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.5] - 2026-09-19

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:9b1d34adbce1…` to `sha256:dfbbb0ad8cab…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.4] - 2026-09-18

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.3] - 2026-09-13

### Security

- **`atlassian/jira-software:11.3.11` was rebuilt upstream**; the pin moved from `sha256:2de7e640cb9a…` to `sha256:6e4795fa808e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.2] - 2026-09-11

### Security

- **`atlassian/jira-software:11.3.11` was rebuilt upstream**; the pin moved from `sha256:e5548cd4eea8…` to `sha256:2de7e640cb9a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.1] - 2026-09-10

### Fixed

- **The archive is read back before it is called a backup.** The library
  tarball was renamed into place on tar's exit code alone. That code has never
  been a statement about whether the file it produced opens, and the gap is not
  theoretical: an archive truncated after tar had already exited still carries
  exit status 0, and the old condition promoted it, logged `Data backup OK`, and
  pruned older archives around it. Measured on a bench in the image this sidecar
  actually runs — a good archive passes, a blocked destination is refused by
  either condition, and a truncated one is caught only by the read-back.

  One `tar -tzf` between the write and the rename now decides it. The database
  dump is untouched: it is written as `pg_dump | gzip` under `set -o pipefail`,
  where a failure at either end of the pipe already fails the pipeline and
  nothing is renamed.

  Found by a new rule in [fleet-ops](https://github.com/heyvaldemar/fleet-ops)
  that asserts this property across every repository, written after one loop
  turned out to be missing it. Eighteen were.

## [1.7.0] - 2026-09-07

### Added

- **`update.sh`: move between release tags on purpose.** It updates to the latest release (a combination this repository's CI has booted and smoke-tested), refuses to cross a major version unattended, refuses to run over local changes, and names any new required variable before anything has moved. `--dry-run` says what would happen.

  finished backup would have, and it is the newest one, which is exactly what
  the restore script and the end-to-end test pick. Every backup is now written
  to `<name>.partial` and renamed only after the dump succeeds, so the real
  name never exists unless the file behind it is complete. Verified by killing
  a dump in flight: before, the restore path selected a file that failed
  `gzip -t`; after, it finds nothing to select.

## [1.5.0] - 2026-09-04

### Added

- **A shutdown grace period for PostgreSQL.** Docker stops a container with
  SIGTERM and ten seconds, then SIGKILL. That default is not always enough:
  PostgreSQL has a checkpoint to write, MariaDB has InnoDB to flush, and Redis
  saves its dataset on the way out. Killed halfway, the next start does crash
  recovery, and a Redis holding another application's file locks leaves them
  behind for a person to clear by hand. Sixty seconds now, overridable per
  service with `<PREFIX>_STOP_GRACE_PERIOD` in `.env`. The backup sidecar is
  deliberately left alone: its failure mode is a truncated dump file, which a
  longer grace period does not fix.

## [1.4.0] - 2026-09-03

### Added

- **Per-image version overrides.** Every pin in the `x-images` block is
  now `${<PREFIX>_IMAGE_TAG:-repo:${<PREFIX>_IMAGE_VERSION:-tag@sha256:digest}}`.
  Set `<PREFIX>_IMAGE_VERSION` in `.env` to run a different version of one
  image while every other pin stays as tested (Compose pulls that tag
  without a digest), or `<PREFIX>_IMAGE_TAG` to replace the whole
  reference as before. A deployment that sets neither is unchanged. The
  freshness job, the Trivy matrix and the fleet digest automation resolve
  the nested default before reading a pin. Needs Docker Compose v2.5 or
  newer (2022): v2.0 to v2.4 leave the inner `${...}` unexpanded and
  `docker compose up` fails with an invalid reference instead of
  deploying something unexpected.

### Changed

- `atlassian/jira-software` 11.3.10 to 11.3.11.
- `atlassian/jira-software:11.3.10` re-pinned to the digest upstream now publishes for that tag.

## [1.3.0] - 2026-09-02

### Security

- **Container hardening.** Every service runs with
  `security_opt: no-new-privileges:true` (no privilege escalation via
  setuid binaries even if a process escapes its initial capability
  set). Infrastructure containers (the reverse proxy, databases,
  caches, backups) drop every Linux capability and add back only what
  their entrypoints need (bind :80/:443, chown a data directory, drop to
  the service user). Application containers keep the default capability
  set: upstream images assume it, and a wrong guess there is a boot loop
  in production, not a hardening win. CI boots the stack under these
  settings on every push.

## [1.2.0] - 2026-09-02

### Added

- **Resource limits on every service, as `.env`-overridable defaults.**
  Each service now carries memory and CPU limits plus reservations
  (`<SERVICE>_MEMORY_LIMIT`, `_CPU_LIMIT`, `_MEMORY_RESERVATION`,
  `_CPU_RESERVATION`, defaults listed in `.env.example`). Set any of
  them in `.env` and the override survives every `git pull`. The
  defaults are what CI boots the stack under, so they are known to be
  enough for a fresh install; raise a limit if a service is OOM-killed
  under your real load (`docker inspect` shows `OOMKilled=true`).

## [1.1.1] - 2026-09-02

### Fixed

- `tests/e2e-backup-restore.sh` hardened against what the first CI runs
  across the fleet surfaced: no `grep -q` on a `docker logs` pipe (with
  `pipefail`, grep exiting early failed the whole pipeline on long
  logs); the dump content check scans the whole dump instead of its
  first 80 lines; content and restore are judged on a backup taken
  after the marker exists; containers are resolved through
  `docker compose ps -q` so a `container_name` override cannot break
  the lookup; the fake-old prune file uses `touch -t`, which BusyBox
  accepts.

## [1.1.0] - 2026-09-02

### Fixed

- **A file changing while the data archive is written no longer marks
  the backup as failed.** GNU `tar` exits 1 when a live application
  touched a file mid-read; the archive is complete and usable. The loop
  now treats exit 1 as success (noting it in the log line) and only a
  real `tar` failure (exit 2) produces `FAILED`. CI's archive check now
  reads the file name from the `backup OK` log line instead of racing an
  archive that may still be being written.

### Added

- **`tests/e2e-backup-restore.sh`**: seven end-to-end scenarios against
  the live stack, run by CI on every push and by you locally: the
  required-variable guard fires, a backup is produced, it is a readable
  archive with real dump content (and a readable data `tar.gz` where the
  stack has one), a database outage is reported as `FAILED`, **restore
 replaces database state** (a marker row inserted after the
  baseline backup is gone after restoring it), and pruning removes only
  old files.

### Fixed

- **A failed database dump no longer produces a silent, corrupt backup.**
  The old loop piped the dump into `gzip` and only checked `gzip`'s exit
  status, so a dump that failed halfway (database down, wrong password,
  disk full) still left a small `.gz` that looked like a backup. The loop
  now runs with `pipefail`, logs `Database backup OK: <file> (<bytes>
  bytes)` or `Database backup FAILED` per cycle, keeps a failed dump as
  `<file>.failed` for diagnosis, and prunes only its own files. Retention
  set to `0` disables pruning instead of deleting everything.

### Added

- CI now waits for the first backup cycle and proves the produced
  archive is readable and contains a real dump header (plus a readable
  `tar.gz` for the data backup where the stack has one).

## [1.0.0] - 2026-08-31

First semver release. Brings this template to the fleet standard established
in [keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose)
v1.2.0.

### Security

- **Jira bumped 9.11 → 11.3.10** (the 9.x line is long out of support).
  ❗ Existing deployments must follow Atlassian's upgrade path (via the
  10.3 LTS stop), see the README. Traefik bumped 3.2 → 3.7 (3.2's
  Docker client cannot talk to Docker Engine 29).
- **All three images pinned by `tag@sha256:digest`** (`postgres:15`
  digest-pinned; major unchanged so existing data dirs keep working).
- **Credentials untracked from git.** The tracked `.env` carried a
  generated-looking database password published on GitHub. Rotate it if
  reused. `.env` is now gitignored; compose fails fast on unset values.

### Changed

- **Image pins live in the compose file as interpolation defaults**
  (`x-images` block); `.env` carries only secrets, hostnames, and
  deliberate overrides. Backup-loop variables escaped (`$$VAR`).
- README rebuilt to the fleet evaluator-first structure.

### Added

- **Deployment Verification workflow**: shellcheck + actionlint; Trivy
  scans of all three pinned images; weekly `check-pin-freshness` (digest
  drift + Jira Docker Hub tag lag + Traefik release lag); deploy-and-test
  that boots Jira with ephemeral credentials and requires `/status` to
  report FIRST_SETUP through Traefik.

### Fixed

- Shellcheck findings in both restore scripts.

[Unreleased]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.45...HEAD
[1.8.45]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.44...v1.8.45
[1.8.44]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.43...v1.8.44
[1.8.43]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.42...v1.8.43
[1.8.42]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.41...v1.8.42
[1.8.41]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.40...v1.8.41
[1.8.40]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.39...v1.8.40
[1.8.39]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.38...v1.8.39
[1.8.38]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.37...v1.8.38
[1.8.37]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.36...v1.8.37
[1.8.36]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.35...v1.8.36
[1.8.35]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.34...v1.8.35
[1.8.34]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.33...v1.8.34
[1.8.33]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.32...v1.8.33
[1.8.32]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.31...v1.8.32
[1.8.31]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.30...v1.8.31
[1.8.30]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.29...v1.8.30
[1.8.29]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.28...v1.8.29
[1.8.28]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.27...v1.8.28
[1.8.27]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.26...v1.8.27
[1.8.26]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.25...v1.8.26
[1.8.25]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.24...v1.8.25
[1.8.24]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.23...v1.8.24
[1.8.23]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.22...v1.8.23
[1.8.22]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.21...v1.8.22
[1.8.21]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.20...v1.8.21
[1.8.20]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.19...v1.8.20
[1.8.19]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.18...v1.8.19
[1.8.18]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.17...v1.8.18
[1.8.17]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.16...v1.8.17
[1.8.16]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.15...v1.8.16
[1.8.15]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.14...v1.8.15
[1.8.14]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.13...v1.8.14
[1.8.13]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.12...v1.8.13
[1.8.12]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.11...v1.8.12
[1.8.11]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.10...v1.8.11
[1.8.10]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.9...v1.8.10
[1.8.9]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.8...v1.8.9
[1.8.8]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.7...v1.8.8
[1.8.7]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.6...v1.8.7
[1.8.6]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.5...v1.8.6
[1.8.5]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.4...v1.8.5
[1.8.4]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.3...v1.8.4
[1.8.3]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.2...v1.8.3
[1.8.2]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.1...v1.8.2
[1.8.1]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.7.9...v1.8.0
[1.7.7]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.7.6...v1.7.7
[1.7.6]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.7.5...v1.7.6
[1.7.5]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.7.4...v1.7.5
[1.7.4]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.7.3...v1.7.4
[1.7.3]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.7.2...v1.7.3
[1.7.2]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.7.1...v1.7.2
[1.7.0]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/jira-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
