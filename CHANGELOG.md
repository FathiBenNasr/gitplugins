# Changelog

All notable changes to **Git Plugin Installer** (`gitplugins`) are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.8] - 2026-12-09

Same change as 1.0.12 on the other line. Reinstall after copying the files. No schema change.

### Changed
- **Kashef and Raqib lose the 🧭 and 📡 emoji** in the "Nos Produits et Services" menu: the other footers now
  show their real favicon (a PNG on `cdn.convergent.tn`, `icon_url` key, as in `brand.json`). The update digest
  is plain text, so here both entries carry their label alone.

### Security
- `icon_url` only accepts a PNG over https on `cdn.convergent.tn`; one invalid entry drops the whole menu.
  Tests added.

## [1.1.7] - 2026-12-09

**Reinstall required** after updating the files, as for every version bump. No schema change.

### Added
- **Two entries at the end of the "Nos Produits et Services" footer menu**: 🧭 Kashef, audit de
  pare-feu and 📡 Raqib, trafic du pare-feu, pointing to their pages on the Convergent blog.
  Same list as the notification templates (a test compares them).

## [1.1.6] - 2026-11-16

Same change as 1.0.10 on the GLPI 11 line. Reinstall after copying the files. No schema change.

### Removed
- **The "Allow automatic (unattended) install on update" switch.** No code ever performed an
  unattended install: every install and update is confirmed by a person. The column stays,
  its value is ignored and reset to 0 on the next save.

### Documentation
- `docs/SCHEMA.md` describes all nine tables; the documentation is brought to the standard
  on this line (ported from `glpi-11-12`, adapted to GLPI 12).

### Tests
- `ConfigTest`: the switch is not offered, a stored 1 enables nothing, saving resets it.

## [1.1.5] - 2026-11-14

GLPI 12 line: carries 1.0.9 of the GLPI 11 line (below): an optional services
menu at the end of the update digest, off by default. Reinstall after copying the
files (`plugin:install` then `plugin:activate`): it adds one column to the
configuration table.

## [1.1.4] - 2026-10-25

GLPI 12 line: carries 1.0.8 of the GLPI 11 line (below): bounded archive opening,
no symbolic-link following, moved-tag detection, row-level rollback right, no forge
call on a plain page view, one source per plugin key. Reinstall after copying the
files (`plugin:install` then `plugin:activate`): it adds two columns to the
install-state table and one to the configuration table.

## [1.1.3] - 2026-10-10

GLPI 12 line: carries 1.0.6 and 1.0.7 of the GLPI 11 line (below). Reinstall
after copying the files, no schema change.

### Changed
- The update digest's `From:` is GLPI's sender, asked to the core's notification framework (`Config::getEmailSender()`); it used to be `admin_email`, the administrator's personal address, sent through the service desk's SMTP account — a forged sender for the mail server.

## [1.1.2] - 2026-10-09

GLPI 12 line: carries the readable-badge fix of 1.0.5 below. Reinstall after copying the files (`plugin:install` then `plugin:activate`), no schema change.

## [1.1.1] - 2026-10-09

Security release for the GLPI 12 line: carries every fix of 1.0.4 below (October 2026 audit). **Reinstall required** after copying the files (`plugin:install` then `plugin:activate`). On this line the CSRF protection stays GLPI 12's `Sec-Fetch-Site`/`Origin` check, so the new forms carry no `_glpi_csrf_token` field.

## [1.1.0] - 2026-10-08

### Changed
- **Requires GLPI 12.0** (min 12.0.0, max 12.99.99); the 11.x line stays on the previous minor.
- Class properties inherited from GLPI carry the native types GLPI 12 declares (`public static string $rightname`, …): an untyped redeclaration is a compile error that takes the whole GLPI instance down.
- CSRF: no more `_glpi_csrf_token` fields, `Session::getNewCSRFToken()`/`checkCSRF()` calls or `X-Glpi-Csrf-Token` headers. GLPI 12 validates the browser's `Sec-Fetch-Site`/`Origin` headers instead.
## [1.0.9] - 2026-11-14

Reinstall after copying the files (`plugin:install` then `plugin:activate`): it
adds one column to the configuration table.

### Added
- **Optional services menu in the update digest.** A new switch on the
  configuration page, *Append the Convergent Cloud Computing services menu to
  digest emails*, ends the digest with the publisher's services, one link per
  line. It is **off by default**: an install that does not turn it on sends
  exactly the same digest as before. A menu entry pointing outside the
  publisher's own domains drops the whole menu rather than send a foreign link.

## [1.0.8] - 2026-10-25

Hardening release. Reinstall after copying the files (`plugin:install` then
`plugin:activate`): it adds two columns to the install-state table and one to the
configuration table.

### Security
- **Archive opening is bounded.** A downloaded archive is recognised by its content (zip, tar or tar.gz only; rar, 7z, iso and anything else are refused), a tar.gz is inflated through a bounded stream before the archive library sees it, and every entry is copied in small chunks with a per-entry cap (32 MiB) and a total cap. A few-megabyte tar.gz that expands to gigabytes no longer exhausts the server's memory. The total cap (default 128 MiB) is a new setting, "Max unpacked size (MB)", in the configuration page.
- **Symbolic links are never followed.** If `plugins/<key>` (or the plugins directory) is a symbolic link, install, replace, restore and clean-up refuse to act instead of emptying the tree the link points to.
- **A moved tag is detected.** For the latest-tag, pinned-tag and release policies, the commit the tag pointed to (and the SHA-256 of a release asset) is recorded at install time. The download now targets that commit rather than the tag name, and if the same tag later points to other content the install is refused with a clear message ("tag_moved") instead of silently installing it. Publish a new tag to ship a changed release.
- **Rollback checks the entity.** Restoring a snapshot now requires the right on the source the snapshot belongs to, like the other actions.
- **No forge call on a plain page view.** The confirm page shows the last checked state; resolving the exact ref and the changelog (which uses the source's token) only happens when a user allowed to install presses "Review install / update".
- **One source per plugin key.** Registering a source for a plugin key already managed by another source, in any entity, is refused.

## [1.0.7] - 2026-10-10

Reinstall after copying the files (`plugin:install` then `plugin:activate`), no
schema change.

### Changed
- The digest's `From:` is asked to the core's notification framework (`Config::getEmailSender()`) instead of being recomputed by the plugin. Owner's rule of 10 October 2026: every plugin sends through GLPI's mail framework, under GLPI's identity.

## [1.0.6] - 2026-10-10

Reinstall after copying the files (`plugin:install` then `plugin:activate`), no
schema change.

### Fixed
- **Forged sender on the update digest.** The digest's `From:` was GLPI's `admin_email` — the administrator's personal address — while the mail goes out through the service desk's SMTP account; the mail server's anti-spoofing rule counts this as a forged sender. It is now GLPI's own sender, in the core's order: `from_email`, else `admin_email`. The recipients are unchanged.

## [1.0.5] - 2026-10-09

Version bump only for the UI: reinstall after copying the files (`plugin:install`
then `plugin:activate`), no schema change.

### Fixed
- Unreadable badges: every `bg-<colour>` badge (status, health, plan, catalog, discovered, install preflight, sources, targets) now carries Tabler's contrasting foreground class `text-<colour>-fg`, as GLPI 11 core does; the text was dark on a dark background.

## [1.0.4] - 2026-10-09

Security release (October 2026 audit). **Reinstall required** after copying the
files (`plugin:install` then `plugin:activate`): the schema gains one table and
two columns, and GLPI deactivates a plugin whose code and database versions
differ.

### Security
- **Rollback snapshots**: each snapshot now owns its database dump (`gitplugins-snap-<key>-<stamp>-<random>.sql.gz`). The single per-plugin file was overwritten by every update — a rollback to N-2 restored N-1's schema — and pruning the oldest snapshot deleted the dump the newest one needed. Pruning never deletes a file another snapshot still references.
- **Snapshot restore** only runs a dump that sits in GLPI's dump directory under the plugin's own name, and only if every statement is a `DROP/CREATE/INSERT` on the plugin's own tables (a sibling plugin whose key extends this one is excluded) and has exactly the form a snapshot writes — no `INSERT … SELECT`, no `CREATE … SELECT`, no double-quoted string, no second statement. Anything else executes nothing.
- **Confirmed commit is the installed commit**: the confirm screen's ref/SHA is carried with the queued job (`pending_ref`/`pending_sha`); a source that moved since the review is refused, the cron fetches that exact commit, and the downloaded `setup.php` version is checked again against the installed one (the `release` policy can no longer downgrade; `allow_downgrade` is honoured).
- **Row-level access**: editing, removing, viewing or queuing a source checks the right on that source's entity, not only on the itemtype.
- **Model-level rules**: https, host allowlist, ref policy, local roots and token encryption are enforced in `PluginGitpluginsSource::prepareInputForAdd/Update`, so the REST API and massive actions get them too; `build_on_install` can no longer be set that way; `credential` is an undisclosed field.
- **Marketplace-managed plugins** cannot be registered as a source nor installed over (GLPI would keep running the marketplace copy).
- **SSRF guard**: CGNAT, benchmarking, IETF, documentation, multicast, 6to4, NAT64, Teredo and IPv4-compatible IPv6 ranges are now blocked; behind GLPI's proxy the connection is pinned to the vetted IP with `CURLOPT_CONNECT_TO` (the proxy no longer re-resolves the name); a proxy without a port is no longer `host:0`.
- **Archive bomb**: extraction refuses more than 20,000 entries or 256 MiB uncompressed, checked on the declared sizes before writing and on the bytes really written.
- **Deploy endpoint** (`ajax/deploy.php`): declared `STRATEGY_NO_CHECK` + stateless for that exact path (it was unreachable by a target and reachable by any logged-in account); requests carry a single-use `X-Gp-Nonce` bound into the signature; shared secrets must be at least 32 characters. Protocol change for pull consumers: the signed string gains a fifth line, the nonce.
- **Audit trail**: events now reach GLPI's event log (`class_exists(\Glpi\Event::class)`; the old check was always false); uninstall keeps the log table under a dated archive name; audit rows are purged after 365 days.
- **Key rotation**: `sources.credential` and `targets.secret` are declared as `SECURED_FIELDS`, so `security:change_key` re-encrypts them.
- **Rights**: a reinstall no longer re-grants `plugin_gitplugins` to a profile an administrator took it from; uninstall removes the right through `ProfileRight::deleteProfileRights()`.
- **Confirmation dialogs** are JS-encoded (`PluginGitpluginsUi::confirmAttr`): the French apostrophe broke the handler and the form was submitted without confirmation.

### Fixed
- Registering a discovered plugin no longer logs and announces a registration the source model refused.
- `check_prerequisites()`/`check_config()` threw a `TypeError` (string given to `Html::displayMessageAfterRedirect(bool)`) instead of reporting the unmet requirement.
- Catalog `known_issues` were always discarded at seeding; `catalog_url` was cut at 255 characters (half a URL with several catalogs); `latest_tag` could pick a pre-release over a stable tag; private repositories never resolved tags or branch heads (no token on the API calls).

### Tests
- New harness (`tests/harness/`) running the real front scripts, `setup.php`, `hook.php` and the DB-backed methods in a child process against GLPI stand-ins; abuse-case tests for every item above.

## [1.0.3] - 2026-10-08

### Fixed
- Fresh install: the `hook_warnings` column comment interpolated an undefined `$PLUGIN_HOOKS` (warning on install, comment cut short). Guarded by `tests/HookDdlTest.php`.
- GLPI 12 readiness, still compatible with GLPI 11: `Glpi\Event::log()` instead of the global `Event` alias (dropped in GLPI 12), and no `inc/includes.php` in web entry points (useless since GLPI 11, deprecated in GLPI 12).

## [1.0.2] - 2026-10-02

### Added
- **`en_GB` catalogue.** GLPI falls back to `en_GB` when a plugin has no catalogue for the session language; without one, every language load of an `en_GB` session probed the missing file again. `en_GB` is a copy of `en_US`; `tests/CataloguesTest.php` pins that it ships, that every `.po` is compiled, and that all catalogues share their msgids.

## [1.0.1] - 2026-07-21

Packaging and hygiene release for the public GLPI plugin catalogue. No functional feature changes.

### Changed
- Default SSRF host allowlist is now GitHub (+ its download hosts) and GitLab only; a self-hosted git host is added explicitly in Configuration.
- `homepage` now points at the public GitHub repository.

### Fixed
- `LICENSE` now contains the full verbatim GPL-2.0 text (previously a truncated stub with the wrong project name).

### Packaging
- Added `.gitattributes` `export-ignore` so release archives exclude `tests/`, `CODING_PLAN.md`, `docs/ENHANCEMENTS-SPEC.md` and `phpunit.xml`.
- Vendor-neutral example catalog manifest; no internal hosts in shipped files.

## [1.0.0] - 2026-07-05

Robustness + trust programme: turn "place and hope" into "place, build, verify, and roll back," and add browse/bulk/deploy surfaces. All new logic ships with pure unit tests (178 total).

### Added
- **Version rollback** — every update retains an inert pre-update file backup **and** a scoped DB dump as a snapshot; one-click revert restores files + owned tables, re-registers and verifies (retention configurable, default 3 per plugin).
- **Environment preflight** — GLPI/PHP version + required-extension check, both as a pre-fetch **gate** and a report panel on the install-confirm screen.
- **Post-install health gate** — calls the target plugin's own `check_prerequisites()`/`check_config()`; verdict (`ok|warn|fail|unknown`) badged on status; `fail` either flags red (default) or auto-rolls-back (configurable).
- **Hook-collision detector** — warns when the just-installed plugin hooks the same item event + itemtype as another active plugin (the geninventorynumber class of bug).
- **Known-issues registry** — curated conflict/advisory dataset (shipped seed + catalog-fed), consulted on install-confirm and status.
- **Changelog surfacing** — fetches `CHANGELOG.md` at the resolved ref (SSRF-guarded) and shows only the sections between installed and available, as escaped text.
- **Bulk update + dry-run** — a non-mutating plan (action, migration, preflight, known-issues) with select-and-queue; a 15-minute apply cron runs the queue through the same verified pipeline.
- **Plugin catalog** — browse one or more **vendor-neutral** JSON catalog manifests (your own and/or a third party's) and one-click pre-fill a source; each catalog caches and refreshes independently.
- **Local / dev source type** — install from an allowlisted filesystem path (off by default), replacing per-plugin `deploy.sh`.
- **Multi-target deploy (pull model)** — a read-only, HMAC-signed, SHA-pinned deploy manifest endpoint (`ajax/deploy.php`) + targets registry; other instances pull and install via their own pipeline. **No inbound code-execution endpoint.**

### Changed
- Install pipeline now: preflight gate → optional composer/npm build → `.po→.mo` locale compile → atomic placement (with carry-over of `vendor/`/`node_modules/`) → DB snapshot → native install → verify + self-heal → health gate → retain rollback snapshot.
- Auto cache-clear after activate (best-effort) to avoid stale-route 404s.

### Security
- Pre-update backups are **neutralised**: relocated out of the web tree into `GLPI_VAR_DIR`, stored as inert `.zip` (never a runnable PHP tree under `plugins/`), `0600/0700`, web-user owned — a leaked backup cannot be executed to re-introduce a vulnerable version.
- New fetch targets (changelog, catalog, deploy manifest) all go through the existing SSRF guard + host allowlist; the deploy manifest is HMAC-signed with a freshness/replay window and carries no secrets.

[1.0.1]: https://github.com/FathiBenNasr/gitplugins/releases/tag/v1.0.1
[1.0.0]: https://github.com/FathiBenNasr/gitplugins/releases/tag/v1.0.0

## [0.1.0] - 2026-06-21

Initial release — install and update GLPI plugins from a git repository, for GLPI 11.

### Added
- **Install & update plugins from git** (Forgejo / GitHub / GitLab / Gitea), extending GLPI's native plugin system rather than replacing it.
- **Managed git sources**: repository URL + ref policy (branch/tag/commit) + optional GLPIKey-encrypted credential, entity-scoped.
- **Self-declared source discovery**: reads each installed plugin's `plugin.xml` `<gitupdate>` block to surface installed plugins and offer **update / reinstall** from their declared origin, or register that origin as a managed source.
- **SSRF-guarded fetch**: HTTPS-only, host allowlist, DNS resolution blocking private/loopback/link-local/metadata IPs, redirect re-validation, GLPI-proxy aware, size cap.
- **Safe extraction**: zip/tar-slip sanitisation, single-root validation, atomic placement with backup/restore.
- Reuses GLPI core `Plugin::install()/activate()` (the marketplace seam) so the target plugin's own hooks run; **tarball download** (no `git clone`); update-check **CronTask**.
- Confirm-before-install, **semver-aware** (refuses unforced downgrades), audit log, least-privilege right (OWASP Top 10 2021 / ASVS L2+).
- French (`fr_FR`) and English (`en_US`) locales.

[0.1.0]: https://github.com/FathiBenNasr/gitplugins/releases/tag/v0.1.0
