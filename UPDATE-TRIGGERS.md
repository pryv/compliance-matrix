# Compliance-matrix update triggers

When work on Pryv-the-software ships, bug fix, feature, refactor, it
may change what the matrix should claim. This file is the **reverse
index** of the matrix's `planned:` chips + a list of broader trigger
categories. Engineers + agents check this file **after merging** a PR
on any Pryv repo and update the matrix accordingly.

## How to use this file

1. After merging your PR (or before, during PR review), grep this file
   for your backlog slug, your touched file paths, or your feature
   name.
2. If your work appears, follow the linked row + file references and
   update the matrix to reflect the now-shipped reality (typically:
   remove the `planned:` chip; promote the row's coverage / effort /
   facilitation_mode; add a `tests:` entry citing your new
   `[CODE]` test markers; extend `pryv_primitives` if a new primitive
   landed).
3. If your work isn't listed but you suspect it impacts the matrix
   (you touched primitives, schema, ACL, audit, etc.), **add it
   here first** with the affected scope+ref pairs, then update those
   rows.
4. Commit the matrix-side update alongside (or immediately after) your
   PR. Keep them in lockstep so the matrix's `Implemented | High`
   claims always match shipped open-pryv.io master.

This file is **not** auto-generated yet, entries are added by hand
when filing a backlog item. A future small dev could generate the
"planned backlog → rows" section directly from
`dist/compliance.sqlite`'s `planned_changes` table.

## Section A: Backlog items with `planned:` chips in the matrix

When the listed backlog ships on **open-pryv.io** (or whichever
sub-repo holds the work), update the listed matrix rows + remove the
corresponding `planned:` entries. The full proposal mirror under
`compliance-matrix/proposals/<slug>.md` documents the post-ship row
shape ("After shipping" column in each proposal's table).

The mapping below mirrors `dist/compliance.sqlite`
`planned_changes` table, regenerate with:

```
sqlite3 compliance-matrix/dist/compliance.sqlite \
  "SELECT backlog, scope_id, ref, kind, impact, summary FROM planned_changes ORDER BY backlog, scope_id, ref;"
```

### `ACCOUNT-BACKUP-DSAR-COMPLETENESS` (SHIPPED 2026-05-27 + 2026-06-13 + 2026-06-15 + 2026-06-15: all chips discharged)

**Where the work lived**: `pryv-account-backup` repo + new `pryv-account-backup-webapp` repo. Initial DSAR-completeness work shipped in v0.4.0 (commits `1a05482` v0.3.0 + `30b1661` C.4 partial + `ea6ae6a` v0.4.0), 5 bug chips (Art.15 / 1798.110 / 164.524 / Principle.4.9 / Art.25) + 1 feature chip (Art.20 restore) discharged. The chunked-events follow-up shipped in v0.5.0 (commits `d1eaf48` + merge `e59d5b3`, 2026-06-13), last remaining feature chip on `gdpr.Art.15` discharged. v0.5.0 also bundled `accesses-all.json` (deletions + expired) + opt-in per-access version history. The library + browser-isomorphic rewrite + audit-as-events forward-compatibility shipped in v0.6.0 (foundation `6cfc7fc` / merge `3e10cb1` / PR #15; isomorphism `e957ce2` / PR #16; AGENTS.md `df785b0` / PR #17; webapp `e57aeec9` + `81dccc4`; dev-site PR #184), 2026-06-15. The attachments / HFS / webhooks browser-isomorphic refresh + portable `sync-state.json` shipped in v0.7.0 (CLI library) + webapp v0.2.0, 2026-06-15, closes the v0.6.0 webapp coverage gap; both flavors now cover every read-side resource. No new chips chipped, this is coverage symmetry on top of v0.6.0's already-discharged work.

Proposal: `proposals/account-backup-dsar-completeness.md` (kept; the file's Status: SHIPPED header now references the v0.4.0 + v0.5.0 + v0.6.0 + v0.7.0 chain).

**Why v0.6.0 matters even though no chips were chipped:** the dedicated `/audit/logs` route was **removed** from open-pryv.io on 2026-06-15 (commit `19d1c11f` on master). v0.5.0 and earlier call it directly and now produce empty `audit_logs.json` files (or 404 errors) against any deployment running that build. v0.6.0 fetches audit via the standard events API on `:_audit:*` streams, supports `modifiedSince` AND continues to work post-removal. **Sub-repos that produce DSAR bundles MUST pin their subject-side backup tooling to v0.6.0+; v0.5.0 and earlier are now production-broken for the audit-log section of the bundle.**

**Why v0.7.0 matters:** the webapp tier (`pryv-account-backup-webapp` v0.2.0) is now coverage-symmetric with the CLI on every read-side resource (attachments / HFS series / webhooks / accesses-history). The only CLI-only artefact is `manifest.json` (per-file sha256, auditor-facing). The portable `sync-state.json` also lands inside the final ZIP, subject keeps it alongside the backup and re-uploads on the next visit for cross-browser / cross-device incremental.

### `ACCOUNT-BACKUP-CHUNKED-EVENTS-FETCH`: SHIPPED 2026-06-13

**Where the work lived**: `pryv-account-backup` v0.5.0 (merge SHA `e59d5b3`; feature commit `d1eaf48`). Events fetch now chunks by UTC month, one `events-YYYY-MM.json` per month in the subject's discovered event-time range. Two `limit=1` probes (ascending floor + descending ceiling) bound the window; restore concatenates legacy `events.json` + new chunked files in sorted order.

| Scope | Ref | Kind | Impact | After shipping |
|---|---|---|---|---|
| gdpr | Art.15 | feature | low | **discharged** |

Proposal: `proposals/account-backup-dsar-completeness.md` (shared with the v0.4.0 work; Status header updated to reflect the v0.5.0 ship).

### `ALIASES`

**Where the work lives**: `open-pryv.io` (new `auth.randomAlias`
primitive). Aliases as Pryv-native pseudonymisation.

**Status (2026-06-30)**: SHIPPED in `open-pryv.io` `4054c67a` (`accesses.create
{randomAlias:true}` + `account.changeUsername`; tested on PostgreSQL + SQLite,
`[AL01]`-`[AL05]` in `components/api-server/test/accesses-alias.test.js`).

**Rows walked, entry discharged (verified 2026-07-28).** All six rows cite the
shipped primitive; `randomAlias` is in the primitive catalogue (`docs/pryv-primitives.md`)
and carried in each row's `pryv_primitives`. No `planned:` chips were ever queued for
this slug, so none needed discharging.

| Scope | Ref | Walked | Where the shipped primitive is cited |
|---|---|---|---|
| gdpr | Art.4 | ✅ | pseudonymisation term maps to `accesses.create {randomAlias:true}` |
| gdpr | Art.32 | ✅ | primitive named as shipped in the §1(a) narrative |
| hipaa-privacy | 164.514(c) | ✅ | alias cited as the re-identification-code mechanism |
| iso-27001 | A.8.11 | ✅ | named as what Pryv does natively for masking-by-projection |
| iso-27701 | A.7.4.5 | ✅ | stale "planned / backlog `ALIASES`" prose corrected 2026-07-28 |
| ccpa | 1798.140(ae) | ✅ | deployment-pattern recommendation cites the alias |

**Re-checked 2026-10-29 for the alias and username-change hardening**
(open-pryv.io `4547b32a`, released in 2.0.0-rc.66). The claim now holds after a backup and restore (`[BKAL1]`)
and on a single core answering DNS (`[ALRT1]`); a custom account field
named `username` or `usernameChangeCount` is refused at boot (`[SDB3]`);
aliases per account are bounded by `accesses.maxAliasesPerAccount`
(`[AL12]`). Every row citing the primitive (the six above plus
`soc2.C1.1`) now states the limit: the alias hides the username from the
holder, it does not stop a holder who guesses the username from
confirming it (lifted only when alias-bound addressing ships; no row
claims it before). `iso-27701.A.7.4.5` overclaim corrected (the alias is
not end-of-processing de-identification). Stale "planned" mentions
corrected in `docs/implementer-faq.md`,
`context/privacy-by-design-and-default.md`,
`context/data-masking-projection-vs-transformation.md`,
`context/data-retention-operator-owned.md` (the alias is not an
account-level anonymisation verb; `audit.onUserDelete: pseudonymise` is
not implemented). No tier change, no chips.

Proposal: `proposals/aliases-as-pseudonymization-primitive.md`

### `AUDIT-LOG-CHAINING` (SHIPPED: open-pryv.io 2.0.0-rc.108, tag on `2c3078a7`, released 2026-12-16; master merge `1d18837d` of 2026-12-15; all chips discharged)

**Where the work lives.** open-pryv.io master, merge `1d18837d`, shipped
in 2.0.0-rc.108 (tag on `2c3078a7`, released 2026-12-16). Public issue:
https://github.com/pryv/open-pryv.io/issues/74 (closed at release). Code:
`storages/interfaces/auditStorage/auditChain.ts` (canonical form, hashes,
genesis, checkpoint message), `storages/interfaces/auditStorage/AuditStorage.ts`
and `UserAuditDatabase.ts` (chain methods, `AUDIT_CHAIN_READ_METHODS`),
the SQLite and PostgreSQL audit engines (sidecar tables `audit_chain`,
`audit_chain_head`, `audit_checkpoints`; per-trail lock), the checkpoint
module under `components/audit/src/`, `components/audit/src/platformTrailRetention.ts`
(prune anchor), `bin/audit-chain.js` (`verify`, `keygen`, `checkpoint`),
the backup and restore orchestrators (manifest summary, linking import),
`config/default-config.yml` (`audit.chain.*`), `config-validation.js` and
`bin/check-config.js`. Public evidence: CHANGELOG-v2 `## 2.0.0-rc.108`
"Operator notice: the audit chain is on by default", "New command:
`bin/audit-chain.js verify`", "Audit chain: signed checkpoints, `keygen`
and `checkpoint` commands, prune anchors", "Audit chain: backup and
restore"; the guide `docs/audit-chain.md`. Developer site: "Pryv.io audit
configuration", "The audit chain: tamper evidence"; the "Audit logs"
guide, "Tamper evidence: the audit chain"; "Administration audit trail",
"Retention with the audit chain"; "Pryv.io Backup", "The audit chain on
restore" (published with 2.0.0-rc.108).

New primitive `audit-chain` in `docs/pryv-primitives.md` (B.4). Every
sentence added names "open-pryv.io 2.0.0-rc.108, merged on master
`1d18837d`, not yet released at this walk" (or "at this update"). What
the rows claim is bounded by the guide's "What the chain proves, and
what it does not": hash-only by default, signing only with a key the
operator configures, the anchor optional, and the residual without an
anchor copy out of reach stated on each row that cites the chain.

**Applied 2026-12-15** (test codes are on open-pryv.io `1d18837d`; the
validator was run against that tree):

| Scope | Ref | Before | After | Tests added |
|---|---|---|---|---|
| hipaa-security | 164.312(b) | Implemented \| High | unchanged; new detail paragraph "Audit chain", overview sentence, platform-trail "not chained" corrected, 7 `audit.chain.*` config keys | `ACH01`, `ACH02`, `ACH07`, `ACH10`, `ACHV1`, `PGCL1`, `ACV01`, `ACV05`, `ACVU1`, `ACCL1`, `ACCL5`, `ACKP1`, `ACKP4`, `ACCK1`, `ACPA1`, `ACRS1` |
| hipaa-security | 164.312(c)(1) | F:Primitive \| Medium | F:Primitive \| **High** (overview layer + detail paragraph) | `ACH01`, `ACH03`, `ACV01`, `ACV05`, `ACCL1`, `ACKP1` |
| hipaa-security | 164.312(c)(2) | F:Evidence \| Low | F:Evidence \| **Medium** ("voluntarily missing" and "future direction" replaced by the three modes and their limits; the chain covers the event checksum the audit record holds) | `ACH01`, `ACHV1`, `ACV01`, `ACV05`, `ACVU1`, `ACCL1`, `ACKP1`, `ACKP4`, `ACCK1` |
| iso-27001 | A.8.15 | Implemented \| High | unchanged; "Stored, protected" caveat rewritten as the three layers and their limits; platform-trail "no chaining yet" and retention "until the chained audit log ships" corrected | `ACH01`, `ACH07`, `ACV01`, `ACV05`, `ACVU1`, `ACCL1`, `ACCL5`, `ACKP1`, `ACKP4`, `ACCK1`, `ACPA1`, `ACPA2`, `ACRS1`, `ACRS7` |
| iso-27001 | A.5.24 | F:Evidence \| Medium | F:Evidence \| **High** (new detail: forensic integrity, what to prepare) | `ACV01`, `ACVU1`, `ACCL1`, `ACKP1` |
| gdpr | Art.30 | Implemented \| High | unchanged; paragraph "Robustness of the audit part of the register" (accesses and `clientData` not under the chain); `reviewed_at` unchanged | `ACH01`, `ACV01`, `ACCL1`, `ACKP1`, `ACRS1` |
| hipaa-breach | 164.414 | F:Evidence \| Medium | F:Evidence \| **High** (new detail: what each mode lets you claim) | `ACH01`, `ACV01`, `ACVU1`, `ACCL1`, `ACCL5`, `ACKP1`, `ACKP4` |
| pipeda | s.10.1 | F:Evidence \| High | unchanged (the BREACH-SCOPE-TOOL walk already set High); paragraph on the integrity of the audit evidence | `ACV01`, `ACCL1`, `ACKP1` |
| soc2 | CC7.4 | F:Evidence \| Medium | F:Evidence \| **High** (its chip said Medium to High; follows `iso-27001.A.5.24`, from which it derives) | `ACV01`, `ACVU1`, `ACCL1`, `ACKP1` |
| soc2 | P6.6 | F:Evidence \| High | unchanged; overview sentence | `ACV01`, `ACCL1`, `ACKP1` |

The two soc2 chips were not in this block's table before; they are
discharged with the rest. Ten chips removed in all.

Also walked (no chip): `diga.A1.2.10` (Implemented \| High; its "logs
must be protected against tampering" now cites the chain and its limits,
tests `ACH01`, `ACV01`, `ACCL1`, `ACKP1`); `soc2.PI1.3` and `PI1.5`
("no hash chain" / "a future primitive" corrected, `audit-chain` cited,
no tier change). `docs/pryv-primitives.md`: new `audit-chain` entry, a
"Tamper evidence" bullet in `audit`, "not chained" corrected in
`platform-administrators`. `docs/implementer-faq.md` Q2: an update
paragraph above the original answer. Context notes:
`audit-archival-via-custom-datastore.md` (the chain's methods are an
optional part of the audit storage interface: a custom audit engine is
unchained until shown otherwise), `core-affinity-architecture.md`.

Wording corrected, no tier change: `iso-13485.7.3.8` ("audit chain
proves authenticity over time", written before any chain existed),
`iso-13485.8.5` and `iso-27001.10.2` ("audit chain provides tamper
evidence" for records kept as events): each now says the audit trail is
hash-chained from 2.0.0-rc.108 within the primitive's limits (it reaches
those records through the event checksum each create or update records
in a chained audit record).

Walked 2026-12-15 in a second pass (no chip):
- `hipaa-privacy.164.528` (Implemented \| High, unchanged): the
  accounting of disclosures is drawn from the same audit records; new
  detail paragraph "Robustness of the trail the accounting is drawn
  from" with the same limits; `audit-chain` cited, four `audit.chain.*`
  config keys, tests `ACH01`, `ACV01`, `ACCL1`, `ACKP1`, `ACRS1`. Tier
  unchanged: the chain adds integrity evidence to a substrate already
  rated High; it does not make the accounting more complete (unaudited
  calls and records that could not be written stay outside it).
- `iso-13485.7.3.10` (F:Storage \| Medium, unchanged): "audit log for
  tamper evidence" overclaimed up to 2.0.0-rc.107 (no software-side
  tamper signal then); rewritten to say the audit log records each change
  with the event's checksum and is hash-chained from 2.0.0-rc.108 within
  the primitive's limits; `audit-chain` cited.

Section B:
- **B.1** (API methods): no API method or route; the audit read API is
  unchanged. New CLI `bin/audit-chain.js` (`verify`, read-only, no
  server; `keygen`; `checkpoint [--user] [--reanchor]`), recorded under
  B.11 below. `bin/admin.js audit prune` output changed (refusal class
  and seq, "at most" for `--dry-run`). `account.restored` gains
  `record.auditChain`; `admin.platformTrail.pruned` fills its reserved
  `result.anchor`.
- **B.4**: new primitive `audit-chain` (see above).
- **B.11**: walked 2026-12-15, see the B.11 entry "audit chain".

At release:
1. **Release.** This block assumes 2.0.0-rc.108. If the work ships in
   another release, replace "2.0.0-rc.108" in the rows, the primitive,
   the FAQ, the two context notes, the proposal and this heading. Remove
   "not yet released at this walk" / "at this update" (the words may be
   split by line breaks) from `hipaa-security.164.312(b)` (overview,
   detail paragraph, platform-trail sentence), `164.312(c)(1)` (overview,
   detail), `164.312(c)(2)` (overview, detail), `iso-27001.A.8.15`
   (overview, platform trail, retention, "Stored, protected"),
   `iso-27001.A.5.24`, `gdpr.Art.30`, `hipaa-breach.164.414` (overview),
   `pipeda.s.10.1`, `soc2.CC7.4`, `soc2.P6.6`, `soc2.PI1.3`,
   `soc2.PI1.5`, `diga.A1.2.10`, `iso-13485.7.3.8`, `iso-13485.8.5`,
   `iso-13485.7.3.10`, `iso-27001.10.2`, `hipaa-privacy.164.528`, the
   `audit`, `audit-chain` and
   `platform-administrators` primitive entries, FAQ Q2, the two context
   notes; keep the version, check the tag contains `1d18837d`, check
   every code of the table is in the tag's test files, run
   `npm run validate` against the tag's tree, rename this heading with
   the tag and its date, and set the proposal's Status to the release.
2. **Developer site.** When dev-site2 publishes the audit chain page,
   add it to the rows' `docs:` and name it in the primitive.
3. **Withdrawn before release** (or the default turned back to off):
   restore the five tiers above, remove the paragraphs, codes, config
   keys and the primitive, and put the chips back (proposal Status back
   to future).

**Applied 2026-12-16** (open-pryv.io 2.0.0-rc.108, tag on `2c3078a7`):
step 1 done: the tag contains `1d18837d` and keeps the default on
(`audit.chain.active: true`); "not yet released at this walk" / "at this
update" removed from every place listed in step 1 (31 places: the rows,
the `audit`, `audit-chain` and `platform-administrators` primitive
entries, FAQ Q2, the two context notes); heading renamed; proposal Status
set to the release; validated against the tag's tree. Step 2 done: the
developer site pages are named above and in the `audit-chain` primitive,
and `customer-resources/audit-setup.md` and `guides/audit-logs.md` added
to the `docs:` of `iso-27001.A.8.15` and `hipaa-security.164.312(b)`.
Public issue 74 is closed at release by the maintainers, not by this
walk.

Proposal: `proposals/audit-log-chaining.md` (Status: shipped in `1d18837d`, released in 2.0.0-rc.108)

### `CONTAINER-ENCRYPTED-VOLUME`: SHIPPED 2026-06-23

**Where the work lives**: new `pryv/container-encrypted-volume` repo (v0.1.0), a
companion layered onto the stock open-pryv.io image, NOT in open-pryv.io core.
Modular encryption-at-rest for the full user-data surface (events / attachments /
series / audit / platform DB): pluggable LUKS/gocryptfs backend + env/file/exec/
clevis/aws-kms key providers, opt-in via `CEV_ENABLED`.

| Scope | Ref | Kind | Impact | After shipping |
|---|---|---|---|---|
| hipaa-security | 164.312(a)(2)(iv) | primitive | high | added `encryption-at-rest-user-data`; effort medium→high; user-data at rest now switch-on Pryv software (was operator-implements). Coverage stays `configurable` (a step above `facilitated`). |
| gdpr | Art.32 | primitive | medium | added `encryption-at-rest-user-data` to the composite measure; coverage unchanged (`facilitated`). |

No pre-existing `planned:` chips to discharge: this is a new shipped primitive.
Proposal: `proposals/container-encrypted-volume.md` (Status: shipped).

### `CLOCK-SKEW-CLUSTER-CHECKS`: SHIPPED 2026-10-05

**Where the work lived**: `open-pryv.io` `5266b697` (released after 2.0.0-rc.34):
`components/business/src/bootstrap/consumer.ts` (join check, flag
`--bootstrap-clock-skew-seconds`), `components/business/src/acme/` +
`components/api-server/src/server.ts` (certificate validity window, config
key `cluster.clockSkewSeconds`). Chip discharged.

| Scope | Ref | Kind | Impact | Applied |
|---|---|---|---|---|
| iso-27001 | A.8.17 | feature | medium | row moved Out-of-scope → F:Awareness \| Low |

Proposal: `proposals/clock-skew-cluster-checks.md` (Status: shipped).

### `CONTENT-INDEXING` (SHIPPED 2026-06-11: no chips were queued)

**Where the work lived**: `open-pryv.io` (`1295c0b` on master, deployed)
+ `lib-js` (`pryv` 3.6.0 on npm) + `pryv-datastore` v1.1.0
(`DataStore.supports`). `events.get` gained `content` / `clientData`
JSON-condition parameters (strict-type semantics, both engines);
new platform-wide `storages.contentIndexes` config key (PostgreSQL
partial-index acceleration; queryability itself is always on);
`features.contentQueries` capability flag in service-info; store
capability discovery via `pryv-datastore:supports` clientData.
Test markers: `[CQRY]` `[CQAC]` `[CQIX]` `[CQSA]` `[CQ11]` `[CQLJ]`.

**Trigger pass outcome (B.1 walk)**: no tier shifts, the DSAR /
portability / erasure row families cite `events.get` generically and
their claims are unchanged by the new filter parameters. The one
matrix-relevant consequence is **audit semantics**: content-query
search values sent over HTTP GET are recorded as-is in the audit
row's URL query (deliberate, the query is the auditable action).
Encoded in `context/content-query-audit-semantics.md` + caveats added
to `gdpr.Art.28` (data-flow layers) / `gdpr.Art.30` (technical) /
`hipaa-security.164.312(b)` / `iso-27001.A.8.15` /
`docs/pryv-primitives.md` audit entry /
`context/privacy-by-design-and-default.md` /
`context/subprocessor-posture-and-data-flow.md`.
`proposals/e2e-encryption.md` upstream pointer refreshed (content
queries are the paired search-under-encryption concern).

### `E2E-ENCRYPTION`

**Where the work lives**: `open-pryv.io` (research direction, proxy
re-encryption; pryv/service-core#516). End-to-end encryption: server
itself never holds plaintext.

**Partial step 2026-07-23:** client-side encryption toolkit shipped to
lib-js `feature/encryption` (`@pryv/encryption`: aes-256-gcm +
asymmetric ecies-aes-256-gcm + encrypted attachments + legacy reader;
formats specified in data-types), pending merge. Application-layer,
client-managed keys, row coverage unchanged; see the proposal's
status note.

| Scope | Ref | Kind | Impact | After shipping |
|---|---|---|---|---|
| hipaa-security | 164.312(a)(2)(iv) | feature | medium | reframed entirely: encryption is default |
| gdpr | Art.32 | feature | low | new caveats around audit/search semantics |
| hipaa-breach | 164.402(2) | feature | low | safe-harbor coverage broadens |
| iso-27001 | A.8.24 | feature | low | new mode: customer-key flow |
| ccpa | 1798.150 | feature | low | §1798.150 trigger zone narrows further |
| pipeda | Principle.4.7 | feature | low | safeguards reframed |

Proposal: `proposals/e2e-encryption.md`

### `MFA-MODERN-METHODS`

**TOTP portion SHIPPED 2026-09-02 (open-pryv.io `b606b328`)** — server-side TOTP
(RFC 6238) is built in and the default MFA method (in-process `TotpService` +
`MfaMethod` registry + config normalizer; SMS unchanged; secrets encrypted at
rest). **Released in `2.0.0-rc.14` and deployed to pryv.me production (both
cores) 2026-09-02**; browser-validated (enrol + login-with-TOTP) on production.
Slug stays OPEN for the remaining scope: WebAuthn plugin + the full
"writing an MFA provider" docs (dev-site doc source merged but not yet published
— pre-existing dev-site build blocker, unrelated to MFA). The rows below stay `Implemented | High` and
gain a stronger evidence chain (in-process TOTP → NIST 800-63B AAL2 without a
third-party service); the row-detail refresh + WebAuthn are outstanding.

**Hardening released in `2.0.0-rc.27` (2026-09-28, tag commit `0bd31d17`)**:
the per-account limiter is a **backoff, not a lockout** (open-pryv.io
`6231a37c`, default `aa445c43`; `services.mfa.attempts.backoff`: 3 free
failures within 900 s, then delays doubling from 2 s up to 300 s, 429
`too-many-attempts` + `Retry-After`; a password holder cannot lock the real
user out; `maxSeconds: 0` disables; platform-wide policy; the former
`attempts.perAccount` / `lockoutSeconds` keys are no longer read and trigger a
boot warning); the per-session ceiling counts parallel attempts (`1d91696c`);
TOTP codes are consumed with a storage compare-and-set, so one code releases
exactly one token (`43293101`, `6231a37c`); `services.mfa` is validated at boot
(`214b0b2b`); the private profile shows the MFA enrolment without secrets and
refuses writes to it (`25239783`, `7ce9ea6f`), so subject account backups carry
no usable MFA secret. Walked 2026-09-28: `hipaa-security.164.312(d)`,
`hipaa-security.164.308(a)(5)(ii)(C)`, `iso-27001.A.8.5`, `iso-27001.A.8.21`
gained the backoff evidence (tests `[MA12A]` `[MBKF1]` `[PCS1]` `[MCHK1]`);
rows stay `Implemented | High` (A.8.5, 164.312(d)) and the chips stay (WebAuthn
still outstanding). `RATE-LIMITING-RECIPES` chips unchanged: they cover password
login and the rest of the API, which still rely on the edge.

**Documentation step published 2026-11-26**: the developer site page
[MFA](https://pryv.github.io/customer-resources/mfa/) has the section
"Assurance level of each method" (NIST SP 800-63B: TOTP AAL2, SMS AAL1 in
practice, AAL3 not reached; dev-site2 `ba8c2fa`), and the contributor note
`open-pryv.io/components/business/src/mfa/README.md` (master `e11511a4`)
states that the set of methods is closed (a new method is a change to the
core, not a plugin). Walked 2026-11-26: `hipaa-security.164.312(d)` cites
the page (`docs:` + detail), its "MFA is pluggable" paragraph and the
caveat pointing at the proposal replaced by the built-in methods and the
per-method level, tier unchanged (`Implemented | High`);
`hipaa-security.164.308(a)(5)(ii)(D)` cites the page and moves to
`Configurable | High` (effort `medium` to `high`). The 164.312(d) chip stays
(the WebAuthn method is still outstanding); the 164.308(a)(5)(ii)(D) chip
is discharged 2026-11-26 (operator): SMS is no longer the default second
factor since TOTP shipped, and WebAuthn leaves this row's tier unchanged.
`iso-27001.A.8.5`, `A.5.17` and `diga.A1.2.4` not walked in this pass.

**Where the work lives**: `open-pryv.io`
(`components/business/src/mfa/`). WebAuthn method remains; TOTP and the
AAL-tier mapping docs done.

| Scope | Ref | Kind | Impact | After shipping |
|---|---|---|---|---|
| hipaa-security | 164.312(d) | enhancement | medium | row tightens; cite reference plugins |
| iso-27001 | A.8.5 | enhancement | medium | strengthen A.8.5 evidence chain |
| iso-27001 | A.5.17 | enhancement | low | broaden authentication-information catalogue |
| diga | A1.2.4 | enhancement | medium | meet BfArM "strong authentication" bar without SMS-OTP |

Proposal: `proposals/mfa-modern-methods.md`

### `BREACH-SCOPE-TOOL` (SHIPPED 2026-07-28, open-pryv.io `0b2874e0`)

**Where the work lived**: `open-pryv.io`. Shipped as the
PlatformDB reverse-index + `GET /system/accesses/:accessId`,
audit row extensions (`recordCount` + `scopedStreamIds`; the
field proposed as `affectedStreamIds` shipped under the
scope-not-yield name), the `bin/breach-scope.js` CLI, and
`bin/backfill-access-index.js` for pre-existing deployments.

**Discharged**: all `planned:` chips removed; rows updated as
applied below.

| Scope | Ref | Outcome (applied) |
|---|---|---|
| gdpr | Art.33 | F:Evidence Medium → F:Evidence High |
| swiss-nlpd | Art.24 | F:Evidence Medium → F:Evidence High (inherits gdpr.Art.33) |
| pipeda | s.10.1 | F:Evidence Medium → F:Evidence High |
| hipaa-breach | 164.404(b) | F:Evidence Low → F:Evidence Medium |
| hipaa-breach | 164.404(c) | Out-of-scope → F:Evidence Low (report feeds 2 of 5 content elements; no PHI-category derivation) |
| hipaa-breach | 164.414 | unchanged (the Medium → High move stayed with AUDIT-LOG-CHAINING; applied 2026-12-15 at its merge, `1d18837d`) |
| soc2 | P6.6 | F:Evidence Medium → F:Evidence High (this row's chip predated its listing here) |

Proposal: `proposals/breach-scope-tool.md` (Status: shipped)

### `QUICKSTART-DOCKER-HTTP-EXAMPLE` (DX-only: no matrix row updates) — SHIPPED 2026-09-04

**Status: shipped 2026-09-04.** Delivered as the published `customer-resources/quickstart-docker` page on the rebuilt developer docs site (now served at the pryv.github.io root); the complete dnsLess + HTTP-only + Docker walkthrough addresses all three papercuts. No matrix row changed (DX-only, as noted below).

**Where the work lives**: `open-pryv.io/INSTALL.md` + `dev-site/src/customer-resources/pryv.io-setup.md` documentation. Three reader-experience papercuts surfaced during a walk-through of the dnsLess + HTTP + Docker quickstart on a fresh box (mbp2, 2026-05-27): (1) env-var placeholders in `production-config.yml` aren't expanded; (2) the Docker image bundles rqlite + SQLite but not PostgreSQL; (3) the "Minimal production config" example omits several required `storages.engines.*` path keys.

**No matrix impact.** Pure installation ergonomics, doesn't change any tier coverage on any scope row. When shipped, INSTALL.md's worked example becomes complete; no matrix scope row changes. Partial mitigation already in dev-site (`bc67e79` on dev-site master, deployed to `pryv.github.io` `12f726f` 2026-05-27), the customer-facing `pryv.io-setup.md` now flags all three papercuts.

Filed under internal backlog slug `QUICKSTART-DOCKER-HTTP-EXAMPLE`.

### `MBP2-MULTICORE-SIMULATION` (DX-only: no matrix row updates)

**Where the work lives**: orchestration workspace's `_local/scripts/` launcher + workflow doc. A `mbp2-multicore.sh` that boots two `pryvio/open-pryv.io` Docker containers + shared PG + does the full `bin/bootstrap.js` cluster-CA + mTLS + rqlite-peering + dnsLess cross-core-forwarding dance end-to-end on the local LAN test box.

**No matrix impact.** Operational sugar for dev verification of multi-core PRs without a Dokku pre-prod cycle. When shipped, future multi-core changes (bootstrap CLI / mTLS material / rqlite TLS follow-ups) gain a fast local verification path; no scope row changes.

Filed under internal backlog slug `MBP2-MULTICORE-SIMULATION`. Pairs naturally with the `LE-STAGING-DRILL-RUNBOOK` backlog (the LE drill becomes easier once the multi-core launcher exists).

### `REG-ACCESS-CLIENT-AUTHURL` (DX-only: no matrix row updates; SHIPPED 2026, open-pryv.io `464ce266`)

**Where the work lives**: `open-pryv.io`
(`components/api-server/src/routes/reg/access.ts` + request schema +
new `access:trustedAuthUrls` config key).

**No matrix impact.** Per-request auth-popup URL selection, gated on an
operator-controlled allow-list, developer ergonomics for app authors
testing against locally-served auth UIs. The allow-list keeps the auth-UI
trust decision server-side, so no tier shifts on any scope row. When
shipped, no scope row changes.

Filed under internal backlog slug `REG-ACCESS-CLIENT-AUTHURL`
(implementer-requested, 2026-06-11).

### `BOILER-JSON-LOG-FORMAT` (DX-only: no matrix row updates)

**Where the work lives**: `open-pryv.io` (`components/boiler/src/logging.ts`
console transport) + potentially the `@pryv/boiler` npm package.

**No matrix impact.** Structured JSON console output for log aggregators,
operational/alerting sugar. Audit evidence flows through the audit
subsystem, not console logs, so no tier shifts on any scope row. When
shipped, no scope row changes.

Filed under internal backlog slug `BOILER-JSON-LOG-FORMAT`
(implementer-requested, 2026-06-11).

### `BUILTIN-STORE-OVERRIDE` (DX-only: no matrix row updates)

**Status (2026-11-16): merged to open-pryv.io `master` in `5f80f886`, not yet
released (ships with the next tag).** `custom:dataStores` entries now accept
`override: true`, which replaces the built-in store of the same id; a colliding
entry without it no longer reaches `*` permissions.
`context/audit-archival-via-custom-datastore.md` Flavour B is updated with the
config snippet. No row change: no matrix row claims that `*` never reaches the
account or audit stores.

**Where the work lives**: `open-pryv.io`
(`components/mall/src/index.ts` register-order change +
`config-validation` schema addition).

**No matrix impact.** This is operational sugar, not a
compliance-shifting fix, see the `BUILTIN-STORE-OVERRIDE`
backlog entry for the explicit DX-only classification. When
shipped, update `context/audit-archival-via-custom-datastore.md`
Flavour B section with the `override: true` config snippet;
no scope row changes.

Filed during Q16; flagged as a scope-drift example in internal
gap-probing scope-discipline notes.

### `RATE-LIMITING-RECIPES`

**Status (2026-10-05): nginx + fail2ban shipped; chips discharged.** The developer
site page [Rate limiting and DoS protection](https://pryv.github.io/customer-resources/rate-limiting/)
(source `dev-site2/src/content/docs/customer-resources/rate-limiting.md`, verified end
to end against a running core) is now cited as `docs:` on iso-27001 A.8.6 and A.8.21,
hipaa-security 164.308(a)(5)(ii)(C) and 164.308(a)(6)(i), and diga A1.4.3. Coverage
tiers are unchanged (the contribution stays facilitated). **HAProxy added
2026-11-23** (dev-site2 `34f0074`, unpublished at the time): a reference
`haproxy.cfg` with the same routes, keys and limits, and fail2ban filters for
its log, verified end to end against an open-pryv.io 2.0.0-rc.87 core; the
rows already cite the page, nothing to change on them. **Traefik and Caddy
added 2026-11-24** (dev-site2 `318b986`, unpublished at the time): a Traefik
static + dynamic configuration and a Caddyfile (with the caddy-ratelimit
module) for the same routes, keys and limits, with fail2ban filters for their
JSON access logs, verified end to end against an open-pryv.io 2.0.0-rc.87 core
(Traefik 3.8, Caddy 2.11.9); rows unchanged for the same reason. A Cloudflare
snippet remains a backlog item with no chips: it would add no row shift. When
the page is next published, refresh the sentence "HAProxy, Cloudflare, Traefik
and Caddy apply the same route table; dedicated snippets ... not shipped yet"
in `context/rate-limiting-and-dos-protection.md` and `docs/implementer-faq.md`
(only Cloudflare is then missing). Done 2026-11-26 (the page is live with
the HAProxy, Traefik and Caddy configurations and a "Cloudflare in front"
section of example rules, not tested in front of a core): both sentences
name the four verified configurations and the untested Cloudflare rules.
When the client-IP attribution changes (trusted-proxy list),
refresh the page's "How Pryv reads the client IP" paragraph.
**2026-11-27:** the page gained a "Cores in different regions" note (one edge per
region where data-residency or transfer rules differ; dev-site2 `c062c9f`,
unpublished), and open-pryv.io's reference vhost `docs/nginx-ingress-sample.conf`
now matches the OAuth endpoints case-insensitively with an optional trailing
slash (master `dafdad41`, unreleased). The recipe backlog has no item left; rows
unchanged (the contribution stays facilitated).

**Trigger fired (2026-10-13):** open-pryv.io 2.0.0-rc.47 introduced in-code
budgets keyed on the client address read through `http.trustedProxies` only,
so the page's client-IP paragraph needs that refresh (developer-site work,
outside this repo). The matrix rows were updated under `SECURITY-REVIEW-2026`;
no chip involved.

**Trigger fired (2026-11-19):** open-pryv.io 2.0.0-rc.90 adds
in-code ceilings per account, per access and per socket.io connection (`429
too-many-requests`, `Retry-After: 1`) and on call parameter shape (`400`); the
page's in-code budgets table needs rows for them, and its per-token load test
should be checked: past 32 calls in flight on one token, Pryv's own 429s mix with
nginx's (developer-site work, outside this repo; B.11 walk of 2026-11-19). No chip
involved.

**Trigger fired (2026-11-20):** the same release also closes an HTTP connection
idle either way for `http.responseIdleTimeoutMs` (default 120 s), caps the stream
tree, the stream ids of an event and streamed audit reads per access, and bounds
the mail a caller can trigger (registration codes per client address, `429
too-many-attempts`; an hourly breaker per core). The page's in-code budgets table
needs rows for them, and its slow-client paragraph should say that the core now
cuts an idle connection itself (keep the proxy's read timeout and the core's idle
timeout above the slowest call) (developer-site work, outside this repo; B.11 walk
of 2026-11-20). No chip involved.

**Trigger fired (2026-11-20, routing lookups):** the same release limits the
embedded DNS's UDP answers that need a platform lookup per client network
(`dns.responseRateLimit.perSecond` 20 a second per /24 or /56, every
`slip`-th refused answer sent truncated so a real resolver retries over TCP)
and caches routing lookups per process. If the page covers the embedded DNS,
its in-code budgets table needs a row for this limit, with the note that a
public resolver sending many clients' queries from one network meets it first
(developer-site work, outside this repo; B.11 walk of 2026-11-20, routing
lookups). The same release also limits, per client (IPv4 address or IPv6
/64), the `/{username}/*` lookups that find no account
(`limits.routing.unknownNamesPerClientPerMinute`, 60 a minute per API
worker, then `429` for uncached names): the HTTP budgets table needs a row
for it, with the same shared-address note as the other per-address budgets
(B.11 walk of 2026-11-21, routing miss budget). No chip involved.

**Trigger fired (2026-11-21, webhook caps):** the same release caps webhooks
per access (`webhooks.maxPerAccess`, 10) and per account (`webhooks.maxPerUser`,
100), `400 invalid-operation` past either on `webhooks.create`, and scopes per
webhook (`webhooks.maxScopes`, 20, `400 invalid-parameters-format` on create
and update). The in-code budgets table needs rows for them, and the webhooks
reference should name the new refusals (developer-site work, outside this
repo; B.11 walk of 2026-11-21, webhook caps). No chip involved.

**Trigger fired (2026-11-21, DNS miss budget and session touch):** the same release
bounds, for the whole embedded DNS, the UDP lookups of unknown names that found
nothing (`dns.responseRateLimit.missesPerSecond`, 100 a second, then dropped or
truncated like the per-network limit; existing accounts not resolved in the last
30 s fall back to TCP during such a flood). If the page covers the embedded DNS,
its in-code budgets table needs a row for it. The same release stops open
socket.io connections from extending a personal session by themselves (only
calls do) and uses `oauth.clientRevokeCheckSeconds` / `caching.accessMaxAgeSeconds`
above 300 s as 300 s (developer-site work, outside this repo; B.11 walk of
2026-11-21, DNS miss budget). No chip involved.

**Written up (2026-11-22):** the six trigger notes above (2026-11-19 to 2026-11-21:
ceilings per account / access / connection, idle timeout, stream tree, audit
reads, mail budgets, DNS response rate limit, routing miss budget, webhook caps,
DNS miss budget, socket session touch, revocation lag at 300 s, DNS core-info
list) are on the developer site's rate-limiting page, webhooks guide and API
reference (dev-site2 `bb9db18`, published with 2.0.0-rc.90).

**Where the work lives**: the developer site (`dev-site2`, customer resources).
Q6 outcome, voluntarily missing at Pryv layer; ship reference configs.

**Tracking card**: https://github.com/orgs/pryv/projects/5?pane=issue&itemId=219705775&issue=pryv%7Copen-pryv.io%7C117

| Scope | Ref | Kind | Impact | After shipping |
|---|---|---|---|---|
| iso-27001 | A.8.21 | enhancement | low | row cites concrete reference configurations instead of the architectural rationale alone |
| hipaa-security | 164.308(a)(5)(ii)(C) | enhancement | low | log-in monitoring gains a companion enforcement artefact on the auth endpoints |

Proposal: `proposals/rate-limiting-recipes.md` (filed 2026-07-28,
alongside `context/rate-limiting-and-dos-protection.md`). The chips that lived
on both rows above were discharged on 2026-10-05 (the rows now cite the page).

### `PLATFORMDB-AT-REST-ENCRYPTION`: **superseded by container-encrypted-volume**

**Status (2026-07-28): superseded, no code of its own.** This item
was surfaced 2026-05-21 (multi-region PlatformDB cross-border
analysis), BEFORE `container-encrypted-volume` (CEV) existed
(shipped v0.1.0 on 2026-06-23). CEV delivers encryption-at-rest for
the full user-data surface, events, attachments, series, audit,
**and PlatformDB**: for a containerised deployment, covering
exactly this item's threat model (SSD / backup-tape /
decommissioned-hardware forfeiture, filesystem-level read breach,
foreign-jurisdiction subpoena of the storage layer). The proposed
rqlite-native / envelope-encryption paths would be redundant work.
Chip discharged on `gdpr.Art.32`; row prose cites CEV covering
PlatformDB. GitHub issue #79 closed 2026-07-28.

**Residuals not covered by CEV** (out of scope, deliberately):
CEV is opt-in (`CEV_ENABLED`, coverage `configurable`) and covers
data inside the container, a core running rqlite outside a CEV
container falls back to operator FDE. It is storage-medium-only
(no defense of a running container or the rqlite **replication
stream**); that residual is the app-level exposure tracked by
`PLATFORMDB-PII-HASHING` (already shipped for the PII columns).

Proposal: `proposals/platformdb-at-rest-encryption.md` (marked
superseded). CEV proposal: `proposals/container-encrypted-volume.md`.

### `PLATFORMDB-PII-HASHING`: **shipped**

**Status (2026-06-16)**: shipped on `pryv/open-pryv.io` master
(commits `2c11478d` → `1417b01a`). Posture 1 (`hashed`, both
columns) is fully implemented; Posture 2 (`minimised`, strip email)
is deferred and not in the operator-facing enum yet. Chip removed
from `gdpr.Art.32` in `scopes/gdpr.yml`. Proposal mirror at
`proposals/platformdb-pii-hashing.md` carries the same Status
header.

**Where the work lives**: `open-pryv.io`, `components/platform/`
+ `storages/engines/rqlite/` + system-streams config +
registration flow + new `bin/platform-pii-migrate.js` +
`bin/platform-pii-rotate.js`. Operator opts via
`platform.piiMode: cleartext | hashed`. Surfaced 2026-05-21 by
multi-region PlatformDB cross-border analysis.

**Legal framing**: hashing is pseudonymisation, NOT anonymisation
under EDPB / WP29 Opinion 05/2014. Art.46 mechanism still
required for cross-border replication; this work is
**defence-in-depth + Art.32(1)(a) pseudonymisation evidence**,
not an Art.46 escape. Tokenisation (option C from Q25 brainstorm)
is the structural answer if "no PII leaves home region" is a
hard requirement; not yet backlogged.

| Scope | Ref | Kind | Impact | After shipping |
|---|---|---|---|---|
| gdpr | Art.32 | feature | medium | concrete pseudonymisation evidence on PlatformDB layer; chip removed |
| gdpr | Art.5(1)(f) | feature | low | confidentiality strengthened at the cluster-replicated identification layer |
| gdpr | Art.46 | enhancement | low | residual exposure reduced even with SCCs; SCCs + pseudonymisation combined narrative materially stronger than SCCs alone |
| iso-27001 | A.8.11 | feature | medium | data-masking control gains the PlatformDB-layer instance |
| iso-27001 | A.8.24 | feature | medium | use-of-cryptography (HMAC) at the platform layer |

Proposal: `proposals/platformdb-pii-hashing.md`.

**Note (2026-11-20)**: keys outside `platform.piiMode` (per-address
password and password-reset budgets, registration email challenge rows)
moved from a plain SHA-256 to an HMAC-SHA256 under a key derived from
`auth.adminAccessKey` in open-pryv.io 2.0.0-rc.90;
recorded in the B.11 walk of that date, no chip involved.

### `SUPPLY-CHAIN-SCANNING-PIPELINE`: SHIPPED

**Shipped**: open-pryv.io master merge `9e2ee7ff` (feature
commits `3ecb1e9a` + `afe6832c`) delivers the pipeline:
`scripts/audit-prod-deps` fails CI on high or critical
advisories in the runtime (`--omit=dev`) npm tree with a
documented allowlist (`security-audit` job); a CycloneDX SBOM of
the source tree is emitted and Grype-scanned on every CI run,
failing on critical (`sbom` job); on release tags the published
image gets its own CycloneDX SBOM, a keyless cosign signature
and a SLSA build-provenance attestation (`docker` job,
tag-gated); the base image is digest-pinned and the rqlite
tarball checksum-verified in the Dockerfile; nodemailer's major
bump cleared the standing runtime advisories. Chips discharged
from `gdpr.Art.32`, `iso-27001.A.5.21` (F:Awareness Low →
F:Evidence Medium) and `soc2.CC7.1` (F:Evidence Low →
F:Evidence Medium); `iso-27001.A.5.22` added as a new row;
prose refreshed on `iso-27001.A.5.23`, `iso-27001.A.8.30`,
`hipaa-security.164.308(a)(8)` and `soc2.CC9.2`. Honest bound
kept in the rows: the pinned base image still carries OS-level
CVEs; the tag-gated signing path is structurally verified and
first exercised by the next release tag.

**Where the work lives**: `open-pryv.io`, CI workflow
(`.github/workflows/ci.yml`) + `Dockerfile` + (optionally) a
release-time SBOM publishing step. Three-phase: in-CI gates (npm
audit + base-image digest pin + rqlite tarball checksum); pipeline
tooling (Syft + Grype for SBOM + image scan; CycloneDX artefact
publishing); provenance + signing (cosign + SLSA attestation).
Surfaced 2026-05-21 by supply-chain compliance gap-probing.

Candidate tools (implementer FAQ Q24): OWASP-ZAP / Snyk / Grype.
OWASP-ZAP is DAST, not SCA: a candidate for separate web-app security testing, beyond the
software-supply-chain scope.

| Scope | Ref | Kind | Impact | After shipping |
|---|---|---|---|---|
| iso-27001 | A.5.21 | feature | medium | drop overstated "published dependency-audit pipeline" prose; add `tests: [CIYAML]` citation; coverage F:Awareness Low → F:Evidence Medium |
| gdpr | Art.32 | feature | low | detail block gains "supply-chain hygiene" sub-bullet under §1(b)/(c) ongoing CIA |
| hipaa-security | 164.308(a)(8) | feature | low | periodic technical evaluation gains a concrete artefact (SBOM + latest scan output) |
| iso-27001 | A.5.23 | feature | low | strengthens cloud-services exit narrative, operator hands SBOM + signed-image proof to the next CSP for migration |
| iso-27001 | A.8.30 | enhancement | low | when operator's "supplier" is Pryv, the SBOM + signed image + CHANGELOG combine into the supplier-monitoring artefact set |
| iso-27001 | A.5.22 | feature | medium | row may need to be ADDED, A.5.22 "Monitoring of supplier services" doesn't currently have matrix coverage; the supply-chain pipeline gives it concrete content |

Applied deltas vs. the table above: `soc2.CC7.1` also carried a
chip (added with the SOC 2 scope after this table was written)
and shifted F:Evidence Low → F:Evidence Medium; the
`tests: [CIYAML]` citation was not added (no such test code
exists; the CI workflow is cited in prose instead); A.5.22 was
added as a new row; 164.308(a)(8), A.5.23 and A.8.30 received
prose refinements without tier changes.

Proposal: `proposals/supply-chain-scanning-pipeline.md`.

### `VULNERABILITY-DISCLOSURE-PROGRAM`: SHIPPED

**Shipped**: a coordinated disclosure policy now ships in
`SECURITY.md` on `open-pryv.io` (private GitHub Security
Advisories flow + `security-dev@pryv.com` mailbox + published
scope + response-time SLA + safe-harbor language + 90-day
coordinated disclosure + GHSA/CVE issuance + a recognition /
hall-of-fame section); private vulnerability reporting is
enabled on all published repositories; and a federated
`SECURITY.md` pointer lands on the sister repos (`dev-site`,
`lib-js`, `data-types`, `app-web-auth3`, `pryv-account-backup`,
`compliance-matrix`). PGP key and security.txt were
deliberately not pursued (GitHub private reporting + mailbox
are the confidential channels); no paid bounty. The chips
below have been discharged and the row prose updated to cite
the shipped VDP.

Surfaced 2026-05-21 by Art.32(1)(d) testing / effectiveness
evidence gap-probing (the prior `SECURITY.md` was 6 lines
directing reporters at the public issue tracker).

| Scope | Ref | Kind | Impact | Discharged row change |
|---|---|---|---|---|
| gdpr | Art.32 | enhancement | medium | §1(d) detail cites the published VDP + GHSA advisory history alongside the existing test-matrix evidence |
| iso-27001 | A.5.7 | enhancement | medium | "threat intelligence" overview cites Pryv's VDP + GHSA flow as the substrate-vulnerability threat-intelligence feed |
| iso-27001 | A.5.24 | enhancement | low | info-sec-incident-management-planning overview cites VDP as the externally-facing intake channel |
| hipaa-security | 164.308(a)(6)(i) | enhancement | low | security-incident-procedures overview cites VDP as the substrate-vulnerability intake channel |
| hipaa-security | 164.308(a)(8) | enhancement | low | periodic-evaluation overview cites VDP + GHSA history as one evidence input |
| soc2 | CC7.4 | enhancement | low | incident-response overview cites VDP as the external intake channel |

Proposal: `proposals/vulnerability-disclosure-program.md`.

### `CONFIG-EFFECTIVE-EXPOSURE` (SHIPPED in open-pryv.io `21fd8085`, 2.0.0-rc.90; all 5 chips discharged, rows walked 2026-11-23)

**Where the work lived**: `open-pryv.io`
(https://github.com/pryv/open-pryv.io/issues/118). New admin route
`GET /system/admin/config/effective` (method `system.getEffectiveConfig`;
developer site, system reference, "Get the effective configuration",
`config.effective.get`), code in `components/business/src/effectiveConfig/`.
Admin key, `404` without it: the configuration the answering core runs
with, `{ configMeta, keys }`, one entry per dotted key with its `source`
layer (`default-file`, `base-file`, `override-file`, `bootstrap-file`,
`env`, `argv`, `derived`, `service-info`, `shipped-plugin`, `built-in`,
`platform-db`) and `scope` (`platform`, expected identical on every core;
`core`, differs by design). Secrets redacted by an allow-list
classification of every key with default-deny (a key no rule names, or a
shown key whose name looks like a secret, is `unclassified`), a scan of
shown strings, and URL sanitising that fails closed; a redacted entry
shows presence, type and a path-bound HMAC fingerprint keyed by
`auth.filesReadTokenSecret`, never a fragment (no fingerprints when that
secret is a placeholder, published or short:
`configMeta.secretFingerprints: false`). Two SHA-256 digests,
`platform` (cross-core drift) and `full` (per-core baseline);
`?digest=true` answers `configMeta` only; any other parameter `400`.
Audited without a user, logged (`[config-effective-read]`),
`Cache-Control: no-store`; `503` when platform storage is unreachable.
It is the view of the API worker that answers (values the master process
alone sets are not in it), and it shows configured values, not that a
control is effective. Test codes `[CFE1]`..`[CFE8]`
(`components/api-server/test/system-config-effective.test.js`) and
`[CFC0]`..`[CFC9]` (`components/business/test/unit/effectiveConfig.test.js`).

**Portal view (shipped in app-web-platform-portal 0.2.0, 2026-11-30;
first named as a core's default portal entry by open-pryv.io 2.0.0-rc.94
with portal 0.3.0; default 0.4.0 since 2.0.0-rc.96)**: the platform
portal's `config-effective` module ("Effective configuration")
compares each core's digests, shows a
core's keys on request and downloads them as JSON. It reads the same
route, with the admin key or, from open-pryv.io 2.0.0-rc.91, an
administrator session holding `configEffective:read` (roles `owner`,
`operator`, `auditor`, `viewer`). The cross-core comparison is done in
the browser from each core's answer; no central copy. Walked 2026-12-01:
it moves no row (the rows already cite the route and its digests; the
rows that named the admin key as the only way to read it,
`gdpr.Art.30`, `gdpr.Art.32`, `gdpr.Art.35` and `iso-27001.A.8.9`, now
also name the permission). This
replaces the former "What stays later" paragraph (the view was not
shipped then). Deltas from the filed proposal: the
redaction contract is the default-deny classification above (not a
`SECRET_KEYS` list plus `secret: true` schema annotations), and hidden
values carry keyed fingerprints so a change in them still changes the
digests.

Surfaced 2026-05-21 by DPIA Section (d) safeguards inventory
feed gap-probing.

**Tracking card**: https://github.com/orgs/pryv/projects/5?pane=issue&itemId=219705795&issue=pryv%7Copen-pryv.io%7C118

| Scope | Ref | Kind | Impact | Discharged row change |
|---|---|---|---|---|
| gdpr | Art.30 | feature | medium | chip removed; `tests:` + `CFE1`, `CFE5`, `CFE6`, `CFC3`; detail: the §1(g) description of technical security measures can be emitted per core as a redacted machine-readable document; table row "Security measures" points at it |
| gdpr | Art.32 | feature | low | chip removed; `tests:` + `CFE2`, `CFE5`, `CFE8`, `CFC3`, `CFC7`; new per-aspect bullet "Configured safeguards, readable per core": operator-readable evidence of the configured safeguards, configuration not effectiveness, not §1(d) testing |
| gdpr | Art.35 | feature | medium | chip removed; `tests: [CFE1, CFE3, CFE6]`; §7(d): the DPIA safeguards inventory can cite a dated, digest-stamped per-core snapshot |
| iso-27001 | A.8.9 | feature | medium | chip removed; `tests: [CFE1, CFE3, CFE5, CFE6, CFE8, CFC1, CFC8]`; overview + new detail: configuration readable and comparable (per-core and platform digests) without host access; what stays yours |
| hipaa-security | 164.308(a)(8) | feature | medium | chip removed; `tests: [CFE3, CFE5, CFE6, CFC8]`; overview + detail paragraph "A technical baseline to evaluate against": diff the `full` digest against the previous baseline |

Operator ruling 2026-11-23: `pryv_effort_saved` low to medium on gdpr
Art.35, iso-27001 A.8.9 and hipaa-security 164.308(a)(8); coverage and
facilitation mode unchanged (A.8.9 stays `evidence`, the route is evidence,
not a setting); `reviewed_at` left unchanged.
Also updated: `gdpr.Art.28` (the "future" machine-readable inventory
paragraph now describes the shipped route and its limits: credential
subtrees show only that they are set, so it is not a subprocessor list),
`gdpr.Art.39` (DPIA tooling line),
`context/subprocessor-posture-and-data-flow.md`,
`context/privacy-by-design-and-default.md`,
`context/special-categories-operator-facilitated.md` (correction: the
endpoint reports configuration, not the annotations of event types),
`docs/implementer-faq.md` (Q20, Q23 updates). Walked without change:
`iso-27001.A.8.15` and `hipaa-security.164.312(b)` (the method is
audited like the other `/system` admin methods); `hds.Activity.3`
(cites release tags and image SHAs as configuration-management
evidence; it makes no claim the route changes, a pointer can be added
at its next review). Triggers: B.1 (new admin method, recorded there); B.11
not fired (no new config key: the fingerprint key is the existing
`auth.filesReadTokenSecret`); B.4 (no new primitive).

Proposal: `proposals/config-effective-exposure.md` (Status: shipped in
`21fd8085`). **When the tag is cut**: replace "the release after
open-pryv.io 2.0.0-rc.89" with the tag in the rows above and in the
proposal (done 2026-11-26: 2.0.0-rc.90).

⚑ **Lookup note.** The `164.308(a)(8)` ref is **quoted** in
`scopes/hipaa-security.yml` (`- ref: "164.308(a)(8)"`), unlike most refs in
that file. A `grep '^  - ref: 164.308'` will not find it and can lead to the
false conclusion that the row is missing. Several HIPAA refs in the 164.310+
range are quoted the same way.

### `SHARED-SECRETS` (SHIPPED: rows walked 2026-07-22)

**Where the work lives**: `open-pryv.io/components/shared-secrets/` +
`POST /:username/shared-secrets`, `/shared-secrets/retrieve`,
`/shared-secrets/status`; client helper `pryv.SharedSecrets` in lib-js.
Falls under **B.1 (new API methods)**.

Hands a secret to a third party by one-time key instead of embedding it
in a URL. Motivation is squarely a security-of-processing one: credential
hand-off during auth / consent flows previously put an access token in a
query parameter, where it persists in browser history, referrer headers
and server access logs. The key is redeemable exactly once, expires on a
mandatory TTL, and the server stores only its SHA-256, so a database
dump cannot reconstruct a live credential. The payload is scrubbed as
soon as the secret stops being pending, including from event history.

**Row walk done (2026-07-22)**: new `shared-secrets` primitive added to
`docs/pryv-primitives.md` (B.4); rows updated:

| Scope | Ref | What changed |
|---|---|---|
| gdpr | Art.32 | `shared-secrets` added to `pryv_primitives`; new "Credential hand-off: IMPLEMENTED" per-aspect bullet in detail (one-shot key + mandatory TTL + SHA-256-only storage + payload scrub + optional signature) |
| iso-27001 | A.5.17 | primitive added; new detail paragraph "Transmitting authentication information to a third party" incl. the `secretSharing: forbidden` opt-out |
| iso-27001 | A.8.12 | primitive added; overview extended, access logs / browser history / referrers stop accumulating live credentials |
| hipaa-security | 164.312(e)(1) | primitive added; `tests:` gains `SHS02` / `SHS12` / `SHS13`; new detail paragraph "Credential hand-off between parties" (TLS protects the pipe, shared-secrets protects the credential) |
| soc2 | CC6.1 | primitive added; `tests:` gains `SHS02` / `SHS09` / `SHS13`; new detail paragraph "Credential transmission to third parties" |

`gdpr.Art.5(1)(f)` needed no separate edit: the Art.5 row's §1(f) bullet
defers to Art.32 by design ("covered separately at Art.32"), so the
Art.32 update carries it. No coverage-tier shifts, every walked row
already sat at the right tier; the feature strengthens the evidence and
primitive citations within it.

No `proposals/<slug>.md` mirror: the work is **shipped**, not planned, so
it carries no `planned:` chips.

**Extended 2026-09-18 (primitive now backs the `/reg/access` auth-request
credential hand-off).** The shared-secrets primitive's stated motivation was
credential hand-off during auth / consent flows (an access token used to sit in
a URL query parameter, persisting in history / referrers / access logs). That
flow is now wired to the primitive: `POST /reg/access` takes an optional
`credentialHandoff: 'shared-secret'`, the `ACCEPTED` poll then carries a one-time
`handoff` key and a token-less `apiEndpoint` instead of the token, and the app
retrieves the credential exactly once. The server converts an inline accept into
a secret (authenticated as the app token, on the user's core), and the auth UI
can create the secret itself (the token then never reaches the core that answered
the request); config `access:handoffTtl` bounds the secret. Delivered on
open-pryv.io `master` `7c53ebb0`, lib-js `master` `edc6540`,
app-web-user-account `main` `b88f222`, dev-site2 `main` `1594b8d` (released in
open-pryv.io 2.0.0-rc.23, lib-js 3.13.0 and app-web-user-account 0.2.0; docs
published 2026-09-18).
No new primitive and no coverage-tier shift: this STRENGTHENS the same rows
already walked above (gdpr Art.32, iso-27001 A.5.17 / A.8.12,
hipaa-security 164.312(e)(1), soc2 CC6.1) by realising the credential-hand-off
aspect their detail bullets already describe. Tests to cite at the next
scope-YAML evidence refresh: `reg-access.test.js` `[RA95]`-`[RA108]` (server) and
the client SDK / auth-UI hand-off suites. New API surface falls under **B.1**;
`access:handoffTtl` is a new config key.

### `ACCOUNT-DELEGATION` (SHIPPED: rows walked 2026-09-15)

**Where the work lives**: `open-pryv.io/components/delegation/` (plugin:
reserved `:_delegation:*` stream-id namespace + guard hooks; NOT a storage
engine) plus the `delegations.*` method family + routes in
`components/api-server/src/methods/delegations.ts` /
`routes/delegations.ts`, `accessInfo` surfacing in `methods/utility.ts`, and
audit registry entries in `components/audit/`. Commits: skeleton `46ae0c23`,
attach handshake `1a797815`, delegate token + audit / accessInfo `6f220187`,
authoritative genuine-login detach `6c618f24`, create-from-delegate
`42c4b7d8`, internal-read hardening + same-core audit parity `e75f2155`,
wildcard-read exclusion `00edf2a1`. Falls under **B.1 (new API methods)**,
**B.4 (new primitive)**, **B.7 (architectural change)**, and **B.8
(token-class enforcement)**.

An account can be controlled by one or more **delegate accounts**; a delegate
holds an owner-equivalent personal token over the controlled account with one
exception, it can never remove a delegation. Detach is authoritative and gated
on a **genuine login of the controlled account** (a `type:'personal'` token
carrying no forge-protected `clientData.delegation` marker; the marker is
forge-guarded on create and update). Controlled-account-initiated invite /
accept handshake; create-from-delegate (optional email/password seed);
same-core and cross-core (same platform); per-delegate audit attribution on
the controlled account; additive `accessInfo.delegation` field. The whole
`:_delegation:*` namespace is plugin-owned and guarded (no user
create/write/delete, internal subtree read-guarded, excluded from wildcard
reads).

**Row walk done (2026-09-15)**: new `delegation` primitive added to
`docs/pryv-primitives.md` (B.4); new context note
`context/delegation-model.md` (B.7); rows updated:

| Scope | Ref | What changed |
|---|---|---|
| gdpr | Art.8 | delegation is now the technical control for the parental-holder-of-responsibility case; `facilitation_mode` storage → **primitive**, `pryv_effort_saved` low → **medium**, `draft` true → **false**; `permissions` + `delegation` added to `pryv_primitives`; overview/detail rewritten (owner-reclaim at majority via genuine-login detach; age-blindness statement kept accurate) |
| hipaa-privacy | 164.502(g) | delegation cited as the personal-representative mechanism (owner-equivalent token, audited, revocable by genuine login); `facilitation_mode` storage → **primitive**, `pryv_effort_saved` low → **medium**, `draft` true → **false**; `delegation` + `audit` added to `pryv_primitives` |
| gdpr | Art.7 | `delegation` added to `pryv_primitives`; detail gains a withdrawability paragraph (delegate cannot remove a delegation; holder detaches via genuine login) |
| gdpr | Art.32 | `delegation` added; new "Delegate-account control: IMPLEMENTED" per-aspect bullet |
| hipaa-security | 164.312(a)(1) | `delegation` added; detail gains a "Delegate-account token class" paragraph |
| hipaa-security | 164.312(d) | `delegation` added; detail gains a "Delegate tokens authenticate AS the controlled account" paragraph (accessInfo attribution + genuine-login revocation) |
| soc2 | CC6.1 | `delegation` added; detail gains a "Delegate-account access path" paragraph |
| soc2 | CC6.2 | `delegation` added; detail gains a "Delegate-credential issuance + de-provisioning" paragraph |
| soc2 | CC6.3 | `delegation` added; detail gains a "Delegate-account access removal" paragraph (broad grant caveat + authoritative removal + per-delegate audit) |
| iso-27001 | A.5.15 | `delegation` added; detail gains a "Delegate-account token class" paragraph |
| iso-27001 | A.5.16 | `delegation` added; detail gains a "Delegate-account identity lifecycle" paragraph |

Only Art.8 + 164.502(g) shifted tier/mode (they gained a concrete technical
control where they were storage-only conventions); the B.8 access-control /
authN rows already sat at the right tier and gained the new token class as an
additional cited primitive + a detail paragraph.

No `proposals/<slug>.md` mirror and no `planned:` chips: the work is
**shipped**, not planned.

**Follow-up: apps granted access for a controlled account (rows walked
2026-09-18).** open-pryv.io master `91b06363` (lineage attribute, accessInfo
`grantedVia`, audit attribution, detach revocation, `/reg/access` `actAs` +
`delegation` hint), `ef0a3f75` + `5943ca0b` (owner-only OAuth2 consent and CMC
accept / scope-update / offer). Released in **2.0.0-rc.23**; the rows
say so. Section B walk:

- **New access-info field** (B.1): `accessInfo.delegation.grantedVia: 'app'`
  for an access granted through a delegation.
- **New audit content kind** (audit family of B.1): records produced by such
  an access carry `content.delegation`, as for the delegate token.
- **New access attribute** (B.7): server-stamped
  `clientData.delegation = { kind: 'delegated-child', relId, delegate,
  viaAccessId }`, non-forgeable, kept across updates, propagated to the
  accesses such an app creates, revocable like any access, deleted at detach
  (BREAKING for apps that relied on keeping it).
- **Grant refusals** (B.8 token class + B.9 OAuth2): a delegate token or an
  access granted through a delegation is refused on OAuth2 consent (`403
  access_denied`) and on writing `consent/accept-cmc`,
  `consent/scope-update-cmc`, `consent/request-cmc` (`400 invalid-operation`,
  `delegation-grant-requires-owner`).

Context notes: `context/delegation-model.md` (new section "Accesses granted
through a delegation"), `context/cmc-consent-primitives.md` (gates section),
`docs/pryv-primitives.md` (`delegation` entry). Rows (detail paragraph added,
`tests:` extended; **no tier shift**, `reviewed_at` left unchanged so the
added prose awaits the next review pass):

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| gdpr | Art.7 | consent a delegate gives: record on the subject's account, withdrawable, revoked with the delegation; owner-only OAuth2 / CMC grant paths | `DCH12`, `DCH13`, `DCH14`, `OE27` |
| gdpr | Art.8 | the parent consents to an app for the child; record on the child's account, audited with the delegate named, revoked at detach | `DCH01`, `DCH02`, `DCH05`, `DCH12` |
| gdpr | Art.32 | "Delegate-account control" bullet: apps get an app access, lineage, revocation, refusals | (none added) |
| hipaa-privacy | 164.502(g) | representative authorizes apps for the individual; representative named on every record; revoked with the representative | `DCH01`, `DCH05`, `DCH12` |
| hipaa-security | 164.312(a)(1) | "Apps granted access through a delegation" paragraph | `DCH01`, `DCH03`, `DCH12`, `DCH14`, `OE27` |
| hipaa-security | 164.312(b) | audit records of such apps name the delegate | `DCH05` |
| hipaa-security | 164.312(d) | `grantedVia` identifies an app acting for a controlled account; hint vs authoritative; cannot detach | `DCH02`, `DCH03`, `DCH11` |
| soc2 | CC6.2 | app credentials issued under a delegate's authority end with it | `DCH01`, `DCH12` |
| soc2 | CC6.3 | least privilege for delegated app grants; modify / revoke / cascade | `DCH06`, `DCH08`, `DCH09`, `DCH12` |
| iso-27001 | A.5.15 | delegated app grants: scoped, non-forgeable mark, removed with the delegation; refusals | `DCH01`, `DCH03`, `DCH12`, `DCH14`, `OE27` |
| iso-27001 | A.5.16 | lifecycle of app identities a delegate authorizes | `DCH02`, `DCH12` |

No `planned:` chips and no proposal mirror: shipped work. Stamping the lineage
on the CMC accept path (which lifts the `consent/accept-cmc` refusal) has since
**shipped** in open-pryv.io 2.0.0-rc.30 (`9ba9c78c`): see `CARER-CONSENT-LINEAGE`
just below, whose rc.30 rows were walked on 2026-10-01 (`[DCH14]` replaced by
`[DCH15]`..`[DCH18]` on `gdpr.Art.7`, `hipaa-security.164.312(a)(1)` and
`iso-27001.A.5.15`). Lifting the OAuth2 refusal (`[OE27]`) and the
`consent/request-cmc` / `consent/scope-update-cmc` refusals is still not
scheduled.

### `CARER-CONSENT-LINEAGE` (SHIPPED in open-pryv.io 2.0.0-rc.30 `9ba9c78c`, rc.31 `b77320df`, rc.32 `6496ffbb`; all chips discharged, rows walked 2026-10-01)

**Where the work lives**: `open-pryv.io/components/cmc/` (accept handler,
a stamping hook for `content.approvedBy`), `components/delegation/` (lineage
helper, detach sweep, `keepAccessIds`), `components/api-server/src/methods/events.ts`
(the delegation guard set), `components/api-server/src/routes/reg/access.ts`
(`cmcInvites`). Delivered by scheduled platform releases, not a backlog file,
so the chips carry no `backlog:` key. Public issues:
https://github.com/pryv/open-pryv.io/issues/143 (rc.30),
https://github.com/pryv/open-pryv.io/issues/144 (rc.31),
https://github.com/pryv/open-pryv.io/issues/145 (rc.32).

**rc.30 part: SHIPPED** in open-pryv.io 2.0.0-rc.30 (release commit
`9ba9c78c`; feature commits `87bbdfb1`, `d495d5d4`, `29836b29`, merge
`bc7410e0`). A delegate token may write `consent/accept-cmc` for the managed
account; the data grant carries `clientData.delegation` (reported by
`access-info`), the accept event carries the server-stamped
`content.approvedBy`; detach deletes the grant (hard delete, as every CMC
revoke) and forwards `consent/revoke-cmc` to the requester (best-effort); an
accept in progress when the delegation ends fails with
`cmc-handler-delegation-ended`. Request and scope-update stay owner-only. The
subject-side record of a consent ended by a detach is the accept event
(`approvedBy`, `dataGrantAccessId`) plus the audit row of
`delegations.detachDelegate`; the per-grant withdrawal marker comes with the
reviewed detach.

Rows walked 2026-10-01 (chips of rc.30 discharged, `[DCH14]` replaced by
`[DCH15]`..`[DCH18]` in `tests:`, `[OE27]` kept; no tier shift; `reviewed_at`
left unchanged so the added prose awaits the next review pass):

| Scope | Ref | What changed | Tests |
|---|---|---|---|
| gdpr | Art.7 | rc.30 chip discharged; delegate-given cross-account consent paragraph (lineage, `approvedBy`, ends at detach with notice, subject-side record); withdrawal paragraph notes that CMC teardown paths hard-delete the grant, so the record is the `consent/*` events plus the audit trail | `DCH15`, `DCH16`, `DCH17`, `DCH18` (replacing `DCH14`) |
| gdpr | Art.8 | rc.30 chip discharged; "The parent accepts a cross-account consent for the child" paragraph | `DCH15`, `DCH16`, `DCH18` added |
| gdpr | Art.32 | (no chip) Delegate-account control bullet: CMC accept left the refused paths | (none) |
| hipaa-security | 164.312(a)(1) | chip discharged; "Apps granted access through a delegation" paragraph covers CMC data grants | `DCH15`..`DCH18` (replacing `DCH14`) |
| iso-27001 | A.5.15 | chip discharged; same correction as 164.312(a)(1) | `DCH15`..`DCH18` (replacing `DCH14`) |

Walked without change (their text does not state the CMC accept refusal and
their claim does not shift): `hipaa-privacy.164.502(g)`,
`hipaa-security.164.312(b)`, `soc2.CC6.2`, `soc2.CC6.3`, `iso-27001.A.5.16`.
Context notes updated: `context/delegation-model.md` (new "Cross-account
consents a delegate gives" paragraph in "Accesses granted through a
delegation"; refusal list narrowed) and `context/cmc-consent-primitives.md`
(gates section; Art.7 withdrawability record shape for the CMC hard-delete
paths). Section B: B.8 walked (gated set changed, see the 2026-10-01 entry
there); B.1: new error id `cmc-handler-delegation-ended`, new accept-event
field `content.approvedBy`, no new method.

**rc.31 part: SHIPPED** in open-pryv.io 2.0.0-rc.31 (release commit
`b77320df`; reference account app app-web-user-account 0.10.0 `374d29e`,
superseded by 0.11.0). `delegations.detachDelegate { username,
keepAccessIds? }`: the account holder keeps named consent grants the delegate
gave, nothing kept by default; an id that is not a consent grant of the
relationship being removed refuses the whole call before any write (`400`,
`delegation-invalid-keep-list`). A kept grant loses `clientData.delegation`
and its accept event records `content.ownerConfirmedAt`; a dropped grant is
deleted and notified as at rc.30 and its accept event records
`content.withdrawal = { at, by: 'delegation-detach', relId }`. `approvedBy`,
`ownerConfirmedAt` and `withdrawal` are server-owned (dropped on create, kept
on update, never added by an update, any token). Page rule in the reference
account app: nothing preselected, an undelivered consent cannot be kept, a
listing failure removes nothing.

**rc.32 part: SHIPPED** in open-pryv.io 2.0.0-rc.32 (release commit
`6496ffbb`, merge `f262854b`; reference account app 0.11.0 `791e3ae`).
`POST /reg/access` accepts `cmcInvites` (1 to 8 entries, stored normalised,
echoed on 201 and NEED_SIGNIN); outcomes posted as `cmcInvites` with
`ACCEPTED`, stored as `cmcInviteOutcomes` (never read from the body), served
as `cmcInvites` in every ACCEPTED answer; reserved `reasonId`s
`REFUSED_MANDATORY_CONSENT` and `MANDATORY_CONSENT_FAILED` on REFUSED. The
reference account app decides, accepts, then grants, and answers declines with
`consent/refuse-cmc`.

Rows walked 2026-10-01 for rc.31 and rc.32 (every remaining chip discharged:
no `planned:` entry for this proposal is left in `scopes/`; no tier shift;
`reviewed_at` left unchanged so the added prose awaits the next review pass;
page tests of app-web-user-account are cited in prose only, since `tests:`
resolves against open-pryv.io):

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| gdpr | Art.7 | rc.31 + rc.32 chips discharged; new withdrawability paragraph (review at detach, nothing kept by default, undelivered consents cannot be kept, `ownerConfirmedAt` / `withdrawal`, server-owned record, `delegation-invalid-keep-list`); new §2 paragraph on consent invites in the authorisation request (decided one by one, decide-accept-grant order, reserved `reasonId`s, outcomes are hints stored under a name the poster cannot write; Art.7(4) `mandatory` left to you); §3 teardown note points at the withdrawal marker; page tests `[DKP7]`, `[DKP8]`, `[ACI2]`, `[ACI14]` in prose | `DCH21`..`DCH24`, `DDK07`, `APB08`..`APB12`, `RCI1`..`RCI9` |
| gdpr | Art.8 | rc.31 chip discharged; "Owner reclaim at majority covers the parent's consents" paragraph; `for: 'target'` invites sentence. `pryv_effort_saved` medium → high (named in the chip as possible) NOT applied: left to the row's next review | `DCH21`..`DCH24`, `DDK07`, `RCI1` |
| gdpr | Art.32 | (no chip) Delegate-account control bullet: a CMC grant is deleted with the delegation unless the holder keeps it | (none) |
| hipaa-security | 164.312(a)(1) | (no chip) "Apps granted access through a delegation": the keep-list exception to "detach deletes every access granted through the delegation" | `DCH21`, `DCH23` |
| iso-27001 | A.5.15 | (no chip) same exception | `DCH21`, `DCH23` |

Walked without change: `soc2.CC6.2`, `soc2.CC6.3`, `iso-27001.A.5.16`,
`hipaa-privacy.164.502(g)` (their detach claims are about app accesses a
delegate authorizes, which the keep list cannot keep: they still end with the
delegation), `hipaa-security.164.312(b)` (the detach is audited as before).
Context notes updated: `context/delegation-model.md` (review at detach,
server-owned record, what remains after detach, consent invites for a managed
account), `context/cmc-consent-primitives.md` (consent invites in the auth
request; gates section; Art.7 withdrawability: the withdrawal marker),
`context/cross-border-platformdb-implications.md` (the core-local `/reg/access`
state may now hold invite capability URLs).

Section B walks: **B.1** done. rc.31: new parameter
`delegations.detachDelegate.keepAccessIds`, new error id
`delegation-invalid-keep-list` (`DelegationErrorIds.INVALID_KEEP_LIST`), new
server-owned accept-event fields `content.ownerConfirmedAt` and
`content.withdrawal`, no new method. rc.32: new `/reg/access` request field
`cmcInvites` and ACCEPTED outcome field (stored `cmcInviteOutcomes`), reserved
`reasonId`s, no new method. The B.1 row families were checked: only
`hipaa-security.164.312(a)(1)` (access control) carries a claim the keep list
touches (above); the DSAR, rectification, erasure, restriction and audit
families, and the SOC 2 parallels, cite neither surface. B.2 (no new
event-type format: `consent/accept-cmc` gains content fields), B.3, B.4, B.6,
B.9, B.10: none. B.8: the gated set is unchanged since rc.30.

**Tracking card**: https://github.com/orgs/pryv/projects/5?pane=issue&itemId=259442555
(was the `tracking_url` of every chip of this slug).

Proposal: `proposals/carer-consent-lineage.md`.

### `EMAIL-VERIFICATION` (SHIPPED: rows walked 2026-09-15)

**Where the work lives**: `open-pryv.io/components/business/src/emails/`
(`challenge.ts`, `mailCapability.ts`, `registrationPolicy.ts`, `container.ts`)
+ `POST {register}/email-challenge`, `/email-challenge/verify`; the existing
`POST /:username/account/verify-email`; the `/verify-email` page in
app-web-user-account. Falls under **B.1 (new API methods)**, **B.2 (new config
keys)** and the changed-default case.

Two flows. An address on an existing account is proved by a mailed link, and
that flow is now **on by default** (`services.email.enabled.verifyEmail`, since renamed
`services.email.sendVerifyEmail`), with
a soft landing so a deployment missing the page URL or a mail setup keeps
booting with a warning instead of refusing. Separately, an operator may require
a **code-proved address before an account is created**
(`account.emailVerification.requireAtRegistration`, default off): a one-time
code is mailed, exchanged for a single-use proof bound to that address, and the
proof must accompany `POST /users`. Only the hash of a code or token is stored.
A proved address carries `verificationMethod: 'email-code'` or `'email-link'`,
which is what third-party sign-in linking requires before it will attach an
external identity to an account.

**Row walk done (2026-09-15): no row impact, no tier shifts.** Searched every
file under `scopes/` for `verifyEmail`, `emailVerification`,
`verificationMethod`, `account.verifyEmail` and for proved-address / sign-in
linking language: **no row cites this surface**, so there is nothing to
re-cite or re-tier. The rows B.1 nominates for identity and logical access
(`hipaa-security.164.312(a)(1)`, `soc2.CC6.1`, `soc2.CC6.3`) make claims about
per-stream permission enforcement on an authenticated caller, not about how
strongly the account holder's identity was established when the account was
created — a different claim, which no row currently makes.

**Flagged for the matrix owner, deliberately NOT written here:** this feature
would support a new identity-assurance claim (an operator can require a proved
address at sign-up; account addresses are proved by default), which is the kind
of evidence `soc2.CC6.1` / `hipaa-security.164.312(a)(1)` could cite. Adding an
auditor-facing claim is a row-design decision, so it is surfaced rather than
taken. Test codes available to cite if it is taken up: `[EMCR1-12]`
(registration gate over HTTP), `[EMCH1-13]` (challenge accounting and
throttles), `[EMLK1-2]` (link format), `[CV-GA1-4]` / `[CKCF1-3]` (the
default-on validator), `[SSOLI7]` (a code-proved address links on first
sign-in). Config keys: `account.emailVerification.*`,
`services.email.enabled.verifyEmail` (`services.email.sendVerifyEmail` from
open-pryv.io 2.0.0-rc.91, see "Mail switches are flat
booleans" below), `services.email.emailChallengeTemplate`.

No `proposals/<slug>.md` mirror: the work is **shipped**, not planned, so it
carries no `planned:` chips.

The short code of the verification mail and the email proof of
`delegations.createAccount` (released in 2.0.0-rc.99) are
walked in "Email proof of created accounts, verification codes, ..." below.

### Consent offers requiring a verified email (SHIPPED in open-pryv.io 2.0.0-rc.88; rows walked 2026-11-25)

**Where the work lives**: open-pryv.io `e9d6aca8` (released in 2.0.0-rc.88,
tag on `d5a16158`, 2026-11-25): `components/cmc/src/{validators,handleAccept,errorIds}.ts`
(`request.requireVerifiedEmail`, `cmc-verified-email-required`),
`service/info` `features.cmcRequireVerifiedEmail`; `@pryv/cmc`
(`createInvite`, `readOffer`); data-types 1.3.4 (`consent/request-cmc` gains
an optional boolean); app-web-user-account (both consent pages help the
person prove the address). Public issue: pryv/open-pryv.io#173. No
`planned:` chip was queued and no proposal mirror exists.

**Walked 2026-11-25:**
- **B.2** (an event-type format gains an optional field): `gdpr.Art.20`,
  `soc2.PI1.1`, `PI1.2`, `P7.1`, `hipaa-privacy.164.514(a)`, `iso-13485`: no
  change (no row cites the request's optional flags). The catalogue is
  published, and bundled in the core, with the release: re-walk the version
  cited in `gdpr.Art.7` and the context note then.
- **B.8** (token classes): none; the accept still takes a personal token.
- **B.9** (OAuth): the first authorization on such an offer is refused with
  `400 invalid_grant` while the address is not proved `[RVEI]`; no row cites
  that answer.
- **`EMAIL-VERIFICATION` above**: the identity-assurance claim it left to the
  matrix owner now also has a consent-level use. Surfaced again, not written:
  the requester's evidence is its own read of `verification/email`, not this
  condition.
- `gdpr.Art.7`: no tier change. `context/cmc-consent-primitives.md` (gates
  section) describes the condition, what it does not guarantee, and that
  conditionality (Art.7(4)) stays the implementer's to justify.
- B.1, B.3 to B.7, B.10, B.11: none (no method, config key, storage, telemetry
  or platform key).
Released 2026-11-25: the gates section and this entry name open-pryv.io
2.0.0-rc.88; the event-type catalogue 1.3.4 is published (dev-site2).

### `SECURITY-REVIEW-2026` (code-level security review of open-pryv.io; fixes SHIPPED in 2.0.0-rc.40 to 2.0.0-rc.51; public report published 2026-10-14; rows walked 2026-10-13 and 2026-10-14): DISCHARGED

**What it is**: a systematic code-level security review of the open-pryv.io
source by its maintainers (2026-06 to 2026-10), each finding confirmed by a
second review and fixed with regression tests. The fixes shipped in
open-pryv.io 2.0.0-rc.40 to 2.0.0-rc.51 (2026-10-07 to 2026-10-14, all
deployed on pryv.me by 2026-10-14); the public record is each release's
`CHANGELOG-v2.md` section and the public report. Context note:
`context/code-security-review-2026.md` (methodology, scope, fix areas, what
it gives the implementer and what stays theirs). No `planned:` chips, no
proposal mirror: shipped work, and no backlog slug of Section A was
discharged by it (see "Backlog slugs checked" below).

**Public report: published 2026-10-14** as `SECURITY-AUDIT.md` in the
open-pryv.io repository
(https://github.com/pryv/open-pryv.io/blob/master/SECURITY-AUDIT.md),
revision 1, covering 2.0.0-rc.40 to 2.0.0-rc.51. On 2026-10-14 every row that
said "forthcoming" was switched to the published report (URL and date), and
its fix range extended to 2.0.0-rc.51: `hipaa-security.164.308(a)(8)`
(overview and detail; "run 2.0.0-rc.51 or later"), `gdpr.Art.32`,
`iso-27001.A.8.8`, `A.8.28`, `A.8.29`, `9.2`, `soc2.CC4.1`, `CC7.1`,
`diga.A1.2.7`, `hds.Activity.3`, and the context note (header, fix areas,
counts at revision 1). `grep -rn "SECURITY-AUDIT.md" scopes context` lists
them. The slug is discharged: nothing is pending on the matrix side. The
report is revised with every release that carries a security fix; a new
revision is a Section B walk of that release, and the rows need a change only
if the cited release range or the report's claims change materially.

**Periodic-evaluation evidence (rows walked, no tier shift)**:

| Scope | Ref | What changed |
|---|---|---|
| hipaa-security | 164.308(a)(8) | overview names the review; new detail: the review as a technical-evaluation input, what stays the implementer's (running the fixed release, evaluating the deployment, independence) |
| gdpr | Art.32 | §1(d) evidence list gains "Code-level security review" |
| iso-27001 | A.8.8 | new detail: vulnerabilities in Pryv's own code, the implementer's upgrade duty, image hygiene (no `curl` since rc.42, no `npm` / `npx` since rc.50) |
| iso-27001 | A.8.28 | overview cites the review as secure-coding evidence |
| iso-27001 | A.8.29 | new detail: security testing of the platform code; independent testing stays the implementer's |
| iso-27001 | 9.2 | review listed among artefacts an internal auditor reviews |
| soc2 | CC4.1 | new detail: a separate evaluation of the software component |
| soc2 | CC7.1 | overview: image hygiene; new detail: code-level vulnerabilities and the release the implementer runs |
| diga | A1.2.7 | new detail: the review does NOT satisfy the independent penetration test; how it helps the test |
| hds | Activity.3 | detail cites the review as vulnerability-management evidence |

Walked without change: `iso-27001.A.8.25` (SDLC transparency already
claimed; A.8.28 / A.8.29 carry the review), `iso-27001.A.8.34` (the review
read source code, no operational system was tested), `soc2.CC4.2`
(deficiency communication is the implementer's procedure). The matrix has no
`iso-27001.A.5.35` (independent review) row; the review would not be evidence
for it anyway (performed by the maintainers).

**Section B walks for 2.0.0-rc.46 to 2.0.0-rc.50** (each release's
`CHANGELOG-v2.md` entry read in full). No tier shift; `reviewed_at` left
unchanged so the added prose awaits the next review pass.

- **B.11, rate and resource limits** (rc.47, rc.50; new config keys
  `auth.passwordAttempts.*`, `http.trustedProxies` as the client-address
  source, `access.maxLiveRequestsPerIp`, `access.unopenedRequestTtl`,
  `services.mfa.sessions.maxPendingPerUser`, `limits.batch.maxTotalItems`,
  `uploads.maxFiles`, `socketIO.maxMessageBytes`,
  `eventFiles.previewsMaxInputPixels`, `eventFiles.previewsRenderConcurrency`,
  `services.mfa.methods.sms.sendLimits.perCorePerHour`; rc.46
  `dns.tcpMaxConnections`). **Correction**: `hipaa-security.164.308(a)(5)(ii)(C)`
  said Pryv does not throttle password logins in-process; since rc.47 it
  delays failed passwords per account and budgets them per client address
  across all cores. Rewritten: `context/rate-limiting-and-dos-protection.md`
  (stance is now "edge for general shaping, targeted in-code budgets"),
  FAQ Q6 (dated update), `docs/pryv-primitives.md` open item.

  | Scope | Ref | What changed | Tests added |
  |---|---|---|---|
  | hipaa-security | 164.308(a)(5)(ii)(C) | password-guessing paragraph corrected; config keys added | `CEPB1`, `CEPI1`, `CEPI2`, `CEDB1` |
  | hipaa-security | 164.312(d) | new paragraph: password delay, per-address budget, non-batchable credential methods, per-hash salt | `CEPB1`, `CEPI1`, `CEDB1`, `PWSL1` |
  | iso-27001 | A.8.5 | new paragraph: passwords, SMS send budgets (per core since rc.50), pending MFA sessions per account | `CEPB1`, `CEPI1`, `CEDB1`, `PWSL1`, `MSSL1`, `MSSL11`, `MCPU1` |
  | iso-27001 | A.8.21 | "deliberately operator-side" paragraph rewritten: edge for general shaping, in-code budgets listed, `http.trustedProxies`, embedded DNS hardening | `CEPB1`, `CEPI1`, `CEPI2`, `CEDB1`, `CEDB5`, `RAI1`, `EGLV1`, `MPLM3`, `SION4`, `IVCK1`, `WHTT1`, `PVPX1`, `DNR01` |
  | iso-27001 | A.8.6 | new detail: resource bounds inside the core | `CEDB5`, `CEDB6`, `EGLV1`, `EGLC1`, `MPLM3`, `MPLD1`, `SION1`, `SION4`, `PVPX1`, `PVRQ1`, `WRBO1` |
  | diga | A1.4.3 | new detail: resource bounds and worker restart backoff for availability | (none) |

- **B.11, logging** (rc.47, rc.49, rc.50: credential masking extended to
  `Error` objects and debug output, more credential names, URL user info,
  authorization-code values, validation errors without the rejected value;
  log files `0640`; keyed admin-key fingerprint in the boot log;
  `unexpected-error` answered with a reference). `iso-27001.A.8.15` gains a
  "server logs" paragraph and `config_keys: [logs.file, logs.fileSync]`;
  tests `BLGM1`..`BLGM4`, `RDL5`, `RDL8`, `RDLA`, `RAL1`, `UNXR1`, `PLFP1`,
  `BLFM1`. Walked without change: `hipaa-security.164.312(b)` and
  `soc2.P6.2` (they describe the audit log, which these changes do not
  touch), `iso-27001.A.8.12` (its claim is about credentials kept out of URLs,
  still true and now reinforced; left for the next review pass).
- **B.11, integrity** (rc.50: `integrity.algorithm` limited to `sha256` /
  `sha512`; the values are unkeyed checksums). `hipaa-security.164.312(c)(2)`:
  overview qualifies the hash, new detail paragraph on what it proves,
  `config_keys: [integrity.algorithm]`, test `CVIA1`. Walked without change:
  `hipaa-security.164.312(c)(1)`, `soc2.PI1.5` (they cite the hash as an
  accuracy signal, not as tamper-proof).
- **B.11, response headers** (rc.49: `Cache-Control: no-store` and
  `Vary: Origin` on JSON answers) and request parsing (rc.50: hosted-site
  proxy paths, query-string keys): `iso-27001.A.8.26` gains a third example,
  tests `HTC1`, `HSPE1`, `QPR2`. Walked without change: `soc2.CC6.8`,
  `gdpr.Art.32` (no claim about caching or parsing).
- **B.11, backup and restore** (rc.47 plaintext refusal when a secret is
  given, `--allow-plaintext` / `--require-encrypted`; rc.49 restore refusals of
  unsafe names and symbolic links, files `0600` / directories `0700`; rc.50
  plaintext warning, `--passphrase-file`, refusal of reserved names and of a
  username now held by another account). **Correction**: recipient-key backup
  encryption was described as detecting tampering; the rc.47 note states it
  gives confidentiality, not authenticity. Updated:
  `hipaa-security.164.308(a)(7)(ii)(A)`, `iso-27001.A.8.13` (tests `BKPW1`,
  `BKPF1`, `BKRE1`, `BKRE4`, `BKRS1`, `BKRS4`, `BKRN1`, `RSOW1`), the
  `backup-restore` and `backup-payload-encryption` primitives,
  `context/operator-backup-coverage.md`. Also: the `bin/breach-scope.js
  --output` report is written `0600` (rc.49), cited on `gdpr.Art.33`
  (`BRSC6`). Walked without change: `hds.Activity.5`, `soc2.A1.2`,
  `soc2.PI1.5`, `hipaa-security.164.308(a)(7)(ii)(B)` (no claim about restore
  input checks or file modes).
- **B.1, erasure family** (rc.46 SQLite audit `keep`; rc.47 deletion ends
  delegation and CMC relationships, erases series under every name, destroys
  reset requests; rc.50 webhooks stop, late series dropped, refusal while the
  account is the delegate of an account without email; new routes
  `POST /<username>/delegations/controlled-side/release` (rc.47) and
  `.../controlled-side/status` (rc.50), both control-access only).
  **Correction**: `gdpr.Art.17` and `hipaa-security.164.316(b)(2)(i)` carried
  the "SQLite `keep` caveat", fixed in rc.46. Updated: `gdpr.Art.17` (new
  "What an account deletion reaches" list; tests `DKP1`, `DLN1`, `DLN4`,
  `DLLW1`, `DADL02`, `CN82`, `DLWH1`, `RPLC13`, `DADL08`),
  `hipaa-security.164.316(b)(2)(i)` (`DKP1`), `iso-27001.A.8.10` (`DLN1`,
  `DLN4`, `DLLW1`), `proposals/audit-on-user-delete.md` (follow-up note).
  Walked without change: `ccpa.1798.105`, `pipeda.Principle.4.5`,
  `swiss-nlpd.Art.32`, `soc2.CC6.5`, `soc2.P4.3`, `soc2.C1.2` (they cite the
  erasure call and engine semantics, not the residues fixed here). The DSAR,
  rectification and restriction families cite none of the changed surfaces.
- **B.8**: no change to the token classes of consent-bearing methods. The
  credential methods refused inside batches and over socket.io (rc.47) are
  credential entry points, recorded under the rate-limit rows above; deletion
  records restricted to accesses reading the whole store and the account root
  stream not grantable for writing (rc.50) tighten
  `hipaa-security.164.312(a)(1)` / `soc2.CC6.1` claims that already hold.
- **B.9**: PKCE values must have the RFC 7636 form (rc.50, `PKCF1`, `PKCV1`),
  signed `state` with a non-ASCII signature refused (rc.47, `OE29`); the rows
  already claim mandatory S256 PKCE, no change.
- **B.2, B.3, B.4, B.5, B.6, B.10**: none (no event-type format, engine,
  primitive, major version or scope; no change to the observability schema).
  **B.7**: a join now writes `bootstrap-config.yml` instead of replacing
  `override-config.yml` (rc.50), and one API worker runs the webhooks service
  (rc.50); no row cites either.

**Section B walk for 2.0.0-rc.51** (deployed 2026-10-14; `CHANGELOG-v2.md`
`## 2.0.0-rc.51` read in full). No tier shift; `reviewed_at` unchanged.

- **B.11, backup and restore** (incremental backups form a chain:
  `incrementals/<runId>/`, `chain.json`, `--through-run`,
  `--allow-incomplete`, `--inspect`; per-run encryption envelope and decrypt
  script; a directory damaged by an earlier release's incremental run is
  refused on restore; on SQLite a running core follows a replaced account
  file). The pre-rc.51 incremental behaviour is an operator step (inspect,
  take a new full backup) recorded on the rows. Updated:
  `hipaa-security.164.308(a)(7)(ii)(A)` (overview operator step; detail
  "Incremental backups form a chain"), `hipaa-security.164.308(a)(7)(ii)(B)`
  (restore point per run, refusals, SQLite file follow), `iso-27001.A.8.13`
  (overview operator step; detail "Incremental chain"), `hds.Activity.5`,
  `soc2.A1.2` (detail), `soc2.PI1.5` (completeness of incrementals), the
  `backup-restore` and `backup-payload-encryption` primitives,
  `context/operator-backup-coverage.md` (new section). Tests added: `BKC1`
  to `BKC7`, `BKCC1`, `BKCS1`, `BKCU1`, `BKCE2`, `BKIC1` to `BKIC4`,
  `UASF1`, `UASF2` (per row). `BKC8` and `BKCS2` (decrypt script over a
  chain) live in `open-pryv.io/storages/test/`, outside the validator's test
  glob, so they are cited in prose only where needed and not in `tests:`.
  Walked without change: `gdpr.Art.32` (§1(c) restorability claim holds and
  is now stronger; the backup key models are unchanged).
- **B.1, erasure family** (a restore no longer re-creates an account deleted
  between whole-core runs of a chain; the earlier runs still hold it until
  retired). Updated: `gdpr.Art.17` (backup-chain paragraph; `BKCU1`,
  `BKIC4`). Walked without change: `iso-27001.A.8.10` (defers to Art.17's
  backup notes), `ccpa.1798.105`, `pipeda.Principle.4.5`, `soc2.CC6.5`,
  `soc2.P4.3`, `soc2.C1.2` (they cite engine semantics and backup rotation,
  which still hold: chain retention is part of rotation).
- **B.11, config keys** (`custom.systemStreams.other` with any entry refused
  at boot and by `bin/check-config.js`; tests `ESOT1`, `ESOT2`, `ESOT3`). No
  row cites the `other` section, so no row changed. **Correction** made in
  the same pass: four places named the account-field schema
  `customExtensions.systemStreams`, a key that does not exist (the key is
  `custom.systemStreams.account`, the only custom system streams a core now
  accepts): `docs/implementer-faq.md` Q29,
  `context/client-data-conventions.md`,
  `context/cross-border-platformdb-implications.md`,
  `context/special-categories-operator-facilitated.md` (the last one also no
  longer suggests baking the data stream tree into system streams).
- **MFA** (a login refused after its MFA session opened ends that session;
  two concurrent failed activations keep the enrolment pending before them).
  Updated: `iso-27001.A.8.5` (the pending-session cap paragraph and the
  enrolment paragraph; `MLSX1`, `MACC2`). Walked without change:
  `hipaa-security.164.312(d)` (no claim about pending MFA sessions or failed
  activations).
- **Not row-relevant**: SQLite audit and event reads walk the time index
  (issue #156: a large audit read no longer stalls the API worker; results
  unchanged; an availability fix no row claimed against); Docker Hub
  `latest` follows release tags (`iso-27001.A.8.32` cites image
  SHA-pinning, unaffected); `bin/backup.js --help`.

**Not yet walked: 2.0.0-rc.40 to 2.0.0-rc.45.** Their changes are cited above
only as review evidence; the Section B walk of the behaviour they changed is
still to do. Candidates, from their release notes: B.11 config keys
(`caching.accessMaxAgeSeconds`, `webhooks.allowedPrivateHosts`,
`webhooks.requestTimeoutMs`, `services.mfa.methods.sms.*` code and send
limits, `services.mfa.allowLoginWhenMethodInactive`,
`storages.engines.rqlite.httpBindAddr`, `auth.trustedApps` origin matching,
boot refusal of placeholder secrets, a multi-core node without Raft TLS
refusing to start, the image running as a non-root user, `pryv-config.yml`
written `0600`); B.8 / access control (delegated tokens no longer see the
owner's tokens, MFA changes need a genuine login and a step-up, the
`webhooks` feature permission, single-event reads applying the `events.get`
exclusions); password reset hashing, single use and session revocation
(rc.43). Likely rows: `iso-27001.A.8.5` / `A.5.17` / `A.8.20` / `A.8.21`,
`hipaa-security.164.312(d)` / `164.312(a)(1)` / `164.312(e)(1)`,
`soc2.CC6.1` / `CC6.6`, `gdpr.Art.32`, `context/webhooks-signal-only.md`.
Incidental coverage from the 2.0.0-rc.56 walk (2026-10-20, Section B.11):
`webhooks.allowedPrivateHosts` is now named on `iso-27001.A.8.20`,
`gdpr.Art.32` and `context/cmc-consent-primitives.md`, only as the grammar
`cmc.allowedPrivateHosts` shares, and `iso-27001.A.8.20` states that webhook
deliveries apply the same address rules. The webhook destination guard
itself (its key in `config_keys:`, its tests, `context/webhooks-signal-only.md`)
is still to walk with the rest of rc.40 to rc.45.

**Backlog slugs checked, no chip changed**: `AUDIT-LOG-CHAINING` (the only one
of the review-adjacent slugs still carrying chips; nothing shipped toward a
chain), `RATE-LIMITING-RECIPES`, `BREACH-SCOPE-TOOL`, `PLATFORMDB-PII-HASHING`,
`PLATFORMDB-AT-REST-ENCRYPTION`, `VULNERABILITY-DISCLOSURE-PROGRAM` (all
already shipped or superseded, chips discharged earlier). Two follow-ups for
the `RATE-LIMITING-RECIPES` page on the developer site: its "How Pryv reads
the client IP" paragraph must now cover `http.trustedProxies` (the per-address
budgets ignore `X-Forwarded-For` from an unlisted proxy), and its route table
can note the in-code budgets the proxy limits now sit in front of.

### `GROUP-ACCOUNTS-CMC` (SHIPPED in open-pryv.io 2.0.0-rc.53 `61fb28dd`, 2026-10-15; all 15 chips discharged, rows walked 2026-10-15): DISCHARGED

**Where the work lives**: `open-pryv.io/components/cmc/` (membership
role and offer constraints, the member-access mint, the offboarding sweep and
its ledger, the patient-side stamp on child accesses), the `events.create`
response, `components/delegation/` (detach ends the memberships a delegate
approved), data-types `consent/*` formats, `@pryv/cmc`, the reference
account app (consent notice, audit attribution, memberships view) and a
reference static member app. Delivered by a scheduled open-pryv.io release,
not a backlog file, so the chips carry no `backlog:` key. Public issue:
https://github.com/pryv/open-pryv.io/issues/158. Tracking card:
https://github.com/orgs/pryv/projects/5?pane=issue&itemId=271216458&issue=pryv%7Copen-pryv.io%7C158
(the `tracking_url` of every chip). Falls under **B.1** (new response field on
`events.create`, new error ids, new config keys), **B.2** (two new
`consent/*` formats, a new `request.membership` field) and **B.8** (a new
consent-bearing trigger with its own token-class gate, a new access role);
the pre-release walks are recorded under each category below.

A team sharing one Pryv account (practice, research team, bridge) reaches
patient data through CMC without an implementer backend: members are their
own accounts and join through a membership request the group accepts; the
group's core mints a short-lived, server-stamped access per member on the
patient's core from the patient's delegable grant, and sweeps those accesses
when the membership ends. Context: `context/workforce-access-patterns.md`
Pattern 3, `context/cmc-consent-primitives.md` "Group accounts",
`context/delegation-model.md` (delegates as membership administrators),
implementer-FAQ Q5 (third mechanism). Proposal:
`proposals/group-accounts-cmc.md`.

**Chips added 2026-10-14** (detail paragraphs marked "Planned, not yet
released"; no tier shift; no `tests:` or `config_keys:` added, since nothing
has shipped; `reviewed_at` unchanged):

| Scope | Ref | Kind | Impact | What will change |
|---|---|---|---|---|
| hipaa-security | 164.308(a)(3)(ii)(C) | feature | medium | member termination swept by the platform on every patient account |
| hipaa-security | 164.308(a)(4)(ii)(B) | feature | low | membership accept as the recorded authorization act |
| hipaa-security | 164.308(a)(4)(ii)(C) | feature | low | establish / narrow / remove through the membership; review from the group account |
| hipaa-security | 164.312(a)(1) | feature | low | new derived access path and its three bounds |
| hipaa-security | 164.312(a)(2)(i) | feature | medium | member identified by their own account, server-stamped (new `detail` also states Pattern 1's `callerId` caveat, shipped) |
| hipaa-security | 164.312(b) | feature | low | per-member attribution on both trails |
| iso-27001 | A.5.15 | feature | low | access-control rule for member accesses |
| iso-27001 | A.5.16 | feature | low | member identity lifecycle |
| iso-27001 | A.5.18 | feature | low | rights follow the membership (new `detail`) |
| iso-27001 | A.6.5 | feature | low | technical removal at departure (new `detail`) |
| gdpr | Art.7 | feature | low | delegable grant stated to the patient; member accesses under the grant; withdrawal ends them |
| gdpr | Art.29 | feature | low | each member's processing scoped and attributed under the grant the controller (or its processor) holds from the data subject (new `detail` also states Pattern 1, shipped) |
| gdpr | Art.32 | feature | low | access-control bullet |
| soc2 | CC6.2 | feature | low | issue after approval, remove with the membership |
| soc2 | CC6.3 | feature | low | least privilege per member and patient, still no roles |

**At release**: discharge every chip above; rewrite each "Planned" paragraph
as shipped with the release name, commit and `[CODE]` test codes; add
`cmc.memberAccess.*` and `cmc.retryLoop.enabled` to `config_keys:` where the
row cites behaviour they govern (164.308(a)(3)(ii)(C), 164.312(a)(1)); walk
the rows listed in the proposal under "Rows to walk at release without a
chip"; turn the "PLANNED" headings of the three context notes into shipped
text; turn the planned paragraph under implementer-FAQ Q5 into shipped
text. Consistency with
`ACCOUNT-DELEGATION` and `CARER-CONSENT-LINEAGE`: this work uses the
delegate accept they shipped (a delegate may accept a membership, which
carries the lineage and ends at detach unless kept) and does not lift the
owner-only refusal on `consent/request-cmc` (members, not delegates, publish
the group's patient invites); neither entry needs a change unless the
release alters those rules.

**SHIPPED** in open-pryv.io 2.0.0-rc.53 (release commit `61fb28dd`,
2026-10-15; feature commits `0f21ea91` member role and membership offer,
`0c176116` member access mint, `96e6e07e` offboarding, `a9c2fd59` every
access deletion through the route's deletion, `155367dd` integration suite,
`196de2c5` docs; review rounds `6823813d`, `34de3219`, `fb9cc5db`,
`c73d9847`, `ab48bb19`, `718a5dab`, `1fce65a5`). The withdrawal cascade it
depends on shipped in 2.0.0-rc.52 (`96af58ad`, 2026-10-14). Tests: in-process
integration `[CMCGA]` (`components/api-server/test/cmc-group-accounts.test.js`,
`[GA01]`..`[GA42]`), unit `[CMCMB]` (`[MB*]`, member role and offer), `[CMCMA]`
(`handleMemberAccess.test.js`; rows cite `[CMCMA]` and its two codes that
no other suite uses, `[MA41]`, `[MA50]`), `[CMCMR]` (`[MR*]`, offboarding),
the adapter cascade `[MAAC]`, revoke-notice queueing `[HR25]`, `[HR26]`,
`[DH25]`, `[DH26]`, `[RQ20]`..`[RQ29]`, late-notice protection `[CIR26]`,
`[CIR27]`, delegation guard exemption `[DDG04]`. Shipped differences from
the design the chips described: the mint is refused to the group's personal
and delegate tokens (membership accesses only); one mint in flight per
membership and patient, per worker process; named data streams only; a
member access never outlives its membership; every CMC and delegation
teardown is now the `accesses.delete` deletion (deletion records). Not
released at the walk, so the rows name them by release rather than as
shipped: the reference account app's consent notice, memberships view and
audit display (app-web-user-account, first release after 0.21.0), `@pryv/cmc`
3.21.0, the reference member app.

Rows walked 2026-10-15 (chips discharged, "Planned" paragraphs rewritten as
shipped with the release, commit and test codes; `CMC` added to
`pryv_primitives` where missing; no tier shift; `reviewed_at` left unchanged
so the rewritten prose awaits the next review pass):

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| hipaa-security | 164.308(a)(3)(ii)(C) | termination swept by the group's core on every patient account, residual retry and bound, group-account deletion | `CMCGA`, `CMCMR`, `GA20`..`GA23`, `GA40`, `GA41` | `cmc.retryLoop.enabled`, `cmc.memberAccess.maxTtl`, `cmc.memberAccess.sweepIntervalMs` |
| hipaa-security | 164.308(a)(4)(ii)(B) | membership accept as the recorded authorization act; offer constraints; no self-approval | `CMCMB`, `GA01`, `GA02`, `MB30`..`MB32`, `MB34` | |
| hipaa-security | 164.308(a)(4)(ii)(C) | establish / narrow (incl. team-stream deletion) / review from the group account; deletion record; records owner-only | `CMCMR`, `GA01`, `GA22`, `GA41`, `GA42`, `MR27`, `MR33` | |
| hipaa-security | 164.312(a)(1) | member access path and its bounds as shipped; Known gap rewritten as fixed in 2.0.0-rc.52 | `MAAC`, `CMCGA`, `CMCMA`, `GA01`, `GA10`..`GA12`, `GA14`, `GA15`, `GA24`, `GA31`, `MB10`, `MB12`, `MB13` | `cmc.memberAccess.*` (six keys), `cmc.retryLoop.enabled` |
| hipaa-security | 164.312(a)(2)(i) | server-stamped member identity; name-only fallback against older patient cores | `GA10`, `GA13`, `MB10`..`MB12` | `cmc.memberAccess.allowNameOnly` |
| hipaa-security | 164.312(b) | per-member attribution on both trails; deletion records; account app display named by release | `GA10`, `GA20`, `GA22`, `GA30`, `MA41` | |
| iso-27001 | A.5.15 | access-control rule for member accesses as shipped | `CMCGA`, `CMCMA`, `GA12`, `GA14`, `GA15`, `GA20`, `GA24`, `MB10` | `cmc.memberAccess.defaultTtl`, `minTtl`, `maxTtl` |
| iso-27001 | A.5.16 | third pattern shipped | `CMCGA`, `GA01`, `GA10`, `GA20`, `GA21`, `GA23` | |
| iso-27001 | A.5.18 | rights follow the membership | `CMCMR`, `GA01`, `GA10`, `GA20`, `GA22`, `GA41`, `MR25` | |
| iso-27001 | A.6.5 | technical removal at departure, residual bound | `CMCMR`, `GA20`..`GA23` | `cmc.retryLoop.enabled`, `cmc.memberAccess.maxTtl` |
| gdpr | Art.7 | group-account consent paragraph shipped (consent notice named by account-app release); §3 withdrawal: soft-delete teardowns since rc.53, Known gap rewritten as fixed in rc.52, revoke notices re-sent (issue 157), account-deletion notices not; ten formats | `MAAC`, `GA10`, `GA24`, `GA30`, `MB10`, `HR25`, `DH25`, `RQ20`..`RQ23`, `CIR26`, `CIR27` | `cmc.retryLoop.enabled` |
| gdpr | Art.29 | member processing scoped and attributed under the subject's grant | `CMCGA`, `GA01`, `GA10`, `GA12`, `GA15`, `GA20` | |
| gdpr | Art.32 | access-control bullet shipped; offers cannot ask the plugin-managed streams; invite closed from its own scope | `GA10`, `GA12`, `GA14`, `GA20`, `CN71`, `CN72`, `MB35`, `VC09` | |
| soc2 | CC6.2 | credential issued after approval, returned once, removed with the membership | `CMCGA`, `GA01`, `GA10`..`GA12`, `GA20`, `GA22`, `GA23`, `MA50` | |
| soc2 | CC6.3 | least privilege per member and patient; membership least privilege | `CMCMA`, `GA02`, `GA12`, `GA14`, `GA15`, `GA20`, `MB21`, `MB34` | |

Rows walked without a chip (the proposal's list, plus the rows the
teardown and notice changes touch):
- `gdpr.Art.8`: two "hard delete" / "best-effort" statements on a
  delegation detach rewritten (deletion record since rc.53; notice re-sent).
- `gdpr.Art.17`: account deletion extended (a deleted group account's member
  accesses deleted on the patient cores first; account-deletion notices sent
  once, not re-sent); tests `GA40`, `MR28` added.
- `hipaa-security.164.312(d)`, `soc2.CC6.1`: unchanged (members authenticate
  as their own accounts through the existing sign-in).
- `iso-27701.A.7.4.7`: unchanged (the new events are CMC records, already
  covered).
- DSAR and accounting-of-disclosures families (`gdpr.Art.15`, `soc2.P5.1`,
  `P6.7`, `hipaa-privacy.164.524`, `164.528`, `pipeda.Principle.4.9`,
  `ccpa.1798.110`, `swiss-nlpd.Art.25`): unchanged.
- Erasure family other than `gdpr.Art.17` (`ccpa.1798.105`,
  `pipeda.Principle.4.5`, `swiss-nlpd.Art.32`, `soc2.CC6.5`, `P4.3`,
  `C1.2`): unchanged (their text does not detail relationship teardown).
- B.2 rows (`gdpr.Art.20`, `hipaa-privacy.164.514`, `soc2.PI1.1`, `PI1.2`,
  `P7.1`): unchanged.
- `iso-27701.A.7.3.4` (consent withdrawal, "symmetric teardown"):
  unchanged (no hard-delete or delivery claim).

Context notes: `context/workforce-access-patterns.md` (Pattern 3 rewritten as
shipped with the differences above and a "Versions" paragraph; Pattern 2's
Known gap rewritten as fixed in rc.52; tables), `context/cmc-consent-primitives.md`
(ten formats; offers cannot ask the plugin-managed streams; "Group accounts"
as shipped; teardown record shape since rc.53; revoke-notice delivery, issue
157; code references), `context/delegation-model.md` (delegates as membership
administrators as shipped; detach deletion and notice). Implementer-FAQ Q5:
third mechanism as shipped. Section B: release walks recorded under B.1, B.2,
B.8 and B.11. Section C: the 2026-10-14 Known-gap clause discharged.
Consistency with `ACCOUNT-DELEGATION` and `CARER-CONSENT-LINEAGE`: their
rules hold; the one addition is the delegation grant guard's exemption for
`consent/request-cmc` written through a delegate-approved membership
`[DDG04]`, which does not let a delegate publish an offer; their entries'
dated "hard delete" wording is history and stays.

### Cross-account consent: a second accept on the same scope replaces the first (MERGED on open-pryv.io master `42c6bd03`, released 2026-11-26 in 2.0.0-rc.90; rows walked 2026-11-25)

**Where the work lives**: open-pryv.io master `42c6bd03` (feature commits
`b8d76459` and `8b3acea2`, merged by `13bda354`; to ship in the release
2.0.0-rc.90): `components/cmc/src/{replacedGrants,handleAccept,
handleIncomingAccept,handleIncomingBackChannel,handleMemberAccess,
handleMemberRevoke,memberLedger,memberSweep,acceptWithdrawal,retryQueue,
errorIds}.ts`. Tests: integration `[CMCSA]`
(`components/api-server/test/cmc-second-accept.test.js`, `[CSA01]`..`[CSA16]`),
unit `[CSA20]`..`[CSA47]`. No `planned:` chip was queued and no proposal
mirror exists; it follows up `GROUP-ACCOUNTS-CMC` above.

One relationship per counterparty and scope stream: a person accepting a
second invite of the same requester on the same scope replaces the first
consent (earlier grant and its accesses deleted, accept marked
`withdrawal.by: 'replaced'` with `replacedBy`; earlier invite `revoked` with
`replacedBy`). A retry never restores an older or ended consent
(`cmc-incoming-accept-superseded`, `cmc-accept-withdrawn`); a retried accept
refused for good no longer deletes a paired grant; the back-channel delivery
is retried. Group accounts: the offboarding record reports `residual`
(reasons `peer-rejected`, `grant-gone`, `grant-replaced`, `grant-unknown`)
rather than `absent` unless the patient's core confirmed the access gone; a
member access never outlives the membership, a membership joined twice
included; a member-access ask without `scopeStreamId` takes the trigger
stream's own relationship first.

**Walked 2026-11-25** (no tier change; `reviewed_at` unchanged; prose names
open-pryv.io 2.0.0-rc.90 and `42c6bd03`):

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| gdpr | Art.7 | withdrawal record gains `by: 'replaced'` + `replacedBy`; one relationship per counterparty and scope; retries never restore an older or ended consent; a paired grant kept on a refused retry | `CMCSA`, `CSA05`, `CSA06`, `CSA30`, `CSA33`, `CSA40`, `CSA41`, `CSA47` |
| hipaa-security | 164.308(a)(3)(ii)(C) | `absent` only when confirmed, residual reasons; second accept and second membership leave no member access after removal | `CMCSA`, `CSA01`, `CSA11`, `CSA14`, `CSA20`, `CSA22`, `CSA23` |
| iso-27001 | A.5.18 | one grant per group and scope; earlier invite `revoked` with `replacedBy`; asks go through the current grant | `CSA02`, `CSA05`, `CSA06` |
| iso-27001 | A.6.5 | `absent` only when confirmed; no access survives through a replaced grant or a second membership | `CSA01`, `CSA14`, `CSA20` |

Rows walked without a change:
- `hipaa-security.164.308(a)(4)(ii)(C)`, `164.312(a)(1)`, `164.312(b)`,
  `soc2.CC6.2`, `CC6.3`, `iso-27001.A.5.15`, `A.5.16`: unchanged (their
  prose states the bounds and attribution, which hold; the sweep detail
  lives in the rows above).
- `iso-27701.A.7.3.4` (consent withdrawal): unchanged (no claim about how
  many grants a relationship holds).
- Erasure and DSAR families: unchanged (account deletion and export are not
  touched).

Context notes: `context/cmc-consent-primitives.md` (withdrawal marker:
`replaced`, the replace rule, the retry refusals),
`context/workforce-access-patterns.md` Pattern 3 (asking again after a
second accept, `scopeStreamId` default, residual reasons, a membership
joined twice, the patient's second accept).

Section B:
- **B.1** (new error ids `cmc-incoming-accept-superseded`,
  `cmc-accept-withdrawn`; no new method or config key): cited in `gdpr.Art.7`
  and the context note.
- **B.2** (server-written fields: `withdrawal.by: 'replaced'` +
  `withdrawal.replacedBy` on `consent/accept-cmc`, `replacedBy` on
  `consent/request-cmc`, new residual reasons on `consent/member-revoke-cmc`):
  the event-type catalogue does not enumerate these values; re-walk
  `gdpr.Art.7` if a later catalogue version does.
- B.3 to B.11: none.
Released 2026-11-26 in open-pryv.io 2.0.0-rc.90: the four rows and two
context notes now read "Since open-pryv.io 2.0.0-rc.90 (merged on master
`42c6bd03`)" (the "not yet released" was cleared 2026-11-28).

### `ACCOUNT-AUTO-DELETION` (DELETION SHIPPED in open-pryv.io 2.0.0-rc.66 `8521c8d5`, 2026-10-30; 14 deletion chips discharged and the Art.32 chip narrowed to its transfer half, rows walked 2026-10-30; TRANSFER MERGED to open-pryv.io master `2bd4778b` (2026-11-01), not released: 5 chips kept; SUSPENSION BEFORE ERASURE SHIPPED in open-pryv.io 2.0.0-rc.106, tag on `375d32b4`, released 2026-12-11, rows walked 2026-12-10)

**Where the work lives**: open-pryv.io master since `8521c8d5` (2026-10-29),
released in 2.0.0-rc.66 (2026-10-30): `components/business/src/autoDeletion/` (`config.ts` the
`account.autoDeletion` block and its boot check, `state.ts` per-account
setting / bookkeeping / encrypted beneficiary identity, `deadline.ts` the
schedule engine, `sweep.ts` the per-core sweep),
`components/business/src/accesses/accountActivity.ts` (activity = personal +
app accesses, delegate use counted and reported),
`components/api-server/src/methods/accountAutoDeletion.ts` (`account.getAutoDeletion`
/ `account.setAutoDeletion`, `GET` / `PUT /{username}/account/auto-deletion`),
`components/api-server/src/methods/helpers/autoDeletionSweep.ts` (the sweep
in the designated API worker, the `account.autoDeletion.erase` audit row),
`auth.login` recording `lastUsed`, three mail templates
(`account-deletion-scheduled`, `-reminder`, `-blocked`, en / fr). Operator
page `customer-resources/account-auto-deletion` (dev-site2, cited in `docs:`).
Delivered by a scheduled open-pryv.io release, not a backlog file, so the
chips carry no `backlog:` key; no public issue yet.
Falls under **B.1** (two new API methods, a new `features.autoDeletion`
service-info entry, new error ids, an audited method), **B.7** (a new
per-core background loop that erases accounts), **B.11** (new config block
`account.autoDeletion.*`, new mail switches `services.email.enabled.
accountDeletion*`), and **B.2** only in the sense of a new audit event type
`audit-log/account-auto-deletion` written by the server (not a data-types
catalogue entry).

An account is deleted at a date its holder chose, or after a period without
use (latest `lastUsed` of its personal and app accesses, a delegate's included,
shared accesses never), by the holder's own schedule or by an operator
inactivity preset (default none). Reminder mails at 60, 30, 7 and 1 days, a
7-day minimum notice after the first notice actually sent, a preset clock that
starts the day it first applies (no surprise deletion of dormant accounts),
password to arm or shorten, delegates refused on set, `delete` offered only
where self-deletion is allowed, the deletion guards and erasure of
`auth.delete`, WARN log before and after, audit row where the audit outlives
the account, `dryRun`, `maxDeletionsPerPass`. The second action, **transfer
to a beneficiary, is merged to open-pryv.io master (`2bd4778b`, 2026-11-01) and NOT
released**: its chips (marked "transfer") stay until its own release. Context:
`context/data-retention-operator-owned.md` ("Account-level auto-deletion",
shipped, and "Planned: transfer to a beneficiary", which holds the Art.6 /
Art.13 / Art.14(5)(b) reading, unconfirmed). Implementer-FAQ Q31 carries the
shipped update. Primitive: `account-auto-deletion` in
`docs/pryv-primitives.md`. Proposal: `proposals/account-auto-deletion.md`.

**Chips added 2026-10-29** (detail paragraphs marked "Planned, not yet
released" or "Planned, designed and not implemented"; no tier shift; no
`tests:`, `config_keys:` or `docs:` added, since nothing is on open-pryv.io
master or the published docs site; `reviewed_at` unchanged):

| Scope | Ref | Kind | Impact | What will change |
|---|---|---|---|---|
| gdpr | Art.5 | feature | medium | §1(e): account-level storage limitation configurable (preset, holder schedule, reminders, minimum notice); event level stays operator-owned |
| gdpr | Art.5 | feature | low | transfer: §1(c) beneficiary data minimised, encrypted, erased with the transfer |
| gdpr | Art.6 | feature | low | transfer: basis for the operator's processing of beneficiary data (6(1)(f) reading, unconfirmed) |
| gdpr | Art.13 | feature | low | §2(a): a preset is a retention period for the privacy notice; holder told by confirmation and reminders |
| gdpr | Art.13 | feature | low | transfer: holder notice on when / how the operator may read beneficiary name and date of birth |
| gdpr | Art.14 | feature | low | transfer: beneficiary informed atSetup or atTrigger (Art.14(5)(b) reading, unconfirmed) |
| gdpr | Art.17 | feature | medium | erasure scheduled by the data subject (§1(a)/(b)), same path and guards as `auth.delete` |
| gdpr | Art.25 | feature | low | retention-by-default bullet: default never, preset, dry run, no surprise deletion |
| gdpr | Art.32 | feature | low | password step-up and delegate refusal on arming; transfer: identity encrypted at rest, claim token hashed |
| ccpa | 1798.105 | feature | low | consumer-scheduled deletion (no §1798.105(d) hook) |
| pipeda | Principle.4.5 | feature | medium | inactive-account retention enforceable by configuration |
| swiss-nlpd | Art.32 | feature | low | erasure scheduled by the person |
| soc2 | CC6.5 | feature | low | scheduled whole-account destruction, same path |
| soc2 | P4.2 | feature | medium | account-level retention enforced by the platform; tier review at release |
| soc2 | P4.3 | feature | low | scheduled disposal, same path |
| soc2 | C1.2 | feature | low | scheduled disposal, same path |
| iso-27701 | A.7.4.5 | feature | medium | "as soon as no longer necessary" enforceable for inactive accounts |
| iso-27001 | A.8.10 | feature | low | deletion when no longer required, schedulable |
| hipaa-security | 164.316(b)(2)(i) | feature | low | scheduled erasure follows `audit.onUserDelete`; `keep` writes an erasure audit row |

Walked without a chip: `iso-27001.A.7.14` (secure disposal or re-use of
equipment, `out-of-scope`): physical media, unaffected; the information-deletion
row is `A.8.10`, chipped instead. `iso-27701.A.7.4.7` (records of PII
processing): unchanged, the new methods are audited like any other and
add no record family the row has to name. (The sample README cited `hipaa-privacy.164.530(j)`,
which has no row in the matrix; it now cites `hipaa-security.164.316(b)(2)(i)`.)

**Deletion release walk 2026-10-30** (open-pryv.io 2.0.0-rc.66, `8521c8d5`):
every chip not marked "transfer" discharged; each "Planned, not yet
released" paragraph rewritten as shipped with the release name, commit and
test codes; `docs: [customer-resources/account-auto-deletion.md]` and the new
`account-auto-deletion` primitive added on every discharged row; no tier
shift; `reviewed_at` left unchanged so the rewritten prose awaits the next
review pass. Test codes: the sweep suite is `ADSW` (renamed from `ACSW` in
open-pryv.io `2c7989c8`, that code being the account-streams write suite's);
the configuration boot check is `[CKCF8]` (not `CKCF7` as first listed).

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| gdpr | Art.5 | §1(e) label: configurable for whole accounts, operator-owned for records; shipped paragraph | `ACXP2`, `ACXP3`, `ACXP8`, `ACXP10`, `ACXP19`, `ACAC1`, `ACAC2`, `ACAC7`, `ADSW8`, `ADSW9`, `ADSW13`, `ACST14`, `LGLU3`, `CVAD3` | `account.autoDeletion.inactivity.defaultDays`, `.userOverride`, `.allowUserOptOut`, `.reminders.leadDays`, `.reminders.minNoticeDays`, `.dryRun`, `accessTracking.isActive` |
| gdpr | Art.13 | §2(a) preset in the privacy notice; confirmation and reminders as shipped (transfer chip kept) | `ACST1`, `ACST2`, `ACST15A`, `ACST15B`, `ACRM1` | `account.autoDeletion.inactivity.defaultDays`, `services.email.enabled.accountDeletionScheduled`, `services.email.enabled.accountDeletionReminder` |
| gdpr | Art.17 | erasure caller-triggered or scheduled; shipped paragraph (password, delegate, self-deletion, use wins, guards, audit row, completion, cap) | `ACST3`, `ACST4`, `ACST5`, `ACST10`, `ACST15A`, `ADSW8`, `ADSW12`, `ADSW16`, `ADSW17`, `ADSW19`, `ADSW27` | `account.autoDeletion.enabled`, `account.autoDeletion.maxDeletionsPerPass` |
| gdpr | Art.25 | retention-by-default bullet as shipped | `ACCF1`, `ACXP2`, `ACXP8`, `ACXP13`, `ADSW12`, `ADSW13` | `account.autoDeletion.inactivity.defaultDays`, `.dryRun`, `.maxDeletionsPerPass` |
| gdpr | Art.32 | delegate refusal and password step-up as shipped (sign-in tally); chip narrowed to the transfer identity | `ACST3`, `ACST4`, `ACST5`, `ACST18`, `ACST15A` | |
| ccpa | 1798.105 | consumer-scheduled deletion as shipped; §1798.105(d) via `enabled: false` | `ACST3`, `ACST10`, `ADSW8`, `ACRM1` | `account.autoDeletion.enabled` |
| pipeda | Principle.4.5 | inactive-account retention by configuration as shipped | `ACXP2`, `ACXP3`, `ACXP8`, `ACST14`, `ADSW9` | `account.autoDeletion.inactivity.defaultDays`, `.reminders.minNoticeDays` |
| swiss-nlpd | Art.32 | erasure scheduled by the person as shipped | `ACST3`, `ACST10`, `ACRM1`, `ADSW8` | |
| soc2 | CC6.5 | scheduled whole-account destruction as shipped | `ADSW8`, `ADSW12`, `ADSW17`, `ADSW19` | `audit.onUserDelete`, `account.autoDeletion.inactivity.defaultDays` |
| soc2 | P4.2 | account-level retention as shipped; tier reviewed and kept (below) | `ACXP2`, `ACXP3`, `ACXP8`, `ACST8`, `ACST9`, `ACST14`, `ADSW13` | `account.autoDeletion.inactivity.defaultDays`, `.allowUserOptOut`, `.userOverride`, `.dryRun` |
| soc2 | P4.3 | scheduled disposal as shipped | `ADSW8`, `ADSW19` | |
| soc2 | C1.2 | scheduled disposal as shipped | `ADSW8`, `ADSW19` | |
| iso-27701 | A.7.4.5 | inactive-account deletion by configuration as shipped | `ACXP2`, `ACXP3`, `ACXP8`, `ACST10`, `ACST14`, `ADSW8` | `account.autoDeletion.inactivity.defaultDays`, `.reminders.minNoticeDays` |
| iso-27001 | A.8.10 | schedulable whole-account deletion as shipped | `ACXP3`, `ACXP8`, `ADSW8`, `ADSW19` | `account.autoDeletion.inactivity.defaultDays` |
| hipaa-security | 164.316(b)(2)(i) | erasure audit row with `keep` as shipped | `ADSW17` | |

Tier review: `soc2.P4.2` stays `facilitated` / `low` / `storage`. The account
level is now configurable, but P4.2 covers the retention of all personal
information and retention of records inside an account (the bulk of it)
stays the operator's scheduled job; the detail says so. `gdpr.Art.5` keeps
`implemented` (the row's tier is per article; the §1(e) label inside the
detail now reads configurable for whole accounts). Context note, FAQ Q31,
`samples/scheduled-retention-job/README.md` (and the comment in its
`src/retention.js`) rewritten as shipped. **At the
transfer release**: discharge the "transfer" chips (gdpr Art.5 second chip,
Art.6, Art.13 second chip, Art.14, the transfer half of Art.32) and walk the
delegation rows listed in the proposal (a controller can be set by a claim).

**2026-11-23 (open-pryv.io master `98b286d5`, 2.0.0-rc.90)**: support reset `system.autoDeletion.reset` (`POST
/system/admin/auto-deletion/clear`), the sweep's re-read before acting, and
the transfer claim-invite check. No chip discharged or added (the 5 transfer
chips stay); rows walked under B.1 ("Walked 2026-11-23 for the auto-deletion
support reset"). At the transfer release, also move the claim-invite codes
(`ADCLP`, `ADTI1`..`ADTI4`, `DACK1`..`DACK5`) from the `gdpr.Art.32` prose
into the rows' `tests:` (proposal step 6).

**Walked 2026-12-10 for the suspension before erasure (open-pryv.io
2.0.0-rc.106, not merged nor released at this walk).** Where the work
lives: open-pryv.io branch `feat/autodel-suspension` (from master
`6ce1a18b`, master `5c2a076b` merged in; commits `1d8c0f7e` the setting,
`17ad613a` the lock at the access expansion, `2bb484c9` the sweep's
suspension, `account.reactivate` and the mails, `e13ae2fb` restore,
`e3431695`, `e866edf3`, `7ab86332` review fixes (lock with a grace only,
peer notices, OAuth, lift on use), `5928985f` the store key and the mail
switch, `8427d413` a test list, `a7a1d580` re-check fixes: a settle window
before a use lifts a suspension, a reactivation is a use, the
authorization-code grant gated, the CMC member-revoke notice no longer
let through). Code:
`components/business/src/autoDeletion/` (`config.ts`
`suspension.graceDays`, `state.ts` the `suspended` field of the schedule
row, `suspension.ts`, `suspensionGate.ts`, `sweep.ts`),
`components/business/src/MethodContext.ts`
(`checkAccountNotSuspended`), `components/api-server/src/methods/accountAutoDeletion.ts`
(`account.reactivate`), `components/oauth2/` (refresh, exchange,
authorization code, introspection), mail template `account-suspended`.
Public evidence: CHANGELOG-v2 `## Unreleased` "Auto-deletion: an account
can be suspended before its erasure (opt-in)", CHANGELOG-v2-back.
Developer site: dev-site2 `main` (account auto-deletion "Suspension
before erasure", API reference, platform configuration, emails setup,
change log 2.0.0-rc.106), not published at this walk.

No `planned:` chip discharged or added (the 5 transfer chips stay); no
tier shift; `reviewed_at` unchanged. Rows say "from open-pryv.io
2.0.0-rc.106 (not released at this walk)". The test codes are in the
rows' `tests:` already, but they exist only on the branch:
**`npm run validate` fails on them against open-pryv.io master until the
branch is merged; validate against the branch's tree, and push this
walk only once open-pryv.io master holds them** (the CI checks out
master).

| Scope | Ref | What changed | Added to `tests:` | Added to `config_keys:` |
|---|---|---|---|---|
| gdpr | Art.5 | §1(e) paragraph: the opt-in grace, the storage period stated is deadline plus grace, the off-and-on hazard | `ASUC1`, `ASUS1`, `ASUL1`, `ASUR1`, `ASUL14`, `ASUL15` | `account.autoDeletion.suspension.graceDays` |
| gdpr | Art.13 | new paragraph: the notice states the grace; what the holder is mailed and shown | `ASUM1`, `ASUM4`, `ASUM5`, `ASUR9` | `account.autoDeletion.suspension.graceDays`, `services.email.sendAccountSuspended` |
| gdpr | Art.17 | new paragraph: suspension at the deadline, erasure at the fixed date through every check, the lock on every transport, peer notices, reactivation, transfers excluded, the grace against the holder's own date (Art.12 §3 reading, unconfirmed), rollback | `ASUS1`, `ASUS2`, `ASUS3`, `ASUS6`, `ASUS7`, `ASUS8`, `ASUS9`, `ASUS10`, `ASUS14`, `ASUL1`, `ASUL5`, `ASUL7`, `ASUL11`, `ASUO1`, `ASUO2`, `ASUH1`, `ASUB1`, `ASUB2`, `ASUB3`, `ASUR1`, `ASUR2`, `ASUR4`, `ASUR5` | `account.autoDeletion.suspension.graceDays` |
| soc2 | P4.2 | the stated retention includes the grace; cap and dry run | `ASUS2`, `ASUS8`, `ASUS9`, `ASUL1`, `ASUR1` | `account.autoDeletion.suspension.graceDays` |
| iso-27701 | A.7.4.5 | the documented period includes the grace | `ASUS2`, `ASUL1`, `ASUR1` | `account.autoDeletion.suspension.graceDays` |
| pipeda | Principle.4.5 | the stated period includes the grace | `ASUS2`, `ASUR1` | `account.autoDeletion.suspension.graceDays` |
| iso-27001 | A.8.10 | the erasure at the end of the grace passes the checks again; rollback | `ASUS2`, `ASUS7`, `ASUL1` | `account.autoDeletion.suspension.graceDays` |
| hipaa-security | 164.312(b) | new paragraph: the two new trail records, `account.reactivate` audited, the reset row's `was.suspended`, the erasure record's `suspendedAt` | `ASUR7`, `ASUR8`, `ASUL1` | |

Also updated: `context/data-retention-operator-owned.md` (new section
"Suspension before erasure", the status note, the legal-hold point),
`docs/pryv-primitives.md` (`account-auto-deletion`: one bullet).

Walked without change: `gdpr.Art.25` (the default stays: no preset, no
grace, nothing deleted), `gdpr.Art.32` (the lock is an availability
restriction of one account, not a new safeguard of the row's
categories), `gdpr.Art.6` and `Art.14` (transfer only; transfers are
never suspended), `ccpa.1798.105`, `swiss-nlpd.Art.32`, `soc2.CC6.5`,
`soc2.P4.3`, `soc2.C1.2` (the disposal path is unchanged, only later),
`hipaa-security.164.316(b)(2)(i)` (the erasure record and
`audit.onUserDelete` unchanged), `iso-27001.A.8.2` and `A.8.9` (they
name the `account.autoDeletion.*` store keys as a family, owner only,
which the new key joins), `iso-27001.A.8.5`, `soc2.CC6.1` and
`hipaa-security.164.312(e)(1)` (they cite the sweep's pass for the
shared-secret purge only, unchanged).

Section B:
- **B.1**: new API method `account.reactivate` (`POST
  /{username}/account/auto-deletion/reactivate`, personal token, no
  password); new error id `account-suspended` (403, `data.eraseAt` to
  personal accesses); new audit actions `account.autoDeletion.suspend`
  and `account.autoDeletion.reactivateByPolicy` (written by the sweep in
  the account's own trail); `account.getAutoDeletion` answers
  `username`, `suspended`, `suspendedAt`, `eraseAt`; service info
  `features.autoDeletion.suspensionGraceDays`; the reset's `was.suspended`.
  Cited on `gdpr.Art.17`, `Art.13`, `hipaa-security.164.312(b)`.
- **B.9** (OAuth2): a suspended account's refresh, token exchange and
  authorization code answer `invalid_grant`, introspection `active:
  false` (`[ASUO1]`, `[ASUO2]`): cited on `gdpr.Art.17`. The OAuth-specific rows
  of B.9 were not walked in this pass (the change refuses one
  account's sessions; it changes no client registration, grant or
  token rule).
- **B.11**: new config keys `account.autoDeletion.suspension.graceDays`
  (per core and platform store, owner only, `gitops` profile) and
  `services.email.sendAccountSuspended` /
  `services.email.accountSuspendedTemplate`; schedule row in the
  key-value store gains `suspended`; a restore drops it. Rollback
  hazard (an earlier release erases suspended accounts) in the rows and
  the context note.
- B.2 to B.8, B.10: none.

At release:
1. **Release.** Replace "not released at this walk" / "not released at
   this note's update" (rows, context note, primitive, this note) and
   name the tag; check the tag contains the branch's merge, run `npm run
   validate` against the tag's tree.
2. **Codes to check then**: `ASUC1` (business config test), `ASUC4`,
   `ASUS1`..`ASUS15` (with `ASUS4B`, `ASUS4C`), `ASUL1`, `ASUL3`..`ASUL5`,
   `ASUL7`..`ASUL16`, `ASUB1`..`ASUB3`, `ASUR1`..`ASUR5`,
   `ASUR7`..`ASUR11`, `ASUM1`..`ASUM6`
   (`components/api-server/test/account-auto-deletion-suspension.test.js`),
   `ASUT1`..`ASUT6` (`components/business/test/unit/autoDeletion-suspension.test.js`),
   `ASUO1`, `ASUO2` (`oauth2-introspect-revoke.test.js`), `ASUH1` (hfs-server).
   A code renamed or dropped on the branch before the merge is fixed in
   the rows first.
3. **Withdrawn before release**: remove the sentences and codes above.

Applied 2026-12-11, the suspension **released in 2.0.0-rc.106** (tag on
`375d32b4`, cut without the account transfer): the branch's commits listed
above are all in the tag (`merge-base --is-ancestor`); "not released at this
walk" / "not released at this note's update" removed from the rows (gdpr
Art.5, Art.13, Art.17; hipaa-security 164.312(b); iso-27001 A.8.10;
iso-27701 A.7.4.5; pipeda Principle.4.5; soc2 P4.2), the context note and
the primitive. Every code of step 2 is in the tag's test files except
**`ASUS10` and `ASUS14`**, the two "a transfer is never suspended" tests:
they test the account transfer, which is on open-pryv.io master and not in
the tag. They stay in `gdpr.Art.17` (`tests:` and prose), the context note
and the primitive, whose sentences now say the transfer is not released;
at the transfer release nothing more is needed, at its withdrawal they go
with the 5 transfer chips. The developer site published the suspension
pages with the release (pryv.github.io `3e6c7e46`, from dev-site2 `main`
`fad2c5d` with the transfer docs reverted; the suspension pages there say
nothing of transfers).

### `ERASURE-LEDGER` (SHIPPED in open-pryv.io 2.0.0-rc.89, master `83e14c94`; no chip was queued; rows walked 2026-11-21)

**Where the work lived**: `open-pryv.io` (https://github.com/pryv/open-pryv.io/issues/154);
released in 2.0.0-rc.89 (tag on `4683a217`, 2026-11-26, a hotfix from
2.0.0-rc.88 that carries the ledger only).
A durable record per erased account in the platform database (keyed
hashes of the user id and username, dates, trigger, core, steps, audit
mode; no personal content), written as the erasure's last step; admin
routes `GET /system/admin/erasures` (`system.erasures.list`) and
`POST /system/admin/erasures/lookup` (`system.erasures.get`); config
`accountErasure.ledger.enabled` / `.retentionDays` (1825; the shortest
set on any core applies) / `.hmacKey` (a key change disarms older
records unless the old key is kept); `bin/backup.js --restore` refuses an
account erased after its backup, or with an unfinished erasure started
since, and fails closed without a ledger key (`--restore-erased`
overrides; `restoredAt` stamped after a passing `--verify-integrity`; a
failed stamp exits 4); platform backups carry the ledger;
`bin/erasures.js` (`--list`, `--check`, `--replay [--apply]`, the replay
listing ids and keeping `firstDeletedAt` / `firstTrigger`). The merge
includes the fixes of an independent review. Test codes `[ERLG*]`,
`[ERLA*]`, `[ERLR*]`, `[ERLT*]`
(`components/api-server/test/erasure-ledger.test.js`) and `[2CEL1]`
(`reg-2core-seq.test.js`).

**Nothing to discharge**: the gap was recorded only as "not in scope of
v1" in `proposals/account-auto-deletion.md`, with no `planned:` chip. The
entry is created as shipped; the walk is recorded under B.11 ("Walked
2026-11-21 for the erasure ledger"). Wording: "erasure ledger" now names
this durable record only; the per-core `account_erasures` row is "the
record of the erasure in progress" (reworded on `gdpr.Art.5` and in the
B.11 unfinished-registrations record).

| Scope | Ref | Outcome (applied) |
|---|---|---|
| gdpr | Art.5 | §2 accountability: proof of erasure paragraph; no tier shift |
| gdpr | Art.17 | new paragraph "Proof of erasure and restores"; no tier shift |
| gdpr | Art.30 | one register line for the ledger; no tier shift |
| ccpa | 1798.105 | overview: deletion confirmable later; no tier shift |
| iso-27001 | A.8.10 | new paragraph "Record of each deletion"; no tier shift |
| iso-27001 | A.8.13 | restore refusal, ledger in platform backups, replay in the drill; no tier shift |
| hipaa-security | 164.316(b)(2)(i) | ledger retention against the six-year floor; no tier shift |

Proposal: `proposals/erasure-ledger.md` (Status: shipped in `83e14c94`).
Released 2026-11-26: the rows above and the proposal name open-pryv.io
2.0.0-rc.89. The `transfer-fallback` and `unfinished-registration`
trigger values came after it: `unfinished-registration` ships in
2.0.0-rc.90, `transfer-fallback` with the account transfer, which
2.0.0-rc.90 does not carry. `creation-undone` (a delegated account
creation rolled back or undone, recorded from 2.0.0-rc.104; nothing was
written for it before) updated `gdpr.Art.17` "Proof of erasure and
restores" on 2026-12-09; no tier shift. Released in 2.0.0-rc.104 (tag on
`2f724ed2`, 2026-12-10; master `430f240e` in the tag); `ERLGA` and `ERLRA`
are in the tag's test files and the row's `tests:`.

### `ENCRYPTED-OFFHOST-BACKUPS-AS-TRANSFER-SURFACE` (documentation only: no code, no chip, no tier shift; rows walked 2026-11-25)

**Where the work lived**: this repository. The question "my encrypted
backups go to a bucket in another country: transfer? processor?" now has
its own note, `context/encrypted-offhost-backups.md`, and FAQ Q35. No
`planned:` chip was queued and no `proposals/` mirror exists, since no row
shifts. The FAQ round produced no new slug.

| Scope | Ref | What changed |
|---|---|---|
| gdpr | Art.44 | overview: an EU/EEA hosting raises no transfer by itself, copies and remote access are analysed on their own (was "no Chapter-V analysis is needed"); detail: off-host backups paragraph |
| gdpr | Art.28 | detail: the backup destination is a processor outside the opt-in integration table; §3(g) copies in backups end with the backup retention |
| iso-27001 | A.8.13 | overview pointer; detail: "Offsite copies" paragraph |
| gdpr | Art.44, Art.46 | detail, corrected in the same walk: PlatformDB at-rest encryption is no longer called backlog (companion container or host disk encryption), PII hashing is the default since open-pryv.io 2.0.0-rc.3, not opt-in |

Corrected in the same walk, no row: FAQ Q25 (MFA sessions are core-local;
options A and B settled), FAQ Q23 and
`context/subprocessor-posture-and-data-flow.md` (`service.eventTypes` is
required, no built-in default), `context/cmc-consent-primitives.md`
(built files of data-types), the `account-backup-tool` primitive (webapp
coverage), the keyspace table and option statuses of
`context/cross-border-platformdb-implications.md`.

**Walk the note again when:**
- an open-pryv.io release changes what an encrypted `bin/backup.js` run
  leaves in clear (`storages/interfaces/backup/`: directory names,
  `chain.json`, file headers, `encryption.json`, `manifest.sig`), its
  algorithms or key models, what the platform data of a whole-core backup
  holds, or adds an upload or an expiry of its own;
- the EDPB replaces Recommendations 01/2020, Guidelines 05/2021 or
  Guidelines 07/2020, or guidance on encrypted data follows the Court's
  judgment in C-413/23 P.

### Account creation audit record, hosting refusal, platform reads without an answer (open-pryv.io 2.0.0-rc.90; rows walked 2026-11-26)

**Where the work lives**: shipped in open-pryv.io 2.0.0-rc.90 (tag
`44a849db`, 2026-11-26; 2.0.0-rc.89 is a hotfix of 2.0.0-rc.88 and
carries none of this). No `planned:` chip was queued and no proposal
mirror exists. Changes and their tests:
- `account.created` (type `audit-log/account`), the first record of a new
  account's own trail, for a registration, `system.createUser` and
  `delegations.createAccount`: `components/api-server/src/methods/helpers/
  accountCreationAudit.ts`; tests `[AACR1]`..`[AACR9]`, `[AACRC]`..`[AACRE]`
  (`components/api-server/test/audit-account-created.test.js`), `[AACRA]`
  (`AuditFilter`), `[AACRB]` (breach-scope report).
- An audit filter group that is not a whole name refuses the boot `[AFGW]`.
- A registration for a hosting no available core serves is refused (`400
  invalid-parameters-format`, `data.param: 'hosting'`, `reason`
  `hosting-unknown` or `hosting-unavailable`): `components/platform/src/
  Platform.ts` `selectCoreForRegistration`; tests `[MCHR1]`, `[MC05E]`,
  `[MC05F]`, `[MC05G]` (`reg-multicore.test.js`).
- Platform reads without an answer wait up to
  `storages.engines.rqlite.readWaitMs` (3000 ms), then answer `503
  api-unavailable` with `Retry-After: 2` (OAuth `temporarily_unavailable`,
  DNS `SERVFAIL`): tests `[RQNR1]`..`[RQNR8]`, `[PNAH1]`..`[PNAH3]`,
  `[IGNA1]`, `[ORNA1]`, `[DNNA1]`..`[DNNA4]`.
- Error id `unsupported-operation` (501) replaces `api-unavailable` for an
  operation a data store does not support `[UNSO1]`; a custom data store's
  own `@pryv/datastore` copy keeps its error ids `[XDSE1]`..`[XDSE4]`; the
  OAuth sweep removes an orphan session like a failed code exchange
  `[OSWM1]`..`[OSWM3]`.

**Walked 2026-11-26** (no tier change; `reviewed_at` unchanged; prose names
"open-pryv.io 2.0.0-rc.90"; prose only at the walk, the test codes
joined `tests:` at the release, see below):

| Scope | Ref | What changed |
|---|---|---|
| hipaa-security | 164.312(b) | account creation is the first record of the account's trail; filter, breach-scope and forwarded-registration behaviour |
| iso-27001 | A.8.15 | `account.created`; a filter group that is not a whole name refuses the boot |
| gdpr | Art.30 | the per-subject history starts at the account's creation |
| iso-27001 | A.8.14 | reads without an answer: bounded wait, `503` + `Retry-After`, DNS `SERVFAIL`, `readWaitMs` |
| gdpr | Art.3 | a hosting no core serves is refused instead of a placement on the receiving core |
| gdpr | Art.45 | same, one sentence |
| swiss-nlpd | Art.16 | registration placement for a CH hosting |

Also updated: `docs/pryv-primitives.md` (`data-residency`: the refusal).

Rows walked without a change:
- `gdpr.Art.44`, `Art.46`: unchanged (they describe where data sits once
  placed; the placement rule lives on Art.3).
- Data-store and OAuth rows: unchanged (the error id change, the foreign
  data-store error ids and the orphan sweep make no matrix claim false).

Section B:
- **B.1** (changed error id `unsupported-operation`; new refusal reasons
  `hosting-unknown`, `hosting-unavailable`; a new `503` meaning of
  `api-unavailable`): cited in the rows above; no row named the former 501
  id.
- **B.2** (new audit type `audit-log/account`, listed by the event-type
  catalogue from data-types 1.4.0): re-walk `hipaa-security.164.312(b)` if
  the catalogue changes its fields.
- **B.11** (new config key `storages.engines.rqlite.readWaitMs`): cited on
  `iso-27001.A.8.14` in prose; added to that row's `config_keys` at the
  release.
- B.3 to B.10: none.

**Released 2026-11-26** (tag `44a849db`): the seven rows and the
primitive name open-pryv.io 2.0.0-rc.90. Test codes added to `tests:`:

| Scope | Ref | Tests added |
|---|---|---|
| hipaa-security | 164.312(b) | `AACR1`..`AACR9`, `AACRA`..`AACRE` |
| iso-27001 | A.8.15 | `AACR1`, `AACR3`, `AACR4`, `AACR7`, `AACRA`, `AFGW` |
| gdpr | Art.30 | `AACR1`, `AACR3`, `AACR4` |
| iso-27001 | A.8.14 | `RQNR1`..`RQNR8`, `PNAH1`..`PNAH3`, `IGNA1`, `ORNA1`, `DNNA1`..`DNNA4` (and `config_keys` `storages.engines.rqlite.readWaitMs`) |
| gdpr | Art.3 | `MCHR1`, `MC05E`, `MC05F`, `MC05G` |
| gdpr | Art.45 | `MCHR1`, `MC05E` |
| swiss-nlpd | Art.16 | `MCHR1`, `MC05E`, `MC05F` |

### Mail switches are flat booleans (open-pryv.io 2.0.0-rc.91; rows walked 2026-11-26)

**Merged 2026-11-26** to open-pryv.io master (`0dfd6ec9`); **released
2026-11-27** in open-pryv.io 2.0.0-rc.91, with the 8 switches below that
are not the account transfer's (the six `sendAccountTransfer...` come with
the transfer, which rc.91 does not carry).

**Where the work lives**: open-pryv.io branch `feat/email-switches-flat`
(shipped in 2.0.0-rc.91; rc.90 does not carry it). No
`planned:` chip was queued and no proposal mirror exists. Configuration
change, BREAKING for operators:
- `services.email.enabled` is always a boolean, the whole-mail switch
  (`false` turns every mail off; `true`, the default, leaves each mail to
  its own switch).
- The 14 per-mail switches that were its sub-keys are flat booleans of
  `services.email`, named `send` + the former name: `sendWelcome`,
  `sendResetPassword`, `sendVerifyEmail`, `sendMfaChange`,
  `sendExternalIdReleased`, `sendAccountDeletionScheduled`,
  `sendAccountDeletionReminder`, `sendAccountDeletionBlocked` and the six
  `sendAccountTransfer...` (`Named`, `Claim`, `Started`, `Cancelled`,
  `Lapsed`, `Completed`). All default to `true`, as before.
- A core whose configuration still holds `services.email.enabled` as an
  object, in any configuration source, refuses to boot and names every key
  with its replacement (so a mail switched off is never sent again because
  of the upgrade); a switch that is not `true` or `false` is refused too.
  `bin/check-config.js` reports the same. Migration guide:
  `MIGRATION-services-email-enabled.md` in open-pryv.io.

**Walked 2026-11-26** (no tier change; `reviewed_at` unchanged; no claim
changes, only the names of the switches):

| Scope | Ref | What changed |
|---|---|---|
| gdpr | Art.12 | `config_keys` `services.email.sendExternalIdReleased` (was `services.email.enabled.externalIdReleased`); the detail paragraph names both, the former up to rc.90 |
| gdpr | Art.13 | `config_keys` `services.email.sendAccountDeletionScheduled`, `services.email.sendAccountDeletionReminder` (were `services.email.enabled.accountDeletionScheduled` / `accountDeletionReminder`) |

Also updated: `docs/pryv-primitives.md` (`external-id-index`: the switch),
`proposals/account-auto-deletion.md` (the transfer release's `config_keys`
step names `services.email.sendAccountTransfer*`), and the
`EMAIL-VERIFICATION` entry above (the key to cite if an identity-assurance
claim is taken up). The earlier walk records in this file
(`EMAIL-VERIFICATION`, `ACCOUNT-AUTO-DELETION`, the external-id entries of
B.1 and B.11) keep the former names: they record what was cited at the time.

Section B:
- **B.11** (renamed config keys; a former shape that refuses the boot):
  the two rows above; no other row cites a mail switch.
- B.1 to B.10: none.
Released in open-pryv.io 2.0.0-rc.91 (2026-11-27): the `gdpr.Art.12`
detail and the primitive name that release. If the release is
rolled back to a version before it, put the former key names back in the
two rows' `config_keys`.

### Account deletion and restore records in the account's own trail (open-pryv.io 2.0.0-rc.91; rows walked 2026-11-26)

**Merged 2026-11-26** to open-pryv.io master (`803469b0`); **released 2026-11-27** in open-pryv.io 2.0.0-rc.91. Also in that merge: a restore under another
user id onto the id of an erased account is refused without `--restore-erased` (`ERLRT`).

**Where the work lives**: open-pryv.io branch
`feat/audit-account-closing-records` (not merged to master at this walk;
shipped in 2.0.0-rc.91). No `planned:` chip was queued and
no proposal mirror exists. Changes and their tests:
- `account.deleted` (type `audit-log/account`), written in the account's
  own trail only under `audit.onUserDelete: keep`, before any of the
  account's data goes, for every erasure path (holder, admin key,
  auto-deletion sweep, completion of an unfinished erasure,
  `bin/erasures.js --replay`, `bin/reconcile-user-cores.js
  --registrations`, roll-back of a delegated account's failed creation):
  `source.name` (who), `record.trigger` (the erasure ledger's word, a
  closed list, anything else `unknown`); the client address and the
  personal access that asked for a holder deletion only. Recorded erasure
  step `recordAccountDeleted` (after the teardown, before the first data
  step), listed in the ledger's `stepsCompleted`. Bounded write: no answer
  within 10 s counts as a lost record and the erasure goes on (the same
  bound for the sweep's `account.autoDeletion.erase`). Code:
  `components/business/src/auth/accountAudit.ts`,
  `components/business/src/auth/deletion.ts`. Tests `[AADL1]`..`[AADL9]`,
  `[AADLD]`, `[AADLF]` (`components/api-server/test/audit-account-deleted.test.js`),
  `[AADL6]`, `[ADSW28]` (sweep), `[AADLA]` (`AuditFilter`), `[AADLB]`,
  `[AADLE]` (breach-scope report), `[AADLC]` (method classes).
- `account.restored`, written by `bin/backup.js --restore` in the trail of
  each account restored and kept (after the backup's records; none for a
  `--verify-integrity` roll-back): `record.backupDate` (UTC date of the
  backup's data for the account, left out when implausible), `target`
  (`new` / `existing`), `afterErasure` (`completed` / `unfinished`).
  Code: `components/business/src/backup/RestoreOrchestrator.ts`,
  `bin/backup.js`. Tests `[AARS1]`..`[AARS9]`, `[AARSA]`, `[AARSF]`
  (`components/api-server/test/audit-account-restored.test.js`).
- Under `keep`, a restore (`--overwrite`, roll-back, cleanup of a failed
  restore) keeps the trail it finds; a trail the restore created for an
  account it removes is deleted with it: `[AARSC]`, `[AARSD]`, `[AARSE]`,
  `[AARSG]`.
- SQLite audit import on restore skips ids already present, as
  PostgreSQL does (the events import stays strict): `[SQIM1]`, `[SQIM2]`
  (`storages/engines/sqlite/test/import-existing-id.test.js`), `[AARSB]`
  (audit storage conformance, `storages/interfaces/`: outside the
  validator's test glob, prose only).
- The sweep's `account.autoDeletion.erase` audit copy no longer holds the
  username: `[ADSW17]`.

**Walked 2026-11-26** (no tier change; `reviewed_at` unchanged; prose
names "open-pryv.io 2.0.0-rc.91"; the test codes are in
the rows' `tests:` already, the validator resolving them against the
open-pryv.io checkout, which held the branch at this walk: **validate with
open-pryv.io on that branch or on a master that merged it**):

| Scope | Ref | What changed |
|---|---|---|
| hipaa-security | 164.312(b) | both records, their fields, the bound, filters and breach-scope; "not counted" exception for the erasure records |
| hipaa-security | 164.316(b)(2)(i) | the kept trail records its end; a restore under `keep` no longer replaces the retained trail; sweep record without username |
| hipaa-security | 164.308(a)(7)(ii)(B) | the audit trail across a restore |
| iso-27001 | A.8.15 | both records, bounded, never blocking |
| iso-27001 | A.8.13 | the audit trail across a restore, SQLite import, drill line |
| iso-27001 | A.8.10 | the kept trail records the deletion, the ledger step |
| gdpr | Art.17 | new paragraph "The kept trail records the erasure itself"; residual: the holder's address kept under `keep`; sweep record without username |
| gdpr | Art.30 | the per-subject history records the account's end and restores |
| ccpa | 1798.105 | the kept trail under a record-keeping exception; restore visible |
| iso-27701 | A.7.4.5 | what a kept trail keeps after the deletion |
| soc2 | CC6.5 | every destruction recorded under `keep`; sweep record without username |

Also updated: `docs/pryv-primitives.md` (`audit`: the server's records
about the account itself).

Not walked: `gdpr.Art.5` (its accountability paragraph cites the ledger,
which is unchanged; the new record is detailed on Art.17) and the MDR rows
(no row cites `audit.onUserDelete`). The record is the last one the server
writes on purpose, not a seal: under `keep` the trail stays open, so no
integrity row should cite it as one.

Section B:
- **B.1** (new audit actions `account.deleted`, `account.restored`, in
  `ALL_METHODS`, with a user; a filter listing methods one by one must add
  them): cited on `hipaa-security.164.312(b)` and `iso-27001.A.8.15`.
- **B.2** (`audit-log/account` description and fields, data-types 1.4.0,
  unpublished; `account-auto-deletion` drops its username): re-walk
  `hipaa-security.164.312(b)` when data-types 1.4.0 is published.
- **B.11** (backup behaviour: a restore under `keep` keeps the trail; new
  erasure step in the ledger): cited on `iso-27001.A.8.13`, `A.8.10`,
  `hipaa-security.164.308(a)(7)(ii)(B)`. No new config key (the 10 s
  bound is not configurable).
- B.3 to B.10: none.
Released in open-pryv.io 2.0.0-rc.91 (2026-11-27): the eleven rows, the
primitive and this entry name that release; merge SHA `803469b0`.

### Access tokens and session ids at rest; PostgreSQL unindexed-user guard by advisory lock (open-pryv.io 2.0.0-rc.92; rows walked 2026-11-27)

**Merged 2026-11-27** to open-pryv.io master (`3aa9dd30`); **released
2026-11-28** in open-pryv.io 2.0.0-rc.92 (tag on `0a69a4ef`).

**Where the work lives**: open-pryv.io master `3aa9dd30` (merged
2026-11-27, after the 2.0.0-rc.91 tag); both changes shipped in
2.0.0-rc.92. No `planned:` chip was queued and no proposal exists for
them.

**Change 1, access tokens and personal session ids at rest.** Up to
2.0.0-rc.91 they are stored in clear and looked up by value. From
2.0.0-rc.92:
- Each one is stored as a keyed hash (HMAC-SHA256 over the account id and
  the token; the session hash without the account id), the only lookup
  key, plus an AES-256-GCM copy in the version 2 at-rest envelope, its
  context binding the account id and the hash; `accesses.get` still
  returns `token`, clients see no change. Four keys derived by HKDF-SHA256
  (labels `access-token-hash-v1`, `access-token-enc-v1`,
  `session-id-hash-v1`, `session-id-enc-v1`) from the new optional SECRET
  `auth.accessTokensKey` (base64, 32 bytes, YAML only, a placeholder
  refuses the boot), else from `auth.adminAccessKey`; no unkeyed
  fallback. Code: `components/business/src/accesses/tokenProtection.ts`,
  contract `storages/interfaces/_shared/tokenProtection.ts`, engines
  `storages/engines/{postgresql,sqlite}` (PostgreSQL migrations
  `20261127_120000` to `20261127_120200`).
- First start converts every stored token in place before the workers
  start; with `migrations.autoRunOnStart: false` the core refuses to start
  while rows wait for the conversion (`node bin/migrate.js up`). A core
  finding tokens under another key root refuses to start.
  `bin/access-tokens.js status` / `rekey --previous-key-file <path>` /
  `unprotect --yes` (rollback to an earlier image).
- Not covered: backups written by `bin/backup.js` (tokens in clear, so
  they restore under another key), copies taken before the upgrade, old
  row versions until `VACUUM` (PostgreSQL `VACUUM (FULL) accesses,
  sessions;`; SQLite vacuumed at the first start), a PostgreSQL log of
  bound parameters during the conversion, and tokens held elsewhere (the
  `/reg/access` polling state, the endpoint of a pending deletion notice to
  a peer core, CMC credential URLs in `clientData`).
- Residual accepted by the operator for this release: while
  `integrity.isActive.accesses` is on (the default), each access row
  keeps its unkeyed `integrity` hash over the access, token included, so
  a low-entropy chosen or legacy token can be tested offline from a dump;
  server-generated tokens are out of reach. Closed in the same release by
  the next entry (sealed `integrity`, audit copy removed, deleted
  accesses without token, pending deletion notices sealed; the
  `/reg/access` polling state turned out to be memory only).
- Storage interface `baseStorage` goes to version 2: an engine written for
  version 1 keeps tokens in clear and is refused at boot.
- Tests: `[TKPA]` (unit; `[TKPA4]` envelope version, `[TKPA5]` optional
  secret), `[TKBT]` (start logic), `[TKAR]` with `[TKST]`, `[TKSS]`,
  `[TKMG]`, `[TKTL]`, `[TKSQ]` (`components/storage/test/unit/accessTokensAtRest.test.js`,
  both engines, raw rows asserted), `[TKAP2]` (cache).

**Change 2, PostgreSQL unindexed-user guard.** `refuse_unindexed_user()`
takes a shared per-account transaction advisory lock and probes
`users_index` without a row lock; a new trigger `lock_user_index_removal`
on `users_index` (`BEFORE DELETE OR UPDATE OF user_id`) takes it
exclusive, so an erasure still waits for the inserts in flight and no row
is stored after the index entry is gone. Fewer MultiXacts, no contention
on one account's index row. If the removal trigger cannot be installed,
inserts keep the row lock (complete in every state); outside READ
COMMITTED inserts keep the row lock. A tool that deletes from
`users_index` with triggers off (`session_replication_role = replica`,
`pg_restore --disable-triggers`) no longer waits: run it with every
process stopped. Code `storages/engines/postgresql/src/unindexedWritesGuard.ts`;
tests `[PGAL1]`..`[PGAL9]` (`storages/engines/postgresql/test/unindexed-user-guard.test.js`),
`[PGUG*]` unchanged.

**Walked 2026-11-27** (no tier change; `reviewed_at` unchanged; prose
named "the release after open-pryv.io 2.0.0-rc.91", marked "implemented,
not released", and names "open-pryv.io 2.0.0-rc.92" since the release;
prose only at the walk: the test codes and the config key
join `tests:` / `config_keys:` at the release, as the branches are not on
the open-pryv.io checkout the validator reads):

| Scope | Ref | What changed |
|---|---|---|
| iso-27001 | A.8.5 | new paragraph "Access tokens and session ids at rest": stored form, key root, first-start conversion, key-change refusal, `rekey`, `unprotect`, `status`, copies left in clear, `integrity` residual, tokens held elsewhere (the full operator record; other rows point here) |
| iso-27001 | A.8.24 | webhook secret sentence no longer says "like the access token"; new paragraph "Changes in the release after open-pryv.io 2.0.0-rc.91" (HKDF labels, envelope context, key id, key inventory, a lost key) |
| iso-27001 | A.5.17 | new paragraph: the key root in the key inventory, key change needs `rekey`, backups in clear |
| gdpr | Art.32 | new bullet "Access tokens at rest" (stored form, residual, not covered) |
| gdpr | Art.17 | "Work still running when the account is erased": the insert no longer holds the index entry by a row lock but a per-account lock the removal takes exclusive; same guarantee; tools deleting from the index with triggers off |
| hipaa-security | 164.312(a)(2)(iv) | detail: tokens and session ids encrypted at rest by default, backups in clear; technical: code paths and the tool |
| hipaa-security | 164.312(d) | new paragraph "A stored token no longer authenticates whoever reads the database" (dump, residual, backups) |
| soc2 | CC6.1 | new paragraph "Credentials at rest", pointer to `iso-27001.A.8.5` |

Also updated: `docs/pryv-primitives.md` (`access`: stored form of the
token; `encryption-at-rest-secrets`: the same envelope holds the token
copies), `context/webhooks-signal-only.md` (the webhook secret stored "like
the access token"), `context/encrypted-offhost-backups.md` and
`context/operator-backup-coverage.md` (the operator backup still carries
tokens in clear).

Rows walked without a change:
- `gdpr.Art.25` (its by-default catalogue lists data-minimising defaults
  and the encrypted PlatformDB secrets; the token storage is recorded on
  Art.32), `iso-27001.A.8.11` (keyed hashes of store keys are masking; a
  token hash is credential protection, recorded on A.8.5).
- `hipaa-security.164.308(a)(1)(i)` (no row exists for
  164.308(a)(1)(ii)(B); the residual is on the rows that state the
  protection), `hipaa-security.164.308(a)(5)(ii)(D)` (password management;
  no token storage claim).
- Backup rows (`hipaa-security.164.308(a)(7)(ii)(A)`, `iso-27001.A.8.13`,
  the `backup-restore` primitive): unchanged, `bin/backup.js` output is
  unchanged (tokens in clear as before); the context notes above say so.
- Guard rows: `iso-27001.A.8.10` ("sees any insert that was in flight")
  and `context/operator-backup-coverage.md` (the PostgreSQL bullet) name
  no lock mechanism; unchanged. The walk record of 2026-11-21 in B.11
  keeps its wording (what was cited at the time).
- Section C: no "Known gap" clause named tokens in clear; the `integrity`
  residual is not added as one (accepted for this release, no fix
  scheduled; it is stated on the rows).

Section B:
- **B.11** (new SECRET config key `auth.accessTokensKey`; storage behaviour
  of tokens; backup behaviour stated; the guard's lock): the rows above.
- **B.3** (storage engines: `baseStorage` interface version 2, an engine
  for version 1 refused at boot): no matrix row names engine interface
  versions; none changed.
- B.1 (no new API method; `bin/access-tokens.js` is an operator tool), B.2,
  B.4 to B.10: none.

Released in open-pryv.io 2.0.0-rc.92 (2026-11-28): the eight rows, the
primitives and the three context notes name that release; merge SHA
`3aa9dd30`. `auth.accessTokensKey` joined the `config_keys:` of
`iso-27001.A.8.5`, `A.8.24`, `A.5.17` and
`hipaa-security.164.312(a)(2)(iv)`. Test codes added to `tests:` (full
codes as in the test files): `TKPA1`..`TKPA6`, `TKBT1`..`TKBT4`, `TKAR`
(no numbered children), `TKST1`..`TKST9`, `TKSS1`..`TKSS5`,
`TKMG1`..`TKMG8`, `TKTL1`..`TKTL7`, `TKSQ1`..`TKSQ3`, `TKAP2` on
`iso-27001.A.8.5`, `A.8.24`, `hipaa-security.164.312(a)(2)(iv)`,
`164.312(d)`; `PGAL1`..`PGAL9` on `gdpr.Art.17` (also cited in its
prose). If the release is rolled back to a version before it
(`bin/access-tokens.js unprotect`), put "stored in clear" back in these
places.

### Token copies next to the tokens at rest; event writes follow event reads (open-pryv.io 2.0.0-rc.92; rows walked 2026-11-27)

**Merged 2026-11-27** to open-pryv.io master (`9ba4429a`); **released
2026-11-28** in open-pryv.io 2.0.0-rc.92 (tag on `0a69a4ef`).

**Where the work lives**: open-pryv.io master `9ba4429a` (merged
2026-11-27, after the 2.0.0-rc.91 tag, with the entry above); shipped in
2.0.0-rc.92. No `planned:` chip was queued and no proposal exists for
these changes.

**Change 1, the token copies left by the entry above.**
- The stored `integrity` of an access is sealed at rest: `sealed:<kid>.`
  plus a version 2 envelope (AES-256-GCM, key by HKDF-SHA256 label
  `access-integrity-enc-v1` from the same key root as the tokens, context
  binding the account id), opened when the access is read; the API, backups
  and `bin/integrity-check.js` see the same `ACCESS:0:...` value. A dump no
  longer holds a value to test a guessed token against; a database-only
  writer can no longer compute a matching value for an altered access. An
  access query by an integrity value is refused. PostgreSQL migration
  `20261127_120400` (indexes, then the pass).
- The audit record of `accesses.create` carries `content.record.key` only;
  the copy of the integrity hash is no longer written and is removed from
  stored records, in whichever engine holds the audit (PostgreSQL migration
  `20261127_120500` plus a cheap statement at every start; SQLite one walk
  with a marker file and VACUUM). Syslog lines already sent and earlier
  exports keep it.
- Deleted accesses and the history rows of a deleted access keep no token
  (dropped at deletion, at the first start for earlier deletions, and at a
  restore); the deletion record's integrity is computed without the token
  and verifies as returned (`[AIWN]` changed accordingly).
  `bin/hfs-author-scrub.js` must run before the first start on a core from
  before 2.0.0-rc.40 that never ran it.
- The endpoint of a pending revoke notice to a peer platform is sealed while
  pending (label `outbound-credential-enc-v1`, context binding the notice
  id); one that does not open is given up unsent
  (`cmc-notice-credential-unreadable`).
- The `/reg/access` polling state is held in the memory of each core's
  master process, never at rest: the clause naming it as a stored token copy
  was wrong and is removed from the rows.
- Still in clear in the stores: CMC credential URLs in `clientData`, the
  retry queue of an account's CMC deliveries (up to about 30 h), a token
  handed over through a one-time shared secret until consumed, and backups
  written by `bin/backup.js`.
- `bin/access-tokens.js` `status` / `rekey` / `unprotect` cover integrity
  values and notices; `rekey` goes on past an unreadable integrity value,
  names it and exits 2.
- Tests: `[TKPA6]`, `[TKBT4]`, `[TKIN]`, `[TKIM1]`, `[TKIR1]`, `[TKUP1]`,
  `[TKDL]`, `[TKDN]`, `[TKIA]` (both engines where the engine applies),
  `[AIWN]` (changed).

**Change 2, event writes follow event reads.** `events.update`,
`events.delete` and `events.deleteAttachment` refuse an event that
`events.getOne` hides from an app or shared access (one of its streams at
`none` or `create-only`, own grant or inherited; or outside the forced
streams of an access migrated from v1, judged per store), with the same
`403 forbidden`; up to 2.0.0-rc.91 `contribute` on any one of its streams
was enough. A deleted event's id answers `404 unknown-resource`. Events of
the CMC and delegation plugin-internal subtrees answer `404
unknown-resource` to these writes for every access, personal included, as
`events.getOne`; `events.deleteAttachment` applies the refusals of
`events.delete`. Kept by design: HF series appends by a `create-only` or
`contribute` producer, and `streams.delete` within its `manage` scope.
Code `components/business/src/accesses/canReadEvent.ts`
(`isEventHiddenByGrants`), `components/api-server/src/methods/events.ts`;
tests `[WRHD]`, `[WRFD]`, `[SRCU]` (`[SRC7]`, `[SRC8]`), `[SRDX]` (`[SRD7]`),
`[DLIW]`, `[CRFS]`. From 2.0.0-rc.110 the hidden regions
are one table (`components/business/src/streams/hiddenRegions.ts`); their
events answer `404 unknown-resource` to `events.getOne` and to the writes by
id whatever `delegation.active` `[HDN9]`: see the block "Plugin-internal
streams: one rule on every read and write path" below.

**Change 3, follow-ups of the entry above**: start checks read indexes
only (PostgreSQL migration `20261127_120300`, `ANALYZE` after a
conversion), a conversion pass safe with two masters, unreadable token rows
reported per access by `bin/integrity-check.js`, `bin/access-tokens.js
--config`. No row states start-check cost or the conversion's
concurrency; not row-relevant.

**Walked 2026-11-27** (no tier change; `reviewed_at` unchanged; prose
named "the release after open-pryv.io 2.0.0-rc.91, merged to master
`9ba4429a`, not released", and names "open-pryv.io 2.0.0-rc.92" since the
release; prose only at the walk, test codes join
`tests:` at the release):

| Scope | Ref | What changed |
|---|---|---|
| iso-27001 | A.8.5 | the `integrity` residual paragraph becomes "The remaining token copies": sealed integrity, audit copy removed, deleted accesses without token (with the `hfs-author-scrub` step), sealed notices, `/reg/access` memory only, what stays in clear, VACUUM; `status` / `rekey` / `unprotect` cover the new values |
| iso-27001 | A.8.24 | the "Changes in the release after" paragraph: two more HKDF labels, envelope contexts, a lost key also loses the sealed integrity values and pending notices |
| iso-27001 | A.8.3 | new paragraph "Writes on an event the access cannot read" (the full record; other rows point here) |
| iso-27001 | A.5.15 | new paragraph "Writes follow reads on events in several streams", pointer to A.8.3 |
| gdpr | Art.32 | "Access tokens at rest" bullet: residual closed, `/reg/access` corrected, what stays in clear; access-control bullet: event writes follow reads |
| hipaa-security | 164.312(a)(1) | new paragraph "Writes on an event the access cannot read" |
| hipaa-security | 164.312(a)(2)(iv) | detail: integrity and notice endpoints encrypted the same way; technical: seal helper and migrations |
| hipaa-security | 164.312(c)(1) | access paragraph: deletion records verify as returned, stored value sealed (an altered access cannot get a matching value from the database alone), audit record key only, integrity-off case |
| hipaa-security | 164.312(d) | the residual sentence reads closed by the companion change; short chosen tokens still to replace (online guessing) |
| soc2 | CC6.1 | "Credentials at rest": residual closed, what stays in clear |
| soc2 | CC6.3 | new paragraph "Least privilege on events in several streams" (correction: the overview's "cannot touch out-of-scope data" did not hold for such writes) |

Also updated: `docs/pryv-primitives.md` (`access`: integrity sealed, audit
key only, deleted accesses without token; `encryption-at-rest-secrets`: the
envelope also holds integrity values and notice endpoints; `permissions`:
new "Events in several streams" bullet), `context/operator-backup-coverage.md`
(deletion and history rows of deleted accesses carry no token),
`context/cmc-consent-primitives.md` (internal events answer 404 to writes),
`context/delegation-model.md` (internal events answer 404 to writes, root
keeps `delegation-managed-resource`).

Rows walked without a change:
- `iso-27001.A.5.17` (key inventory: the key root is the same; the lost-key
  consequence is on A.8.24), `iso-27001.A.8.11` (masking, not credential
  protection).
- Audit-content rows (`iso-27001.A.8.15` and `A.8.11`, "access ref +
  integrity hash", `gdpr.Art.33` breach-scope "integrity hashes",
  `context/event-history.md`, `context/privacy-by-design-and-default.md`):
  they describe event writes, unchanged; an access creation's record now
  holds less (the key only), which no row claims otherwise.
- Backup rows (`hipaa-security.164.308(a)(7)(ii)(A)`, `iso-27001.A.8.13`,
  the `backup-restore` primitive) and `context/encrypted-offhost-backups.md`:
  `bin/backup.js` still writes live tokens in clear and the integrity value
  in its public form; unchanged.
- `context/webhooks-signal-only.md`: the webhook secret comparison holds.
- `context/core-affinity-architecture.md`,
  `context/cross-border-platformdb-implications.md`: already say the
  `/reg/access` state is core-local memory (`cluster_kv`); unchanged.
- Event-write rows of the rectification and erasure family (`gdpr.Art.16`,
  `Art.17`, `swiss-nlpd`, `ccpa`, `pipeda`, `iso-27701`, `hipaa-privacy`
  amendment rows, `soc2.PI1.*`): they describe what the owner or a granted
  access does with `events.update` / `events.delete`; a writer that could
  not read the event is refused, nothing they claim changes.
- `iso-27001.A.5.18`, `soc2.CC6.2`, `iso-27001.A.5.16`: lifecycle of access
  rights and identities unchanged.
- Section C: no "Known gap" clause named the integrity residual or the
  any-one-stream write rule.

Section B:
- **B.11** (storage and backup behaviour of credentials: sealed integrity,
  deleted tokens, sealed notices; audit storage content): the rows above.
- **B.1**: no new API method; `events.update`, `events.delete`,
  `events.deleteAttachment` change their refusals (existing error ids
  `forbidden`, `unknown-resource`, `cmc-protected-event-write`,
  `emails-reserved-stream`, `shared-secret-immutable`), cited where the rows
  need them.
- B.2 to B.10: none (`baseStorage` interface unchanged by these changes).

Released in open-pryv.io 2.0.0-rc.92 (2026-11-28): the eleven rows, the
three primitives and the four context notes (together with the entry
above) name that release; merge SHA `9ba4429a`. Test codes added to
`tests:` (full codes as in the test files): `TKPA6`, `TKBT4`,
`TKIN0`..`TKIN9`, `TKIM1`, `TKIR1`, `TKUP1`, `TKDL1`..`TKDL5`,
`TKDN1`..`TKDN5`, `TKIA1`..`TKIA4` on `iso-27001.A.8.5`,
`hipaa-security.164.312(a)(2)(iv)`, `164.312(d)`; `AIWN` stays where it
was, in the `tests:` of `hipaa-security.164.312(c)(2)` (the row whose
detail holds the access paragraph the table above lists under (c)(1));
`WRHD`, `WRR1`, `WRP1`, `WRD1`,
`WRFD`, `WRF1`..`WRF5`, `SRC7`, `SRC8`, `SRD7`, `DLI1`, `DLI2`, `CRFS`,
`CRF1`..`CRF4` on `iso-27001.A.8.3`, `A.5.15`,
`hipaa-security.164.312(a)(1)`, `soc2.CC6.3`, `gdpr.Art.32`. The `WRN1`..`WRN9`
and `WRC1`..`WRC9` cases are generated in a loop (their codes are not
written in brackets in the test file, so the validator cannot resolve
them): their suite code `WRHD` stands for them. If the release
is rolled back (`bin/access-tokens.js unprotect` writes the integrity
values and notice endpoints back in clear; dropped tokens stay dropped),
restore the residual wording of the entry above.

### Delegation `origin` in the listings; resend cooldown in `account.get` (open-pryv.io 2.0.0-rc.93; rows walked 2026-11-28)

**Merged 2026-11-28** to open-pryv.io master (`26d17c9b`); **released
2026-11-30** in open-pryv.io 2.0.0-rc.93 (tag on `4dff9cb0`).

**Where the work lives**: open-pryv.io master `26d17c9b` (merged
2026-11-28, after the 2.0.0-rc.92 tag); shipped in 2.0.0-rc.93. Public issue: https://github.com/pryv/open-pryv.io/issues/174
(the `origin` half). No `planned:` chip was queued and no proposal exists
for these changes.

**Change 1, delegation `origin`.** Each item of
`delegations.listControlled` (`GET /{username}/delegations/controlled`,
the accounts a delegate manages) and of `delegations.listDelegates` (`GET
/{username}/delegations/delegates`, an account's delegates) carries a
read-only `origin: 'created' | 'attached'`: `created` when the delegate
created the account, `attached` when the account invited an existing
delegate, whatever the status. The core sets it when the relationship is
made, on both the anchor (controlled account) and the mirror (delegate);
an `origin` sent by a client is ignored and every client write of a
delegation record is refused. Relationships made before the release carry
no stored value and are listed with the value of the rule `requestedAt ===
activatedAt` (`created`), else `attached`, computed at read time (no
storage migration: the records are events covered by their integrity
hash); an invite made before the release gets `attached` stored when it
is accepted. Code `components/delegation/src/{model,constants,createAccount,attach}.ts`
(`originOf()`). Tests `[DLOR1]`..`[DLOR4]` (plugin units), `[DLOI1]`..`[DLOI4]`
(API, both engines).

**Change 2, `verificationCooldownUntil`.** Each entry of `account.emails[]`
in the result of `account.get` and `account.update` carries
`verificationCooldownUntil: number | null`: the time until which a new
verification mail for that address is refused (`emails.resend` answers
`invalid-operation` with `data.retryAfterSeconds` before it), `null` when
no cooldown runs (never sent, last send failed, cooldown over or off,
address proved). Computed at read time from the last send and the existing
`account.emailVerification.resendCooldownMs`; the cooldown itself is
unchanged, the field only shows it. The per-account daily budget of
distinct addresses (`account-address-limit`) is not reflected. Code
`components/business/src/emails/container.ts`,
`components/api-server/src/schema/accountMethods.ts`. Tests `[EMCD1]`,
`[EMCD2]`.

**Walked 2026-11-28** (no tier change; `reviewed_at` unchanged; prose
named "the release after open-pryv.io 2.0.0-rc.92, merged to master
`26d17c9b`, not released", and names "open-pryv.io 2.0.0-rc.93" since
the release; prose only at the walk, test codes joined `tests:` at the
release):

| Scope | Ref | What changed |
|---|---|---|
| gdpr | Art.8 | detail, parental-holder paragraph: the child sees in `delegations.listDelegates` how each guardian came to manage the account (`origin`, core-set, not client-writable; derived from timestamps for older relationships) |

Also updated: `context/delegation-model.md` (new bullet "How a
relationship was made, shown in the listings" in the handshake section,
with the read-time rule for older relationships and its limit: a derived
value, not a record made at the time), `docs/pryv-primitives.md`
(`delegation`, Handshake bullet: both listings name the origin).

Rows walked without a change:
- `hipaa-privacy.164.502(g)` (personal representatives): it claims the
  representative's authority, its audit attribution and its revocation by
  the individual; how the relationship was made is not part of what it
  states. Same for `gdpr.Art.7` (withdrawability of a delegate's
  consents) and `gdpr.Art.32` ("Delegate-account control" bullet).
- Access-control and identity rows citing delegation
  (`hipaa-security.164.312(a)(1)`, `164.312(d)`, `164.312(b)`,
  `soc2.CC6.1`, `CC6.2`, `CC6.3`, `iso-27001.A.5.15`, `A.5.16`): the token
  class, detach gate, lineage and audit attribution are unchanged; the new
  field grants and refuses nothing.
- `gdpr.Art.15` (right of access): its detail lists the subject-side
  reads of data, accesses and audit; it does not list the delegation
  listings; the listing already named each delegate and its status,
  `origin` adds how the relationship was made, which Art.8 now states.
- `gdpr.Art.13` / `Art.14`, `gdpr.Art.30` (recipients derived from audit),
  `soc2.P6.2`: they describe disclosure records and app recipients, not
  delegate relationships; unchanged.
- Email rows: `iso-27001.A.8.21` limits paragraph
  (`registrationCodesPerIpPerHour`, `addressesPerAccountPerDay`,
  `[MLBG1]`..`[MLBG3]`) and `context/rate-limiting-and-dos-protection.md`
  ("Mail a caller can trigger"): they state the budgets, which are
  unchanged; none cites the per-address resend cooldown, which the new
  field only displays. `gdpr.Art.7`, `gdpr.Art.20` and `soc2.P6.1`, which
  cite the `verification/email` event: unchanged (that event and
  `verificationMethod` are not touched). The
  identity-assurance claim left to the matrix owner under
  `EMAIL-VERIFICATION` above is still not written; `[EMCD1]`, `[EMCD2]`
  join the test codes available to it.
- Section C: no "Known gap" clause names either field.

Section B:
- **B.1**: no new API method; two result fields added to existing methods
  (`delegations.listControlled`, `delegations.listDelegates`,
  `account.get`, `account.update`). No row cites these methods' result
  shapes in `tests:` or `detail`, except the Art.8 addition above.
- **B.4**: the `delegation` primitive entry gains the listing field
  (above); no new primitive.
- **B.7** (architectural): none; the delegation records stay plugin-owned
  events, no storage migration.
- **B.8** (token classes): none; who may call the listings is unchanged.
- **B.11** (config keys, platform DB, backup behaviour): no new key
  (`account.emailVerification.resendCooldownMs` exists and is cited by no
  row); no platform DB change.
- B.2, B.3, B.5, B.6, B.9, B.10: none.

Released in open-pryv.io 2.0.0-rc.93 (2026-11-30): `gdpr.Art.8`, the
`delegation` primitive and `context/delegation-model.md` name that
release; merge SHA `26d17c9b`. Test codes added to the `tests:` of
`gdpr.Art.8` (full codes as in the test files): `DLOR1`..`DLOR4`,
`DLOI1`..`DLOI4`. `EMCD1`, `EMCD2` (`[EMCD1]`, `[EMCD2]`) join no row (no
row cites the cooldown); they stay listed here for the identity-assurance
claim if it is taken up. If the release is rolled back, remove the Art.8
sentence, the context bullet and the primitive sentence.

### Cluster credentials: rqlite HTTP API credentials and signed core-to-core calls (open-pryv.io 2.0.0-rc.93, opt-in; rows walked 2026-11-28)

**Merged 2026-11-28** to open-pryv.io master (`97f07aea`, test code
follow-up `e26ba2c7`); **released 2026-11-30** in open-pryv.io
2.0.0-rc.93 (tag on `4dff9cb0`). The release makes the settings
available; it switches nothing on for an existing platform.

**Where the work lives**: open-pryv.io master `97f07aea` (merge of the
cluster-credentials branch, 2026-11-28, after the 2.0.0-rc.92 tag);
shipped in 2.0.0-rc.93. Opt-in on existing platforms (nothing
changes until an operator sets the keys); `bin/init.js` turns both on for
new installs. No `planned:` chip was queued and no proposal exists for
this change: Section A discharges nothing.

**Change 1, credentials on the rqlite HTTP API.**
`storages.engines.rqlite.auth.{password,username,enforce}`: with the
password set, the core sends HTTP basic credentials on every platform
database call (`/db/execute`, `/db/query`, `/readyz` and `/status` probes,
the CLI tools) and starts the embedded rqlited with `-auth` (a file
`<dataDir>.auth.json`, `0600`, beside the data directory) and `-join-as`:
a request without them gets `401`, `/readyz` stays open, a node without
them cannot join. The password is the same on every core (a follower
forwards a request, with its credentials, to the leader).
`enforce: false` sends without requiring (the first rollout step); with
`storages.engines.rqlite.external: true` the core only sends them. A plain
`http:` `storages.engines.rqlite.url` to a host that is not loopback is
warned at boot and by `bin/check-config.js`. Code
`storages/engines/rqlite/src/auth.ts`, `rqliteProcess.ts`, `DBrqlite`.
Tests `[RQAU1]`..`[RQAU9F]` (real one- and two-node runs `[RQAU4]`..`[RQAU7]`,
the PlatformDB conformance suite on an rqlited that requires credentials
`[RQAU8]`), `[RQAUA]`, `[RQAUB1]`..`[RQAUB5]`, `[RQAUC1]`..`[RQAUC6]`,
`[RQAUD1]`.

**Change 2, signed core-to-core calls.** `cluster.peerKey` +
`cluster.peerAuth: adminKey | signed | signed-only` (default `adminKey`):
with `signed`, `POST /system/delegation/invite`,
`POST /system/delegation/create-account` and `POST /system/ext-id/holds`
carry `Authorization: CorePeer v1;...`, an HMAC-SHA256 over destination
host, method, path, time and body hash (60 s window, no nonce: a captured
call is replayable for 60 s against the same core; a signed call with a
query string is refused; the destination is checked against the core's own
URLs, never the `Host` header) instead of the admin key. `signed-only`
refuses the admin key on those three routes and on the forwarded
registration, which is signed with the peer key over sender, client
address, body and time (not bound to the destination or the route). A
refused signed call is never retried with the admin key. `cluster.peerKey`
must differ from `auth.adminAccessKey`, `auth.filesReadTokenSecret` and the
rqlite password (boot refusal). A multi-core boot on `adminKey` logs a
warning. The admin audit names the subject `core-peer` with the calling
core. Code `components/business/src/auth/peerSignature.ts`,
`components/middleware/src/adminAuth.ts`. Tests `[PRSG1]`..`[PRSG9]`,
`[PRSGA]`..`[PRSGC]`, `[PRAU1]`..`[PRAU8]`, `[SYPM8]`, `[PR2C1]`..`[PR2C8]`
(one process plays both cores), `[CV-PK1]`..`[CV-PK6]`, `[CKPA1]`.

**Change 3, distribution and visibility.** Bootstrap bundle version 4
carries both secrets to a core added later (version 3 still read)
`[BV41]`..`[BV43]`; the `[platform-config-snapshot]` boot line shows a
keyed fingerprint of each secret when set (hash unchanged otherwise);
`GET /system/admin/config/effective` lists the keys, secrets redacted;
`bin/init.js` generates both secrets and writes `cluster.peerAuth:
signed-only` `[INWZC]`. Rollout (three rolling passes on a multi-core
platform), rollback and rotation: open-pryv.io `CHANGELOG-v2.md` and
`INSTALL.md`, "Turning on the cluster credentials (existing platforms)".

**Walked 2026-11-28** (no tier change; `reviewed_at` unchanged; prose
named "the release after open-pryv.io 2.0.0-rc.92, merged to master
`97f07aea`, not released; opt-in on existing platforms", and names
"open-pryv.io 2.0.0-rc.93; opt-in on existing platforms" since the
release; prose only at the walk, config keys joined `config_keys:` and
test codes joined `tests:` at the release):

| Scope | Ref | What changed |
|---|---|---|
| hipaa-security | 164.312(d) | new paragraph "Cores and the platform database authenticate each other": both settings, the 60 s replay window, `signed-only`, the bootstrap bundle, rollout pointer |
| hipaa-security | 164.312(e)(1) | overview: pointer to 164.312(d); detail: new paragraph "Credentials on the internal calls" (basic credentials protected by the channel only, the cleartext warning, signature is not encryption) |
| iso-27001 | A.8.20 | new paragraph "Credentials on the internal services" (the full description for this scope) |
| iso-27001 | A.8.22 | correction: rqlite's HTTP port is unauthenticated up to 2.0.0-rc.92, requires credentials once the password is set; keep it closed even then; `curl -u` for the manual commands |
| iso-27001 | A.5.17 | new paragraph "Cluster credentials": two secrets for the key inventory, distinctness rule, `bin/init.js`, bundle v4, fingerprints, the credentials file on the data volume |
| gdpr | Art.32 | encryption-in-transit bullet: both settings; §1(b) bullet: the "unauthenticated" clause dated; record-bound sign-in bullet: the holds check may be signed |
| soc2 | CC6.6 | overview: both settings, pointer to `iso-27001.A.8.20` |

Also updated: `docs/pryv-primitives.md` (`multi-core-mTLS`: new "Cluster
credentials" bullet; `external-id-index`: the holds check may be signed),
`context/core-affinity-architecture.md` (core-to-core calls may be
signed).

Rows walked without a change:
- `hipaa-security.164.312(a)(2)(ii)` and `iso-27001.A.8.2` (the admin key
  as break-glass and root credential): the admin key keeps every power it
  had; the three core-to-core routes still accept it unless `signed-only`.
- `hipaa-security.164.312(e)(2)(i)` / `(e)(2)(ii)`, `soc2.CC6.7`,
  `diga.A1.2.1`, `hds.Activity.3.cryptography`: they claim TLS and Raft
  mTLS; neither changes (the credentials authenticate, they encrypt
  nothing).
- `iso-27001.A.8.5`: user and token authentication; the cluster
  credentials authenticate services, described on A.8.20 / A.5.17.
- `iso-27001.A.8.21` (network services: rate limits and the external
  surface): unchanged.
- `hipaa-security.164.312(b)`, `iso-27001.A.8.15` (the holds answer "not
  audited"): unchanged; the admin audit's `core-peer` subject names who
  called, it records nothing the rows deny.
- `gdpr.Art.32` "Pseudonymisation" bullet (keyed hashes derived from the
  admin key): the peer key is a separate key; unchanged.
- `context/code-security-review-2026.md`: it covers the report revisions
  for 2.0.0-rc.40 to rc.51; no `SECURITY-AUDIT.md` revision recording this
  change was published with 2.0.0-rc.93 (see "Released" below).
- Section C: no "Known gap" clause names the rqlite HTTP API or the admin
  key on core-to-core calls.

Section B:
- **B.11** (new security-relevant config keys): the rows above.
- **B.7** (architectural): bootstrap bundle version 4; the platform-config
  snapshot gains fingerprints; no storage migration.
- **B.1**: no new API method; three `/system` routes accept a `peer`
  subject; `system.extIdHolds`, the delegation system routes and the
  registration forward change only their authentication.
- **B.4**: no new primitive; `multi-core-mTLS` gains the bullet above.
- B.2, B.3, B.5, B.6, B.8, B.9, B.10: none.

Released in open-pryv.io 2.0.0-rc.93 (2026-11-30): the seven rows, the
two primitives and `context/core-affinity-architecture.md` name that
release, still worded "opt-in on existing platforms"; where the prose
dated a state "up to 2.0.0-rc.92" (`hipaa-security.164.312(d)`,
`iso-27001.A.8.20`, `A.8.22`, `gdpr.Art.32` §1(b)), it now also says
that a platform which has not set the keys stays in that state. Merge SHA
`97f07aea` (test code follow-up `e26ba2c7`). Config keys added to
`config_keys:`: `storages.engines.rqlite.auth.password`,
`storages.engines.rqlite.auth.enforce`, `cluster.peerKey`,
`cluster.peerAuth` on `hipaa-security.164.312(d)`, `164.312(e)(1)`,
`iso-27001.A.8.20`, `gdpr.Art.32`, `soc2.CC6.6`;
`storages.engines.rqlite.auth.password`, `cluster.peerKey`,
`cluster.peerAuth` on `iso-27001.A.5.17`;
`storages.engines.rqlite.auth.password` on `iso-27001.A.8.22`. Test codes
added to `tests:` (full codes as in the test files): `RQAU4`..`RQAU8` on
`hipaa-security.164.312(d)`, `iso-27001.A.8.20`, `A.8.22`, `gdpr.Art.32`,
`soc2.CC6.6`; `PRSG1`..`PRSG9`, `PRSGA`..`PRSGC`, `PRAU1`..`PRAU8`,
`PR2C1`..`PR2C8` on `hipaa-security.164.312(d)`, `iso-27001.A.8.20`,
`gdpr.Art.32`, `soc2.CC6.6`; `BV41`..`BV43`, `INWZC`, `CKPA1` and the
configuration snapshot test `PCSN1` (the fingerprints, renamed from a
code shared with the profile compare-and-set test `PCS1`, which stays
cited on `hipaa-security.164.312(d)`) on `iso-27001.A.5.17`.

Still open:
- No public `SECURITY-AUDIT.md` revision recording these items was
  published with 2.0.0-rc.93 (the report at the tag ends at the revision
  for 2.0.0-rc.92 and still lists rqlite HTTP API authentication and a
  core-to-core credential distinct from the admin key as planned work).
  When a revision that records them is published, add it
  to `context/code-security-review-2026.md`.
- The rows describe what the release makes available. Whether a given
  deployment has turned the settings on is the operator's configuration;
  no row states that any deployment runs with them.

If the release is rolled back, remove the paragraphs above and restore
the A.8.22 and Art.32 §1(b) sentence "it is unauthenticated".

### Peer credentials, webhook secrets, the CMC retry queue and delegation records sealed at rest; peer endpoints bound to their access; expired shared secrets scrubbed, shared secrets not readable through events reads (open-pryv.io 2.0.0-rc.94; rows walked 2026-11-30, twice)

**Merged 2026-11-30** to open-pryv.io master (`51fb4d90`, `733d3e73`,
`13a7f00b`); **released 2026-12-01** in open-pryv.io 2.0.0-rc.94 (tag on
`9784747f`, which contains the three merges).

**Where the work lives**: open-pryv.io master, three merges after the
2.0.0-rc.93 tag: `51fb4d90` (peer endpoints of consent relationships in
a sealed server-only access property, webhook signing secrets sealed),
`733d3e73` (CMC retry queue sealed, expired shared secrets scrubbed,
shared secrets withheld from events reads) and `13a7f00b` (delegation
records' credentials sealed, sealed peer endpoints bound to their
access, partial index for the start probe; see Change 6); all shipped
together in 2.0.0-rc.94. `13a7f00b` landed on master under that SHA, so
its citations stand. No `planned:` chip was queued and no
proposal exists for these changes: Section A discharges nothing. With
`13a7f00b` the delegation-record endpoints and the account-level binding
of the peer endpoints, named as open by the first walk, are closed.

**Change 1, peer endpoints of consent (CMC) relationships.** The
token-bearing URLs the core calls the other account with
(`clientData.cmc.counterparty.apiEndpoint`,
`clientData.cmc.backChannelApiEndpoint`) leave `clientData.cmc` for a
server-only access property `peerEndpoints`, sealed as one value
(context `access-peer-endpoints:<userId>`, label
`outbound-credential-enc-v1`, same key root as the access tokens, no new
key), never returned by any API result, not covered by the access
integrity, refused as a query condition, dropped on deletion and from the
history of a deleted access. `clientData.cmc` names the endpoints without
their user part, for every caller (BREAKING on paper; no published reader
known; the requester's app keeps the data-grant endpoint from the accept
in its `:_cmc:inbox`). The integrity of every relationship access and of
its history rows is recomputed once, in place, `modified` unchanged.
App-written `clientData` is stored and returned as given. Conversion: the
PostgreSQL migration `20261128_120000` (column `accesses.peer_endpoints`)
or the SQLite start-up walk (marker `v3`), again at any start that finds
tokens in clear. Code `storages/interfaces/_shared/peerEndpoints.ts`,
`components/cmc/src/peerEndpoints.ts`, both engines' `AccessesPG` /
`AccessesSQLite` and `tokensAtRest.ts`.

**Change 2, webhook signing secrets** stored sealed (context
`webhook-secret:<userId>`, PostgreSQL migration `20261128_120100`, SQLite
at the walk and at a user database's first use). Clients see no change. A
secret that does not open makes the webhook read `inactive`, unsigned,
with no call made and one error line logged; `webhooks.update` to
`active` is refused (`invalid-operation`) and `webhooks.test` answers as
a failed call until `webhooks.rotateSecret`.

**Change 3, operator tool.** `node bin/access-tokens.js status` reports
`accessPeerEndpoints` and `webhookSecrets`; `rekey` re-seals both and
lists what does not open (exit 2); `unprotect --yes` writes the peer
endpoints back into `clientData.cmc` (integrity re-hashed) and the
webhook secrets back in clear, required before a rollback. A backup taken
by the release does not restore on an earlier one.

**Change 4, CMC retry queue.** The credential strings of a pending record
(a counterparty endpoint with its token, the account's own back-channel
endpoint, an invite's capability URL) are sealed under the token key
(context `cmc-retry:<userId>:<eventId>`); a record that ends keeps no
credential URL (a trigger failed for good, kept 30 days, no longer keeps
the capability URL). Records of an earlier release are sealed at their
next write, ended ones holding a clear credential are scrubbed at the
first loop pass; with the retry loop off nothing rewrites them. A pending
record whose credential does not open is retired `failed-permanent`
(`cmc-retry-credential-unreadable`), the counterparty never told;
`rekey` / `unprotect` do not rewrite these records. Code
`storages/interfaces/_shared/credentialStrings.ts`,
`components/cmc/src/retryQueue.ts`.

**Change 5, shared secrets.** After each pass of the account
auto-deletion sweep (every `account.autoDeletion.sweepIntervalMs`, 6 h
by default, whatever `account.autoDeletion.enabled` says) every pending
item past its expiry moves to `discarded` (info `expired`), secret and
signature value dropped (at most 1000 items a pass); a status read
reports `expired: true`. `events.get`, `events.getOne` (history
included), the `events.delete` result and scoped notifications return an
item without `content.secret`, the signature `value` and
`content.keyHash`, without `integrity`, for every reader, personal tokens
included (before, the personal token and the creating access could read
a pending secret without consuming it). An `events.get` whose streams can
reach shared-secret items may carry `content` conditions on readable
metadata only, else `invalid-operation` (`shared-secret-content-query`);
same rule for socket.io and webhook scopes. Code
`components/shared-secrets/src/{expiry,guards}.ts`,
`components/api-server/src/methods/helpers/sharedSecretsExpiry.ts`.

**Change 6 (`13a7f00b`), delegation records, per-access binding, start
probe.** (a) The account-delegation records keep their credentials
(`notifyApiEndpoint` on the controlled account's anchor,
`controlApiEndpoint` and, during an invite, `capabilityUrl` on the
delegate's mirror) sealed in the event content under the same key and
label, context `delegation-record:<userId>:<eventId>:<field>` (bound to
the account, the record and the field). No API change (no result ever
returned them). A record of an earlier release is sealed at its first
read (`modified` untouched, no history version); `node
bin/access-tokens.js seal-records` (may run with the core started) seals
the others; `status` reports `delegationRecords` (`historyClear` for
history versions in clear), `rekey` re-seals them, `unprotect --yes`
writes them back in clear (a record it cannot process is listed, exit
code 2, the rest of the rollback still runs). A value that does not open
reads absent: that delegation is made again; nothing fails at start.
Backups hold the records sealed, as stored: they open restored on the
same core or one with the same key under the same account id; a restore
that remaps the account id leaves them unreadable; under another key
`rekey --previous-key-file` with the source core's key. Code
`components/delegation/src/{recordSeal,recordWalk,store}.ts`. (b) The
sealed `peerEndpoints` value is bound to the account and the access row
(context `access-peer-endpoints-v2:<userId>:<accessId>`, a history row
to its own id): a value copied onto another access does not open there,
whatever endpoint it names. Values of the first form (written only by
unreleased builds of master between `51fb4d90` and `13a7f00b`) are
rebound once: PostgreSQL migration `20261130_120000` (compare-and-set
on the stored value), SQLite walk marker `v4`; `status` adds
`accessPeerEndpoints.notOpening`. An image built from master between the
two merges is not a rollback target. (c) The PostgreSQL start probe for
peer endpoints left in clear reads a partial index
(`idx_access_peer_clear`, migration `20261130_120100`), empty in steady
state, instead of the whole table. Code
`storages/interfaces/_shared/peerEndpoints.ts`, `AccessesPG` /
`AccessesSQLite`, `tokensAtRest.ts`.

**Residuals, named on the rows** (after `13a7f00b`): the payload of a
shared secret (including the sign-in hand-off) until it is retrieved or
expires; the accept mirrored to the requester's `:_cmc:inbox` (by
contract); an invite's own capability URL on its request event (the
account's own capability); on a core with `versioning.forceKeepHistory`,
the history versions of delegation records written before the upgrade
(`historyClear`, not rewritten), and the deletion records of delegation
records deleted before the upgrade kept whole by
`versioning.deletionMode: keep-everything` (the tokens behind them were
revoked at the detach); the access integrity does not cover the sealed
peer endpoints, so a database writer can put back an older value of the
same access (same relationship, same peer); `bin/backup.js` backups
carry peer endpoints, webhook secrets and pending shared-secret payloads
in clear (delegation records travel sealed); dumps taken before the
upgrade and free database pages until vacuum. Closed by `13a7f00b`, no
longer named: the endpoints kept on delegation records, and the
account-level binding of the sealed peer endpoints (a copy between two
relationships with the same peer endpoint went undetected).

**Walked 2026-11-30** (no tier change; `reviewed_at` unchanged; prose
named "the release after open-pryv.io 2.0.0-rc.93, on master `51fb4d90`
/ `733d3e73`, not released", and names "open-pryv.io 2.0.0-rc.94" since
the release; prose only at the walk, test codes joined `tests:` at the
release):

| Scope | Ref | What changed |
|---|---|---|
| iso-27001 | A.8.5 | new paragraph "Peer credentials, webhook secrets, the CMC retry queue and expired shared secrets": the full operator record (moves, seals, conversion, `status` / `rekey` / `unprotect`, rollback, what stays in clear, the binding limit); other rows point here |
| iso-27001 | A.8.24 | webhook sentence points to the seal; new paragraph "Changes in the release after open-pryv.io 2.0.0-rc.93" (no new key, envelope contexts, consequences of a lost key) |
| iso-27001 | A.5.17 | shared-secret hand-off: expiry scrub and events-read redaction; key root also seals peer endpoints, webhook secrets, retry queue |
| iso-27001 | A.8.12 | overview: two API side doors closed (pending secret through events reads, peer token in `clientData.cmc`) |
| gdpr | Art.32 | "Credential hand-off": expiry scrub, events-read redaction; "Access tokens at rest": what the release seals, what stays in clear; "Webhook calls": secret stored sealed |
| gdpr | Art.5 | §1(c): credentials no caller needs are no longer returned; §1(e): second narrow built-in purge (expired shared-secret payloads) |
| hipaa-security | 164.312(a)(2)(iv) | detail: peer endpoints, webhook secrets, retry queue encrypted, what stays in clear; technical: code paths and migrations |
| hipaa-security | 164.312(c)(2) | access paragraph: peer endpoints outside the checksum, checksum recomputed once, binding limit |
| hipaa-security | 164.312(d) | stored-token paragraph: other accounts' tokens kept by relationships and the retry queue sealed, never returned |
| hipaa-security | 164.312(e)(1) | webhook secret stored encrypted; credential hand-off: expiry scrub and events-read redaction |
| soc2 | CC6.1 | "Credential transmission": expiry scrub, events-read redaction; "Credentials at rest": what the release seals |
| soc2 | CC6.6 | webhook secret stored sealed |

Also updated: `docs/pryv-primitives.md` (`access`: server-only peer
endpoints; `clientData`: `clientData.cmc` without credential;
`shared-secrets`: expiry scrub, not readable through the events API;
`webhooks`: secret sealed; `encryption-at-rest-secrets`: the envelope
also holds peer endpoints, webhook secrets, retry-queue credentials),
`context/cmc-consent-primitives.md` (what the access carries),
`context/webhooks-signal-only.md` (secret sealed, still in clear in
backups), `context/operator-backup-coverage.md` (accesses, webhooks and
CMC rows), `context/account-backup-coverage.md` (CMC row),
`context/encrypted-offhost-backups.md` (backup contents),
`context/data-retention-operator-owned.md` (the scrub as a built-in
loop).

Rows walked without a change:
- Access-control rows (`iso-27001.A.8.3`, `A.5.15`,
  `hipaa-security.164.312(a)(1)`, `soc2.CC6.3`): the events-read
  redaction withholds the payload from every reader, owner included; no
  access gains or loses data it was granted, and the shared-secrets
  namespace isolation is unchanged. The credential side is recorded on
  A.5.17 and the hand-off rows.
- `gdpr.Art.25` (its by-default catalogue does not list credential
  storage; recorded on Art.32), `iso-27001.A.8.10` (information deletion:
  the scrub drops a payload, the item event stays; recorded on
  `gdpr.Art.5` §1(e) and the primitive).
- Backup rows (`hipaa-security.164.308(a)(7)(ii)(A)`, `iso-27001.A.8.13`,
  the `backup-restore` primitive): `bin/backup.js` still writes the
  credentials in clear; the context notes above say so.
- `context/core-affinity-architecture.md`, delegation rows and
  `context/delegation-model.md`: the delegation records' endpoints are
  unchanged (next step; done by the second walk below).
- Section C: no "Known gap" clause named these copies.

Section B:
- **B.11** (storage and backup behaviour of credentials; no new config
  key, `account.autoDeletion.sweepIntervalMs` now also paces the
  shared-secret scrub): the rows above.
- **B.1**: no new API method; `clientData.cmc` loses the tokens on every
  access method result (BREAKING on paper), `events.get` gains the
  refusal `shared-secret-content-query`, `webhooks.update` refuses
  activating a webhook whose secret does not open. Cited where the rows
  need them.
- **B.4**: no new primitive; five primitive entries updated (above).
- B.2, B.3, B.5 to B.10: none.

**Walked again 2026-11-30 for `13a7f00b`** (no tier change;
`reviewed_at` unchanged; the release is the same, so the prose kept
"the release after open-pryv.io 2.0.0-rc.93" and added `13a7f00b` to the
"on master" list, or named "on master `13a7f00b`" alone where only
Change 6 is described; since the release it names "open-pryv.io
2.0.0-rc.94"):

| Scope | Ref | What changed |
|---|---|---|
| iso-27001 | A.8.5 | the paragraph names delegation records; peer endpoints bound to their access row; new bullet on delegation records; "Operating it": rebind, partial index, walk `v4`, `seal-records`, `delegationRecords`, `notOpening`, rollback and backups of delegation records; "What stays in clear": residual (f) and the account-level binding limit removed, history versions and `keep-everything` deletion records of delegation records added, the remaining binding limit (older value of the same access) |
| iso-27001 | A.8.24 | "Changes in the release after 2.0.0-rc.93": four kinds of value, per-access context, delegation-record context, lost-key consequence, `rekey` coverage |
| iso-27001 | A.5.17 | key root also seals the delegation records' credentials; peer endpoints bound to their access |
| iso-27001 | A.5.15 | delegate-token paragraph: the records' credentials sealed |
| gdpr | Art.32 | "Access tokens at rest": delegation records sealed, per-access binding, residual (f) replaced by the history / deletion-record residual; "Delegate-account control": records' credentials sealed |
| hipaa-security | 164.312(a)(2)(iv) | detail: delegation records encrypted, `seal-records`, residuals; technical: delegation code paths, migrations `20261130_120000` / `20261130_120100`, walk `v4` |
| hipaa-security | 164.312(c)(2) | binding limit replaced: bound to the access row; what the checksum leaves |
| hipaa-security | 164.312(d) | tokens kept by delegation records sealed |
| hipaa-security | 164.312(a)(1) | delegate-token paragraph: the records' credentials encrypted |
| soc2 | CC6.1 | "Credentials at rest": per-access binding, delegation records; "Delegate-account access path": records' credentials sealed |

Also updated: `docs/pryv-primitives.md` (`access`: bound to the access
row; `encryption-at-rest-secrets`: per-access binding, delegation
records; `delegation`: new bullet "Credentials of the records sealed at
rest"), `context/delegation-model.md` (new section "Credentials the
records keep, sealed at rest"), `context/cmc-consent-primitives.md`
(bound to the access), `context/operator-backup-coverage.md` (events
row: delegation records sealed in the operator backup),
`context/encrypted-offhost-backups.md` (backup contents).

Walked without a change: `iso-27001.A.8.12`, `gdpr.Art.5`,
`hipaa-security.164.312(e)(1)`, `soc2.CC6.6` (nothing returned or
transmitted changes); `gdpr.Art.8`, `hipaa-privacy.164.502(g)` (the
delegation mechanism the rows rely on is unchanged); backup rows and
`context/account-backup-coverage.md` (the subject backup never reads the
plugin-internal records); `context/webhooks-signal-only.md`,
`context/data-retention-operator-owned.md`. Section B: **B.11** (storage
and backup behaviour of credentials; no new config key, one new operator
command `seal-records`): the rows above; B.1 none (no API change); B.4
none (two primitive entries extended, one bullet added).

Released in open-pryv.io 2.0.0-rc.94 (2026-12-01, tag on `9784747f`,
which contains `51fb4d90`, `733d3e73` and `13a7f00b`; all three are on
`origin/master` under those SHAs, so no citation changed): the fourteen
rows of both tables (the twelve of the first walk plus
`iso-27001.A.5.15` and `hipaa-security.164.312(a)(1)`; the delegation
paragraphs of `gdpr.Art.32` and `soc2.CC6.1` sit in rows already
counted), the six primitive entries (`access`, `clientData`,
`shared-secrets`, `webhooks`, `encryption-at-rest-secrets`,
`delegation`) and the seven context notes (the six of the first walk
plus `context/delegation-model.md`) name that release instead of "the
release after open-pryv.io 2.0.0-rc.93, on master ..., not released".
The `iso-27001.A.8.24` paragraph heading "Changes in the release after
open-pryv.io 2.0.0-rc.93" and the title of the A.8.5 paragraph now name
"open-pryv.io 2.0.0-rc.94"; the A.8.24 webhook sentence says the secret
is stored in clear up to 2.0.0-rc.93. Test codes added to `tests:` (full
codes as in the test files, each found in the tag's test files and
resolved by `npm run validate`): first walk, `PCCD1`..`PCCD5`,
`PCCD7`..`PCCD15` (no `PCCD6`), `PCHS1`, `PCWH1`..`PCWH9`,
`PCRQ1`..`PCRQ12`, `PCST1`..`PCST6` on `iso-27001.A.8.5`,
`iso-27001.A.8.24`, `hipaa-security.164.312(a)(2)(iv)`;
`PCCD1`..`PCCD5`, `PCCD7`..`PCCD15`, `PCHS1` also on
`hipaa-security.164.312(d)`; `SSRU1`..`SSRU3`, `SSRD1`..`SSRD6`,
`SSXP1`..`SSXP4`, `SSXS1`, `SSXS2` on `gdpr.Art.32`,
`iso-27001.A.5.17`, `hipaa-security.164.312(e)(1)`, `soc2.CC6.1`;
`SSRD1`..`SSRD6` also on `iso-27001.A.8.12` (its first `tests:` field);
`SSXP1`..`SSXP4`, `SSXS1`, `SSXS2` also on `gdpr.Art.5`. Second walk
(`13a7f00b`; test files
`components/delegation/test/recordSeal.test.js`,
`components/api-server/test/delegation-records-at-rest.test.js`,
`components/storage/test/unit/accessPeerEndpointsAtRest.test.js`,
`components/api-server/test/cmc-handshake.test.js`): `PCDR1`..`PCDR8`,
`PCDR10`..`PCDR14` (no `PCDR9`), `PCSB1`..`PCSB10`, `PCPB1`, `PCPB2` on
`iso-27001.A.8.5`, `iso-27001.A.8.24`,
`hipaa-security.164.312(a)(2)(iv)`; `PCDR1`..`PCDR8`,
`PCDR10`..`PCDR14` also on `hipaa-security.164.312(d)`;
`PCSB1`..`PCSB10` also on `hipaa-security.164.312(c)(2)`. No
`config_keys:` change (no new key). If the release is rolled back (`bin/access-tokens.js unprotect` writes the
peer endpoints, webhook secrets and delegation records' credentials
back in clear; the retry-queue records of the release are then
unreadable to the earlier one), remove the paragraphs and sentences
added by both walks and restore the earlier wording ("expiry is
enforced on access, not by a background sweeper"; "stored in clear with
the webhook"; CMC credential URLs in `clientData` and the retry queue in
clear). If only `13a7f00b` is withdrawn, restore the first walk's
wording (residual "the endpoints kept on delegation records (a later
step)", binding limit "the seal binds the account (and, in the retry
queue, the record), not the access") and remove the second walk's
sentences.

### Managed user storage: platform-controlled records in each account, retained after its erasure (SHIPPED in open-pryv.io 2.0.0-rc.97, merge `7c37dfc8`, tag on `57b61fe5`, released 2026-12-02; rows walked 2026-12-01, release step applied 2026-12-02)

**Where the work lives**: open-pryv.io master, merge commit `7c37dfc8`
(branch commits `994724f4` store, storage and authorization;
`929a2ad1` platform accesses, admin routes, backup and restore;
`29f18e87` retention after account deletion, retained routes, sweep;
then orphan adoption, the retained integrity check and the review
fixes), released in 2.0.0-rc.97 (tag on `57b61fe5`, 2026-12-02);
operator page `docs/managed-storage.md`. No `planned:` chip was queued
and no proposal mirror exists (none created: a proposal file needs the
operator's go). No tier shift; `reviewed_at` left unchanged (gdpr
Art.5 and Art.30 are reviewed rows: the added prose awaits the next
review pass).

What it is (off by default, `managedStorage.active`, YAML only, read
at boot, the same on every core):
- **Store `_managed`**, stream ids `:_managed:<id>`, root
  `:_managed:`: per-account streams and events the platform owner
  controls (usage records, budgets, service secrets), through the
  standard API, explicit-only (no query without `:_managed:` streams
  reaches it, `*` does not cover it), kept apart from the account's own
  data on the account's core: PostgreSQL tables `managed_streams`,
  `managed_events`, `managed_event_streams`, `managed_retained` (or a
  database of its own, `storages.managed.postgresql`), or one SQLite
  file per account under `storages.managed.sqlite.path` (default
  `var-pryv/managed-users`, refused inside the users directory);
  `storages.managed.engine` picks the engine. Each core its own managed
  location, never shared. Attachments and high-frequency series refused
  in this version. Tests `[MGEP20]`..`[MGEP22]`,
  `[MGES20]`..`[MGES24]` (engine; the conformance codes under
  `storages/interfaces/` are outside the validator's glob, prose
  only), `[MGM1]`..`[MGM11]` (data layer routing and refusals).
- **Platform accesses**: one root per account (`app` access
  `platform:root`, `manage` on `:_managed:`, no expiry), minted by
  `POST /system/admin/managed-storage/accounts/:username/root`
  (idempotent), deleted (with its children) by `DELETE` on the same
  route, status by `GET /system/admin/managed-storage/accounts/:username`;
  children are `shared` accesses the root creates, stamped with the
  server-owned marker `clientData.managedStorage`, names prefixed
  `platform:`, managed-store permissions only, no webhook, shared secret
  or alias. Hidden from the holder (`accesses.get`, `getOne`,
  `update`, `delete`, `checkApp`, `accessesChanged`); the marker is
  refused in any body. Tests `[MGR1]`..`[MGR4]`, `[MGC1]`..`[MGC4]`,
  `[MGV1]`..`[MGV8]`, `[MSA16]`..`[MSA18]`, `[MGU10]`.
- **User policy** `managedStorage.userAccess.permissions` (platform
  store, written through the platform-configuration routes with
  `config:write` + `managedStorage:write` + step-up; read-only under the
  `gitops` lockdown profile; default `[]`): the holder's personal token
  level on the listed streams, and the cap of every access the holder
  creates, evaluated at use; fail closed. Tests `[MSP1]`..`[MSP8]`,
  `[MSA1]`..`[MSA15]`, `[MGU1]`..`[MGU9]`, `[MGI1]` (end-to-end).
- **Admin permissions** `managedStorage:read`, `managedStorage:write`
  (step-up), `managedStorage:delete` (step-up); the `owner` role holds
  them; none is platform-only; the routes are not `break-glass`. Tests
  `[MGS1]`..`[MGS6]`, `[MGN5]`, `[MGN7]`.
- **Account erasure**: new erasure step `retainManagedData` (after the
  accesses are gone); `managedStorage.onUserDelete` `keep` (default,
  retention record: user id, keyed username hash, core, `deletedAt`) or
  `erase`; erasure ledger row field `managedData: none | erased |
  retained` (absent on rows of earlier releases or cores without the
  store); retained routes under `/system/admin/managed-storage/retained`
  (list, `POST .../lookup`, streams, events, `DELETE` purge);
  `managedStorage.retentionDays` (default null) purged by a pass after
  each auto-deletion sweep. Tests `[MGD1]`..`[MGD11]`,
  `[MGN1]`..`[MGN7]`, `[MGW1]`..`[MGW3]`.
- **Audit**: calls made with platform accesses in the account's own
  trail (readable by the holder in `:_audit:`); administration acts in
  the core's platform trail (`admin-acts` group), method ids
  `system.managedStorage.getAccount`, `.createRoot`, `.deleteRoot`,
  `.listRetained`, `.lookupRetained`, `.getRetainedStreams`,
  `.getRetainedEvents`, `.deleteRetained`;
  `admin.cli.managedStorage.rootCreated`, `.rootDeleted`;
  `admin.managedStorage.retentionExpired`.
- **Backup**: per-account managed section, per-core retained section,
  `--skip-managed`; `bin/integrity-check.js` covers managed events
  (`managed-events=`). Tests `[MGB1]`..`[MGB10]`, `[MGK1]`.
- **Shipped after the three commits read at the walk** (checked at the
  release step against master `8a0218cf`, which holds the tag's
  feature code): adoption of orphan managed data into retention
  (`origin: 'orphan'`, `deletedAtSource: ledger | adoption`,
  platform-trail id `admin.managedStorage.orphanAdopted`), tests
  `[MGO1]`..`[MGO9]`; the integrity check of retained data
  (`bin/integrity-check.js --retained` / `--user <retained userId>`),
  test `[MGK2]`.
- **Review fixes in the release** (behaviour the rows now state): a
  managed stream the holder may not see answers exactly as an absent
  one (400 / 404, never 403) on the events and streams methods
  `[MGU11]`; each managed location is stamped with the core id and a
  mismatch refuses to boot `[MGEP23]`, `[MGES26]`; a restore never
  overwrites managed data the core already holds for an id, under a
  retention record or not `[MGB11]`; calls made with platform accesses
  are in the holder's `:_audit:` `[MGA1]`; a webhook scope of the
  holder's apps on the managed store is told of a change only while
  the subscriber can read it `[MGU13]`.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| gdpr | Art.5 | §1(e): a third built-in purge, retained managed data after `retentionDays` (no default) | `MGW1`..`MGW3`, `MGD6` | `managedStorage.retentionDays` |
| gdpr | Art.13 | detail: new paragraph "Managed data of your platform": what the notice states (purpose, basis, controller, period, outlives deletion); the holder sees the policy's part only; platform calls audited in the holder's trail | `MGV1`, `MGV2`, `MGU1`, `MSP5`, `MGI1` | `managedStorage.active`, `.userAccess.permissions`, `.onUserDelete`, `.retentionDays` |
| gdpr | Art.14 | detail: service records derived from the holder's use; Art.13 vs Art.14 marked unconfirmed | `MGU1`, `MGV1`, `MSP5` | `managedStorage.userAccess.permissions` |
| gdpr | Art.15 | overview: one exception sentence; detail: new paragraph, the personal token reads the policy's part; the rest is the controller's to answer; §4 withholding marked unconfirmed | `MGU1`, `MGU2`, `MGU5`, `MGU9`, `MSP4`, `MSP5`, `MGV1` | `managedStorage.userAccess.permissions` |
| gdpr | Art.17 | detail: new paragraph "Managed data retained after an erasure" (step, keep / erase, ledger field, retained routes, period, orphans adopted, restore); Art.17 §3 reading marked unconfirmed | `MGM11`, `MGD1`..`MGD11`, `MGN1`..`MGN7`, `MGW1`..`MGW3`, `MGB10` | `managedStorage.active`, `.onUserDelete`, `.retentionDays` |
| gdpr | Art.20 | detail: export holds the visible part; observed vs derived data, marked unconfirmed | `MGU1`, `MGU2`, `MGU5` | `managedStorage.userAccess.permissions` |
| gdpr | Art.25 | "Still in your hands": new bullet, store off by default, explicit-only, platform accesses never read the account's data, holder's apps capped | `MGU2`, `MGM3`, `MGM5`, `MSA12`, `MGC2`, `MSA17`, `MGU10`, `MGU7`, `MGU8`, `MSA10` | `managedStorage.active`, `.userAccess.permissions`, `.retentionDays` |
| gdpr | Art.30 | detail: one register entry for the managed data (purpose, categories, recipients, two retentions) | `MGS5`, `MGN6`, `MGW3` | `managedStorage.onUserDelete`, `.retentionDays` |
| hipaa-security | 164.312(b) | detail: new paragraph, platform-access calls in the account's trail, administration acts in the platform trail with their method ids | `MGS1`, `MGS5`, `MGS6`, `MGN1`, `MGN6`, `MGW3` | `managedStorage.active` |
| hipaa-security | 164.308(a)(4)(ii)(B) | detail: new paragraph, three layers of authorization (administrators, services, holder) | `MGS3`, `MGS4`, `MGN5`, `MGC1`..`MGC4`, `MSA17`, `MSA18`, `MGV1`..`MGV8`, `MGR3`, `MSP5`, `MSA10`, `MSA11`, `MGU7`..`MGU9`, `MSP7` | `managedStorage.active`, `.userAccess.permissions` |
| iso-27001 | A.5.15 | detail: new paragraph "Platform records inside an account" | `MGR2`, `MGC2`, `MSA17`, `MGV1`..`MGV8`, `MSP4`, `MSP5`, `MSA5`, `MSA7`, `MSA10`, `MSA6`, `MSA12`, `MGU6`, `MSP1` | `managedStorage.active`, `.userAccess.permissions` |
| iso-27001 | A.8.10 | detail: new paragraph, platform records kept after an account's deletion | `MGD1`, `MGD7`, `MGD9`, `MGD10`, `MGN6`, `MGW1`, `MGW3` | `managedStorage.onUserDelete`, `.retentionDays` |
| iso-27001 | A.8.13 | detail: new paragraph "Managed store in backups" (first `config_keys:` field of the row) | `MGB1`..`MGB10`, `MGK1` | `managedStorage.active`, `storages.managed.engine`, `storages.managed.postgresql`, `storages.managed.sqlite.path` |
| iso-27001 | A.8.15 | detail: new paragraph, platform-access calls and administration acts | `MGS1`, `MGS5`, `MGS6`, `MGN1`, `MGN6`, `MGW3` | none |
| soc2 | CC6.5 | detail: platform records outlive the account by default, purge and period | `MGD1`, `MGD9`, `MGN5`, `MGN6`, `MGW1`, `MGW3` | `managedStorage.onUserDelete`, `.retentionDays` |

At the release step (2026-12-02), on top of the walk:

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| gdpr | Art.13 | platform calls in the holder's `:_audit:` cited; the transfer paragraph's lead-in, dropped by the walk, restored | `MGA1` |
| gdpr | Art.15 | a withheld managed stream answers as an absent one (400 / 404, never 403); platform calls in the holder's audit cited | `MGU11`, `MGA1` |
| gdpr | Art.17 | orphan adoption (`origin`, `deletedAtSource`, platform-trail id) evidenced; a restore never clears nor overwrites managed data the core holds | `MGO1`, `MGO2`, `MGO5`, `MGO8`, `MGO9`, `MGB11` |
| gdpr | Art.25 | webhook notifications of the holder's apps capped by the policy; withheld stream answers as absent | `MGU13`, `MGU11` |
| gdpr | Art.30 | platform calls in the account's trail cited | `MGA1` |
| hipaa-security | 164.312(b) | holder reads the platform calls in `:_audit:`; orphan adoption recorded in the platform trail | `MGA1`, `MGO8` |
| iso-27001 | A.5.15 | withheld stream answers as absent | `MGU11` |
| iso-27001 | A.8.10 | orphan adoption on second sighting, recorded | `MGO1`, `MGO2`, `MGO8`, `MGO9` |
| iso-27001 | A.8.13 | restore skips an id the core holds managed data for, even with `--overwrite` (the walk said "unless `--overwrite`", corrected); location stamped with the core id; retained integrity check | `MGB11`, `MGEP23`, `MGES26`, `MGK2` |
| iso-27001 | A.8.15 | holder reads platform calls; orphan adoption in the platform trail | `MGA1`, `MGO8` |

The other rows of the walk table (gdpr Art.5 / Art.14 / Art.20,
hipaa-security 164.308(a)(4)(ii)(B), soc2 CC6.5) only had the release
named. `context/data-retention-operator-owned.md` gained the orphan
adoption (`[MGO8]`, `[MGO9]`); `context/operator-backup-coverage.md`
the restore rule and the retained check (`[MGB11]`, `[MGK2]`).

Also updated: `docs/pryv-primitives.md` (new primitive
`managed-storage`, cited on every row above), `context/data-retention-operator-owned.md`
("What remains after a deletion": managed data retained, no default
period), `context/operator-backup-coverage.md` (per-resource table: a
managed-store row; the subject backup tool does not read the store).

Walked without change:
- **Erasure siblings** (`ccpa.1798.105`, `pipeda.Principle.4.5`,
  `swiss-nlpd.Art.32`, `soc2.P4.3`, `soc2.C1.2`, `iso-27701.A.7.4.5`,
  `hipaa-security.164.310(d)(1)`): they defer to `gdpr.Art.17`, where
  the retained managed data is described; re-walk them if an
  implementer asks for the CCPA §1798.105(d) exceptions in particular.
- **Access-request rows of other scopes** (`ccpa.1798.110`,
  `pipeda.Principle.4.9`, `swiss-nlpd.Art.25`,
  `hipaa-privacy.164.524`, `soc2.P5.1`): defer to `gdpr.Art.15`.
- **Access establishment** (`hipaa-security.164.308(a)(4)(ii)(C)`,
  `soc2.CC6.1`, `soc2.CC6.2`, `soc2.CC6.3`): the platform accesses are
  ordinary accesses created, updated and deleted through the standard
  methods (audited); detail on `164.308(a)(4)(ii)(B)` and A.5.15.
- **Encryption at rest** (`gdpr.Art.32`, `iso-27001.A.8.24`): no
  field-level sealing of managed event content (stated in the operator
  page); volume or disk encryption covers it as any event. Not encoded
  as a row claim: a service secret stored as event content is readable
  in the database and in backups; re-walk if a row claims more.
- **Platform DB** (`context/core-affinity-architecture.md`,
  `context/cross-border-platformdb-implications.md`): the user policy is
  one platform-configuration value, replicated like the others; no
  account data in the platform database (the managed data stays on the
  account's core).
- `swiss-nlpd.Art.12`, `iso-27701.A.7.4.7`, `iso-27701.B.8.5.4`
  (records of processing, other scopes): the register entry is on
  `gdpr.Art.30`.

Section B:
- **B.1**: new administration methods (`system.managedStorage.*`, eight
  ids), new CLI subcommand (`bin/admin.js managed-storage`), new audit
  ids (`admin.cli.managedStorage.*`, `admin.managedStorage.*`), new
  erasure-ledger field; no new public API method (the store is reached
  through `events.*`, `streams.*`, `accesses.*`). Cited on
  `hipaa-security.164.312(b)`, `iso-27001.A.8.15`, `gdpr.Art.17`.
- **B.3**: not a new engine; a new storage interface (`managedStorage`)
  implemented by the PostgreSQL and SQLite engines, cited on
  `gdpr.Art.17`, `iso-27001.A.8.10`, `iso-27001.A.8.13`.
  `context/per-engine-isolation.md` walked without change (the managed
  location is outside the users directory on SQLite, its own tables on
  PostgreSQL).
- **B.4**: new primitive `managed-storage` (above).
- **B.7**: a second, platform-controlled data space in each account,
  with its own controller; recorded in the primitive and the two
  context notes above.
- **B.11**: new config keys (`managedStorage.*`, `storages.managed.*`),
  backup and restore behaviour, integrity check: cited on
  `iso-27001.A.8.13`.
- B.2, B.5, B.6, B.8, B.9, B.10: none.

**Legal readings marked unconfirmed** at the walk (no change of tier
rests on them): Art.17 §3 exception for the retained data (`gdpr.Art.17`);
Art.15 §4 withholding (`gdpr.Art.15`); "provided by" for observed usage
records (`gdpr.Art.20`); Art.13 vs Art.14 for service records
(`gdpr.Art.14`). **Settled 2026-12-02** (operator reading, stated in the
rows as the reading the matrix follows; no tier changed):

| Scope | Ref | Reading now stated |
|---|---|---|
| gdpr | Art.13 | records the platform's own services observe during the holder's use are collected from the holder: Art.13, information at collection; Art.14 for partner-supplied records |
| gdpr | Art.14 | "Unconfirmed" replaced: Art.13 for observed records (observation is direct collection), Art.14 only for records a partner supplies from its own collection |
| gdpr | Art.15 | "Unconfirmed" replaced: the holder's API view is not the answer; the controller provides all of the person's managed data, withholding only what §4 / recital 63 covers (service credentials, keys, trade secrets), never refusing all information |
| gdpr | Art.17 | "Unconfirmed" replaced: retention after erasure only under a §3 ground documented per purpose (§3(b) legal obligation, §3(e) legal claims); else `onUserDelete: erase` or a documented period |
| gdpr | Art.20 | "Unconfirmed" replaced: raw usage records observed from the holder's activity are "provided by" (WP242), in scope under consent or contract; derived or set figures out; the platform completes the policy-limited export on request |
| gdpr | Art.30 | roles: platform owner controller; services writing on its instructions processors (Art.28); a partner with its own purposes a separate or joint (Art.26) controller; Pryv neither |

Also: `docs/pryv-primitives.md` `managed-storage` (compliance role names
the roles), `context/data-retention-operator-owned.md` (retained managed
data: Art.17 §3 ground per purpose, else erase or a period).

At release (DONE 2026-12-02): the rows, the primitive and the two
context notes name open-pryv.io 2.0.0-rc.97 instead of "the release
after 2.0.0-rc.95, not yet released"; every code of both tables
resolves against open-pryv.io master `8a0218cf` (`npm run validate`,
0 errors); orphan adoption shipped as the operator page describes it
and its codes are on `gdpr.Art.17`, `iso-27001.A.8.10`,
`hipaa-security.164.312(b)` (and `iso-27001.A.8.15`); `--retained`
shipped and is cited on `iso-27001.A.8.13` next to `[MGK1]`. The legal
readings above were settled by the operator reading of 2026-12-02.

### Cross-account consent: refused revokes stopped at write, `create-only` children (SHIPPED in open-pryv.io 2.0.0-rc.96, tag on `3db9d23b`, released 2026-12-01); relationship records, member replies on patient chats, app-token leave (SHIPPED in open-pryv.io 2.0.0-rc.97, merged on master `79544ab7`, tag on `57b61fe5`, released 2026-12-02); rows walked 2026-12-01, release step applied 2026-12-02

**Where the work lives.** Two deliveries, walked together because they
change the same rows:

1. **Fixes, merged on open-pryv.io `origin/master` at `71da746d`**
   (commits `c2c26d68` revoke gate, `c2f2fb00` `create-only` children,
   `71da746d` replay judge), to ship in 2.0.0-rc.96 (version name
   unconfirmed at this walk). Code: `components/cmc/src/{cmcAcceptAccessGate,
   handleRevoke,dispatch,handleMemberAccess}.ts`,
   `components/business/src/accesses/AccessLogic.ts`,
   `components/api-server/src/methods/events.ts`. `@pryv/cmc` helpers
   that wait for the revoke outcome merged on lib-js master `d1f432f`,
   not released (3.26.0 expected).
2. **Features, on open-pryv.io branch
   `feat/cmc-group-relationships-member-chat`** (commits `d8e47bd0`
   relationship record, `098dd0a2` member reply, `004fb3f0` app-token
   revoke), not merged at this walk, to ship in 2.0.0-rc.97 (version
   name unconfirmed). Code: `components/cmc/src/{relationshipRecord,
   hooks,dispatch,handleChat,chatOrchestration,memberMintRegistry,
   handleRevoke,handleIncomingAccept,handleIncomingRevoke,
   accessesDeleteHook,handleMemberAccess}.ts`; event-type catalogue
   (data-types) 1.5.0 adds `consent/relationship-cmc` and the `from` /
   `sentBy` fields of `message/chat-cmc`, not yet published.

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Every paragraph added named its release with "not yet
released at this walk" (removed at the release step, see "At release"
below).

What changed:
- **Refused revoke stopped at write** (security, medium: integrity and
  availability, no data read). A `consent/revoke-cmc` naming a
  relationship access its writer may not delete is refused before
  anything is stored (`403 forbidden`, `cmc-revoke-forbidden`, with
  `accessId`) `[RVGT1]`..`[RVGT5]`; the refusal is not retried
  `[RQRF1]`; a replayed revoke is judged against the access named by the
  trigger's `createdBy`, refused when gone, expired or not entitled
  `[HRRP1]`..`[HRRP8]`, `[HR-AUTH-NONE]`. Before, the retry loop replayed
  the refused trigger without its writer and carried it out about a
  minute later.
- **`create-only` children.** An access holding `create-only` on a
  stream may create accesses holding `create-only` or `none` there, never
  a reading level `[ATCX]`, `[ATCZ]`, `[ATCN]`, `[PCO10]`; a member access
  asked without `permissions` takes `create-only` where the patient's
  offer grants only that `[HMA19]`..`[HMA21]`, `[GA1C]`.
- **Relationship record** `consent/relationship-cmc`: one per (scope,
  counterparty) on the invite's stream, identities and state only,
  server-written with history, client create refused for every token,
  update and delete refused for app and shared accesses; ended on every
  teardown, revived by a new accept `[RLRC1]`..`[RLRC9]`, `[RLRCA]`..`[RLRCE]`.
- **Member reply on a patient chat**: a membership with `contribute` or
  `manage` on the chat stream of a patient of its teams may write a chat
  there, relayed as the group with a server-set `sentBy`; client `from`
  and `sentBy` dropped; the patient's core keeps `sentBy` only as two
  plain strings; members cannot edit, delete or trash chat messages;
  per-membership budget, `429` `cmc-member-chat-rate-limited`
  `[MBCH1]`..`[MBCH9]`, `[MB21]`, `[MA25]`.
- **App-token leave**: an app access holding `contribute` or `manage` on
  a `counterparty` relationship's scope stream may end that relationship;
  never a shared access, never a membership seen from the group
  `[HRAP1]`..`[HRAP5]`, `[RVGT4]` (rewritten for this rule).

| Scope | Ref | What changed | Tests added at this walk | To add at the rc.97 merge |
|---|---|---|---|---|
| gdpr | Art.7 | §3: who may write a cross-account withdrawal; refused at write (rc.96) and the earlier retry gap; app access on the scope (rc.97); the relationship record as the requester's list of consents held | `RVGT1`, `RVGT2`, `RVGT4`, `HRRP4`, `HRRP5`, `HRRP8`, `RQRF1` | `HRAP1`, `HRAP5`, `RLRC1`, `RLRC4`, `RLRC5`, `RLRC9` |
| gdpr | Art.32 | access-control bullet: revoke gate and the earlier gap; `create-only` children; member replies and their bounds; member chat deletion closed; app-token leave | `RVGT1`, `RVGT2`, `HRRP4`, `HRRP5`, `RQRF1`, `ATCX`, `ATCZ`, `ATCN` | `MBCH1`, `MBCH2`, `MBCH7`, `MBCH8`, `HRAP2`, `HRAP3`; config keys `cmc.memberAccess.chatRatePerMinute`, `cmc.memberAccess.chatBurst` |
| hipaa-security | 164.308(a)(4)(ii)(C) | review from the group account includes the relationship records | none | `RLRC9`, `RLRCE` |
| hipaa-security | 164.312(a)(1) | member access default with `create-only`; revoke gate; member reply path and its bounds; app-token leave | `HMA19`, `HMA20`, `HMA21`, `GA1C`, `RVGT1`, `RVGT2`, `HRRP4`, `HRRP5`, `RQRF1` | `MBCH1`, `MBCH2`, `MBCH7`, `MBCH8`, `HRAP1`..`HRAP4`; config keys `cmc.memberAccess.chatRatePerMinute`, `cmc.memberAccess.chatBurst` |
| hipaa-security | 164.312(a)(2)(i) | `sentBy` names the member on a relayed reply, server-set on both cores | none | `MBCH3`, `MBCH4`, `MBCH6` |
| hipaa-security | 164.312(b) | reply attributed on both trails; group-side copy not deletable by members; relationship records date accept and end | none | `MBCH5`, `MBCH7`, `MBCH9`, `RLRC4`, `RLRC5`, `RLRC7` |
| iso-27001 | A.5.15 | `create-only` member access; revoke gate; member reply and app-token leave as two cases of the rule | `HMA19`, `GA1C`, `RVGT1`, `RVGT2`, `HRRP4` | `MBCH1`, `MBCH2`, `HRAP1`, `HRAP3`, `HRAP4` |
| iso-27001 | A.5.18 | review reads the relationship records; the member's app can end the membership | none | `RLRC9`, `HRAP5` |
| soc2 | CC6.3 | member reply needs `contribute` / `manage`, other teams refused, no edit or delete; app-token leave only removes access; `create-only` delegation | `ATCX`, `ATCZ`, `ATCN` | `MBCH1`, `MBCH2`, `MBCH7`, `HRAP2`, `HRAP3` |

Rows walked without a change:
- `soc2.CC6.2`, `iso-27001.A.6.5`, `hipaa-security.164.308(a)(3)(ii)(C)`:
  the removal path is the same sweep whoever starts it; the new
  initiator (a member's app) is recorded on `iso-27001.A.5.18`.
- `gdpr.Art.29`: members act under the subject's grant as before; a reply
  is the group's message, attributed (recorded on `164.312(b)`).
- `gdpr.Art.5` (minimisation) and `gdpr.Art.25`: the relationship record
  holds identities and state only, no credential, and shows members
  nothing a single-use invite's record did not already show; members of
  another team read nothing (stream permission).
- `hipaa-security.164.312(d)`, `soc2.CC6.1`, `iso-27001.A.5.16`: no
  authentication or identity change.
- `iso-27701.A.7.3.4`, `hipaa-privacy.164.508`: consent withdrawal by
  the person is unchanged; the app-token rule widens who may carry out an
  end, never who may grant.

Context notes: `context/cmc-consent-primitives.md` (format count and
the eleventh format, revoke gate with the rc.96 refusal and the rc.97
scope rule, member replies, the relationship record, protected records),
`context/workforce-access-patterns.md` Pattern 3 (member reply, app-token
leave, `create-only` children, relationship records).

Section B: **B.2** (new format, chat fields), **B.8** (token class on
consent revocation), **B.11** (two config keys): see the walk notes of
2026-12-01 under each. B.1: no new API method; new error id
`cmc-member-chat-rate-limited`, cited in the context notes. B.3 to B.7,
B.9, B.10: none.

Known issue at this walk: the fix adds a second `[CD28]` in
open-pryv.io `components/cmc/test/dispatch.test.js` (the replay judge
test), beside the existing `[CD28]` (resolved features, cited by
`gdpr.Art.7`). The matrix cites neither for this walk; `CD28` on
`gdpr.Art.7` keeps meaning the features test. Re-check when the code is
renamed.

At release:
1. **rc.96 (the fixes).** Replace "2.0.0-rc.96 (not yet released at this
   walk)" by "2.0.0-rc.96" (or the version actually tagged) in the rows
   of the table and the two context notes; check that the tag contains
   `71da746d` and that every code in the "Tests added at this walk"
   column is in the tag's test files (`npm run validate` against a
   checkout of the tag). If `@pryv/cmc` 3.26.0 is out, no row names it;
   nothing to do.
2. **rc.97 merge (the features).** When
   `feat/cmc-group-relationships-member-chat` merges to open-pryv.io
   master, record the merge SHA here, add the codes and keys of the
   last column to the rows' `tests:` and `config_keys:` (both keys are
   security-relevant: they bound how fast a misused membership can
   message patients in the group's name, as the other
   `cmc.memberAccess.*` budgets do), and run `npm run validate`. If the
   merge changes the contract (record fields, refusal ids, the scope
   rule), re-walk the paragraphs.
3. **rc.97 release.** Replace "2.0.0-rc.97 (not yet released at this
   walk)" by the tagged version in the rows and context notes; when
   data-types 1.5.0 is published and bundled, update the format count
   in `context/cmc-consent-primitives.md` ("ten formats" to eleven,
   catalogue 1.5.0) and `gdpr.Art.7` if it cites the count.
4. **Withdrawn before release.** If the features do not ship, remove the
   rc.97 sentences from the rows and notes; the rc.96 sentences stand on
   their own.

At release (DONE 2026-12-02):
- **rc.96**: tagged on `3db9d23b` (2026-12-01), which contains
  `71da746d`; "(not yet released at this walk)" removed after every
  "2.0.0-rc.96" of the rows and the two context notes. The codes of the
  "Tests added at this walk" column are in the tag's test files.
- **rc.97 merge**: `feat/cmc-group-relationships-member-chat` merged
  through `merge/cmc-features-consent` (feature merge `fca3f3a8`), on
  master at `79544ab7`, with the review fixes `d406c679` (written after
  this walk). The codes and keys of the last column were added to the
  rows' `tests:` and `config_keys:` (both `cmc.memberAccess.chat*` keys
  on `gdpr.Art.32` and `hipaa-security.164.312(a)(1)`), and cited in the
  row prose. Re-walk of the review fixes (contract refinements, no new
  rule): a delivered `sentBy` naming the receiving account or one of its
  own members is dropped `[MBCHA]` (`hipaa-security.164.312(a)(2)(i)`,
  context notes); an app holding `*` at `contribute` or `manage` covers
  every scope stream, so it may end every relationship of the account
  `[HRAP7]` (`gdpr.Art.7`, `gdpr.Art.32`,
  `hipaa-security.164.312(a)(1)`, `iso-27001.A.5.15`, context note);
  the refusals of a `create-only` app, of a `manage` app naming a
  membership, and of a membership's revoke `[HRAP6]` (`gdpr.Art.32`,
  `hipaa-security.164.312(a)(1)`, `soc2.CC6.3`); the chat budget through
  the `events.create` wiring `[MBCHB]` (`gdpr.Art.32`,
  `hipaa-security.164.312(a)(1)`). `[RLRCF]` (record id on the storage
  engine) is not cited: no row claim rests on it. Every new code is in
  the rc.97 tag's test files.
- **rc.97 release**: tagged on `57b61fe5` (2026-12-02); "(not yet
  released at this walk)" and "not yet released at this note's update"
  removed after every "2.0.0-rc.97" of the rows and the two context
  notes. Catalogue 1.5.0 is published and bundled (open-pryv.io
  `6ea61317`): the format count in `context/cmc-consent-primitives.md`
  reads eleven formats, catalogue 1.5.0 (with a table row for
  `consent/relationship-cmc`), and the technical note of `gdpr.Art.7`
  reads 11 formats, catalogue 1.5.0.
- `@pryv/cmc` 3.26.0 (the helpers that wait for the revoke outcome) is
  not on npm at this step; no row names it, nothing to do.
- `npm run validate`: 0 errors, 0 warnings. Nothing of this walk is
  pending.

### Email proof of created accounts, verification codes, one counterparty per short name, node-local introspection reads (open-pryv.io 2.0.0-rc.99, tag on `896d4a86`, released 2026-12-04; rows walked 2026-12-03)

**Where the work lives.** Four open-pryv.io changes to ship in one release
after 2.0.0-rc.98 (its name, rc.99 or rc.100, is undecided):
- **Email proof** (branch `fix/delegated-account-email-proof`, merged with the
  next one in `43ce0325`; not on master at this walk):
  `components/api-server/src/methods/helpers/delegationAccounts.ts` (rule of
  the creating core, pending address, what waits for the commit),
  `methods/helpers/verificationMail.ts`, `methods/helpers/mailing.ts`
  (`mailLanguage`), `methods/account.ts` (promotion, no reset mail without an
  email), `methods/delegations.ts` (deletion guard reads the primary email),
  `components/business/src/emails/operations.ts` (`promoteToPrimaryIfNone`),
  `components/delegation/src/createAccount.ts`.
- **Verification code** (branch `feat/verify-email-code`, merged in
  `a19cefd8`; not on master at this walk):
  `components/business/src/emails/verificationCode.ts`, `operations.ts`
  (`verifyCode`), the `verify-email` and `welcome-email` templates,
  `components/business/src/MethodContext.ts` (a `code` query parameter is
  dropped from the audit record).
- **One counterparty per short name** (merged on master in `3d87e585`):
  `components/cmc/src/counterpartyConflict.ts`, `anchorStreams.ts`,
  `handleAccept.ts`, `handleIncomingAccept.ts`, `relationshipRecord.ts`,
  `errorIds.ts`.
- **Node-local introspection reads** (branch
  `fix/oauth-introspection-local-reads`, `98bf0e85`; not on master at this
  walk; https://github.com/pryv/open-pryv.io/issues/178):
  `storages/engines/rqlite/src/DBrqlite.ts`,
  `components/oauth2/src/{introspection,storage,clientRegistry}.ts`,
  `components/api-server/src/routes/oauth2/perUserIssuer.ts`.

Public evidence: the `## Unreleased` sections of CHANGELOG-v2 and
CHANGELOG-v2-back ("`delegations.createAccount` no longer takes an unproved
address...", "a short code next to the link", "the language of a mail cannot
change the mail-service URL", "the first proved address of an account without
email becomes its email", "one counterparty per relationship slug", "token
introspection no longer waits on the platform leader"),
`components/cmc/{README,INTERNALS,IMPLEMENTERS-GUIDE}.md`,
`config/default-config.yml`, INSTALL.md, SINGLE-TO-MULTIPLE.md.

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Every sentence added to a row says "a release after open-pryv.io
2.0.0-rc.98" ("after 2.0.0-rc.98" on A.8.21) and "not yet released at this
walk"; the context notes say "not yet released at this note's update". The test
codes stay in prose and the config keys out of `config_keys:` until the release
step.

What changed:
- **`delegations.createAccount` and the email** (security, behaviour change
  where `account.emailVerification.requireAtRegistration: true`): a proved
  address with the new parameter `emailProof`, `403` with
  `data.emailVerificationRequired: true` on an invalid one, otherwise a pending
  address that reserves nothing, whatever
  `delegation.accountCreation.followRegistrationPolicy`; answer `emailStatus`
  and `emailVerificationSent` `[DCEP1]`..`[DCEP16]`, `[DCEM1]`..`[DCEM4]`. The
  first proved address of an account without primary email becomes it (`primary:
  true`) `[DCEV1]`..`[DCEV4]`. A pending address is no email for the deletion
  guard and `hasEmail` `[DCEP13]`; a password reset request of an account
  without email mails nobody and answers as usual.
- **Mail language** (security): anything but a language tag is replaced by the
  default `[MLNG1]`, `[MLNG2]`.
- **Verification code**: `account.verifyEmail` takes exactly one of `token` and
  `code` (`400` otherwise `[VECDD]`), `email` optional; `401` uniform refusal
  `[VECD6]`; `verificationMethod: "email-code"` `[VECD2]`. The code is an HMAC in
  the platform store, never on the account's record `[VECD1]`; none is minted
  when the mail is off and one whose mail is not sent dies `[VECDG]`, `[VECDH]`;
  budgets `[VECD7]`, `[VECDA]`, `[VECDI]`; a link value of 16 characters or less
  is read as a code `[VECD4]`, `[VECDK]`, `[VCU01]`; templates `[WEL08]`,
  `[WVLC1]`..`[WVLC3]`.
- **One counterparty per short name** (security, behaviour change): new failure
  ids `cmc-counterparty-identity-conflict` (not retried) and
  `cmc-counterparty-conflict-check-failed` (retried) `[SLGC1]`..`[SLGCT]`;
  per-peer streams carry `clientData.cmc.counterparty`.
- **Introspection** (availability, revocation latency): node-local reads
  `[RQLR1]`..`[RQLR9]`, `[RQLI1]`..`[RQLI4]`, `[OXI09]`, `[OXI10]`; with
  `oauth.perUserIssuer` the issuer lookup uses the routing cache, a miss
  confirmed by the store `[PUIR1]`.

| Scope | Ref | What changed | Tests added at this walk | To add at the release |
|---|---|---|---|---|
| gdpr | Art.7 | consent records: a relationship and its record belong to one counterparty | none | `SLGCG`, `SLGCH`, `SLGCC` |
| gdpr | Art.17 | "One refusal": an address awaiting proof counts as no email | none | `DCEP13` |
| gdpr | Art.32 | keyed rows: verification code rows; CMC: second counterparty of a short name refused; account email: a delegate's address no longer stored unproved (pointer to `soc2.CC6.2`) | none | `VECD1`, `SLGCG`, `SLGCH`, `DCEP3`, `DCEP6` |
| hipaa-security | 164.312(a)(1) | new paragraph "One counterparty per short name"; suspended client: pointer to `soc2.CC6.3` for introspection | none | `SLGC1`, `SLGC2`, `SLGC3`, `SLGC5`, `SLGC8`, `SLGC9`, `SLGCD`, `SLGCE`, `SLGCF`, `SLGCG`, `SLGCL`, `SLGCT` |
| soc2 | CC6.2 | new paragraph "The address of an account a delegate creates" | none | `DCEP1`, `DCEP3`, `DCEP4`, `DCEP5`, `DCEP6`, `DCEP7`, `DCEP11`, `DCEP12`, `DCEP15`, `DCEP16`, `DCEV1`, `DCEV2` |
| soc2 | CC6.3 | new paragraph "What a resource server sees through introspection" | none | `OXI09`, `OXI10`, `RQLI2`, `RQLI3`, `RQLR6`, `RQLR7`, `RQLR8`, `RQLR9` |
| iso-27001 | A.8.11 | keyed rows: verification code rows | none | `VECD1` |
| iso-27001 | A.8.14 | new paragraph "Node-local reads for token introspection" | none | `RQLR1`, `RQLR2`, `RQLR4`, `RQLI1`, `RQLI2`, `RQLI4` |
| iso-27001 | A.8.21 | verification code budgets; one creation mail per address per cooldown | none | `VECD6`, `VECD7`, `VECD8`, `VECDA`, `VECDB`, `VECDC`, `VECDI`, `VECDJ`, `DCEP16` |
| iso-27001 | A.8.26 | mail language cannot change the mail-service URL | none | `MLNG1`, `MLNG2`, `DCEP14` |

Also updated: `context/delegation-model.md` ("The email of a created
account"), `context/rate-limiting-and-dos-protection.md` (verification codes),
`context/cross-border-platformdb-implications.md` (`access-state/` row),
`context/cmc-consent-primitives.md` (new section "One counterparty per short
name"), the `EMAIL-VERIFICATION` entry above (pointer).

Walked without change:
- **Guardian and delegate rows** (`gdpr.Art.8`, `hipaa-privacy.164.502(g)`,
  `iso-27001.A.5.16`, the `delegation` primitive): they say the account may be
  seeded with an email and a password, not that the address is proved; the rule
  is on `soc2.CC6.2`.
- **Identity assurance** (`soc2.CC6.1`, `hipaa-security.164.312(a)(1)` and
  `164.312(d)`, `iso-27001.A.8.5`): no row claims how strongly an address is
  proved (the claim the `EMAIL-VERIFICATION` entry leaves to the matrix
  owner); no row states a code length.
- **Audit rows** (`hipaa-security.164.312(b)`, `iso-27001.A.8.15`): no new
  audit action. The dropped `code` query parameter narrows what a misplaced
  credential leaves in a record; no row lists the dropped parameters by name
  for `account.verifyEmail`, which takes its code in the body.
- **Erasure** (`gdpr.Art.17`, beyond the guard): the code rows of an erased
  account are not deleted with it; they carry its id and keyed hashes, and
  expire within `account.emailVerification.tokenMaxAgeMs` or a day. Same class
  as the other expiring platform rows, recorded in
  `context/cross-border-platformdb-implications.md`.
- **Relationship review rows** (`iso-27001.A.5.18`, `soc2.CC6.3`, `P6.2`): they
  read the relationship records, whose shape is unchanged.
- **OAuth rows elsewhere** (`gdpr.Art.32` "reaches the app's live tokens",
  `soc2.CC6.1`, `hipaa-security.164.312(d)`, `iso-27001.A.5.16`): the data API
  check, `/oauth2/revoke`, consent withdrawal and client authentication at
  `/oauth2/token` are unchanged. `iso-27001.A.8.6` (routing lookups cached): the
  per-user issuer lookup joins the same cache; on a core an account has left it
  names that account's issuer for up to `cluster.userCoreCache` `positiveTtlMs`,
  where no consent or token can be issued for it.

Section B: B.1 one changed method (`account.verifyEmail`: `code`, `email`,
`primary`), one changed method (`delegations.createAccount`: `emailProof`,
`emailStatus`, `emailVerificationSent`), no new method; B.8 none (verify-email
keeps no token); B.9 as `soc2.CC6.3` above; B.7 none. B.2 to B.6, B.10: none
(no event type: `clientData.cmc.counterparty` is on streams). B.11:
- **New keys `account.emailVerification.codeMaxAttempts`** (default 5, 1 to 20)
  and **`account.emailVerification.codeFailuresPerDay`** (default 10, 1 to 100):
  platform-wide policy, same value on every core; a value below 1 means the
  default. **Security-relevant** (the code's strength rests on them).
- **New key `storages.engines.rqlite.localReadFreshnessMs`** (per core, whole
  ms, default 1000, at most 60000, 0 = always the leader; anything else refuses
  the start `[RQLR6]`). **Security-relevant**: how old a client revocation seen
  by introspection can be.
- **New mail variable `VERIFY_CODE`**: stored templates are not changed by an
  upgrade; one without it keeps printing the long token.
- **Platform DB**: `email-verify-code*` and `email-promote/` expiring rows (see
  above), no clear address or code. Backup rows: not walked (expiring rows;
  confirm at the release whether the platform backup carries them).
No response header changes.

At release:
1. **Merge.** Record here the master SHAs of the email proof, verification code
   and introspection branches. If a merge changes a contract (ids, defaults,
   refusal shapes, what a pending address allows), re-walk its paragraph. Run
   `npm run validate` against the merged tree.
2. **Other walk.** `walk/delegation-invite-bounds` adds to
   `context/delegation-model.md` a bullet "Residual: the address is not proved"
   and to its B.1 entry "the email given to `createAccount` is not proved".
   Both stop being true with the email proof on platforms that require a proved
   address: when the two walks are merged, reword them to "not proved where the
   platform does not require it (`emailStatus: asserted`); elsewhere see 'The
   email of a created account'", and drop its "a proof on this path is a
   separate decision".
3. **Release.** Replace "a release after open-pryv.io 2.0.0-rc.98" (and "after
   2.0.0-rc.98" on A.8.21) with the tagged version, and remove "not yet released
   at this walk" / "not yet released at this note's update", in the ten rows and
   the four context notes (the words may be split by line breaks). Add the codes
   of the last column to the rows' `tests:`; add
   `account.emailVerification.codeMaxAttempts` and
   `account.emailVerification.codeFailuresPerDay` to the `config_keys:` of
   `iso-27001.A.8.21`, `storages.engines.rqlite.localReadFreshnessMs` to those
   of `iso-27001.A.8.14` and `soc2.CC6.3`, and
   `account.emailVerification.requireAtRegistration` to those of `soc2.CC6.2`;
   `docs/oauth2.md` and the developer site pages the release adds are checked
   then. Run `npm run validate` against the tag, rename this heading with the
   tag and its date.
4. **Split or withdrawn.** The four changes are independent: each sentence
   names its own release, so one that ships in another tag takes that tag, and
   one withdrawn is removed with its row of the table.

Applied 2026-12-04, all four changes **released in 2.0.0-rc.99** (tag on
`896d4a86`):
1. **Merge.** On open-pryv.io master: email proof `43ce0325`, verification
   code `a19cefd8`, one counterparty per short name `3d87e585`, introspection
   `98bf0e85` with the review follow-up `13b8e958`; all in the tag. The
   contract is the one the tag's CHANGELOG-v2 states (`emailVerificationSent:
   false` also on a failed delivery; the conflict check also fails, retried,
   on an unreadable relationship record).
2. **Other walk.** `walk/delegation-invite-bounds` merged with this one: its
   residual in `context/delegation-model.md` and its B.1 bullet now say the
   address is not proved only where the platform does not require it
   (`emailStatus: asserted`), with a pointer to "The email of a created
   account"; "a proof on this path is a separate decision" is gone.
3. **Release.** "A release after open-pryv.io 2.0.0-rc.98" and "not yet
   released" are replaced by open-pryv.io 2.0.0-rc.99 in the ten rows and the
   four context notes. The codes of the last column joined the rows' `tests:`
   (every one is in the tag's test files); the config keys joined
   `iso-27001.A.8.21`, `iso-27001.A.8.14`, `soc2.CC6.3` and `soc2.CC6.2` as
   listed. The developer site pages of the release (email verification, the
   short code, account delegation, cross-account messaging, OAuth2) are
   published with the rc.99 docs. Backup (B.11): the platform data of
   `bin/backup.js` (account rows, external-id namespaces, erasure ledger,
   DNS records) holds no `email-verify-code*` or `email-promote/` row; they
   expire and a restored store simply has none.

### OAuth review: separation of duties covers team members of the owner's account (open-pryv.io 2.0.0-rc.98, tag on `195e7bbd`, released 2026-12-03; rows walked 2026-12-02 on branch `fix/oauth-review-team-members`)

**Where the work lives.** open-pryv.io branch
`fix/oauth-review-team-members` (commits `6b8fc7c9` rule, `a7fe0788`
review fixes), not merged at this walk, to ship in 2.0.0-rc.98 (version
name unconfirmed). Code:
`components/api-server/src/methods/helpers/reviewConflict.ts` (the
memberships lookup after the delegations, reasons `member-of-owner` and
`membership-unverified`), `components/cmc/src/{capability,handleAccept,
acceptOrchestration}.ts` (a membership records its member's account id,
`clientData.cmc.membership.memberUserId`, stamped by the member's core on
the membership request). Public evidence once merged: CHANGELOG-v2 entry
"OAuth review: a team member no longer reviews its group's
applications", the server's `docs/oauth2.md` § 3d, the developer site's
"Review apps and publishers" (separation of duties) and the Admin API
reference.

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Every sentence added names its release with "not yet released
at this walk" (removed at the release step below). The test codes stay
in prose until the merge (the validator resolves `tests:` against the
default branch).

What changed (hardening of the rc.96 separation of duties, which listed
team members as a documented limit): an administrator session whose
account holds an active membership of the account that owns the client,
or of the publisher, whatever the team and level, is refused `approve`,
`unvalidate`, `resume`, `submission/approve`, `submission/reject` and
every publisher decision (`403 review-conflict-of-interest`, `data.reason`
`member-of-owner`); `suspend` stays open; a membership request not yet
accepted, and a membership ended or expired, do not count `[ASEP7]`,
`[ASEP8]`, `[RCON10]`, `[RCON14]`. A membership recorded without its
member's account id (made before this release, or through an older
member's core) whose member the owner's core cannot tell apart from the
administrator is refused as `membership-unverified` `[RCON11]`,
`[ASEP9]`; a failed lookup refuses the act (`503
review-conflict-unavailable`) `[RCON12]`, `[ASEP9]`; the answer's `data`
names no member `[RCON13]`; the member's id travels between cores
`[2C85]`. Residuals stated in the rows and the server guide: a former
member who drafted the app, a delegate of a member, a membership held
under another identity, and a membership offer not minted by a platform
core naming a chosen reviewer (that reviewer is refused for that owner).

| Scope | Ref | What changed | Tests added at this walk | To add at the merge |
|---|---|---|---|---|
| soc2 | CC6.3 | detail: separation of duties also covers team members (rc.98), both reasons, fail closed; "Not covered" adds memberships to what the rule compares, and the former member and the delegate of a member to what it does not see | none | `ASEP7`, `ASEP8`, `ASEP9`, `RCON10`, `RCON11`, `RCON12`, `RCON13`, `RCON14`, `2C85` |
| gdpr | Art.7 | "Who vouches for the app": review separation also for a team member's account (rc.98) | none | `ASEP7` |

Also updated: `docs/pryv-primitives.md` `oauth-control-levels` (Review
bullet: the member relation, rc.98, not yet released).

Walked without change:
- `iso-27001.A.8.2`, `iso-27001.A.5.15`, `iso-27001.A.5.18`,
  `soc2.CC6.1`, `soc2.CC6.2`, `hipaa-security.164.308(a)(4)(ii)(C)`: they
  describe administrator roles and rights, not the review separation
  (`soc2.CC6.3` holds it).
- `gdpr.Art.32`, `hipaa-security.164.312(a)(1)`: the membership's own
  permissions are unchanged; only who may review is narrowed.
- `hipaa-security.164.312(b)`, `iso-27001.A.8.15`: refusals are recorded
  in the platform trail as for the rc.96 reasons (`conflict` names the
  reason); no new audit action.

Section B: B.1 no new API method and no new error id (two new
`data.reason` values of `review-conflict-of-interest`); B.11 no new
config key; no row rests on the membership's new field `memberUserId`
at this walk. B.2 to B.10: none.

At release:
1. **Merge.** When `fix/oauth-review-team-members` merges to open-pryv.io
   master, record the merge SHA here, add the codes of the last column to
   the rows' `tests:`, and run `npm run validate`. If the merge changes
   the contract (reasons, what counts as a membership, the fail-closed
   answers), re-walk the paragraphs.
2. **rc.98 release.** Replace "2.0.0-rc.98 (not yet released at this
   walk)" and "rc.98 (not yet released at this note's update)" by the
   tagged version in `soc2.CC6.3`, `gdpr.Art.7` and the primitive; check
   that every code of the last column is in the tag's test files.
3. **Withdrawn before release.** If the change does not ship, remove the
   rc.98 sentences from the rows and the primitive; the rc.96 text stands
   on its own.

Merge applied 2026-12-02: the branch reached open-pryv.io master rebased
as `62490fe1` (membership records its member's account id), `3941b0b2`
(the rule) and `8fcf9bbd` (review fixes), with the reasons, the
membership rule and the fail-closed answers as walked (CHANGELOG-v2
"Unreleased" entry read on master), so no paragraph changed. `ASEP7`,
`ASEP8`, `ASEP9`, `RCON10` to `RCON14` joined `soc2.CC6.3` `tests:` and
`ASEP7` `gdpr.Art.7` `tests:`. `2C85` stays cited in prose only: the
schema's test-code pattern requires a leading letter, so a code starting
with a digit cannot be listed in `tests:` (it is in
`components/api-server/test/reg-2core-seq.test.js` on master). Step 2
(the tag name) is left.

Release applied 2026-12-03: open-pryv.io 2.0.0-rc.98 is tagged on
`195e7bbd` (release branch off master `689a7537`, which holds `62490fe1`,
`3941b0b2` and `8fcf9bbd`). "(not yet released at this walk)" and "(not yet
released at this note's update)" removed after "2.0.0-rc.98" / "rc.98" in
`soc2.CC6.3`, `gdpr.Art.7` and the `oauth-control-levels` primitive. Every
code of the last column is in the tag's test files (`npm run validate`
against the tag's tree; `2C85` checked by search, in
`reg-2core-seq.test.js`). Nothing of this walk is pending.

### OAuth review: separation of duties covers the delegates of team members (open-pryv.io 2.0.0-rc.98, tag on `195e7bbd`, released 2026-12-03; rows walked 2026-12-02 on branch `fix/oauth-review-delegate-of-member`)

**Where the work lives.** open-pryv.io branch
`fix/oauth-review-delegate-of-member` (commits `676788de` rule,
`f832cdca` review fixes), not merged at this walk, to ship in
2.0.0-rc.98 (version name unconfirmed), after the team-member walk
above. Code: `components/api-server/src/methods/helpers/reviewConflict.ts`
(after the memberships, the active delegates of each member whose account
is on the owner's home core; reasons `delegate-of-member` and
`member-delegation-unverified`), `components/delegation/src/store.ts`
(the review rule reads only `active` delegation records, so invited and
stale records no longer fill the read limit of 1000). Public evidence
once merged: CHANGELOG-v2 entry "OAuth review: a delegate of a team
member no longer reviews the group's applications", the server's
`docs/oauth2.md` § 3d and § 3e, the CMC README paragraph "Account
delegation and relationship credentials", the developer site's "Review
apps and publishers" and "Account delegation" (when the delegate is
removed) and the Admin API reference.

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Every sentence added names its release with the rc.98
sentence of the team-member walk ("from the same release"), so the
release step of that walk covers it. The test codes stay in prose until
the merge (the validator resolves `tests:` against the default branch).

What changed (hardening of the team-member rule, which listed a delegate
of a member as a documented limit): an administrator session whose
account is an active delegate of an account holding an active membership
of the owner (or of the publisher), the member's account being on the
owner's home core, is refused the same acts (`403
review-conflict-of-interest`, `data.reason` `delegate-of-member`);
`suspend` stays open; a detached delegate acts again; invited and stale
delegations, and an expired membership, do not count `[ASEP10]`,
`[RCON15]`. A member's active delegate recorded without its account id
that the owner's core cannot tell apart from the administrator, or a
member with 1000 active delegation records or more, is refused as
`member-delegation-unverified` `[RCON16]`; invited and stale records do
not fill the read limit `[ASEP12]`; a failed lookup
refuses the act (`503 review-conflict-unavailable`) `[RCON17]`,
`[ASEP11]`; the answer's `data` names no member `[RCON18]`. The owner's
reason order changed: a record naming the administrator answers
`delegate-of-owner` also after a record that cannot be told apart, or in
a list at the read limit `[RCON19]`; members are read once each, the
owner itself never `[RCON20]`. Residuals stated in the rows and the
server guide: a delegate of a member whose account is on another core
(its delegation records are not on the owner's core) `[ASEP11]`; a
former delegate of a member that kept the membership's endpoint, since
detaching a delegate does not revoke the relationship credentials it
already read from the account's inbox (the account rotates them by
ending the relationship and creating it again); one level only.
Nothing changes for delegate tokens.

| Scope | Ref | What changed | Tests added at this walk | To add at the merge |
|---|---|---|---|---|
| soc2 | CC6.3 | detail: separation of duties also covers the active delegates of members on the owner's home core (rc.98), both reasons, fail closed, active records only; "Not covered" adds the remote member's delegate and the former delegate keeping the membership's endpoint | none | `ASEP10`, `ASEP11`, `ASEP12`, `RCON15`, `RCON16`, `RCON17`, `RCON18`, `RCON19`, `RCON20` |
| gdpr | Art.7 | "Who vouches for the app": review separation also for an account one of whose members the administrator is a delegate of (rc.98) | none | `ASEP10` |

Also updated: `docs/pryv-primitives.md` `oauth-control-levels` (Review
bullet: the delegate-of-member relation, rc.98, not yet released).

Walked without change:
- `iso-27001.A.8.2`, `iso-27001.A.5.15`, `iso-27001.A.5.18`,
  `soc2.CC6.1`, `soc2.CC6.2`, `hipaa-security.164.308(a)(4)(ii)(C)`: as
  in the team-member walk, the review separation is held by
  `soc2.CC6.3`.
- `gdpr.Art.32`, `hipaa-security.164.312(a)(1)`: what a delegated session
  may read or do is unchanged; only who may review is narrowed. The
  relationship credentials a delegate already read are documented, not
  changed.
- `hipaa-security.164.312(b)`, `iso-27001.A.8.15`: refusals are recorded
  in the platform trail as for the other reasons (`conflict` names the
  reason); no new audit action.

Section B: B.1 no new API method and no new error id (two new
`data.reason` values of `review-conflict-of-interest`); B.11 no new
config key. B.2 to B.10: none.

At release:
1. **Merge.** When `fix/oauth-review-delegate-of-member` merges to
   open-pryv.io master, record the merge SHA here, add the codes of the
   last column to the rows' `tests:`, and run `npm run validate`. If the
   merge changes the contract (reasons, which members are read, the
   fail-closed answers), re-walk the paragraphs.
2. **rc.98 release.** Covered by step 2 of the team-member walk above (the
   sentences added here say "from the same release"); check that every
   code of the last column is in the tag's test files.
3. **Withdrawn before release.** If the change does not ship, remove the
   delegate-of-member sentences from the rows and the primitive, and put
   "a delegate of a member" back in the `soc2.CC6.3` "Not covered" list.

Merge applied 2026-12-02: `676788de` and `f832cdca` are on open-pryv.io
master as walked (no rebase), contract unchanged. `ASEP10` to `ASEP12`
and `RCON15` to `RCON20` joined `soc2.CC6.3` `tests:`, `ASEP10`
`gdpr.Art.7` `tests:`. Step 2 (the tag name, through the team-member
walk) is left.

Release applied 2026-12-03 through the team-member walk above:
`676788de` and `f832cdca` are in the 2.0.0-rc.98 tag (`195e7bbd`), every
code of the last column is in the tag's test files. Nothing of this walk
is pending.

### `PLATFORM-TRAIL-RETENTION` (SHIPPED in open-pryv.io 2.0.0-rc.99, tag on `896d4a86`, released 2026-12-04; 6 chips added 2026-12-03 and discharged at the release, rows walked 2026-12-03)

**Where the work lives.** open-pryv.io branch `feat/platform-trail-retention`
(phase 1: the setting, the pass, the export), not merged at this walk, to
ship in 2.0.0-rc.99 (version name unconfirmed). Code:
`config/default-config.yml` (`audit.platformTrail.retentionDays: null`),
`config/plugins/config-validation.js` and `bin/check-config.js` (refusals
and advisories), `components/audit/src/platformTrailRetention.ts` (the
setting), `components/api-server/src/methods/helpers/platformTrailPrune.ts`
(the pass, chained in `autoDeletionSweep.ts` after the managed-storage
retention pass), `storages/interfaces/auditStorage/UserAuditDatabase.ts`
(optional `pruneRange` / `pruneThrough`, a contiguous oldest prefix only)
with both engines, `components/audit/src/platformTrailExport.ts` and
`bin/admin.js` (`audit export`), method ids `admin.platformTrail.pruned` and
`admin.cli.trail.exported` in `components/audit/src/apiMethods/adminAudit.ts`
(group `admin-acts`). Public evidence once merged: CHANGELOG-v2 entry
"Platform trail: retention (off by default) and export", INSTALL.md
"Platform trail: retention and export", the developer site's
"Administration audit trail" (sections "Retention" and "Export it", on
dev-site2 branch `docs/platform-trail-retention`). Proposal:
`proposals/platform-trail-retention.md`; backlog
`COMPLIANCE-PLATFORM-TRAIL-RETENTION`. Public issue:
https://github.com/pryv/open-pryv.io/issues/179; every chip's
`tracking_url` is its v2 board card
(https://github.com/orgs/pryv/projects/5?pane=issue&itemId=327450157&issue=pryv%7Copen-pryv.io%7C179).

What changes for the implementer: each core's platform trail, kept with no
period since 2.0.0-rc.92, gets an opt-in retention,
`audit.platformTrail.retentionDays` (per core, configuration files only,
refused by the platform configuration; `null` keeps, else 30 to 36500
days; boot refuses `0` and anything outside the range, warns under 365 and
when public calls are kept with no period) `[PTRC1]`..`[PTRC5]`. A daily
pass per core removes the oldest records past the period (at most 50,000
per pass), after writing `admin.platformTrail.pruned` in the trail (period,
cut-off, count, first and last record; `exportRef` and `anchor` reserved);
no record written, nothing removed; accounts' own trails untouched
`[PTRT1]`..`[PTRT9]`. `bin/admin.js audit export` archives the trail or a
time range as JSON Lines with a SHA-256 manifest, recorded in the trail as
`admin.cli.trail.exported` (never the path), refused when that record
cannot be written `[PTRE1]`..`[PTRE8]`. Engine contract (prefix only,
both engines): `[ATRP1]`..`[ATRP6]`. The docs recommend 2190 days (six
years) for a HIPAA-regulated core or when unsure, 1095 otherwise, a written
reason under 365; no figure is given for GDPR alone.

**Chips added 2026-12-03** (detail paragraphs marked "Planned" and "not yet
released at this walk"; no tier shift; no `tests:`, `config_keys:` or
`docs:` added, since nothing is on open-pryv.io master; `reviewed_at`
unchanged):

| Scope | Ref | Kind | Impact | What will change |
|---|---|---|---|---|
| iso-27001 | A.8.15 | feature | medium | retention per your logging policy becomes a per-core setting; each removal recorded in the trail before the cut; export with a witnessed SHA-256 |
| hipaa-security | 164.312(b) | feature | low | the mechanism is unchanged; pruning opt-in and recorded |
| hipaa-security | 164.316(b)(2)(i) | feature | medium | default keep, floor 30 days, warning under 365, docs recommend 2190; export for a six-year archive |
| gdpr | Art.5 | feature | medium | §1(e): the platform trail joins the configurable retentions (default keep, by choice) |
| gdpr | Art.25 | feature | low | by default: keep, with advisories (public calls kept with no period; under 365 days) |
| gdpr | Art.30 | feature | low | the register entry of the platform trail names a configured period and a recorded export |

| Scope | Ref | What changed | Tests added at this walk | To add at the merge |
|---|---|---|---|---|
| iso-27001 | A.8.15 | detail: "no retention period" sentence points to the planned setting; new "Planned: platform trail retention and export" paragraph (what is yours: period, archive, tamper evidence until chaining) | none | `PTRC1`..`PTRC4`, `PTRT1`..`PTRT9`, `PTRE1`..`PTRE8`; config key `audit.platformTrail.retentionDays` |
| hipaa-security | 164.312(b) | detail: platform trail paragraph names the planned opt-in retention, record-first rule and export | none | `PTRT2`, `PTRT4`, `PTRT5`, `PTRE6`; config key `audit.platformTrail.retentionDays` |
| hipaa-security | 164.316(b)(2)(i) | new "Planned: retention of the platform trail" paragraph (2190 recommended, archive by export, the covered entity's reading) | none | `PTRC1`, `PTRC4`, `PTRT3`, `PTRT4`, `PTRT5`, `PTRE2`, `PTRE6`; config key `audit.platformTrail.retentionDays`; docs `customer-resources/admin-audit.md` |
| gdpr | Art.5 | §1(e): "Planned, a fourth" built-in retention (the platform trail), default keep by choice, exports under the same period | none | `PTRT2`, `PTRT3`, `PTRC2`; config key `audit.platformTrail.retentionDays`; docs `customer-resources/admin-audit.md` |
| gdpr | Art.25 | by-default checklist: the trail's default is not a storage limit, by choice; the advisories | none | `PTRC2`; config key `audit.platformTrail.retentionDays`; docs `customer-resources/admin-audit.md` |
| gdpr | Art.30 | register entry of the platform trail: retention and export as planned; write the period, list the exports | none | `PTRT3`, `PTRE1`, `PTRE6`; config key `audit.platformTrail.retentionDays` |

`ATRP1`..`ATRP6` stay in prose at the merge too: they live in
`storages/interfaces/auditStorage/conformance/`, outside the validator's
test glob. Also updated: `docs/pryv-primitives.md` (`platform-administrators`,
"Platform trail" bullet: rc.99, not yet released at this note's update) and
`context/data-retention-operator-owned.md` ("What Pryv ships": audit trails
have no retention, with the planned platform-trail exception and what stays
the operator's).

**Phase 2 walked 2026-12-03** (open-pryv.io branch
`feat/platform-trail-retention-p2`, merged on master `1f8d4417`, rides the
same release as phase 1; no new chip, no tier shift): the opt-in watermark
`audit.platformTrail.pruneOnlyExported` (per core, files only, default
`false`) `[PTRC7]`..`[PTRC9]`, `[PTRW1]`..`[PTRW7]`, and the removal by hand
`bin/admin.js audit prune` `[PTRP1]`..`[PTRP8]`, `[PTRT15]`, `[PTRT16]`,
strict dates `[PTRE12]`.

| Scope | Ref | What changed | To add at the merge |
|---|---|---|---|
| iso-27001 | A.8.15 | the "Planned" paragraph names the watermark, the removal by hand and what a shell user can do with it | `PTRW1`, `PTRW2`, `PTRW4`, `PTRW5`, `PTRP2`, `PTRP4`; config key `audit.platformTrail.pruneOnlyExported` |
| hipaa-security | 164.312(b) | same, one sentence: removal by hand recorded first, 30-day floor | `PTRP2`, `PTRP4` |
| hipaa-security | 164.316(b)(2)(i) | "the server does not check that an export was made" becomes "unless `pruneOnlyExported`"; the removal by hand | `PTRW1`, `PTRW4`, `PTRP2`; config key `audit.platformTrail.pruneOnlyExported` |
| gdpr | Art.5, Art.25, Art.30 | unchanged: the period, the defaults and the register entry are those of phase 1 | none |

Walked without a chip:
- `gdpr.Art.17`: erased accounts stay named in the trail by id and keyed
  hash, kept as security evidence; a period now bounds that, through
  `gdpr.Art.5` §1(e). The Art.17(3) basis statement is unchanged.
- `gdpr.Art.32`, `hipaa-security.164.312(c)(1)`: integrity of the online
  trail is unchanged (no chain yet; the audit-log chaining chips stand);
  the removal record and the export digest are evidence, not protection.
- `soc2` rows (the two that name the platform trail cite it only as
  where acts are recorded, no retention claim), `iso-27701`, `swiss-nlpd`:
  no row names the trail's retention; nothing to change. `soc2.P4.2`
  covers customers' personal information, not the operator's security
  log.

Section B: B.11 (new security-relevant config key, walk entry of
2026-12-03 there); B.1 no new API method (two new audit method ids,
`admin.platformTrail.pruned` and `admin.cli.trail.exported`, both in
`admin-acts`); B.3, B.4 none (no new engine, no new primitive; the
storage interface gains optional methods both engines implement). B.2,
B.5 to B.10: none.

At release:
1. **Merge.** When `feat/platform-trail-retention` merges to open-pryv.io
   master, record the merge SHA here, add the codes and the config key of
   the last column to the rows' `tests:` and `config_keys:` (and the docs
   page where listed), and run `npm run validate`. If the merge changes the
   contract (range, default, record-first rule, export format), re-walk the
   paragraphs.
2. **rc.99 release.** Discharge the six chips; rewrite each "Planned"
   paragraph as shipped with the tagged version (rows, primitive, context
   note); set the proposal's status to shipped; check that every code of
   the last column is in the tag's test files.
3. **Withdrawn before release.** If the change does not ship, remove the
   chips, the "Planned" paragraphs and the primitive and context
   sentences; the rc.92 text stands on its own.

Applied 2026-12-04, **released in 2.0.0-rc.99** (tag on `896d4a86`):
1. **Merge.** Phase 1 on open-pryv.io master up to `6bd4584e`, phase 2 up
   to `1f8d4417`, both in the tag; the contract is the one walked above
   (the removal record also says what started it, `result.trigger`; `<when>`
   is read strictly). The codes and config keys of both tables joined the
   rows' `tests:` and `config_keys:`, and `customer-resources/admin-audit.md`
   their `docs:` where listed. `ATRP1`..`ATRP6` stay in prose.
2. **rc.99 release.** The six chips are discharged (removed from
   `iso-27001.A.8.15`, `hipaa-security.164.312(b)`, `164.316(b)(2)(i)`,
   `gdpr.Art.5`, `Art.25`, `Art.30`); each "Planned" paragraph is rewritten
   as shipped in 2.0.0-rc.99, and so are the `platform-administrators`
   primitive and `context/data-retention-operator-owned.md`;
   `proposals/platform-trail-retention.md` says shipped. Every code of the
   last columns is in the tag's test files. What is left of the proposal:
   the chaining residual (the `AUDIT-LOG-CHAINING` chips stand) and the
   `exportRef` of a removal several exports cover.

### Account limits, updated accesses in consents, closed deployments, versioned scope updates (open-pryv.io 2.0.0-rc.100, tag on `e557689a`, released 2026-12-04; rows walked 2026-12-03)

**Where the work lives.** Five open-pryv.io changes to ship in 2.0.0-rc.100:
- **Account limits** (merged on master `ad471bb2`):
  `components/business/src/limits/accountLimits.ts`,
  `components/api-server/src/methods/helpers/accountLimits.ts`,
  `accountQuotas.ts`, `limitsReport.ts`, `components/oauth2/src/routes/accept.ts`,
  `bin/admin.js` (`limits report`), `storages/interfaces/baseStorage` version 3.
- **Versioned access ids in consents** (merged on master `08401ce4`, High):
  `components/business/src/accesses/refs.ts`, `components/cmc/src/handleRevoke.ts`,
  `handleSystem.ts`, `memberSweep.ts`, `peerAccessDelete.ts`,
  `components/delegation/src/detach.ts`.
- **Small fixes and reserved route names** (merged on master `2a648f14`).
- **CMC names, allowed peer hosts, peers audit** (branch `feat/cmc-names-peers`,
  merge `75f08e4d`): `components/business/src/outbound/peerAllowList.ts`,
  `components/cmc/src/slug.ts`,
  `components/api-server/src/methods/helpers/cmcPeersAudit.ts`, `bin/admin.js`
  (`cmc audit-peers`).
- **CMC follow-ups** (branch `fix/cmc-followups`, merge `aecfef5a`):
  `components/cmc/src/mallAccessesAdapter.ts`, `handleSystem.ts`, `validators.ts`,
  `components/api-server/src/methods/accesses.ts`, `components/oauth2/src/offerResolver.ts`.

Public evidence: the `## Unreleased` sections of CHANGELOG-v2 ("Size limits on
stored fields...", "Fix (CMC, delegation): an access updated since...", "CMC scope
updates version the access", "`accesses.update`: two updates of one version",
"Consent offers and links", "accounts and platforms whose name holds `--`",
"`cmc.allowedPeerHosts`...", "`node bin/admin.js cmc audit-peers`").

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left unchanged.
Every sentence added says "2.0.0-rc.100" with its merge and "not released at this
walk" (rows) or "not released at this note's update" (context notes). The test codes
stay in prose and the config keys out of `config_keys:` until the release step.

| Scope | Ref | What changed | To add to `tests:` at the release |
|---|---|---|---|
| gdpr | Art.7 | withdrawal of an updated consent (defect from 2.0.0-rc.10 disclosed); scope updates versioned, and narrowing what was made through the grant; keep list by current id | `CSER1`, `CSER2`, `CSER3`, `CSER4`, `CSER6`, `CSER8`, `CSER10`, `CSERG1`, `CSERG4`, `CSERG6`, `CSERD1`, `CSERD2`, `DDK11`, `DDK12` |
| gdpr | Art.32 | guarded offer read; closed deployments and the peers audit | `OFRR1`, `OFRR2`, `OFRR3`, `CAPH1`, `CAPH2`, `CAPH5`, `CAPHD`, `CAPHF`, `CAPHG`, `CAPHI`, `CAPHJ`, `CAPHK`, `CMAP2`, `CMAP4`, `CMAP6` |
| gdpr | Art.44 | limiting the recipient platforms (a technical restriction, not a legal basis) | `CAPHB`, `CAPHD`, `CAPHE`, `CAPHF`, `CMAP4` |
| hipaa-security | 164.308(a)(1)(ii)(D) | operator reports: peers audit (recorded in the trail), limits report (not recorded) | `CMAP2`, `CMAP7`, `CMAP8`, `LRPT1` |
| hipaa-security | 164.308(a)(3)(ii)(C) | narrowed memberships swept (defect from 2.0.0-rc.53 disclosed); updated member accesses deleted | `CSERG1`, `CSERG2`, `CSERG3`, `CSERG4`, `CSERG5`, `CSERP1`, `CSERP3` |
| hipaa-security | 164.312(a)(1) | keep list by current id | `CSERD1`, `CSERD2`, `DDK11`, `DDK12` |
| hipaa-security | 164.312(e)(1) | guarded offer read; allowed peer hosts | `OFRR1`, `CAPH9`, `CAPHD`, `CAPHF` |
| iso-27001 | A.5.15 | keep list by current id (the delegation paragraph) | `CSERD1`, `CSERD2` |
| iso-27001 | A.5.18 | narrowed memberships | `CSERG2`, `CSERG5` |
| iso-27001 | A.6.5 | updated member accesses deleted at offboarding | `CSERG3`, `CSERP3` |
| iso-27001 | A.8.6 | size limits, quotas, report, boot check | `FSZE1`, `FSZE4`, `FSZE7`, `FSZS1`, `FSZS2`, `FSZS3`, `FSZS4`, `FSZS6`, `FSZS7`, `QTAE2`, `QTAE7`, `QTAE8`, `QTAE10`, `QTAX2`, `QTAX3`, `QTAX5`, `QTAX6`, `LRPT1`, `LRPT2`, `LRPT3`, `CKLM1`, `CKLM2` |
| iso-27001 | A.8.20 | which platforms are exchanged with; guarded offer read | `CAPH3`, `CAPH5`, `CAPH6`, `CAPH9`, `CAPHA`, `CAPHD`, `CAPHP`, `OFRR1` |
| iso-27701 | A.7.3.4 | withdrawal and modification of an updated consent | `CSER1`, `CSER2`, `CSER6` |
| soc2 | CC6.3 | modification and removal of cross-account access | `CSER1`, `CSER6`, `CSER9`, `CSER11`, `CSERG2`, `CSERG6`, `ACVR1` |
| soc2 | CC6.6 | guarded offer read; allowed peer hosts | `OFRR1`, `CAPHD`, `CAPHE`, `CAPHF` |

Also updated: `context/rate-limiting-and-dos-protection.md` (sizes, quotas, report,
boot check; the quotas and the data protection rights),
`context/cmc-consent-primitives.md` (naming an updated access; a **correction**: the
note said every scope update is a version of the access, true from 2.0.0-rc.100 only;
new section "Closed deployments"), `context/access-versioning.md` (same correction;
updates written whole), `context/delegation-model.md` (keep list).

Walked without change:
- **Rights of the person** (`gdpr.Art.15`, `Art.17`, `Art.20`, `ccpa.1798.110`,
  `pipeda.Principle.4.9`): quotas and size limits refuse creations only; no read,
  export or erasure path changes. The client-side restore of `@pryv/account-backup`
  writes through the API and meets both: a portability *import* limit, noted on the
  developer site and in that package's README, not a claim of a row
  (`context/account-backup-coverage.md` describes the export).
- **`gdpr.Art.8`** (guardian reclaim) and **`hipaa-privacy.164.502(g)`**: the keep
  list sentence stays true (a list naming anything else is refused whole); the rule
  of the current id is on `gdpr.Art.7`.
- **`hipaa-privacy.164.522`**, **`gdpr.Art.18`**, **`Art.21`**, **`ccpa.1798.120`**:
  they rest on `accesses.update` / `accesses.delete`, versioned and unaffected.
- **`gdpr.Art.46`**: `clientData.transfer_basis` unchanged; the allow list is on Art.44.
- **Identity assurance of counterparties** (`cmc.trustedPeers`, the endpoint check of
  an earlier change): its own walk; this one only adds the audit of what was recorded
  before it and the allow list.
- **Audit rows** (`hipaa-security.164.312(b)`, `iso-27001.A.8.15`): one new
  platform-trail id of the `admin-acts` group; a versioned scope update keeps the
  `accesses.changed` record it already had. No row lists the `admin.cli.*` ids.
- **Incident rows** (`gdpr.Art.33`, `hipaa-breach`): what happened on a deployment
  that could not withdraw is its operator's to assess; no row claims otherwise.
- **Usernames** (`2a648f14`, reserved route names, host comparison): no row states
  them.

Section B:
- **B.1**: no new method. Changed: `accesses.update` (a concurrent second update is
  refused), `account.get` (`quotas`), `delegations.detachDelegate` (keep ids),
  `events.create` / `events.update` / attachments, `streams.*`, `accesses.create` /
  `checkApp`, `profile.update*` (size limits, quotas), `consent/scope-update-cmc`
  (`accessRef`). New audit method id `admin.cli.cmc.peersAudited`. New error id
  `quota-exceeded`; new failure id `cmc-peer-host-not-allowed`; `stale-access-id` now
  emitted.
- **B.8** (gates on consent triggers): the revoke gate judges the access whatever the
  serial; no token writes in `:_cmc:_internal`; `requesterMeta` and
  `consent/invalidate-link-cmc` are bounded and validated when written; a
  client-written `applied` / `accessRef` is dropped. Token classes unchanged.
- **B.9** (OAuth2): consent on a full account `403 access_denied`,
  `reason: "quota-exceeded"`, before anything is written or withdrawn `[OEQT]`,
  `[OEQU]`, `[OPSQ1]`..`[OPSQ3]`; the offer read is guarded; an offer on an excluded
  host is `invalid_scope`.
- **B.11** (config keys): `limits.account.maxEvents`, `maxAttachmentBytes`,
  `maxAccesses` (0), `limits.fields.maxClientDataBytes`, `maxDescriptionBytes`,
  `limits.accesses.maxPermissions`, `limits.events.maxAttachments`, `maxContentBytes`
  (same on every core; **availability**): `iso-27001.A.8.6`, `A.8.21`.
  `cmc.allowedPeerHosts` (per platform, files; **security-relevant**): `gdpr.Art.32`,
  `Art.44`, `hipaa-security.164.312(e)(1)`, `iso-27001.A.8.20`, `soc2.CC6.6`. The boot
  refuses an invalid `limits.*` value and an `allowedPeerHosts` that is no list.
- **B.3**: `baseStorage` interface version 3 (a custom engine declaring 2 is refused).
- **B.2, B.4 to B.7, B.10**: none.
No response header changes; no platform DB row; backups unchanged.

At release:
1. **Merges.** Replace `75f08e4d` and `aecfef5a` with the master SHAs (`git grep
   '@@SHA-'` must then find nothing). If a merge changes a contract (ids, defaults,
   which version a scope update or a keep list must name, what an excluded host may
   still do), re-walk its sentences. Other walks waiting (`walk/delegation-invite-bounds`,
   `walk/platform-trail-retention`, `walk/email-proof-verify-code-slug-introspection`)
   are merged before or after, in any order; the end of Section A of this file and
   the end of `iso-27001.A.8.6` may conflict (keep both texts; the "same release" of
   each paragraph names the paragraph before it, so keep each block whole).
2. **Release.** Remove "not released at this walk" and "not released at this note's
   update" (the words may be split by line breaks) and keep the version; add the codes
   of the last column to the rows' `tests:`; add to `config_keys:` the eight `limits.*`
   keys on `iso-27001.A.8.6` (and the four size keys on `A.8.21`, which lists
   `limits.*` keys too), `cmc.allowedPeerHosts` on the five rows above. Check the
   developer site pages the release adds (rate limiting "Stored sizes and account
   quotas", cross-account messaging "Closed deployments"). Run `npm run validate`
   against the tag's tree, rename this heading with the tag and its date.
3. **Codes to check then**: `OFRR*`, `CSERG6`, `CSER6` to `CSER12`, `ACVR1`, `MAAV*`,
   `HSVR*`, `RQSU1` (follow-ups) and `CAPH*`, `CMAP*`, `SLGE*` (names and peers) were
   read on their branches.
4. **Split or withdrawn.** The changes are independent except that the keep list rule
   and the sentences of `gdpr.Art.7` on scope updates rest on both `08401ce4` and
   `aecfef5a`: a change withdrawn is removed with its sentences and its codes.

Applied 2026-12-04, all five changes **released in 2.0.0-rc.100** (tag on
`e557689a`):
1. **Merges.** `ad471bb2`, `08401ce4`, `2a648f14`, `75f08e4d` and `aecfef5a` are
   open-pryv.io master SHAs, all in the tag; no `@@SHA-` placeholder is left. None
   was withdrawn or split.
2. **Release.** "Not released at this walk" and "not released at this note's
   update" are removed from the rows and the four context notes, the version kept.
   The codes of the last column joined the rows' `tests:` (every one is in the tag's
   test files; `gdpr.Art.44` gets its first `tests:` line). The eight `limits.*`
   keys joined the `config_keys:` of `iso-27001.A.8.6`; on `A.8.21` the size keys
   of "Sizes of stored fields" in `context/rate-limiting-and-dos-protection.md`
   (`limits.events.maxContentBytes`, `limits.fields.maxClientDataBytes`,
   `maxDescriptionBytes`, `limits.accesses.maxPermissions`,
   `limits.events.maxAttachments`: five, the step said four); `cmc.allowedPeerHosts`
   on `gdpr.Art.32`, `Art.44` (its first `config_keys:` line),
   `hipaa-security.164.312(e)(1)`, `iso-27001.A.8.20` and `soc2.CC6.6`. Every key is
   in the tag's `config/default-config.yml`. The developer site pages ("Stored sizes
   and account quotas", "Closed deployments") are on the dev-site2 default branch
   with the rc.100 change log.
3. **Codes checked.** Every `OFRR*`, `CSER*`, `ACVR1`, `MAAV*`, `HSVR*`, `RQSU1`,
   `CAPH*`, `CMAP*` and `SLGE*` code the matrix cites is in the tag's test files.

### Webhook and notification scopes, delegate webhooks, lookups by email and external id, accept timing (open-pryv.io 2.0.0-rc.100, tag on `e557689a`, released 2026-12-04; rows walked 2026-12-04)

**Where the work lives.** open-pryv.io master, all merged, to ship in
2.0.0-rc.100 with the block above: the accept through an invite link
answered once handled (`e6636c6a`, with `edca08a0`, `83c69d49`), the
review of the methods' doc comments and its fixes (`c0b31a3e` to
`9e8c82a9`), the CMC member sweep in-process (`7e16ad4b`) and the
streams cache fix (`c9f9d5b0`, with `01ad176d`). Code:
`components/api-server/src/methods/webhooks.ts`,
`methods/helpers/scopeQueryUtils.ts`, `webhookScopes.ts`,
`components/api-server/src/methods/auth/register.ts`,
`methods/externalIds.ts`, `routes/reg/extIdLookupBudget.ts`,
`components/cmc/src/` (accept handling, in-process transport). Public
evidence: CHANGELOG-v2 `## Unreleased`, "Fixes found while checking the
methods' doc comments", "Review fixes and decisions on the methods
(2026-12-04)", "CMC: an accept through an invite link is answered once
handled", "Fix: concurrent stream creates under a just-created parent".

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Rows say "2.0.0-rc.100" with the master SHA and "not released
at this walk"; context notes and the primitives say "not released at this
note's update". Test codes stay in prose until the release step.

| Scope | Ref | What changed | To add to `tests:` at the release |
|---|---|---|---|
| soc2 | CC6.6 | a delegate changes only the webhooks it created (update, delete, test, as rotation already) | `ADCR12`, `DPRN3` |
| gdpr | Art.7 | §3: a redelivered accept meeting its own consumed link keeps its unpaired grant and retries | `CSA48` |
| hipaa-security | 164.312(b) | `auth.cores` by email answers a core URL only (it named the account on a single cleartext core) | `ELAC2`, `MC02C` |
| iso-27001 | A.8.21 | external-id probe budget: any transport, per account, lookup refused in a batch; shared address and burst | `XIDLU4`, `XIDLU5`, `XIDLU6` |

Also updated: `context/webhooks-signal-only.md` (internal streams refused
in scopes, `400` for invalid conditions, rescope keeps scopes on a passing
failure; the delegate rule), `context/delegation-model.md` (the owner's
webhooks), `context/cmc-consent-primitives.md` (accept answered once
handled, awaiting pairing, in-process notices),
`context/rate-limiting-and-dos-protection.md` (external-id budget),
`context/code-security-review-2026.md` (two disclosures: scopes could name
internal streams, `events.getOne` answered a deletion record to any token
until this release), `docs/pryv-primitives.md` (`external-id-index`:
budget and release notice; `webhooks`: scopes and delegates).

Walked without change:
- **`events.getOne` on a deletion record** (`19685a66`, `[EGDR1]`,
  `[EGDR2]`): no row states who reads a deletion record by id; the
  disclosure is in `context/code-security-review-2026.md`.
- **Mails to an address another account holds** (external-id release
  notice `b43de587` `[XIDAR8]`, OAuth review decision `fec94b99`
  `[ADRV10]`): `gdpr.Art.32` and the notice rows describe the mails, not
  this guard; the primitive carries the release notice.
- **`accesses.getOne` history rows** (`37e3ed60`, `[ADCR13]`): the rows on
  URL credentials in `clientData` (rc.90) state the rule for the access's
  own read; the history now follows it.
- **`events.get` merged reads** (`f9ab7caf`, `1285c582`, `b86655b2`), the
  streams cache (`01ad176d`, `[SEP8]`), concurrent stream creates: no row
  states them; no API change.
- **Consent rows on the invite link** (`gdpr.Art.7` §2, `hipaa-security.164.312(d)`):
  who may accept and the single use are unchanged; only when `consumed`
  reads changed (a display lag, a second accepter was refused before too).
- **Rights of the person, audit rows**: no read, export, erasure or audit
  path changes.

Section B:
- **B.1**: no new method. Behaviour changes: `webhooks.create` /
  `webhooks.update` (scope refusals `400`, internal streams refused),
  socket.io `subscribe` (same), `webhooks.update` / `.delete` / `.test`
  (delegate `403`), `events.getOne` (deletion record `404` to a partial
  reader), `auth.cores` by email (a core URL only),
  `account.externalIds.claim` / `.replace` (per account budget, any
  transport), `auth.extIdCores` (refused in a batch or over socket.io).
  New CMC failure reason `cmc-handler-accept-awaiting-pairing`
  (retryable). No new error id, no new audit method id.
- **B.8** (gates on consent triggers): token classes unchanged; the
  accept delivered through an invite link is handled before it is
  answered (no wire change; an accept the requester refuses is still
  answered `201`).
- **B.11**: no new config key, no response header, no platform DB row;
  backups unchanged.
- **B.2 to B.7, B.9, B.10**: none.

At release:
1. Remove "not released at this walk" / "not released at this note's
   update" from the sentences of this block, keep the version; add the
   codes of the last column to the rows' `tests:`. Check the developer site
   pages the release adds (webhooks "Delegates", account delegation
   "Webhooks of the controlled account", cross-account messaging "When the
   accept reads `completed`").
2. Run `npm run validate` against the tag's tree.
3. **Withdrawn before release.** A change withdrawn is removed with its
   sentences and its codes; the changes are independent.

Applied 2026-12-04, **released in 2.0.0-rc.100** (tag on `e557689a`; master
up to `c9f9d5b0` is in the tag, nothing withdrawn): the release wording is
removed from the rows, the context notes and the primitives; the codes of the
last column joined the rows' `tests:` (all in the tag's test files, as are the
codes cited in prose: `EGDR*`, `XIDAR8`, `ADRV10`, `ADCR13`, `SEP8`). The
developer site pages (webhooks "Delegates", account delegation "Webhooks of
the controlled account", cross-account messaging "When the accept reads
`completed`") are on the dev-site2 default branch with the rc.100 change log.

### Sign-in pages and portal address in the platform store, mail templates that carry a one-time secret, legacy collector tokens (open-pryv.io 2.0.0-rc.100, tag on `e557689a`, released 2026-12-04; rows walked 2026-12-04)

**Where the work lives.** open-pryv.io master, all merged, to ship in
2.0.0-rc.100 with the two blocks above:
- **Platform configuration keys** (master `52bc2a19`, `19028696`, tests
  `a32d8cee`): `components/business/src/platformConfig/schema.ts` (thirteen
  keys, `ownerOnly`, `portalOrigin`), `index.ts` (seed),
  `components/api-server/src/methods/systemPlatformConfig.ts` (lockout guard,
  `system.platformConfig.seed`), `routes/system-admin-config.ts`,
  `components/audit/src/apiMethods/platformConfig.ts`,
  `config/lockdown-profiles/gitops.yml`.
- **Mail templates that carry a one-time secret** (merge `8dcffb33` in
  `19028696`; templated addresses `cc57f95f`, `2dd8483f`, `e4d9e18c`):
  `components/mail/src/templateSecrets.ts`,
  `components/business/src/emails/sensitiveTemplates.ts`,
  `components/api-server/src/routes/system.ts` (mail routes),
  `bin/mail.js` (`templates validate`), `bin/migrate-platform.js`,
  `config/plugins/config-validation.js` (`services.email.templateLinkHosts`).
- **Legacy collector tokens** (merge `81f49a1c`) and **version rows of the
  CMC records** (merge `3a2e3571`): `bin/cmc-scrub-credentials.js`,
  `components/cmc/src/legacyCollectorScrub.ts`, `legacyCollectorRun.ts`.

Public evidence: CHANGELOG-v2 `## Unreleased`, "Platform configuration:
sign-in pages, allow-lists and the portal's address in the platform store",
"Mail templates that carry a one-time secret (BREAKING, Security)",
"Operator tool: tokens left in legacy collector records (security)",
"Operator tool: version rows and deleted CMC records (security)".

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Rows say "2.0.0-rc.100" with the master SHA and "not released at
this walk"; the context note and the primitives say "not released at this
note's update". Test codes stay in prose and the keys out of `config_keys:`
until the release step.

| Scope | Ref | What changed | To add to `tests:` at the release |
|---|---|---|---|
| iso-27001 | A.8.2 | `config:security` and a second factor for the sign-in, consent and portal keys and for the secret mail templates; lockout guard | `PCX9`, `PLCSA`, `PLCS7`, `PCB2`, `MA61`, `MA64`, `PCXA`, `PCXF` |
| iso-27001 | A.8.5 | the secrets of the mails: owner-only templates, placement and host rules, templated addresses, stored rows replaced; the defect disclosed | `MA61`, `MA62`, `MA63`, `MA64`, `MA65`, `MA70`, `MA72`, `MTPA1`, `MTPA4`, `MTPR1`, `MTPR2`, `MTPR3`, `MTPR4`, `MTPR5`, `MTPT1`, `MTPT2`, `MTPT3`, `MTPT4`, `MTPT6`, `MTRB`, `MTRE`, `MTRF`, `MTRG`, `PCXG`, `MCL12`, `MCL13`, `MSD7`, `CKLH1`, `EMFLA` |
| iso-27001 | A.8.9 | thirteen keys in the platform store, `notApplied`, lockout guard, seed | `PCX1`, `PCX2`, `PCX3`, `PCX4`, `PCX5`, `PCX6`, `PCX7`, `PCX8`, `PCXA`, `PCXB`, `PCXC`, `PCXD`, `PCXE`, `PCXF`, `PCB1`, `PCB3`, `PCB4`, `PCB5`, `PCB6`, `PCB7`, `PCB8`, `PCB9`, `PCBA` |
| hipaa-security | 164.312(b) | the platform trail of a template write: digests, secret variables, hosts, never the text | `MA67` |
| gdpr | Art.32 | tokens left by a client library in legacy collector records removed; version rows and deleted CMC records rewritten | `LGC1`, `LGC2`, `LGC4`, `LGC5`, `LGC7`, `LGC8`, `LGC9`, `LGCD`, `LGCE`, `LGU1`, `LGU2`, `LGU3`, `LGR1`, `LGR7`, `LGR9`, `CSV1`, `CSV2`, `CSV3`, `CSV6` |

Also updated: `context/code-security-review-2026.md` (the mail template
defect, by the rc.43 template check it completes), `docs/pryv-primitives.md`
(`platform-administrators`: the keys, the guard and the seed; new bullet
"Mail templates that carry a one-time secret").

Walked without change:
- **Authentication pages and allow-lists rows** (`access.returnOrigins`,
  `access.trustedAuthUrls`, `access.logoHosts`, `oauth.consentUrl`,
  `oauth.logoHosts` cited where the auth and consent flows are described):
  what each key means is unchanged; only where its value may be held and who
  may write it changed (A.8.2, A.8.9). The keys stay configurable in each
  core's files.
- **Notice rows on mails** (`gdpr.Art.34` delivery surface, the MFA change
  and external id release notices): they describe what is sent, not who
  edits the templates; the notices carry no secret and stay `mail:write`.
- **`context/cross-border-platformdb-implications.md`**: the
  `mail-template/<type>/<lang>/<part>` rows and the platform configuration
  rows are unchanged in shape; no account data is added to them.
- **Rights of the person, audit rows other than 164.312(b)**: no read,
  export or erasure path changes; the seed and the template writes are
  recorded like the other administration acts.
- **Primary email changes serialised and the invitation token given back**
  (`3a2e3571`, `[DCEW1]`..`[DCEW7]`, `[DCEL1]`..`[DCEL6]`): no row states
  how concurrent changes of the primary address behave; the developer site
  documents the `429 too-many-requests` of `account.update` and the answers
  of `account/verify-email`.

Section B:
- **B.1**: new method `system.platformConfig.seed` (`POST
  /system/admin/platform-config/seed`, `config:write`, a recent second
  factor, audited with the values); `system.mailTemplates.validate` (a `PUT`
  with `validateOnly`, not audited, as `system.platformConfig.validate`).
  Changed: `system.platformConfig.set` / `.delete` (`409 would-lock-out`,
  new error use on these routes, `data: { key, origin }`),
  `system.mailTemplates.set` / `.delete` (`403 forbidden` with
  `data.permission: 'config:security'` or `data.stepUp`, `400` with
  `data.problems`), `system.mailTemplates.list` (new row fields),
  `account.update` (`429 too-many-requests` while another change of the
  primary address runs). Reserved username `undefined`. No new audit method
  id besides the seed.
- **B.11** (config keys): `services.email.templateLinkHosts` (files only,
  every core; **security-relevant**: it widens where a secret template may
  link; refused on a public suffix, a hosting domain or an IP address):
  `iso-27001.A.8.5`. The thirteen store keys (`service.account`,
  `auth.passwordResetPageURL`, `auth.emailVerificationPageURL`,
  `access.defaultAuthUrl`, `access.trustedAuthUrls`, `access.returnOrigins`,
  `access.logoHosts`, `oauth.consentUrl`, `oauth.logoHosts`, `portal.site`,
  `portal.url`, `portal.cors.allowedOrigins`, `portal.customCapabilities`):
  `iso-27001.A.8.9`. Platform DB: rows of these keys under the existing
  platform configuration keyspace; no new row kind. `access.defaultAuthUrl`,
  `access.trustedAuthUrls` and `access.logoHosts` are classified
  platform-wide in the effective configuration (its `platform` digest
  changes once). No response header changes; backups unchanged.
- **B.8** (gates on consent triggers): none. **B.9** (OAuth2):
  `oauth.consentUrl` and `oauth.logoHosts` may come from the store
  (owner-only); the consent flow is unchanged.
- **B.2 to B.7, B.10**: none.

At release:
1. Remove "not released at this walk" / "not released at this note's
   update" from the sentences of this block (the words may be split by line
   breaks), keep the version; add the codes of the last column to the rows'
   `tests:`; add `services.email.templateLinkHosts` to the `config_keys:` of
   `iso-27001.A.8.5` and the thirteen keys to those of `iso-27001.A.8.9`.
   Check the developer site pages the release adds (email configuration
   "Templates that carry a one-time secret", platform configuration
   "Sign-in pages, allow-lists and the portal's address", cross-account
   messaging "For platform operators: tokens left in stored records").
2. Run `npm run validate` against the tag's tree, rename this heading with
   the tag and its date. The release branch keeps the account transfer out:
   the secret template rule names the transfer templates in code (inert
   there); no sentence of this block depends on them.
3. **Withdrawn before release.** The three changes are independent: a change
   withdrawn is removed with its sentences and its codes.

Applied 2026-12-04, all three changes **released in 2.0.0-rc.100** (tag on
`e557689a`; `52bc2a19`, `19028696`, `8dcffb33`, `cc57f95f`, `2dd8483f`,
`e4d9e18c`, `81f49a1c` and `3a2e3571` are in the tag, nothing withdrawn):
1. The release wording is removed from the rows, the context note and the
   primitives; the codes of the last column joined the rows' `tests:` (all in
   the tag's test files, as are `DCEW*` and `DCEL*` cited above);
   `services.email.templateLinkHosts` joined the `config_keys:` of
   `iso-27001.A.8.5` and the thirteen keys those of `iso-27001.A.8.9` (its
   first `config_keys:` line). The developer site pages (email configuration
   "Templates that carry a one-time secret", platform configuration "Sign-in
   pages, allow-lists and the portal's address", cross-account messaging "For
   platform operators: tokens left in stored records") are on the dev-site2
   default branch with the rc.100 change log.
2. The release keeps the account transfer out; no sentence of this block
   depends on it.

### The data policy in the platform store, the legacy collector scrub reaching every field (open-pryv.io 2.0.0-rc.101, tag on `df19e87d`, released 2026-12-08; rows walked 2026-12-07)

**Where the work lives.**
- **Data policy in the platform store**: open-pryv.io master merge
  `e71dcc26` of branch `feat/platform-config-data-policy` (head
  `c5a96316`; `f3225afd`, `d50f0b6b`, `4a71f71b`, `92e574a0`, the shell
  flag `19bc16ea`), not released at this walk:
  `components/business/src/platformConfig/schema.ts` (the keys, `GUARDED`,
  `ABUSE_LIMIT`, `NOT_IN_STORE`, `lengthenOnly`), `index.ts`
  (`LengthenOnlyError`, `allowShortening`),
  `components/api-server/src/methods/systemPlatformConfig.ts`
  (`409 platform-config-lengthen-only`), `bin/platform-config.js`
  (`--shorten-ledger-retention`, recorded as
  `admin.cli.platformConfig.ledgerRetentionShortened`),
  `components/audit/src/apiMethods/platformConfig.ts`,
  `components/mall/src/index.ts` and the local stores (`versioning.*` read
  at each change), `components/api-server/src/expressApp.ts` (JSON body
  parser at the first request), `config/lockdown-profiles/gitops.yml`.
- **Legacy collector scrub reaching every field and the `clientData`
  copies**: open-pryv.io master `10a5006c` (merge of
  `fix/legacy-collector-scrub-reach`), not released at this walk:
  `bin/cmc-scrub-credentials.js`, `components/cmc/src/legacyCollectorScrub.ts`,
  `legacyCollectorRun.ts`, the accesses storages of PostgreSQL and SQLite.

Public evidence: CHANGELOG-v2 `## Unreleased`, "Platform configuration: the
data policy in the platform store" and "Operator tools:
`cmc-scrub-credentials --legacy-collector` reaches every field of a record
(security)". Developer site: dev-site2 default branch (merged from
`docs/rc101`; platform configuration "Data policy", "The erasure ledger's retention only
lengthens", "What stays in the files, and why"; cross-account messaging
"For platform operators: tokens left in stored records").

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Rows say "2.0.0-rc.101" with the master SHA and "not released at
this walk". Test codes
stay in prose and the keys out of `config_keys:` until the release step.

| Scope | Ref | What changed | To add to `tests:` at the release |
|---|---|---|---|
| iso-27001 | A.8.2 | `config:security` and a second factor for the data policy keys that decide what is kept, deleted or recorded; mail-path limits not 0 from the store; audit and erasure proof never in the store | `PCD1`, `PCD5`, `PCD7`, `PDX9`, `PDX10` |
| iso-27001 | A.8.9 | the data policy keys in the platform store, bounds, checks of the area, `restartPending`, what stays in the files | `PCD1`, `PCD2`, `PCD4`, `PCD5`, `PCD6`, `PDX1`, `PDX2`, `PDX3`, `PDX4`, `PDX5`, `PDX5B`, `PDX6`, `PDX7`, `PDX9`, `PDX9B`, `PDX11`, `PDX12` |
| iso-27001 | A.8.10 | the deletion policy in the store, owner only; the erasure ledger's retention only lengthens through the API, shortened only from a core's shell, recorded in the platform trail | `PCD1`, `PCD3`, `PCD5`, `PCD8`, `PDX2`, `PDX6`, `PDX8`, `PDX9`, `PDX10`, `PDX11`, `PDX13`, `PDX14` |
| gdpr | Art.17 | the erasure ledger's retention in the store only lengthens through the API; the shell shortening recorded; `accountErasure.ledger.enabled` never in the store | `PCD3`, `PCD5`, `PCD8`, `PDX8`, `PDX13`, `PDX14` |
| hipaa-security | 164.316(b)(2)(i) | the six-year retention of the erasure records held in the store, only lengthening through the API; a shell shortening recorded with before and after | `PCD3`, `PCD8`, `PDX8`, `PDX13`, `PDX14` |
| hipaa-security | 164.312(b) | the shell shortening of the erasure ledger's retention recorded in the platform trail | `PDX14` |
| iso-27001 | A.8.15 | the same record | `PDX14` |
| gdpr | Art.32 | the legacy collector rewrite reaches every field of a record and the copies in accesses' `clientData` | `LGCG`, `LGCH`, `LGRE`, `LGUE`, `LGUF`, `LGUG`, `LGUH`, `LGUI`, `LGRL`, `LGRM`, `LGRN`, `LGRO` |

Walked without change:
- **Rows citing `versioning.forceKeepHistory` / `deletionMode`** (gdpr
  Art.5, Art.7, Art.12, Art.15, Art.16, Art.17, Art.32; ccpa; hds): what the
  settings do is unchanged; only where the value may be held and who may
  write it changed (A.8.2, A.8.9, A.8.10).
- **Rows citing `accessTracking.isActive`** (gdpr Art.5 and Art.15, hipaa
  164.312(b)): meaning unchanged; owner-only in the store (A.8.2).
- **Rows citing `webhooks.allowedPrivateHosts`**: it stays in each core's
  files, as those rows say.
- **The platform trail's retention** (`PLATFORM-TRAIL-RETENTION` rows): it
  stays per core, in the files, as before; the store refuses `audit.*`.
- **The other rc.101 changes on master** (an accept of an invite link
  finished by the retry loop after a cut, console logs of the tools on
  stderr, the fixes found in the business doc comments): no row states how
  a cut accept is resumed, how a tool prints, nor those method details; the
  developer site documents them. The single-use link rule and the cut
  accept are walked in gdpr Art.7 by the block "Erasure after a rename,
  integrity off then on, single-use links and cut accepts in CMC".

Section B:
- **B.1**: no new method. Changed: `system.platformConfig.set` / `.delete`
  (`409 platform-config-lengthen-only`, `data: { key, current }`; new
  error id; no API parameter lifts it). New audit method id
  `admin.cli.platformConfig.ledgerRetentionShortened` (an administration
  act of `bin/platform-config.js --shorten-ledger-retention`, in the core's
  platform trail: key, before, after, `shortening: true`, subject `cli`
  with the OS user; the tool does nothing when it cannot write it), cited
  in hipaa-security 164.312(b) and iso-27001 A.8.15 next to the other
  recorded shell acts.
- **B.11** (config keys): store keys `versioning.forceKeepHistory`,
  `versioning.deletionMode`, `uploads.maxSizeMb`, `uploads.maxFiles`,
  `webhooks.minIntervalMs`, `webhooks.maxRetries`, `webhooks.maxPerAccess`,
  `webhooks.maxPerUser`, `webhooks.maxScopes`, `webhooks.requestTimeoutMs`,
  `accessTracking.isActive`, `user-account.delete`,
  `updates.ignoreProtectedFields`, `auth.usernameChangeLimit`,
  `account.maxEmails`, the thirteen `account.emailVerification.*` leaves,
  `account.storageUsed.intervalHours`, the fourteen `account.autoDeletion.*`
  leaves, `managedStorage.onUserDelete`, `managedStorage.retentionDays`,
  `accountErasure.ledger.retentionDays`: `iso-27001.A.8.9` (all);
  **security-relevant** ones (owner only): `iso-27001.A.8.2`, and the
  deletion ones `iso-27001.A.8.10`. Never in the store, by decision:
  `audit.*`, `accountErasure.ledger.enabled`, `webhooks.allowedPrivateHosts`,
  `integrity.*`, `storages.contentIndexes`. Platform DB: rows of these keys
  under the existing platform configuration keyspace; no new row kind. No
  response header changes; backups unchanged (the scrub asks for a new full
  backup after its rewrite, as in rc.100).
- **B.2 to B.10**: none.

At release:
1. Check that the tag contains `e71dcc26` and `10a5006c`.
2. Remove "not released at this walk" from the sentences of this block
   (the words may be split by line breaks), keep the version and the SHAs; add the codes of the last column to the rows' `tests:`;
   add the store keys above to the `config_keys:` of `iso-27001.A.8.9`,
   the owner-only ones to `iso-27001.A.8.2` where that row lists keys, and
   check that `accountErasure.ledger.retentionDays` is already in
   `iso-27001.A.8.10`, `gdpr.Art.17` and `hipaa-security.164.316(b)(2)(i)`
   (it is at this walk).
3. Check the developer site pages (platform configuration "Data policy",
   "The erasure ledger's retention only lengthens", "What stays in the
   files, and why"; cross-account messaging "For platform operators:
   tokens left in stored records") are on the dev-site2 default branch.
4. Run `npm run validate` against the tag's tree, rename this heading with
   the tag and its date.
5. **Withdrawn before release.** The two changes are independent: a change
   withdrawn is removed with its sentences and its codes.

Applied 2026-12-08, both changes **released in 2.0.0-rc.101** (tag on
`df19e87d`; `e71dcc26` with the branch head `c5a96316` and `19bc16ea`, and
`10a5006c` are in the tag, nothing withdrawn):
1. **Release.** "Not released at this walk" is removed from `iso-27001.A.8.2`,
   `A.8.9`, `A.8.10`, `A.8.15`, `gdpr.Art.17`, `Art.32`,
   `hipaa-security.164.312(b)` and `164.316(b)(2)(i)`, the version and the
   SHAs kept. The codes of the last column joined the rows' `tests:` (every
   one is in the tag's test files).
2. **Config keys.** The release carries 45 data policy keys in the platform
   store, not the 46 of master at this walk: the account transfer stays out
   of 2.0.0-rc.101, and with it `account.autoDeletion.transfer.claimWindowDays`
   (thirteen `account.autoDeletion.*` leaves in the release, where B.11 above
   says fourteen). The 45 keys joined the `config_keys:` of `iso-27001.A.8.9`;
   the 21 owner-only ones (`versioning.*`, `accessTracking.isActive`,
   `user-account.delete`, `auth.usernameChangeLimit`, the thirteen
   `account.autoDeletion.*` leaves, `managedStorage.onUserDelete`,
   `managedStorage.retentionDays`, `accountErasure.ledger.retentionDays`)
   those of `iso-27001.A.8.2`. Every key is in the tag's
   `config/default-config.yml` and in its store schema.
   `accountErasure.ledger.retentionDays` was already in `iso-27001.A.8.10`,
   `gdpr.Art.17` and `hipaa-security.164.316(b)(2)(i)`.
3. **Developer site.** The pages named in step 3 are on the dev-site2
   default branch and on the published developer site (rebuilt
   2026-12-08 with the rc.101 change log). `npm run validate` is clean
   against the tag's tree.

### Access scopes in notifications, invitation listing in the platform trail, cores without a usable address, adapter route timeouts (open-pryv.io 2.0.0-rc.101, tag on `df19e87d`, released 2026-12-08; rows walked 2026-12-07)

**Where the work lives.** open-pryv.io fixes on a branch to be merged to
master before 2.0.0-rc.101 (commits `90ca9892`, `902c3535`, `68ffb322`,
`f3703abe`, `b9ea41f0`, with a comments-only pass `519695b2`). Code:
`components/utils/src/eventMatchQuery.ts` (`accessKey`),
`components/utils/src/coreUrls.ts` (`usableCoreUrlOf`),
`components/api-server/src/socket-io/Manager.ts`,
`components/api-server/src/adapterIngress.ts`,
`components/api-server/src/routes/reg/legacy.ts`, `routes/reg/userCore.ts`,
`routes/system.ts`, `routes/oauth2/sessions.ts`, `routes/oauth2/introspect.ts`,
`components/middleware/src/project_version.ts`. Public evidence: CHANGELOG-v2
`## Unreleased`, "Fixes: access updates in `accessIds` scopes, invitations
listing audit, another core's address", "Fixes: socket.io accesses scopes,
adapter routes timeouts and placement, empty API version", "Fixes: registry
lookups and redirects, administrator calls"; CHANGELOG-v2-back "Fixes:
access-scope matching by base id, one usable-core-url check", "Small
corrections: startup warning, custom auth step, registration and event update
schemas", "OAuth2: introspection grant, DPoP binding at the code exchange".
Developer site wording on the dev-site2 branch `docs/api-server-fixes`, not
published at this walk.

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Rows say "2.0.0-rc.101" with the commit and "not released at this
walk"; context notes say "not released at this note's update". Test codes stay
in prose until the release step.

| Scope | Ref | What changed | To add to `tests:` at the release |
|---|---|---|---|
| hipaa-security | 164.312(b) | the admin key's listing of invitation tokens recorded in the platform trail; the servers users list (and its record) names the core matched exactly | `SYAU25`, `MCCU2` |
| iso-27001 | A.8.14 | adapter ingress `503` (was `500`) when the placement lookup gets no answer; a core without a usable address: `503` and `421` without `coreUrl` instead of a loop or `null/` | `ADPU1`, `MCCU1`, `ADCLM3`, `ADER22`, `ADMRU`, `ADMS12`, `CUCB6`, `OSGL3`, `OXI04`, `ORVK4`, `OTX06`, `UCRS1`, `UCRS2` |
| iso-27001 | A.8.6 | an adapter route's longer `idleTimeoutMs` holds over `http.responseIdleTimeoutMs` | `ADIT1`, `ADIT2` |

Also updated: `context/webhooks-signal-only.md` (new bullet "Access scopes
follow their accesses": `accessIds` match every version of an access
`[SNAC4]`, `[SNED10]`; the socket.io scope keeps its filter when resolved
again `[SNAC3]`; the scoped-delivery claim did not hold for those scopes until
this release, the read bound did), `context/rate-limiting-and-dos-protection.md`
("Stalled readers": adapter routes), `context/core-affinity-architecture.md`
(the external-id release answers `503` for a core without a usable address,
where it said `307` only).

Walked without change:
- **Rows on webhooks and notifications** (those the table of
  `context/webhooks-signal-only.md` lists): they rest on signal-only delivery,
  unchanged. An `accesses` scope is open to a
  personal access only, which reads every access of the account: the extra
  socket.io signals never exceeded the token's reads, so no row and no
  security-review disclosure (`context/code-security-review-2026.md`) changes;
  the detail is in the context note.
- **Other audit rows** (`iso-27001.A.8.15`, `gdpr.Art.30`): they
  describe the platform trail, not its list of reads; `A.8.15` points to
  `hipaa-security.164.312(b)` for the full list. The new id
  `system.reg.invitations.list` belongs to the administration acts the default
  filter keeps.
- **OAuth2** (`hipaa-security.164.312(d)` DPoP paragraph, `soc2.CC6.3`
  introspection paragraph): the DPoP binding at the code exchange now writes
  only the exchanging client's own session access `[OSGL2]`, and introspection
  reads the grant the session row names first `[OSGL1]`. Hardening of an
  internal path (the access id came from the server-written code row); what the
  rows state is unchanged.
- **Rows on adapter routes** (`iso-27001.A.8.26`, `soc2.CC6.6`,
  `hipaa-security.164.312(b)` "not audited"): `421` for an account of another
  core, idle timeout and the sidecar's boundary stay true; the `421` without
  `coreUrl` and the `503` are on `A.8.14`, the idle timeout on `A.8.6`.
- **Routing lookups** (`iso-27001.A.8.6`, `context/core-affinity-architecture.md`
  "What PlatformDB carries"): the cache and the `421 wrong-core` check are
  unchanged.
- **`/system/users` field maps** (`[GFNM1]`, `[GFNM2]`: `400` instead of `500`
  for a null or non-object map), the empty `.api-version` (`[AV4E]`), the
  startup warning key, the custom auth step (`[GCAF1]`) and the registration
  and event update schema cleanups: no row states them; no access or data path
  changes.
- **Rights of the person**: no read, export or erasure path changes.

Section B:
- **B.1**: no new API method. New audit method id `system.reg.invitations.list`
  (`GET /reg/admin/invitations`, admin key). Behaviour changes:
  `GET /reg/{email}/username`, `/uid`, `GET|POST /reg/{username}/server`
  (`503 api-unavailable` for a core without a usable address),
  `GET /reg/admin/servers/{name}/users` (exact match),
  `POST /system/users/validate`, `PUT /system/users` (`400` for a null or
  non-object field map), `POST /system/admin/auto-deletion/clear`,
  `POST /system/admin/ext-id/release`,
  `GET /system/admin/roles/by-username/{username}`,
  `POST /system/admin/users/erase`, the administrator session and role-claim
  routes (`503` for a home core without a usable address), the API's
  `421 wrong-core`, the adapter ingress's `421` and the OAuth2 `421 wrong_core`
  (no `coreUrl` then), socket.io `subscribe` and `webhooks.*` `accesses` scopes
  (`accessIds` match every version). No new error id.
- **B.9** (OAuth2): `421 wrong_core` of introspection, revocation, token
  exchange and `/oauth2/token` on an account's host without `coreUrl` for a
  core without a usable address; DPoP binding limited to the client's own
  session access; introspection grant order. No grant type, endpoint or client
  rule changes.
- **B.11**: no new config key. An adapter route's `idleTimeoutMs` above
  `http.responseIdleTimeoutMs` now holds (**availability**: `iso-27001.A.8.6`).
  No response header changes (the `API-Version` header is never empty), no
  platform DB row; backups unchanged.
- **B.2 to B.8, B.10**: none.

At release:
1. **Merge.** If the branch is merged with its commits rewritten (squash or
   rebase), replace `90ca9892`, `902c3535`, `68ffb322`, `f3703abe` and
   `b9ea41f0` in the rows and this block with the master SHAs. If the merge
   changes a contract (which addresses count as unusable, the `503` routes, the
   audit id), re-walk its sentences.
2. **Release.** Remove "not released at this walk" and "not released at this
   note's update" (the words may be split by line breaks) and keep the version;
   add the codes of the last column to the rows' `tests:`. Check the developer
   site pages the release adds (dev-site2 `docs/api-server-fixes` merged and
   published: admin audit trail reads, adapter routes table and `421`, OAuth2
   "A core without a usable address", webhooks `accessIds`). Run
   `npm run validate` against the tag's tree, rename this heading with the tag
   and its date.
3. **Codes to check then**: every code of the last column and those cited in
   the context notes (`SNAC3`, `SNAC4`, `SNED10`) and above (`OSGL1`, `OSGL2`,
   `GFNM1`, `GFNM2`, `AV4E`, `GCAF1`) were read on the branch.
4. **Withdrawn before release.** The changes are independent: a change
   withdrawn is removed with its sentences and its codes.

Applied 2026-12-08, all the changes **released in 2.0.0-rc.101** (tag on
`df19e87d`; `90ca9892`, `902c3535`, `68ffb322`, `f3703abe`, `b9ea41f0` and
`519695b2` are in the tag under the same SHAs, nothing withdrawn):
1. **Merge.** The branch was merged without rewriting its commits: no SHA
   changed in the rows or this block.
2. **Release.** "Not released at this walk" and "not released at this
   note's update" are removed from `hipaa-security.164.312(b)`,
   `iso-27001.A.8.6`, `A.8.14` and the three context notes, the version
   kept. The codes of the last column joined the rows' `tests:`. The
   developer site pages (admin audit trail reads, adapter routes table and
   `421`, OAuth2 "A core without a usable address", webhooks `accessIds`)
   are on the dev-site2 default branch and on the published developer site
   (rebuilt 2026-12-08). `npm run validate` is clean against the tag's tree.
3. **Codes checked.** Every code of the last column and `SNAC3`, `SNAC4`,
   `SNED10`, `OSGL1`, `OSGL2`, `GFNM1`, `GFNM2`, `AV4E`, `GCAF1` are in the
   tag's test files.

### Erasure after a rename, integrity off then on, single-use links and cut accepts in CMC (open-pryv.io 2.0.0-rc.101, tag on `df19e87d`, released 2026-12-08; rows walked 2026-12-07)

**Where the work lives.** open-pryv.io master, merged before the
2.0.0-rc.101 cut: `715f193d` (an accept cut on the requester's core
finished; a retried accept judged against a consumed single-use link),
`efb1d47b` (business doc-comment pass and its fixes, the two erasure
changes among them), `aeb8fdd4` (command-line tools log to stderr),
`de9cb973` (integrity off), `64ead5a0` (statement time limit answered 503
in batch and socket.io calls), `b0b46f97` (the losing accepter's
relationship ended). Code: `components/cmc/src/handleIncomingAccept.ts`,
`components/cmc/src/losingAccept.ts`, `components/cmc/src/dispatch.ts`,
`components/business/src/auth/deletion.ts` (erasure record takeover, last
series drop), `components/business/src/integrity/integrity.ts`,
`components/mall/src/MallUserEvents.ts`,
`storages/engines/{postgresql,sqlite}/src/user/Accesses*.ts`,
`storages/engines/postgresql/src/tokensAtRest.ts`,
`components/api-server/src/Result.ts` (`toObject`). Public evidence:
CHANGELOG-v2 `## Unreleased`, "Security (CMC): an accept retried from the
queue could open a second relationship on a single-use link", "Fix (CMC):
the requester ends the relationship of an accepter that lost a single-use
link, and tells it", "Fix (CMC): an accept whose handling is cut on the
requester's core is finished after a restart", "Fix: an access or event
updated while its integrity is off keeps no stale `integrity`", "Fix: a
statement stopped by the database time limit answers 503 in a batch and
over socket.io", "Fixes found while checking the business component's doc
comments"; CHANGELOG-v2-back "Business component: doc comments checked
against the code, and the fixes it found" (the two "Account erasure"
items), "CMC: the relationship of a losing accept is ended at its
refusal", "CMC: a received accept is recorded before it is handled; a
re-run is judged". Developer site wording on dev-site2 `main` `7059bac`
(change log 2.0.0-rc.101, CMC retries, reference), not published at this
walk.

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Rows say "2.0.0-rc.101" with the commit and "not released at this
walk"; context notes say "not released at this note's update". Test codes stay
in prose until the release step.

| Scope | Ref | What changed | To add to `tests:` at the release |
|---|---|---|---|
| gdpr | Art.17 | the last series drop looks up again which names other accounts hold; an unfinished erasure under a former name taken over (history kept, every step again, recorded series names dropped unless held) | `ADSW14E`, `ADSW14F`, `ADSW14G` |
| gdpr | Art.7 | a cut accept finished by the requester's loop; a single-use invite pairs one relationship, retries included; a losing accepter's relationship ended and its grant deleted (`withdrawal.by: 'peer-revoke'`) | `CD40`, `CD41`, `CD42`, `CD43`, `CAR1`, `CAR2`, `CAR3`, `CAR4`, `CAR5`, `CAR6`, `CAR7`, `IA36` to `IA55` (the codes that exist in that range) |
| hipaa-security | 164.312(c)(2) | with integrity off, updates (and the token drop of a deleted access's history rows, the peer-endpoints move) clear the stored value: "missing", not a false mismatch, once integrity is on again | `IOFA`, `IOFB`, `IOFC`, `IOFD`, `IOFE`, `PCCD16` |
| iso-27001 | A.8.10 | an erasure interrupted before a rename completes under the new name | `ADSW14E`, `ADSW14F` |

Also updated: `context/cmc-consent-primitives.md` (new bullet "A
single-use invite pairs one relationship, retries included", with the
losing accepter ended and the cut accept finished),
`context/data-retention-operator-owned.md` (an erasure interrupted half-way
also completes after a rename), `context/rate-limiting-and-dos-protection.md`
("Database time per API request": `503` in batch calls and over socket.io).

Walked without change:
- **Erasure ledger rows** (`hipaa-security.164.316(b)(2)(i)`,
  `gdpr.Art.17` "Proof of erasure", `iso-27001.A.8.10` ledger paragraph,
  `ccpa`): "every erasure leaves one record" holds; the takeover keeps the
  earlier record's trigger, so a run started by a registration rollback no
  longer risks writing none. Nothing to change in their text.
- **CMC review and identity rows** (`hipaa-security.164.308(a)(4)(ii)(C)`,
  `164.312(b)`, `164.312(d)`, `iso-27001.A.5.18`): they read the
  relationship records (`live` / `ended`, from which side), which now also
  show a losing relationship ended `endedBy: 'self'`; the counterparty
  identity check is unchanged. The security fix (one relationship per
  single-use link, retries included) is stated on `gdpr.Art.7` and in
  `context/cmc-consent-primitives.md`; no other row describes how a
  single-use link is consumed.
- **Other integrity rows** (`iso-27001.A.8.5` sealed access integrity,
  `iso-27001.A.8.10` managed-store check): with integrity on nothing
  changes; the sealing and the managed-store check are unchanged.
- **`context/code-security-review-2026.md`**: lists the review's fix areas;
  the single-use link entry is reported through SECURITY-AUDIT at the
  release, not as a review finding.
- **Statement time limit in batch / socket.io** (`64ead5a0`): an
  availability answer (`503` instead of `500 unexpected-error`) for reads
  already limited since 2.0.0-rc.87; `context/rate-limiting-and-dos-protection.md`
  ("Database time per API request") now says so `[STMC3]`, `[RS2T]`. No row
  states the answer per transport; no row changes.
- **Command-line tools on stderr** (`aeb8fdd4`), the batch call's
  authorization header and `421 wrong-core`, `force-renew` with another
  hostname (`400`), HF `toDeltaTime=0`, forced external-id link before the
  account write, `bin/backup.js --include-ephemeral` ignored: no row states
  them; no access, consent or erasure path changes beyond the rows above.

Section B:
- **B.1**: no new API method. Behaviour changes: `callBatch` (`POST
  /{username}` reads Bearer / Basic / `auth`, answers `421 wrong-core` for
  another core's account, per-call `503 api-unavailable` on a statement
  time limit), `POST /system/admin/certs/force-renew` (`400` for another
  hostname), `hfs.get` (`toDeltaTime=0`). New retryable CMC reasons
  `cmc-incoming-accept-unfinished`, `cmc-incoming-accept-link-claimed`,
  `cmc-incoming-accept-capability-unreadable` (retry queue only). No new
  error id on the wire.
- **B.11**: no new config key, no response header; no platform DB row
  (the erasure record is the existing one); backups unchanged.
- **B.2 to B.10**: none.

At release:
1. **Release.** Remove "not released at this walk" and "not released at
   this note's update" (the words may be split by line breaks) and keep the
   version; add the codes of the last column to the rows' `tests:` (check
   each `IA` code of the range exists). Check that dev-site2 `7059bac` was
   published with the release. Run `npm run validate` against the tag's
   tree, rename this heading with the tag and its date.
2. **Codes to check then**: every code of the last column was read on
   master `b0b46f97`.
3. **Withdrawn before release.** The changes are independent: a change
   withdrawn is removed with its sentences and its codes.

Applied 2026-12-08, all six changes **released in 2.0.0-rc.101** (tag on
`df19e87d`; `715f193d`, `efb1d47b`, `aeb8fdd4`, `de9cb973`, `64ead5a0` and
`b0b46f97` are in the tag, nothing withdrawn):
1. **Release.** "Not released at this walk" and "not released at this
   note's update" are removed from `gdpr.Art.7`, `gdpr.Art.17`,
   `hipaa-security.164.312(c)(2)`, `iso-27001.A.8.10` and the three context
   notes, the version kept. The codes of the last column joined the rows'
   `tests:`; every one is in the tag's test files, the `IA` range complete
   (`IA36` to `IA55`), as are `STMC3` and `RS2T` cited in
   `context/rate-limiting-and-dos-protection.md`. `npm run validate` is
   clean against the tag's tree.
2. **Developer site.** dev-site2 `7059bac` (the rc.101 change log, CMC
   retries, reference) is on its default branch; the published developer
   site was last rebuilt 2026-12-04, so those pages were not yet published
   at this step.

### Forced streams handed down, OAuth2 revocation and client authentication, forwarded headers read from the right, invitation consumers in hashed mode, hosted sites of unavailable cores (open-pryv.io 2.0.0-rc.102, tag on `a3cf38b0`, released 2026-12-09; rows walked 2026-12-07)

**Where the work lives.** open-pryv.io fixes on a branch to be merged to
master before 2.0.0-rc.102 (commits `e289f52e`, `fe2ae4e0`, `246f648c`,
`5f1db8a0`, `a04cba2d`, with a comments-only pass `3afe8c42`). Code:
`components/business/src/accesses/AccessLogic.ts`
(`inheritForcedStreams`), `components/business/src/accesses/scopeAudit.ts`,
`bin/access-scope-audit.js`, `components/api-server/src/methods/accesses.ts`,
`components/oauth2/src/grants/refresh_token.ts`, `grants/authorization_code.ts`,
`grants/client_credentials.ts`, `revocation.ts`, `storage.ts`,
`sessionIndex.ts`, `clientSecret.ts`, `clientRegistry.ts`, `externalUri.ts`,
`developer/apps.ts`, `components/middleware/src/clientIp.ts`
(`lastForwardedValue`), `components/api-server/src/workerIngress.ts`,
`components/platform/src/invitationConsumers.ts`, `Platform.ts`,
`accessIndex.ts`, `bin/platform-pii-migrate.js`, `bin/platform-pii-rotate.js`,
`components/dns-server/src/DnsServer.ts`,
`components/webhooks/src/service.ts`,
`components/hfs-server/src/metadata_cache.ts`,
`components/audit/src/syslog/templating.ts`,
`components/audit/src/breachScopeReport.ts`, `INSTALL.md` ("Client addresses
behind a proxy", "Pepper rotation"). Public evidence: CHANGELOG-v2
`## Unreleased`, "Operator notices: OAuth2, invitation tokens, forced
streams", "Fixes: forced streams handed down to child accesses", "Fixes:
OAuth2 refresh, revocation, introspection, client authentication, forwarded
headers", "Fixes: invitation tokens in hashed mode, hosted sites in the
embedded DNS", "Fixes: webhooks, High-Frequency series cache, audit syslog
formats, breach-scope report"; CHANGELOG-v2-back "Fixes: forced streams
handed down to child accesses", "Fixes: OAuth2 grants, client tombstones,
client authentication, registry clients", "Fixes: platform unique values,
invitation consumers, access index, bootstrap notes", "Fixes: webhooks
loading, HF metadata cache, syslog formats, mail template status".
Developer site wording on the dev-site2 branch `docs/slice5-fixes`
(`e32e342`), not published at this walk.

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Rows say "2.0.0-rc.102" with the commits and "not released at
this walk"; the context note says "not released at this note's update". Test
codes stay in prose until the release step.

| Scope | Ref | What changed | To add to `tests:` at the release |
|---|---|---|---|
| iso-27001 | A.8.3 | a shared access created or updated by an access holding forced streams gets them (it read events outside them); the entry is server-owned on update; the scope audit lists the accesses made before that lack them | `PFI1`, `PFI2`, `PFI3`, `FSIH1`, `FSIH2`, `FSIH3`, `FSIH4`, `FSRT1`, `FSRT2`, `FSRT3`, `FSRT4`, `SCFS1`, `SCFS2`, `SCFB1` |
| hipaa-security | 164.312(a)(1) | the same, short, pointing to `iso-27001.A.8.3` | `PFI1`, `PFI2`, `PFI3`, `FSRT1`, `FSRT2`, `FSRT3`, `FSRT4`, `SCFB1` |
| soc2 | CC6.3 | `client_credentials` tokens revocable and introspectable (revocation answered `200` and left them working); `421` for another core's token; a DPoP refresh without the key no longer spends the token; a failed refresh or code exchange gives back or removes what it made; an unreadable client revoke tombstone refuses instead of refusing nothing | `CCIX1`, `CCRV1`, `CCRV2`, `RVWC1`, `RTDP1`, `RTDP2`, `DPT06`, `RTSF1`, `ACTH1`, `CRTB1` |
| hipaa-security | 164.312(d) | client authentication by the registered method only (any credential on file was accepted, a missing one read as a public client); inline key set refused off `private_key_jwt`; `X-Forwarded-Host` / `-Proto` read from the last entry (DPoP deployment note, chained proxies) | `OCAM1`, `OCAM2`, `OCAM3`, `OCAM4`, `ORKS1`, `RJWS1`, `RJWS2`, `EXU4`, `EXU5`, `XFHR1`, `XFHR2`, `XFHR3` |
| iso-27001 | A.8.26 | the scheme of `X-Adapter-Base` from the last `X-Forwarded-Proto` entry | `ADRU2` |
| gdpr | Art.44 | the invitation row named the consuming account by its plain username in hashed mode; now the username token, migrated and re-keyed | `INVH1`, `INVH2`, `INVH3`, `INVH4`, `INVH5`, `INVR1`, `SYOP16` |
| iso-27001 | A.8.14 | the embedded DNS no longer answers a hosted site with a core marked unavailable; names compare in any case | `DN78`, `DN79` |

Also updated: `context/cross-border-platformdb-implications.md` (new
keyspace row `invitation/<sha256 of the token>`, missing from the inventory;
the hashed-mode sentence names the `consumedBy` exception up to
2.0.0-rc.101).

Walked without change:
- **Other least-privilege rows** (`soc2.CC6.3` "Least privilege on events in
  several streams", `docs/pryv-primitives.md` `permissions`): what they say
  of forced streams (reads hide events outside them, writes refuse them)
  stays true; the inheritance is on `iso-27001.A.8.3`. Rows citing
  `bin/access-scope-audit.js` for accesses derived from a withdrawn
  cross-account grant (`gdpr.Art.7`, `hipaa-security.164.312(a)(1)`
  delegation paragraph): that listing is unchanged.
- **Other OAuth2 rows** (`iso-27001.A.5.17`, `soc2.CC6.2`,
  `gdpr.Art.32` OAuth bullet): the refresh-token, rotation and registration
  statements hold. Developer applications: a held client (suspended or
  under review) whose review stands no longer takes a draft at once when it
  changes only fields outside the review, and a secret rotation that wrote
  nothing no longer counts against the daily limit `[ODVH1]`, `[ODVH2]`;
  `soc2.CC6.2` states the review rule for a standing review, unchanged.
  Boot checks (`[ORNI1]`, `[CVOB1]`, `[CVOB2]`): no row states them.
- **Audit rows** (`hipaa-security.164.312(b)`, `iso-27001.A.8.15`): no row
  states per-type syslog formats; records and what they carry are unchanged
  (a format named after a record type is now used, and a template prints
  every `{userid}`, `[SLTK1]`, `[SLTK2]`). The existing
  `oauth.token.revoked` (reason `issuance failed`) is also written when a
  failed refresh removes the access it minted.
- **Breach rows** (`gdpr.Art.33`, `gdpr.Art.34`, `hipaa-breach.164.404`,
  `soc2.P6.6`, `pipeda.s.10.1`, `swiss-nlpd.Art.24`): they already say the
  reverse index is advisory and the home core's storage authoritative; the
  report now says so when only the index disagrees with an existing row
  (`access.rowFound`) `[BSRD1]`.
- **Rows on webhooks and notifications**: signal-only delivery and its
  scopes are unchanged. A failed lookup while loading a webhook stopped the
  server worker (an unhandled rejection) and is now logged `[WHSE1]` to
  `[WHSE3]`; no row states it.
- **High-frequency series** (`iso-27001.A.8.3` "kept by design",
  `hipaa-security.164.312(a)(1)`): two first loads of one series event
  with two tokens at the same time could keep one token's cached
  permissions after the event was trashed or moved, until the cache entry
  expired, and a change made during a load could be cached over; both are
  closed `[MCIN1]`, `[MCIN2]`. No row states how soon a permission change
  reaches series reads and writes.
- **Other pseudonymisation rows** (`gdpr.Art.46`, `gdpr.Art.32`
  pseudonymisation bullet): they rest on the hashed mode; the exception is
  on `gdpr.Art.44` and the context note.
- **Other availability rows** (`iso-27001.A.8.21`, `iso-27001.A.8.6`): the
  DNS answer limits and routing cache are unchanged.
- **Platform unique values** (`[UVCD1]` to `[UVCD6]`: a release removes a
  value only while the account holds it, in one statement), access index
  logs (`[AIXW1]` to `[AIXW3]`), mail template status (`[MTS8]`), the
  bootstrap `lsc` description: no row states them.
- **Rights of the person**: no read, export or erasure path changes (the
  invitation rows are still re-assigned at rename and deletion).

Section B:
- **B.1**: no new API method, no new error id, no new audit method id.
  Behaviour changes: `accesses.create`, `accesses.update` (forced streams
  handed down; on update the `forcedStreams` entry is kept when left out and
  refused with `403 forbidden` when not held as sent),
  `GET /reg/admin/invitations` (`consumedBy` is the username token in hashed
  mode), and the OAuth2 endpoints of B.9.
- **B.9** (OAuth2): `/oauth2/token` refresh (DPoP key checked before the
  token is spent, `400 invalid_dpop_proof`; a failed write gives the token
  back, `500 server_error`), authorization-code exchange (any failure after
  the code is consumed removes the access minted at consent),
  `client_credentials` (session index row: revocable, introspectable),
  `/oauth2/revoke` (`421 wrong_core` for another core's token), client
  authentication at `/oauth2/token`, `/oauth2/introspect`, `/oauth2/revoke`
  (registered method only, `401 invalid_client`), registry rows (inline
  `jwks` refused off `private_key_jwt` on write), client revoke tombstones
  (unreadable fails closed), `X-Forwarded-Host` / `-Proto` read from the
  right, developer application drafts on held clients and the rotation
  count. No grant type or endpoint added.
- **B.11**: no new config key. Request headers: `X-Forwarded-Host` and
  `X-Forwarded-Proto` from a trusted proxy are read from their last entry
  (**BREAKING** for a chain of proxies that each append; the scheme of
  `X-Adapter-Base` follows): `hipaa-security.164.312(d)`,
  `iso-27001.A.8.26`. Platform DB: the invitation rows' `consumedBy` in
  hashed mode (`bin/platform-pii-migrate.js up` rewrites the rows written
  before, `bin/platform-pii-rotate.js` re-keys them): `gdpr.Art.44`,
  `context/cross-border-platformdb-implications.md`. No response header
  change; backups unchanged.
- **B.2 to B.8, B.10**: none.

At release:
1. **Merge.** If the branch is merged with its commits rewritten (squash or
   rebase), replace `e289f52e`, `fe2ae4e0`, `246f648c`, `5f1db8a0` and
   `a04cba2d` in the rows and this block with the master SHAs. If the merge
   changes a contract (forced streams on update, client authentication by
   method, the forwarded-header rule, the invitation consumer form),
   re-walk its sentences. If these fixes ship in the same release as the
   block above, replace "2.0.0-rc.102" with that version in the rows, the
   context note and both headings.
2. **Release.** Remove "not released at this walk" and "not released at this
   note's update" (the words may be split by line breaks) and keep the
   version; add the codes of the last column to the rows' `tests:`. Check
   the developer site pages the release adds (dev-site2 `docs/slice5-fixes`
   merged and published). Run `npm run validate` against the tag's tree,
   rename this heading with the tag and its date.
3. **Codes to check then**: every code of the last column and those cited
   above (`ODVH1`, `ODVH2`, `ORNI1`, `CVOB1`, `CVOB2`, `SLTK1`, `SLTK2`,
   `BSRD1`, `WHSE1` to `WHSE3`, `MCIN1`, `MCIN2`, `UVCD1` to `UVCD6`,
   `AIXW1` to `AIXW3`, `MTS8`) were read on the branch.
4. **Withdrawn before release.** The changes are independent: a change
   withdrawn is removed with its sentences and its codes.

Applied 2026-12-09, all the changes **released in 2.0.0-rc.102** (tag on
`a3cf38b0`; `e289f52e`, `fe2ae4e0`, `246f648c`, `5f1db8a0`, `a04cba2d` and
`3afe8c42` are in the tag under the same SHAs, nothing withdrawn):
1. **Merge.** The branch reached master by a fast-forward to `fbf892fb`
   (2026-12-08), without rewriting its commits: no SHA changed in the rows
   or this block, and no contract changed at the merge.
2. **Release.** "Not released at this walk" and "not released at this
   note's update" are removed from `iso-27001.A.8.3`, `A.8.14`, `A.8.26`,
   `hipaa-security.164.312(a)(1)`, `164.312(d)`, `soc2.CC6.3`,
   `gdpr.Art.44` and `context/cross-border-platformdb-implications.md`, the
   version kept. The codes of the last column joined the rows' `tests:`.
   The developer site pages (dev-site2 `docs/slice5-fixes`, merged on its
   default branch as `055fef8`) are on the published developer site
   (rebuilt 2026-12-09). `npm run validate` is clean against the tag's tree.
3. **Codes checked.** Every code of the last column and those of step 3 are
   in the tag's test files.

### Cross-account consent: what the plugin's own accesses may write, the offer's app scope, accepts and scope updates run again, incoming revokes retried (open-pryv.io 2.0.0-rc.102, tag on `a3cf38b0`, released 2026-12-09; rows walked 2026-12-08)

**Where the work lives.** open-pryv.io branch `docs/jsdoc-cmc`, to be merged
to master before 2.0.0-rc.102 (commits `099ee44e`, `262ee92b`, `0c49c480`,
`00514af1`, on top of the comments-only pass `8fb9f660`). Code:
`components/cmc/src/cmcAcceptAccessGate.ts`, `capabilityMintHook.ts`
(`offerScopeOf`), `capability.ts` (`originStreamId`),
`handleIncomingAccept.ts`, `handleAccept.ts`, `handleSystem.ts`,
`handleRevoke.ts` (`replayWriterOf`), `handleIncomingRevoke.ts`,
`dispatch.ts`, `retryQueue.ts`, `handleMemberRevoke.ts`,
`relationshipKey.ts`, `errorIds.ts`,
`components/business/src/accesses/AccessLogic.ts`. Public evidence:
CHANGELOG-v2 `## Unreleased`, "Security (CMC): what the plugin's own accesses
may write, the offer's origin stream, accepts and scope updates run again"
(with its "For integrators" paragraph) and "Fixes (CMC): forced streams on
scope updates, incoming revokes retried, error ids, group accounts";
CHANGELOG-v2-back "Security (CMC): write gates and re-runs judged like first
runs" and "Fixes (CMC): scope updates, incoming revokes, error ids, group
accounts". Integrator wording in `components/cmc/IMPLEMENTERS-GUIDE.md`
(Step 2 "Where the request is written: the invite's app scope", error
catalogue) and the `@pryv/cmc` `errorIds` mirror (lib-js `master`, not
published at this walk).

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged (gdpr Art.7 is a reviewed row: the added prose awaits the next
review pass). Rows say "2.0.0-rc.102" with the commits and "not released at
this walk"; context notes say "not released at this note's update". Test
codes stay in prose until the release step. Codes with a hyphen
(`CMCAUTH-ACC-CP`, `CMCAUTH-CAP`, `CMCAUTH-CP`, `CMCIL-B`) do not fit the
`tests:` pattern and stay in prose only.

| Scope | Ref | What changed | To add to `tests:` at the release |
|---|---|---|---|
| gdpr | Art.7 | a revocation received from the counterparty whose delete failed is retried until the accesses are gone (was only logged, token still valid); counterparty user names matched in any case; the plugin's accesses write only the type each delivers (no accept by a relationship access, no refuse outside the inbox); accepts and scope updates re-run judged against their writer and the offer; forced streams kept; the offer's app scope always server-set, an invite outside `:_cmc:apps:*` from the personal token only; an invite-link accept scoped from the offer alone | `ZKIR1`, `ZKIR2`, `ZKIR3`, `ZRVM1`, `ZRVM2`, `ZRVS1`, `ZRVS2`, `RKLC1`, `ZFRF1`, `ZFRF2`, `HARP1`, `HARP2`, `HARP3`, `ZKRW1`, `ZKRW2`, `ZKFS1`, `ZKFS2`, `ZKFS3`, `COSI1`, `COSI2`, `ZSCM1`, `ZSCM2`, `ZSCM3`, `ZSCM4`, `ZSCE1`, `ZSCE2`, `ZSCE3`, `ZRVS3` |
| gdpr | Art.32 | the same write gates and re-run checks, as an access-control (integrity) measure | `ZFRF2`, `HARP1`, `ZKRW1`, `ZSCE2`, `ZSCE3` |
| hipaa-security | 164.312(a)(1) | new paragraph "What the consent plugin's own accesses may write" | `ZFRF1`, `ZFRF2`, `ZSCM1`, `ZSCM2`, `ZSCM3`, `ZSCM4`, `ZSCE1`, `ZSCE2`, `ZSCE3`, `COSI1`, `COSI2`, `ZRVS3`, `HARP1`, `HARP2`, `HARP3`, `ZKRW1`, `ZKRW2`, `ZKFS1`, `ZKFS2`, `ZKFS3`, `ZKIR1`, `ZKIR2`, `ZKIR3`, `ZRVM1`, `ZRVS1` |
| hipaa-security | 164.308(a)(3)(ii)(C) | a member sweep whose only residuals no call can delete ends `completed`, listing them | `CSA10`, `CSA16`, `MRVU1` |
| iso-27001 | A.6.5 | the same, on the group-account offboarding paragraph | `CSA10`, `MRVU1` |
| soc2 | CC6.3 | modification and removal of cross-account access: re-runs judged against the writer, forced streams kept, received removals retried | `HARP1`, `HARP2`, `HARP3`, `ZKRW1`, `ZKRW2`, `ZKFS1`, `ZKFS2`, `ZKFS3`, `ZKIR1`, `ZKIR2`, `ZKIR3` |

Also updated: `context/cmc-consent-primitives.md` (gates section: the
plugin's own accesses exempt only for the type each delivers, the refuse
outside the inbox, re-runs judged like first runs, forced streams on scope
updates; "The offer is the requester core's": the app scope server-set;
"One app-code on both sides": a correction, since `requesterMeta.appId` names
the scope of an owner's invite written outside the app streams and the
`originStreamId` was client-chosen there up to 2.0.0-rc.101; the withdrawal
paragraph: the receiving side of a revocation retried, user names in any
case), `context/workforce-access-patterns.md` (Pattern 3: a `completed`
sweep can list residuals).

Walked without change:
- **`iso-27001.A.8.3`**: the forced streams handed down to child accesses
  are walked by the block "Forced streams handed down, OAuth2 revocation and
  client authentication, forwarded headers read from the right, invitation
  consumers in hashed mode, hosted sites of unavailable cores" on the branch
  `walk/slice5-fixes` (not merged at this walk). The CMC part (a grant keeps
  them on a re-run, a scope update keeps the grant's) is stated on
  `hipaa-security.164.312(a)(1)`, `soc2.CC6.3` and `gdpr.Art.7`, not on
  A.8.3, so the two walks do not touch the same lines.
- **B.8 rows not changed** (`hipaa-security.164.312(d)`, `soc2.CC6.1`,
  `soc2.CC6.2`, `iso-27001.A.5.15`, `iso-27001.A.5.16`): they state who
  authenticates and the identity of the counterparty, unchanged; the token
  classes accepted on consent writes are stated on `gdpr.Art.7`,
  `gdpr.Art.32` and `hipaa-security.164.312(a)(1)`. `A.5.15` keeps its
  group-account paragraph (the revoke gate of 2.0.0-rc.96); the new gates
  are pointed to from `hipaa-security.164.312(a)(1)`.
- **`iso-27001.A.5.18`** ("residuals recorded, retried by the retry loop and
  the periodic pass"): still true for residuals a call can delete; the
  `completed` outcome is on A.6.5 and `hipaa-security.164.308(a)(3)(ii)(C)`.
- **Error ids** (`cmc-back-channel-create-failed`,
  `cmc-capability-access-not-found` and its retry status,
  `cmc-invalidate-link-failed`, `CmcErrorIds` complete) `[IA07]`,
  `[CMCIL-B]`, `[ZKIL1]`, `[ZRVIL1]`, `[IR04]`, `[ZFNR1]`; the incoming
  accept that cannot heal a same-name relationship access failing retryable
  `[HIAH1]`; a delegate token issued while its access is deleted answering
  `502 delegation-creation-failed` `[ZRVPM1]`; the member mint lock freed by
  its own holder only; the `events.delete` guard on `:_cmc:_internal` for a
  personal token (the route already answered `404`): no row states these
  names or paths; no consent, access or erasure statement changes.
- **Delegation rows** (`context/delegation-model.md`, `gdpr.Art.7` delegate
  paragraphs): the delegation gates are unchanged; the `502` is an error
  shape.
- **`context/code-security-review-2026.md`**: lists the review's fix areas;
  these fixes are reported through SECURITY-AUDIT at the release, not as
  review findings.

Section B:
- **B.1**: no new API method. Behaviour changes on `events.create` of
  `consent/request-cmc` with a capability (`400 invalid-operation`, new ids
  `cmc-capability-request-app-scope-required` and
  `cmc-capability-request-app-id-invalid`), of `consent/accept-cmc` and
  `consent/scope-update-cmc` by a plugin access (`cmc-accept-requires-personal-token`
  where a relationship access posts an accept on `:_cmc:inbox`, was
  `cmc-event-type-not-allowed`), of `consent/refuse-cmc` by a relationship
  access outside the inbox (`cmc-event-type-not-allowed`). Recorded on
  triggers: `cmc-insufficient-permissions`, `cmc-handler-writer-unreadable`
  (retryable), `cmc-dispatch-handler-threw` on a received revoke (was
  `delivered`), `cmc-revoke-delete-failed` with `failedAccessIds` /
  `failedPairings` / `incomingRevoke` on a received revoke,
  `cmc-incoming-accept-back-channel-update-failed`,
  `cmc-back-channel-create-failed` (was
  `cmc-incoming-accept-back-channel-create-failed`),
  `cmc-capability-access-not-found` (was `capability-access-not-found`), not
  retried, `cmc-invalidate-link-failed`. `delegation-creation-failed` (`502`)
  where an unexpected error answered.
- **B.8** (token classes on consent-bearing writes): the plugin's own
  accesses narrowed to the type each delivers; an invite outside
  `:_cmc:apps:*` personal-token only. Rows walked as above.
- **B.2** (event types): none (`consent/*` formats unchanged). **B.11**: no
  config key, no response header, no platform DB row; backups unchanged.
- **B.3 to B.7, B.9, B.10**: none.

At release:
1. **Merge.** If `docs/jsdoc-cmc` is merged with its commits rewritten
   (squash or rebase), replace `099ee44e`, `262ee92b`, `0c49c480` and
   `00514af1` in the rows, the context notes and this block with the master
   SHAs. If the merge changes a contract (which tokens may write which
   consent type, the app code rule, the error ids), re-walk its sentences.
2. **Release.** This block assumes 2.0.0-rc.102. If the branch ships in
   another release, replace "2.0.0-rc.102" (and "up to 2.0.0-rc.101") in the
   rows, the context notes and this heading. Remove "not released at this
   walk" and "not released at this note's update" (the words may be split by
   line breaks) and keep the version; add the codes of the last column to the
   rows' `tests:`. Check the IMPLEMENTERS-GUIDE wording and the developer site
   pages the release adds. Run `npm run validate` against the tag's tree,
   rename this heading with the tag and its date.
3. **Codes to check then**: every code of the last column and those in
   prose only (`CMCAUTH-ACC-CP`, `CMCAUTH-CAP`, `CMCAUTH-CP`, `CMCIL-B`,
   `IA07`, `ZKIL1`, `ZRVIL1`, `IR04`, `ZFNR1`, `HIAH1`, `ZRVPM1`, `CSA11`)
   were read on the branch head `00514af1`.
4. **Withdrawn before release.** The changes are independent: a change
   withdrawn is removed with its sentences and its codes.

Applied 2026-12-09, all the changes **released in 2.0.0-rc.102** (tag on
`a3cf38b0`; `099ee44e`, `262ee92b`, `0c49c480`, `00514af1` and `8fb9f660`
are in the tag under the same SHAs, nothing withdrawn):
1. **Merge.** `docs/jsdoc-cmc` reached master by a fast-forward to
   `00514af1` (2026-12-08), without rewriting its commits: no SHA changed in
   the rows, the context notes or this block, and no contract changed at the
   merge.
2. **Release.** "Not released at this walk" and "not released at this
   note's update" are removed from `gdpr.Art.7`, `gdpr.Art.32`,
   `hipaa-security.164.312(a)(1)`, `164.308(a)(3)(ii)(C)`,
   `iso-27001.A.6.5`, `soc2.CC6.3`, `context/cmc-consent-primitives.md` and
   `context/workforce-access-patterns.md`, the version kept. The codes of the
   last column joined the rows' `tests:`; the hyphenated codes stay in
   prose. The IMPLEMENTERS-GUIDE wording (Step 2 "Where the request is
   written: the invite's app scope", the error catalogue) is in the tag. The
   developer site pages (dev-site2 `docs/cmc-fixes`, merged on its default
   branch as `c0e1062`) are on the published developer site (rebuilt
   2026-12-09). The `@pryv/cmc` `errorIds` mirror is on lib-js `master`,
   not yet published to npm at this step. `npm run validate` is clean
   against the tag's tree.
3. **Codes checked.** Every code of the last column and the prose codes of
   step 3 are in the tag's test files.

### Account delegation: reserved records not forgeable through `events.update`, owner-written consent triggers, cancels racing an accept; log masking, inter-worker messages, previews cache (open-pryv.io 2.0.0-rc.102, tag on `a3cf38b0`, released 2026-12-09; rows walked 2026-12-08)

**Where the work lives.** open-pryv.io branch `docs/jsdoc-misc`, to be merged
to master before 2.0.0-rc.102 (commits `1639bcf2`, `6742ca79`, `1d721b76`,
`80b95a57`, `07e62c93`, on top of the comments-only pass `1af32eaa` and the
test-code renames `ee87aad2`; branch head `717664e9`). Code:
`components/delegation/src/hooks.ts` (`createEventsUpdateGuardHook`,
`createDelegatedGrantGuardHook`), `attach.ts` (`sweepRacedGrants`,
`cancelInvite`), `detach.ts`, `patMint.ts` (`handleIssueToken`), `store.ts`,
`components/api-server/src/methods/events.ts` (update chain),
`components/boiler/src/logging.ts` (`SENSITIVE_PAIR_REGEXP`,
`SENSITIVE_QUERY_REGEXP`), `components/messages/src/tcp_pubsub.ts`, the
previews server cache. Public evidence: CHANGELOG-v2 `## Unreleased`,
"Operator notices: ... previews, delegation records, inter-worker messages,
config order", "Security (delegation): an event updated into the delegation
namespace", "Fixes: account delegation, previews, registration password
message"; CHANGELOG-v2-back "Security (delegation): events.update judged on
the updated event", "Fixes: account delegation, inter-worker messages,
boiler, log masking, previews cache".

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged (gdpr Art.7 is a reviewed row: the added prose awaits the next
review pass). Rows say "2.0.0-rc.102" with the commits and "not released at
this walk"; context notes say "not released at this note's update". Test
codes stay in prose until the release step.

| Scope | Ref | What changed | To add to `tests:` at the release |
|---|---|---|---|
| hipaa-security | 164.312(a)(1) | `events.update` judged on the updated event: no move into `:_delegation:*`, no `delegation/*` type, any token (records forged before stay; the changelog query lists them); a pending invite cancelled while its delegate obtained a token removes that token, its grants and the control access; the grant paths refuse a delegation-derived `events.update` into an offer or scope update, or of one the individual wrote | `DEU04`, `DEU05`, `DEU06`, `DUPG1`, `DUPG2`, `DUPG3`, `DUPG4`, `DUPG5`, `DDG05`, `DCRC1`, `DCRC2`, `DCRC3`, `DCRC4`, `DCRC5`, `DCOL1` |
| iso-27001 | A.5.15 | the same, short, pointing to `hipaa-security.164.312(a)(1)` | `DEU04`, `DUPG1`, `DUPG5`, `DDG05`, `DCRC3`, `DCRC4` |
| soc2 | CC6.1 | the namespace guard on `events.update`, the cancel race, short | `DEU04`, `DUPG1`, `DCRC3`, `DCRC4` |
| gdpr | Art.32 | the namespace guard on `events.update`, on the delegate-account control bullet | `DEU04`, `DUPG1` |
| gdpr | Art.7 | a delegation-derived token can no longer reach `consent/request-cmc` / `consent/scope-update-cmc` through `events.update`, nor edit one the account holder wrote | `DDG05`, `DUPG4`, `DUPG5` |
| iso-27001 | A.8.15 | log masking: a URL quoted in a log message no longer keeps its credential query values (only `auth=` was masked there); credential pairs with spaces around the separator or escaped quotes masked; log retention advice extended | `BLSP1`, `BLQK1` |

Also updated: `context/delegation-model.md` ("Namespace guard posture": the
`events.update` gap up to 2.0.0-rc.101 and the records it may have left;
"How a relationship was made": "no client can write a delegation record"
held through `events.update` only from 2.0.0-rc.102; new paragraph "A pending
invite ended while it is accepted"; "Grant paths a delegation may not use":
the `events.update` gap), `context/cmc-consent-primitives.md` (the
delegation-token paragraph: the same `events.update` gap).

Walked without change:
- **Other delegation statements** (`gdpr.Art.8` guardian paragraphs,
  `hipaa-privacy` personal-representative row, `docs/pryv-primitives.md`
  `delegation`): they state the delegate token and the teardown, not the
  namespace write rule. `acceptAttach` dropping a request the controlled
  account no longer holds `[DA404]`, `[DA405]`, `getToken` marking a
  relationship answered inactive `stale` `[DGTS1]`, `cancelInvite` on a stale
  relationship `[DSTM1]`, removals matched by error id `[DIGN1]`, `[DIGN2]`,
  a failed session end at detach logged `[DSDF1]`: no row states them.
- **Controlled-account creation** (`context/delegation-model.md` "Creating a
  controlled account", `hipaa-security.164.312(b)` `account.created`):
  `createAccount` now writes the delegate's record with one retry and, when
  it still fails, answers `502 delegation-creation-failed` and removes the
  account it created on the same core (its name and any invitation token
  given back) `[DCMW1]` to `[DCMW5]`, `[DUCA1]`; an account created on
  another core stays, with its relationship. No row states the failure path;
  the policy statements are unchanged.
- **Availability and capacity rows** (`iso-27001.A.8.6`, `iso-27001.A.8.14`,
  `context/rate-limiting-and-dos-protection.md`): no row states the
  inter-worker message broker. The client now gives up on a broker port that
  never answers (`2000 ms`, warns, retries) and keeps queued messages in
  order; the broker disconnects a subscriber holding more than 32 MiB unread,
  which reconnects and flushes its caches `[TCWT1]` to `[TCWT4]`, `[TCFP]`,
  `[TCFU1]`, `[TCBL1]`.
- **Previews** (`iso-27001.A.8.6` preview limits, audit rows excluding
  preview reads): limits and audit scope unchanged. Previews are cached by
  rendered size (two shapes of one event's image no longer share a file),
  a `w` / `h` equal to a standard size is used as is, a failed last-access
  stamp no longer answers an error `[PVSD1]`, `[PVGK1]`, `[PVLA1]`; the
  nightly clean-up also removes stale `.tmp` files and empty directories
  below `storages:engines:filesystem:previewsDirPath`, which must therefore
  be dedicated to previews (operator notice) `[PVCU1]` to `[PVCU4]`. No row
  states the cache naming or its clean-up; the earlier cache files are
  removed once older than `eventFiles:previewsCacheMaxAge`.
- **Configuration and boot** (`[BCTY1]`, `[BCAL1]`, `[BCAF1]`: no stray root
  key, the console alignment key, a failed config source logged and fatal),
  the registration `password-invalid` message stating 6 to 100 characters
  `[ERPW1]`, `treeUtils` `[TRCR1]`, `[TRCR2]`, dead code removed, `AGENTS.md`
  config order: no row states them; the password rule itself is unchanged.
- **`context/code-security-review-2026.md`**: lists the review's fix areas;
  these fixes are reported through SECURITY-AUDIT at the release.

Section B:
- **B.1**: no new API method, no new error id, no new audit method id.
  Behaviour changes: `events.update` (`400 invalid-operation`,
  `delegation-reserved-stream` for an update into the delegation namespace
  or to a `delegation/*` type; `delegation-grant-requires-owner` for a
  delegation-derived update of a gated consent type, stored or new),
  `delegations.cancelInvite` and the pending branch of
  `delegations.detachDelegate` (raced delegate token and grants removed),
  `delegations.getToken` (`410 delegation-not-active` when the relationship
  ended during the issue; `stale` marking), `delegations.acceptAttach`,
  `delegations.createAccount` (`502 delegation-creation-failed`, same-core
  undo), the core-to-core controlled status call (`410
  delegation-not-active`).
- **B.8** (token classes on consent-bearing writes): delegation-derived
  tokens refused on `events.update` of `consent/request-cmc` /
  `consent/scope-update-cmc`, stored or new type. Rows walked as above.
- **B.11**: no new security-relevant config key (`logs:console:format:align`
  is the existing alignment key; `aligned` no longer read). Log masking
  extended (`iso-27001.A.8.15`). Operator notice: `previewsDirPath` must be
  dedicated to previews. No response header, no platform DB row; backups
  unchanged.
- **B.2 to B.7, B.9, B.10**: none.

At release:
1. **Merge.** If `docs/jsdoc-misc` is merged with its commits rewritten
   (squash or rebase), replace `1639bcf2`, `1d721b76` and `07e62c93` in the
   rows, the context notes and this block (and `6742ca79`, `80b95a57` in
   this block) with the master SHAs. If the merge changes a contract (the
   `events.update` refusals and their error ids, the cancel sweep, the log
   masking forms), re-walk its sentences.
2. **Release.** This block assumes 2.0.0-rc.102. If the branch ships in
   another release, replace "2.0.0-rc.102" (and "up to 2.0.0-rc.101") in the
   rows, the context notes and this heading. Remove "not released at this
   walk" and "not released at this note's update" (the words may be split by
   line breaks) and keep the version; add the codes of the last column to the
   rows' `tests:`. Run `npm run validate` against the tag's tree, rename this
   heading with the tag and its date.
3. **Codes to check then**: every code of the last column and those in prose
   only (`DA404`, `DA405`, `DGTS1`, `DSTM1`, `DIGN1`, `DIGN2`, `DSDF1`,
   `DCMW1` to `DCMW5`, `DUCA1`, `DCSA1`, `DCSA2`, `TCWT1` to `TCWT4`, `TCFP`,
   `TCFU1`, `TCBL1`, `PVSD1`, `PVGK1`, `PVLA1`, `PVCU1` to `PVCU4`, `BCTY1`,
   `BCAL1`, `BCAF1`, `ERPW1`, `TRCR1`, `TRCR2`) were read on the branch head
   `717664e9`; `DCRC3` and `DCRC4` are titles built from a table in
   `components/delegation/test/patMint.test.js`.
4. **Withdrawn before release.** The changes are independent: a change
   withdrawn is removed with its sentences and its codes.

Applied 2026-12-09, all the changes **released in 2.0.0-rc.102** (tag on
`a3cf38b0`; `1639bcf2`, `6742ca79`, `1d721b76`, `80b95a57`, `07e62c93`,
`1af32eaa` and `ee87aad2` are in the tag under the same SHAs, nothing
withdrawn):
1. **Merge.** `docs/jsdoc-misc` reached master by a fast-forward to
   `9b673823` (2026-12-09), without rewriting its commits: no SHA changed in
   the rows, the context notes or this block, and no contract changed at the
   merge.
2. **Release.** "Not released at this walk" and "not released at this
   note's update" are removed from `hipaa-security.164.312(a)(1)`,
   `iso-27001.A.5.15`, `A.8.15`, `soc2.CC6.1`, `gdpr.Art.7`, `gdpr.Art.32`,
   `context/delegation-model.md` and `context/cmc-consent-primitives.md`, the
   version kept. The codes of the last column joined the rows' `tests:`,
   except `DCRC3` and `DCRC4`: they are built from a table, so no test file
   holds them bracketed, and the rows list the enclosing `DCRC` instead
   (`DCRC1`, `DCRC2`, `DCRC5` as they are). The developer site pages
   (dev-site2 `docs/misc-fixes`, merged on its default branch as `937c5bf`)
   are on the published developer site (rebuilt 2026-12-09). `npm run
   validate` is clean against the tag's tree.
3. **Codes checked.** Every code of the last column and the prose codes of
   step 3 are in the tag's test files (`DCRC3`, `DCRC4` as table entries
   under `[DCRC]`).

### Uploads during an erasure, restore checked before writing, backup decryption bound to the run, one platform DB cluster (open-pryv.io 2.0.0-rc.103, tag on `1ef07405`, released 2026-12-09; rows walked 2026-12-09)

**Where the work lives.** open-pryv.io master `dcc66660` (the storage engines
doc pass and engine fixes, merged into master after the 2.0.0-rc.101 tag; it
ships in 2.0.0-rc.103). Code: `components/business/src/auth/deletion.ts`
(erasing mark when the record is held, step `deleteAttachmentsAgain`),
`storages/interfaces/_shared/userLocalDirectory` (`markErasing`,
`refuseErasedAccount`, `announceErasureMarks`), the filesystem, s3 and
PostgreSQL file engines (check before the save, check again once stored),
`RestoreOrchestrator._precheckImports`, the strict `importAll` /
`insertMany` of both engines, `interfaces/baseStorage/UserAccountStorage.ts`
(`storeKeyValuesAsValues`, `storeKeyValuesFormat: 2`), the backup's
`decrypt-backup.mjs`, `storages/engines/rqlite` (`raftStartMode`, `-join`),
`config/default-config.yml` (`storages.engines.rqlite.bootstrapCluster`).
Public evidence: CHANGELOG-v2 `## Unreleased`, "Operator notices: ...
SQLite users index, rqlite, restore", "Fixes: restore onto existing data,
cleared account fields, uploads during an erasure", "Fixes: access rename
conflicts, series batch on PostgreSQL, platform prefix scans, attachments,
backup decryption"; CHANGELOG-v2-back "Storage engines, storage, mall and
cache: doc comments read against the code, engine parity fixes". Developer
site wording on dev-site2 `main` `9d19276` (change log 2.0.0-rc.103, backup
and single-node-to-cluster pages, reference), not published at this walk.

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Rows say "2.0.0-rc.103" with the commit and "not released at this
walk"; context notes say "not released at this note's update". Test codes
stay in prose until the release step.

| Scope | Ref | What changed | To add to `tests:` at the release |
|---|---|---|---|
| gdpr | Art.17 | uploads during an erasure: the erasing mark set before any step (every attempt, announced to the workers), every file engine refusing a save for a marked unindexed account and checking a stored save again, the late purge `deleteAttachmentsAgain` | `ERAF1`, `ERAF2`, `ERAF3`, `ERAF4`, `ERAF5`, `S3ER1`, `S3ER2`, `PGEF3`, `PGEF4`, `FSEF2`, `ERUR1`, `ERUR2`, `ERUR3`, `ERUR4`, `ERUR5` |
| iso-27001 | A.8.10 | the same, short, pointing to gdpr.Art.17 | `ERAF1`, `ERAF4`, `S3ER1`, `S3ER2`, `PGEF3`, `PGEF4`, `FSEF2`, `ERUR1`, `ERUR2`, `ERUR3`, `ERUR4` |
| hipaa-security | 164.308(a)(7)(ii)(A) | restore checked before anything is cleared or written; strict import on both engines; store key-values restored as they were across engines; `decrypt-backup.mjs` reports a run missing its `encryption.json`, binds every file of a run copied out of its chain to the run's authenticated identity, notice under `--ignore-damaged` | `RSPC1`, `RSPC2`, `RSPC3`, `RSPC4`, `USIM1`, `USIM2`, `ASIM1`, `ASIM2`, `ASIM3`, `EVIM1`, `EVIM2`, `UAIM1`, `UAKV1`, `UAKV2`, `UAKV3`, `BKKV1`, `BKKV2`, `BKKV3`, `BKKV4`, `BKCS3`, `BKCS3B`, `BKCS3C`, `BKCS4` |
| iso-27001 | A.8.13 | the same, short, pointing to hipaa-security.164.308(a)(7)(ii)(A) | `RSPC1`, `RSPC2`, `RSPC3`, `RSPC4`, `UAKV1`, `UAKV2`, `UAKV3`, `BKKV1`, `BKKV2`, `BKKV3`, `BKKV4`, `BKCS3`, `BKCS3B`, `BKCS3C`, `BKCS4` |
| iso-27001 | A.8.14 | a voting core with an empty Raft data dir joins the running cluster and never bootstraps a second one; new key `storages.engines.rqlite.bootstrapCluster` added to `config_keys:` (done at this walk) | `RQJN1`, `RQJN2`, `RQJN3`, `RQJN4`, `RQJN5` |

Also updated: `context/operator-backup-coverage.md` (new section "Restore
checked first, store values across engines, the decryption script"),
`context/rate-limiting-and-dos-protection.md` (a custom storage engine
implements `baseStorage` interface version 4 and the other new interface
versions).

Walked without change:
- **Other erasure rows** (`soc2.CC6.5`, `soc2.P4.3`, `soc2.C1.2`,
  `ccpa`, `context/data-retention-operator-owned.md`):
  they state the account erasure and its completion at a later pass
  (`[ADSW19]`), not its steps, which are on gdpr.Art.17 and
  iso-27001.A.8.10; their claim holds, now also for an upload in flight. The erasure ledger rows:
  "every erasure leaves one record" holds; `stepsCompleted` lists one more
  step (`deleteAttachmentsAgain`), no row lists the steps.
- **Other backup rows** (`hds.Activity.5`, `soc2.PI1.5`, `soc2.A1.2`,
  `hipaa-security.164.308(a)(7)(ii)(B)`, the `backup-restore` primitive,
  `context/encrypted-offhost-backups.md`): they state the file table, the
  signed runs and `--inspect --verify-files`, unchanged; the pre-check and
  the script changes are stated on hipaa-security.164.308(a)(7)(ii)(A) and
  iso-27001.A.8.13. A backup refused by the pre-check is refused before
  anything is written, which no row contradicts.
- **Availability rows of B.11** (`gdpr.Art.32` §1(b), `soc2.A1.2`,
  `hipaa-security.164.308(a)(7)(ii)(B)`, `iso-27001.A.8.22`): they state
  non-voters by default and three voters for leader failover; the
  empty-voter join is stated on iso-27001.A.8.14. No row describes how a
  voter starts.
- **Access, password reset and storage parity changes**: `accesses.update`
  answering `409 item-already-exists` for a rename onto another live access
  (`[ACRN1]`, `[ASC10]`, `[ASC11]`), one live password-reset token per
  account on PostgreSQL (`[PRGC1]`, `[PGPR1]`, `[PGPR2]`), the PostgreSQL
  attachment read failing on a mid-read delete (`[EFRD1]`, `[PGEF5]`), the
  PostgreSQL series batch with a repeated deltaTime (`[SRDUP]`, `[HBDUP]`),
  the SQLite users index one username per user id (`[SQUI1]` to `[SQUI3]`,
  `[ULUQ1]`, `[ULUQ2]`), platform prefix scans exact (`[KPFX1]` to
  `[KPFX5]`), the stream path columns dropped (`[PGSP1]`, `[PGSP2]`,
  `[SQSP1]`), the audit storage contract aligned (`[AUDP1]` to `[AUDP5]`):
  no row states them; the rows naming the password-reset token
  (iso-27001.A.5.17, A.8.5) state how it is generated, mailed and stored,
  unchanged.
- **`context/code-security-review-2026.md`**: lists the review's fix areas;
  these fixes come from a doc-comment pass of the storage layer, not the
  review.

Section B:
- **B.1**: no new API method, no new error id, no new audit method id.
  Behaviour changes: `accesses.update` (`409 item-already-exists`, the
  answer `accesses.create` gives), `events.getAttachment` on PostgreSQL file
  storage (error instead of a short body), `hfs.addBatch` on PostgreSQL (a
  repeated deltaTime keeps the last point, was `500`),
  `account.requestPasswordReset` (one live token per account on
  PostgreSQL), `events.get` (an account field cleared to null is no longer
  listed with `content: null`).
- **B.3**: no new engine; storage interface versions bumped (`baseStorage`
  4, `seriesStorage` 2, `fileStorage` 2, `auditStorage` 2): an engine
  maintained elsewhere must declare them to load.
- **B.11**: new config key `storages.engines.rqlite.bootstrapCluster` (per
  core, public, default false): walked on the availability rows above,
  added to `iso-27001.A.8.14` `config_keys:`. Platform DB: rqlite start
  mode (`-join` for an empty voter); prefix scans exact. Backups: account
  file marker `storeKeyValuesFormat: 2`, restore pre-check, the decryption
  script; no manifest format bump. Operator notices: PostgreSQL migration
  `20261209_120000_drop_stream_paths` (run `bin/migrate.js up` first with
  `migrations.autoRunOnStart: false`), SQLite users index refusal at start.
  No response header.
- **B.2, B.4 to B.10**: none.

At release:
1. **Release.** This block assumes 2.0.0-rc.103. If the work ships in
   another release, replace "2.0.0-rc.103" in the rows, the context notes
   and this heading. Remove "not released at this walk" and "not released
   at this note's update" (the words may be split by line breaks) and keep
   the version; add the codes of the last column to the rows' `tests:`.
   Check that dev-site2 `9d19276` was published with the release. Run
   `npm run validate` against the tag's tree, rename this heading with the
   tag and its date.
2. **Codes to check then**: every code of the last column was read on
   master `dcc66660`.
3. **Withdrawn before release.** The changes are independent: a change
   withdrawn is removed with its sentences and its codes.

Applied 2026-12-09, all the changes **released in 2.0.0-rc.103** (tag on
`1ef07405`; master `dcc66660` is in the tag, nothing withdrawn):
1. **Release.** "Not released at this walk" and "not released at this
   note's update" are removed from `gdpr.Art.17`, `iso-27001.A.8.10`,
   `A.8.13`, `A.8.14`, `hipaa-security.164.308(a)(7)(ii)(A)`,
   `context/operator-backup-coverage.md` and
   `context/rate-limiting-and-dos-protection.md`, the version kept. The
   codes of the last column joined the rows' `tests:`. `USIM1`, `USIM2`,
   `ASIM1` to `ASIM3`, `UAIM1`, `UAKV1` to `UAKV3` (the base storage
   conformance suites, `storages/interfaces/baseStorage/conformance/`) and
   `BKCS3`, `BKCS3B`, `BKCS3C`, `BKCS4`
   (`storages/test/backup-encryption.test.js`) are in no folder
   `scripts/validate.js` read: its test-code glob now also reads
   `storages/test` and `storages/interfaces/*/conformance`. The developer
   site pages (dev-site2 `9d19276`, `974af41`) are on the published
   developer site (rebuilt 2026-12-09, the change log section marked
   released). `npm run validate` is clean against the tag's tree and
   against open-pryv.io master.
2. **Codes checked.** Every code of the last column is in the tag's test
   files.

### Command-line tools: pepper rotation, backup and restore, secrets in install logs, observability headers, check-config, operator revocations recorded, refused arguments, bootstrap join (open-pryv.io 2.0.0-rc.103, tag on `1ef07405`, released 2026-12-09; rows walked 2026-12-09)

**Where the work lives.** open-pryv.io master `63564673` (branch
`docs/jsdoc-bin` merged with its commits kept: `adaaf287`, `6a674404`,
`0567acf9`, `39093eba`, on top of the comments-only pass `869d605a`; the
bootstrap staging test codes renamed in `da89dd64`). Code: `bin/platform-pii-rotate.js`,
`components/platform/src/piiRotation.ts`, `accessIndex.ts`
(`rotateAccessIndexOwners`), `bin/backup.js`,
`components/business/src/backup/restoreCleanup.ts`, `bin/init.js`,
`bin/observability.js`, `bin/check-config.js`,
`config/plugins/config-validation.js`, `bin/platform-config.js`,
`bin/hfs-author-scrub.js`,
`components/api-server/src/methods/helpers/accessWriteAudit.ts`,
`bin/master.js`, `components/business/src/bootstrap/applyBundle.ts`,
`scripts/docker-entrypoint.sh`, `bin/dns-records.js`,
`bin/oauth-client.js`, `bin/bootstrap.js`, `bin/reconcile-user-cores.js`,
`bin/sso-link.js`, the `--user` and `--config` parsing of the other tools.
Public evidence: CHANGELOG-v2 `## Unreleased`, "Operator notices: ...,
command-line tools" (usage errors exit 1, pepper rotation, check-config,
`--bootstrap-config-dir`, the backup kept after a restore), "Security
(command-line tools): secrets on a scripted install, observability headers,
`--user` without a value", "Fixes: command-line tools (install wizard,
backup, check-config, pepper rotation, bootstrap, migrations, operator
tools)"; CHANGELOG-v2-back "Command-line tools: shared helpers, exports for
tests, help texts".

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged (no reviewed row touched). Rows say "2.0.0-rc.103" with the
commits and "not released at this walk"; context notes say "not released at
this note's update". Test codes stay in prose until the release step. Codes
with a hyphen (`PROT-01` to `PROT-03`, the pepper-rotation logic tests) do
not fit the `tests:` pattern and stay out of the rows.

| Scope | Ref | What changed | To add to `tests:` at the release |
|---|---|---|---|
| gdpr | Art.32 | pseudonymisation bullet: a pepper rotation re-keys every platform row an account owns (aliases and their routing rows, every address, breach-scope index rows, its name reservation; they stayed under the retired pepper up to 2.0.0-rc.102); sign-in bindings deleted; a wrong `--old-pepper` refused before any write; new backup after a rotation | `PRKY1`, `PRKY2`, `PRKY3`, `PRKY4`, `PRKY5`, `PRKY6`, `PRKY7`, `PRKE1`, `PRKE2`, `PRKE3`, `PRCL1`, `PRCL2`, `PRCL3`, `PRCL4` |
| iso-27001 | A.8.13 | new paragraph "Mistyped arguments and the restored backup": unknown option and `--user` without value exit 1; backup kept unless the restore fully succeeded; check scheduled jobs; new backup after a pepper rotation | `BKUA1`, `BKUA2`, `RSCL1`, `RSCL2`, `RSCL3`, `RSCL4`, `RSCL5` |
| soc2 | A1.2 | "One open-pryv.io 2.0.0-rc.103 change to plan for", pointing to A.8.13 | none (the row has no `tests:`; it derives from A.8.13) |
| hipaa-security | 164.308(a)(7)(ii)(B) | new paragraph "The recovery commands": the backup kept, usage errors, a Docker `--bootstrap` join as the non-root server user completes, `--bootstrap-config-dir` elsewhere refused, join token unused on both refusals | `RSCL1`, `RSCL2`, `RSCL3`, `RSCL4`, `RSCL5`, `BKUA1`, `BKUA2`, `BQMA1`, `APBF1`, `APBF2` |
| iso-27001 | A.5.17 | new paragraph "Secrets in install logs and the observability credential": init secrets printed only in a fully interactive run (rotate after a scripted install whose log is kept); `set-header` no longer copies a core's local headers into the cluster-wide store, `show` flags those copied before | `INWR1`, `INWR8`, `OC12`, `OC14` |
| iso-27001 | A.8.9 | new paragraph "Checking a configuration before a restart": check-config runs the boot checks, warns where the boot warns, `oauth.issuer` that can never work stays a problem; `platform-config import` / `revert` refuse a ledger retention shortening before any write | `CKBV1`, `CKBV2`, `CKBV3`, `CKBV4`, `CKBV5`, `CKOI4`, `BQPC1` |
| iso-27001 | A.8.18 | overview: arguments the tools would misread refused before opening storage (`--user` without value on eight tools, flags a command does not take, `--yes false`), `dns-records delete --dry-run` writes nothing, `--config` taken by seven more tools and a missing file refused | `CUAR1`, `CUAR2`, `CUAR3`, `BKUA2`, `BQBS1`, `BQRC1`, `BQOC1`, `BQDR1`, `MGCF1`, `MGCF2`, `MGCF3` |
| hipaa-security | 164.312(b) | "Not recorded: ... one-off upgrade tools": except the revocations of `bin/hfs-author-scrub.js --revoke` (`accesses.deleted`, source `operator-cli`, cause `credential-exposed`) | `HASR1`, `HASR2` |
| soc2 | CC6.3 | operator client revocation: `revoke` of an unknown client id refused (it wrote a tombstone and printed OK) | `BQOC1` |

Also updated: `context/cross-border-platformdb-implications.md` (option B,
new paragraph "Rotating the pepper"), `context/subprocessor-posture-and-data-flow.md`
(observability "Config gate": the stored headers are readable by every core,
the `set-header` copy up to 2.0.0-rc.102 and the `show` flag).

Walked without change:
- **`gdpr.Art.44`** (Tier 1, the invitation rows re-keyed by
  `bin/platform-pii-rotate.js`): still true; the full row inventory of a
  rotation is on Art.32 and the context note. **`gdpr.Art.33`** (the access
  reverse-index): its rows now follow a rotation; the row already calls the
  index advisory, the home core authoritative.
- **SSO statements** (`soc2.CC6.1`, `hipaa-security.164.312(b)` `sso.*`
  events, `iso-27001.A.5.17`): the gate (no claim of an account whose email
  was never proved) is unchanged; the bindings deleted by a rotation are
  stated with the rotation. `bin/sso-link.js show` naming the core of an
  account another core hosts and `unlink-stale <provider> <subject> --yes`
  `[SLC05]` to `[SLC07]`: no row states the tool.
- **`iso-27001.A.8.10` and `A.8.15`** (the ledger retention lengthen-only rule,
  `--shorten-ledger-retention` recorded in the platform trail): the rule held
  before (the shortening key was refused); the change is that `import` and
  `revert` refuse the whole run first, stated on A.8.9.
- **`iso-27001.A.8.17`** (the bootstrap clock-skew refusal leaves the join
  token unused): unchanged; the two new join refusals are on
  `hipaa-security.164.308(a)(7)(ii)(B)`.
- **`iso-27001.A.8.5`** (run `bin/hfs-author-scrub.js` before the first start
  when upgrading from before 2.0.0-rc.40): unchanged; its `--revoke` record
  is on `hipaa-security.164.312(b)`.
- **check-config mentions** (`gdpr.Art.25` platform trail warning,
  `hipaa-security.164.312(c)(2)` integrity algorithm,
  `hipaa-security.164.312(e)(1)` and `iso-27001.A.8.20` plain `http:` rqlite
  URL, `iso-27001.A.8.24` `letsEncrypt.atRestKey`, `iso-27001.A.8.6`
  `limits.*`): each still listed by the tool as stated.
- **Install wizard, other fixes** (`run-pryv.sh` publishing port 80 for
  HTTP-01 only, `--diagnose`, the configuration appendix keys and merge
  notes) `[INWR2]` to `[INWR7]`; `bin/admin.js roles grant --expires`
  refusing a date-time without time zone `[ADEXP]`; `bin/observability.js`
  warning when the core's own files win `[OC11]`, `[OC13]`; `bin/mail.js`
  help; `bin/breach-scope.js` help: no row states them.
- **`context/code-security-review-2026.md`**: lists the review's fix areas;
  these fixes are reported through SECURITY-AUDIT at the release.

Section B:
- **B.1**: no API method, no error id, no audit method id. One new cause on
  the server-written access record: `accesses.deleted` with source
  `operator-cli` and cause `credential-exposed` (walked on
  `hipaa-security.164.312(b)`).
- **B.11**: no new config key, no response header. Platform DB: a pepper
  rotation now re-keys every row an account owns and deletes the
  `sso-<provider>` bindings; the observability headers row no longer
  receives a core's local headers. Backups: the backup kept unless a restore
  fully succeeded; a backup taken before a rotation holds the old-pepper
  rows. Operator notices: usage errors exit 1, check-config stricter where
  the boot refuses.
- **B.2 to B.10**: none.

At release:
1. **Merge.** If `docs/jsdoc-bin` is merged with its commits rewritten
   (squash or rebase), replace `adaaf287`, `6a674404`, `0567acf9` and
   `39093eba` in the rows (gdpr Art.32; iso-27001 A.8.13, A.5.17, A.8.9,
   A.8.18; hipaa-security 164.308(a)(7)(ii)(B), 164.312(b); soc2 CC6.3) and
   in this block with the master SHAs. If the merge changes a contract (the
   rows a rotation re-keys or deletes, when the backup is kept, when the
   wizard prints secrets, what `set-header` writes, the exit codes of
   check-config), re-walk its sentences.
2. **Release.** This block assumes 2.0.0-rc.103. If the branch ships in
   another release, replace "2.0.0-rc.103" (and "up to 2.0.0-rc.102") in the
   rows, the context notes and this heading. Remove "not released at this
   walk" and "not released at this note's update" (the words may be split by
   line breaks) and keep the version; add the codes of the last column to the
   rows' `tests:` (soc2 A1.2 has none). Run `npm run validate` against the
   tag's tree, rename this heading with the tag and its date.
3. **Codes to check then**: every code of the last column and those in prose
   only (`PROT-01` to `PROT-03`, `SLC05` to `SLC07`, `INWR2` to `INWR7`,
   `ADEXP`, `OC11`, `OC13`) were read on the branch head `39093eba`; the two
   bootstrap staging tests of
   `components/business/test/unit/bootstrap-applyBundle.test.js` carry
   `[APBF1]` and `[APBF2]` since `da89dd64` (they first reused codes of
   another file).
4. **Withdrawn before release.** The changes are independent: a change
   withdrawn is removed with its sentences and its codes.

Applied 2026-12-09, all the changes **released in 2.0.0-rc.103** (tag on
`1ef07405`; `869d605a`, `adaaf287`, `6a674404`, `0567acf9`, `39093eba`,
`da89dd64` and the merge `63564673` are in the tag under the same SHAs,
nothing withdrawn):
1. **Merge.** `docs/jsdoc-bin` was merged on master as `63564673` with its
   commits kept: no SHA changed in the rows or this block, and no contract
   changed at the merge.
2. **Release.** "Not released at this walk" and "not released at this
   note's update" are removed from `gdpr.Art.32`, `iso-27001.A.5.17`,
   `A.8.9`, `A.8.13`, `A.8.18`, `hipaa-security.164.308(a)(7)(ii)(B)`,
   `164.312(b)`, `soc2.A1.2`, `soc2.CC6.3`,
   `context/cross-border-platformdb-implications.md` and
   `context/subprocessor-posture-and-data-flow.md`, the version kept. The
   codes of the last column joined the rows' `tests:` (soc2 A1.2 has
   none); `PROT-01` to `PROT-03` stay out of them. The developer site pages
   (dev-site2 `d7e096b`, merged on its default branch as `fd212b0`) are on
   the published developer site (rebuilt 2026-12-09). `npm run validate` is
   clean against the tag's tree and against open-pryv.io master.
3. **Codes checked.** Every code of the last column and the prose codes of
   step 3 are in the tag's test files.

### The services settings in the platform store: mail, Let's Encrypt (files floor, one CA account per ACME directory), OAuth, cross-account messaging peers, delegation, shared secrets, setup (open-pryv.io 2.0.0-rc.103, tag on `1ef07405`, released 2026-12-09; rows walked 2026-12-09)

**Where the work lives.** open-pryv.io master `8195b08c` (branch
`feat/platform-config-services` fast-forwarded into master, its commits kept:
`714feaa5` the master's reload hooks and the Let's Encrypt switch, `81add126`
the schema, `c4a542e7` one ACME account per directory and the contact update,
`e87ecf9d` the files floor and the review fixes, plus the docs and test
commits and four merges of master; the rows were first walked on the branch
head `1213c9ea`, and nothing of these files changed up to `8195b08c` but an
INSTALL rollback note), not released at this walk. Code: `components/business/src/platformConfig/schema.ts` (the
keys, `GUARDED`, the cross-checks, the `letsEncrypt.enabled` local check,
`NOT_IN_STORE` with a reason per key), `platformConfig/index.ts`
(`onScopeLoaded`), `platformConfig/master.ts` (`onLoad`),
`components/business/src/acme/acmeSwitch.ts`, `acme/masterAcme.ts`,
`acme/CertRenewer.ts` (`directories`, `updateAccountContact`,
`reconcileAccount`), `AcmeOrchestrator.ts` (`whenIdle`), `bin/master.js`,
`storages/interfaces/platformStorage/PlatformDB.ts` (`AcmeAccount`),
`config/lockdown-profiles/gitops.yml`. Public evidence: CHANGELOG-v2
`## Unreleased`, "Platform configuration: mail, certificates, OAuth,
messaging, delegation, shared secrets, setup"; CHANGELOG-v2-back "Platform
configuration: the services settings, the master's reload hooks"; INSTALL.
Developer site: dev-site2 branch `docs/platform-config-services` (platform
configuration "Services: mail, certificates, OAuth, messaging, delegation,
shared secrets, setup" and its sub-sections, the SSL certificate, email,
OAuth review, cross-account messaging and delegation pages, the admin
reference, the change log 2.0.0-rc.103), merged to `main`, not published
at this walk.

The account transfer's mail keys (`services.email.sendAccountTransfer*`, the
`accountTransfer*Template` names) are in the branch's schema but the
account transfer is not released: no row names them, and the release step
checks the tag's schema.

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Rows say "2.0.0-rc.103" with the master SHA and "not released at
this walk". Test codes stay in prose and the keys out of `config_keys:` until
the release step. **Code collision:** `[PCS1]` to `[PCS8]` are also the codes
of `components/storage/test/unit/profileCompareAndSet.test.js` (`[PCS1]` also
in `components/api-server/test/admin-seams.test.js`, and `[PCS]` of
`components/platform/test/unit/Platform-config-snapshot.test.js`): the rows
mean the ones of `components/business/test/unit/platformConfig-services.test.js`;
see release step 3.

| Scope | Ref | What changed | To add to `tests:` at the release |
|---|---|---|---|
| iso-27001 | A.8.2 | `config:security` and a second factor for the services keys that decide where mail secrets go, certificate issuance, token lifetimes and app reach, trusted peers and peer platforms, account creation outside the registration policy, shared secrets on or off, the setup; a second factor for the switches and limits; the transport, certificate secrets, issuer, private hosts and `delegation.active` never in the store | `PCS1`, `PCS3`, `PCSX3`, `PCSX4` |
| iso-27001 | A.8.9 | new paragraph "The services settings in the platform store": the keys, bounds, checks of the area, `restartPending`, the master's live Let's Encrypt switch, the files floor, what stays in the files | `PCS1`, `PCS2`, `PCS3`, `PCS4`, `PCS5`, `PCS6`, `PCS7`, `PCS8`, `PCS9`, `PCS10`, `PCS11`, `PCS12`, `PCSX1`, `PCSX4`, `PCSX5` |
| iso-27001 | A.8.5 | `services.email.templateLinkHosts`: files only up to 2.0.0-rc.102, an owner-only store key from 2.0.0-rc.103 under the same rules | `PCS5`, `PCSX3` |
| iso-27001 | A.8.20 | `cmc.allowedPeerHosts` and `cmc.trustedPeers` in the store (owner); new paragraph "Certificates from the platform store": live switch, files floor, one ACME account per CA directory, contact update; proven against mock ACME servers | `PCS6`, `PCS8`, `PCS10`, `PCS11`, `PCS12`, `PCSX3`, `PCSX4`, `PCSX5`, `CRDIR`, `CRDI2`, `CRDI3`, `CRDI4`, `ACMK1`, `ACMK2`, `ACMK3` |
| iso-27001 | A.5.17 | `oauth.accessTokenTTL` and `refreshTokenTTL` in the store, owner only, bounded, applied to tokens issued after; `refreshTokenAbsoluteTTL` stays in the files | `PCS7`, `PCSX3`, `PCSX4` |
| hipaa-security | 164.312(e)(1) | new paragraph "Certificates and peers from the platform store" (the same, short, with the `tls-acme-account` row per directory) | `PCS6`, `PCS8`, `PCS10`, `PCS11`, `PCS12`, `PCSX3`, `PCSX4`, `PCSX5`, `CRDIR`, `CRDI2`, `CRDI3`, `CRDI4`, `ACMK1`, `ACMK2`, `ACMK3` |
| hipaa-security | 164.312(a)(1) | group member accesses: budgets, lifetime bounds and the name-only fallback in the store (restart, second factor, `minTtl` not above `maxTtl`) | `PCS3`, `PCS8`, `PCSX3`, `PCSX5` |
| soc2 | CC6.2 | delegated account creation: `followRegistrationPolicy` owner only, the daily limit with a second factor, the invite limits, checked as at start; `delegation.active` stays in the files | `PCS9`, `PCSX3`, `PCSX4` |

Walked without change:
- **Rows citing the mail switches and templates** (`gdpr.Art.12`
  external id release notice, `gdpr.Art.13` auto-deletion mails,
  `iso-27001.A.8.6` `services.email.maxPerHour`): what each mail and the
  breaker do is unchanged; where the value may be held and who may write it
  are on A.8.2 and A.8.9 (a row cannot turn the breaker off).
- **Rows citing `letsEncrypt.enabled`** (`diga`, `soc2.CC6.6`, `gdpr.Art.24`,
  `gdpr.Art.28` subprocessor table, `iso-27001.A.8.24` at-rest key): what issuance does
  and which CA is reached are unchanged; the at-rest key stays in the files.
- **Rows citing OAuth lifetimes and graces** (`hipaa-security.164.312(d)`,
  `soc2.CC6.3`, `gdpr.Art.7`): the token rules are unchanged;
  the store and its gate are on A.5.17 and A.8.2.
- **Rows citing `cmc.trustedPeers` and `cmc.allowedPeerHosts`**
  (`gdpr.Art.7`, `gdpr.Art.32`, `gdpr.Art.44`, `hipaa-security.164.312(d)`,
  `hipaa-security.164.308(a)(1)(ii)(D)`, `soc2.CC6.6`): what a pin and the
  list do is unchanged; the store, owner only, is on A.8.20 and
  164.312(e)(1).
- **Rows citing the delegation limits** (`iso-27001.A.8.6`): unchanged; the
  store is on soc2.CC6.2.
- **Rows citing shared secrets** (`iso-27001.A.5.17`,
  `hipaa-security.164.312(e)(1)` credential hand-off): the primitive is
  unchanged; `sharedSecrets.enabled` in the store is owner only (A.8.2) and
  refused off while SSO is on.
- **Rows citing the setup** (`setup.registrationWhilePending`,
  `setup.codeTtlHours`): no row names them; the owner gate is on A.8.2.

Section B:
- **B.1**: no new API method, no new error id, no new audit method id. The
  writes of the new keys go through `system.platformConfig.set` /
  `.delete` / `.seed`, recorded in the platform trail with the values before
  and after, as the earlier store keys.
- **B.11** (config keys): store keys (78 in the release if the account
  transfer stays out: 90 on the branch, minus the six
  `services.email.sendAccountTransfer*` switches and the six
  `accountTransfer*Template` names): `services.email.enabled`, the nine
  released `send...` switches, `maxPerHour`, the ten released template
  names, `templateLinkHosts`, `from.name`, `from.address`;
  `letsEncrypt.enabled`, `email`, `renewBeforeDays`, `staging`;
  `oauth.accessTokenTTL`, `refreshTokenTTL`, `refreshReuseGraceSeconds`,
  `refreshRetireGraceSeconds`, `idTokenTTL`, `developerTerms`,
  `clientRegistration.limits.appsPerAccount`, `.creationsPerDay`,
  `clientRegistration.audiences`, the twenty
  `oauth.clientMetadataDocuments.*` leaves; `cmc.trustedPeers`,
  `cmc.allowedPeerHosts`, the ten `cmc.memberAccess.*` leaves;
  `delegation.maxPendingInvitesReceived`, `maxPendingInvitesSent`,
  `accountCreation.followRegistrationPolicy`, `accountCreation.maxPerDay`;
  `sharedSecrets.enabled`, `maxSizeBytes`, `maxTtl`; `setup.codeTtlHours`,
  `setup.registrationWhilePending`: `iso-27001.A.8.9` (all);
  **security-relevant** ones (owner only): `iso-27001.A.8.2`; the
  Let's Encrypt keys also `iso-27001.A.8.20` and
  `hipaa-security.164.312(e)(1)` (which already list
  `letsEncrypt.enabled`, `cmc.trustedPeers`, `cmc.allowedPeerHosts`).
  Never in the store, by decision, each with its reason: the mail transport
  and its credentials, `services.email.defaultLang`, `templatesRootDir`,
  `letsEncrypt.atRestKey`, `certRenewer`, `tlsDir`, `onRotateScript`,
  `directoryUrl`, `oauth.issuer`, `perUserIssuer`,
  `refreshTokenAbsoluteTTL`, `dpop.*`, `clientRevokeCheckSeconds`,
  `extensionHookTimeoutMs`, `grantTypesSupported`, `audienceBoundSessions`,
  `stateKey`, `signingKeys`, `extensionOptions`, the metadata client's
  `scope` and `allowedAudiences`, `cmc.allowedPrivateHosts`,
  `cmc.retryLoop.*`, `cmc.memberAccess.maxInFlightPerMembership`,
  `sweepIntervalMs`, `delegation.active`, `setup.codeHash`,
  `setup.printCode`. Platform DB: rows of these keys under the existing
  platform configuration keyspace; the `tls-acme-account` row gains
  `directories` (one account per ACME directory URL, each key encrypted
  with its directory as envelope context; the top-level account kept as
  written for earlier releases). No response header; backups unchanged.
  Operator notices: copy the `gitops` profile again; on a rollback remove
  the new keys from it.
- **B.2 to B.10**: none.

At release:
1. **Merge.** Done at this walk: the rows (iso-27001 A.8.2, A.8.9, A.8.20
   twice, A.5.17; hipaa-security 164.312(e)(1), 164.312(a)(1); soc2 CC6.2)
   cite master `8195b08c`. A.8.5 names no SHA.
2. **Release.** This block assumes 2.0.0-rc.103. If the work ships in
   another release, replace "2.0.0-rc.103" (and "up to 2.0.0-rc.102") in
   the rows and this heading. Remove "not released at this walk" (the words
   may be split by line breaks) and keep the version; add the codes of the
   last column to the rows' `tests:`; add the store keys of B.11 that are in
   the tag's schema to `iso-27001.A.8.9` `config_keys:`, the owner-only
   ones to `iso-27001.A.8.2`, and `letsEncrypt.staging`, `email`,
   `renewBeforeDays` to `iso-27001.A.8.20` and
   `hipaa-security.164.312(e)(1)`. Check the tag's schema leaves the
   account transfer keys out (if the transfer ships, add its twelve keys
   too). Check the dev-site2 pages named above are on its default branch.
   Run `npm run validate` against the tag's tree, rename this heading with
   the tag and its date. Check that the tag contains `8195b08c`.
3. **Codes to check then**: every code of the last column was read on the
   branch head `1213c9ea` and is on master `8195b08c` (`components/business/test/unit/platformConfig-services.test.js`,
   `acme-CertRenewer.test.js`, `acme-mockCa.test.js`,
   `components/api-server/test/system-platform-config-services.test.js`).
   If the duplicate `PCS1` to `PCS8` codes are renamed in open-pryv.io
   before the release, use the new codes.
4. **Withdrawn before release.** The changes are independent (mail, Let's
   Encrypt, OAuth, cross-account messaging, delegation, shared secrets,
   setup): a change withdrawn is removed with its sentences and its codes.

Applied 2026-12-09, all the changes **released in 2.0.0-rc.103** (tag on
`1ef07405`; master `8195b08c` is in the tag, nothing withdrawn):
1. **Release.** "Not released at this walk" is removed from
   `iso-27001.A.8.2`, `A.8.5`, `A.8.9`, `A.8.20` (twice), `A.5.17`,
   `hipaa-security.164.312(a)(1)`, `164.312(e)(1)` and `soc2.CC6.2`, the
   version kept. The tag's schema leaves the account transfer keys out (the
   release branch drops the six `services.email.sendAccountTransfer*`
   switches and the six `accountTransfer*Template` names, from the schema
   and the `gitops` profile): 157 store keys, 78 more than 2.0.0-rc.102,
   none naming the transfer. The 78 joined `iso-27001.A.8.9`
   `config_keys:`, the 44 owner-only ones `iso-27001.A.8.2`, and
   `letsEncrypt.staging`, `email`, `renewBeforeDays` `iso-27001.A.8.20` and
   `hipaa-security.164.312(e)(1)`. The developer site pages (dev-site2
   `3204e05`, on its default branch through `bf5de94`) are on the
   published developer site (rebuilt 2026-12-09).
2. **Codes.** `PCSX1` to `PCSX5`, `CRDIR`, `CRDI2` to `CRDI4` and `ACMK1` to
   `ACMK3` joined the rows' `tests:`. The `[PCS]`, `[PCS1]` to `[PCS12]`
   codes of `components/business/test/unit/platformConfig-services.test.js`
   are in the tag, but `[PCS1]` to `[PCS8]` are also codes of other test
   files, and open-pryv.io master renamed them `[PSV]`, `[PSV1]` to
   `[PSV12]` (same numbers) after the tag, in `f093bb1d`. They stay in the
   rows' prose, each row naming the file and the master codes, and out of
   `tests:`: this repository's CI validates against open-pryv.io master,
   where `[PCS9]` to `[PCS12]` no longer exist, and `[PCS1]` to `[PCS8]`
   there name the other files' tests. **At the next release** (the first
   tag carrying `f093bb1d`): add the `PSVn` codes to the rows' `tests:` as
   the table above lists the `PCSn` ones (A.8.2 `PSV1`, `PSV3`; A.8.9 `PSV1`
   to `PSV12`; A.8.5 `PSV5`; A.8.20 and 164.312(e)(1) `PSV6`, `PSV8`,
   `PSV10`, `PSV11`, `PSV12`; A.5.17 `PSV7`; 164.312(a)(1) `PSV3`, `PSV8`;
   soc2 CC6.2 `PSV9`), replace the `[PCSn]` citations of those rows with
   the `[PSVn]` ones and drop the notes. `npm run validate` is clean
   against the tag's tree and against open-pryv.io master.

Applied 2026-12-10, at **2.0.0-rc.104** (tag on `2f724ed2`, the first tag
carrying `f093bb1d`): the `PSVn` codes listed above joined the rows'
`tests:` (`iso-27001.A.8.2`, `A.8.9`, `A.8.5`, `A.8.20`, `A.5.17`,
`hipaa-security.164.312(e)(1)`, `164.312(a)(1)`, `soc2.CC6.2`), the `[PCSn]`
citations of those rows are now `[PSVn]` and the notes naming the rc.103 file
and the master codes are gone. `[PSV]`, `[PSV1]` to `[PSV12]` are the codes of
`components/business/test/unit/platformConfig-services.test.js` in the tag
(other test files name some of them in comments only). The `[PCS1]` citations
left in `iso-27001.A.8.5` and `hipaa-security.164.312(d)` are another test
file's (`components/storage/test/unit/profileCompareAndSet.test.js`) and stay.
`npm run validate` is clean against the tag's tree and against open-pryv.io
master.

### Account delegation: an account created on another core and not recorded is erased on its core (open-pryv.io 2.0.0-rc.103, tag on `1ef07405`, released 2026-12-09; rows walked 2026-12-09)

**Where the work lives.** open-pryv.io master `47504b9d` (branch
`fix/cross-core-undo` merged with its commits kept: `0355b90d`, `cd38179a`). Code:
`components/api-server/src/methods/delegations.ts`,
`components/api-server/src/methods/helpers/delegationAccounts.ts` (rollback
gives the invitation token back only once the erasure has started),
`components/api-server/src/routes/delegations.ts` (new route),
`components/audit/src/ApiMethods.ts` (`delegations.undoCreation`, recorded
without an account), `components/delegation/src/constants.ts` (10 minute
window). Public evidence: CHANGELOG-v2 `## Unreleased`, "Fixes: account
delegation, an account created on another core"; CHANGELOG-v2-back.

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Rows say "2.0.0-rc.103" and "not released at this walk"; the
context notes say "not released at this note's update". Test codes stay in
prose until the release step.

| Scope | Ref | What changed | To add to `tests:` at the release |
|---|---|---|---|
| gdpr | Art.32 | delegation bullet: an account created on another core whose record the delegate could not write is erased on its own core through a core-to-core route opened only by that creation's control access, while untouched; one `403` for every refusal, logged on the account's core | `DUCB1`, `DUCB2`, `DUCB3`, `DUCB4`, `DUCC1`, `DUCC2`, `DUCC3`, `DUCC4`, `DUCC5`, `DUCC6`, `DUCC7`, `DUCX1`, `DUCX2`, `DUCX3`, `DUCX4` |
| gdpr | Art.17 | ledger paragraph: such an erasure writes no erasure-ledger record, as the rollback of a failed creation writes none | none (stated in prose, no pinned test) |
| iso-27001 | A.8.20 | a fourth call between cores authenticated by the control access alone, not the admin key or the peer signature | `DUCB1`, `DUCB2`, `DUCB3`, `DUCB4`, `DUCC1`, `DUCC2`, `DUCC3`, `DUCC4`, `DUCC5`, `DUCC6`, `DUCC7` |
| hipaa-security | 164.312(d) | the same, in the paragraph on the three calls between cores | `DUCB1`, `DUCB2`, `DUCB3`, `DUCB4`, `DUCC1`, `DUCC2`, `DUCC3`, `DUCC4`, `DUCC5`, `DUCC6`, `DUCC7` |
| iso-27001 | A.8.6 | a creation whose account could not be removed keeps its count against the daily limit | `DUCX1`, `DUCX2`, `DUCX3`, `DUCX4` |
| soc2 | CC6.2 | created account erased while untouched, token given back only once the erasure has started, count kept when the account could not be removed | `DUCX1`, `DUCX2`, `DUCX3`, `DUCX4`, `DUCR1`, `DCMW6` |

Also updated: `context/delegation-model.md` (new bullet in "Bounded invites
and controlled-account creation"), `context/rate-limiting-and-dos-protection.md`
(the daily creation count).

Walked without change:
- **`hipaa-security.164.312(b)`** (`account.created` for
  `delegations.createAccount`, `account.deleted` for the roll-back of a
  failed creation): the claims hold; the new erasure is a rollback of the
  same kind. The audit registry gains `delegations.undoCreation`, recorded
  without an account because the account is gone; no row lists the methods.
- **Other delegation rows** (`gdpr.Art.7`, `Art.8`, `iso-27001.A.8.26`,
  `soc2.CC6.2` on the address of a created account, `hipaa-security.164.312(a)`):
  they state the creation policy, the proved address and the relationship,
  unchanged for an account that stands.
- **`context/delegation-model.md` per-delegate audit attribution**: the
  `delegations.*` family "is in the audit method registry" still holds.
- **Known residual**: the undone account's erasure writes no erasure-ledger
  record (stated on gdpr.Art.17 and in the context note).

Section B:
- **B.1**: new API method `delegations.undoCreation` (core to core, control
  access only; `403 forbidden`, `410 delegation-not-active`, `403
  delegation-delegate-mismatch`), in the audit method registry, recorded
  without an account. Behaviour change in `delegations.createAccount`: the
  answer says when the account was not kept.
- **B.11**: no new config key; the daily creation count
  `delegation.accountCreation.maxPerDay` now also counts a creation whose
  account could not be removed.
- **B.2 to B.10**: none.

At release:
1. **Merge.** If `fix/cross-core-undo` is merged with its commits rewritten,
   re-walk the sentences against master. If the 10 minute window or the
   refusal answers change, update the rows above.
2. **Release.** This block assumes 2.0.0-rc.103. If the branch ships in
   another release, replace "2.0.0-rc.103" in the rows, the context notes and
   this heading. Remove "not released at this walk" and "not released at this
   note's update" (the words may be split by line breaks) and keep the
   version; add the codes of the last column to the rows' `tests:` (gdpr
   Art.17 has none to add; `DCMW6` and `DUCR1` go to soc2 CC6.2 only). Run
   `npm run validate` against the tag's tree, rename this heading with the
   tag and its date.
3. **Codes to check then**: every code of the last column was read on
   branch `fix/cross-core-undo` head `cd38179a`.
4. **Withdrawn before release.** The changes are independent: a change
   withdrawn is removed with its sentences and its codes.

Applied 2026-12-09, all the changes **released in 2.0.0-rc.103** (tag on
`1ef07405`; `0355b90d`, `cd38179a` and the merge `47504b9d` are in the tag
under the same SHAs, nothing withdrawn):
1. **Merge.** `fix/cross-core-undo` was merged on master as `47504b9d` with
   its commits kept; the 10 minute window and the refusal answers are as
   walked.
2. **Release.** "Not released at this walk" and "not released at this
   note's update" are removed from `gdpr.Art.17`, `gdpr.Art.32`,
   `iso-27001.A.8.6`, `A.8.20`, `hipaa-security.164.312(d)`, `soc2.CC6.2`,
   `context/delegation-model.md` and
   `context/rate-limiting-and-dos-protection.md`, the version kept. "Up to
   2.0.0-rc.103" (written when the change was walked for a later release)
   is corrected to "up to 2.0.0-rc.102" in `soc2.CC6.2` and
   `context/delegation-model.md`. The codes of the last column joined the
   rows' `tests:` (gdpr Art.17 none; `DCMW6` and `DUCR1` soc2 CC6.2 only).
   The developer site pages (dev-site2 `7ebf8f2`, `3a282ad`) are on the
   published developer site (rebuilt 2026-12-09). `npm run validate` is
   clean against the tag's tree and against open-pryv.io master.
3. **Codes checked.** Every code of the last column is in the tag's test
   files.

### Operator revocation of one access: `bin/admin.js accesses revoke` (open-pryv.io 2.0.0-rc.104, tag on `2f724ed2`, released 2026-12-10; rows walked 2026-12-09)

**Where the work lives.** open-pryv.io master `9f49edda` (branch
`feat/admin-access-revoke` merged with its commits kept: `cb12e78f`, `c8d6979a`,
`80f8f05a`). Code: `bin/admin.js`,
`components/api-server/src/methods/helpers/operatorAccessRevoke.ts`,
`accessWriteAudit.ts`. Public evidence: CHANGELOG-v2 `## Unreleased`,
"Operator command: revoke one access of an account"; `docs/setup-and-administrators.md`.

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Rows say "2.0.0-rc.104" with the commits and "not released at this
walk". Test codes `ADAR1` to `ADAR10` stay in prose until the release step.

| Scope | Ref | What changed | To add to `tests:` at the release |
|---|---|---|---|
| hipaa-security | 164.312(b) | "Revoked by the operator" paragraph in the access-rights records: `accesses.deleted` source `operator-cli`, cause `operator-revoked`, the platform-trail record, the record outcome printed, the refused kinds; one sentence on the platform-trail acts list | `ADAR1`, `ADAR2`, `ADAR9`, `ADAR10` |
| iso-27001 | A.8.18 | operator tools: the command for the compromised-token case, the running-core notice and the cache window, `--unused-since` limits | `ADAR1`, `ADAR3`, `ADAR8` |

Walked without change: the `hfs-author-scrub --revoke` statement (its cause
stays `credential-exposed`); `iso-27001.A.8.15` platform-trail rows (they
list acts by group, `admin-acts`); the delegation and consent rows (the
command refuses those accesses).

Section B:
- **B.1**: no API method, no error id. New audit method id
  `admin.cli.access.revoked` (platform trail); new cause `operator-revoked` on
  the server-written `accesses.deleted` record.
- **B.11**: no config key, no response header.
- **B.2 to B.10**: none.

At release:
1. **Merge.** If the branch is merged with its commits rewritten, replace
   `cb12e78f` and `c8d6979a` in the two rows and this block.
2. **Release.** This block assumes 2.0.0-rc.104. If it ships in another
   release, replace "2.0.0-rc.104" in the rows and this heading. Remove "not
   released at this walk" (the words may be split by line breaks), keep the
   version, add the codes of the last column to the rows' `tests:` and drop
   the "`ADAR1` to `ADAR10`" prose mentions in favour of the bracketed
   form, run `npm run validate` against the tag's tree, rename this heading
   with the tag and its date.
3. **Codes to check then**: all of `ADAR1` to `ADAR10` in
   `components/api-server/test/admin-cli-access-revoke.test.js`.

Applied 2026-12-10, the change **released in 2.0.0-rc.104** (tag on
`2f724ed2`; master `9f49edda`, `cb12e78f`, `c8d6979a` and `80f8f05a` are in
the tag, the commits not rewritten, nothing withdrawn):
1. **Release.** "Not released at this walk" is removed from
   `hipaa-security.164.312(b)` (twice) and `iso-27001.A.8.18`, the version
   kept. `ADAR1`, `ADAR2`, `ADAR9`, `ADAR10` joined the `tests:` of
   `hipaa-security.164.312(b)`, `ADAR1`, `ADAR3`, `ADAR8` those of
   `iso-27001.A.8.18`, and the "`ADAR1` to `ADAR10`" prose mentions are
   replaced by the bracketed codes of each row. `npm run validate` is clean
   against the tag's tree and against open-pryv.io master.
2. **Codes checked.** `ADAR1` to `ADAR10` are in the tag's
   `components/api-server/test/admin-cli-access-revoke.test.js`.

### Notifications of the core's own writes; token exchange read levels and client-secret check cache (open-pryv.io 2.0.0-rc.104, tag on `2f724ed2`, released 2026-12-10; rows walked 2026-12-10)

**Where the work lives.** open-pryv.io master `3e53c6aa`, two changes merged
with their commits kept:
- **Scoped notifications of the core's own writes**
  (https://github.com/pryv/open-pryv.io/issues/183): `19aae72e`, `c52fe143`.
  Code: `components/api-server/src/methods/helpers/eventChangeNotifications.ts`,
  `methods/events.ts`, `methods/accesses.ts`, `methods/helpers/cmcMemberSweep.ts`,
  `components/cmc/src/handleIncomingAccept.ts`, `accessesUpdateHook.ts`,
  `bootRetryLoop.ts`. Public evidence: CHANGELOG-v2 `## Unreleased`, "CMC:
  scoped subscribers and webhooks are notified of the events the core writes
  itself"; CHANGELOG-v2-back "Event change notifications: one helper for API
  writes and the core's own writes".
- **Token exchange read levels, client-secret check cache**
  (https://github.com/pryv/open-pryv.io/issues/182): `11327eef`, `d30ea5e6`.
  Code: `components/oauth2/src/grants/token_exchange.ts`,
  `clientSecretCache.ts`, `clientSecret.ts`, `routes.ts`,
  `config/plugins/config-validation.js`. Public evidence: CHANGELOG-v2
  `## Unreleased`, "OAuth: faster token exchange on cores that are not the
  platform leader; client secrets checked once per 5 minutes";
  `docs/oauth2.md`, `components/oauth2/INTERNALS.md`.

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Rows say "2.0.0-rc.104" with the commits and "not released at
this walk". Unlike the rc.100 and rc.101 walks, the codes below were added to
the rows' `tests:` at the walk (every one is on open-pryv.io master, which
`npm run validate` reads).

| Scope | Ref | What changed | Added to `tests:` |
|---|---|---|---|
| soc2 | CC6.3 | new paragraph "Token exchange and client-secret checks": revocations still read at the leader, an ever-revoked resource server decided on the leader's row, an unreplicated rotation checked at the leader, the residual (role / audience changes within the replication delay do not end a derived session; a suspension does at its next request), the cache and its invalidation; config key `oauth.clientSecretCacheSeconds` | `OTX30`..`OTX35`, `OXI11`, `OXI12`, `OSK2`, `OSK3`, `OSK4`, `OSK11`, `CVSC1`, `OCAK26` |
| hipaa-security | 164.312(d) | client authentication: the client-secret check cache (key, what invalidates it, wrong secrets, nothing kept, `private_key_jwt` unchanged, heap-dump residual); config key | `OSK1`..`OSK5`, `OSK11`, `CVSC1`, `OCAK26` |
| hipaa-security | 164.312(a)(1) | one sentence: the token exchange reads client records locally, revocations at the leader, pointer to `soc2.CC6.3` | none |
| iso-27001 | A.8.14 | "Every other platform read is unchanged" was wrong once the exchange reads locally: the exchange's reads added (one leader round trip instead of five) | `OTX30` |
| iso-27001 | A.5.17 | authentication information: the cache keeps no secret (HMAC under a per-process key), a rotation refuses the old secret at the next check; config key | `OSK2`, `OSK11` |

Also updated: `context/webhooks-signal-only.md` (new bullet "Events the core
writes itself": the scoped path now covers the core's own writes, payload from
the stored row, scopes bound to the access, scope keys only, more coarse
`eventsChanged` for unscoped listeners, one signal per status stamp;
`[CISN1]`, `[CISN2]`, `[HIAN1]`, `[HIAN2]`, `[AUHN1]`, `[GA22]`,
`[ECNT1]`..`[ECNT6]` cited there), `docs/pryv-primitives.md` (`webhooks`:
"The core's own writes").

Walked without change:
- **Notification rows** (`gdpr.Art.32`, `hipaa-security.164.312(e)(1)`,
  `iso-27001.A.8.20`, `soc2.PI1.4`, the rows of the context note's table):
  they state signal-only delivery and the read bound, which hold for the new
  signals too (scope keys only, matched against the subscriber's access). No
  row stated that the core's own writes were notified, so none was wrong;
  the completeness fix lives in the context note, as for the rc.101 scope
  fixes.
- **Consent rows of cross-account messaging** (`gdpr.Art.7`,
  `context/cmc-consent-primitives.md`): what is recorded and who may accept
  is unchanged; only who is told of the inbox copy changed.
- **Token exchange basics** (`gdpr.Art.32`, `iso-27001.A.5.15`,
  `soc2.CC6.1`, `soc2.CC6.2`, `hipaa-security.164.312(a)(1)` token exchange
  paragraph): who may exchange, for which audience, and the derived
  session's bounds are unchanged.
- **Audit rows** (`hipaa-security.164.312(b)`, `iso-27001.A.8.15`): no new
  audit method; the guard's refusals use the existing
  `oauth.token.exchange_refused` reasons (`not-entitled`,
  `foreign-audience`, `request-shape`, `audience-account-mismatch`).

Section B:
- **B.1**: no new method, no new error id. Behaviour changes: scoped
  socket.io `subscribe` and webhooks with `scopes` are told of the core's own
  writes; the token exchange may refuse an ever-revoked resource server on
  its leader row (`unauthorized_client`, `invalid_target`) and accepts a
  secret not yet replicated.
- **B.9** (OAuth2): read levels of the token exchange; the client-secret
  check cache at every endpoint that authenticates a client.
- **B.11**: new config key `oauth.clientSecretCacheSeconds` (per core,
  public, default 300, `0` = off, above 3600 refused at boot). No response
  header, no platform DB row, backups unchanged.
- **B.2 to B.8, B.10**: none.

At release:
1. **Release.** This block assumes 2.0.0-rc.104. If either change ships in
   another release, replace "2.0.0-rc.104" in the rows, the context note,
   the primitive and this heading. Remove "not released at this walk" /
   "not released at this note's update" (the words may be split by line
   breaks), keep the version, run `npm run validate` against the tag's tree
   and rename this heading with the tag and its date.
2. **Codes to check then**: `OSK1`..`OSK11` in
   `components/oauth2/test/clientSecret.test.js`; `OXI11`, `OXI12` in
   `introspectRevoke.test.js`; `OTX30`..`OTX35` in `tokenExchange.test.js`;
   `OCAK26` in `clientAuthKeys.test.js`; `CVSC1` in
   `components/api-server/test/config-validation-required-when-seq.test.js`;
   `CISN1`, `CISN2` in `cmc-inbox-scoped-notify.test.js`; `ECNT1`..`ECNT6`
   in `test/unit/event-change-notifications.test.js`; `GA22` in
   `cmc-group-accounts.test.js`; `HIAN1`, `HIAN2`, `AUHN1` in
   `components/cmc/test/`.
3. **Developer site.** Check the pages of this change are published with
   the release: cross-account messaging "Scoped listeners on the inbox",
   webhooks "Scoped notifications", the API reference "Scoped subscriptions
   (websockets)", OAuth2 "Where the exchange reads" and "What each method
   costs per request", infrastructure FAQ "How soon does a core see a change
   made on another core?".
4. **Withdrawn before release.** A change withdrawn is removed with its
   sentences and its codes; the two changes are independent.

Applied 2026-12-10, both changes **released in 2.0.0-rc.104** (tag on
`2f724ed2`; master `3e53c6aa`, `19aae72e`, `c52fe143`, `11327eef` and
`d30ea5e6` are in the tag, nothing withdrawn):
1. **Release.** "Not released at this walk" and "not released at this
   note's update" are removed from `soc2.CC6.3`,
   `hipaa-security.164.312(d)`, `164.312(a)(1)`, `iso-27001.A.8.14`,
   `A.5.17`, `context/webhooks-signal-only.md` and
   `docs/pryv-primitives.md` (`webhooks`), the version kept. The codes were
   already in the rows' `tests:` (added at the walk). `npm run validate` is
   clean against the tag's tree and against open-pryv.io master.
2. **Codes checked.** Every code of the table and of the context note is in
   the tag's test files (`OTX30` to `OTX35`: six codes, the change log names
   `OTX30` to `OTX32` for the token exchange alone).
3. **Developer site.** The pages named above are on the published
   developer site (rebuilt 2026-12-10 from dev-site2 `main` `802f971` and
   the publish picks).

### The sign-in policy in the platform store, with each core's own minimum; an administrator's second factor bound to the sign-in (open-pryv.io 2.0.0-rc.104, tag on `2f724ed2`, released 2026-12-10; rows walked 2026-12-10)

**Where the work lives.** open-pryv.io master `5c2a076b` (a fast-forward of
the branch `feat/platform-config-signin-floor`, its commits kept: `b8278e58`
the session and password-reset lifetimes read at each use and the HFS and
previews workers following the store, `32175886` the schema and the floor
rule, `fab3a60d` the routes and the two lockout guards, `de382a9b` tests and
docs, `b5835649` and `a221e0b8` review fixes, `1d901356` the second factor
bound to the sign-in, `6abd456a` second review fixes, plus merges of master).
Code: `components/business/src/platformConfig/schema.ts`
(`SIGN_IN_POLICY_KEYS`, `SHIPPED_POLICY_DEFAULTS`, `floorRank`,
`nearAnyOriginProblem`, `NOT_IN_STORE`), `platformConfig/index.ts`
(`operatorLocal`, the `floor` reason of `rowNotApplied`),
`platformConfig/filesReport.ts`,
`components/api-server/src/methods/systemPlatformConfig.ts`
(`trustedAppsRefusal`, `secondFactorRefusal`, `turnsOnOwnSecondFactor`,
`warnings`), `components/business/src/admin/sessions.ts` (`mfaSignInAt`,
`secondFactor`), `components/api-server/src/methods/systemAdmin.ts`,
`methods/helpers/mfaChange.ts` (`forgetSecondFactor`),
`methods/auth/login.ts`, `storages/interfaces/_shared/maxAge.ts`,
`config/lockdown-profiles/gitops.yml`. Public evidence: CHANGELOG-v2
`## Unreleased`, "Platform configuration: sign-in policy, with each core's
own minimum" and "Fix: an administrator's second factor no longer outlives
the sign-in or the enrolment"; CHANGELOG-v2-back. Developer site: dev-site2
`main` `6d5685b` (platform configuration "Sign-in policy and a core's own
minimum" and its sub-sections, administrators, MFA and rate limiting pages,
the admin reference, the change log 2.0.0-rc.104), not published at this
walk.

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Section A holds no chip queued against these rows for this work
(the `MFA-MODERN-METHODS` chips of `iso-27001.A.8.5`, `A.5.17` and
`hipaa-security.164.312(d)` are about other methods and stay). Rows say
"2.0.0-rc.104" with the master SHA and "not released at this walk"; the
context note and the primitive say "not released at this note's update". As
for the other rc.104 walks, the codes and the store keys were added to the
rows' `tests:` and `config_keys:` at the walk: every code is on open-pryv.io
master, which `npm run validate` reads (`[PCFn]` of
`components/business/test/unit/platformConfig-signinPolicy.test.js`,
`[SYPFn]` of `components/api-server/test/system-platform-config-signin.test.js`,
`[SMXAn]` of `components/storage/test/unit/lifetimesAtUse.test.js`; no
other test file uses these codes).

| Scope | Ref | What changed | Added to `tests:` |
|---|---|---|---|
| iso-27001 | A.8.2 | `config:security` with a recent second factor for the 25 sign-in policy keys; the two lockout guards and that they are no barrier against an owner session in other hands; `secondFactor` on the session, the password-only reuse fix, sessions ended when a second factor is removed; 23 keys added to `config_keys:` | `PCF2`, `SYPF9`, `SYPF10`, `SYPF11`, `SYPF14`, `SYPF15`, `SYPF16`, `SYPF17` |
| iso-27001 | A.8.5 | "same values on every core" for the MFA `attempts` block qualified; new paragraphs "The sign-in policy from the platform store" (tighten only: limiters never laxer than the shipped default, the second factor never off, no any-origin or near-any trusted app; a core's own stricter value kept) and "An administrator's second factor is bound to the sign-in that released the token" (the fix, its window rc.91 to rc.103, sessions ended when a second factor is removed) | `SYPF1`, `SYPF2`, `SYPF3`, `SYPF6`, `SYPF12`, `SYPF15`, `SYPF16`, `SYPF17`, `PCF3`, `PCF13` |
| iso-27001 | A.8.9 | new paragraph "The sign-in policy in the platform store, with each core's own minimum": the floor rule (any operator layer, the shipped defaults no minimum, compared as the core reads it, fail closed), `clampedBy` / `localFloor` / `floor`, `wouldApplyHere`, the files report's `floor`, `auth.trustedApps` replace and pin, the HFS and previews workers following the store, what stays in the files; the 25 keys added to `config_keys:` | `PCF1`, `PCF2`, `PCF4`, `PCF5`, `PCF6`, `PCF7`, `PCF8`, `PCF10`, `PCF11`, `SYPF7`, `SYPF8`, `SYPF13` |
| iso-27001 | A.5.17 | new paragraph "Password rules and session lifetimes for the whole platform" (bounds, read at use, a core's stricter rule kept, no expiry within 30 days nor while the reset mail is off) | `SYPF1`, `SYPF4`, `SYPF12`, `SMXA1`, `SMXA2`, `SMXA3`, `PCF4`, `PCF9` |
| hipaa-security | 164.312(d) | "same values on every core" qualified; "Administrators authenticate as themselves": the fix, sessions ended when a second factor is removed, `secondFactor`, the second-factor policy in the store (on only, never off), the guard on the administrators' requirement | `SYPF6`, `SYPF11`, `SYPF12`, `SYPF15`, `SYPF16`, `SYPF17`, `PCF3`, `PCF5` |
| hipaa-security | 164.312(a)(2)(iii) | new paragraph "One session lifetime for the whole platform": `auth.sessionMaxAge` read at each use by every worker (before: read when the storages started), a shorter lifetime applied at a session's next use; `admin.session.ttlMinutes` | `SYPF4`, `SYPF5`, `SMXA1`, `SMXA3`, `PCF11` |
| hipaa-security | 164.308(a)(5)(ii)(D) | new paragraph "The password rules, per core or for the whole platform"; `config_keys:` the five real keys instead of `auth.passwordRules`, which no release reads | `SYPF1`, `SYPF12`, `PCF4`, `PCF9` |
| hipaa-security | 164.308(a)(5)(ii)(C) | new paragraph "The limits for the whole platform" (never laxer than the default, a core's stricter value kept, a 0 behind a proxy kept only with the key pinned) | `SYPF2`, `SYPF3`, `SYPF15`, `PCF3` |
| soc2 | CC6.1 | administrators paragraph: the fix, sessions ended when a second factor is removed, the sign-in policy in the store (tighten only, a core's own value kept) | `SYPF7`, `SYPF9`, `SYPF12`, `SYPF16`, `SYPF17` |
| soc2 | CC6.2 | administrators' credentials: removing a second factor ends the account's administrator sessions | `SYPF17` |

Also updated: `context/rate-limiting-and-dos-protection.md` (new bullet "The
limiters in the platform store"), `docs/pryv-primitives.md`
(`platform-administrators`: "The second factor bound to the sign-in").

Walked without change:
- **`iso-27001.A.8.21`** (failed-password limits and the MFA backoff
  among the network service limits): what the limiters do is unchanged;
  it points to A.8.5, which now says where they may be held.
- **`services.mfa.mode` rows** (`diga.A1.2.4`, `gdpr.Art.28` and
  `gdpr.Art.32` SMS provider, `hipaa-security.164.308(a)(5)(ii)(D)`
  overview): the legacy selector, the TOTP parameters and the SMS settings
  stay in each core's files.
- No other row named `admin.session.requireMfa`, `auth.trustedApps`,
  `auth.sessionMaxAge` or the limiters before this walk.
- **Audit rows** (`hipaa-security.164.312(b)`, `iso-27001.A.8.15`): the
  writes go through `system.platformConfig.set` / `.delete` / `.seed`,
  recorded with the values before and after, as the earlier store keys; no
  new audit method.

Section B:
- **B.1**: no new API method, no new error id, no new audit method id. New
  answer fields: `floor`, `localFloor`, `clampedBy` (list, get, write,
  seed), `wouldApplyHere` (dry run), `warnings` (write, dry run, delete,
  seed); two more `409 would-lock-out` cases (`data: { key, origin, appId }`
  for `auth.trustedApps`; `data: { key, secondFactor: false }` for
  `admin.session.requireMfa` / `services.mfa.active`); `secondFactor` on
  `GET /system/admin/session`. Behaviour changes: removing a second factor
  ends the account's administrator sessions; the files report lists a line
  of these keys `floor`, never `removable`.
- **B.11** (config keys): 25 store keys, owner only with a recent second
  factor, `appliesAt: live`: `auth.passwordComplexityMinLength`,
  `auth.passwordComplexityMinCharCategories`,
  `auth.passwordPreventReuseHistoryLength`, `auth.passwordAgeMinDays`,
  `auth.passwordAgeMaxDays`, `auth.passwordAttempts.freeFailures`,
  `.baseSeconds`, `.maxSeconds`, `.windowSeconds`, `.perIp.maxFailures`,
  `.perIp.windowSeconds`, `auth.sessionMaxAge`,
  `auth.passwordResetRequestMaxAge`, `auth.trustedApps`,
  `admin.session.ttlMinutes`, `admin.session.stepUpMinutes`,
  `admin.session.requireMfa`, `services.mfa.active`,
  `services.mfa.methods.totp.active`,
  `services.mfa.allowLoginWhenMethodInactive`,
  `services.mfa.attempts.perSession`, `.perAccountWindowSeconds`,
  `.backoff.freeFailures`, `.backoff.baseSeconds`, `.backoff.maxSeconds`:
  `iso-27001.A.8.9` and `A.8.2` (all; A.8.2 already listed
  `admin.session.requireMfa` and `stepUpMinutes`); the password rules and
  lifetimes also `iso-27001.A.5.17` and
  `hipaa-security.164.308(a)(5)(ii)(D)`; the switches `iso-27001.A.8.5` and
  `hipaa-security.164.312(d)`; `admin.session.ttlMinutes`
  `hipaa-security.164.312(a)(2)(iii)`. Never in the store, by decision:
  `services.mfa.mode`, the TOTP `digits`, `periodSeconds`, `issuer`,
  `driftSteps`, `services.mfa.sessions.*`, `services.mfa.defaultMethod` and
  the SMS settings (with `admin.localPolicy`, `admin.lockdown` and
  `auth.adminAccessKeyScope` as before). Platform DB: rows of these keys
  under the existing platform configuration keyspace; the administrator
  session row gains `secondFactor`, the role row `secondFactorClearedAt`. No
  response header; backups unchanged. Operator notices: write these keys
  once every core runs the release; copy the `gitops` profile again (it
  lists the 25 keys); on a rollback remove them from it.
- **B.2 to B.10**: none.

At release:
1. **Release.** This block assumes 2.0.0-rc.104. If the work ships in
   another release, replace "2.0.0-rc.104" in the rows, the context note,
   the primitive and this heading. Remove "not released at this walk" /
   "not released at this note's update" (the words may be split by line
   breaks), keep the version, check the tag contains `5c2a076b`, run
   `npm run validate` against the tag's tree and rename this heading with
   the tag and its date.
2. **Codes to check then**: `PCF1` to `PCF14` in
   `components/business/test/unit/platformConfig-signinPolicy.test.js`,
   `SYPF1` to `SYPF17` in
   `components/api-server/test/system-platform-config-signin.test.js`,
   `SMXA1` to `SMXA4` in `components/storage/test/unit/lifetimesAtUse.test.js`.
3. **Developer site.** Check the pages named above are published with the
   release (dev-site2 `6d5685b` or later on its default branch).
4. **Withdrawn before release.** The fix (the second factor bound to the
   sign-in, sessions ended when it is removed) and the store keys are
   independent: a change withdrawn is removed with its sentences and its
   codes.

Applied 2026-12-10, all the changes **released in 2.0.0-rc.104** (tag on
`2f724ed2`; master `5c2a076b` and the branch commits `b8278e58`,
`32175886`, `fab3a60d`, `de382a9b`, `b5835649`, `a221e0b8`, `1d901356`,
`6abd456a` are in the tag, nothing withdrawn):
1. **Release.** "Not released at this walk" and "not released at this
   note's update" are removed from `iso-27001.A.8.2` (twice), `A.8.5`
   (three times), `A.8.9`, `A.5.17`, `hipaa-security.164.312(d)`,
   `164.312(a)(2)(iii)`, `164.308(a)(5)(ii)(D)`, `164.308(a)(5)(ii)(C)`,
   `soc2.CC6.1`, `soc2.CC6.2`, `context/rate-limiting-and-dos-protection.md`
   and `docs/pryv-primitives.md` (`platform-administrators`), the version
   kept. The codes and the 25 store keys were already in the rows'
   `tests:` and `config_keys:` (added at the walk); the tag's gitops profile
   lists the 25 keys. `npm run validate` is clean against the tag's tree and
   against open-pryv.io master.
2. **Codes checked.** `PCF1` to `PCF14`, `SYPF1` to `SYPF17` and `SMXA1` to
   `SMXA4` are in the tag's test files named above.
3. **Developer site.** The pages named above are on the published
   developer site (rebuilt 2026-12-10 from dev-site2 `main` `802f971`, which
   holds `6d5685b`).

### The hostings hierarchy in the platform store; a core closed to new accounts from the administration API (open-pryv.io 2.0.0-rc.106, tag on `375d32b4`, released 2026-12-11; rows walked 2026-12-11)

**Where the work lives.** open-pryv.io branch `feat/platform-config-hostings`
(commits `f3d8072f` the store key, the in-use guard and the availability
route, `2132b797` changelogs, `038bfba8` follow-ups, `ac2b102b` review
fixes, `2009d13f` changelogs and setup docs; master merged in at
`fca190ec`), not on master at this walk. Code:
`components/business/src/platformConfig/schema.ts` (`HOSTINGS_KEYS`,
`HOSTINGS_VALUE`, `replaces`), `platformConfig/hostingsGuard.ts`,
`components/api-server/src/methods/helpers/hostingsChange.ts`,
`components/api-server/src/methods/systemPlatformConfig.ts`
(`hostingsInUseCheck`, `system.cores.setAvailability`,
`closureWarnings`), `components/business/src/admin/coreAvailability.ts`,
`admin/permissions.ts` and `admin/roles.ts` (`cores:availability`),
`admin/lockdown.ts` (`LOCKABLE_PERMISSIONS`),
`components/audit/src/apiMethods/platformConfig.ts`,
`components/platform/src/Platform.ts` (`registerSelf`),
`components/business/src/bootstrap/ackHandler.ts`,
`bootstrap/DnsRegistration.ts`, `bin/platform-config.js`
(`--allow-orphans`), `config/lockdown-profiles/gitops.yml`. Public
evidence: CHANGELOG-v2 `## Unreleased` "Hostings hierarchy in the platform
store; a core opened or closed to new accounts from the administration
API", CHANGELOG-v2-back. Developer site: dev-site2 `main` `a00bf4f`
(platform configuration "The hostings hierarchy" and "Closing a core to new
accounts", lockdown `permissions.refused`, administrator roles,
administration audit trail, the admin and system references, the change log
2.0.0-rc.106), not published at this walk.

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Rows say "2.0.0-rc.106 (not released at this walk)"; the
primitive says "not released at this note's update". **The test codes are
not added to the rows' `tests:` at this walk**: they exist only on the
branch, and `npm run validate` (and the CI) read open-pryv.io master. They
are added at the merge (below).

| Scope | Ref | What changed | Added to `config_keys:` |
|---|---|---|---|
| iso-27001 | A.5.15 | scopes matched against a hierarchy the store may hold; the in-use guard keeps a grant's reach from shifting unseen; `cores:availability` | |
| iso-27001 | A.8.2 | new paragraph: `config:security` with a recent second factor for `hostings`, the in-use guard, `--allow-orphans` recorded; `cores:availability` (owner, operator, platform scope, step-up), lockable alone, the files' floor; the `permissions.refused` list names it | `hostings` |
| iso-27001 | A.8.9 | new paragraph "The hostings hierarchy in the platform store; cores closed to new accounts": one row replacing the files whole, bounded schema, the guard and its first-row rule, `warnings` for OAuth clients and publishers, `core.hosting` in the files, closure from the API with the files as floor, kept over restarts, the new fields of the cores list, what a closure does not change | `hostings` |
| iso-27001 | A.8.15 | new paragraph: `system.cores.setAvailability` (before and after), the `hostings` writes, `admin.cli.platformConfig.orphansAllowed` (cores and grants left out, OS user, nothing done without the record) | |
| hipaa-security | 164.312(b) | the two new platform-trail records | |
| hipaa-security | 164.308(a)(4)(ii)(B) | the hierarchy behind the scopes in the store, owner only, orphaning refused | |
| soc2 | CC6.3 | `cores:availability` a permission of its own, lockable; the hierarchy owner only, orphaning refused | |
| gdpr | Art.32 | the lockdown's permission list names `cores:availability` | |
| gdpr | Art.3 | new paragraph: the hierarchy in the store cannot move a core (`core.hosting` stays in its files); closed cores and `hosting-unavailable`; a registration without a hosting with every core closed still lands where received | |

Also updated: `docs/pryv-primitives.md` (`data-residency`: one bullet;
`platform-administrators`, lockdown: `cores:availability`).

Walked without change:
- **`gdpr.Art.45`, `Art.46`, `hds` and `iso-27701` / `swiss-nlpd` rows
  citing `auth.hostings`**: they rest on the per-core hosting and the
  refusal of a hosting no available core serves, both unchanged; `gdpr.Art.3`
  carries the new paragraph they point to.
- **`iso-27001.A.8.15` / `hipaa-security.164.312(b)` retention and export
  paragraphs**: the new records follow the trail's existing retention,
  export and prune rules.
- **Restart of a core's workers** (`iso-27001.A.8.9`): unchanged, still
  `cores:write`; the `gitops` profile does not refuse it.

Section B:
- **B.1**: new API method `system.cores.setAvailability` (`PUT
  /system/admin/cores/:coreId/availability`, body `{ available }`,
  `cores:write` + `cores:availability`, a recent second factor, audited in
  the platform trail); new error ids `platform-config-in-use` (409, `data: {
  key, cores, coresTotal, grants, grantsTotal }`), `core-closed-in-files`
  and `core-not-joined` (409, `data.coreId`); `admin-lockdown-permission`
  now also for `cores:availability`; `warnings` on the `hostings` write,
  delete and seed and on the availability answer; `GET /system/admin/cores`
  adds `closed`, `closedAt`, `closedBy`, `closedInFiles`, `joined`,
  `place`, `hierarchy`. New audit method ids `system.cores.setAvailability`
  and `admin.cli.platformConfig.orphansAllowed`. New administrator
  permission `cores:availability` (platform only, `owner` and `operator`).
  Behaviour changes: the join acknowledgement no longer opens a core an
  administrator closed; `bin/bootstrap.js revoke-token` (and the rollback of
  `new-core`) leaves a joined core's entry and DNS records alone.
- **B.11** (config keys): store key `hostings` (owner only with a recent
  second factor, `appliesAt: live`, replaces the files' value whole):
  `iso-27001.A.8.2` and `A.8.9`. `core.hosting` and `core.available` stay
  per core in the files (the files are the floor for `available`).
  `admin.lockdown.permissions.refused` accepts `cores:availability` (a
  release earlier than 2.0.0-rc.106 refuses to start with it). Platform DB:
  the `hostings` row under the platform configuration keyspace; a core's
  entry gains `availableFile` and `closed: { at, by }`. No response header;
  backups unchanged. Operator notices: write the row once every core runs
  the release; copy the `gitops` profile again (it lists `hostings` and
  refuses `cores:availability`); on a rollback remove both from it.
- **B.2 to B.10**: none.

At merge and release:
1. **Merge.** Done 2026-12-11: codes added at open-pryv.io master
   `fca190ec`, validated against it. Once open-pryv.io master holds the branch, add the codes to
   the rows' `tests:` and run `npm run validate` against master:
   `iso-27001.A.8.2` `PCH2`, `PCH3`, `PCH7`, `PCHA4`, `PCHA5`;
   `iso-27001.A.8.9` `PCH1`, `PCH3`..`PCH8`, `PCHA1`..`PCHA3`, `PCHA5`,
   `PLCS17`, `PLCS18`, `ACKCL`; `iso-27001.A.5.15` `PCH3`, `PCH6`;
   `iso-27001.A.8.15` and `hipaa-security.164.312(b)` `PCH7`, `PCHA4`;
   `gdpr.Art.3` `PCHA1`. Where they are:
   `components/api-server/test/system-platform-config-hostings.test.js`
   (`PCH1`..`PCH8`, `PCHA1`..`PCHA5`),
   `components/business/test/unit/platformConfig-schema.test.js`
   (`PLCS17`, `PLCS18`), `bootstrap-ackHandler.test.js` (`ACKCL`),
   `bootstrap-DnsRegistration.test.js` (`DNSJN`), `bootstrap-cliOps.test.js`
   (`BRVK2`). A code renamed or dropped before the merge is fixed here
   first.
2. **Release.** This block assumes 2.0.0-rc.106. If the work ships in
   another release, replace "2.0.0-rc.106" in the rows, the primitive and
   this heading. Remove "not released at this walk" / "not released at this
   note's update" (the words may be split by line breaks), keep the
   version, check the tag contains the branch's commits, run `npm run
   validate` against the tag's tree and rename this heading with the tag and
   its date.
3. **Developer site.** Check the pages named above are published with the
   release (dev-site2 `a00bf4f` or later on its default branch).
4. **Withdrawn before release.** The store key and the availability route
   are independent: a change withdrawn is removed with its sentences.

Applied 2026-12-11, both changes **released in 2.0.0-rc.106** (tag on
`375d32b4`): `f3d8072f`, `2132b797`, `038bfba8`, `ac2b102b`, `2009d13f` and
the merge base `fca190ec` are in the tag; "not released at this walk" /
"not released at this note's update" removed from the rows (iso-27001 A.5.15,
A.8.2, A.8.9, A.8.15; hipaa-security 164.308(a)(4)(ii)(B), 164.312(b); soc2
CC6.3; gdpr Art.3, Art.32) and the primitive (`data-residency`,
`platform-administrators`). The codes of step 1 were already in the rows'
`tests:` (`68e1f25`), not added twice; `PCH1`..`PCH8`, `PCHA1`..`PCHA5`,
`PLCS17`, `PLCS18`, `ACKCL`, `DNSJN`, `BRVK2` are in the tag's test files.
The developer site pages named above are published (pryv.github.io
`3e6c7e46`, from dev-site2 `main` `fad2c5d`).

### Access requests: poll proof, decide proof, posted endpoint check (open-pryv.io 2.0.0-rc.106, tag on `375d32b4`, released 2026-12-11; rows walked 2026-12-11)

**Where the work lives.** Poll proof: open-pryv.io master `4e1c23b4`,
`2fd6dda9`, `76a610f2`. Decide proof and endpoint check: open-pryv.io
`1e19a66b` the decide proof, `dfe08124` the endpoint check, `633caeb4` and
`30c7ba85` review fixes, merged on master at `8ea7e3dc`. Code:
`components/api-server/src/routes/reg/access.ts` and `accessState.ts`
(challenge storage, the poll gate, the claim, the decide gate, the
endpoint comparison), `components/api-server/src/methods/service.ts`
(`features.accessRequestPollChallenge`, `features.accessRequestDecideProof`),
`config/default-config.yml` (`access.requirePollChallenge`,
`access.requireDecideProof`, `access.checkApiEndpoint`). Public evidence:
CHANGELOG-v2 `## Unreleased` "Access requests: optional poll proof",
"Access requests: optional decide proof", "Access requests: the posted
`apiEndpoint` of an ACCEPTED decision is checked". Clients: lib-js (poll
proof on by default in the browser sign-in flows, opt-in in
`Service.startAccessRequest`, not released at this walk);
app-web-user-account (claims requests, not released at this walk).

No Section A slug, no `planned:` chip (no backlog item queued one), no
tier shift; `reviewed_at` left unchanged. Rows say "2.0.0-rc.106, not
released at this walk". All codes below are in the rows' `tests:`,
validated against open-pryv.io master `8ea7e3dc`.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| gdpr | Art.32 | new per-aspect bullet "Sign-in request keys" after "Credential hand-off": both proofs, the two settings, the endpoint check, what is not covered | `RAPV3`, `RAPV4`, `RAPV6`, `RAPV10`, `RADP4`, `RADP7`, `RADP9`, `RAEP2` | `access.requirePollChallenge`, `access.requireDecideProof`, `access.checkApiEndpoint` |
| hipaa-security | 164.312(e)(1) | new paragraph "The sign-in request key no longer carries the credential" after the credential hand-off paragraph | `RAPV3`, `RAPV6`, `RAPV10`, `RAL6`, `RADP4`, `RAEP1`, `RAEP2`, `RAL7` | the same three |
| hipaa-security | 164.312(d) | new paragraph "Who collects and who decides a sign-in request" (binds the outcome to the app process and page session, does not identify the person) | `RAPV3`, `RAPV4`, `RAPV10`, `RADP4`, `RADP5`, `RADP9` | `access.requirePollChallenge`, `access.requireDecideProof` |
| soc2 | CC6.1 | new paragraph "The sign-in request key" after "Credential transmission to third parties" | `RAPV3`, `RAPV6`, `RAPV10`, `SN15`, `RADP4`, `RADP9`, `RAEP2`, `SN16` | the same three |
| iso-27001 | A.5.17 | new paragraph "The sign-in request key stops being the credential" after "Transmitting authentication information to a third party": the implementer's handling part | `RAPV1`, `RAPV3`, `RAPV10`, `RADP1`, `RADP9` | `access.requirePollChallenge`, `access.requireDecideProof` |
| iso-27001 | A.8.5 | new paragraph "Sign-in requests: a poll proof and a decide proof" (full statement: threat, both proofs, settings, endpoint check, residuals) | `RAPV1`..`RAPV13`, `XS12D`, `RAL6`, `SN15`, `RADP1`..`RADP16`, `XS12E`, `RAL7`, `RAEP1`..`RAEP3`, `RAL8`, `SN16`, `XIDFF10` | the same three |

Also updated: `context/code-security-review-2026.md`, new section
"Residual risks narrowed since the review" (the poll key as only bearer of
the token, and deciding with the key alone: narrowed, opt-in, with what
stays open).

Walked without change:
- **`iso-27001.A.8.21` / `context/rate-limiting-and-dos-protection.md`**:
  no new budget; the claim write adds a constant size and is not subject
  to `access.maxRequestBytes`; a wrong verifier burns nothing and counts
  nothing.
- **`iso-27001.A.8.12`, `A.8.15`, log rows**: the verifiers and challenges
  are never logged (`RAL6`, `RAL7`, `RAL8`); refusals log a
  reference to the request; nothing new audited.
- **`iso-27001.A.8.26`** (the `returnURL` and requester display
  paragraphs): unchanged; the proofs do not identify the requester.
- **`gdpr.Art.7`, `hipaa-privacy.164.508`**: consent forms and external
  id checks behave as before once the verifier is shown (`XIDFF10`,
  cited on `iso-27001.A.8.5`).
- `docs/pryv-primitives.md`: no primitive changes meaning (B.4 none).

Section B:
- **B.1** (API behaviour, no new method): `POST /reg/access` takes
  `pollChallenge` and `pollChallengeMethod` (201 echo
  `pollChallengeMethod`); `GET /reg/access/:key` reads the request
  headers `Pryv-Poll-Verifier` and `Pryv-Decide-Challenge` (pending body
  echo `decideChallengeMethod`); `POST /reg/access/:key` reads
  `Pryv-Decide-Verifier` and checks the posted `apiEndpoint`. New error ids
  `invalid-poll-verifier` (401), `poll-challenge-required` (400),
  `access-request-claimed` (409), `invalid-decide-verifier` (401),
  `decide-proof-required` (400). Service information:
  `features.accessRequestPollChallenge`, `features.accessRequestDecideProof`.
- **B.11** (config keys, per core, classified by the existing `access.**`
  rule, not secrets): `access.requirePollChallenge` (default `false`),
  `access.requireDecideProof` (default `false`), `access.checkApiEndpoint`
  (`log` default, `enforce`; any other value counts as `log`). Security
  relevant: each turns a protection mandatory, and turning one on too early
  refuses legitimate apps or auth pages. No response header beyond the
  three request headers read; platform DB and backups unchanged (the
  request state is core-local memory, `cluster_kv`).
- **B.2 to B.10**: none.

At merge and release:
1. **Merge of the decide proof.** Done 2026-12-11: open-pryv.io master
   `8ea7e3dc`; the codes of the table are in the rows' `tests:` and cited
   in the prose, validated against it. Where they are:
   `components/api-server/test/reg-access.test.js` (`RADP*`, `RAEP*`),
   `log-redaction.test.js` (`RAL7`, `RAL8`), `access-state-cluster.test.js`
   (`XS12E`), `service-info.test.js` (`SN16`), `external-ids-flows.test.js`
   (`XIDFF10`).
2. **Release.** This block assumes 2.0.0-rc.106 for all three changes. If
   one ships in another release, name that release in the rows and the
   context note for its sentences. Remove "not released at this walk" /
   "not released at this note's update" (the words may be split by line
   breaks), keep the version, check the tag contains the commits above,
   run `npm run validate` against the tag's tree and rename this heading
   with the tag and its date. Name the lib-js and app-web-user-account
   releases that send the proofs once they are published.
3. **Withdrawn before release.** The three changes are independent: a
   change withdrawn is removed with its sentences, codes and keys.

Applied 2026-12-11, the three changes **released in 2.0.0-rc.106** (tag on
`375d32b4`): `4e1c23b4`, `2fd6dda9`, `76a610f2`, `1e19a66b`, `dfe08124`,
`633caeb4`, `30c7ba85` and the merge `8ea7e3dc` are in the tag; "not
released at this walk" / "not released at this note's update" removed from
the rows (gdpr Art.32; hipaa-security 164.312(e)(1), 164.312(d); soc2 CC6.1;
iso-27001 A.5.17, A.8.5) and `context/code-security-review-2026.md` ("released
2026-12-11"). Every code of the table is in the tag's test files.
Clients: app-web-user-account **0.45.0** (released 2026-12-11) claims
requests, named in `iso-27001.A.8.5`; lib-js sends the poll proof from the
`pryv` release after 3.24.0, **not published at this update** (npm `latest`
3.24.0): the rows' "from the release that ships it (not released at this
walk)" stays until then. Developer site published with the release
(pryv.github.io `3e6c7e46`).

Applied 2026-12-15: lib-js **`pryv` 3.25.0** (released 2026-12-11, on npm,
tag `3.25.0`) sends the poll proof by default in the sign-in button and
`AuthController` (`authRequest.pollProof: 'none'` opts out), opt-in in
`Service.startAccessRequest` (`{ pollProof: true }`); against a core older
than 2.0.0-rc.106 it sends no verifier. "from the release that ships it (not
released at this walk)" replaced with that release in `iso-27001.A.8.5` and
`gdpr.Art.32`. Source: lib-js `CHANGELOG.md` "3.25.0"; lib-js tests are
not in the validator's test-code scan, so no code was added.

**One sentence of this walk changed by the release:** "`iso-27001.A.8.21`
walked without change ... the claim write ... is not subject to
`access.maxRequestBytes`" no longer holds. 2.0.0-rc.106 bounds a request at
its creation by `access.maxRequestBytes` and its decision (claim and accept
included) by that limit plus a fixed 8 KiB; a decision past it is refused
with 413 and leaves the request pending. `iso-27001.A.8.21` now says so
(`tests:` `RAHR`, `RAC7`; `config_keys:` `access.maxRequestBytes`); the
memory bound of the live requests goes from about 160 MB to about 240 MB
with the defaults.

### Scoped notifications: stream deletions, updates leaving a scope, more of the core's own writes (open-pryv.io 2.0.0-rc.106, tag on `375d32b4`, released 2026-12-11; walked 2026-12-11)

**Where the work lives.** open-pryv.io 2.0.0-rc.106: the scoped notification
path of the core's own writes (2.0.0-rc.104) extended to `streams.delete`,
`events.update` leaving a scope, the account fields and the emails container,
series durations, shared secrets, `events.deleteAttachment`, the developer
space records and more cross-account messaging stamps. Tests
`CWSN1`..`CWSN11`, `HFSN1`, `HFSN2`, `HSNT1`, `CSAN1`, `HMAN1`, `HMAN2`,
`SSXS3` (in the tag). Public evidence: CHANGELOG-v2 `## 2.0.0-rc.106`, the
three "Scoped notifications" sections. Walked at the release.

Updated: `context/webhooks-signal-only.md` (one bullet after the 2.0.0-rc.104
one: what the path now carries, the stream-level signal above 100 events, the
shared-secret rule, more `eventsChanged` for unscoped listeners). No row
changed: the rows citing the signal-only design (`gdpr.Art.32`,
`hipaa-security.164.312(e)(1)`, `iso-27001.A.8.20`, `soc2.PI1.4`) point to
the context note, whose read bound is unchanged (a signal carries no event
and never more than the scope's access can read). No chip, no tier shift.

Also released in 2.0.0-rc.106, walked without change: the `runs` a webhook
keeps follow `webhooks.runsSize` (a bug fix, no row cites the number of
runs); `bin/bootstrap.js revoke-token` no longer removes a joined core
(recorded with the availability route above); the webhooks service run on
its own resolves stored scopes again at start (the 2.0.0-rc.105 fix's
coverage; the context note unchanged).

### Account delegation: a relationship bound to the delegate account, not its name; teardown deliveries of a deleted account retried; `bin/admin.js delegation audit-delegates` (open-pryv.io 2.0.0-rc.107, tag on `d9cc418f`, released 2026-12-13; rows walked 2026-12-11)

**Where the work lives.** open-pryv.io branch
`fix/delegation-teardown-binding` (head `65a0368e`, which merges master
`2919d855`), fast-forwarded into master at `65a0368e`, in the
2.0.0-rc.107 tag. Code:
`components/delegation/src/verify.ts` (the verdict),
`components/delegation/src/detach.ts` (`retireRelationship`),
`components/delegation/src/patMint.ts` (token issue and `getToken`),
`components/api-server/src/methods/helpers/delegationVerify.ts`,
`delegationAudit.ts`, `methods/delegations.ts` (the peer method, the list
checks, the outbox deliveries), `bin/admin.js` (the tool). Public
evidence: CHANGELOG-v2 `## 2.0.0-rc.107` "Delegation: a relationship is
bound to the delegate account, not its name";
`docs/setup-and-administrators.md` "Delegation relationships"; developer
site guide "When the delegate account is gone"
(`guides/account-delegation.md`, published with the release).

No Section A slug, no `planned:` chip (none was queued), no tier shift;
`reviewed_at` left unchanged. Rows say "2.0.0-rc.107, not released at
this walk". Codes validated against the branch head `65a0368e`.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| hipaa-security | 164.312(a)(1) | new paragraph "A delegation is bound to the delegate account, not its name" after the delegate-token paragraph: the check, the retire, the retry, the implementer's step, residuals | `DVER01`, `DVF01`, `DVF02`, `DV2C1`, `DV2C2`, `DAUD1`..`DAUD3`, `DRET1`..`DRET5`, `DCRC6`, `DCRC7`, `DRO01`..`DRO05` | none (`cmc.retryLoop.enabled` already there) |
| hipaa-security | 164.308(a)(1)(ii)(D) | the operator reports paragraph names `delegation audit-delegates` and its platform-trail record | `DAUD1`..`DAUD3` | none |
| hipaa-security | 164.308(a)(3)(ii)(C) | new paragraph "Delegates whose account is deleted" (termination of a workforce delegate); primitive `delegation` added | `DRO01`, `DRO03`, `DVF01`, `DV2C1`, `DRET1`, `DAUD3` | none |
| gdpr | Art.17 | "Relationships with other accounts" bullet: the CMC notices of a deleted account queued since 2.0.0-rc.64 (the sentence "sent once and not queued" was stale), the delegation ones from 2.0.0-rc.107, the binding to the account; primitive `delegation` added | `DRO01`, `DRO03`, `DVF01`, `DV2C1`, `DRET1`, `CRN01` | `cmc.retryLoop.enabled` |
| gdpr | Art.32 | "Delegate-account control" bullet: the binding and what a gone delegate loses | `DVF01`, `DVF02`, `DV2C1`, `DV2C2`, `DRET1`, `DAUD3` | none |
| soc2 | CC6.2 | new paragraph "De-provisioning when the delegate's own account goes" | `DVF01`, `DV2C1`, `DRET1`, `DRO01`, `DAUD1`, `DAUD3` | none |
| iso-27001 | A.5.16 | new paragraph "The relationship follows the delegate's identity, not its name" (name reuse, rename kept) | `DVF01`, `DVF02`, `DVF07`, `DV2C1`, `DPGN4`, `DRET1`, `DAUD3`, `CRN01` | none |
| iso-27001 | A.5.15 | "Delegate-account token class": the binding, a non-ending refusal no longer ends the relationship | `DVF01`, `DV2C1`, `DRET1`, `DGTS2`, `DVF08` | none |

Also updated: `context/delegation-model.md`, new section "Bound to the
delegate account, not its name" (the two gaps up to 2.0.0-rc.106, what
changes, the tool, the residuals) and a "Termination and erasure rows"
line in "Where this shows up in the matrix";
`context/code-security-review-2026.md`, "Residual risks narrowed since
the review": the delegation teardown across cores checked by name only,
narrowed, with what stays open.

Walked without change:
- **`hipaa-privacy.164.502(g)`, `gdpr.Art.8`** (personal representatives,
  parental control): who may act does not change; the relationship now
  ends when the representative's account is gone, which the rows above
  state.
- **`soc2.CC6.3`, `iso-27001.A.5.18`, `iso-27001.A.8.2`**: role changes,
  access-right reviews and privileged rights are unchanged; the removal on
  a gone delegate is stated on `soc2.CC6.2` and `A.5.16`.
- **`hipaa-security.164.312(b)`, audit rows**: the retire is recorded as
  before on the controlled account; the tool's run record is cited on
  `hipaa-security.164.308(a)(1)(ii)(D)` (below).
- **`gdpr.Art.19`**: notification of erasure to recipients concerns the
  subject's data, not delegation credentials.
- `docs/pryv-primitives.md`: no primitive changes meaning (B.4 none).

Section B:
- **B.1** (new API method, core-to-core only): `POST
  /:username/delegations/delegate-side/status`, method
  `delegations.getRelationshipStatus`, authenticated by the
  relationship's notify credential only (any other token `403`), answers
  `{ status, userId }`, refused on a suspended account. Behaviour
  changes: a retired control credential answers `403
  invalid-access-token` on `controlled-side/*` (was `410
  delegation-not-active`); `delegations.getToken` answers `503
  delegation-delivery-failed` for a refusal that does not end the
  relationship (any 401 or 403 marked it stale); `listDelegates` and
  `listControlled` check up to 10 relationships after answering.
- **New audit method** (platform trail): `admin.cli.delegation.delegatesAudited`
  (counts, and the account id with `--username`).
- **B.11** (no new config key): the retry of teardown deliveries rides
  `cmc.retryLoop.enabled` (default `true`); with it off they are sent once.
- **B.2 to B.10**: none.

At merge and release:
1. **Merge.** When `fix/delegation-teardown-binding` reaches open-pryv.io
   master, put the merge SHA in "Where the work lives" and validate the
   rows' codes against master.
2. **Release.** This block assumes 2.0.0-rc.107. If it ships in another
   release, name it in the rows and both context notes. Remove "not
   released at this walk" / "not released at this note's update" (the
   words may be split by line breaks), keep the version, check the tag
   contains the merge, run `npm run validate` against the tag's tree and
   rename this heading with the tag and its date. When `SECURITY-AUDIT.md`
   gets its entry for the release, align the residual wording of
   `context/code-security-review-2026.md` and cite the revision.
3. **Withdrawn before release.** Remove the sentences, the codes and the
   two context-note sections; restore the gdpr Art.17 sentence for the
   delegation notices only ("sent once"), keeping the CMC correction
   (queued since 2.0.0-rc.64), which does not depend on this work.

Applied 2026-12-14, the delegation binding **released in 2.0.0-rc.107**
(tag on `d9cc418f`, cut without the account transfer): the branch head
`65a0368e` is in master and in the tag (`merge-base --is-ancestor`); "not
released at this walk" / "not released at this note's update" removed from
the rows (hipaa-security 164.312(a)(1), 164.308(a)(1)(ii)(D),
164.308(a)(3)(ii)(C); gdpr Art.17, Art.32; soc2 CC6.2; iso-27001 A.5.15,
A.5.16) and both context notes (`context/delegation-model.md`, twice;
`context/code-security-review-2026.md`, "released 2026-12-13"). Every code
of the table is in the tag's test files. `SECURITY-AUDIT.md` has no entry
for 2.0.0-rc.107 at this update (its revision 44 follows the deploy):
the residual wording of `context/code-security-review-2026.md` stays as
walked until then. The developer site published the delegation pages with
the release (pryv.github.io `641d64c2`, from dev-site2 `main` `33f474a`
with the transfer docs reverted).

### Platform configuration: values of one core in the platform store; `coreConfig:write` and `coreConfig:security`; `core.hosting` as a row of a core (open-pryv.io 2.0.0-rc.107, tag on `d9cc418f`, released 2026-12-13; rows walked 2026-12-13)

**Where the work lives.** open-pryv.io master, merge `bd0e739d` (review
fixes in it), test fix `c36fe912`; codes validated against master
`ae6f2345`. Code: `components/boiler/src/config.ts` (scopes `core-store`
and `store-cache`), `components/business/src/platformConfig/schema.ts`
(`CORE_SCHEMA`, `perCore`, `lengthenOnlyLocal`,
`deletionRecordsRetentionCheck`), `platformConfig/pc/coreRows.ts`,
`components/api-server/src/methods/systemCoreConfig.ts`,
`routes/system-admin-core-config.ts`, `routes/systemRoutes/platformConfig.ts`,
`components/api-server/src/storeConfigBoot.ts`,
`components/business/src/admin/permissions.ts` and `admin/roles.ts`
(`coreConfig:write`, `coreConfig:security`),
`components/audit/src/apiMethods/platformConfig.ts`,
`components/platform/src/Platform.ts` (`followHostingRow`),
`bin/platform-config.js` (`core ...`, `export` `cores`, `import
--with-core-rows`), `bin/master.js` (`PRYV_PREVIEWS_WORKER`),
`config/lockdown-profiles/gitops.yml`. Public evidence: CHANGELOG-v2
`## 2.0.0-rc.107` "Platform configuration: values of one core in the
platform store", CHANGELOG-v2-back, `INSTALL.md` "Platform DB lost" (the
configuration rows are not in the platform backup). Developer site
(published with the release): "Platform configuration", "Per-core rows:
values of one core" (`customer-resources/platform-configuration.md`);
"Administrator roles", "Permissions" (`coreConfig:write`,
`coreConfig:security`, capability `coreConfig`); the administration
reference, "List a core's configuration rows" and the routes after it.

No Section A slug, no `planned:` chip (none was queued), no tier shift;
`reviewed_at` left unchanged. Rows say "2.0.0-rc.107, not released at this
walk"; the primitive says "not released at this note's update". The codes
are on open-pryv.io master, so they are in the rows' `tests:` at this walk.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.9 | new paragraph "Values of one core in the platform store" (precedence, judged at each load, a foreign row never loaded, the keys and their bounds, applies classes and readers, `core.hosting` republished, history, seed, `perCore` / `coreOverride`, files report, export / import / prune, what stays yours); the hostings paragraph points to it; `storages.platform.integrityCheckIntervalMs` as a row cannot turn the check off | `BCFL6`, `PCC1`..`PCC7`, `PCK1`, `PCK2`, `PCK3`, `PCK5`, `PCK6`, `PCK8`, `PCK9`, `PCK11`, `PCK14`..`PCK17`, `PCR1`, `PCR2`, `PCR7`, `PCR8` | the 41 per-core keys (`core.hosting` to `oauth.audienceBoundSessions`) |
| iso-27001 | A.8.2 | new paragraph: the two permissions (not platform-only, a grant covering the core, `requireLocalScope`), the owner-only keys (trusted proxies, audience binding, mail sender, deletion-record retention lengthen only), `core.hosting` at scope platform only, the step-up keys, unknown-key rows, the dry run, lockdown `coreConfig` (`readonly`, `hidden`), the rollout order | `ADRO22`, `PCR3`, `PCR4`, `PCR5`, `PCR6`, `PCR9`, `PCR10`, `PCR11`, `PCK7`, `PCK8`, `PCK10`, `PCK12`, `PCK13` | `core.hosting`, `http.trustedProxies`, `oauth.audienceBoundSessions`, `accesses.deletionRecords.retentionDays` |
| iso-27001 | A.5.15 | `core.hosting` as a row of the core: who may write it, a hosting of the hierarchy only, grants follow at once | `PCR5`, `PCR11`, `PCK6`, `PCK14` | `core.hosting` |
| iso-27001 | A.8.15 | new paragraph "The rows of one core": `system.coreConfig.set` / `.delete` / `.seed` in the core's platform trail, reads and the dry run not; `admin.cli.coreConfig.set` / `.unset` / `.prune` with the OS user; the CLI writes the row first and exits 3 when the record is missing (unlike `--allow-orphans`) | `PCR7`, `PCK16`, `PCK18` | none |
| iso-27001 | A.8.13 | new paragraph: no platform configuration row (platform-wide or of a core) is in the `bin/backup.js` platform backup; keep a `bin/platform-config.js export`, `import --with-core-rows` on each core | `PCK17` | none |
| hipaa-security | 164.312(b) | the platform trail paragraph: the API and CLI records of the rows of one core, exit 3; the access deletion records paragraph: a row may only lengthen the retention | `PCK12`, `PCR7`, `PCK16`, `PCK18` | none (`accesses.deletionRecords.retentionDays` already there) |
| hipaa-security | 164.316(b)(2)(i) | "Access deletion records": a row of a core, owner only, lengthen only against the core's files, a shorter row refused and not applied, removal gives the files back | `PCK10`, `PCK12` | none (already there) |
| hipaa-security | 164.308(a)(4)(ii)(B) | `core.hosting` as a row (platform scope only); the two new permissions, scoped to the core, `requireLocalScope` | `PCR5`, `PCR11`, `ADRO22`, `PCR3` | none |
| soc2 | CC6.3 | segregation: `coreConfig:write` (owner, operator) vs `coreConfig:security` (owner), a grant covering the core only, `core.hosting` to a platform owner only | `ADRO22`, `PCR3`, `PCR4`, `PCR11`, `PCK13` | none |
| gdpr | Art.3 | new paragraph: `core.hosting` as a row of the core (the rc.106 sentence "the store cannot move a core" holds on rc.106 only); who may write it; moves no data but relabels the core's hosting | `PCR5`, `PCR7`, `PCR11`, `PCK6` | none |
| gdpr | Art.32 | administrator access bullet: values of one core, the permissions, lockdown capability `coreConfig`; platform DB integrity: the check interval as a row of a core, a minute to a day (a row cannot turn it off) | `ADRO22`, `PCR6` | none (`storages.platform.integrityCheckIntervalMs` already there) |
| gdpr | Art.33 | breach scoping: the deletion-record retention as a row of a core may only lengthen | `PCK12` | none (already there) |

Also updated: `docs/pryv-primitives.md` (`data-residency`: `core.hosting`
as a row of a core; `platform-administrators`: "Values of one core").

Walked without change:
- **`iso-27001.A.8.21`, `iso-27001.A.8.6`, `hipaa-security.164.308(a)(5)(ii)(C)`,
  `context/rate-limiting-and-dos-protection.md`** (the call, JSON, stream,
  socket.io, access-request, DNS rate and password-check limits, the
  trusted proxies): each limit, its default and its reader are unchanged;
  a row of a core sets it within bounds that never turn it off (stated on
  `iso-27001.A.8.9`), and the readers an API worker sets up before its load
  take the row after it (`[PCK11]`). The previews worker takes
  `http.trustedProxies` at a restart of the service only (A.8.9).
- **`iso-27001.A.8.5`** (password checks under load, the mail templates):
  the password-check slots as a row cannot be turned off; the mail sender
  as a row of a core is owner only (A.8.2); no template rule changes.
- **`gdpr.Art.5`, `gdpr.Art.15`, `gdpr.Art.25`** (the deletion records as
  the narrow built-in purge): still opt-in and per core; the row rule is
  stated on `hipaa-security.164.316(b)(2)(i)` and `gdpr.Art.33`.
- **`hipaa-security.164.308(a)(7)(ii)(A)`**: configuration rows are not
  ePHI; the backup note is on `iso-27001.A.8.13`.
- **`soc2.CC8.1`, `iso-27001.A.8.32`** (change management): the history,
  dry run, restart flags and trail of the rows of a core are cited on
  `iso-27001.A.8.9` and A.8.15.
- **`gdpr.Art.45`, `Art.46`, `hds`, `iso-27701`, `swiss-nlpd`** rows citing
  `auth.hostings`: the refusal of a hosting no available core serves is
  unchanged; the relabelling a `core.hosting` row allows is stated on
  `gdpr.Art.3`, which they point to.

Section B:
- **B.1** (new API methods, `/system` administration): `GET
  /system/admin/core-config/:coreId` (`system.coreConfig.list`,
  `config:read`), `GET .../history` (`system.coreConfig.history`), `GET
  .../:key` (`system.coreConfig.get`), `PUT .../:key` body `{ value,
  ifRev?, validateOnly? }` (`system.coreConfig.set`, or
  `system.coreConfig.validate` for the dry run, not recorded;
  `coreConfig:write`), `DELETE .../:key?ifRev=`
  (`system.coreConfig.delete`), `POST .../seed` body `{ keys }`
  (`system.coreConfig.seed`, always a recent second factor). Served by the
  core named only. New error ids `core-config-wrong-core` (409,
  `data.coreId`: the core that answered) and `core-hosting-unknown` (409,
  `data.hostings`); `platform-config-lengthen-only` now also for a row of
  a core (`data.local`: the core's own value). `GET
  /system/admin/platform-config` entries gain `perCore` and
  `coreOverride`; `restartPending` / `hostRestartPending` count the rows
  of each core. New audit method ids (platform trail):
  `system.coreConfig.set`, `.delete`, `.seed`, and the CLI acts
  `admin.cli.coreConfig.set`, `.unset`, `.prune`. CLI:
  `bin/platform-config.js core list | get | set | unset | history | prune`,
  `export` adds `cores`, `import --with-core-rows`.
- **B.11** (config keys, permissions, platform DB, backups): 41 per-core
  keys, plus the two `perCore` mail sender keys, may be held as rows of a
  core (list in CHANGELOG-v2 and on `iso-27001.A.8.9`); security relevant: `core.hosting` (`config:security`
  at scope platform, step-up, a hosting of the hierarchy),
  `http.trustedProxies`, `oauth.audienceBoundSessions` (`true` only),
  `accesses.deletionRecords.retentionDays` (owner only, lengthen only
  against the core's files) and the mail sender `services.email.from.name`
  / `.address` (owner only per core, `perCore` platform keys); step-up:
  the access-request switches (strict value only), the DNS rate limits and
  password-check slots (minimum 1), the worker counts; bounded, not
  step-up: `storages.platform.integrityCheckIntervalMs` (a minute to a
  day: a row cannot turn the check off, `0` stays a file line).
  New administrator permissions `coreConfig:write` (`owner`, `operator`)
  and `coreConfig:security` (`owner`, in the owner-only list), neither
  platform-only; new lockdown capability `coreConfig` (the `gitops`
  profile sets `readonly`; a release earlier than 2.0.0-rc.107 refuses a
  lockdown naming it). Platform DB: rows `core-config/<coreId>/<key>`
  with their revisions and history; nothing written at upgrade; a
  downgrade ignores them. Backups: no configuration row is in the
  `bin/backup.js` platform backup (platform rows included); the supported
  copy is `bin/platform-config.js export` / `import --with-core-rows`. No
  response header.
- **B.2 to B.10**: none.

Point found at this walk and closed before the release: a row of
`storages.platform.integrityCheckIntervalMs` could be `0` (no check) from
`coreConfig:write` without a second factor; open-pryv.io 2.0.0-rc.107 bounds
the row to a minute to a day (`[PCK2]`), and `iso-27001.A.8.9`,
`gdpr.Art.32` and the B.11 line above say so.

At release:
1. **Release.** This block assumes 2.0.0-rc.107. If the work ships in
   another release, replace "2.0.0-rc.107" in the rows, the primitive and
   this heading. Remove "not released at this walk" / "not released at
   this note's update" (the words may be split by line breaks) from
   `iso-27001.A.8.9`, `A.8.2`, `A.5.15`, `A.8.15`, `A.8.13`,
   `hipaa-security.164.312(b)` (twice), `164.316(b)(2)(i)`,
   `164.308(a)(4)(ii)(B)`, `soc2.CC6.3`, `gdpr.Art.3`, `Art.32` (twice),
   `Art.33` and `docs/pryv-primitives.md` (`data-residency`,
   `platform-administrators`), keep the version, check the tag contains
   `bd0e739d` and `c36fe912`, check every code of the table is in the
   tag's test files, run `npm run validate` against the tag's tree and
   rename this heading with the tag and its date.
2. **Master commit named.** `iso-27001.A.8.2` and `A.8.9` name master
   `bd0e739d`; keep it, or add the tag beside it.
3. **Developer site.** When dev-site2 publishes the platform
   configuration guide for per-core rows, the administrator roles
   (`coreConfig:write`, `coreConfig:security`, capability `coreConfig`)
   and the system reference (the six routes, `core-config-wrong-core`,
   `core-hosting-unknown`), name the pages in "Where the work lives" and
   in `iso-27001.A.8.9` and `A.8.2`.
4. **Withdrawn before release.** Remove the sentences, the codes and the
   config keys added above, the two primitive bullets and this block;
   restore the gdpr Art.3 paragraph without its rc.107 follow-up.

Applied 2026-12-14, the rows of one core **released in 2.0.0-rc.107** (tag
on `d9cc418f`): `bd0e739d`, `c36fe912` and the validated master `ae6f2345`
are in the tag (`merge-base --is-ancestor`), and so is the bound of
`storages.platform.integrityCheckIntervalMs` as a row (a minute to a day in
the tag's `CORE_SCHEMA`). "not released at this walk" / "not released at
this note's update" removed from the rows (iso-27001 A.8.9, A.8.2, A.5.15,
A.8.15, A.8.13; hipaa-security 164.312(b), twice, 164.316(b)(2)(i),
164.308(a)(4)(ii)(B); soc2 CC6.3; gdpr Art.3, Art.32, twice, Art.33) and
the two primitive bullets (`data-residency`, `platform-administrators`).
Master `bd0e739d` kept in `iso-27001.A.8.2` and `A.8.9`, which now name the
developer site pages (step 3). Every code of the table is in the tag's
test files. Developer site published with the release (pryv.github.io
`641d64c2`).

### The key root `auth.keyRoot`, apart from the admin key (open-pryv.io 2.0.0-rc.108, tag on `2c3078a7`, released 2026-12-16; rows walked 2026-12-14)

**Where the work lives.** open-pryv.io master `886acf4d` (commits
`37497492` key root, `afd78cbb` bootstrap bundle version 6, `a50b1c9c`
docs, `5af70eb9` `bin/init.js` and `bin/check-config.js`, `13dfbadd`
review fixes), shipped in 2.0.0-rc.108 (tag on `2c3078a7`, released
2026-12-16).
Code: `components/business/src/keys/keyRoot.ts` (`readKeyRoot`,
`purposeKey`, `keyRootCheck`, `describeKeyRoot`),
`components/business/src/keys/keyRootGuard.ts` (platform store row
`key-root/check`, `keyRootAtBoot`, `verifyKeyRoot`), the resolvers that
read the root instead of the admin key (`accesses/tokenProtection.ts`,
`auth/storeKeyHash.ts`, `autoDeletion/state.ts`, `erasureLedger/index.ts`,
`mfa/totpKeys.ts`, `mfa/smsSendLimits.ts`, `components/platform/src/Platform.ts`
for the telemetry credentials), `bootstrap/{Bundle,resolveContext,cliOps,applyBundle}.ts`,
`effectiveConfig/{classification,snapshot}.ts`, `platformConfig/schema.ts`,
`admin/setupChecks.ts`, `bin/init.js`, `bin/check-config.js`. Public
evidence: CHANGELOG-v2 `## 2.0.0-rc.108` "Operator notice: the
key root `auth.keyRoot`, apart from the admin key", CHANGELOG-v2-back,
`INSTALL.md` "The key root", `SINGLE-TO-MULTIPLE.md` "Rotating the admin
key" and "Taking the stored data off an exposed root",
`config/default-config.yml`; developer site (published with
2.0.0-rc.108): `customer-resources/administrators.md` "The key root and
rotating the admin key".

What changed: a new optional SECRET, platform-wide key `auth.keyRoot`
(YAML only, a string used as is) becomes the root of every key derived
without a dedicated setting (stored tokens and session ids, TOTP secrets,
the erasure ledger, transfer identities and links, store-key hashes, SMS
destination counters, telemetry credentials); empty, the admin key, as
before, with a warning at every start. A root equal to the former admin
key gives every key byte for byte, so the admin key rotates with no
migration. The first core of the release records a check value of the
root in the platform store; a core with another root refuses to start
(before, a changed admin key made TOTP codes and the telemetry
credentials fail silently). The root cannot be changed in that release;
the exposed-root remedy is a dedicated key per purpose. Mandatory in a
later release.

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Every sentence added names its release with "not yet released
at this walk" / "not yet released at this note's update". The rows were
walked on the branch, so the test codes stayed in prose until the merge
(the validator resolves `tests:` against the default branch); they joined
the rows' `tests:` at the merge (see "Merge applied" below).
`auth.keyRoot` joined the `config_keys:` at the walk (the validator does
not resolve config keys).

| Scope | Ref | What changed | Tests added at this walk | To add at the merge |
|---|---|---|---|---|
| iso-27001 | A.8.24 | new paragraph "The key root apart from the admin key": what derives from it, zero-migration separation, the `key-root/check` refusal, checks, not changeable, exposed-root remedy, key inventory | none | `KRT1`..`KRT9`, `KRG1`..`KRG6`, `KRAC1`..`KRAC4`, `PLKR1`, `PLKR2`, `CKKR1` |
| iso-27001 | A.8.2 | overview: the admin key is the derivation root only while `auth.keyRoot` is unset; new paragraph "Rotating the admin key" | none | `KRAC1`, `KRG2`, `KRT7` |
| iso-27001 | A.8.5 | tokens at rest: keys from the key root; rotating the admin key with `auth.keyRoot` set needs no `rekey` | none | `KRAC1`, `KRT2` |
| iso-27001 | A.8.11 | store-key hashes: the holder to consider is the key root's | none (row has no `config_keys:`) | `KRT6` |
| iso-27001 | A.5.17 | new paragraph: `auth.keyRoot` in the key inventory | none | `KRT4`, `CKKR1`, `KRAC1`, `KRG2`, `PLKR1` |
| hipaa-security | 164.312(a)(2)(ii) | "cannot be retired" reworded; new paragraph "Rotating the key after an emergency use" | none | `KRAC1`, `KRT2`, `KRG2` |
| hipaa-security | 164.312(a)(2)(iv) | new paragraph "The key root"; token keys from the key root | none | `KRT1`, `KRT2`, `KRAC1`, `KRG2` |
| hipaa-security | 164.308(a)(3)(ii)(C) | termination: set `auth.keyRoot` before rotating the admin key; a former holder still knows the root | none | `KRAC1` |
| hipaa-security | 164.316(b)(2)(i) | ledger key derived from the root survives admin-key rotations; a changed root refuses the start | none | `KRAC1`, `KRAC4`, `KRG2` |
| gdpr | Art.17 | erasure ledger residual: the derived key follows `auth.keyRoot` | none | `KRAC1`, `KRAC4`, `KRG2` |
| gdpr | Art.32 | store-key hashes and SMS counters keyed from the root; transfer identity key; tokens at rest | none | `KRT6`, `KRAC1`, `KRAC4`, `KRG2` |

Also updated: `docs/pryv-primitives.md` (`access` stored form;
`MFA` TOTP key; `encryption-at-rest-secrets` new bullet "The key root";
`multi-core-mTLS` "Bundle version 6"; `platform-administrators` "Not
covered"), `context/core-affinity-architecture.md` (cluster-wide secret
rotation), `context/data-retention-operator-owned.md` (transfer identity
key), `context/delegation-model.md` (sealed delegation credentials),
`context/operator-backup-coverage.md` (TOTP key apart from the backups).

Walked without change:
- **`soc2.CC6.1`, `soc2.CC6.7`, `iso-27001.A.8.20`, `hipaa-security.164.312(d)`,
  `164.312(e)(1)`**: transport and inter-core authentication;
  `cluster.peerKey` already must differ from the admin key, and now from
  `auth.keyRoot` too (stated on A.8.24 and A.5.17); no call between cores
  carries the root.
- **`iso-27001.A.8.13`, `hipaa-security.164.308(a)(7)(ii)(A)`, the
  `backup-restore` primitive**: backups restore as before (a root equal to
  the former admin key gives the same keys `[KRAC4]`); the custody note
  (back the root up with the platform secrets) is on A.8.24 and A.5.17.
- **`iso-27001.A.8.9`** (configuration): `bin/check-config.js` checks the
  key; the paragraph there lists rc.103 checks only; the new check is on
  A.8.24.
- **`iso-27001.A.8.15`**: no new audit action; the boot warning and the
  refusal are log lines, the setup check is read with `setup:read`.

Section B:
- **B.11** (new SECRET config key `auth.keyRoot`, platform-wide, YAML
  only, never stored in the platform configuration store; classified
  SECRET, platform-wide in the effective configuration;
  the `[platform-config-snapshot]` line carries `auth.keyRoot.fingerprint`
  when set, the hash of a platform without it unchanged; not in the
  `secretFingerprints` of `GET /system/admin/cores`). Platform DB: one new
  row `key-root/check` (`{ v: 1, checks: [<16 hex>], writtenAt, coreId }`,
  no account data, insert-if-absent, never written by a CLI, ignored by
  earlier releases). Bootstrap bundles version 6 (`platformSecrets.auth.keyRoot`;
  a joiner on an earlier release refuses them). Setup checks: new
  `key-root`. Boot refusal on a mismatched or invalid root. MFA SMS
  per-destination counters keyed anew once (up to twice the daily budget
  for one day during a rolling upgrade). Backups: unchanged (no
  configuration secret is in `bin/backup.js` output). No response header.
- **B.1**: no new API method, no new error id (the refusal is a boot
  failure). **B.4**: no new primitive (`encryption-at-rest-secrets`
  extended). **B.2, B.3, B.5 to B.10**: none.

At release:
1. **Merge** (done 2026-12-14, see below). When the branch merges to open-pryv.io master, record the
   merge SHA here, add the codes of the last column to the rows' `tests:`
   (check each is in a test file of the merged tree:
   `components/business/test/unit/keys-keyRoot.test.js`,
   `components/api-server/test/key-root-seq.test.js`,
   `components/platform/test/unit/Platform-key-root.test.js`,
   `components/api-server/test/check-config-cli.test.js`), and run
   `npm run validate`. If the merge changes the contract (what derives
   from the root, the refusal, bundle version, the exposed-root steps),
   re-walk the paragraphs.
2. **Release.** This block assumes 2.0.0-rc.108. If the work ships in
   another release, replace "2.0.0-rc.108" in the rows, the primitives,
   the context notes and this heading. Remove "not yet released at this
   walk" / "not yet released at this note's update" (the words may be
   split by line breaks) from `iso-27001.A.8.24`, `A.8.2` (twice),
   `A.8.5`, `A.8.11`, `A.5.17`, `hipaa-security.164.312(a)(2)(ii)`,
   `164.312(a)(2)(iv)` (twice), `164.308(a)(3)(ii)(C)`,
   `164.316(b)(2)(i)`, `gdpr.Art.17`, `gdpr.Art.32` (three times), the
   five primitive places and the four context notes; rename this heading
   with the tag and its date.
3. **Developer site.** When dev-site2 publishes "The key root and
   rotating the admin key" (administrators page) and the related edits
   (MFA, backup, account auto-deletion, observability, platform
   configuration, single node to cluster, quickstart), name the page in
   "Where the work lives" if its anchor changed.
4. **Withdrawn before release.** Remove the sentences, the
   `auth.keyRoot` config keys, the primitive and context additions and
   this block.

Merge applied 2026-12-14 (step 1 done): the branch reached open-pryv.io
master `886acf4d`, rebased as `37497492` (key root), `afd78cbb`
(bootstrap bundle version 6), `a50b1c9c` (docs), `5af70eb9`
(`bin/init.js`, `bin/check-config.js`) and `13dfbadd` (review fixes).
The rebased commits carry the same patches as the walked ones (only the
docs commit's surrounding context moved), so no paragraph changed. Every
code of the last column is in a test file of master `886acf4d` and
joined the rows' `tests:`: `iso-27001.A.8.24` (all 22), `A.8.2`,
`A.8.5`, `A.8.11`, `A.5.17`, `hipaa-security.164.312(a)(2)(ii)`,
`164.312(a)(2)(iv)`, `164.308(a)(3)(ii)(C)`, `164.316(b)(2)(i)`,
`gdpr.Art.17`, `gdpr.Art.32`; `npm run validate` clean. Merged, not
released: steps 2 and 3 are left.

**Applied 2026-12-16** (open-pryv.io 2.0.0-rc.108, tag on `2c3078a7`):
step 2 done: the tag contains `886acf4d`, released as 2.0.0-rc.108, so
no version replaced; "not yet released at this walk" / "not yet released
at this note's update" removed from the 15 row places of step 2
(`iso-27001.A.8.24`, `A.8.2` twice, `A.8.5`, `A.8.11`, `A.5.17`,
`hipaa-security.164.312(a)(2)(ii)`, `164.312(a)(2)(iv)` twice,
`164.308(a)(3)(ii)(C)`, `164.316(b)(2)(i)`, `gdpr.Art.17`, `gdpr.Art.32`
three times), the five primitive places and the four context notes (24
places); heading renamed. Step 3 done: the administrators page was
published with 2.0.0-rc.108 under the same heading, "The key root and
rotating the admin key" (anchor unchanged), named in "Where the work
lives".

### Key root: `bin/keys.js`, the root check of the tools, the row in the setup check (open-pryv.io 2.0.0-rc.110, tag on `ad6e2664`, released 2026-12-21; rows walked 2026-12-18)

**Where the work lives.** open-pryv.io master, merge `a671d5f0` (branch
`feat/key-root-phase2`), to ship in the release after 2.0.0-rc.109
(version name unconfirmed). Code:
`components/business/src/keys/keyStatus.ts` (`describeKeys`,
`pinSettings`, `DEFAULT_PIN_IDS`, `pinFragment`, `pinFileCheckLine`,
`pinFileReport`), `bin/keys.js` (`status [--json] [--pin-file]`, `pin
[--include-identity] [--unverified-root]`),
`components/business/src/keys/keyRootGuard.ts` (`keyRootBeforeTool`,
`recordedKeyRootChecks`), the sixteen command-line tools that call it
after opening the storages, plus `bin/keys.js pin` (every other tool
that opens them is exempt with a stated reason, enforced by a test),
`components/business/src/admin/setupChecks.ts` (`keyRootRow`),
`components/api-server/src/methods/systemAdmin.ts`
(`system.setup.getChecks`). Public evidence: CHANGELOG-v2 `##
Unreleased` "Key root: `bin/keys.js`, the command-line tools check the
root", CHANGELOG-v2-back, `INSTALL.md` "The key root",
`SINGLE-TO-MULTIPLE.md` (bundle join step 4, manual join A.4, "Taking
the stored data off an exposed root"). Developer site: dev-site2 `main`
(unpublished at this walk): `customer-resources/administrators.md` "The
key root and rotating the admin key" (the tools' check, the setup check
row states, `bin/keys.js`, pin no remedy for an exposed root),
`customer-resources/single-node-to-cluster.md` step 4 (the bundle does
not carry the pinned keys), the change log bullet.

What changed: an operator tool reports, per purpose, where each derived
key comes from (no key printed) and pins the TOTP and erasure-ledger keys
(the transfer-identity key only with `--include-identity`, which warns
that claim and decline links mailed before stop working until the next
reminder) as dedicated settings equal to the keys the root derives, only
from a root the platform row records; the pin file names that root by its
check value and can be checked against any core (`status --pin-file`; a
damaged pin file is refused by its position only, never quoted). No
stored data changes; a later root change no longer moves the pinned keys;
the pins live in each core's configuration file, a core joined later
included, and are backed up with the other secrets. The tools that use
keys derived from the root refuse to run on a root that is not the
platform's, or with no root while the platform recorded one (read-only
commands included; read-only check, the row is never written by a tool).
The `key-root` setup check reports the platform row.

**No Section A slug, no `planned:` chip, no proposal**, no tier shift;
`reviewed_at` left unchanged. Test codes cited in the prose only at this
walk; they join the rows' `tests:` at the release.

| Scope | Ref | What changed | Codes cited |
|---|---|---|---|
| iso-27001 | A.8.24 | new bullet "Tools and pins" in "The key root apart from the admin key": `bin/keys.js status` and `pin` (verified root, check value in the file, identity on request, joined cores), tools refuse a mismatched or missing root, setup check reports the row, a pin is no remedy for an exposed root | `KYS1`, `KYP1`..`KYP4`, `KYT1`, `KYT2`, `KYC1`, `KYA1`..`KYA4` |
| iso-27001 | A.5.17 | key inventory: `bin/keys.js status` lists each derived key's source; pinned keys are secrets of the configuration files, on every core, backed up with them | `KYS1`, `KYA1`, `KYA2` |
| iso-27001 | A.8.9 | new paragraph: the `key-root` setup check reads the platform row (blocking on a mismatch) | `KYC1`, `KYA4` |
| hipaa-security | 164.312(a)(2)(iv) | "The key root": tools check the root, pin of the TOTP key (identity on request) | `KYP1`, `KYA2`, `KYA3` |
| gdpr | Art.17 | erasure ledger: a pinned ledger key keeps every row matchable across a change of root; an erasure tool refuses a wrong root | `KYP1`, `KYA2`, `KYA3` |

Section B: new command-line tool `bin/keys.js` (no API method, no config
key, no audit action, no platform row written); stricter behaviour of
sixteen existing tools (refusal, exit code 1); the setup check `key-root`
gains row states. No B entry added.

At release:
1. **Release.** Replace "the release after 2.0.0-rc.109" with the tagged
   version (the words may be split by line breaks) and remove "not yet
   released at this walk" from `iso-27001.A.8.24`, `A.5.17`, `A.8.9`,
   `hipaa-security.164.312(a)(2)(iv)` and `gdpr.Art.17`; add the codes of
   the table to the rows' `tests:`; check the tag contains `a671d5f0` and
   every code is in the tag's test files, run `npm run validate` against
   the tag's tree and rename this heading with the tag and its date.
2. **Developer site.** When dev-site2 publishes the pages named above,
   check `customer-resources/administrators.md` is in the `docs:` of
   `iso-27001.A.8.24` and A.5.17.
3. **Withdrawn before release.** Remove the sentences and this block.

**Applied 2026-12-21** (open-pryv.io 2.0.0-rc.110, tag on `ad6e2664`):
step 1 done: the tag contains `a671d5f0`; "the release after
2.0.0-rc.109" replaced by 2.0.0-rc.110 and "not yet released at this
walk" removed from `iso-27001.A.8.24`, `A.5.17`, `A.8.9`,
`hipaa-security.164.312(a)(2)(iv)` and `gdpr.Art.17`; the codes of the
table joined the rows' `tests:`, each found in the tag's test files
(`components/business/test/unit/keys-keyStatus.test.js`,
`components/api-server/test/keys-cli-seq.test.js`); heading renamed. The
pin sentence was brought in line with the tag at the same time: in
2.0.0-rc.110 `bin/keys.js pin` pins the TOTP, transfer-identity and
erasure-ledger keys by default (`DEFAULT_PIN_IDS`, the tool's help), so
the "identity on request, links mailed before stop working" wording of
this walk is gone (see the next block). Step 2 done 2026-12-21
(dev-site2 published, pages checked on `origin/main`):
`customer-resources/administrators.md` added to the `docs:` of
`iso-27001.A.8.24` (which had none) and A.5.17.

### Key root: the previous root, pins in the bootstrap bundle, per-core progress rows, the mandatory release named (open-pryv.io 2.0.0-rc.110, tag on `ad6e2664`, released 2026-12-21; rows walked 2026-12-21)

**Where the work lives.** open-pryv.io master `cb0be19a` (branch
`feat/key-root-phase3-a`, merged with master `784cb817`), shipped in
2.0.0-rc.110 (tag on `ad6e2664`, released 2026-12-21). The account
transfer stays out of that release (release branch commit `523f9cb1`):
the transfer-link part of this work (claim and decline links verified
under every candidate key, `transferLinkKeys`, tests `[KRC8]`, `[KRCL]`)
is not in the tag and is not stated on any row; it is walked with the
account transfer when that ships. Code:
`components/business/src/keys/keyRoot.ts` (`readKeyRootPrevious`,
`KEY_ROOT_MANDATORY_FROM`, `describeKeyRoot`),
`components/business/src/keys/keyRootGuard.ts` (progress rows
`key-root/core/<coreId>`, `KEY_ROOT_CHANGE_NOT_DECLARED`,
`KEY_ROOT_PREVIOUS_BEFORE_RECORDING`),
`components/business/src/keys/keyStatus.ts` (`DEFAULT_PIN_IDS`: all
three pinnable purposes),
`components/business/src/bootstrap/{Bundle,resolveContext,cliOps,applyBundle}.ts`
(bundle version 7). Public evidence: CHANGELOG-v2 `## 2.0.0-rc.110`
"Upcoming BREAKING: `auth.keyRoot` mandatory from 2.0.0-rc.112" and "Key
root: the previous root, pins in the bootstrap bundle, per-core progress
rows", CHANGELOG-v2-back, `INSTALL.md` "The key root",
`SINGLE-TO-MULTIPLE.md` step 4. Developer site: dev-site2 `main`
`833d2f9` (unpublished at this walk): `customer-resources/administrators.md`
"The key root and rotating the admin key",
`customer-resources/single-node-to-cluster.md` step 4, the change log.

What changes for the implementer: `auth.keyRoot` becomes mandatory in
2.0.0-rc.112 (at the latest 2.0.0), warned now at boot, by
`bin/check-config.js` and by the `key-root` setup check; a new secret
`auth.keyRootPrevious` prepares a declared change of the root (this
release cannot declare one, and refuses a configuration that tries);
each core start records a progress row in the platform store; `bin/keys.js
pin` pins the TOTP, transfer-identity and erasure-ledger keys by default;
the bootstrap bundle (version 7) carries `auth.keyRootPrevious` and the
pinned TOTP and transfer-identity keys to a joining core.

**Documentation mismatch in the tag** (not a row error, recorded for the
maintainers): CHANGELOG-v2 `## 2.0.0-rc.110` says `bin/keys.js pin` pins
"TOTP secrets and the erasure ledger by default" and that the version 7
bundle carries "the pinned TOTP key"; the tag's code pins all three by
default (`DEFAULT_PIN_IDS`, the tool's help) and the bundle also carries
the transfer-identity key (`[KRCJ]`, `[KRCN]`, `[KRCB]`). The rows state
the code. The tool's help and the `keys status` note also speak of claim
and decline links, which the tag does not have.

**No Section A slug, no `planned:` chip, no proposal**, no tier shift;
`reviewed_at` left unchanged. The walk was made after the release: the
codes joined the rows' `tests:` at once, each found in the tag's test
files (`components/business/test/unit/keys-keyRootChange.test.js`,
`bootstrap-Bundle.test.js`, `bootstrap-resolveContext.test.js`,
`bootstrap-cliOps.test.js`, `bootstrap-applyBundle.test.js`,
`components/api-server/test/check-config-cli.test.js`). The codes with a
lowercase suffix (`KRC3a`, `KRC3b`, `KRC3c`, `KRC9a`, `KRC9b`) are not cited:
the validator reads upper-case codes only.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.24 | new bullet "The previous root, pins in the bootstrap bundle, the mandatory release named" in "The key root apart from the admin key"; the pin sentence of "Tools and pins" (all three by default) | `KRC1`, `KRC3`, `KRC9`, `KRCB`, `KRCC`, `KRCJ`, `KRCN`, `KRM1`, `KRM2` | `auth.keyRootPrevious` |
| iso-27001 | A.5.17 | key inventory: pins by default, a joined core receives them in its bundle (a bundle is as sensitive as the keys it carries), `auth.keyRootPrevious` | `KRC1`, `KRCJ` | `auth.keyRootPrevious` |
| hipaa-security | 164.312(a)(2)(iv) | "The key root": pins of the TOTP and transfer-identity keys by default, carried by the version 7 bundle, `auth.keyRoot` mandatory since 2.0.0-rc.112 | `KRC9`, `KRCJ`, `KRM1` | `auth.keyRootPrevious` |
| gdpr | Art.17 | erasure ledger: the pinned ledger key reaches a joined core in its bundle (the field it already had) | `KRC9` | none |

Section B:
- **B.11**: new config key `auth.keyRootPrevious` (secret, YAML only,
  platform-wide, `NEVER_IN_STORE`, must differ from `cluster.peerKey`);
  new platform store rows `key-root/core/<coreId>` written by core starts
  (no API method, no audit action, read by nothing in this release);
  bootstrap bundle version 7 (a core of an earlier release refuses it).
- **B.1 to B.10**: none (no API method, no event type, no audit action).

At release (DONE 2026-12-21, the walk being made after it):
1. **Release.** Done: 2.0.0-rc.110 named in every sentence; the tag
   contains `cb0be19a`; every code above is in the tag's test files.
2. **Developer site.** Done 2026-12-21 (dev-site2 published, pages
   checked on `origin/main`): `customer-resources/administrators.md` is in
   the `docs:` of `iso-27001.A.8.24` and A.5.17, and
   `customer-resources/single-node-to-cluster.md` was added to A.5.17.
3. **Account transfer.** When the account transfer ships, walk its
   transfer-link part (`[KRC8]`, `[KRCL]`) with it.
4. **The mandatory release.** Done 2026-12-23: 2.0.0-rc.112 (tag on
   `5ab0a1de`) makes `auth.keyRoot` mandatory; "becomes mandatory in
   2.0.0-rc.112" now reads "mandatory since 2.0.0-rc.112" on
   `iso-27001.A.8.24`, `A.5.17` and `hipaa-security.164.312(a)(2)(iv)`
   (Section A entry "`auth.keyRoot` mandatory, the TOTP secrets moved to a
   key of their own, ...", 2.0.0-rc.112).

### Platform configuration: the boot cache, keys read before the store answers, values the boot requires (open-pryv.io 2.0.0-rc.108, tag on `2c3078a7`, released 2026-12-16; rows walked 2026-12-15)

**Where the work lives.** open-pryv.io master, merge `8455afaa` (branch
merged with master `7a285859` as `2efb5dfc`; review fixes `df6a0aa3`,
`86090f42`, `9ad52870`, `fb737b0a` in it), shipped in 2.0.0-rc.108 (tag on
`2c3078a7`, released 2026-12-16). Code:
`components/business/src/platformConfig/bootCache.ts` (read, judge,
write, `mac`, sweep, rewrite, `removeCachedKey`, `describeCacheFile`),
`platformConfig/cachePath.ts` (`cacheFilePath`,
`cacheFileSettingProblem`), `platformConfig/deferred.ts` (deferred and
re-checked boot-required values), `platformConfig/master.ts`,
`platformConfig/schema.ts` (`KeyDef.early`, `earlyLocalCheck`,
`integrity.isActive.*`, `limits.*`, per-core `logs.*.level`,
`BOOT_REQUIRED_KEYS`), `components/boiler/src` (`lateSync` step),
`components/api-server/src/methods/helpers/platformConfigShared.ts`
(`forceParam`, `bootRequiredRefusal`), `methods/systemPlatformConfig.ts`
and `methods/systemCoreConfig.ts` (DELETE `force`), `config-validation.js`
(`validateWithStore`, `bootCachePersistenceWarnings`),
`bin/platform-config.js` (`cache show | clear`, `unset` / `core unset` /
`revert` `--force`), `bin/check-config.js` (boot-required note). Public
evidence: CHANGELOG-v2 `## 2.0.0-rc.108` "Platform configuration: the boot
cache, the keys read before the store answers", CHANGELOG-v2-back
"Platform configuration: the boot cache", `INSTALL.md` "Boot cache" and
"Values the boot requires" (platform configuration section) and "Data
directories", `AGENTS.md`. Developer site (published with 2.0.0-rc.108):
"Platform configuration", "The boot cache", "Integrity switches and
account limits", "Removing the row of a value the boot requires"; the
administration reference, "List a core's configuration rows" (`bootCache`,
`early`).

What changed: each core's master keeps a signed file of the platform store
values the core applied (new key `platform.configStore.cacheFile`), read by
every process at its start before the store answers: a core restarted
while the store is down runs on its last applied configuration, keys read
that early (`integrity.isActive.*`, `true` only; per-core
`logs.console.level` / `logs.file.level`) can be rows, the account limits
become platform rows, values the boot requires may come from the store,
and removing the row of such a value answers `409
core-config-boot-required` unless forced.

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Every sentence added names its release with "not yet released
at this walk" / "not yet released at this note's update". The codes are on
open-pryv.io master, so they joined the rows' `tests:` at this walk.

**Test codes not cited.** In
`components/business/test/unit/platformConfig-bootCache.test.js` the codes
`PCB1` to `PCB9` are also used by
`components/business/test/unit/platformConfig-urls.test.js` (the
rc.100 portal and sign-in pages tests, already cited on
`iso-27001.A.8.9` and in the `platform-administrators` primitive), and
`PCDR1`, `PCDR2` by `components/delegation/test/recordSeal.test.js`
(already cited on `iso-27001.A.8.24`). The validator resolves a code to
any file, so these were left out of every row and the file is named in
prose (`iso-27001.A.8.9`). Once open-pryv.io renames them, add the new
codes: mode 600, never a sensitive key, signed (today `PCB1`); nothing
written without a row, under `ignore` or with the cache off (`PCB2`); read
into `store-cache` (`PCB3`); a file failing a check ignored (`PCB4`);
judged again as a row (`PCB5`); `ignore` (`PCB6`); written before any fork
(`PCB7`); store down at boot (`PCB8`); early key changed while down
(`PCB9`); required values deferred (`PCDR1`, `PCDR2`).

**Applied 2026-12-16.** open-pryv.io master `bfc436a6` renamed them
(`PCB1`..`PCB9` -> `PCBC1`..`PCBC9`, `PCDR1`, `PCDR2` -> `PCDF1`, `PCDF2`;
`PCB10` and later kept), and the codes are now cited on `iso-27001.A.8.9`,
in place of the sentence that named the file. See the block "Proxied sites
and adapter routes as platform rows; boot cache follow-ups" below, which
also resolves open points 2 and 3 of this block.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.9 | new paragraph "The boot cache, keys read before the store answers, values the boot requires" (file, writer, readers, judged again, drop rule, store down, early keys, account limits, boot-required values and the 409 guard, reporting, CLI, container warning, rollback, what stays yours); data policy paragraph: `integrity.isActive.*` may be rows from rc.108 | `PCB10`..`PCB19`, `PCBW1`..`PCBW6`, `PCK19`, `PCK20`, `PCK22`, `SYPC29`, `SYPC30`, `CVBC1` | `platform.configStore.cacheFile`, `integrity.isActive.events`, `.attachments`, `.accesses`, `logs.console.level`, `logs.file.level`, the eight `limits.*` keys |
| iso-27001 | A.8.24 | new paragraph "The `mac` of the boot cache": HMAC-SHA-256, key by HKDF from `auth.adminAccessKey` and the core id (not from `auth.keyRoot`), not a boundary, no secret in the file | `PCB12`, `PCBW6` | `platform.configStore.cacheFile` |
| iso-27001 | A.8.15 | new paragraph: forced removals (API record without a force field; `admin.cli.coreConfig.unset` without a marker; a platform `unset` not in the trail; `cache clear` logged by the tool only); per-core log levels (a row at `error` leaves warnings out; audit not set by them) | `SYPC29`, `SYPC30`, `PCK19` | `logs.console.level`, `logs.file.level` |
| iso-27001 | A.8.13 | the boot cache is no backup of the rows; removed after a restore to no row nor revision | `PCB14` | none |
| iso-27001 | A.8.6 | new paragraph "Account limits in the platform store" (second factor, minimums, quotas where countable, during an outage) | `PCK20`, `PCB15` | none (already there) |
| iso-27001 | A.8.14 | new paragraph: a core restarted while the store does not answer runs on its last applied configuration; not a replica of the store | `PCB15`, `PCB16`, `PCB17` | `platform.configStore.cacheFile` |
| iso-27001 | A.8.5 | lib-js `pryv` 3.25.0 named for the poll proof (rc.107 follow-up) | none | none |
| hipaa-security | 164.312(c)(2) | new paragraph "Integrity switches as platform rows" (`true` only, owner, second factor, through the boot cache, not applied without one) | `PCK19`, `PCK22` | `integrity.isActive.events`, `.attachments`, `.accesses` |
| hipaa-security | 164.312(b) | the 409 guard; a forced removal recorded as any removal, without saying so | `SYPC29`, `SYPC30` | none |
| hipaa-security | 164.308(a)(7)(ii)(C) | new `detail`: configuration of a core restarted during an outage of the store; what to put in the emergency-mode procedure | `PCB16`, `PCB17` | `platform.configStore.cacheFile` |
| gdpr | Art.32 | §1(b): a core restarted while the store is down keeps its store settings; lib-js `pryv` 3.25.0 named for the poll proof (rc.107 follow-up) | `PCB16`, `PCB17` | `platform.configStore.cacheFile` |

Also updated: `docs/pryv-primitives.md` (`platform-administrators`: new
bullet "Boot cache and values the boot requires"),
`context/rate-limiting-and-dos-protection.md` (new bullet "In the
platform store" under the field sizes and quotas).

Walked without change:
- **`soc2.CC8.1`, `iso-27001.A.8.32`** (change management): the 409 guard
  and its `force` are a guard of a configuration change, stated on
  `iso-27001.A.8.9` and A.8.15, which these rows point to for the
  platform configuration.
- **`iso-27001.A.5.30`, `soc2.A1.2`, `hipaa-security.164.308(a)(7)(ii)(B)`**:
  they derive from `iso-27001.A.8.14`, which states the store-down boot;
  backups are unchanged (A.8.13).
- **`hipaa-security.164.312(c)(1)`**: the integrity switches as rows are on
  164.312(c)(2), where the integrity checks are described.
- **`iso-27001.A.8.2`, `soc2.CC6.3`** (privileged rights): no new
  permission; `integrity.isActive.*` reuse owner only with a second factor,
  the log levels `coreConfig:write` with a second factor, the account
  limits `config:write` with a second factor; `force` needs the permission
  of the removal itself.
- **`iso-27001.A.5.17`, `hipaa-security.164.312(a)(2)(iv)`**: no new secret,
  no new key in the inventory (the `mac` key derives from the admin key,
  stated on A.8.24).
- **`iso-27001.A.8.21`, `iso-27001.A.8.20`**: no network change.

Section B:
- **B.1** (API methods, `/system` administration): no new method or route.
  `DELETE /system/admin/platform-config/:key` and `DELETE
  /system/admin/core-config/:coreId/:key` take `?force=` (`true` or
  `false`, 400 otherwise); new error id `core-config-boot-required` (409,
  `data.key`) on the removal of the row of a key of `BOOT_REQUIRED_KEYS`
  that has a row, not forced. `system.coreConfig.list` answers `bootCache:
  { enabled, present, rev, writtenAt, problem, usedAtBoot, bootRev,
  dropped }` (no value, no path); the entries of the platform and per-core
  lists gain `early`. No new audit method id: the audit records of
  `system.platformConfig.delete` / `system.coreConfig.delete` keep their
  fields (`key`, `before`, `after`, `changed`, the core), with no `force`
  field. CLI: `bin/platform-config.js cache show | clear` (no storage
  started); `unset`, `core unset` and a `revert` that removes such a row
  take `--force`; `unset` / `core unset` also remove the key from this
  core's cache. No new CLI act in the platform trail.
- **B.11** (config keys, platform DB, files at rest): new key
  `platform.configStore.cacheFile` (per core, files only: an absolute path
  or `false`; default `platform-config-cache.json` beside
  `storages.engines.sqlite.path`'s folder; anything else stops the boot).
  New file at rest: the boot cache (JSON `{ v: 1, coreId, release, rev,
  writtenAt, platform, core, mac }`, mode 600, owner and symbolic-link
  checks, at most 4 MB, HMAC-SHA-256 keyed by HKDF of
  `auth.adminAccessKey` and the core id; never a `sensitive` key nor a
  files-only secret; removed under `platform.configStore.ignore` and after
  a store restored to no row nor revision). New store keys: platform
  `integrity.isActive.events`, `.attachments`, `.accesses` (`true` only,
  owner only, second factor, `early`), `limits.account.maxEvents`,
  `.maxAttachmentBytes`, `.maxAccesses`, `limits.fields.maxClientDataBytes`,
  `.maxDescriptionBytes`, `limits.accesses.maxPermissions`,
  `limits.events.maxAttachments`, `.maxContentBytes` (second factor, field
  limits with minimums, quotas only where countable); per core
  `logs.console.level`, `logs.file.level` (second factor, `early`).
  `storages.contentIndexes` stays out of the store. The `gitops` lockdown
  profile lists the new platform keys (a lockdown block naming them stops
  a core earlier than this release). Platform DB: no new row kind; the
  restart flags of a core may be raised once more after an early key
  changed while it was down. Backups: unchanged; the cache file is
  derived. No response header.
- **B.4**: no new primitive (`platform-administrators` extended). **B.2,
  B.3, B.5 to B.10**: none.

Open points of this walk (not row errors, recorded for the maintainers):
1. **Duplicate test codes** in open-pryv.io (`PCB1` to `PCB9`, `PCDR1`,
   `PCDR2`, see above): the validator cannot tell which test a row cites.
2. **A forced removal leaves no "forced" trace on its own record.** The
   API record carries the key and the values; whether the record's
   generic `query` field shows `force` was not confirmed (no test asserts
   it). From the shell, `core unset --force` is recorded without a marker
   and a forced platform `unset` is not in the platform trail at all
   (as every platform `unset` from the shell), unlike `bin/dns-records.js`,
   which records `force`. The rows say so as it is.
3. **Per-core log levels**: a row at `error` (holder of `coreConfig:write`
   with a second factor, not owner only) leaves that core's warnings out
   of its logs from its next start, including the boot cache's own
   warnings. The audit is not affected. Stated on `iso-27001.A.8.15`.

At release:
1. **Release.** This block assumes 2.0.0-rc.108. If the work ships in
   another release, replace "2.0.0-rc.108" in the rows, the primitive,
   the context note and this heading. Remove "not yet released at this
   walk" / "not yet released at this note's update" (the words may be
   split by line breaks) from `iso-27001.A.8.9` (twice: the new paragraph
   and the data policy paragraph), `A.8.24`, `A.8.15`, `A.8.13`, `A.8.6`,
   `A.8.14`, `hipaa-security.164.312(c)(2)`, `164.312(b)`,
   `164.308(a)(7)(ii)(C)`, `gdpr.Art.32`, the `platform-administrators`
   primitive bullet and `context/rate-limiting-and-dos-protection.md`;
   keep the version, check the tag contains `8455afaa`, check every code
   of the table is in the tag's test files, run `npm run validate` against
   the tag's tree and rename this heading with the tag and its date.
2. **Developer site.** When dev-site2 publishes the boot cache page, the
   platform configuration guide (early keys, account limits as rows,
   boot-required values) and the `bootCache` / `early` fields of the
   system reference, name the pages in "Where the work lives" and in
   `iso-27001.A.8.9`.
3. **Renamed test codes.** Done 2026-12-16 (master `bfc436a6`, see the
   "Applied" note above); at the release, check the renamed codes are in
   the tag's test files too.
4. **Key root.** If the `mac` key moves to `auth.keyRoot` (an open choice
   at this walk), rewrite the A.8.24 paragraph ("even when `auth.keyRoot`
   is set") and the B.11 line.
5. **Withdrawn before release.** Remove the sentences, the codes and the
   config keys added above, the primitive bullet, the context note bullet
   and this block; restore the data policy sentence of `iso-27001.A.8.9`.

**Applied 2026-12-16** (open-pryv.io 2.0.0-rc.108, tag on `2c3078a7`):
step 1 done: the tag contains `8455afaa`; "not yet released at this
walk" / "at this note's update" removed from the 13 places of step 1;
every code of the table and the renamed codes of step 3 are in the tag's
test files (validated against the tag's tree); heading renamed. Step 2
done: the developer site pages named in "Where the work lives" and in
`iso-27001.A.8.9`. Step 3 done (renamed codes in the tag). Step 4: not
needed, the `mac` key of the tag is still keyed from `auth.adminAccessKey`
and the core id (`bootCache.ts`), as A.8.24 says.

**Correction 2026-12-28** (open-pryv.io 2.0.0-rc.113, tag on `97c7b903`):
"store down at boot" held for worker processes only from 2.0.0-rc.108 to
2.0.0-rc.112; a master restarted while the store did not answer waited and
stopped. The rows of the table above that state the restart
(`iso-27001.A.8.14`, `A.8.9`, `hipaa-security.164.308(a)(7)(ii)(C)`,
`gdpr.Art.32`, the primitive bullet) now say so and describe the full start
of 2.0.0-rc.113; and the file is emptied, no longer removed, after a restore
to no row nor revision (A.8.9, A.8.13). See the 2.0.0-rc.113 entry at the end
of Section A.

### DNSless multi-core: the Raft join of a new core, service URLs, registration placement (open-pryv.io 2.0.0-rc.108, tag on `2c3078a7`, released 2026-12-16; rows walked 2026-12-15)

**Where the work lives.** open-pryv.io master `b704f3aa` (fast-forward,
commits `2b293656` Raft join of a DNSless member, `57ad03a8` service URLs,
`72d26498` never this core's URL for another core, `7c713aa2` setup code
file in Docker, `3fa9bff7` docs, `f82c5c9a` join retried after a failed
first join, `fb732a96` external-id lookup and hostings, `5734c947` docs
and tests, `6973a1b5` boot refusal without service URLs and the cores
listing, `04e9ca04` the cleared Raft files, `b704f3aa` the service URL
check), shipped in 2.0.0-rc.108 (tag on `2c3078a7`, released
2026-12-16). Code:
`storages/engines/rqlite/src/rqliteProcess.ts` (start mode
`join-configured`, `joinAddressesProblem`, `clearIncompleteJoin`, the
`join-pending` marker), `components/business/src/bootstrap/{Bundle,resolveContext,cliOps,applyBundle}.ts`
(optional bundle field `rqlite.joinAddresses`, still version 6;
`raftJoinPathProblem` before the ack), `config/plugins/public-url.js`,
`config/plugins/config-validation.js` (`checkDerivedServiceUrls`),
`components/platform/src/Platform.ts` (`coreIdToUrl`, `resolveCoreUrl`),
`components/business/src/auth/registration.ts`,
`components/api-server/src/methods/auth/register.ts`,
`components/business/src/external-ids/service.ts`,
`components/api-server/src/methods/system.ts` (`system.listCores`),
`components/business/src/admin/setupBoot.ts`. Public evidence: CHANGELOG-v2
`## 2.0.0-rc.108` "DNSless multi-core: a joining core joins the Raft
cluster; service URLs; registration placement", CHANGELOG-v2-back,
`SINGLE-TO-MULTIPLE.md` "DNSless multi-core" ("How a DNSless core joins
the Raft cluster", "Known limits"), `INSTALL.md` (cluster bullet, "First
boot"), `config/default-config.yml`; developer site (published with
2.0.0-rc.108): `customer-resources/single-node-to-cluster.md` "How a
DNSless core joins the Raft cluster" and the edits to `pryv.io-setup.md`,
`infrastructure-procurement.md`, `platform-validation.md`,
`administrators.md`, `quickstart-docker.md` and the system / admin API
reference (Create user, Get hostings, Get core, Get core holding an
external id, List cores).

What changed: (1) a core without `dns.domain` (its own `core.url`) now
joins the platform's Raft cluster through the issuing core's Raft address
carried in its join bundle, written as the new per-core key
`storages.engines.rqlite.joinAddresses`; a failed first join is retried at
the next start (a `join-pending` marker, for DNS joins too); bundles that
give no way to join are refused before the ack, the token unused; the
issuing core needs `core.ip`. Up to 2.0.0-rc.107 such a core's rqlited
exited at its first start, after the ack. (2) Such a core derives its
service URLs path-style from `core.url`; a boot with no service URL to
derive is refused. (3) A core never answers its own URL for another core:
a registration for the hosting of a core whose address is not known yet
answers `503 cross-core-registration-failed` and is not created (before,
for up to 30 s after a join, it was created on the receiving core, under
its hosting), `/reg/cores` and the external-id core lookup answer `503
api-unavailable`, `/reg/hostings` lists such a hosting as unavailable,
`/system/admin/cores` reads the new core's row. (4) Docker: the unwritten
setup-code file is an info line. Platforms with `dns.domain` are affected
by the join retry only.

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Every sentence added names its release with "not yet released
at this walk" / "not yet released at this note's update". The work was
merged before the walk, so every test code below was checked in a test
file of master `b704f3aa` (`storages/engines/rqlite/test/rqliteProcess-args.test.js`,
`components/business/test/unit/bootstrap-{Bundle,applyBundle,cliOps,resolveContext}.test.js`,
`components/business/test/unit/registration-forwardAnswer.test.js`,
`components/business/test/unit/external-ids-service.test.js`,
`components/business/test/unit/admin-setupBoot.test.js`,
`components/platform/test/unit/Platform-init-refresh.test.js`,
`components/api-server/test/{reg-multicore,public-url-assets,config-validation-dnsless-member}.test.js`)
and joined the rows' `tests:` at the walk.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| gdpr | Art.3 | new paragraph "A core whose address is not known yet": a registration for a just-joined core's hosting answers 503 instead of being created on the receiving core; hostings listing | `DLRF1`, `DLCU1`, `DLCU2` |
| gdpr | Art.45 | the same, one sentence | `DLRF1` |
| swiss-nlpd | Art.16 | the same for a CH hosting | `DLRF1` |
| iso-27001 | A.8.14 | new paragraph "DNSless multi-core: the join, and no wrong core address"; `storages.engines.rqlite.joinAddresses` added to `config_keys:` | `DLJN1`..`DLJN9`, `DLJNA`..`DLJNE`, `DLCU1`, `DLCU2`, `DLRF1`, `DLRC1`, `DLXC1`, `DLAC1` |
| iso-27001 | A.8.9 | new paragraph "Service URLs of a core without `dns.domain`": derived service URLs, the two boot refusals (not mirrored by `bin/check-config.js` at this walk), the setup-code info line | `DLSU1`, `DLSV1`, `DLSV2`, `DLSC1` |
| iso-27001 | A.8.20 | the DNSless join keeps Raft mTLS and credentials; a join list without `core.ip` refused | `DLJN3`, `DLJND` |
| hipaa-security | 164.308(a)(7)(ii)(B) | the recovery commands: rebuilding a DNSless core, refusal before the ack, a failed first join retried; `storages.engines.rqlite.joinAddresses` added to `config_keys:` | `DLJN4`, `DLJN6`, `DLJNA`, `DLJNB` |

Also updated: `docs/pryv-primitives.md` (`data-residency` "Assignment";
`multi-core-mTLS` new bullet "DNSless join").

Walked without change:
- **`soc2.CC6.1`, `soc2.CC6.7`, `hipaa-security.164.312(e)(1)`,
  `164.312(d)`**: the join uses the existing mTLS and credentials; no new
  authentication path (stated on `iso-27001.A.8.20`).
- **`gdpr.Art.32`, `soc2.A1.2`, `iso-27001.A.8.13`**: availability of the
  platform DB is on A.8.14; no backup change.
- **`context/core-affinity-architecture.md`**: the residency guarantee is
  unchanged (cores still share no account data); the fix removes a
  placement error, stated on the residency rows.

Section B:
- **B.11**: new config key `storages.engines.rqlite.joinAddresses` (per
  core, default `[]`, a list of `host:port`; not a secret; validated at
  the rqlited start; written by `--bootstrap` from the bundle; refused
  without `core.ip`), in the `config_keys:` of `iso-27001.A.8.14` and
  `hipaa-security.164.308(a)(7)(ii)(B)`. Bootstrap bundle version 6 gains
  the optional field `rqlite.joinAddresses` (the issuing core's Raft
  address; no secret). Platform DB: no new row (the cores' rows are read
  on a miss, at most once per core id every 3 s). Boot refusals: no
  service URL to derive; join list malformed or without `core.ip`. Backup:
  unchanged. No response header.
- **B.1**: no new API method and no new error id; new answers of existing
  methods: `auth.register` `503 cross-core-registration-failed` in a new
  case, `auth.cores` and `auth.extIdCores` `503 api-unavailable`,
  `auth.hostings` `available: false` for a hosting without a known core
  address, `system.listCores` the new core's URL. **B.4**: no new
  primitive (`multi-core-mTLS`, `data-residency` extended). **B.2, B.3,
  B.5 to B.10**: none.

At release:
1. **Release.** This block assumes 2.0.0-rc.108. If the work ships in
   another release, replace "2.0.0-rc.108" in the rows, the primitives
   and this heading. Remove "not yet released at this walk" / "not yet
   released at this note's update" (the words may be split by line
   breaks) from `gdpr.Art.3`, `gdpr.Art.45`, `swiss-nlpd.Art.16`,
   `iso-27001.A.8.14`, `A.8.9` (twice: also "at this walk" after
   `bin/check-config.js`; reword it if that tool mirrors the two checks
   by then), `A.8.20`, `hipaa-security.164.308(a)(7)(ii)(B)` and the two
   primitive places; rename this heading with the tag and its date. If a
   change before the release alters the contract (the bundle field, the
   refusals, the 503 answers), re-walk the paragraphs.
2. **Developer site.** When dev-site2 publishes the pages named in
   "Where the work lives", name them here if an anchor changed.
3. **Withdrawn before release.** Remove the sentences, the
   `storages.engines.rqlite.joinAddresses` config keys, the `DL*` test
   codes, the primitive additions and this block.

**Applied 2026-12-16** (open-pryv.io 2.0.0-rc.108, tag on `2c3078a7`):
step 1 done: the tag contains `b704f3aa`, released as 2.0.0-rc.108, so
no version replaced; "not yet released at this walk" / "not yet released
at this note's update" removed from `gdpr.Art.3`, `gdpr.Art.45`,
`swiss-nlpd.Art.16`, `iso-27001.A.8.14`, `A.8.9`, `A.8.20`,
`hipaa-security.164.308(a)(7)(ii)(B)` and the two primitive places (9
places); heading renamed. `A.8.9`, the "at this walk" after
`bin/check-config.js`: the tag's `bin/check-config.js` mirrors the two
checks (master `5a8ba31c`, in the tag): no service URL to derive (not
judged when `serviceInfoUrl` is set) `[CKDS1]` and a join list on a core
without `core.ip` `[CKJA1]`, both reported as problems with the boot's
wording; a malformed join list is still refused at the start only. The
sentence is reworded so, and `CKDS1`, `CKJA1` joined A.8.9's `tests:`.
The other follow-ups merged before the tag (`5a8ba31c`, `a02d15c4`,
`c88c085a`: a start that finds `join-pending` while an rqlited still
listens refuses and removes nothing, `new-core` runs on the CA holder
only and never creates a CA, the join ack no longer opens the core,
whose own start does after its join, `--bootstrap` restarted after an
applied bundle retries the join and says so) contradict no sentence of
the rows walked here: they narrow the recovery and join steps these rows
describe, so no row changed. Step 2 done: the developer site pages named
in "Where the work lives" were published with 2.0.0-rc.108; "How a
DNSless core joins the Raft cluster" kept its heading (anchor
unchanged).

### Proxied sites and adapter routes as platform rows; boot cache follow-ups: forced removals recorded, log level floor (open-pryv.io 2.0.0-rc.108, tag on `2c3078a7`, released 2026-12-16; rows walked 2026-12-16)

**Where the work lives.** open-pryv.io master, two merges, shipped in
2.0.0-rc.108 (tag on `2c3078a7`, released 2026-12-16):
- `49b8b3b7`, merge of the hosted sites branch (`2b8fbc25` business,
  `c935b04b` API and master, `d096ea02` docs, `76310594` test topology,
  review fixes `0f9b2dc7`, `16fa52cb`, `23378d20`; head `cc54f3f9`). Code:
  `components/business/src/platformConfig/siteRows.ts` (row schemas,
  `publicHostProblem`, value, local and cross checks,
  `rowNamedFilesSites`), `platformConfig/siteSources.ts`
  (`hostedSitesBySource`, `followHostedSiteNames`), `platformConfig/index.ts`
  (`withCandidate`, `CrossCheckCandidate`), `platformConfig/schema.ts`
  (the two keys), `hostedSites.ts` (`withholdSiteNames`,
  `DISTRIBUTION_NAMES`), `adapterRoutes.ts` (`notServedHere`),
  `components/api-server/src/hostedSitesIngress.ts` (`guardedSites`,
  `hostedSitesToServe`), `server.ts`, `bin/master.js`,
  `methods/helpers/hostedSiteNames.ts` (`heldSiteNames`),
  `methods/systemPlatformConfig.ts` (the 409), `bin/platform-config.js`
  (the name check of `set` / `import`), `config-validation.js`
  (`checkHostedSites` for the boot cache),
  `config/lockdown-profiles/gitops.yml`.
- `bfc436a6`, the boot cache follow-ups (`a0f623af` test codes renamed,
  `e4b52854` forced removals recorded, log level floor, per-core
  boot-required guard, `909dcc9d` docs). Code:
  `api-server/src/methods/systemPlatformConfig.ts`,
  `systemCoreConfig.ts` (`platformRowApplies`),
  `helpers/platformConfigShared.ts` (`recordAct` `extra`, `valueRefusal`),
  `business/src/platformConfig/schema.ts` (`logLevelFloorProblem`),
  `filesReport.ts`, `bin/platform-config.js`.

Public evidence: CHANGELOG-v2 `## 2.0.0-rc.108` "Platform configuration:
hosted sites and adapter routes as platform rows" and the boot cache entry
(forced removals, log levels, the renamed codes), CHANGELOG-v2-back (same
two entries), `INSTALL.md` "Proxied sites for the whole platform (platform
store)" and "Adapter routes", `docs/adapter-routes.md`, `AGENTS.md`.
Developer site (published with 2.0.0-rc.108): "Platform configuration",
"Hosted sites and adapter routes"; the administration reference
(`hosted-site-name-in-use` on the platform configuration write); "Adapter
routes", "Route names and paths from the platform store". The portal's
editors: platform portal 0.13.0, served by default from 2.0.0-rc.108.

What changed: (1) `hostedSites` and `adapterRoutes` can be platform rows,
owner only with a recent second factor, applied at a restart of the
workers. A `hostedSites` row only adds proxied sites (no `static`, at most
20, `https://` to a public host name, fetched through the guard of the
outbound calls, seven headers, a narrow `frameAncestors`, `hsts` `auto` or
`always`); a row naming a site of a core's files is refused at a write
through that core and not applied on it; a site name held by an account,
an alias, a core id, a name a core answers itself or a DNS record answers
`409 hosted-site-name-in-use`; a row site a core's boot checks refuse is
left out there and not advertised. An `adapterRoutes` row holds route names
and paths only (at most 50); upstreams and limits stay in each core's
files. (2) A removal asked with `force=true` (API, both families) has
`force: true` in its audit record; `core unset --force` too; shell `unset` /
`revert --force` name `--force` in the tool's log line. (3) The per-core
log level rows hold `warn`, `info` or `debug` only. (4) The removal of a
core's own row of a boot-required key is refused only when no platform row
the core applies would give it a value. (5) Test codes of the boot cache
file renamed (no behaviour change).

No Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Every sentence added names its release with "not yet released
at this walk" / "not yet released at this note's update". Every code below
was checked in a test file of master `49b8b3b7` (each used once:
`components/business/test/unit/platformConfig-siteRows.test.js`,
`platformConfig-bootCache.test.js`, `platformConfig-coreRows.test.js`,
`components/api-server/test/system-platform-config-sites.test.js`,
`hosted-sites-boot.test.js`, `system-platform-config.test.js`,
`system-core-config.test.js`, `system-core-config-keys.test.js`) and
joined the rows' `tests:` at the walk.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.9 | new paragraph "Proxied sites and adapter route names in the platform store"; boot cache paragraph: the renamed codes cited in place of the sentence naming the file, the log level floor, the per-core boot-required guard | `PSR1`..`PSR6`, `PSR8`..`PSR10`, `PSRA1`..`PSRA6`, `PSRA8`..`PSRA10`, `HSB4`, `PCBW7`, `PCBC1`..`PCBC9`, `PCDF1`, `PCDF2`, `PCB20`, `PCK24`, `PCR13` | `hostedSites`, `adapterRoutes` |
| iso-27001 | A.8.26 | new paragraph "Proxied sites and adapter routes from the platform store": the upstream rule, the guard decided by value, the header / `frameAncestors` / `hsts` allow-lists, names a site may not take, adapter route paths, the residual (script under the platform's names, CSP reports) | `PSR2`, `PSR5`, `PSR7`, `PSRA5`, `PSRA6`, `PSRA7`, `PSRA11` | `hostedSites` |
| iso-27001 | A.8.15 | forced removals paragraph rewritten: `force: true` on API records and `core unset --force`, `--force` in the shell log line of `unset` / `revert`, no marker on writes forced past a boot check; log levels: `warn` at the least (the "a row at `error` leaves warnings out" note resolved); new paragraph: writes of the two rows recorded as any platform row, a refused 409 recorded as a refused act, shell writes not in the trail, a forced held name on standard output only | `SYPC31`, `PCR12`, `PCK23`, `PCK24`, `PCK25`, `PCB20` | none |
| iso-27001 | A.8.2 | `config:security` with a recent second factor gates the two rows | `PSR1`, `PSRA2` | `hostedSites`, `adapterRoutes` |
| iso-27001 | A.8.20 | a row site takes `hsts` `auto` or `always` only | `PSR2` | none (`hostedSites.<name>.hsts` already there) |
| hipaa-security | 164.312(b) | a forced removal recorded with `force: true` (API, `core unset`), the shell `unset` / `revert` log line; writes of the two rows recorded | `SYPC31`, `PCR12`, `PCK23` | none |

Also updated: `docs/pryv-primitives.md` (`platform-administrators`: the
boot cache bullet names the log level floor and the force marker; new
bullet "Proxied sites and adapter routes as platform rows").

Walked without change:
- **`hipaa-security.164.312(e)(1)`, `164.312(e)(2)(ii)`, `soc2.CC6.7`**
  (transmission security, HSTS): a row cannot turn HSTS off; stated on
  `iso-27001.A.8.20`, which they follow for `hostedSites.<name>.hsts`.
- **`soc2.CC6.6`, `hipaa-security.164.312(a)(1)`, `gdpr.Art.32`** (they
  list `adapterRoutes`): the routes' upstream, limits and the core's
  enforcement are unchanged; a row only names routes and paths, and a
  route without an upstream in a core's files is not served there.
- **`iso-27001.A.8.21`** (DNS): a row's site names reach the embedded DNS
  through the cores' entries of the platform, as the files' sites do; no
  new DNS behaviour.
- **`iso-27001.A.8.14`** (hosted sites of unavailable cores): unchanged; a
  row site is served by every core that applies the row.
- **`soc2.CC6.3`, `soc2.CC8.1`, `iso-27001.A.8.32`**: no new permission
  (owner only reuses `config:security`); the two rows are configuration
  changes with history, revert and the platform trail, stated on
  `iso-27001.A.8.9` and A.8.15.
- **`hipaa-security.164.312(c)(2)`, `iso-27001.A.8.24`, `A.8.13`, `A.8.6`,
  `gdpr.Art.32`** (boot cache rows of the earlier block): the follow-ups
  change the records, the log levels and the codes only.

Section B:
- **B.1** (API methods, `/system` administration): no new method or route.
  New error id `hosted-site-name-in-use` (409, `data.key`, `data.names`:
  `[{ name, heldBy }]`, `heldBy` one of `account`, `core`, `dns-name`) on
  `PUT /system/admin/platform-config/hostedSites` and its dry run. New
  answers of existing methods: `400 platform-config-cross-check` for a row
  naming a site of the core's files; `400` with the reason in the message
  for a value a key's own check refuses (`The value of "<key>" is
  refused: <reason>.`: the log levels, trusted proxies, trusted
  applications, the hostings hierarchy). Audit: no new method id; the
  records of `system.platformConfig.delete` and `system.coreConfig.delete`
  gain `force: true` when asked with `force=true`, and
  `admin.cli.coreConfig.unset` when run with `--force`. CLI:
  `bin/platform-config.js set` / `import` of `hostedSites` refuse a held
  site name unless `--force` (stdout only when forced); `unset` / `revert`
  `--force` name it in the tool's log line.
- **B.11** (config keys, response headers): new platform store keys
  `hostedSites` (owner only, recent second factor, restart of the workers,
  `crossCheck`) and `adapterRoutes` (same, with a `localCheck`); both
  listed read-only in the `gitops` lockdown profile, both read by the
  master to check, log and advertise. Response headers: a row site may
  add `cache-control`, `content-security-policy`,
  `cross-origin-embedder-policy`, `cross-origin-opener-policy`,
  `cross-origin-resource-policy`, `permissions-policy`, `x-robots-tag`,
  `frame-ancestors` through its own CSP, and HSTS (`always`); nothing a
  row sets reaches API answers. Per-core `logs.console.level` /
  `logs.file.level` rows: `warn`, `info`, `debug` only (a stored or cached
  `error` row is not applied; the files report lists an `error` line as
  `floor`). Platform DB: no new row kind (the cores' entries carry the
  row's site names in their existing `sites` field). Backups: unchanged
  (the rows go with the platform store's export). No new boot refusal: a
  row site or route never stops a boot.
- **B.4**: no new primitive (`platform-administrators` extended). **B.2,
  B.3, B.5 to B.10**: none.

Open points of this walk (not row errors, recorded for the maintainers):
1. **Forced writes past a boot check** (`set --force`, `import --force`,
   `core set --force`) and a `hostedSites` write forced past a held site
   name record no force marker (the latter is on standard output only);
   stated on `iso-27001.A.8.15`.
2. **`bin/platform-config.js revert`** has no site name check (the API's
   revert is a write and is checked); a site an account took since is
   then left out at each core's boot and not advertised. Not stated on a
   row (bounded by the boot drop).
3. **The withheld site names are per process** (the master and the API
   workers): on the core concerned the HFS and previews workers, and a
   tool writing the core's entry of the platform, may still treat such a
   name as a site until the next load of the store (series and previews
   on the account's host answer 404 there). Availability of one account's
   host only; not stated on a row.

At release:
1. **Release.** This block assumes 2.0.0-rc.108. If the work ships in
   another release, replace "2.0.0-rc.108" in the rows, the primitive and
   this heading. Remove "not yet released at this walk" / "not yet
   released at this note's update" (the words may be split by line
   breaks) from `iso-27001.A.8.2`, `A.8.9` (the new paragraph), `A.8.15`
   (the new paragraph; the forced removals paragraph is the earlier
   block's), `A.8.20`, `A.8.26` and the new primitive bullet; check the
   tag contains `49b8b3b7` and `bfc436a6`, check every code of the table is
   in the tag's test files, run `npm run validate` against the tag's tree
   and rename this heading with the tag and its date.
2. **Developer site.** When dev-site2 publishes the platform configuration
   guide's section on the two keys and the system reference's
   `hosted-site-name-in-use`, name the pages in "Where the work lives" and
   in `iso-27001.A.8.9`.
3. **Withdrawn before release.** Remove the sentences, the codes and the
   config keys added above, the primitive bullet and this block; restore
   the A.8.15 forced removals paragraph and the A.8.9 boot cache sentences
   from the earlier block's state.

**Applied 2026-12-16** (open-pryv.io 2.0.0-rc.108, tag on `2c3078a7`):
step 1 done: the tag contains `49b8b3b7` and `bfc436a6`; "not yet
released at this walk" / "at this note's update" removed from
`iso-27001.A.8.2`, A.8.9, A.8.15, A.8.20, A.8.26 and the primitive bullet
(6 places); every code of the table is in the tag's test files (validated
against the tag's tree); heading renamed. Step 2 done: the developer site
pages named in "Where the work lives" and in `iso-27001.A.8.9`.
### Accounts' audit trails: opt-in retention, `bin/admin.js audit prune-users`, `verify --no-account-cuts` (open-pryv.io 2.0.0-rc.109, tag on `987a3194`, released 2026-12-17; rows walked 2026-12-16)

**Where the work lives.** open-pryv.io master `f2d1983d` (merged
2026-12-16, after the 2.0.0-rc.108 cut), shipped in 2.0.0-rc.109 (tag on
`987a3194`, released 2026-12-17), with the audit restore hardening
`fd6e02aa` (a WARN when the backup's claimed chain head is not in the kept
trail, an ERROR when `account.restored` is outside the chain).
Public issue: https://github.com/pryv/open-pryv.io/issues/185. Code:
`config/default-config.yml` (`audit.accountTrails.retentionDays: null`),
`config/plugins/config-validation.js` (`checkAccountTrailsRetention`) and
`bin/check-config.js`, `components/audit/src/accountTrailsRetention.ts`
(the setting, the pass, its platform store keys),
`components/audit/src/trailRetention.ts` (the cut shared with the platform
trail; method ids `account.auditPruned`, `admin.accountTrails.pruned`),
`components/audit/src/accountTrailRecords.ts`,
`components/api-server/src/methods/helpers/accountTrailsPrune.ts` (the
pass, chained after the platform trail's, after each account auto-deletion
sweep), `bin/admin.js` (`audit prune-users`), `bin/audit-chain.js`
(`verify` from an account trail's prune anchor, `--no-account-cuts`), the
audit storage conformance suites. Public evidence: CHANGELOG-v2
`## 2.0.0-rc.109` "New, opt-in: retention of the accounts' audit trails",
"`bin/audit-chain.js verify`: accounts' trails read from their prune
anchor, `--no-account-cuts`", "New command: `bin/admin.js audit
prune-users`"; `docs/audit-chain.md` "Retention with the chain" ("The
accounts' trails", "Verifying a cut account trail"); `INSTALL.md`
"Account trails: retention". Developer site (published 2026-12-17 with
2.0.0-rc.109): `customer-resources/audit-setup.md` "Retention of the
accounts' trails", `guides/audit-logs.md` "The retention of the trail"
and "Checking a trail offline", `customer-resources/admin-audit.md` and
`backup.md` (bullets), `/reference-admin/` (`audit prune-users`,
`--no-account-cuts`), the change log section "2.0.0-rc.109".

What changes for the implementer: each account's trail, kept for the
account's life (and after it under `audit.onUserDelete: keep`) with no
period up to 2.0.0-rc.108, gets an opt-in retention,
`audit.accountTrails.retentionDays` (per core, configuration files only,
unknown to the platform configuration store; `null` keeps and nothing is
removed on an upgrade, else 30 to 36500 days; the boot and
`bin/check-config.js` refuse anything else and warn under 365 days, when
nothing could be removed, when the chain is off and when
`onUserDelete: keep` trails would be cut) `[ATRC1]`..`[ATRC10]`. A daily
pass per core cuts each due trail (oldest record older than the period
plus 7 days) down to the period, at most 20,000 records per trail and per
pass and 5 minutes of work per sweep `[AATP1]`..`[AATP14]`; each cut is an
oldest prefix, checked against the chain, recorded first in the account's
own trail (`account.auditPruned`, type `audit-log/account`, readable by the
holder) and anchored (prune anchor bound to the account)
`[AAPR1]`..`[AAPR24]`, `[ACH36]`; a pass that removed something writes
`admin.accountTrails.pruned` in the platform trail (counts only)
`[AATP10]`. A trail whose chained records were removed by other means is
never cut `[AAPR7]`, `[AATP9]`. Kept trails of erased accounts are cut
too `[ATRE1]`. `bin/admin.js audit prune-users` cuts by hand
`[AAPU1]`..`[AAPU10]`. `verify` reads an account trail from its latest
prune anchor; `--no-account-cuts` fails any cut (`unexpected-cut`)
`[AAPR14]`. Upgrade notice stated on the rows: without `--pubkey` a
deletion behind a planted unsigned anchor now reads `unsigned-cut` (a
warning) where earlier releases read `seq-gap`. There is no export
command for the accounts' trails: the removed records stay only in
backups. The docs recommend 2190 days for a HIPAA-regulated core or when
unsure; no figure for GDPR alone.

**No Section A slug, no `planned:` chip, no proposal**: no
`COMPLIANCE-` backlog item was filed for this work, and no chip was
queued on any row (the platform trail's proposal named the gap as its
residual 5, updated at this walk). No tier shift: the period and the
decision stay the operator's, as for the platform trail. `reviewed_at`
left unchanged. Every sentence added names "the release after
2.0.0-rc.108" and "not yet released at this walk" (or "at this note's
update" / "at this update"). The test codes are on master `f2d1983d`
(`components/api-server/test/account-trails-retention.test.js`,
`components/api-server/test/check-config-cli.test.js`,
`components/api-server/test/admin-cli-prune-users.test.js`,
`components/audit/test/acceptance/audit-chain-account-prune.test.js`,
`components/audit/test/acceptance/audit-account-trails-pass.test.js`,
`storages/interfaces/auditStorage/conformance/AuditChain.test.js`); they
joined the rows' `tests:` at this walk. The account pass's
own tests in `account-trails-retention.test.js` are `[ATRS1]`, `[ATRS2]`
(renamed before the merge: they first reused `ATRP1` / `ATRP2`, the
platform trail's engine contract codes); not cited on the rows.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| hipaa-security | 164.312(b) | overview sentence; new detail paragraph "Retention of the accounts' trails" (default keep, record first in the account's trail, prune anchor, platform record, hand command, `--no-account-cuts` and `--pubkey`); config key | `ATRC1`..`ATRC4`, `ATRC8`, `AAPR1`, `AAPR14`, `AAPR15`, `AATP8`, `AATP10`, `AAPU2`, `AAPU4` |
| hipaa-security | 164.316(b)(2)(i) | overview: opt-in, default keep, 30-day floor, six years yours; new paragraph (2190 recommended; `onUserDelete: keep` bounded by the period; no export, backups as the archive; hand command with no period set, 30-day floor, shell access); config key | `ATRC1`, `ATRC2`, `ATRC4`, `ATRC8`, `ATRE1`, `AATP5`, `AAPR15`, `AAPU2`, `AAPU4` |
| hipaa-privacy | 164.528 | overview: the six-year retention is a setting; new paragraph "The six years the accounting reaches back"; config key | `ATRC2`, `ATRC8`, `ATRE1`, `AAPR15` |
| iso-27001 | A.8.15 | "not touched" of the platform trail pass narrowed; new paragraph "Retention of the accounts' trails" (setting, checks, pass, cut, refusals, hand command, verify, what stays yours); config key | `ATRC1`..`ATRC8`, `ATRC10`, `AATP1`, `AATP2`, `AATP5`, `AATP8`..`AATP12`, `AAPR1`, `AAPR2`, `AAPR7`, `AAPR13`..`AAPR15`, `ACH36`, `AAPU1`, `AAPU2`, `AAPU4`, `AAPU6`, `AAPU7` |
| gdpr | Art.5 | §1(e): "A fifth" built-in retention (the accounts' trails), default keep by choice, holder sees each cut, `keep` trails bounded, backups; config key | `ATRC1`, `ATRC2`, `ATRC8`, `ATRE1`, `AATP5`, `AAPR1`, `AAPR15` |
| gdpr | Art.17 | `audit.onUserDelete: keep` bullet: kept trails of erased accounts cut by the period; `erase` unchanged; config key | `ATRE1`, `ATRE2`, `ATRC4` |
| gdpr | Art.25 | by-default checklist: the accounts' trails' default is not a storage limit, by choice; advisories; config key | `ATRC2`, `ATRC4`, `ATRC8`, `AAPR15` |
| gdpr | Art.30 | new paragraph "How far back the audit part of the register reaches": the cut record shows where each trail starts; write the period in the register; config key | `ATRC8`, `AAPR1`, `AAPR15` |
| hds | Activity.3.audit | overview: the retention policy can be applied per core; `config_keys:` added | `ATRC8`, `AAPR15` |

Also updated: `docs/pryv-primitives.md` (`audit`: `account.auditPruned`
in the scope bullet, new "Retention" bullet; `audit-chain`: new "Account
trails retention" bullet with the verifier change), `docs/implementer-faq.md`
Q16 (update paragraph above the 2026-05 answer, which said no pruning
primitive ships), `context/data-retention-operator-owned.md` ("Audit
trails have no retention by default, with two opt-in settings"),
`context/audit-archival-via-custom-datastore.md` (update block: the
retentions ship, opt-in, recorded, not silent),
`proposals/platform-trail-retention.md` (residual 5).

Walked without change:
- **`hipaa-security.164.312(c)(1)`, `164.312(c)(2)`, `iso-27001.A.5.24`,
  `hipaa-breach.164.414`, `soc2.CC7.4`, `gdpr.Art.32`**: the chain's
  stated limits already cover the new `unsigned-cut` reading (in
  hash-only mode whoever can write the store can rebuild a trail; with
  the keys a planted anchor still fails); the account cut is checked and
  anchored like the platform trail's. The rows keep their wording; the
  verifier change is stated on `164.312(b)`, `iso-27001.A.8.15` and the
  `audit-chain` primitive.
- **`soc2.P4.2`, `pipeda.Principle.4.5`, `swiss-nlpd` rows**: their
  retention subject is the personal information the service holds, not
  the security log; no row of these scopes names the accounts' trails'
  retention.
- **Backup rows** (`hipaa-security.164.308(a)(7)(ii)(A)`,
  `iso-27001.A.8.13`): backups are unchanged and are not reached by the
  retention; stated on the retention rows instead.
- **`diga.A1.2.10`, `iso-13485` rows**: they cite the audit log as kept
  evidence; the default keeps it, and the period is the operator's.

Section B:
- **B.1** (API methods): no API method or route, no new error id; the
  audit read API is unchanged. Two new audit method ids: `account.auditPruned`
  (written by the server in the account's trail, type `audit-log/account`,
  next to `account.created`, `account.deleted`, `account.restored`) and
  `admin.accountTrails.pruned` (platform trail, group `admin-acts`). New
  CLI subcommand `bin/admin.js audit prune-users` and verifier flag
  `bin/audit-chain.js verify --no-account-cuts`, recorded under B.11.
- **B.4**: no new primitive (`audit`, `audit-chain` extended).
- **B.11**: walked 2026-12-16, see the B.11 entry "accounts' trail
  retention".
- **B.2, B.3, B.5 to B.10**: none (the audit storage interface's prune
  methods gain a seq-ceiling argument, both engines; no new engine).

At release:
1. **Merge.** Record the merge SHA in "Where the work lives" and in
   the B.11 entry. If the merge changes the contract (range, default,
   record-first rule, the hand command's floor, the verifier's
   readings), re-walk the paragraphs. Run `npm run validate` against
   master.
2. **Release.** This block assumes the release after 2.0.0-rc.108.
   Replace "the release after 2.0.0-rc.108" with the tagged version
   (the words may be split by line breaks) and remove "not yet released
   at this walk" / "at this note's update" / "at this update" from
   `hipaa-security.164.312(b)` (overview, detail),
   `164.316(b)(2)(i)` (overview, detail), `hipaa-privacy.164.528`
   (overview, detail), `iso-27001.A.8.15` (two places),
   `gdpr.Art.5`, `gdpr.Art.17`, `gdpr.Art.25`, `gdpr.Art.30`,
   `hds.Activity.3.audit`, the `audit` primitive (two places) and the
   `audit-chain` primitive, FAQ Q16, the two context notes, the
   platform trail proposal's residual 5; check every code of the table
   is in the tag's test files; rename this heading with the tag and its
   date.
3. **Developer site.** When dev-site2 publishes a page for the
   accounts' trails' retention, add it to the rows' `docs:`.
4. **Withdrawn before release.** Remove the sentences, the
   `audit.accountTrails.retentionDays` config keys, the `ATRC`, `ATRE`,
   `AATP`, `AAPR`, `AAPU`, `ACH36` codes, the primitive, FAQ, context
   and proposal additions, and this block.

**Applied 2026-12-17** (open-pryv.io 2.0.0-rc.109, tag on `987a3194`):
step 1: merge `f2d1983d` already recorded here and in the B.11 entry; the
tag contains it and `fd6e02aa` (restore hardening), and the contract is
the one walked (range 30 to 36500, default `null`, record first, the hand
command's floor, the verifier's readings): no re-walk. Step 2 done: "the
release after 2.0.0-rc.108" replaced by 2.0.0-rc.109 and "not yet
released at this walk" / "at this note's update" / "at this update"
removed from every place listed (`hipaa-security.164.312(b)` overview and
detail, `164.316(b)(2)(i)` overview and detail, `hipaa-privacy.164.528`
overview and detail, `iso-27001.A.8.15` two places, `gdpr.Art.5`,
`Art.17`, `Art.25`, `Art.30`, `hds.Activity.3.audit`, the `audit`
primitive two places, the `audit-chain` primitive, FAQ Q16, the two
context notes, the platform trail proposal's residual 5); every code of
the table is in the tag's test files (validated against the tag's tree);
heading renamed. Step 3 done: `customer-resources/audit-setup.md` added
to the `docs:` of `hipaa-security.164.316(b)(2)(i)`, `gdpr.Art.5`,
`Art.17`, `Art.25` and `hds.Activity.3.audit` (`164.312(b)`, `164.528`,
`iso-27001.A.8.15` and `gdpr.Art.30` held it already).

### Secrets in the platform store: a core's mail transport, the second factor by SMS, `core.secretsKey`; the boot cache `mac` from the key root (open-pryv.io 2.0.0-rc.109, tag on `987a3194`, released 2026-12-17; rows walked 2026-12-16)

**Where the work lives.** open-pryv.io master `b8cf7ee0` (merge of the
secrets branch, 2026-12-16, after the 2.0.0-rc.108 cut; branch commits
`e7063a18` to `453cf05b`), and master `5286d0ed` (the boot cache `mac`
keyed from the key root, merged just before), shipped in 2.0.0-rc.109
(tag on `987a3194`, released 2026-12-17) with their follow-ups (an SMS
endpoint header value with a line break refused, `import` judged as a
load reads, the sender `appliesAt: 'live'`, `cache show` naming the
API's release). Code:
`components/business/src/platformConfig/secrets.ts` (`seal` / `open`,
the sealed object `{ sealed: 'v1', at, enc, kc, fp, dest? }`, the two
keys, the key check, the fingerprint, `describeCoreSecretsKey`,
`sharedSecretsKeyCores`), `platformConfig/schema.ts` (`KeyDef.secret`,
the mail keys of a core, the SMS keys, `NEVER_IN_STORE`),
`platformConfig/index.ts` and `coreRows.ts` (seal at write, open at
load, destination binding, `secret-*` not-applied reasons),
`platformConfig/bootCache.ts` (sealed copies, `mac` from the key root),
`platformConfig/localSwitch.ts` (`platform.configStore.secrets`),
`platformConfig/filesReport.ts`,
`components/api-server/src/methods/helpers/platformConfigShared.ts`
(`secretEntryView`, `secretWriteRefusal`, `valueRefusal`),
`methods/systemCoreConfig.ts` (`clearSecrets`), `methods/system.ts`
(`listCores` `secretsKey`, `secretsKeySharedWith`),
`methods/helpers/mailing.ts` (live mail transport), `business/src/mfa`
(live SMS method), `components/platform/src/Platform.ts` (core-info
`secretsKey`, `secretsKeyCheck`), `components/boiler/src` (log
redaction, scope reload logged by key names), `bin/platform-config.js`
(`set --secret`, `secrets status`, `seed --with-secrets`, `export
--no-secrets`, import of sealed values), `bin/init.js` and
`business/src/bootstrap/applyBundle.ts` (`core.secretsKey` generated),
`config-validation.js`, `bin/check-config.js`,
`config/lockdown-profiles/gitops.yml`. Public evidence: CHANGELOG-v2
`## 2.0.0-rc.109` "Secrets in the platform store: mail transport per core,
second factor by SMS" and "Boot cache: keyed from the key root, ignored
once after the upgrade"; CHANGELOG-v2-back "Platform configuration:
secrets sealed in the store" and "Platform configuration boot cache: the
`mac` keyed from the key root"; `INSTALL.md` "Secrets in the platform
store and `core.secretsKey`"; `AGENTS.md`. Developer site (dev-site2
`d50296d`, published 2026-12-17 with 2.0.0-rc.109): `customer-resources/
platform-configuration.md` "Secrets in the platform store" (with
"`core.secretsKey`: the key of a core's own secrets", "Secrets from a
core's shell") and "Second factor by SMS", `emails-setup.md` "SMTP
credentials per core from the portal", `mfa.md` "SMS settings in the
platform store", `administrators.md`, `admin-audit.md`, `backup.md`,
`single-node-to-cluster.md`, `pryv.io-setup.md`, the administration
reference (secret views, `clearSecrets`, refusals, List cores), the
change log section "2.0.0-rc.109".

What changes for the implementer: third-party credentials (a core's SMTP
credential and mail service key, the SMS provider's endpoints) may leave
each core's files for the platform configuration store, sealed
(AES-256-GCM version 2 envelope, row-bound, padded): a platform secret
under a key derived from `auth.keyRoot` (never written while it is
unset), a secret of one core under the new per-core `core.secretsKey`,
which the other cores do not hold. Write-only on the existing routes
(owner only with a recent second factor), answered by fingerprint,
recorded by fingerprint (API and shell), bound to their destination
(`409 platform-config-secret-bound` unless `clearSecrets`), never copied
out of a core's files by the API seed, cached sealed. The destination
keys and the SMS settings become platform or per-core rows, owner only.
A per-core file switch `platform.configStore.secrets: false` keeps a core
off them. Nothing is written at upgrade.

**No Section A slug, no `planned:` chip, no proposal**: no
`COMPLIANCE-` backlog item was filed for secret storage (checked before
this walk; `PLATFORMDB-AT-REST-ENCRYPTION` is superseded and carries no
chip). No tier shift: the rows touched are `implemented`,
`configurable` or `facilitated` already, and the choice to move a
credential into the store stays the operator's. `reviewed_at` left
unchanged. Every sentence added names "the release after 2.0.0-rc.108"
and "not yet released at this walk". The test codes are on master
`b8cf7ee0` (`components/business/test/unit/platformConfig-secrets.test.js`,
`platformConfig-schema.test.js`, `platformConfig-bootCache.test.js`,
`components/api-server/test/system-platform-config-secrets.test.js`,
`reg-multicore.test.js`, `components/mail/test/facade.test.js`); checked
unique as test titles (`[PSEC2]`, `[PSEC8]` also appear in comments of
other test files) and joined the rows' `tests:` at this walk.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.24 | boot cache `mac` paragraph: from the key root in the release after rc.108, a file of the former derivation ignored once, secrets cached sealed; new paragraph "Secrets sealed in the platform store" (envelope, labels, two keys, key check, fingerprint, not applied never fatal, repair, no re-key tool, shared platform key residual) | `PCB21`, `PSBK1`, `PSBK2`, `PSEC1`, `PSEC3`, `PSEC4`, `PSEC5`, `PSECA`, `PSECI`, `PSMG2` | `core.secretsKey`, `platform.configStore.secrets` |
| iso-27001 | A.5.17 | new paragraph "Third-party credentials in the platform store; `core.secretsKey`" (handling, canaries, CLI input, destination binding, key inventory, copies shown by `secretsKeySharedWith`, what stays yours) | `PSRW1`, `PSRW3`, `PSRW6`, `PSRWA`, `PSCL1`, `PSCL4`, `PSCL5`, `PSEC4`, `PSEC7`, `PSEC8`, `PSBK3`, `PSECH`, `MC07D` | `core.secretsKey`, `platform.configStore.secrets`, `services.email.smtp.auth`, `services.email.key`, `services.mfa.methods.sms.endpoints` |
| iso-27001 | A.8.9 | new paragraph "Secrets, the mail transport and the second factor by SMS in the platform store" (keys, views, binding, live readers, precedence and the switch, seed, history, files report, export / import, rollback, `gitops`, what stays yours) | `PSRW1`, `PSRW3`..`PSRW5`, `PSRW7`..`PSRW9`, `PSRWB`, `PSRWC`, `PSEC2`, `PSEC7`..`PSEC9`, `PSECB`, `PSECE`, `PSECF`, `PSCL2`, `PSCL3`, `PSMG1`, `PLCS5`, `PLCS7`, `MFCDA` | `core.secretsKey`, `platform.configStore.secrets`, the four mail destination keys, `services.email.smtp.auth`, `services.email.key`, the SMS keys |
| iso-27001 | A.8.15 | new paragraph "Secrets in the platform store" (record shape `secret: true` and fingerprints, `clearSecrets` / `notClearedSecrets`, CLI secret writes now in the trail with new ids, logs by key names, redaction, the master / HFS log check still open) | `PSRW6`, `PSRW7`, `PSRWA`, `PSRWB`, `PSEC5`, `PSCL3` | none |
| iso-27001 | A.8.2 | new paragraph "Third-party credentials in the platform store" (owner only with a second factor, `operator` refused, destination keys and SMS settings owner only, no new permission, the per-core switch) | `PSRW1`, `PSRW5`, `PSEC2`, `PSEC8` | `platform.configStore.secrets` |
| hipaa-security | 164.312(a)(2)(iv) | new paragraph "Third-party credentials in the platform store" (encrypted, the two keys, copies hold the sealed value; they reach providers, not ePHI) | `PSEC1`, `PSEC3`, `PSEC4`, `PSBK1`, `PSCL2`, `PSRW6` | `core.secretsKey`, `platform.configStore.secrets` |
| hipaa-security | 164.312(b) | platform trail paragraph: secret writes recorded by fingerprint, from the shell too | `PSRW7`, `PSCL3` | none |
| gdpr | Art.32 | encryption-at-rest bullet: third-party credentials sealed, a core's own under its key (segregation between cores of different regulations) | `PSEC1`, `PSEC4`, `PSECA`, `PSRW1` | `core.secretsKey` |
| soc2 | CC6.1 | "Credentials at rest": third-party credentials sealed, owner and second factor, bound to their destination | `PSRW1`, `PSEC3`, `PSEC7` | `core.secretsKey` |

Also updated: `docs/pryv-primitives.md` (`encryption-at-rest-secrets`:
new bullet "Secrets in the platform store"; `platform-administrators`:
new bullet "Secrets, the mail transport and the second factor by SMS in
the store").

Walked without change:
- **`soc2.CC6.7`, `hipaa-security.164.312(e)(1)`, `164.312(e)(2)(ii)`,
  `iso-27001.A.8.20`** (transmission): the transport to the mail and SMS
  providers is unchanged (the SMTP `secure` switch and the provider's
  https endpoint, as in the files); a row's SMS endpoint or mail service
  URL must be https (or http to the host itself), a rule of the row
  stated on A.8.9; the destination binding, a restriction on where a
  credential goes, is stated on A.5.17. CC6.7 derives from A.8.24.
- **`iso-27001.A.8.5`, `hipaa-security.164.312(d)`** (authentication of
  users and entities): no change to how users or cores authenticate; the
  second factor by SMS keeps its checks, only where its settings live
  changes (A.8.9).
- **`soc2.CC6.3`, `iso-27001.A.5.15`** (role-based rights): no new role
  or permission; the owner-only rule is stated on A.8.2.
- **`iso-27001.A.8.13`, `hipaa-security.164.308(a)(7)(ii)(A)`** (backup):
  `bin/backup.js` carries no platform configuration row (unchanged); the
  export holds sealed values, and backing up `auth.keyRoot` and each
  `core.secretsKey` with it is stated on A.5.17 and A.8.24.
- **`iso-27001.A.8.14`, `soc2.A1.2`** (availability): a core restarted
  while the store does not answer keeps its credentials through the
  sealed boot cache, stated on A.8.24; a core that cannot open a row
  keeps its files' value and never fails its boot.
- **`hipaa-security.164.312(c)(1)`, `(c)(2)`** (integrity of ePHI): no
  ePHI concerned.
- **The boot-cache block above, at-release step 4** ("if the `mac` key
  moves to `auth.keyRoot`"): it moved on master `5286d0ed`, released in
  2.0.0-rc.109, not in 2.0.0-rc.108; the A.8.24 paragraph
  keeps the released wording and gains a sentence for this release (in
  the table above).

Section B:
- **B.1** (API methods, `/system` administration): no new method or
  route. On the existing `PUT` / `DELETE` of
  `/system/admin/platform-config/:key` and
  `/system/admin/core-config/:coreId/:key`, a secret key is answered
  without its value (`secret`, `set`, `fingerprint`, `updatedAt`,
  `updatedBy`); the list and get views of both families answer secret
  keys as `secret`, `set`, `fingerprint`, `opensHere`, `notApplied` /
  `notAppliedReason`, `effective` and `local` by fingerprint, `boundTo`;
  `configStore` gains `secrets`. New body / query parameter
  `clearSecrets` (core rows) and answer fields `clearedSecrets`,
  `notClearedSecrets`, `wouldClearSecrets` (dry run); the answered `rev`
  is the revision after the removals. New error ids:
  `platform-config-key-root-unset` (409), `core-secrets-key-missing`
  (409), `platform-config-secret-bound` (409, `data: { key, secrets }`),
  `platform-config-secrets-off` (403); a 400 for a secret's value gives
  `data: { key, secret: true, paths }`, never the validator's errors.
  `GET /system/admin/cores` (`system.listCores`) gains `secretsKey`
  (everyone) and `secretsKeySharedWith` (`config:security` holders, `[]`
  otherwise). The API seed skips secret keys with a reason. No new audit
  method id for the API: the records of `system.platformConfig.set` /
  `.delete` and `system.coreConfig.set` / `.delete` gain `secret: true`,
  `clearSecrets`, `notClearedSecrets`, with `before` / `after` as `{
  set, fingerprint }`. New CLI audit ids `admin.cli.platformConfig.set`
  and `.unset` (a secret written or removed from the shell; other
  platform writes of the tool stay outside the trail); new CLI options
  `set --secret`, `core set --secret`, `--value-file`, `secrets status`,
  `seed --with-secrets`, `export --no-secrets`.
- **B.4**: no new primitive (`encryption-at-rest-secrets` and
  `platform-administrators` extended).
- **B.11**: walked 2026-12-16, see the B.11 entry "secrets in the
  platform store".
- **B.2, B.3, B.5 to B.10**: none.

Open points of this walk (not row errors, recorded for the maintainers):
1. **Master and worker logs not observed.** The canary tests capture the
   API process's logs; the master process and the HFS and previews
   workers with a secret row loaded at `LOGS=debug` are not observed by a
   test (a manual check on a sandbox is pending upstream). Stated on
   A.8.15.
2. **`services.email.from.*` live but listed `restart`.** The sender now
   applies at the next mail without a restart, but the schema still marks
   the two keys `appliesAt: restart`, so a core is listed in
   `restartPending` after a change. No row cites `restartPending` for
   them; recorded for the maintainers.
3. **No re-key tool** for `core.secretsKey` or the key root in this
   release: a changed `core.secretsKey` means entering the core's
   secrets again. Stated on A.8.24.

At release:
1. **Release.** This block assumes the release after 2.0.0-rc.108.
   Replace "the release after 2.0.0-rc.108" with the tagged version (the
   words may be split by line breaks) and remove "not yet released at
   this walk" from `iso-27001.A.8.24` (two places: the boot cache `mac`
   sentence and the new paragraph), `A.5.17`, `A.8.9`, `A.8.15`,
   `A.8.2`, `hipaa-security.164.312(a)(2)(iv)`, `164.312(b)`,
   `gdpr.Art.32`, `soc2.CC6.1` and the two primitive bullets; check the
   tag contains `b8cf7ee0` and `5286d0ed`, check every code of the table
   is in the tag's test files, run `npm run validate` against the tag's
   tree and rename this heading with the tag and its date.
2. **Developer site.** When dev-site2 publishes the pages named above,
   add `customer-resources/platform-configuration.md` (already there) and
   `customer-resources/emails-setup.md`, `customer-resources/mfa.md` to
   the `docs:` of `iso-27001.A.8.9` and A.5.17 where relevant.
3. **Open point 1.** If the upstream manual check of the master and
   worker logs is done (or a test added), replace the "not observed"
   sentence of A.8.15.
4. **Withdrawn before release.** Remove the sentences, the codes and the
   config keys added above, the two primitive bullets and this block.

**Applied 2026-12-17** (open-pryv.io 2.0.0-rc.109, tag on `987a3194`):
step 1 done: the tag contains `b8cf7ee0` and `5286d0ed`; "the release
after 2.0.0-rc.108" replaced by 2.0.0-rc.109 and "not yet released at
this walk" removed from `iso-27001.A.8.24` (two places), `A.5.17`,
`A.8.9`, `A.8.15`, `A.8.2`, `hipaa-security.164.312(a)(2)(iv)`,
`164.312(b)`, `gdpr.Art.32`, `soc2.CC6.1` and the two primitive bullets
(12 places); every code of the table is in the tag's test files
(validated against the tag's tree); heading renamed. Step 2 done:
`customer-resources/emails-setup.md` and `customer-resources/mfa.md`
added to the `docs:` of `iso-27001.A.8.9` (beside
`platform-configuration.md`), and the three pages to `A.5.17` (no
`docs:` before). Step 3 not done: no upstream check of the master and
worker logs is recorded in the tag; the A.8.15 sentence stays. Open
point 2 is closed by the tag: `services.email.from.name` / `.address`
are `appliesAt: 'live'` there (no row cited it).

### Secrets in the platform store, second part: a core's third-party sign-in providers, telemetry headers bound to their endpoint, the destination guard on platform rows, re-key tools (open-pryv.io 2.0.0-rc.110, tag on `ad6e2664`, released 2026-12-21; rows walked 2026-12-21)

**Where the work lives.** open-pryv.io master, branch
`feat/platform-config-secrets-b` merged with its review fixes (head
`784cb817`, on master before `a8abed87`), to ship in the release after
2.0.0-rc.109 (2.0.0-rc.110 expected, version name unconfirmed at this
walk). Code: `components/business/src/platformConfig/sealedUpdate.ts`
(`updateSealedEntry`: the one change path of a secret row, never
overwriting a row it could not open), `platformConfig/rekey.ts`
(`rekeyPlatformSecretRows`, `rekeyCoreSecretRows`),
`platformConfig/secrets.ts` (`keyMaterial`, `openingKeys`,
`openWithAny`), `platformConfig/schema.ts` (`sso.*` per-core keys,
`earlyLocalCheck`; `observability.otlp.headers` moved to the own-row
group of `NOT_IN_STORE`), `platformConfig/index.ts` (`rowNotApplied` of
an early secret, `boundSecretKeys`, `platformSecretsBoundTo`, the
`judgeRows` re-judgement of bound platform secrets),
`components/sso/src/configCheck.ts` (`ssoConfigProblems`,
`describeSsoConfig`: one check for the boot, `bin/check-config.js` and
the rows), `components/api-server/src/methods/systemSsoProviders.ts`
(routes `GET` / `PUT` / `DELETE /system/admin/sso/:coreId/providers[/:id]`),
`methods/systemAdminOps.ts` (`system.observability.setHeaders` /
`.clearHeaders`, route `/system/admin/observability/headers`),
`methods/helpers/platformConfigShared.ts` (`destinationGuard`,
`clearBoundSecrets`, `clearedFields`, `guardDryRun`),
`methods/systemPlatformConfig.ts` (`clearSecrets`),
`components/business/src/observability/otlpHeaders.ts` (v2 envelope
bound to the endpoint, `resealOtlpHeadersRow`),
`components/platform/src/Platform.ts` (headers resolution judged
against the endpoint in effect), `bin/observability.js` (`set-header`
bound, `show` counts only), `bin/platform-config.js` (`secrets rekey`,
`core secrets rekey`), `components/api-server/src/methods/helpers/mailing.ts`
(a sender never sent on a transport being started),
`components/audit/src/apiMethods/{platformConfig,adminOps}.ts`.
Public evidence: CHANGELOG-v2 `## Unreleased` "Secrets in the platform
store: third-party sign-in, telemetry headers, re-key tools"
(operator notice: telemetry headers bound to their endpoint),
CHANGELOG-v2-back, `INSTALL.md` "Secrets in the platform store and
`core.secretsKey`" and the observability paragraph, `AGENTS.md`,
`config/lockdown-profiles/gitops.yml` comments. Developer site:
dev-site2 `main` `176ffa1` (unpublished at this walk):
`customer-resources/platform-configuration.md` ("Third-party sign-in
providers of a core", "Telemetry headers bound to their endpoint",
"Sealing the secrets again after a change of key", the platform-row
guard bullet in "A credential is bound to where it is sent", the per-core
keys table), `auth-sso.md` ("From the platform store, per core"),
`observability.md`, `admin-audit.md`, `administrators.md`, `portal.md`,
the administration reference ("Third-party sign-in providers", "Set the
OTLP headers", "Remove the OTLP headers", `clearSecrets` on the platform
set and delete, `wouldNotApplySecrets`, the CLI list), the change log
bullet.

What changes for the implementer: a core's third-party sign-in settings
(`sso.enabled`, `sso.landingPageURL`, `sso.callbackBaseURL`, and the
providers `sso.providers`, a secret under that core's `core.secretsKey`)
may leave its files for rows of that core, owner only with a recent
second factor, applied at the next start of its workers through the boot
cache, refused where the boot would refuse them; `sso.stateKey` stays in
the files. Providers are edited one at a time; a new provider or issuer
needs its client secret; a row the core cannot open is never changed
partly. The telemetry backend's headers get a write-only API route
(owner, second factor) and are sealed with the endpoint they were entered
for (a core whose endpoint in effect is another one sends none); `show`
no longer prints header names. The platform write guards a destination
of a stored credential as the rows of a core do (no platform key bound in
that release). Two shell commands seal the secret rows again after a
change of `core.secretsKey` or of the key root. Nothing is written at
upgrade.

**No Section A slug, no `planned:` chip, no proposal**: no
`COMPLIANCE-` backlog item covers this work (checked before this walk).
No tier shift; `reviewed_at` left unchanged. Every sentence added names
"the release after 2.0.0-rc.109" and "not yet released at this walk".
The test codes are on open-pryv.io master (since `784cb817`), each once
as a test title (`[PSSO1]` and `[PSOH1]` also in their `describe` and
file header): `components/api-server/test/system-sso-providers.test.js`,
`system-observability-headers.test.js`,
`system-platform-config-secrets.test.js`,
`components/business/test/unit/platformConfig-sso.test.js`,
`platformConfig-sealedUpdate.test.js`, `platformConfig-secrets.test.js`,
`components/platform/test/unit/Platform-otlp-headers.test.js`; they
joined the rows' `tests:` at this walk (as the first part did), since
the validator resolves codes against open-pryv.io master.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.24 | new paragraph "Sealing again after a change of key; telemetry headers bound to their endpoint" (re-key commands, key file, exit codes, one change path, old ciphertext in snapshots, v2 headers envelope, early secrets from the sealed cache) | `PSECL1`..`PSECL5`, `PSRK1`..`PSRK4`, `PSOH1`, `PSOH3`, `PSECM`, `PSBK4` | none |
| iso-27001 | A.5.17 | new paragraph "Sign-in provider secrets and telemetry headers in the store; re-key tools" (handling, issuer bound to its secret, unreadable row, headers bound, platform guard, re-key, what stays yours) | `PSSO2`..`PSSO5`, `PSOH2`, `PSOH4`, `PSOH5`, `PSDG1`..`PSDG6`, `PSRK1`..`PSRK4` | `sso.providers`, `observability.otlp.headers` |
| iso-27001 | A.8.9 | new paragraph "A core's third-party sign-in, the telemetry headers, the guard on platform rows, re-key tools" (keys, early through the boot cache, the shared boot check, provider routes, headers route and refusals, platform guard, import repair, URL printing, rollback, what stays yours) | `PSSO1`..`PSSO5`, `PSECM`, `PSBK4`, `PSOH2`, `PSOH4`, `PSDG1`..`PSDG6`, `PSCL7`, `PSCL8`, `PSRK1`..`PSRK4` | `sso.enabled`, `sso.landingPageURL`, `sso.callbackBaseURL`, `sso.providers`, `observability.otlp.headers` |
| iso-27001 | A.8.15 | new paragraph "Sign-in providers, telemetry headers, re-key tools" (new audit ids `system.ssoProviders.set` / `.delete`, `system.observability.setHeaders` / `.clearHeaders`, `admin.cli.platformConfig.rekey`, `admin.cli.coreConfig.rekey`; guard fields `leftSecrets`, `notAppliedSecrets`; administrator trail; canaries) | `PSSO3`, `PSSO4`, `PSOH2`, `PSOH4`, `PSDG1`, `PSDG2`, `PSDG5`, `PSRK4`, `PSECL5` | none |
| iso-27001 | A.8.2 | new paragraph "Sign-in providers and telemetry headers" (owner permissions, lockdown of `coreConfig` and `observability`, `gitops`) | `PSSO1`, `PSSO3`, `PSSO5`, `PSOH2` | `sso.providers` |
| hipaa-security | 164.312(a)(2)(iv) | new paragraph "Sign-in client secrets, telemetry headers, re-key tools" | `PSSO2`, `PSSO4`, `PSOH1`, `PSRK1`..`PSRK4`, `PSECL5` | `sso.providers`, `observability.otlp.headers` |
| hipaa-security | 164.312(b) | platform trail paragraph: the new records by fingerprint or count | `PSSO4`, `PSOH4`, `PSRK4`, `PSECL5` | none |
| gdpr | Art.32 | encryption-at-rest bullet: sign-in client secrets and telemetry headers, re-key | `PSSO4`, `PSOH1`, `PSRK2` | none |
| soc2 | CC6.1 | "Credentials at rest": sign-in client secrets bound to their issuer, headers to their endpoint | `PSSO2`, `PSOH1` | none |

Also updated: `docs/pryv-primitives.md` (`encryption-at-rest-secrets`:
new bullet "Sign-in client secrets, telemetry headers, re-key";
`platform-administrators`: new bullet "Sign-in providers, telemetry
headers, the guard on platform rows, re-key").

Walked without change:
- **`iso-27001.A.8.5`, `hipaa-security.164.312(d)`, `soc2.CC6.1`
  sign-in paragraph** (third-party sign-in as an authentication path):
  the sign-in flow, the account linking and the `sso.*` audit records are
  unchanged; only where the settings live changes (A.8.9), and the row is
  refused where the boot would refuse it (still single-core only).
- **`iso-27001.A.8.16`, B.10** (monitoring, emitted surface): the
  telemetry payload is unchanged; only where its credential is sent
  (A.5.17, A.8.24).
- **`soc2.CC6.7`, `hipaa-security.164.312(e)(1)`, `iso-27001.A.8.20`**
  (transmission): the transport to the identity providers and the
  telemetry backend is unchanged; the binding of a credential to its
  issuer or endpoint is stated on A.5.17.
- **`iso-27001.A.8.13`, `hipaa-security.164.308(a)(7)(ii)(A)`** (backup):
  `bin/backup.js` still carries no configuration row; a restore onto
  other keys can now be sealed again from the former key (A.8.24).
- **`soc2.CC6.3`, `iso-27001.A.5.15`**: no new role or permission.

Section B:
- **B.1** (API methods, `/system` administration): new routes `GET
  /system/admin/sso/:coreId/providers` (`config:read`, method
  `system.ssoProviders.get`, not audited), `PUT` / `DELETE
  /system/admin/sso/:coreId/providers/:id` (`coreConfig:write`, the
  methods also ask `coreConfig:security` and a recent second factor;
  `system.ssoProviders.set` / `.delete`), `PUT` / `DELETE
  /system/admin/observability/headers` (`observability:write`, also
  `config:security` at scope platform and a recent second factor;
  `system.observability.setHeaders` / `.clearHeaders`). New error ids:
  `sso-provider-secret-bound` (409), `platform-config-secret-unreadable`
  (409, `data.reason`), `observability-endpoint-unset` (409); the headers
  route also answers `platform-config-key-root-unset` and
  `observability-headers-local` (409). `GET /system/admin/observability`
  gains `headers: { set, count, fingerprint, bound, endpointMatches,
  opensHere, origin }` (`headersSet` kept). `PUT` / `DELETE
  /system/admin/platform-config/:key` gain `clearSecrets` (body, or the
  query on a removal) and the answer fields `clearedSecrets`,
  `notClearedSecrets`, `leftSecrets`, `wouldClearSecrets` /
  `wouldNotApplySecrets` (dry run), with `409
  platform-config-secret-bound` (`data.leftSecrets`); a core-row write
  may answer `wouldNotApplySecrets`. New CLI audit ids
  `admin.cli.platformConfig.rekey` and `admin.cli.coreConfig.rekey`; new
  CLI commands `secrets rekey --old-root-file`, `core secrets rekey
  --old-key-file`, `--dry-run`; `bin/observability.js set-header` bound,
  `show` counts only. The classifier keeps the three new ids
  `admin.cli.*.rekey`, `system.observability.clearHeaders` as `other`.
- **B.4**: no new primitive (`encryption-at-rest-secrets` and
  `platform-administrators` extended).
- **B.10**: emitted surface unchanged.
- **B.11**: walked 2026-12-21, see the B.11 entry "secrets in the
  platform store, second part".
- **B.2, B.3, B.5 to B.9**: none.

Open points of this walk (not row errors, recorded for the maintainers):
1. **Master and worker logs with a client secret or a header at debug
   level** not observed by a test (as for the first part); a manual canary
   on a deployment is planned upstream before the tag. Stated on A.8.15
   (the paragraph of the first part).
2. **A master process with a cached `sso.enabled` row its boot check
   refuses** is not observed by a test (the boot drops it without
   stopping, by design); recorded upstream as unconfirmed.
3. **A former-form telemetry headers row** put back by a writer of the
   store is unbound until its reading is removed (two releases later,
   upstream). Stated on A.8.24 ("headers stored by an earlier release stay
   unbound until set again").

At release:
1. **Release.** Replace "the release after 2.0.0-rc.109" with the tagged
   version (the words may be split by line breaks) and remove "not yet
   released at this walk" from `iso-27001.A.8.24`, `A.5.17`, `A.8.9`,
   `A.8.15`, `A.8.2`, `hipaa-security.164.312(a)(2)(iv)`, `164.312(b)`,
   `gdpr.Art.32`, `soc2.CC6.1` and the two primitive bullets; check the
   tag contains `784cb817` and every code of the table is in the tag's
   test files, run `npm run validate` against the tag's tree and rename
   this heading with the tag and its date.
2. **Developer site.** When dev-site2 publishes the pages named above,
   add `customer-resources/auth-sso.md` and
   `customer-resources/observability.md` to the `docs:` of
   `iso-27001.A.8.9` and A.5.17, and `customer-resources/admin-audit.md`
   is already on A.8.15.
3. **Signing keys and extension options** (the next release, 2.0.0-rc.111
   expected): a later walk of this area adds `oauth.signingKeys` as a
   platform secret and `oauth.extensionOptions`; nothing of them is
   stated here. Done 2026-12-22: walked in the entry "OpenID Connect
   signing keys: one sealed platform row, rotated by the core" (2.0.0-rc.111).
4. **Withdrawn before release.** Remove the sentences, the codes and the
   config keys added above, the two primitive bullets and this block.

**Applied 2026-12-21** (open-pryv.io 2.0.0-rc.110, tag on `ad6e2664`):
step 1 done: the tag contains `784cb817`; "the release after
2.0.0-rc.109" replaced by 2.0.0-rc.110 and "not yet released at this
walk" removed from `iso-27001.A.8.24`, `A.5.17`, `A.8.9`, `A.8.15`,
`A.8.2`, `hipaa-security.164.312(a)(2)(iv)`, `164.312(b)`,
`gdpr.Art.32`, `soc2.CC6.1`, the two primitive bullets and the B.11
entry; every code of the table is in the tag's test files; heading
renamed. Step 2 done 2026-12-21 (dev-site2 published, pages checked on
`origin/main`): `customer-resources/auth-sso.md` and
`customer-resources/observability.md` added to the `docs:` of
`iso-27001.A.8.9` and A.5.17; `admin-audit.md` confirmed already on A.8.15.

### Plugin-internal streams: one rule on every read and write path (open-pryv.io 2.0.0-rc.110, tag on `ad6e2664`, released 2026-12-21; rows walked 2026-12-16)

**Where the work lives.** open-pryv.io master, merge `ad7a32e7` (2026-12-17,
branch `feat/hidden-regions` head `c1581f40`, deleted), held out of
2.0.0-rc.109, to ship in the release after 2.0.0-rc.109 (version name
unconfirmed). Code:
`components/business/src/streams/hiddenRegions.ts` (the table; each plugin
declares its `HIDDEN_REGION` in its constants module), the read paths
(`events.get` scrub and expansion, `events.getOne`, `streams.get`,
attachments, previews, HF, deletion records, `NotificationEngine`), the
write paths (`streams.create` / `update` / `delete`, `events.create` /
`update`), the grant guard of `accesses.create` / `update` / `checkApp` and
of the CMC offer and scope validators. Public evidence: CHANGELOG-v2
`## Unreleased` "Plugin-internal streams: one rule on every read and write
path"; `AGENTS.md` "Plugin-internal streams: one table of hidden regions".
Developer site: dev-site2 branch `docs/hidden-regions` (unmerged and
unpublished at this walk): `guides/cross-account-messaging.md` "Streams
reserved by the plugin", `guides/account-delegation.md` "The internal
streams of account delegation", the reference of `streams.*`,
`accesses.create` / `update` / `checkApp`, attachments, previews and HF
series, the change log section "Release after 2.0.0-rc.109".

What changes for the implementer: the internal streams of cross-account
messaging and account delegation (`:_cmc:_internal…`,
`:_delegation:_internal…`) are kept out of every read and every write by
one rule, for every access, the personal one included, whether account
delegation is turned on or off. Reads: never listed nor returned
(`events.get` in every query form, `events.getOne`, `streams.get` and its
`parentId`, change notifications) `[HDN3]`..`[HDND]`, `[HDNF]`,
`[HDNL]`; attachments, previews and series answer `404 unknown-resource`
as for a missing event `[HDNA]`, `[PVX3]`, `[HFX3]`; deletion records are
not listed where they keep their streams (`keep-everything`), still listed
by id and time in the other modes `[HDND]`, `[HDNM]`. Grants: a permission
on these streams is refused on `accesses.create` / `update` / `checkApp`
(`cmc-protected-stream-grant`, new `delegation-protected-stream-grant`) and
in consent offers and scope changes; a stored one reads nothing `[HDN5]`,
`[HDN6]`, `[HDN8]`, `[HDNE]`, `[VC11]`. Writes: where a plugin's own
refusal already applied it is unchanged (`cmc-reserved-stream`,
`cmc-reserved-stream-undeletable`, `delegation-reserved-stream` while
delegation is on); any other `streams.update` / `streams.delete` answers
`unknown-resource`, a `streams.create` under one or a move into one
`unknown-referenced-resource`, as for a missing stream; the namespace root
holding a region is not moved, trashed nor deleted (`403`); event writes are
refused with `cmc-protected-event-write` / `delegation-reserved-stream`
before any existence check `[HDNJ]`, `[HDNO]`, `[HDNK]`, `[HDNP]`,
`[CNRP2]`, `[CNRP3]`, `[CNRP6]`, `[CNRP7]`. The one exception: the consent
link's own access reads its offer and writes its answer into its own
responses stream. Up to 2.0.0-rc.109 a personal token could rename these
streams and, with delegation turned off, read the delegation events by id,
delete the streams or write events there; an app or shared access with a
stored grant inside a region read through it.

**Named-only regions (shared secrets, emails), open-pryv.io master merge
`3711779a` (2026-12-17), same release.** The shared-secrets namespace and
the emails container are folded into the same table as named-only regions
(CHANGELOG-v2 `## Unreleased` "Shared secrets and the emails container: one
rule on every read path"): never in a wildcard read; an app or shared access
reaches only its own shared-secret substream and nothing of the emails
container, on every read path. New: the emails container is no longer listed
to such an access and its `parentId` answers `403`; a stream id of another
access's shared secrets is refused whether it exists or not; a local-prefixed
spelling answers as the plain one; anything below the emails container is
withheld whatever the permissions. An app naming `:_emails:` in `events.get`
still gets an empty list. Rows extended: `iso-27001.A.8.3`,
`hipaa-security.164.312(a)(1)` (one sentence each), the `shared-secrets`
primitive ("Per-access isolation"). Tests `[NMR1]`..`[NMRG]`, in the prose
only, as above. Code pointer unchanged. Developer site: dev-site2 `main`
(unpublished at this walk): `guides/email-verification.md` "Reading the
status back", the reference of `streams.get` `parentId` and `events.get`
`streams`, the change log bullet.

**No Section A slug, no `planned:` chip, no proposal**, no tier shift;
`reviewed_at` left unchanged. Prose only at this walk: the test codes are
on the branch, not on master, so they are cited in the prose and join the
rows' `tests:` at the release (as for the rc.92 block above).

| Scope | Ref | What changed |
|---|---|---|
| iso-27001 | A.8.3 | "Writes on an event the access cannot read": new sentences on the hidden regions (every read path, grants refused and stored ones void, no write, the consent link exception) |
| iso-27001 | A.5.15 | delegation namespace sentence: the internal subtree hidden from every read and write, on or off, never grantable; pointer to A.8.3 |
| hipaa-security | 164.312(a)(1) | "Writes on an event the access cannot read": same sentence as A.8.3, shorter; delegation namespace sentence |
| gdpr | Art.32 | delegation namespace sentence |
| soc2 | CC6.1 | delegation namespace sentence |

Also updated: `context/delegation-model.md` (namespace guard posture: a
hidden region, active or not; "no `delegation/*`-typed event may be written
by any token" now holds whatever `delegation:active` for the internal
subtree), `context/webhooks-signal-only.md` and `docs/pryv-primitives.md`
(`webhooks`: the notification engine drops a scoped signal naming such a
stream, `[HDNF]`), the rc.92 block above (Change 2 pointer).

Walked without change:
- **DSAR completeness rows** (`gdpr.Art.15`, `gdpr.Art.20`): the
  plugin-internal records were never in an API export and still are not;
  no row names the exclusion. Left to the matrix owner whether one line
  should say so.
- **`soc2.CC6.3`**: its role-based access prose does not name the plugin
  namespaces; the change is stated on CC6.1.
- **`context/cmc-consent-primitives.md`**: "`*` never reaches the inbox
  nor the internal subtree" still holds.

Section B:
- **B.1**: no new or renamed method; one new error id,
  `delegation-protected-stream-grant` (403, `accesses.create` / `update` /
  `checkApp`), stated on the rows and here.
- **B.2 to B.11**: none (no config key, no audit method, no engine).

At release:
1. **Merge.** Done 2026-12-17: master merge `ad7a32e7` recorded above; the
   merge brought only the rc.109 release notes, the platform-store secrets
   follow-ups and an rqlited start fix, none of which changes this contract.
2. **Release.** Replace "the release after 2.0.0-rc.109" with the tagged
   version (the words may be split by line breaks) and remove "not yet
   released at this walk" / "at this note's update" from
   `iso-27001.A.8.3`, `A.5.15`, `hipaa-security.164.312(a)(1)` (two
   places), `gdpr.Art.32`, `soc2.CC6.1`, the two context notes, the
   `webhooks` primitive bullet, the `shared-secrets` primitive bullet and
   the rc.92 block pointer; add the codes cited in the prose to the rows'
   `tests:` (`HDN3`..`HDNP`, `PVX3`, `HFX3`, `VC11`, and `NMR1`..`NMRG` on
   `iso-27001.A.8.3` and `hipaa-security.164.312(a)(1)`); check every code is in the tag's test files, run
   `npm run validate` against the tag's tree and rename this heading with
   the tag and its date.
3. **Developer site.** When dev-site2 publishes the pages named above, add
   `guides/account-delegation.md` and `guides/cross-account-messaging.md`
   to the `docs:` of `iso-27001.A.8.3` and A.5.15 where relevant.
4. **Withdrawn before release.** Remove the sentences and this block.

**Applied 2026-12-21** (open-pryv.io 2.0.0-rc.110, tag on `ad6e2664`):
step 2 done: the tag contains `ad7a32e7` and `3711779a`; "the release
after 2.0.0-rc.109" replaced by 2.0.0-rc.110 and "not yet released at
this walk" / "at this note's update" removed from `iso-27001.A.8.3` (two
places), `A.5.15`, `hipaa-security.164.312(a)(1)` (two places),
`gdpr.Art.32`, `soc2.CC6.1`, `context/delegation-model.md`,
`context/webhooks-signal-only.md`, the `webhooks` and `shared-secrets`
primitive bullets and the rc.92 block pointer; the codes cited in the
prose joined the rows' `tests:` (`iso-27001.A.8.3`: `HDN3`..`HDNK`,
`HDNO`, `HDNP`, `PVX3`, `HFX3`, `VC11`, `NMR1`..`NMRG`;
`hipaa-security.164.312(a)(1)`: the same without `VC11`, which its prose
does not cite; `gdpr.Art.32` and `soc2.CC6.1`: `HDN5`, `HDN9`, `HDNE`,
`HDNP`; `A.5.15` cites none), each found in the tag's test files
(`components/api-server/test/hidden-regions.test.js` among others);
heading renamed. Step 3 done 2026-12-21 (dev-site2 published, pages
checked on `origin/main`): `guides/account-delegation.md` and
`guides/cross-account-messaging.md` added to the `docs:` of
`iso-27001.A.8.3`; `guides/account-delegation.md` alone on A.5.15, the
delegation row (the messaging guide does not concern it).

### OAuth launch context; group-account member accesses bounded by the patient's grant as it stands (open-pryv.io 2.0.0-rc.110, released 2026-12-21; rows walked 2026-12-21)

**Where the work lives.** open-pryv.io 2.0.0-rc.110. Code:
`components/oauth2/src/launchState.ts` (the sealed launch block, the
burn), `components/oauth2/src/extension.ts` (the optional `verifyLaunch`
hook), `components/oauth2/src/routes/authorize.ts`, `routes/offer.ts`,
`routes/accept.ts` (verification, subject binding, one consent per launch),
`components/cmc/src/grantBound.ts` and `handleMemberAccess.ts` (the bound
of a member access read on the patient's core through the grant),
`components/cmc/src/validators.ts` (an offer holding a `none` mask refused
at write). Public evidence: CHANGELOG-v2 2.0.0-rc.110 "OAuth: launch context
on an authorization (registry clients)" and "Group accounts: a member access
follows the patient's consent as it stands", the operator notice of that
release; `docs/oauth2.md` § 1c "Launch context", § 1d (`reason` values), § 5
and § 7; `components/oauth2/IMPLEMENTERS-GUIDE.md`; `components/cmc/README.md`
"Group accounts". Developer site: `customer-resources/auth-oauth2.md` (launch
context) and `guides/group-accounts.md` on dev-site2 `main`.

What changes for the implementer: a registry client may carry a `launch`
value at `/oauth2/authorize` that your OAuth extension verifies
(`verifyLaunch`); the extension may bind it to one account (salted digest of
the account id, or a name of the account's address), the launch serves one
consent, its context is recorded on the sessions by the server and answered
to the personal access only, and the consent audit rows carry a launch id.
Without the hook nothing changes. A member access of a group account is
bounded by the patient's consent grant as it stands (read live on the
patient's core), not by the offer as first accepted: a stream the patient
added later may be asked, an ask beyond the grant fails the trigger instead
of a `400` at write; an offer holding a `none` mask is refused at write.

**No Section A slug, no `planned:` chip, no proposal**: no backlog item
covers this work. No tier shift; `reviewed_at` left unchanged. Released at
the walk: every code below is in the 2.0.0-rc.110 tag's test files
(`components/api-server/test/oauth2-launch.test.js`,
`components/oauth2/test/launch.test.js`,
`components/api-server/test/cmc-group-accounts.test.js`,
`components/cmc/test/grantBound.test.js`, `validators.test.js`).

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| gdpr | Art.7 | new paragraph "A consent tied to the context an app was started from"; group accounts: the member access within the grant as it stands, the `none` mask refused at write | `OLNC6`, `OLNC7`, `OLNC8`, `OLNC15`, `OLNC16`, `OLNC23`, `GAB1`, `GAB2`, `VRNM1` | none |
| gdpr | Art.32 | delegated-app bullet: the launch context sealed in the signed state, bound to one account | `OLNC5`, `OLNC7` | none |
| hipaa-security | 164.312(a)(1) | new paragraph "Launch context of an authorization" (binding, one consent, server-owned record, what stays yours); member accesses: the bound read on the patient's core at each ask, the `none` mask | `OLNC5`, `OLNC7`, `OLNC8`, `OLNC9`, `OLNC15`, `OLNC16`, `OLNC20`, `OLNC23`, `OLNC25`, `OLNC27`, `GAB1`, `GAB2`, `GAB3`, `GAB6`, `HMA05`, `VRNM1` | none |
| hipaa-security | 164.312(b) | new paragraph "Launch contexts" (fields and refusal reasons) | `OLNC18` | none |
| iso-27001 | A.5.15 | new paragraph "Launch context of an authorization"; member accesses: the bound | `OLNC7`, `OLNC8`, `OLNC15`, `GAB1`, `GAB2`, `GAB3` | none |
| iso-27001 | A.8.15 | the launch fields and reasons in the OAuth2 events paragraph | `OLNC18` | none |

Also updated: `docs/pryv-primitives.md` (`clientData`: `oauth.launch`
server-owned; `CMC`: new bullet "Member accesses bounded by the grant as it
stands"), `context/cmc-consent-primitives.md` (OAuth2 section: the launch
context; group accounts gate: the bound), `context/workforce-access-patterns.md`
(Pattern 3, the bound of the asked permissions).

Walked without change:
- **`soc2.CC6.1`, `soc2.CC6.2`**: no registration flag and no
  configuration key; the hook is the extension's (already trusted code,
  stated on `hipaa-security.164.312(a)(1)` since the registry clients).
- **`iso-27001.A.5.16`, `hipaa-security.164.312(a)(2)(i)`**: no new
  identity; the core recomputes the binding from the signed-in account, the
  extension never learns who signed in; the member stamp is unchanged.
- **`gdpr.Art.5`, `gdpr.Art.25`**: the context is stored in the account and
  in refresh rows of the replicated platform store; what it holds is the
  extension's choice, the advice (no direct identifier beyond what is needed
  back) is on `hipaa-security.164.312(a)(1)` and `gdpr.Art.7`.
- **`hipaa-privacy.164.502(b)`** (minimum necessary): a member access stays
  within the patient's grant; the determination stays yours.

Section B: B.1 (a new request parameter, new `reason` values, the member
mint answering a failed trigger) and B.9 (OAuth2) carry pointers to this
entry; B.2 to B.8, B.10, B.11: none (no method, no event type, no
configuration key).

### Shared-access exchange, `client_credentials` for a client bound to one account, relationship reach (open-pryv.io 2.0.0-rc.111, tag on `064bcd67`, released 2026-12-22; rows walked 2026-12-21)

**Where the work lives.** open-pryv.io master after 2.0.0-rc.110 (merged
2026-12-21), to ship in the next release (version name unconfirmed at this
walk). Code: `components/oauth2/src/grants/access_exchange.ts` (the token
exchange of a shared access), `grants/bound_client_credentials.ts` and the
binding keyspace (`oauth-client-binding/<clientId>` in the platform store,
`components/oauth2/src/storage.ts`), `components/oauth2/src/clientAssertion.ts`
(the `jku` check), `components/oauth2/src/scopeGrammar.ts` (offers on app
scope streams with `relationshipReach`),
`components/business/src/accesses/AccessLogic.ts`, `permissionSet.ts` and
`components/business/src/streams/hiddenRegions.ts` (the `relationshipReach`
feature permission, the anchor region), `components/cmc/src/anchorStreams.ts`,
`features.ts`, `reachIds.ts`, `reachLedger.ts`, `reachRoster.ts`,
`handleReachAccess.ts`, `reachStamp.ts`, `reachSweep.ts`, `reachOff.ts`,
`bin/oauth-client.js` (`--can-exchange-access`, `--access-exchange-ttl`,
`--account-binding`, `bind`, `unbind`, `--allow-feature relationshipReach`).
Public evidence: CHANGELOG-v2 `## Unreleased` "OAuth: client credentials for
a registry client bound to one account", "Relationships: the `reach` feature
(off by default)", "OAuth: registry clients and relationship reach", "OAuth:
exchanging a shared access for a session bound to a resource server";
`docs/oauth2.md` § 1c ("Scope rules the core enforces", "Client credentials
for a client bound to one account"), § 1e ("Exchanging a shared access"),
§ 3b, § 3c, § 5, § 7; `components/oauth2/IMPLEMENTERS-GUIDE.md`;
`components/cmc/README.md` ("Namespace", "Relationship reach") and
`IMPLEMENTERS-GUIDE.md` ("Reference: Relationship reach"). Developer site:
none at this walk.

What changes for the implementer: three access paths, each opened by a flag
on a registry client's registration (vetted fields): a confidential client
with `--can-exchange-access` trades a plain shared access for a read-only
session of one of its resource servers, no wider than the access, lasting at
most its `accessExchangeTTL` (up to 90 days) and ended with the access; a
client with `--account-binding` serves one account (named by `bind`, else the
first that consents) and obtains, by `private_key_jwt` only, five-minute
`client_credentials` sessions holding what that account's grant holds,
usable only through its resource server's token exchange; with
`cmc.reach.enabled` (off by default) on every core concerned and a
relationship whose offer and accept both set `reach`, an access holding
`relationshipReach: allowed` (and, for a registry client, registered with
`--allow-feature relationshipReach`) lists the relationships it anchors and
obtains two-hour read-only accesses on the counterparties within each grant as
it stands (`cmc.reachRoster`, `cmc.reachAccess`). For every client an
assertion naming another key set in `jku` is refused. A registry client's
accesses, and any OAuth session holding the feature, read nothing under
`:_cmc:`. Nothing is written at upgrade; every core of a platform must run the
release before `cmc.reach.enabled` is set on any of them.

**No Section A slug, no `planned:` chip, no proposal**: no backlog item
covers this work (checked before this walk: no chip in the matrix concerns
OAuth or cross-account reach). No tier shift; `reviewed_at` left unchanged.
Every sentence added names "the release after 2.0.0-rc.110" and "not yet
released at this walk". The test codes are on open-pryv.io master, each
once as a test title: `components/api-server/test/oauth2-access-exchange.test.js`,
`oauth2-bound-client-credentials.test.js`, `oauth2-registry-reach.test.js`,
`oauth2-cmc-reach.test.js`, `cmc-reach.test.js`,
`components/oauth2/test/accessExchange.test.js`,
`boundClientCredentials.test.js`, `oauthClientCli.test.js`,
`scopeGrammarReach.test.js`, `components/business/test/unit/accessLogic-reach.test.js`,
`components/cmc/test/features.test.js`, `handleReachAccess.test.js`,
`reachOff.test.js`, `reachRoster.test.js`, `reachStamp.test.js`,
`reachSweep.test.js`; they joined the rows' `tests:` at this walk, since the
validator resolves codes against open-pryv.io master.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| hipaa-security | 164.312(a)(1) | new paragraph "Shared-access exchange, a client bound to one account, relationship reach" (three bullets: who, what the session holds, what ends it, the residual of a moved stream, the anchor rule, the rollout rule) | `OAXE4`, `OAXE5`, `OAXE7`, `OAXE11`, `OAXE12`, `OAXE13`, `OAXE17`, `OAXE18`, `OAXE19`, `OAXE25`, `CCG1`, `CCG2`, `CCG4`, `CCG6`, `CCG8`, `CCG12`, `CCB8`, `RFO5`, `RFO8`, `RFO13`, `RFO13B`, `RRO5`, `RRM5`, `RAS1`, `RAS3`, `RAS6A`, `RST1`, `RST3`, `RST4`, `RST5`, `RST7`, `RSW1A`, `RSW3A`, `RSW4A`, `RSW4B` | `cmc.reach.enabled`, `cmc.reach.sameCoreOnly`, `cmc.reach.maxTtl` |
| hipaa-security | 164.312(a)(2)(i) | new paragraph "Relationship reach": the reach access names the requesting account and the application | `RAS2`, `RST4`, `RAS10` | none |
| hipaa-security | 164.312(b) | new paragraph: the new audit events, where each is written, what they never hold | `OAXE21`, `CCG11`, `CCG1`, `RAS10`, `RRM13` | none |
| hipaa-security | 164.312(d) | new paragraph "A client bound to one account; the `jku` of an assertion" | `CCB1`, `CCB3`, `CCB4`, `CCB5`, `CCG10` | none |
| iso-27001 | A.5.15 | new paragraph: the three paths, pointer to `hipaa-security.164.312(a)(1)` | `OAXE4`, `OAXE11`, `CCG1`, `CCG4`, `RAS1`, `RAS3`, `RST1` | `cmc.reach.enabled` |
| iso-27001 | A.8.15 | the new events in the OAuth2 events paragraph | `OAXE21`, `CCG11`, `RAS10`, `RRM13` | none |
| soc2 | CC6.2 | new paragraph "Three new registration flags, each a vetted field" (bind first or check `show`) | `OAXC1`, `OAXU7`, `CCB1`, `CCB8`, `CCB13`, `RFO4` | none |
| soc2 | CC6.3 | new paragraph "Removal reaches the new access paths" | `OAXE11`, `OAXE12`, `OAXE17`, `OAXE21`, `OAXE24`, `CCG6`, `CCG7`, `CCG8`, `CCB8`, `RSW1A`, `RSW3A`, `RAS6A`, `RSW4A`..`RSW4D`, `RSW6`, `RSW8` | none |
| soc2 | P6.2 | three more disclosure paths recorded | `OAXE21`, `CCG11`, `RAS10` | none |
| gdpr | Art.7 | new paragraph "A consent term for the applications of the requester" (both sides, withdrawn alone, stamped-only children, not handed to the requester) | `RCH1`, `RCH3`, `RCH4`, `RAS2`, `RAS3`, `RAS6A`, `RAS6B`, `RST5`, `RSW1A`, `RFO12`, `RFO12C` | `cmc.reach.enabled` |
| gdpr | Art.25 | by-default item 10: relationship reach off at every level | `RCH1`, `RFO5`, `RAS8A`, `RAS9`, `RAS2` | `cmc.reach.enabled`, `cmc.reach.sameCoreOnly` |
| gdpr | Art.32 | delegated-app bullet: the three paths and the `jku` check | `OAXE4`, `OAXE11`, `CCG4`, `CCB4`, `RAS1`, `RFO8` | none |

Also updated: `docs/pryv-primitives.md` (`CMC`: new bullet "Relationship
reach"; `clientData`: `oauth.lineage` and the `reach-child` stamp),
`context/cmc-consent-primitives.md` (new section "The `reach` term", with
where the authority sits and what Pryv does not promise; OAuth2 section:
lineage and the cross-account namespace).

Walked without change:
- **`soc2.CC6.1`, `iso-27001.A.5.17`**: no new credential kind (a bound
  client has no secret; its key is the registered key set); the `jku` check
  is stated on `hipaa-security.164.312(d)` and `gdpr.Art.32`.
- **`iso-27001.A.5.16`**: the roster ids carry no identity; no new identity
  type.
- **`gdpr.Art.15`, `Art.17`, `Art.20`**: exchanged sessions, bound sessions
  and reach accesses are accesses, deleted with the account; already
  covered.
- **`gdpr.Art.28`, `Art.30`**: the application is named on the reach access
  and in the audit rows listed on the audit rows; the register derivation
  from the audit trail holds.
- **`hipaa-security.164.308(a)(4)(ii)(B)` / `(C)`, `hipaa-privacy.164.502(b)`**:
  authorization stays the person's consent plus the operator's per-client
  flags (stated on `164.312(a)(1)` and `soc2.CC6.2`); the minimum-necessary
  determination stays yours.
- **`iso-27001.A.8.26`, `soc2.CC6.6`**: the counterparty call of a reach
  mint goes through the existing peer-host policy and destination guard; no
  new outbound surface.

Open points of this walk (not row errors, recorded for the maintainers):
1. **Roster ids** are not confidential towards an application that also
   holds the requesting account's personal token, and not stable across an
   erasure and re-creation or an API export restore; stated in
   `context/cmc-consent-primitives.md`, not on rows.
2. **The first consent binds a bound client** (its id is public): stated on
   `soc2.CC6.2` and `hipaa-security.164.312(a)(1)` as yours to handle (bind
   first, or check `show`).
3. **A moved stream** stays in an exchanged session until its next
   exchange, an update of the access or its expiry: stated on
   `hipaa-security.164.312(a)(1)`.

Points 2 and 3 are closed by 2.0.0-rc.112 (tag on `5ab0a1de`): no consent
binds a bound client any more (only the operator's `bind`), and a stream move
or final deletion ends the exchanged sessions; the rows say so (Section A
entry of 2.0.0-rc.112).

At release:
1. **Release.** Replace "the release after 2.0.0-rc.110" with the tagged
   version (the words may be split by line breaks) and remove "not yet
   released at this walk" from `hipaa-security.164.312(a)(1)`,
   `164.312(a)(2)(i)`, `164.312(b)`, `164.312(d)`, `iso-27001.A.5.15`,
   `A.8.15`, `soc2.CC6.2`, `CC6.3`, `P6.2`, `gdpr.Art.7`, `Art.25`,
   `Art.32`, the two primitive bullets (`CMC`, `clientData`) and the two
   places of `context/cmc-consent-primitives.md`; check every code of the
   table is in the tag's test files, run `npm run validate` against the
   tag's tree and rename this heading with the tag and its date.
2. **Developer site.** When dev-site2 publishes pages for these features,
   add them to the `docs:` of `hipaa-security.164.312(a)(1)`,
   `gdpr.Art.7` (already `customer-resources/auth-oauth2.md`) and
   `soc2.CC6.2`.
3. **Withdrawn before release.** Remove the sentences, the codes and the
   config keys added above, the primitive bullets, the context section and
   this block.

**Applied 2026-12-22** (open-pryv.io 2.0.0-rc.111, tag on `064bcd67`):
step 1 done: "the release after 2.0.0-rc.110" replaced by 2.0.0-rc.111
and "not yet released at this walk" removed from
`hipaa-security.164.312(a)(1)`, `164.312(a)(2)(i)`, `164.312(b)`,
`164.312(d)`, `iso-27001.A.5.15`, `A.8.15`, `soc2.CC6.2`, `CC6.3`,
`P6.2`, `gdpr.Art.7`, `Art.25`, `Art.32`, the two primitive bullets
(`CMC` "Relationship reach", `clientData` `oauth.lineage` and the
`reach-child` stamp) and the two places of
`context/cmc-consent-primitives.md`; every code of the table (with
`RSW4C` of the `RSW4A`..`RSW4D` range) is in the tag's test files as a
test title; `npm run validate` clean; heading renamed. Step 2 done the
same day: the developer site pages (`customer-resources/auth-oauth2.md`
§ "Exchanging a shared access", "Client credentials for a client bound to
one account", "Registry clients and relationship reach";
`guides/cross-account-messaging.md` § "Relationship reach") are in the
`docs:` of `hipaa-security.164.312(a)(1)` and `gdpr.Art.7`;
`soc2.CC6.2` already cites `customer-resources/auth-oauth2.md`.

### Key root: a declared change of the key root, core by core (open-pryv.io 2.0.0-rc.111, tag on `064bcd67`, released 2026-12-22; rows walked 2026-12-22)

**Where the work lives.** open-pryv.io master: `b44a596c` (the declared
change), `5e6043ee` (history kept, previous root closed after `finish`,
forced abort), `bb23bc00` and `4047d1c0` (writes refused while declared,
former-root boot cache dropped at start, local secret fingerprint under the
row's key), `97c79325` (two cores started by `bin/master.js`), `d109e8e3`
(the OpenID Connect signing-key acts refused while declared); shipped in
2.0.0-rc.111 (tag on `064bcd67`, released 2026-12-22). The account transfer
stays out of that release: the transfer-link re-send built with this work
(the transfer records mailed again under the link key in effect, the
`key-root/links/<coreId>` rows, tests `[KRLR]`, `[KRLS]`) is not in the tag
and is stated on no row; it is walked with the account transfer when that
ships. Code: `components/business/src/keys/keyRootGuard.ts`
(`declareKeyRootChange`, `settleKeyRootChange`, `keyRootChangeState`,
`keyRootChangeDeclared`, the start and tool refusals),
`components/business/src/keys/keyRoot.ts`
(`readKeyRootPreviousForPlatformRows`), `components/business/src/keys/keyStatus.ts`,
`bin/keys.js` (`change-root`, `pin --from-previous-root`),
`components/business/src/platformConfig/secrets.ts` (`openingKeys`,
`openWithAny`, `localSecretView`), `bootCache.ts` (`dropCacheOfFormerRoot`),
`components/business/src/observability/otlpHeaders.ts` (`headersKeys`),
`bin/access-tokens.js` and `bin/platform-config.js`
(`--from-key-root-previous`), `bin/observability.js` (`set-header --force`),
`components/api-server/src/methods/systemPlatformConfig.ts` and
`systemAdminOps.ts` (the 409 and `force`),
`components/audit/src/apiMethods/adminOps.ts` (`admin.cli.keyRoot.change`,
`admin.cli.observability.headersForced`). Public evidence: CHANGELOG-v2
`## 2.0.0-rc.111` "Key root: a declared change of the key root, core by
core", CHANGELOG-v2-back, `INSTALL.md` "Changing the key root",
`SINGLE-TO-MULTIPLE.md`. Developer site: dev-site2 `main` `804fe7a`
(unpublished at this walk): `customer-resources/administrators.md` "Changing
the key root" and the `bin/keys.js` / `auth.keyRootPrevious` bullets, the
change log.

What changes for the implementer: `auth.keyRoot` can be changed without
stopping the platform, through `bin/keys.js change-root begin | status |
finish | abort`. Stored tokens, platform secrets, telemetry credentials and
the ephemeral keys move to the new root; the pinned TOTP, transfer-identity
and erasure-ledger keys stay those of the former root, and every core under
the new root needs them, for good. While a change is declared, platform
secret and telemetry header writes are refused unless forced. Nothing to do
unless changing the root.

**No Section A slug, no `planned:` chip, no proposal**, no tier shift;
`reviewed_at` left unchanged. The walk was made after the release: the codes
joined the rows' `tests:` at once, each found in the tag's test files
(`components/business/test/unit/keys-keyRootChange.test.js`,
`platformConfig-bootCache.test.js`, `platformConfig-sealedUpdate.test.js`,
`components/api-server/test/keys-root-change-seq.test.js`,
`keys-root-change-2core-seq.test.js`, `key-root-seq.test.js`,
`system-platform-config-secrets.test.js`,
`system-observability-headers.test.js`). `[KRC3d]` (lowercase suffix) is not
cited.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.24 | new bullet "A declared change of the root, core by core" in "The key root apart from the admin key" (the two-value row, the refusals of `begin` / `finish` / `abort`, what moves and how, reads under both roots then under the new one only, writes refused while declared, the pins kept for good, two cores, a restore across the change); the "not changeable" bullet and the previous-root bullet point to it | `KRC2`, `KRC4`, `KRC5`, `KRC6`, `KRC7`, `KRCO`, `KRCR`, `KRCW`, `KRCX`, `PCB23`, `KRBC1`, `KRBC2`, `KRSU1`, `KROH1`, `KROH2`, `KRWR1`..`KRWR4`, `KROB1`, `KRCA1`, `KRCA2`, `KRCA3`, `KRCA5`, `KRCA6`, `KRCA7`, `KRCA9`, `KRBK` | none |
| iso-27001 | A.8.15 | the steps of a change in the platform trail (`admin.cli.keyRoot.change`, planned before, exit codes 3 and 4), forced writes recorded (`force`, `keyRootChangeDeclared`, `admin.cli.observability.headersForced`) | `KRCA1`, `KRCA7`, `KRCA8`, `KRWR1`..`KRWR4` | none |
| iso-27001 | A.5.17 | key inventory: both roots during a change, `auth.keyRootPrevious` removed after `finish`, the former root archived with the backups made under it, the pins for good, `pin --from-previous-root`, `status --pin-file` | `KRC4`, `KRCA6` | none |
| hipaa-security | 164.312(a)(2)(iv) | "The key root": the root can be changed; what is sealed again and when; TOTP secrets and transfer identities stay under the pinned keys | `KRC5`, `KRC6`, `KRC7`, `KRCO`, `KRSU1`, `KRCA1`, `KRCA2`, `KRCA5`, `KRBK` | none |
| gdpr | Art.17 | erasure ledger: the pinned ledger key survives a change of root; a restore across the change is still checked | `KRC4`, `KRCA2`, `KRBK` | none |
| gdpr | Art.32 | tokens at rest: the root can be changed; a core under the new root refuses to start without the pins rather than losing TOTP or erasure matches silently | `KRC4`, `KRCA2`, `KRCA9` | none |

Also updated: `docs/pryv-primitives.md` (`encryption-at-rest-secrets`, the
key root bullet: changeable from 2.0.0-rc.111).

Walked without change:
- **`iso-27001.A.8.9`**: the `key-root` setup check states a declared change
  (a `warn`); the row already cites the check, nothing it states changes.
- **`iso-27001.A.8.5`**, **`A.8.2`**: tokens at rest and the admin key
  rotation are unchanged; the re-key at a core's switch is stated on A.8.24.

Section B:
- **B.11**: no new config key (`auth.keyRootPrevious` came with
  2.0.0-rc.110; it is now read during a change); the `key-root/check` row
  gains `change` and `changed` (still version 1); no new row kind.
- **B.1**: no new API method; `PUT /system/admin/platform-config/<key>` and
  `PUT /system/admin/observability/headers` gain a `force` body parameter and
  the `409 platform-config-key-root-change-declared` refusal; new
  platform-trail acts `admin.cli.keyRoot.change` and
  `admin.cli.observability.headersForced`.

At release (DONE 2026-12-22, the walk being made after it):
1. **Release.** Done: 2.0.0-rc.111 named in every sentence; the tag contains
   the commits above; every code above is in the tag's test files.
2. **Developer site.** Done 2026-12-22: published (pryv.github.io `51cfa4fe`),
   https://pryv.github.io/customer-resources/administrators/#changing-the-key-root
   is live; `customer-resources/administrators.md` is in the `docs:` of
   `iso-27001.A.8.24`, `A.5.17` and `gdpr.Art.32`, and
   `administrators.md#changing-the-key-root` was added to
   `hipaa-security.164.312(a)(2)(iv)` (its detail now names the erasure ledger,
   not transfer identities, as kept under the pinned keys).
3. **Account transfer.** When the account transfer ships, walk the
   transfer-link re-send (`[KRLR]`, `[KRLS]`) with it.

### Query strings: array parameters up to 1000 values, a query beyond the limits refused (open-pryv.io 2.0.0-rc.111, tag on `064bcd67`, released 2026-12-22; rows walked 2026-12-22)

**Where the work lives.** open-pryv.io master `42ea8e14`, shipped in
2.0.0-rc.111. Code: `components/middleware/src/queryParser.ts` (qs with
`parameterLimit` and `arrayLimit` 1000, `throwOnLimitExceeded`; the error
carried to `refuseInvalidQuery`), installed in the API, HFS and previews
servers. Public evidence: CHANGELOG-v2 `## 2.0.0-rc.111` "Query strings:
array parameters beyond 20 values". Developer site: dev-site2 `main`
`804fe7a` (unpublished at this walk): the change log, the reference ("Call
with HTTP", `events.get` `streams`, `invalid-request-structure`).

What changes for the implementer: a GET with more than 20 values of an array
parameter works again (up to 1000); a query string of more than 1000
parameters, or with an array index of 1000 or more, is refused with `400
invalid-request-structure` (it was cut silently).

**No Section A slug, no chip**, no tier shift. Only one row states input
handling of query strings: `iso-27001.A.8.26` (the `[QPR2]` sentence). The
array-limit fix itself (`[QPR4]`, `[QPR5]`, `[QAL1]`, `[QAL2]`) is a
functional fix and is cited nowhere.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.26 | query strings parsed within stated bounds (1000 parameters, index below 1000), beyond refused instead of cut | `QPR6`, `QPR7`, `QPR8`, `QAL3`, `QAL4` | none |

Walked without change: **`soc2.CC6.6`**, **`iso-27001.A.8.20`**: no new
network surface. Section B: none.

At release (DONE 2026-12-22, the walk being made after it): the codes are in
the tag's test files (`components/middleware/test/unit/queryParser.test.js`,
`components/api-server/test/events.get-streams-query.test.js`); no
developer-site page to add to `docs:` (the reference pages are not
`docs:` paths).

### OpenID Connect signing keys: one sealed platform row, rotated by the core; the OAuth extension's options in the store (open-pryv.io 2.0.0-rc.111, tag on `064bcd67`, released 2026-12-22; rows walked 2026-12-22)

**Where the work lives.** open-pryv.io master: `a8a1b02a` (the signing keys
as one platform row, the extension's options in the store), `98adb713`
(review fixes), `d109e8e3` (the acts refused while a change of the key root
is declared); all three in the tag. Code:
`components/oauth2/src/signingKeys.ts` (`signingKeysProblems`,
`parseSigningKey`, `publicThumbprint`),
`components/business/src/platformConfig/signingKeysRow.ts` (the acts, their
waits, `coresBehind`, the public views),
`components/business/src/platformConfig/schema.ts` (`oauth.signingKeys`,
`oauth.extensionOptions`), `components/api-server/src/methods/systemAdminOauthKeys.ts`
and `routes/systemRoutes/oauthSigningKeys.ts`,
`components/api-server/src/methods/systemPlatformConfig.ts` (the generic PUT
refused), `components/audit/src/apiMethods/oauthSigningKeys.ts`,
`components/platform/src/Platform.ts` (core-info `features`),
`bin/platform-config.js signing-keys`. Public evidence: CHANGELOG-v2
`## 2.0.0-rc.111` "OpenID Connect signing keys: one set per platform,
rotated by the core; the OAuth extension's options in the store" and its
operator notices, CHANGELOG-v2-back, `docs/oauth2.md` ("One set of signing
keys per platform (the platform store)", `extensionOptions`),
`config/lockdown-profiles/gitops.yml`. Developer site: dev-site2 `main`
`1d43dc1`, published (pryv.github.io `51cfa4fe`):
`customer-resources/platform-configuration.md` ("OpenID Connect signing
keys: one set per platform", "The OAuth extension's options"), the
administration reference ("OpenID Connect signing keys"), the change log.

What changes for the implementer: the id-token signing keys can be held once
for the platform, sealed under the key root, generated on a core (no route
takes a private key) and rotated by acts whose waits the core enforces; the
first stored key turns OpenID Connect on on every core that applies the row.
A platform without signing keys is unchanged until one is generated; a core
that keeps its own file keys pins the key. The OAuth extension's options can
be a sealed platform row applied at the next start of the workers.

**No Section A slug, no `planned:` chip, no proposal**: no `COMPLIANCE-`
backlog item covers this work (checked at this walk: the two `COMPLIANCE-`
files left are end-to-end encryption and modern MFA methods), no tier shift;
`reviewed_at` left unchanged. The walk was made after the release: every code
below is a test title in the tag
(`components/oauth2/test/signingKeysProblems.test.js`,
`components/business/test/unit/platformConfig-signingKeys.test.js`,
`components/api-server/test/system-oauth-signing-keys.test.js`;
`[PSCL5]`, `[PSRW7]` in `system-platform-config-secrets.test.js`).

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.24 | new paragraph "OpenID Connect signing keys generated on the core, rotated by acts; the OAuth extension's options sealed" (RSA-3072 generated on a core, sealed under the key root, kid and thumbprint only, list checks, a row not applied, one JWK Set for every core, the waits, `force`, refused while a key-root change is declared, moved by `secrets rekey`, extension options bounded, what stays yours) | `PSSK1`, `PSSK1A`, `PSSK2`, `PSSK3`, `PSSK5`, `PSSK6`, `PSSK8`..`PSSK12`, `PSKR1`, `PSKR2`, `PSXO1` | `oauth.signingKeys`, `oauth.extensionOptions` |
| iso-27001 | A.5.17 | correction: "the OpenID Connect signing keys live in the YAML configuration, never in the platform DB" true up to 2.0.0-rc.110 only; new paragraph "OpenID Connect signing keys and the OAuth extension's options in the store" (generated rather than handled, no route takes one, acts owner only, adopt from the shell, canary, extension options write-only) | `PSSK4`, `PSSK6`, `PSSK7`, `PSSK10`, `PSSK12`, `PSXO2`, `PSXO3` | `oauth.extensionOptions` (`oauth.signingKeys` already listed) |
| iso-27001 | A.8.9 | new paragraph "OpenID Connect signing keys and the OAuth extension's options" (two platform secret keys, live vs next start, the generic PUT refused, the status view and cores behind, a row not applied, pins, `gitops`, core-info `features`, what stays yours) | `PSSK2`, `PSSK4`, `PSSK7`..`PSSK10`, `PSXO1`, `PSXO2` | `oauth.signingKeys`, `oauth.extensionOptions` |
| iso-27001 | A.8.15 | new paragraph "OpenID Connect signing keys" (audit ids `system.oauthSigningKeys.*`, `force`, `overridden`, `keyRootChangeDeclared`, platform-trail acts `admin.cli.oauthSigningKeys.*`, `keys.before` on the generic removal, the shell's `set --secret` / `unset`, extension options by fingerprint) | `PSSK6`, `PSSK7`, `PSKR1`, `PSCL5`, `PSXO3` | none |
| iso-27001 | A.8.2 | new paragraph "OpenID Connect signing keys and the OAuth extension's options" (permissions of the acts, refusals, no new permission or role, `gitops`, the shell not bound by lockdown) | `PSSK4`, `PSXO2` | `oauth.signingKeys`, `oauth.extensionOptions` |
| hipaa-security | 164.312(a)(2)(iv) | new paragraph "OpenID Connect signing keys and the OAuth extension's options" (encrypted platform rows, never returned, canary; not ePHI) | `PSSK6`, `PSSK10`, `PSXO3` | `oauth.signingKeys`, `oauth.extensionOptions` |
| hipaa-security | 164.312(b) | platform trail paragraph: the signing-key acts by kid and thumbprint, `force` | `PSSK6`, `PSSK7`, `PSKR1` | none |
| hipaa-security | 164.312(d) | correction: "per core, YAML only" now "per core in the YAML files, or one sealed platform row"; new paragraph "One set of id-token signing keys for the platform" (one JWK Set, the waits a relying party relies on, `force` for a compromised key, a pinned core) | `PSSK2`, `PSSK3`, `PSSK5`, `PSSK11` | none (`oauth.signingKeys` already listed) |
| gdpr | Art.32 | encryption-at-rest bullet: the signing keys and the extension's options | `PSSK6`, `PSXO3` | none |
| soc2 | CC6.1 | "Credentials at rest": the signing keys as one sealed row, acts owner only with enforced waits | `PSSK3`, `PSSK4`, `PSSK6` | none |

`docs:` added: `customer-resources/platform-configuration.md#openid-connect-signing-keys-one-set-per-platform`
on `iso-27001.A.8.24`, `A.8.9` and `hipaa-security.164.312(d)`;
`customer-resources/platform-configuration.md#the-oauth-extensions-options`
on `iso-27001.A.8.9`.

Also updated: `docs/pryv-primitives.md` (`encryption-at-rest-secrets`: new
bullet "OpenID Connect signing keys, the OAuth extension's options";
`platform-administrators`: new bullet "OpenID Connect signing keys").

Walked without change:
- **`iso-27001.A.5.16`**: the id token's `sub` and its signing with a key of
  `oauth.signingKeys` are unchanged; only where the keys live changes.
- **`soc2.CC6.1` OAuth2 surface paragraph** ("id tokens when
  `oauth.signingKeys` lists a key"): still true; the row's "Credentials at
  rest" paragraph carries the new form.
- **`iso-27001.A.8.20`, `soc2.CC6.7`**: no new network surface (the JWK Set
  and discovery routes are those of 2.0.0-rc.69).
- **`iso-27001.A.8.13`, `hipaa-security.164.308(a)(7)(ii)(A)`** (backup):
  `bin/backup.js` carries no configuration row, as before; the row travels
  sealed in the configuration export.

Section B:
- **B.1**: new routes and audit ids, see the B.1 entry "OpenID Connect
  signing keys".
- **B.9**: see the B.9 entry of the same name.
- **B.11**: see the B.11 entry of the same name.
- **B.4**: no new primitive (`encryption-at-rest-secrets` and
  `platform-administrators` extended).
- **B.10**: emitted surface unchanged.

Open points of this walk (not row errors, recorded for the maintainers):
1. **The portal wizard.** The CHANGELOG-v2 operator notice of 2.0.0-rc.111
   names "the portal" among the ways to rotate; the developer site says the
   portal served by that release (0.15.0) has no wizard yet, a later portal
   release brings it. No row states a portal wizard. 2.0.0-rc.112 serves
   portal 0.16.0 by default, which has the signing keys wizard; still no
   row states it (a portal feature, not a guarantee of the core).
2. **The generic `DELETE` of the row** stays possible (it turns OpenID
   Connect off where the row applied); it is owner only with a second
   factor and recorded with the kids removed. Stated on A.8.15 only.

At release (DONE 2026-12-22, the walk being made after it): 2.0.0-rc.111
named in every sentence; the tag contains `a8a1b02a`, `98adb713`,
`d109e8e3`; every code above is in the tag's test files; the developer-site
pages were published before the walk (dev-site2 `1d43dc1`, pryv.github.io
`51cfa4fe`) and are in the `docs:` above.

### Swiss revised FADP: article numbering checked against SR 235.1 (rows walked 2026-12-23)

Reported by an implementer: several `swiss-nlpd` rows carried article
numbers of the former FADP or of GDPR. Every row was checked against the
official text of SR 235.1, status 2023-09-01
(<https://www.fedlex.admin.ch/eli/cc/2022/491/en>, German and French
authentic versions alongside). The consolidation in force (status
2025-07-07; an intermediate one has status 2025-04-01) differs, for the
cited articles, only by Art. 24 para. 5bis (in force 2025-04-01: the
FDPIC may forward a breach notification to the Federal Office for
Cybersecurity with the controller's consent), now in the `Art.24` text.
No code change, no chip, no tier shift on the rows that only moved.

| Former ref | Now | Official title (context in brackets) | What happened |
|---|---|---|---|
| Art.34 | Art.16 | Principles (cross-border disclosure) | renumbered; evidence, tests and config keys kept; the former Art.16 cross-link row merged into it |
| Art.16 (cross-link) | Art.16 | same | removed, merged into the row above |
| Art.35 | Art.17 | Exceptions (cross-border disclosure) | renumbered; `transfer_exception` examples now `art_17_*` |
| Art.17 | Art.20 | Exceptions from the duty to provide information and restrictions | renumbered; suggested key now `art20_basis` |
| Art.18 | Art.19 | Duty to provide information when collecting personal data | merged into Art.19 paras. 3-5 (Art.18 of the Act is publication in electronic form) |
| Art.23 | Art.7 | Data protection by design and data protection by default | "by default" content merged into Art.7 para. 3 |
| Art.23 | Art.23 | Consultation of the FDPIC | row reworked to the article's subject (was facilitated / medium / primitive, now out-of-scope, as `gdpr.Art.36`) |
| Art.15 | Art.24 | Notifications of data security breaches | processor-to-controller content merged into Art.24 para. 3 |
| Art.15 | Art.15 | Duties of the representative | row reworked to the article's subject |
| Art.30 | Art.31 | Grounds for justification | justification content merged into Art.31 |
| Art.30 | Art.30 | Breaches of personality rights | row reworked to the article's subject (mode storage, now primitive) |
| Art.31 | Art.31 | Grounds for justification | text was limited to sensitive data with grounds not in the Act; now para. 1 and the para. 2 list |
| Art.32 | Art.32 | Legal rights | title and text corrected; mapping (correction, deletion) unchanged |
| Art.29 | Art.29 | Restrictions on the right to data portability | row reworked (was "official registers", out-of-scope; now facilitated / low / storage); public registers noted under Art.2 |
| Art.33 | Art.67 | (untitled; heading of Chapter 9: Conclusion of International Treaties) | renumbered (Art.33 of the Act is joint processing by federal bodies) |

Texts corrected without a renumbering: Art.2 (exclusions, first-instance
administrative proceedings), Art.4 (supervision, exemptions, binding
measures in Art. 49-51), Art.6 (storage limitation is para. 4, not
Art. 32), Art.8 (minimum requirements issued by the Federal Council in
the Data Protection Ordinance), Art.9 (processor conditions), Art.14
(offering goods or services or monitoring condition), Art.12 (the record
exception is Art. 24 of the Data Protection Ordinance: fewer than 250
employees, unless sensitive data on a large scale or high-risk
profiling), Art.21, Art.24 (paras. 3, 5, 5bis), Art.25 (the para. 2
list), Art.26, Art.28. Titles aligned with the official English titles.

Citations updated: `scopes/iso-27701.yml`, `context/core-affinity-architecture.md`,
`context/cross-border-platformdb-implications.md`,
`context/transfer-basis-convention.md`, `docs/implementer-faq.md`,
`references/swiss-nlpd/source.md`, `scripts/backfill-pryv-effort-saved.js`
and the earlier entries of this file that named `swiss-nlpd.Art.34` (now
`Art.16`).

### `clientData` key for the transfer basis unified on `transfer_basis` (2026-12-23)

Two places suggested `clientData.cross_border_basis` for the legal basis
of a cross-border disclosure, where `context/client-data-conventions.md`,
`context/transfer-basis-convention.md` and the other scopes use
`clientData.transfer_basis`. Renamed in `swiss-nlpd.Art.16` (detail) and
`docs/implementer-faq.md`. Suggested names only (no API field), no tier
or evidence change. The older `transfer_safeguard` string stays named in
the convention note as history.

### `clientData` key for the legal basis unified on `lawful_basis`; HIPAA uses `hipaa_permission` (2026-12-23)

`context/client-data-conventions.md` names the legal-basis key
`clientData.lawful_basis` (used by `gdpr`, `iso-27701` and the docs).
Outliers renamed: `legal_ground` on `swiss-nlpd.Art.31` (2 places) and
`legal_basis` on `diga.A1.1.1` (1) now read `lawful_basis`. On
`hipaa-privacy.164.512` and `hipaa-privacy.164.502(g)` the former
`legal_basis` (2 places) is now `clientData.hipaa_permission`, so a
Privacy Rule permission is not read as a GDPR lawful basis; the
convention note gains a `hipaa_permission` entry saying what it records,
and its `lawful_basis` entry says other regimes reuse that key.
Suggested names only (no API field), no tier or evidence change.

### `auth.keyRoot` mandatory, the TOTP secrets moved to a key of their own, shared accesses limited to their managing access (opt-in), the relationship reach review, account-bound clients bound by the operator (open-pryv.io 2.0.0-rc.112, tag on `5ab0a1de`, released 2026-12-23; rows walked 2026-12-23)

**Where the work lives.** open-pryv.io tag `2.0.0-rc.112` (release commit
`5ab0a1de`, released 2026-12-23; the account transfer stays out of the
release, release branch commit `c75ffc2b`, and is not stated on any row).
Master commits: `cb2b4a21`, `87e9f45b`, `7e369615`, `f90e5f91` (`auth.keyRoot`
mandatory); `9ef4873d`, `e5bfb885`, `68d84ce8`, `ea83dfd3`, merge `452f3fb3`
(the TOTP re-key); merge `033a9c38` (the use-time limit of a shared access,
forced streams through a token exchange, reach anchors at creation, the CMC
loop account list); merge `324da491` (the relationship reach review, the
account binding by the operator, the audience challenge of the previews
server); `9a13c202` (axios); `0c5d53c9` (portal 0.16.0); `92838721`
(the secret views). Code: `components/business/src/keys/keyRoot.ts`,
`keyRootGuard.ts`, `envelopeKeys.ts`, `envelopeRekey.ts`,
`components/business/src/mfa/totpKeys.ts`, `bin/keys.js` (`rekey-envelopes`),
`components/business/src/accesses/managingAccess.ts`, `childClipConfig.ts`,
`reachAnchors.ts`, `AccessLogic.ts`, `scopeAudit.ts`,
`bin/access-scope-audit.js`, `components/cmc/src/reachChildren.ts`,
`handleReachAccess.ts`, `reachSweep.ts`, `reachOff.ts`,
`components/oauth2/src/accountBinding.ts`, `routes/accept.ts`, `offer.ts`,
`clientAssertion.ts`, `clientSecret.ts`, `dpop.ts`,
`components/api-server/src/methods/helpers/oauthSessionReconcile.ts`. Public
evidence: CHANGELOG-v2 `## 2.0.0-rc.112` (operator notices, "BREAKING: a core
without `auth.keyRoot` refuses to start", "Key root: the TOTP secrets moved to
a key of their own without loss", "Accesses: a shared access can be limited to
its managing access when it is used (opt-in in this release)", "Relationship
reach, shared-access exchange and account-bound clients: fixes from an
implementer's review"), CHANGELOG-v2-back, `INSTALL.md` ("The key root",
"Moving the TOTP secrets to a key of their own"), `docs/oauth2.md`. Developer
site (published before this walk, dev-site2 `8d1e40a`, pryv.github.io
`7cfa6e82`): `customer-resources/administrators.md` ("Moving the TOTP secrets
to a key of their own", "Limiting shared accesses to their managing access"),
`customer-resources/auth-oauth2.md` ("Client credentials for a client bound to
one account", "Registry clients and relationship reach"),
`customer-resources/admin-recovery.md`, the change log.

What changes for the implementer: a core without `auth.keyRoot` refuses to
start (BREAKING, announced since 2.0.0-rc.110); the TOTP key is recorded at
the first start and a core whose TOTP key changed without the former one in
the new secret `services.mfa.methods.totp.secretsKeyPrevious` refuses to start,
while `bin/keys.js rekey-envelopes` moves the TOTP secrets to a new key
without re-enrolment; the new per-core setting `accesses.childClip` (`off` by
default in this release, planned to become `enforce`) holds a shared access at
each call to what its app access holds; a client registered with
`--account-binding` is bound by the operator's `bind` only (BREAKING: bind
before upgrading); at most `cmc.reach.maxLivePerGrant` (32) live reach accesses
per relationship on the accepting core; exchanged sessions end at a stream move
or final deletion; client-assertion and DPoP `jti` burnt for as long as they
are accepted.

**No Section A slug, no `planned:` chip, no proposal** covers this work
(checked: the `MFA-MODERN-METHODS` chips are about new methods, not the TOTP
key). No tier shift; `reviewed_at` left unchanged. The walk was made after the
release: every code below is in the tag's test files as a test title (a
`describe` for `CCUT`, `CCVT`, `OFSU`), and joined the rows' `tests:` at once.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.24 | "Checks" bullet (warned up to 2.0.0-rc.111, refused since 2.0.0-rc.112); "mandatory release" bullet now "mandatory since 2.0.0-rc.112" with the tools' refusal; the exposed-root remedy and the pinned-keys sentence point to the TOTP re-key; new bullet "The TOTP secrets moved to a key of their own" | `KRM3`, `KRM4`, `KRE1`..`KRE4`, `KRE6`, `KREA1`..`KREA3`, `KREA5`..`KREA9`, `KRER1`, `KRER2`, `RQOS1` | `services.mfa.methods.totp.secretsKeyPrevious` |
| iso-27001 | A.5.17 | key inventory: `auth.keyRoot` mandatory since 2.0.0-rc.112; `secretsKeyPrevious` one more secret, the TOTP key not edited in place | `KRM1`, `KRE1`, `KREA3` | `services.mfa.methods.totp.secretsKeyPrevious` |
| iso-27001 | A.8.15 | new paragraph: `admin.cli.keys.envelopesRekeyed` (check values and counts only) | `KREA1`, `KREA3` | none |
| iso-27001 | A.8.3 | new paragraph "A shared access limited to its managing access when it is used" (opt-in, what it covers, what is not re-cut, `off` as before, forced streams through an exchange and the reach anchor rule whatever the setting, the audit tool first); developer-site link | `CCV07`, `CCUT`, `CCVT`, `CCU06`, `CCU09`, `CCU13`, `CCU18`..`CCU21`, `CCU23`..`CCU27`, `CCU25B`..`CCU25E`, `CCU30`..`CCU34`, `CCV12`, `ADP3`, `ADR6`, `OAXE30`..`OAXE33`, `OFSU`, `ALRA1`, `RRO9`, `RRO10`, `HSRA1`, `ACCV10E`, `ACCV10F` | `accesses.childClip` |
| hipaa-security | 164.312(a)(2)(iv) | "mandatory since 2.0.0-rc.112" (tools refuse too); the TOTP re-key and its start refusal; developer-site link | `KRM4`, `KRE1`, `KREA1`, `KREA3`, `KRER1` | `services.mfa.methods.totp.secretsKeyPrevious` |
| hipaa-security | 164.312(a)(1) | exchange bullet: the moved-stream residual closed (sessions end at a move or final deletion); bound-client bullet: no consent binds, refresh and codes of the bound account only, the upgrade step; reach bullet: the cap, reach off during a create, expired reach accesses deleted, the anchor rule; new paragraph "A shared access limited to its managing access when it is used" | `AXM1`, `AXM2`, `AXM6`, `AXM7`, `ABND1`, `ABND2`, `ABND5`..`ABND7`, `ABND9`, `RCAP1`..`RCAP6`, `ROR1`, `ROR3`, `RSW9`, `RRX1`, `CCUT`, `CCU19`, `CCU20`, `CCU25`, `CCU31`, `ACCV10E` | `cmc.reach.maxLivePerGrant`, `accesses.childClip` |
| hipaa-security | 164.312(b) | `oauth.client.account_bound` written by `bind` only from 2.0.0-rc.112; refusal reason `client-not-bound`; `admin.cli.keys.envelopesRekeyed` | `ABND1`, `KREA1`, `KREA3` | none |
| hipaa-security | 164.312(d) | the TOTP key start refusal and the re-key (two built-in methods); `private_key_jwt` `jti` burnt through the clock tolerance; DPoP `jti` burnt to the end of the window; bound client: the binding checked at refresh and code exchange | `CAJ1`..`CAJ4`, `ABND1`, `ABND5`, `ABND9`, `KREA1`, `KREA3`, `KREA7` | `services.mfa.methods.totp.secretsKeyPrevious` |
| soc2 | CC6.2 | bound clients: only `bind` binds from 2.0.0-rc.112, the boot warning, the upgrade step (the "first account that consents is bound" sentence now in the past) | `ABND1`, `ABND6`..`ABND9` | none |
| soc2 | CC6.3 | removal: exchanged sessions end at a stream move, expired reach accesses deleted by the pass or the next call, reach off with an unreadable list retried; new paragraph "Removal of an app access reaches the shared accesses it created" (opt-in) | `AXM1`, `AXM7`, `RSW9`, `RRX1`, `RRX5`, `RAS6D`, `CCU19`, `CCU20`, `CCU26`, `CCU27` | `accesses.childClip` |

Also updated in this file: the 2.0.0-rc.110 key root entry (row of
`hipaa-security.164.312(a)(2)(iv)` "mandatory since", new At release step 4),
the 2.0.0-rc.111 shared-access entry (open points 2 and 3 closed), the
2.0.0-rc.111 signing keys entry (open point 1: portal 0.16.0).

Walked without change:
- **`iso-27001.A.8.9`, `A.8.2`** (platform configuration): the secret views no
  longer report a shipped default (`oauth.signingKeys: []`, `{}`, empty SMS
  endpoints, ...) as a value of the core's files, and `seed --with-secrets`
  skips an empty value `[PSDF1]`, `[PSDF2]`. Display and seed only; what a core
  applies is unchanged, and no row states the old display. Not cited.
- **`iso-27001.A.8.13`, `hipaa-security.164.308(a)(7)(ii)(A)`** (backup): a
  restore re-seals a TOTP secret under the key in effect; stated on A.8.24 and
  164.312(a)(2)(iv).
- **`gdpr.Art.25`**: `accesses.childClip` is off by default in this release, so
  it is not a by-default measure yet; walk again when the default flips to
  `enforce`.
- **`gdpr.Art.7`, `Art.32`, `iso-27001.A.5.15`**: the relationship-reach and
  bound-client paragraphs point to `hipaa-security.164.312(a)(1)`, which holds
  the changes; no sentence of theirs is wrong (none states the first-consent
  binding).
- **The CMC loop account list** (kept 10 minutes, `[CMLU]`): a cost fix; the
  erasure records are still read at each call, so no erasure statement changes.
- **Dependencies** (axios through `overrides`, six domutils advisories accepted
  in the runtime audit's allowlist, mail templates only): no row tracks
  advisories one by one (`soc2.CC7.1`, `iso-27001.A.8.8` describe the audit
  gate, unchanged).
- **Portal 0.16.0** by default: a portal feature, no row.

Section B:
- **B.1**: see the B.1 entry of this release (refusal reasons, the CLI).
- **B.9**: see the B.9 entry of this release.
- **B.11**: see the B.11 entry of this release.
- **B.4**: no new primitive. **B.10**: emitted surface unchanged.

Open points of this walk (not row errors, recorded for the maintainers):
1. **`accesses.childClip` default.** When a later release flips the default to
   `enforce`, rewrite the opt-in wording on `iso-27001.A.8.3`,
   `hipaa-security.164.312(a)(1)`, `soc2.CC6.3` and walk `gdpr.Art.25`.
2. **Not re-cut** at the switch: sessions already exchanged and webhooks keep
   their reach until expiry or re-exchange (stated on A.8.3 with the remedy).

At release: DONE (the walk was made after it): 2.0.0-rc.112 named in every
sentence; every code above found in the tag's test files; the developer-site
pages were published before the walk and are in the `docs:` of
`iso-27001.A.8.3` and `hipaa-security.164.312(a)(2)(iv)` (A.8.24,
`164.312(a)(1)` and `soc2.CC6.2` already cite the pages concerned).

### A core starts on its boot cache while the platform store does not answer, the revoked OAuth clients read fail-closed, trail-less writes of `bin/platform-config.js` refused, `--config` checked everywhere, configuration history masked at read, cluster credential warnings (open-pryv.io 2.0.0-rc.113, tag on `97c7b903`, released 2026-12-27; rows walked 2026-12-28)

**Where the work lives.** open-pryv.io tag `2.0.0-rc.113` (release commit
`4634ddf3`, tag commit `97c7b903`, released 2026-12-27, deployed on the
pryv.me cores and the sandbox 2026-12-27/28; the account transfer stays out
of the release, release branch commit `59627dab`, and is not stated on any
row). Cut base on master `d06bde05` (merge of the boot-cache start, which
also carries the operator hardening `1472ccd2` and the fail-closed revoked
caches `8bd74e98`); `4c557428` (one `--config` check for the server and the
`bin/` tools); `ad1d9800`, merge `7cccb797` (`bin/oauth-client.js
--config`); `ccde2222` (history masked at read); `2bb514d0` (secret views:
deep emptiness); `de769138` (batched calls counted once); `bf8fe828` (reset
link username); `09cbc4e5` (portal 0.17.0). Code:
`components/business/src/platformConfig/bootCache.ts` (mark `checked`, gate
`storeDownStartRefusal`), `storeDownStart.ts`, `localSwitch.ts`
(`startWithoutStore`), `components/business/src/keys/keyPosture.ts`,
`storages/engines/rqlite/src/rqliteProcess.ts`, `DBrqlite.ts`,
`storages/interfaces/platformStorage/noAnswer.ts`,
`components/platform/src/Platform.ts`, `components/middleware/src/checkUserCore.ts`,
`components/oauth2/src/revokedClientsCache.ts`, `revokedKeysCache.ts`,
`components/business/src/admin/setupChecks.ts` (`cluster-credentials`,
`storeDownStartSince`), `storages/engines/rqlite/src/auth.ts`,
`components/business/src/auth/peerSignature.ts`, `bin/platform-config.js`
(`refusedUntrailed`), `components/utils/src/configFileFlag.ts`,
`components/api-server/src/methods/systemPlatformConfig.ts`,
`systemCoreConfig.ts`, `bin/access-scope-audit.js`,
`components/api-server/src/methods/helpers/updateAccessUsageStats.ts`.
Public evidence: CHANGELOG-v2 `## 2.0.0-rc.113` (operator notices, "A core
starts on its boot cache while the platform store does not answer",
"Configuration history: values masked when read", "Operator hardening:
cluster credential warnings, platform trail refusal, PostgreSQL role", "The
server and the `bin/` tools: `--config`", "Access usage counters: a batched
call counted once"), CHANGELOG-v2-back, `config/default-config.yml`
(`platform.configStore.startWithoutStore`), `INSTALL.md`. Developer site
(dev-site2 `a4caa87`, published as pryv.github.io `7f9af85e` on 2026-12-28,
after the rows were walked): `customer-resources/platform-configuration.md`,
"Starting while the platform store does not answer" and the switch
`platform.configStore.startWithoutStore`, the change log.

What changes for the implementer: the promise of 2.0.0-rc.108 ("store down
at boot") was true for worker processes only; from this release a whole core
restarted while the rqlite platform store does not answer starts on its boot
cache, once it has had one start with the store up on this release under the
same key settings, with its key root checked the moment the store answers
(exit 1 on a mismatch), OAuth sessions and DPoP-bound accesses refused until
then, and a per-core switch `platform.configStore.startWithoutStore`
(default `true`) to keep the former start. A process that never read the
revoked OAuth clients, revoked DPoP keys or a client's status no longer
accepts the tokens of a revoked or suspended client (fail open, fixed).
`bin/platform-config.js` refuses a write it cannot record in the platform
trail (run it as the server's `node` user; `--force` where taken). The
server and every `bin/` tool refuse a bad `--config` in every form. The
configuration histories mask a value by the key's current definition. A
platform without rqlite credentials, or a multi-core node on
`cluster.peerAuth: adminKey`, is warned (nothing refused). Batched calls
are counted once in the access usage counters.

**No Section A slug, no `planned:` chip, no proposal** covers this work
(checked: the 17 chips are the account transfer, `E2E-ENCRYPTION` and
`MFA-MODERN-METHODS`, none about this work). No tier shift; `reviewed_at` left unchanged. Every code
below is a test title in the tag's test files.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.14 | store-down paragraph: **correction** (rc.108 to rc.112, a full start did not hold); the master's start on its boot cache from rc.113 (wait, gate, workers, skipped steps, OAuth and DPoP refused, multi-core own-index fallback, key-root check then restart or exit 1, the switch, out of scope); what stays yours (one store-up start per core, restored copies, `reconcile-user-cores --dry-run`) | `SDMS1`..`SDMS4`, `SDMS6`, `SDMS8`, `BCRC3`, `RQNL1`..`RQNL6`, `DBNL1`, `SDCU1`..`SDCU4`, `KRSD1`..`KRSD6` | `platform.configStore.startWithoutStore`, `storages.engines.rqlite.readyTimeoutMs` |
| iso-27001 | A.8.9 | boot cache: a store with no row gives an empty file at revision 0 (was removed); the mark `checked` (written, carried, removed), the switch; rollback ignores the mark; history and revert bullet: values masked at read, not revertible, stored entries unchanged | `BCRC1`, `BCRC2`, `BCRC4`, `BCRC5`, `SYPC32`, `PCR14` | `platform.configStore.startWithoutStore` |
| iso-27001 | A.8.24 | new bullet "A start while the platform store does not answer" (mark under a root-derived HMAC of the key settings, `KEY ROOT NOT CHECKED`, `key-root` blocking, re-check, FATAL and exit 1, no time limit, no mark without a verdict) | `BCRC1`, `BCRC3`..`BCRC5`, `SDMS2`, `SDMS3`, `SDMS7`, `SCSD1`, `KRSD1`, `KRSD3`, `KRSD5`, `MSEC1` | `platform.configStore.startWithoutStore` |
| iso-27001 | A.8.13 | the boot cache emptied (was removed) after a restore to no row nor revision | none (`PCB14` already cited, title changed) | none |
| iso-27001 | A.8.15 | rows of one core: the trail-less write refused (exit 1), `--force` where taken (exit 3), the acts concerned, run as `node` | none (`PCK18` already cited, rewritten) | none |
| iso-27001 | A.8.18 | `--config` checked by the server and every `bin/` tool in every form; `bin/oauth-client.js --config` on every command; `bin/platform-config.js` trail refusal | `CFFL1`..`CFFL7`, `BTCF1`..`BTCF3`, `OCCF1`..`OCCF5`, `PCK18` | none |
| iso-27001 | A.8.20 | cluster credentials: rqlite without a password and `cluster.peerAuth: adminKey` warned (boot, check-config, setup check `cluster-credentials`) | `RQAW1`, `CKRC1`, `CKRC2`, `ADCC1`, `ADCC2` | none (already there) |
| iso-27001 | A.8.3 | `bin/access-scope-audit.js` reads `accesses.childClip` as the server does | `ASAPC` | none |
| hipaa-security | 164.308(a)(7)(ii)(C) | correction (a full restart did not hold up to rc.112); the start from rc.113; the emergency-mode procedure (one store-up start, `key-root` check, restored copies, reconcile) | `SDMS1`..`SDMS4`, `SDMS6`, `SDMS8` | `platform.configStore.startWithoutStore`, `storages.engines.rqlite.readyTimeoutMs` |
| hipaa-security | 164.312(b) | `bin/platform-config.js core` trail-less writes refused from rc.113; `usage`: batched calls counted twice up to rc.112 | `AUS07`, `BTRK` | none |
| soc2 | CC6.3 | removal: the fail-open on revoked / suspended clients fixed (fail-closed before the first read); a core started on its boot cache refuses OAuth sessions and DPoP-bound accesses | `RKFC1`, `RKFC2` | none |
| gdpr | Art.32 | §1(b): the store-down restart held for workers only up to rc.112; a whole core from rc.113 | `SDMS1`, `SDMS2` | `platform.configStore.startWithoutStore` |
| gdpr | Art.15 | `usage`: a batched call counted twice up to rc.112, once from rc.113 | `AUS07`, `BTRK` | none |

Also updated: `docs/pryv-primitives.md` (`platform-administrators`, bullet
"Boot cache and values the boot requires": the master's start from
rc.113).

Walked without change:
- **`iso-27001.A.8.6`** (account quotas of the cache during an outage,
  `[PCB15]`): unchanged; A.8.14 holds the start.
- **`iso-27001.A.5.30`, `soc2.A1.2`, `hipaa-security.164.308(a)(7)(ii)(B)`**:
  they derive from `iso-27001.A.8.14`, corrected there.
- **`iso-27001.A.5.17`, `gdpr.Art.32` encryption in transit** (cluster
  credentials): the inventory and the opt-in are unchanged; the new
  warnings are on A.8.20.
- **`soc2.P*`, `iso-27001.A.8.15` "Analysis by the account owner"**
  (`usage`): no batch statement there; `gdpr.Art.15` and
  `hipaa-security.164.312(b)` carry the correction.
- **`hipaa-security.164.312(a)(1)`, `164.312(d)`** (OAuth sessions,
  DPoP): the fail-open fix is a removal-effectiveness fix, on
  `soc2.CC6.3`; no sentence of theirs states the cache's behaviour.
- **The per-core secret views** (`[PSDF1]`, `[PSDF2]`: a list or object
  whose every leaf is empty is no value): display and seed only, as at
  rc.112. Not cited.
- **The PostgreSQL role** (least privilege, `INSTALL.md`; the CI runs the
  suites as such a role, `[ACCL9]` through an admin role): an install
  recommendation, no row states the role's privileges; candidate for
  `iso-27001.A.8.2` if a later release enforces it.
- **The password-reset link** carries the username (`[RSLK8]`): sent to the
  account's own address, no row states the link's content.
- **Portal 0.17.0, event types 1.6.2, `[AAPR21]`** (test only): no row.

Section B:
- **B.1**: see the B.1 entry of this release.
- **B.9**: see the B.9 entry of this release.
- **B.11**: see the B.11 entry of this release.
- **B.4**: no new primitive (`platform-administrators` extended). **B.10**:
  emitted surface unchanged.

Open points of this walk (not row errors, recorded for the maintainers):
1. **SECURITY-AUDIT revision 50** (108 findings: the platform-config trail
   check counted Low, the revoked-OAuth-client fail-open counted Medium) is
   not on open-pryv.io master at this walk (master `d06bde05`, revision 49,
   the release not merged back yet). No row cites the audit report's
   revision; nothing to change here when it lands.
2. **Residual of a key root changed while the store was down**: the core
   serves unchecked until the store answers, then stops (stated on A.8.24
   with the switch as the control).

At release: DONE. Rows walked after the release (2.0.0-rc.113 named in every
sentence, every code above in the tag's test files). Step 1, the developer
site, done 2026-12-28: once dev-site2 `a4caa87` was published (pryv.github.io
`7f9af85e`), the anchor `#starting-while-the-platform-store-does-not-answer`
was checked on the live page (200) and
`customer-resources/platform-configuration.md#starting-while-the-platform-store-does-not-answer`
added to the `docs:` of `iso-27001.A.8.14` and
`hipaa-security.164.308(a)(7)(ii)(C)`; the page is named in "Where the work
lives".

### Join by certificate request, node certificates renewed by each core, `remove-core`, the at-rest key rotated, rqlite 10.11.1, background passes (open-pryv.io 2.0.0-rc.114, tag on `8a3c96cfd`, released 2026-12-29; rows walked 2026-12-28)

**Where the work lives.** open-pryv.io tag `2.0.0-rc.114` (tag commit
`8a3c96cfd` on the release branch, dated 2026-12-29, deployed on the
pryv.me platform 2026-12-30); rows walked on master `6af37805`, an
ancestor of the tag. Join by certificate request: `f3f73952` (bundle version 8 end
to end), `c543f477`, `f8640319`; node certificates renewed by each core
`bcb3a2ac` (30-day default), `b40efb32` (one live line per core); core
removal `33296ae1`, `662c543e`, `560fdf8f`, `2ad3a954`; proof on real
rqlited `1e2182fd`; CA directory read by the server `25d2a8ad`. Let's
Encrypt at-rest key: `06103c92` (previous-key fallback), `63996959`
(reseal every row, exposure procedure), `a3254fe7`, `19d69404` (the
grant carries the previous key). rqlite 10.11.1: `e7eeda2f`, docs
`90a55151`. Background passes (issue 186): `94156985`, `5cc3adc3`,
`4dcf4fc4`, `82648a60`, `de8a66e7`, `f8d687f5`, `9fa5ebbf`, `faf285a8`.
Code: `components/business/src/bootstrap/{Bundle,JoinGrant,joinHandler,NodeKey,ClusterCA,NodeCertLedger,CertRenewal,certRenewHandler,nodeCertRenewer,cliOps,applyBundle,consumer,TokenStore}.ts`,
`components/api-server/src/routes/system.ts` (`/admin/cores/join`,
`/admin/cores/cert`), `routes/coreJoinBudget.ts`, `bin/bootstrap.js`,
`components/business/src/acme/atRestKeys.ts`, `CertRenewer`,
`AcmeOrchestrator`, `bin/certificates.js`,
`components/business/src/platformConfig/secretFingerprints.ts`,
`storages/engines/rqlite/scripts/setup`, `Dockerfile`,
`components/business/src/autoDeletion/{sweep,state,deadline}.ts`,
`components/api-server/src/methods/helpers/storageUsedJob.ts`,
`sharedSecretsExpiry.ts`. Public evidence: CHANGELOG-v2 `## Unreleased`
("Let's Encrypt: rotating the at-rest key", "Cluster: join by certificate
request, node certificates renewed by each core, `remove-core`"),
CHANGELOG-v2-back `## Unreleased` ("Background passes: no longer a walk
over every account (issue 186)", "Let's Encrypt: the previous at-rest
key", "Cluster: join by certificate request, node certificate renewal and
core removal (internals)", "Bundled rqlite 10.11.1"),
`SINGLE-TO-MULTIPLE.md` ("How adding a core works", "Node certificates:
lifetime, renewal and reissue", "Upgrading a multi-core platform to this
release", "Removing a core", "Rotating `letsEncrypt.atRestKey`", "After
an exposure", "Rolling back to a release before the join by certificate
request"), `INSTALL.md` ("From 10.7.5 to 10.11.1", "Cluster security",
"Container user", the Let's Encrypt settings),
`config/default-config.yml` (`cluster.ca.nodeCertDays`,
`cluster.ca.url`). Developer site (dev-site2 commit of 2026-12-28 on
`main`, not published at the walk; published with dev-site2 `6b16e09` as
pryv.github.io `c2ad96e6` on 2026-12-30):
`customer-resources/single-node-to-cluster.md` ("How adding a core
works", "Node certificates: lifetime, renewal and reissue", "Upgrading a
multi-core platform to 2.0.0-rc.114", "Removing a core (`remove-core`)",
"Rolling back to a release before 2.0.0-rc.114"),
`customer-resources/ssl-certificate.md` ("Rotating the at-rest key
(`letsEncrypt.atRestKeyPrevious`)"), the admin API reference ("Join a
core (certificate request)", "Renew a node certificate", "List cores",
"Operator CLIs"), `customer-resources/account-auto-deletion.md`,
`customer-resources/platform-configuration.md`, `faq-infra.md`.

What changes for the implementer: (1) a core joins with a bundle that
holds no secret and no key (version 8, BREAKING: a new core runs this
release), generating its own node key and receiving its certificate and
the platform secrets from the CA holder, encrypted to its own keys; (2)
node certificates live 30 days (`cluster.ca.nodeCertDays`) and each core
renews its own by proof of possession, under a ledger on the CA holder;
upgrade the CA holder first and give its CA directory to the server's
user; keep it up; (3) `bin/bootstrap.js remove-core` takes a core out
(renewals refused, tokens closed, Raft node, rows and DNS removed,
recorded); (4) `letsEncrypt.atRestKeyPrevious` lets the at-rest key of
the certificates change without stopping renewals, and
`bin/certificates.js` reports and drops the rows; (5) rqlite 10.11.1,
rolled one core at a time with no data-directory step; (6) the
auto-deletion sweep and the storage-size job no longer walk every
account at every pass or restart (results unchanged; reminders refused
for good back off, deletion timing unchanged).

**No Section A slug, no `planned:` chip, no proposal** covers this work
(checked: the open chips are the account transfer, `E2E-ENCRYPTION` and
`MFA-MODERN-METHODS`). No tier shift; `reviewed_at` left unchanged. Every
code below is a test title in a test file of master `6af37805`
(`components/api-server/test/{system-cores-join,system-cores-cert,system-cores-remove,cluster-join-mtls-seq,certificates-cli,check-config-cli,config-validation-required-when-seq}.test.js`,
`components/business/test/unit/bootstrap-{Bundle,e2e,TokenStore,NodeCertLedger,removeCore,cliOps,nodeCertRenewer,joinHandler,applyBundle,resolveContext}.test.js`,
`components/business/test/unit/acme-atRestKeyPrevious.test.js`,
`storages/engines/rqlite/test/rqliteProcess-cert-reload-integration.test.js`,
opt-in with `RQLITE_CERT_RELOAD=1`) and joined the rows' `tests:` at the
walk. Every sentence added named the release with "not yet released at
this walk" (or "at this note's update" in the primitives), removed at
release.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.20 | new paragraph "Join by certificate request, short-lived node certificates, removal of a core" (bundle v8, the join route and its MAC, the sealed answer, 30-day certificates renewed by proof of possession, the ledger, `remove-core`, no revocation list, what stays yours) | `SCJN1`..`SCJN7`, `BV81`..`BV83`, `BE8J1`..`BE8J13`, `TKJN1`..`TKJN7`, `CJMT1`..`CJMT7`, `SCCR1`..`SCCR5`, `RQCR1`..`RQCR5`, `NCLG1`..`NCLG9`, `NCLGA`, `NCLGB`, `RMCR1`..`RMCR9`, `RMCRA`..`RMCRF`, `SCRM1`, `NCRCA`, `CKCA1`, `BCAH1`, `BCAH2` | `cluster.ca.nodeCertDays`, `cluster.ca.url` |
| iso-27001 | A.8.24 | new paragraphs "Rotating the at-rest key of the certificates" and "Node keys generated where they are used" | `ARKP1`..`ARKP16`, `ARKPC1`..`ARKPC3`, `ARKCC`, `ARKCV`, `CRTC1`..`CRTC6`, `ARKJ1`..`ARKJ5`, `BV81`, `BV82`, `BE8J12`, `SCJN1`, `SCCR1`, `SCCR3`, `CJMT2` | `letsEncrypt.atRestKeyPrevious`, `cluster.ca.nodeCertDays` |
| iso-27001 | A.8.14 | new paragraphs "rqlite 10.11.1" and "The CA holder for node certificates" (expiry if it is down, `reissue-cert` / `request-cert`) | `CJMT4`, `CJMT8` (`DLJNE` already cited) | `cluster.ca.nodeCertDays` |
| iso-27001 | A.8.15 | new paragraph "Cluster membership and certificate acts" (`system.cores.join`, `system.cores.cert`, `admin.cli.cores.removed`, `admin.cli.certificates.delete`) | `SCRM1`, `RMCR1`, `RMCRC`, `CRTC4`, `ARKP14` | none |
| hipaa-security | 164.308(a)(7)(ii)(B) | new paragraph "Rebuilding a core, from 2.0.0-rc.114" (the CA holder reachable at the join, expired certificates after an outage, the ledger in the backup, `remove-core`, rollback, the at-rest key rotation, rqlite 10.11.1) | `BE8J3`, `BE8J4`, `BE8J7`, `CJMT4`, `CJMT8`, `RMCR1`, `RMCR4`, `ARKP1`, `ARKP10`, `CRTC3`, `ARKP16` | `cluster.ca.nodeCertDays`, `cluster.ca.url`, `letsEncrypt.atRestKeyPrevious` |
| hipaa-security | 164.312(e)(1) | new paragraph "The join and the node certificates in transit" | `SCJN1`, `BE8J12`, `CJMT1`, `BV81`, `BV82`, `SCCR1`, `SCCR2`, `RMCR5` | `cluster.ca.nodeCertDays` |
| hipaa-security | 164.312(b) | the new trail acts | `SCRM1`, `RMCR1`, `RMCRC`, `CRTC4` | none |

Also updated: `docs/pryv-primitives.md` (`multi-core-mTLS` new bullet
"Join by certificate request, node certificates renewed by each core,
`remove-core`"; `encryption-at-rest-secrets` new bullet "The at-rest key
of the certificates rotated").

Walked without change:
- **`soc2.CC6.1`, `CC6.6`, `CC6.7`, `hipaa-security.164.312(d)`,
  `164.312(e)(2)(ii)`**: the Raft channel stays mutual TLS on the cluster
  CA; the new routes are stated on `iso-27001.A.8.20` and
  `hipaa-security.164.312(e)(1)`.
- **`gdpr.Art.32`, `hds`, `diga` transit rows**: they cite
  `multi-core-mTLS`, extended in the primitives; no sentence of theirs
  states the bundle content or the certificate lifetime.
- **`iso-27001.A.5.17`**: its key inventory does not list the Let's
  Encrypt at-rest key; the new secret is on A.8.24.
- **The background passes** (issue 186: the sweep reads in batches, skips
  idle schedules, start and end log lines, reminders refused for good back
  off; the storage-size job not rerun at a restart within its interval;
  the expired shared secrets scrubbed on the accounts holding them only)
  `[ADSW32]`..`[ADSW43]`, `[ACXP20]`..`[ACXP22]`, `[STUJ5]`..`[STUJ10]`,
  `[SSXS4]`, `[SSXS5]`, `[UABR1]`..`[UABR3]`: no row states the retry
  cadence of a reminder or when the storage figure is recomputed, and
  deletion timing and the erasure checks are unchanged (`ADSW42`); not
  cited. Walk again if a row comes to state the reminder schedule after a
  refusal.
- **The PostgreSQL stream-filter probe cache, `cmc.reachId`, the
  stream-list filter fix (issue 187), event types 1.6.3, portal 0.17.1**:
  walked by their own sessions or no row (results unchanged; no
  security-relevant setting).

Section B:
- **B.1**: see the B.1 entry of this release (two new methods, four trail
  acts, the CLI).
- **B.11**: see the B.11 entry of this release (three config keys, the
  ledger and `renewals.json` at rest, bundle version 8, core-info fields).
- **B.4**: no new primitive (`multi-core-mTLS`, `encryption-at-rest-secrets`
  extended). **B.9, B.10**: none.

Open points of this walk (not row errors, recorded for the maintainers):
1. **The developer-site pages** of this release were committed on dev-site2
   `main` but not published at this walk: their anchors are not in any
   `docs:` yet (At release step 2; done 2026-12-30).
2. **Removed core residual**: a removed core keeps its node certificate
   until its end, up to a year for one issued by an earlier release;
   stated on A.8.20 with the CA rotation as the control.

At release: DONE 2026-12-30. The work shipped in 2.0.0-rc.114 as walked
(tag commit `8a3c96cfd`, 2026-12-29; master `6af37805`, where the rows
were walked, is an ancestor of the tag), so no paragraph was re-walked
and nothing was withdrawn.
1. **Release.** "not yet released at this walk" / "at this note's update"
   removed from `iso-27001.A.8.20`, `A.8.24` (twice), `A.8.14` (twice),
   `A.8.15`, `hipaa-security.164.308(a)(7)(ii)(B)`, `164.312(e)(1)`,
   `164.312(b)`, the two primitive bullets (`multi-core-mTLS`,
   `encryption-at-rest-secrets`) and the B.1 and B.11 lines, which now
   name the tag commit; this heading renamed. Every code of the table is
   in the tag's test files. `npm run validate` against the tag's tree
   reports the codes of work kept off this release only (the account
   transfer, `[ASUS10]`, `[ASUS14]`; the event deletion records
   retention, `[EDP*]`, `[EDR7]`, `[PDX8B]`, `[PDX8C]`), whose rows name
   a later release; none of this block.
2. **Developer site.** dev-site2 `6b16e09` published as pryv.github.io
   `c2ad96e6` on 2026-12-30; the anchors were checked on the live pages
   (200) and added to the `docs:`:
   `customer-resources/single-node-to-cluster.md#how-adding-a-core-works`
   (`iso-27001.A.8.20`, `hipaa-security.164.312(e)(1)`),
   `#node-certificates-lifetime-renewal-and-reissue` (`iso-27001.A.8.20`,
   `A.8.14`, `hipaa-security.164.308(a)(7)(ii)(B)`, `164.312(e)(1)`),
   `#upgrading-a-multi-core-platform-to-200-rc114` (`iso-27001.A.8.14`,
   `hipaa-security.164.308(a)(7)(ii)(B)`), `#removing-a-core-remove-core`
   (`iso-27001.A.8.20`, `hipaa-security.164.308(a)(7)(ii)(B)`),
   `#rolling-back-to-a-release-before-200-rc114`
   (`hipaa-security.164.308(a)(7)(ii)(B)`), and
   `customer-resources/ssl-certificate.md#rotating-the-at-rest-key-letsencryptatrestkeyprevious`
   (`iso-27001.A.8.24`, `hipaa-security.164.308(a)(7)(ii)(B)`). The
   published commit is named in "Where the work lives".

## Section B: Trigger categories (no specific backlog slug yet)

These work patterns commonly impact the matrix even without a queued
`planned:` chip. Add an entry under Section A if your specific PR
falls into one of these and there isn't already a slug for it.

### B.1: New / renamed open-pryv.io API methods

Affects rows that cite the method name in `tests:` / `config_keys:` /
`detail`. Check the row's tier (`coverage: implemented` typically
needs a `tests:` entry pointing at a new `[CODE]`).

Common touchpoints when API surface changes:
- `gdpr.Art.15`, `gdpr.Art.20`, `ccpa.1798.110`, `pipeda.Principle.4.9`,
  `swiss-nlpd.Art.25`, `hipaa-privacy.164.524`, DSAR / portability /
  individual-access row family.
- `gdpr.Art.16`, `ccpa.1798.106`, `pipeda.Principle.4.6`, rectification.
- `gdpr.Art.17`, `ccpa.1798.105`, `pipeda.Principle.4.5`,
  `swiss-nlpd.Art.32`: erasure.
- `gdpr.Art.18`: restriction (mostly `accesses.update`).
- `hipaa-security.164.312(a)(1)`: access control.
- `hipaa-security.164.312(b)`, `iso-27001.A.8.15`, audit.
- **SOC 2** parallels the families above: `soc2.P5.1` + `soc2.P6.7`
  (subject access / accounting of disclosures), `soc2.P5.2`
  (rectification), `soc2.CC6.5` + `soc2.P4.3` + `soc2.C1.2` (erasure /
  disposal), `soc2.CC6.1` + `soc2.CC6.3` (logical access control),
  `soc2.P6.2` (record of disclosures, audit).

**Walked 2026-10-05 for open-pryv.io master `0ebed334`** (the release after
2.0.0-rc.35, shipped as 2.0.0-rc.36). No new API method, no tier shift, no
`planned:` chips involved (none was queued on the rows below); `reviewed_at`
left unchanged so the added prose awaits the next review pass.
- **New values of an existing server-owned accept-event field**
  (https://github.com/pryv/open-pryv.io/issues/146, merge `1420fe72`; commits
  `4b6d3b3c`, `b9a0121f`, `7218a655`, `1bcd66b8`, `88838020`):
  `consent/accept-cmc` `content.withdrawal` is now written on every teardown
  path as `{ at, by, accessId, revokeEventId? }`, `by: 'accesses.delete' |
  'revoke-cmc' | 'peer-revoke'` (a delegation detach keeps `'delegation-detach'`
  with its `relId`); never overwritten. New failure reason
  `cmc-revoke-delete-failed`: a `consent/revoke-cmc` whose local delete fails
  ends `failed` and is retried instead of reading completed. Client side:
  `@pryv/cmc` `listAcceptedRelationships` leaves withdrawn relationships out by
  default since 3.18.0 (new `includeWithdrawn` parameter). Tests
  `[CN58]`, `[CN59]`, `[CN60]`, `[DH16]`, `[HR32]`, `[HR34]`, `[CD26]`.
- **New `/reg/access` request field `cmcInvites[].accessName`**
  (https://github.com/pryv/open-pryv.io/issues/147): names the data grant per
  consent invite. Tests `[RCI10]`, `[RCI11]`.
- **New `/reg/access` request field `actAsManagedOnly`**
  (https://github.com/pryv/open-pryv.io/issues/148): the access may only be
  granted for an account the user manages; enforced by the authentication page,
  not the core. Tests `[RAM01]`, `[RAM02]`, `[RAM03]`.
- **Removed `/reg/access` outcome `REDIRECTED`** (security hardening, merge
  `1aa22e1a`, commit `62ab4f7e`; BREAKING for a page that posted it, none
  shipped did): refused with `400 invalid-parameters`, no `redirectUrl` stored.
  Test `[MC04D]`.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| gdpr | Art.7 | §3 teardown note: the withdrawal marker on every path (`by` values, server-owned, never overwritten, history under forceKeepHistory only, best-effort), failed revoke retried, `@pryv/cmc` lister default; §2 invites paragraph: `accessName` | `CN58`, `CN59`, `CN60`, `DH16`, `HR32`, `HR34`, `CD26`, `DCH25`, `RCI10`, `RCI11` |
| gdpr | Art.8 | "The parent consents to an app for the child": `actAsManagedOnly`, enforced by the authentication page | `RAM01`, `RAM02`, `RAM03` |
| iso-27701 | A.7.3.4 | cross-account withdrawal recorded on the principal's own accept event | `CN58`, `CN59`, `CN60` |
| hipaa-privacy | 164.508 | "right to revoke" mapping: the revocation recorded on the individual's accept event | `CN58`, `CN59`, `CN60` |
| iso-27001 | A.8.26 | second example: the `REDIRECTED` outcome removed from the sign-in flow | `MC04D` |

Walked without change: `pipeda.Principle.4.3` (withdrawal via
`accesses.delete`, still true), `gdpr.Art.21` and `gdpr.Art.25` default 12
(withdrawal API by default, still true), `hipaa-privacy.164.502(g)` (an app a
representative authorizes; `actAsManagedOnly` is a request-side restriction the
page enforces, not a new grant path). The B.1 row families (DSAR,
rectification, erasure, restriction, access control, audit, and the SOC 2
parallels) cite none of these surfaces. Context notes updated:
`context/cmc-consent-primitives.md` (auth request: `accessName`; gates section;
Art.7 withdrawability: the marker on every path; Art.7(3)),
`context/delegation-model.md` (`actAsManagedOnly`). FAQ Q19 notes the marker.
B.2 (no new event-type format: `consent/accept-cmc` gains values of an
existing content field), B.3, B.4, B.6, B.8 (no token-class change), B.9, B.10,
B.11: none.

**Walked 2026-10-08 for open-pryv.io branch feat/email-verification-sibling-event
(unreleased at the walk; released in open-pryv.io 2.0.0-rc.44)**. No new API method, no
new config key, no new audit method id, no tier shift, no `planned:` chips
involved; `reviewed_at` left unchanged so the added prose awaits the next review
pass. Row `tests:` extended on 2026-10-08 once the code reached open-pryv.io
master (`22f7369a`): gdpr.Art.7 and soc2.P6.1 + [SIB01, SIB11] (an access reading
the email gets the proof state; one without the grant, star included, gets
neither), gdpr.Art.20 + [ATM03, SIB08, SIB10] (account-event times, type-filtered
reads, the derived event cannot be written). What changed in the API:
- **Disclosure change on an existing grant**: an access that can read
  `:system:email` ("Read Email", or a personal token) can request by type
  (`types: ['verification/email']`; a read without it is unchanged), in that
  stream, a read-only, server-derived event `:system:emailVerification` of type
  `verification/email`, content `{ verified, method, verifiedAt }` (`verified`
  true only for `email-link`, `email-code`, `operator`; `registration` and
  `legacy` read false). Never stored, cannot be written, no history. Apps
  granted "Read Email" before the release can request the proof state of the primary
  address without new consent; other addresses are never exposed; operators can
  rename the field's `name` in `custom.systemStreams` so the consent text says
  so. Tests `[SIB01]`..`[SIB08]`, `[SIB12]`, `[SIB13]` (what a reader sees),
  `[SIB09]`, `[SIB10]` (no history, not writable), `[SIB11]` (no email
  permission: neither event), `[SIB17]`..`[SIB19]` (internal readers
  unaffected).
- **Account events carry the time their value was set** (they carried the read
  time): `modifiedSince` and time filters apply to them, their integrity hash is
  stable across reads. Tests `[ATM01]`..`[ATM07]`, `[SIB2A]` / `[SIB15]`,
  `[SIB16]`, `[SIB20]`, `[SIB21]`.
- **`events.get` `skip` / `limit`** now apply to account-stream-only queries.
- **`eventsChanged` notifications** (socket.io) on `account.verifyEmail`,
  `emails.setPrimary` and account-field updates. Test `[SIB14]`.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| soc2 | P6.1 | overview: a grant is a set of streams whose content can grow with a release; "Read Email" can now also request the primary address proof state by type, earlier grants included, rename hint | SIB01, SIB11 |
| gdpr | Art.7 | detail (§1 demonstrability): what a grant on `:system:email` returns since this release (on request by type), without new consent; rename hint | SIB01, SIB11 |
| gdpr | Art.20 | detail: account fields export as typed events; the derived `verification/email` event (on request by type) is not portable, a write of it is refused; account event times make incremental exports exact (B.2 row) | ATM03, SIB08, SIB10 |

Also updated: `docs/pryv-primitives.md` `system-streams` entry (account events
carry the time of their value; the derived verification event on
`:system:email`).

Walked without change:
- **DSAR / subject access** (`gdpr.Art.15`, `soc2.P5.1`,
  `hipaa-privacy.164.524`, `pipeda.Principle.4.9`, `ccpa.1798.110`,
  `swiss-nlpd.Art.25`): the subject's personal token now also reads the proof
  state; "reads everything via the standard API" still holds. The Art.15
  incremental-export claim (`modifiedSince`) now also holds for account events,
  which were re-fetched on every call before (over-fetch, not a gap).
- **Transparency** (`gdpr.Art.12`, `Art.13`, `Art.14`): the information
  artefacts are the implementer's; the disclosure change is encoded on the
  consent row (Art.7) and P6.1.
- **Accounting of disclosures** (`soc2.P6.2`, `soc2.P6.7`,
  `hipaa-privacy.164.528`, `164.528(b)`): every read is still an audited
  `events.get` against an attributable access. Note for the matrix owner, not
  written into the rows: an accounting that describes a disclosure at API-shape
  level ("`events.get` on `:system:email` with `types: verification/email`") covers the primary
  address's proof state from this release on.
- **Minimum necessary** (`hipaa-privacy.164.514(d)`, `164.502(b)`): the bound
  is the granted stream, unchanged; the stream's content grew (see P6.1).
- **Access control** (`hipaa-security.164.312(a)(1)`, `soc2.CC6.1`,
  `soc2.CC6.3`): the derived event inherits the email stream's read permission
  and cannot be written; no new grant path.
- **Inbox-proved email for federated sign-in** (`soc2.CC6.1`,
  `hipaa-security.164.308(a)(5)(ii)(D)`, `iso-27001.A.5.17`): the proof check moved into
  a shared helper used by both features; behaviour unchanged.
- **Rectification** (`gdpr.Art.16`, `gdpr.Art.19`, `soc2.P5.2`): account-field
  updates now also notify `eventsChanged`; the prose (update methods, webhook
  signal, out-of-band notice to recipients) still holds.
- **Consent rows** (`iso-27701.A.7.3.4`, `hipaa-privacy.164.508`,
  `pipeda.Principle.4.3`): withdrawal and recording unchanged.
- **Integrity** (`hipaa-security.164.312(c)(2)`, `soc2.PI1.3`): account events'
  hash is now stable across reads; the rows' claim (hash anchored by audited
  creates and updates) is unchanged.
B.3, B.4, B.6, B.8 (no token-class change), B.9, B.10, B.11 (no new config key,
header, platform DB or backup behaviour): none.

**Walked 2026-10-13 for open-pryv.io 2.0.0-rc.46 to 2.0.0-rc.50**: the
erasure family (account deletion now ends relationships, erases series under
every name, stops webhooks; SQLite audit `keep` honoured) and two new
control-access-only routes (`delegations/controlled-side/release`, `/status`).
Rows and tests under `SECURITY-REVIEW-2026` in Section A.

**Pre-release walk 2026-10-14 for group accounts over CMC (designed, NOT
released; `GROUP-ACCOUNTS-CMC` in Section A)**. No new method name: the
surface is CMC triggers written through `events.create`. What the release is
designed to add: a `memberAccess` field on the `events.create` response for a
`consent/member-access-cmc` write (`{ apiEndpoint, accessId, name, expires,
attribution }`, returned once, never stored), new error ids
(`cmc-member-access-*`, `cmc-membership-permissions-invalid`,
`cmc-member-stamp-invalid`, `cmc-member-revoke-residual`,
`cmc-member-channel-not-supported`), a new access role
(`clientData.cmc.role: 'member'`), a server-written `clientData.cmc` stamp on
child accesses of a CMC grant, and config keys `cmc.memberAccess.*`. Rows of
the B.1 families walked:
- **Access control** (`hipaa-security.164.312(a)(1)`, `soc2.CC6.1`,
  `soc2.CC6.3`): 164.312(a)(1) and CC6.3 get a chip (new derived access
  path, least privilege per member); CC6.1 walked without change (no new
  authentication path, the member accesses ride the same per-stream
  enforcement).
- **Audit** (`hipaa-security.164.312(b)`, `iso-27001.A.8.15`, `soc2.P6.2`):
  164.312(b) gets a chip (per-member attribution); A.8.15 and P6.2 walked
  without change (every member read is an audited call under an
  attributable access, which they already state).
- **DSAR / subject access** (`gdpr.Art.15`, `soc2.P5.1`, `soc2.P6.7`,
  `hipaa-privacy.164.524`, `pipeda.Principle.4.9`, `ccpa.1798.110`,
  `swiss-nlpd.Art.25`) and **accounting of disclosures**
  (`hipaa-privacy.164.528`): walked without change; the subject's personal
  token lists member accesses like any access, and each disclosure to a
  member is an audited read under the member's own access.
- **Rectification** (`gdpr.Art.16`, `ccpa.1798.106`,
  `pipeda.Principle.4.6`, `soc2.P5.2`) and **restriction** (`gdpr.Art.18`):
  not touched.
- **Erasure** (`gdpr.Art.17`, `ccpa.1798.105`, `pipeda.Principle.4.5`,
  `swiss-nlpd.Art.32`, `soc2.CC6.5`, `soc2.P4.3`, `soc2.C1.2`): walked
  without change; account deletion is designed to sweep member accesses as
  well, a completeness detail of the existing "deletion ends relationships"
  claim. Re-walk at release.
Plus the workforce rows of `context/workforce-access-patterns.md` (chips
listed in Section A). B.3, B.4 (no new primitive: the work extends `CMC`,
`access`, `delegation`), B.5, B.6, B.9, B.10: none. B.11: the new config keys
are walked at release.

**Release walk 2026-10-15 for open-pryv.io 2.0.0-rc.53** (release commit
`61fb28dd`; the cascade fix it builds on shipped in 2.0.0-rc.52, `96af58ad`).
The pre-release walk above holds, with these shipped differences: the mint
trigger is refused to every token but a membership access (the group's
personal and delegate tokens included); the in-flight limit is one mint per
membership and patient relationship, per worker process (the rate limit is
per worker process too); a member asks for named data streams only (never
`*` nor a `:_cmc:` stream); a member access never outlives its membership.
Error ids as shipped: `cmc-member-access-not-member`,
`-relationship-not-found`, `-scope-outside-membership`,
`-permissions-not-subset`, `-expiry-out-of-range`, `-rate-limited`,
`-in-flight` (at write), `-grant-not-delegable`, `-peer-rejected`,
`-peer-unreachable`, `-membership-gone`, `-not-retryable` (on the trigger),
`cmc-membership-permissions-invalid`, `cmc-member-stamp-invalid`,
`cmc-member-revoke-residual`, `cmc-member-channel-not-supported`, and,
outside group accounts, `cmc-offer-stream-not-offerable`,
`cmc-invalidate-link-scope-mismatch`, the retry record reason
`cmc-retry-stale`. Behaviour changes of existing methods, now stated by the
rows: every CMC and delegation teardown is the `accesses.delete` deletion
(deletion records with `includeDeletions`, webhooks deleted, alias
released), replacing the "hard delete" wording in `gdpr.Art.7`,
`gdpr.Art.8`, `context/cmc-consent-primitives.md`,
`context/delegation-model.md`; an app token deletes only the `shared`
accesses it created and no update removes `clientData.cmc`
(`hipaa-security.164.312(a)(1)`); revoke notices are re-sent by the retry
loop (https://github.com/pryv/open-pryv.io/issues/157), account-deletion
notices are not (`gdpr.Art.7`, `gdpr.Art.8`, `gdpr.Art.17`, the two context
notes). Families re-walked: access control and audit rows rewritten (table
under `GROUP-ACCOUNTS-CMC` in Section A); DSAR and accounting of disclosures
walked without change (a deletion record adds to what a subject's token
lists, it removes nothing); erasure: `gdpr.Art.17` extended (a deleted group
account's member accesses are deleted on the patient cores first `[GA40]`,
`[MR28]`; account-deletion notices are sent once, not re-sent), the other
erasure rows walked without change (their text does not detail relationship
teardown); `soc2.CC6.1` walked without change.

**Walked 2026-10-26 for open-pryv.io 2.0.0-rc.58** (tag on `b88af4d4`,
https://github.com/pryv/open-pryv.io/issues/161): external ids, one account
per third-party record id, platform-wide, without the platform seeing the id.
No Section A slug covers it and no `planned:` chip was queued on the rows
below; no tier shift; `reviewed_at` left unchanged. Public description:
[External ids](https://pryv.github.io/customer-resources/external-ids/)
(source `dev-site2/src/content/docs/customer-resources/external-ids.md`).
New surface:
- **Account methods, personal token only** (`403` for an app or shared
  access, `[XIDC2]`): `account.externalIds.claim`
  (`POST /<username>/account/external-ids`), `.list` (namespaces and claim
  dates, never a value), `.replace` (`PUT .../<namespace>`), `.release`
  (`DELETE .../<namespace>`). Error `409 external-id-already-claimed`
  (`value-taken` / `namespace-taken`), never naming the holder `[XIDC3]`.
- **Lookup without credentials**: `auth.extIdCores`
  (`POST /reg/ext-id/cores`) answers the core holding an id, never the
  account; unknown namespace and unclaimed id are the same 404 `[XIDLU1]`.
  Lookups and refused claims share a per-address budget (10 a minute per
  core, `429 too-many-attempts`) `[XIDLU2]`, `[XIDLU3]`.
- **Admin**: `system.extIdNamespaces.list` / `.get` / `.set` / `.delete`
  under `/system/admin/ext-id-ns` (admin key; 404 without it; salt
  server-generated, never returned; delete refused `409
  external-id-namespace-in-use` while ids are linked, unless `force`)
  `[XIDA1]`, `[XIDA2]`, `[XIDD1]`, `[XIDD3]`.
- **Flow fields**: `externalId` on `/reg/access` and `POST /users` (hint
  mode; `forced` refused for now), `externalIdDeclined` on an `ACCEPTED`
  outcome, `externalIdLinked` in the registration answer `[XIDFA1]`..
  `[XIDFR6]`.
- **Audit method ids**: `account.externalIds.claim` / `.list` / `.release`
  / `.replace` are audited on the account; `system.extIdNamespaces.set` /
  `.delete` are audited without a user (syslog only); `.list`, `.get` and
  `auth.extIdCores` are not audited (like `auth.cores`). The blinded value
  is in no response, error, log line or audit record `[XIDG1]`, `[XIDFG1]`
  (`redactUrl` also masks a `blindedValue` query parameter).
- **New data category**: on the home core, a local table (account, blinded
  value, claim date), never replicated; in the platform DB, `ext-id-ns/`
  rows (label, default mode, salt) and `ext-id/<nsToken>/<valueToken>` rows
  mapping a token of the value to a core id (tokens keyed by the platform
  pepper in hashed PII mode) `[XIDN4]`, `[2C50]`, `[2C51]`.
- **No new config key.**

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| gdpr | Art.4 | pseudonymisation mapping names external ids; primitive cited | none |
| gdpr | Art.17 | "What an account deletion reaches": external ids released at once, no trace kept; a failed release is healed by the reconcile; primitive cited | `XIDD2` |
| gdpr | Art.25 | new "cross-service identity by design" paragraph (blinded by the caller, core not account, personal token only, never logged, budgeted lookup; key custody and plaintext record id stay yours); primitive cited | `XIDC1`, `XIDC2`, `XIDG1`, `XIDLU1`, `XIDLU2` |
| gdpr | Art.32 | pseudonymisation bullet: the external-id index and what a core learns with and without the namespace key; primitive cited | `XIDN4`, `XIDG1` |
| ccpa | 1798.105 | deletion releases external ids; primitive cited | `XIDD2` |
| iso-27001 | A.8.11 | record ids masked before they reach Pryv; key custody; primitive cited | `XIDC1`, `XIDC7`, `XIDG1`, `XIDN4` |
| iso-27001 | A.8.13 | backup paragraph (B.11 below); primitive cited | `XIDB1` |
| hipaa-privacy | 164.514(c) | external ids keep the re-identification means with the caller; the blinded value is derived from the record id, so §514(c) compliance rests on key custody and is the implementer's determination; primitive cited | `XIDC1`, `XIDG1`, `XIDN4` |

Walked without change:
- **DSAR / subject access** (`gdpr.Art.15`, `gdpr.Art.20`, `soc2.P5.1`,
  `hipaa-privacy.164.524`, `pipeda.Principle.4.9`, `ccpa.1798.110`,
  `swiss-nlpd.Art.25`): the subject's personal token lists which namespaces
  are linked and when; the value is never returned, so there is no
  identifier to port. Neither backup tool carries the account's links yet
  (recorded in `context/operator-backup-coverage.md`).
- **Rectification** (`gdpr.Art.16`, `ccpa.1798.106`, `soc2.P5.2`):
  `account.externalIds.replace` is the subject's own correction of a wrong
  link; rows describe data rectification, not touched.
- **Erasure, other rows** (`pipeda.Principle.4.5`, `swiss-nlpd.Art.32`,
  `soc2.CC6.5`, `soc2.P4.3`, `soc2.C1.2`): their text does not enumerate
  what a deletion reaches.
- **Access control** (`hipaa-security.164.312(a)(1)`, `soc2.CC6.1`,
  `soc2.CC6.3`): no new grant path; the methods take the personal token
  only and the lookup returns no account and no data.
- **Audit** (`hipaa-security.164.312(b)`, `iso-27001.A.8.15`, `soc2.P6.2`):
  the new account methods are audited like any API call; the rows' claims
  hold.
- **Minimisation** (`gdpr.Art.5` §1(c), §1(f)): §1(f) is covered at
  Art.32; the reviewed Art.5 row is left for the next review pass.
- **Rate limiting** (`iso-27001.A.8.6`, `A.8.21`,
  `hipaa-security.164.308(a)(5)(ii)(C)`): the new budget is recorded in
  `context/rate-limiting-and-dos-protection.md`; the client-IP paragraph of
  the developer-site rate-limiting page is unchanged (same
  `http.trustedProxies` rule).
Also updated: `docs/pryv-primitives.md` (new `external-id-index` entry;
`data-residency` PlatformDB list; `backup-restore` entry),
`context/core-affinity-architecture.md` (B.7),
`context/operator-backup-coverage.md` (B.11),
`context/rate-limiting-and-dos-protection.md`. B.2, B.3, B.5, B.6, B.8 (no
change to the consent-bearing methods), B.9, B.10: none.

**Walked 2026-10-26 for open-pryv.io 2.0.0-rc.59** (release commit
`927919ba`) **and, ahead of release, the next one** (merged on
open-pryv.io master, unreleased at this walk, expected 2.0.0-rc.60;
the rows say "the release after 2.0.0-rc.59 (expected 2.0.0-rc.60)").
External ids, second wave; extends the rc.58 walk above. No Section A
slug, no `planned:` chip, no tier shift; `reviewed_at` left unchanged.
Public description: the same developer-site guide, sections "Forced
mode" (live for rc.59) and "Releasing an id claimed by the wrong
account" (published with the next release).
- **Forced mode (2.0.0-rc.59)**: `externalId.mode: 'forced'` (or a
  namespace whose `defaultMode` is `forced`) accepted on `/reg/access`
  and `POST /users`. At `ACCEPTED` the server checks that the posted
  token is an app access of the posted username, on that account's own
  core, and that the account holds the id; otherwise `400
  external-id-mismatch` (`token-invalid` / `not-holder`, nobody holding
  the id is `not-holder` too), the request stays `NEED_SIGNIN`
  `[XIDFF1]`..`[XIDFF4]`, `[XIDFFS]`, `[XIDFF7]`; a check that cannot
  run is `503 external-id-check-unavailable` `[XIDFF9]`; the page
  hand-off and `externalIdDeclined` refused (`400 invalid-parameters`)
  `[XIDFF5]`; a `credentialHandoff` request is checked before the
  server creates the secret `[XIDFF6]`; `not-holder` refusals count in the lookup
  budget `[XIDFF8]`; registration refuses an id another account holds
  (`409`, before anything is reserved) and links an unclaimed one
  `[XIDFR7]`..`[XIDFR9]`.
- **New admin method, core to core (2.0.0-rc.59)**: `system.extIdHolds`
  (`POST /system/ext-id/holds`, admin key, `{ holds: boolean }`, 404
  for an account of another core), **not audited** `[XIDH1]`..`[XIDH3]`,
  `[XIDFC1]`..`[XIDFC4]`.
- **New admin method (next release)**: `system.extIdRelease`
  (`POST /system/admin/ext-id/release { namespace, blindedValue,
  reason }`, admin key; `{ released: true, notified: 'mail' |
  'audit-only' }`, never naming the account; `404` when nobody holds
  it; `307 { server }` from a core that does not hold it), audited
  without a user (syslog) `[XIDAR1]`..`[XIDAR6]`, `[XIDS19]`.
- **New audit method id (next release)**: `account.externalIds.adminRelease`,
  written in the holder's own trail (namespace and reason, never the
  value) when audit is active `[XIDAR1]`, `[XIDG1]`.
- **New mail and config keys (next release)**: the `external-id-released`
  mail to the holder (variables `USERNAME`, `NAMESPACE_LABEL`, `REASON`);
  `services.email.enabled.externalIdReleased` (default `true`) and
  `services.email.externalIdReleasedTemplate` (default
  `external-id-released`); deployments seeded earlier add the template
  with `bin/mail.js templates set`. A failed send never undoes the
  release `[XIDAR3]`.
- **Per-user backup and core rename (next release)**: under B.11 below.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| gdpr | Art.12 | new detail paragraph: the admin release is told to the holder by mail and in its audit trail; the reason is the implementer's wording; `config_keys` `services.email.enabled.externalIdReleased`, `services.email.externalIdReleasedTemplate`; primitive cited | `XIDAR1`, `XIDAR3` |
| gdpr | Art.17 | external-ids bullet: the per-user backup carries the ids from the next release, a restore links them again unless claimed since; erasure reaches them with backup retirement | `XIDBK1`, `XIDBK2` |
| gdpr | Art.25 | cross-service identity paragraph: forced mode (record-bound credential), the residual and its remedy (admin release, holder told) | `XIDFF1`, `XIDFF3`, `XIDFF4`, `XIDAR1`, `XIDAR3` |
| gdpr | Art.32 | new "Record-bound sign-in" bullet (forced mode, core-to-core holder check); Restoration bullet: per-user backup carries the ids, protect it as a credential store | `XIDFF1`, `XIDFF2`, `XIDFF3`, `XIDFF4`, `XIDFFS`, `XIDFF7`, `XIDFF9`, `XIDH1`, `XIDFC1`, `XIDFC4`, `XIDFR7`, `XIDBK1` |
| hipaa-security | 164.312(b) | new "External ids" paragraph: what is audited where (account methods, admin release twice, holder answer and lookup not audited); primitive cited | `XIDAR1`, `XIDG1` |
| iso-27001 | A.8.15 | new "External ids" paragraph (same audit split); primitive cited | `XIDAR1`, `XIDG1` |
| iso-27001 | A.8.13 | external-ids paragraph (B.11 below) | `XIDB2`, `XIDB3`, `XIDB4`, `XIDBK1`, `XIDBK2` |

Walked without change:
- **Integrity / minimisation** (`gdpr.Art.5` §1(f)): covered at Art.32
  (new bullet); the reviewed Art.5 row is still left for the next review
  pass.
- **Information to the subject, other rows** (`gdpr.Art.13`,
  `gdpr.Art.14`): they cover notices at collection; the release notice
  is an operator-action communication, recorded at Art.12.
- **Records of processing** (`gdpr.Art.30`, reviewed): its register
  derivation from the audit trail holds; the new audit method is
  recorded on the audit rows.
- **Audit, other rows** (`soc2.P6.2`): no disclosure is added; the admin
  release removes a link, it shares nothing.
- **Access control and authentication** (`hipaa-security.164.312(a)(1)`,
  `164.312(d)`, `soc2.CC6.1`, `iso-27001.A.5.15`, `A.5.16`): the
  sign-in and its credentials are unchanged; forced mode only restricts
  which account an auth request may complete for, recorded on
  `gdpr.Art.32`. `system.extIdHolds` and `system.extIdRelease` take the
  admin key, like the other `system.*` methods.
- **Rectification** (`gdpr.Art.16`, `ccpa.1798.106`, `soc2.P5.2`): a
  subject who cannot link their record because another account holds it
  is helped by the admin release; the rows describe data rectification,
  not touched.
- **Erasure, other rows** (`ccpa.1798.105`, which derives from
  `gdpr.Art.17`; `pipeda.Principle.4.5`, `swiss-nlpd.Art.32`,
  `soc2.CC6.5`, `soc2.P4.3`, `soc2.C1.2`): unchanged by the backup
  addition, recorded on `gdpr.Art.17`.
- **De-identification** (`hipaa-privacy.164.514(c)`, `iso-27001.A.8.11`,
  `gdpr.Art.4`): no change to what the platform stores; the per-user
  backup copies the blinded values the core already held.
- **Subprocessors** (`gdpr.Art.28`): the new mail goes through the
  SMTP relay already listed (username, namespace label, reason).
Also updated: `docs/pryv-primitives.md` (`external-id-index`: sign-in
modes, admin release, backups, core rename, residual remedy, compliance
role; `backup-restore` entry), `context/core-affinity-architecture.md`
(core-to-core calls, rename; B.7),
`context/operator-backup-coverage.md` (B.11),
`context/rate-limiting-and-dos-protection.md` (`not-holder` refusals in
the budget). B.2, B.3, B.5, B.6, B.8 (forced mode adds a check on
`/reg/access` acceptance, not a token-class change on a consent-bearing
method), B.9, B.10: none. **Re-walk at the release**: replace "the
release after 2.0.0-rc.59 (expected 2.0.0-rc.60)" with the released
name in `gdpr.Art.12`, `Art.17`, `Art.25`, `Art.32`,
`hipaa-security.164.312(b)`, `iso-27001.A.8.13`, `A.8.15`,
`docs/pryv-primitives.md`, `context/core-affinity-architecture.md`,
`context/operator-backup-coverage.md`, and discharge the Section C
clause (per-user backup).

**Re-walked 2026-10-26 at the release**: the next release is
open-pryv.io 2.0.0-rc.60 (release commit `f3db0564`, deployed on
pryv.me the same day), with no change to its content since the walk
above. Every row and note listed above now names 2.0.0-rc.60; the
Section C clause (per-user backup) is discharged.

**Test codes added 2026-10-27**: the open-pryv.io two-core suite now
runs its cores as a real multi-core platform; `[2C56]` (holder of core
B accepted on core A, checked on B) and `[2C57]` (non-holder of B
refused on A) cover forced mode across cores end to end. Cited in
`gdpr.Art.32` (the record-bound sign-in bullet; the tests list only
accepts codes starting with a letter, so the `2Cxx` codes stay in prose). No
claim changes: the behaviour shipped in 2.0.0-rc.59; also checked by
hand on pryv.me (2.0.0-rc.61) the same day.

**Pre-release walk 2026-10-29 for account auto-deletion (released in
open-pryv.io 2.0.0-rc.66, 2026-10-30; `ACCOUNT-AUTO-DELETION` in Section A,
where the release walk is recorded)**. New methods
`account.getAutoDeletion` / `account.setAutoDeletion` (personal token, both
audited; set refused to delegation-derived accesses, password required to arm
or shorten), `features.autoDeletion` in service info, new error ids
`auto-deletion-*`, a server-written audit action `account.autoDeletion.erase`.
Rows of the B.1 families walked:
- **Erasure** (`gdpr.Art.17`, `ccpa.1798.105`, `pipeda.Principle.4.5`,
  `swiss-nlpd.Art.32`; SOC 2 `CC6.5`, `P4.3`, `C1.2`): all chipped (scheduled
  erasure through the same path); chips discharged at the release.
- **Access control** (`hipaa-security.164.312(a)(1)`, `soc2.CC6.1`,
  `soc2.CC6.3`): walked without change (no new access path; the new
  delegate refusal and password step-up are recorded under `gdpr.Art.32`).
- **Audit** (`hipaa-security.164.312(b)`, `iso-27001.A.8.15`, `soc2.P6.2`):
  walked without change (two more audited methods; the erasure audit row is
  recorded under `hipaa-security.164.316(b)(2)(i)`).
- DSAR, rectification and restriction families: unchanged.

**Walked 2026-11-09 for open-pryv.io 2.0.0-rc.64 to 2.0.0-rc.77** (the OAuth2
arc; full record under B.9). New API methods `account.addressAliases.create`
(`POST /{username}/account/address-aliases`), `.list` (`GET`) and `.delete`
(`DELETE .../{alias}`), rc.76: personal token only (`403 forbidden`
otherwise), server-chosen names, at most 10, audited like any API call,
delete withdraws the grant that adopted the alias `[OPAL1]`..`[OPAL4]`. New
OAuth2 routes (not API methods): `POST /oauth2/revoke`,
`POST /oauth2/introspect`, `GET /.well-known/openid-configuration`,
`GET /oauth2/jwks` (rc.69), `POST /oauth2/authorize/offer` (rc.68), the
token-exchange grant on `/oauth2/token` (rc.73). Rows: access control
(`hipaa-security.164.312(a)(1)`, `soc2.CC6.1`, `soc2.CC6.3`) and audit
(`hipaa-security.164.312(b)`, `iso-27001.A.8.15`, `soc2.P6.2`) updated as
listed under B.9; DSAR, rectification, erasure and restriction families
walked without change (address aliases are deleted with the account like
any alias).

**Walked 2026-11-13 for open-pryv.io 2.0.0-rc.84** (tag `2.0.0-rc.84`,
commit `d059c8c2`; released and deployed the same day) and the reference
account app app-web-user-account 0.34.0 (same day). No Section A slug and
no `planned:` chip involved (none queued on the rows below; the
`AUDIT-LOG-CHAINING` chips on the audit and integrity rows are about the
audit log's own tamper evidence and stay); no tier shift; `reviewed_at`
left unchanged. What shipped:
- **New response field on existing methods, owner only**: `accesses.get`
  and `accesses.getOne` return `usage: { total, reads, writes, session,
  other, byMethod }` (approximate lifetime call counts, written after each
  reply; a batch counts its inner calls) on each access and deletion
  record, and on the `getOne` head, to a personal access (the owner's or a
  delegate's) only; app and shared callers never get it; absent when
  `accessTracking.isActive` is off; read-only (refused at creation and
  update); not part of the access `integrity` `[AUG1]`..`[AUG8]`,
  `[AUGS]`, `[AUGC]`, `[ACUS1]`, `[ACUS2]`. History snapshots no longer
  expose the raw `calls` counters `[AUG5]`. Audit side: a batch is one
  `callBatch` row beside its inner rows `[QK5F]`. The account app shows
  the counts on an Activity card per access and adds a linkable Audit
  trail tab (`/account/audit`, filters `app`, `access`, `from`, `to`,
  `kind`, `action`), app tests `[ACTV]`, `[TRLP]` (prose only: the
  validator resolves open-pryv.io codes).
- **Access integrity fix**: the `integrity` of an updated access verifies
  on the API's returned form (it did not since the composite-id format);
  stored values recomputed once at upgrade (PostgreSQL migration, SQLite
  one-shot pass; a row is rewritten only when it holds the previous
  form's value); `compute()` and `bin/integrity-check.js` honour
  `integrity.algorithm` `[AIWA]`, `[AIWB]` (`[AIWF]`..`[AIWZ]`,
  `[AIWQ]`).
- **New config key** `account.storageUsed.intervalHours` (B.11 below).

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| gdpr | Art.15 | detail: per-access `usage` for the subject (owner only, deletion records included), summary vs audit record, account app Activity card and Audit trail tab | `AUG1`, `AUG3`, `AUG4` | `accessTracking.isActive` |
| soc2 | P5.1 | overview: the subject's `accesses.get` reports per-access call counts | `AUG1`, `AUG3` | |
| soc2 | P6.2 | overview: per-access counts for the owner, a summary of each recipient's use, not a substitute for the audit log | `AUG1`, `AUG3`, `AUG4` | |
| soc2 | P6.7 | overview: the account app's Audit trail tab and per-access counts as a self-service view of the accounting | none (app codes in prose) | |
| hipaa-security | 164.312(b) | new "account owner's examination" paragraph: `usage`, batch counting, the account app's Activity card and Audit trail tab | `AUG1`, `AUG2`, `AUG3`, `QK5F` | |
| iso-27001 | A.8.15 | new "analysis by the account owner" paragraph; operator-side analysis stays the operator's | `AUG1`, `AUG3` | |
| hipaa-security | 164.312(c)(2) | new "accesses, and the configured algorithm" paragraph: access checksum verifiable after an update since rc.84, one-time recompute, `usage` outside the hash, `integrity.algorithm` honoured by the event checksum and the check | `AIWF`, `AIWG`, `AIWK`, `AIWM`, `AIWN`, `AIWR`, `AIWS`, `AIWU`, `AIWW`, `AIWZ` | |

Also updated: `docs/pryv-primitives.md` (`access`: owner-visible
`usage`, checksum verifiable after an update),
`context/access-versioning.md` (counters as `usage`, snapshots without
counters, new section "Integrity of an access version").

Walked without change:
- **DSAR, other rows** (`hipaa-privacy.164.524`, `ccpa.1798.110`,
  `pipeda.Principle.4.9`, `swiss-nlpd.Art.25`, `gdpr.Art.20`):
  "the subject reads everything via the standard API, accesses
  included" still holds and the detail sits on `gdpr.Art.15` (which
  `ccpa.1798.110` derives from); `usage` is server-derived usage metadata,
  not data the subject provided, so nothing new to port.
- **Accounting of disclosures** (`hipaa-privacy.164.528`,
  `164.528(b)`): the row describes the audit log as the substrate and
  derives the §528 subset (TPO excluded) itself; lifetime counts carry
  no date, purpose or TPO split, so they add no accounting field. The self-service view is recorded on `soc2.P6.7`.
- **Records of processing** (`gdpr.Art.30`): register derivation from
  accesses and the audit trail unchanged.
- **Access control** (`hipaa-security.164.312(a)(1)`, `soc2.CC6.1`,
  `soc2.CC6.3`): no new grant path; `usage` is withheld from app and
  shared callers, which still read their own counters through
  `getAccessInfo`.
- **Rectification, erasure, restriction**: not touched (`usage` is
  read-only and goes with the access).
- **Integrity, other rows** (`hipaa-security.164.312(c)(1)`,
  `soc2.PI1.4`, `soc2.PI1.5`, `gdpr.Art.32` §1(b) / "Integrity of stored
  records", `iso-27001.A.8.15`): they describe event integrity, the audit
  row's event checksum and concurrent writes; none claims that an
  access's checksum is client-verifiable, so the fix is recorded on
  `hipaa-security.164.312(c)(2)` only.
B.2, B.3, B.4 (no new primitive: `access`, `audit` extended), B.5, B.6,
B.8 (no token-class change on a consent-bearing method), B.9, B.10: none.

**Walked 2026-11-16 for open-pryv.io master `f228b13a` (unreleased at the
walk; expected in 2.0.0-rc.86, rc.85 being a SQLite hotfix without it: fix
the version in the rows below if the tag differs)** and app-web-user-account main `4b2f419` (unreleased). No Section A
slug and no `planned:` chip involved (the `AUDIT-LOG-CHAINING` chips are about
tamper evidence and stay); no tier shift; `reviewed_at` left unchanged. What
changed:
- **New API method** `audit.getSummary` (`GET /{username}/audit/summary`,
  https://github.com/pryv/open-pryv.io/issues/169): the audited calls of the
  account counted per `hour` / `day` / `week` over `fromTime`..`toTime`, in an
  IANA `timezone`, optionally for 1 to 50 `accessIds` (a composite
  `<id>:<serial>` counts one version), as dense buckets `{ time, total, reads,
  writes, session, other, errors }`; the batch envelope is not counted; same
  method classes as the rc.84 `usage` `[ASM1]`, `[ASM2]`, `[ASM3]`, `[ASMC]`,
  `[ASM8]`. Personal callers only (owner or delegate), app and shared
  refused, a read on the whole audit store included `[ASM4]`, `[ASM5]`;
  `unavailable-method` when the audit trail is off `[ASM7]`; the call is
  audited as a read `[ASM9]`; bounded work (budget, two concurrent reads, a
  short queue, refused rather than partial) `[ASMB]`, `[ASME]`, `[ASMF]`.
- **Reference account app**: the access page's Activity chart and a new
  chart over a chosen period on the Audit trail tab are counted by the core,
  with a fallback to counting `events.get` rows on older cores (app tests
  `[ACT8]`, `[ACT9]`, `[TRSM]`, prose only).

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| gdpr | Art.15 | detail: activity over time for the subject (personal callers, account or chosen accesses) | `ASM1`, `ASM2`, `ASM3`, `ASM4` |
| hipaa-security | 164.312(b) | "account owner's examination": counted over a period, batch envelope not counted, call audited, app charts | `ASM1`, `ASM2`, `ASM4`, `ASM9` |
| iso-27001 | A.8.15 | "analysis by the account owner": counts per hour / day / week | `ASM1`, `ASM4` |
| soc2 | P5.1 | overview: the subject's calls counted over a period | `ASM1`, `ASM4` |
| soc2 | P6.2 | overview: when each recipient used its grant, still a summary of the record | `ASM2`, `ASM3` |
| soc2 | P6.7 | overview: the account app's charts over a chosen period (next app release) | none (app codes in prose) |

Walked without change:
- **Accounting of disclosures** (`hipaa-privacy.164.528`, `164.528(b)`): the
  counts carry dates but no purpose, recipient data scope or TPO split, so the
  row's derivation from the audit log is unchanged; the self-service view is
  on `soc2.P6.7`.
- **DSAR, other rows** (`hipaa-privacy.164.524`, `ccpa.1798.110`,
  `pipeda.Principle.4.9`, `swiss-nlpd.Art.25`, `gdpr.Art.20`): the summary is
  derived from the audit log the subject already reads; nothing new to port.
- **Access control** (`hipaa-security.164.312(a)(1)`, `soc2.CC6.1`,
  `soc2.CC6.3`): no new grant path; the method is refused to app and shared
  callers.
- **Rectification, erasure, restriction, integrity**: not touched (read-only,
  computed on demand, nothing stored).
B.2, B.3, B.4 (no new primitive), B.5, B.6, B.8, B.9, B.10, B.11 (no new
config key): none.

**2026-11-21, erasure ledger (open-pryv.io `83e14c94`)**: new admin
methods `system.erasures.list` (`GET /system/admin/erasures`) and
`system.erasures.get` (`POST /system/admin/erasures/lookup`, answering
`erased`, `erasures`, `keyId`, `otherKeyRecords`), admin key, audited
without a user `[ERLA1]`..`[ERLA6]`. The erasure family fired;
the walk and the rows are recorded under B.11 ("Walked 2026-11-21 for the
erasure ledger") and Section A `ERASURE-LEDGER`.

**2026-11-23, effective configuration (open-pryv.io `21fd8085`, the
release 2.0.0-rc.90)**: new admin method `system.getEffectiveConfig`
(`GET /system/admin/config/effective`, `?digest=true`; reference entry
`config.effective.get`), admin key, `404` without it, audited without a
user, never cached `[CFE1]`..`[CFE8]`. Read-only, no subject data: the
DSAR, rectification, erasure and access-control families are not
touched. The walk and the rows are recorded under Section A
`CONFIG-EFFECTIVE-EXPOSURE` (all five chips discharged). B.11 not fired
(no new config key). The same merge makes a production core refuse the
admin key and files-read secret values published in the open-pryv.io
repository (as it already refused the published PII pepper): no row
claims otherwise, none changed.

**2026-11-24, lost audit records (open-pryv.io `12b43736`, the release
2.0.0-rc.90)**: new admin method `system.getAuditStatus` (`GET
/system/audit-status`, admin key, `404` without it, not audited, never
cached): counts by kind and cause of the audit records the core could
not write since it started, no method, account or message
`[ALRW1]`..`[ALRW8]`. Read-only, no subject data: the DSAR,
rectification, erasure and access-control families are not touched. The
audit family fired: `hipaa-security.164.312(b)` (detail, tests),
`hipaa-security.164.308(a)(1)(ii)(D)`, `hipaa-privacy.164.528`,
`iso-27001.A.8.15` and `gdpr.Art.5` say that a record that cannot be
written is logged and counted, and not recovered. No row claims that no
record is lost. No tier shift, no chip, no new config key. Emitted
surface: B.10 of the same date. Corrected in the same walk: `diga` audit
row, `hds.Activity.3` audit sub-control, `gdpr.Art.30` technical,
`context/per-engine-isolation.md` named SQLite as the only audit storage.
Same date, 2.0.0-rc.90 too: in-process API calls (a
delivery to an account of the same core, the one-time secrets, the writes of
an OAuth consent) are recorded `[IPAU1]`..`[IPAUA]`, and no audit row stays
under an erased id on the PostgreSQL audit engine `[AGPE1]`..`[AGPE6]`,
`[AGPG1]`..`[AGPG4]` (`hipaa-security.164.312(b)` with a correction of
record, `gdpr.Art.17`). Telemetry is sent at a worker's normal stop
`[OBSF1]`, `[WSTP1]`: same emitted surface, B.10 not fired. New audit action
`sso.failed` `[SSOE10]` (`hipaa-security.164.312(b)`, `soc2` federated sign-in).
Also corrected, with no code change behind it: "every API call is audited"
and "invariant, no opt-out" (the rows above, `gdpr.Art.25`, the
`audit` primitive which now states the scope, `docs/implementer-faq.md`
and five context notes).

**Walked 2026-11-23 for the auto-deletion support reset (unreleased at the
walk; open-pryv.io 2.0.0-rc.90)**: open-pryv.io
`52a79dee`, review follow-ups `84a5ce67`, `9c023cf0`, `c57e403c`, `447c063c`,
`7469d95f`, merged on master `98b286d5`. The rows say "the release after open-pryv.io
2.0.0-rc.89": name the tag once it is cut. Section A `ACCOUNT-AUTO-DELETION`
gains a dated note; no `planned:` chip discharged or added (the 5 transfer
chips stay, the transfer being unreleased); no tier shift; `reviewed_at`
left unchanged. Triggers: B.1 (one new admin method, one new audit action,
no new error id); no new config key (B.11: none; the mail template
`account-deletion-scheduled` gains two variables, `BY_OPERATOR` and
`OPERATOR_REASON`, with an upgrade note to set the stored template again).
What changed:
- **New API method** `system.autoDeletion.reset` (`POST
  /system/admin/auto-deletion/clear`, admin key, `404` without it, body
  `{ username, reason, removeSetting? }`, the reason 1 to 500 characters)
  `[ADCL1]`, `[ADCL2]`: by default the pending schedule restarts from now
  with its full period, reminders and minimum notice, as a sign-in would,
  the policy (operator preset or the holder's own period) unchanged
  `[ADCL3]`, `[ADCL4]`, `[ADCLA]`, `[ADCLK]`; a holder's own date is
  refused (`400 invalid-operation`, `data.reason: "date-schedule"`)
  `[ADCL5]`; `removeSetting: true` removes the holder's own schedule
  (their erasure request: on their verified request only) `[ADCL6]`,
  `[ADCLT]`; `never` is never removed `[ADCL7]`; nothing pending, or a
  repeated call: no change, no mail, no trail entry `[ADCL8]`,
  `[ADCL9]`; an erasure already started, or starting while the call runs:
  refused `erasure-in-progress` `[ADCLH]`, `[ADCLX]`, `[ADCLX2]`. A claim
  window not claimed yet is cancelled as a use of the account would, the
  beneficiary told, a pending claim invite withdrawn `[ADCLB]`, `[ADCLC]`,
  `[ADCLD]`, `[ADCLF]`, `[ADCLU]`, `[ADCLV]`, `[ADCLG]`; once the
  claimant controls the account the transfer completes, `409
  auto-deletion-transfer-claimed` `[ADCLE]`, `[ADCLW]`. The account on
  another core: `307` to that core `[ADCLM]`. Audited without a user (the
  call) and in the account's own trail (`account.autoDeletion.resetByAdmin`:
  what was pending, what is now, the reason, no address) `[ADCLI]`; the
  holder is mailed with the reason as written, `notified: "audit-only"`
  when they cannot be `[ADCL4]`, `[ADCLJ]`, `[ADCLN]`.
- **Sweep fix**: the sweep reads the holder's setting, the schedule row
  and the transfer record again right before an erasure, a claim window
  opening, its end or its cancellation, and a last time once the erasure
  is recorded as in progress; a change made meanwhile stops that
  account's pass `[ADCLR]`, `[ADCLY]`, `[ADCLZ]`, `[ADCLQ]`, `[ADCLO]`,
  `[ADCLL]`. It never writes its schedule row over one changed since it
  read it `[ADCLS]`. Before, such a change could be ignored or written
  over, and the account erased.
- **Account transfer, an ended transfer's invite** (part of the merged,
  unreleased transfer): the owner's core accepts a delegation invite sent for a transfer only while
  that transfer is claimed by the invited account, checked before the
  control access is created and again once the relationship is active;
  otherwise `410`, the invite withdrawn on both cores `[ADCLP]`,
  `[ADTI1]`, `[ADTI3]`, `[ADTI4]`, `[DACK1]`..`[DACK5]`. Ordinary
  delegation invites unaffected `[ADTI2]`.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| gdpr | Art.17 | detail: two new paragraphs, "Changes during a sweep pass" and "Stopping a pending deletion for a holder (support)" (restart by default, a holder's date refused without `removeSetting`, mailed, trail entry, residual risk of a request not from the holder) | `ADCL3`, `ADCL5`, `ADCL6`, `ADCLH`, `ADCLI`, `ADCLR`, `ADCLS`, `ADCLQ` |
| gdpr | Art.5 | detail, §1(e) auto-deletion paragraph: a per-account exception to your preset is yours to grant, by the support reset | `ADCL3` |
| gdpr | Art.32 | detail, transfer bullet (planned, chip kept): the claim-invite check, codes in prose only | none (`ADCLP`, `ADTI1`..`ADTI3`, `DACK1`, `DACK3`, `DACK5` in prose) |
| hipaa-security | 164.312(b) | detail: new paragraph, the administrator's reset recorded without a user and in the account's trail | `ADCLI`, `ADCLW` |

No config keys added. Codes of the unreleased transfer stay in prose
(as its other codes), to be moved into `tests:` at the transfer release
(proposal "At release (transfer)", step 6).
Also updated: `context/data-retention-operator-owned.md` (sweep re-read;
"Legal hold": the support reset, which postpones and does not hold; the
"admin method to clear a schedule is later work" sentence removed),
`docs/pryv-primitives.md` `account-auto-deletion` (sweep re-read, new
"Support reset" bullet; the transfer said "designed, not implemented",
now "implemented, not released"), `proposals/account-auto-deletion.md`
(history line, transfer release step 6).
Walked without change:
- **Erasure, derived and sibling rows** (`ccpa.1798.105`,
  `pipeda.Principle.4.5`, `swiss-nlpd.Art.32`, `soc2.CC6.5`, `soc2.P4.3`,
  `soc2.C1.2`, `iso-27701.A.7.4.5`, `iso-27001.A.8.10`): they state the
  scheduled deletion and defer to `gdpr.Art.17` / `gdpr.Art.5`, where the
  reset and the re-read are described; none claims an operator cannot
  stop one account's schedule.
- **Retention** (`soc2.P4.2`): retention of personal information inside
  accounts stays the operator's job; the per-account exception is a
  support act, recorded on `gdpr.Art.5`. Tier kept.
- **Transparency** (`gdpr.Art.12`, `gdpr.Art.13`): the holder is told by
  the existing confirmation mail, now naming the support and its reason
  `[ADCLN]`; the Art.13 §2(a) preset notice is unchanged.
- **Audit, other rows** (`iso-27001.A.8.15`, `soc2.CC7.2`,
  `iso-27701.A.7.4.7`): the admin call is audited like the other `/system`
  admin methods; the per-account trail entry is recorded on
  `hipaa-security.164.312(b)`, where the external-id release precedent is.
- **Access control and delegation** (`hipaa-security.164.312(a)(1)`,
  `164.312(d)`, `soc2.CC6.1`, `CC6.2`, `iso-27001.A.5.15`, `A.5.16`,
  `gdpr.Art.8`): their delegation text does not yet describe a
  controller set by a transfer claim (walked at the transfer release, per
  the proposal); ordinary delegation invites are unchanged `[ADTI2]`.
Transport, response-header, platform DB and backup rows: not affected.
B.2 to B.11: none (no new primitive: `account-auto-deletion` extended).

**Walked 2026-11-25 for open-pryv.io branches merged that day** (audit of
the server's own access writes, SQLite base with PostgreSQL audit, rqlite
10.7.5; named "open-pryv.io 2.0.0-rc.90" until the tag).
Three audit actions without an API method: `accesses.created`,
`accesses.changed`, `accesses.deleted` (type `audit-log/access`). Rows:
`hipaa-security.164.312(b)` (the rule and its exceptions),
`hipaa-privacy.164.528` (the rows do not record path parameters: the
earlier "query/path params" was wrong), `gdpr.Art.17` (the erased-account
residual of that pairing), `iso-27001.A.8.14` (rqlite version,
platform writes answered without a result). `breach-scope` reports list the
new records and do not count them as calls. No tier change. Prose only: the
test codes join `tests:` at the tag.

**Walked 2026-12-01 for platform administrators, the platform trail and
OAuth control levels (open-pryv.io 2.0.0-rc.91 to 2.0.0-rc.96, all
released; rc.96 deployed 2026-12-01)**. One walk over six releases:
- rc.91 (2026-11-27): setup state and one-time setup code, built-in
  setup page `/system/setup/`, administrator sessions (`AdminSession`,
  second factor, step-up), claim codes, role `owner`, origin rule on
  `/system`, `auth.adminAccessKeyScope: break-glass`; OAuth
  `oauth.clientRegistration.mode: delegated`, validation levels and
  badges in the consent offer and the grant stamp, per-level policies;
  `bin/admin.js`.
- rc.92 (2026-11-28): six roles and scopes, `admin.localPolicy`, role
  management (`PUT` / `GET /system/admin/roles/...`), the per-core
  platform trail (`audit.platformTrail.filter`, `GET
  /system/admin/audit`), method ids for every `/system` route, platform
  configuration in the platform store, `admin.lockdown`, OAuth review
  over HTTP (`/system/admin/oauth`), `POST /oauth2/clients/validation`.
- rc.93 (2026-11-30): invitations, observability and DNS records from an
  administrator session, `ifRev`, per-core pins, the OAuth registration
  policy keys in the platform store, `bin/init.js` lockdown profiles and
  admin key scope question.
- rc.94 (2026-12-01): developer API (`oauthApps.*`, `oauthPublisher.*`),
  submissions and decision notices.
- rc.95 (2026-12-01): security fix, delegate tokens refused on the
  administrator routes; no administration while delegated; a role is
  granted to an existing account only.
- rc.96 (2026-12-01): `users:erase` (`POST /system/admin/users/erase`),
  reads of the platform trail recorded, separation of duties in OAuth
  review (`403 review-conflict-of-interest`), client list filters. Team
  members of the owner's account are covered from 2.0.0-rc.98 (not yet
  released): see Section A "OAuth review: separation of duties covers
  team members of the owner's account", and the active delegates of those
  members from the same release: see Section A "OAuth review: separation
  of duties covers the delegates of team members".
- Platform portal (app-web-platform-portal 0.1.0 to 0.4.0) served by the
  cores through `hostedSites`; account app badges in
  app-web-user-account 0.38.0 / 0.39.0.

Public evidence: CHANGELOG-v2 of open-pryv.io (the six sections), and on
the developer site "First boot and administrators", "Roles, scopes and
local policy", "Administration audit trail", "Platform configuration",
"OAuth control levels and app review", "Review apps and publishers",
"Publish an app", "The platform portal", "Serving the portal" (all live
since the publish after 2.0.0-rc.96). New primitives
`platform-administrators` and `oauth-control-levels` (B.4). No `planned:`
chip added or discharged (none was queued for these surfaces); Section A
`CONFIG-EFFECTIVE-EXPOSURE` updated (its portal view shipped).
`reviewed_at` left unchanged on reviewed rows.

| Scope | Ref | What changed | Tier |
|---|---|---|---|
| iso-27001 | A.8.2 | overview rewritten (no longer "the admin key is the root credential"); detail: allocation, use, admin key paragraphs; docs, config keys, tests | configurable kept; `pryv_effort_saved` medium to **high** |
| iso-27001 | A.5.15 | overview sentence; detail: "Access rules for administration" (permissions, scopes, local policy, origin rule, OAuth registration policy) | kept |
| iso-27001 | A.5.16 | detail: "Platform administrators are the exception" (roles held by Pryv); OAuth identity paragraph no longer says every client is operator-registered | kept |
| iso-27001 | A.5.18 | detail: "Administrators' rights" (provision, review, removal) | kept |
| iso-27001 | A.8.15 | overview sentence; detail: "Platform trail of administration acts" | kept |
| iso-27001 | A.8.9, A.8.10 | effective configuration and erasure ledger also readable by an administrator with the permission | kept |
| soc2 | CC6.1 | "curated-only" sentence replaced (both modes); new "Administrators" paragraph | kept |
| soc2 | CC6.2 | "OAuth2 client credential issuance is curated" rewritten (curated default, `open` refused); new "Delegated registration" and "Administrators' credentials" paragraphs; metadata-document levels | kept |
| soc2 | CC6.3 | overview: roles now held by Pryv for administration; detail: roles, scopes, local policy, separation of duties | kept |
| hipaa-security | 164.308(a)(3)(ii)(C) | detail: termination of administrators | kept |
| hipaa-security | 164.308(a)(4)(ii)(B) | detail: authorization of administrators | kept |
| hipaa-security | 164.308(a)(4)(ii)(C) | detail: establishment, review, modification of roles | kept |
| hipaa-security | 164.312(a)(2)(i) | detail: administration acts attributed to an account; the admin key in `full` identifies no person | kept |
| hipaa-security | 164.312(a)(2)(ii) | overview and detail rewritten: break-glass scope, review after use in the platform trail | configurable kept |
| hipaa-security | 164.312(b) | detail: "Platform trail of administration acts"; ext-id and auto-deletion paragraphs note the trail | kept |
| hipaa-security | 164.312(d) | detail: "Administrators authenticate as themselves" (with the rc.95 fix); registry clients registered by developers | kept |
| gdpr | Art.7 | detail: "Who vouches for the app" (levels, badges, stamp, policies, review separation) | kept |
| gdpr | Art.30 | detail: the platform trail as a processing to list; recipients of the erasure ledger and the effective configuration | kept |
| gdpr | Art.32 | delegated-app bullet (no longer "curated-only"); new "Administrator access" bullet | kept |
| gdpr | Art.35 | effective configuration readable by an administrator with the permission | kept |
| gdpr | Art.39 | DPO monitoring: the `auditor` role reads the platform trail, not the accounts' own trails (also `docs/implementer-faq.md`) | kept |

Walked without change:
- **`hipaa-security.164.312(a)(1)`, `iso-27001.A.8.5`**: data-access
  control and user authentication; administrators are covered on the
  rows above, which these point to through `soc2.CC6.1`.
- **`iso-27001.A.8.3`**: information access restriction for data;
  administrator permissions reach accounts only through the listed
  routes (no data read by role).
- **`soc2.CC7.2`, `iso-27701` audit rows, `hipaa-privacy.164.528`**:
  they cite the per-user audit; the platform trail is described on
  `iso-27001.A.8.15` and `hipaa-security.164.312(b)`.
- **`gdpr.Art.17`**: `users:erase` performs the same erasure as
  `DELETE /users/:username` with the admin key (same ledger, trigger
  `admin`); the row's erasure paths are unchanged in substance. Its
  "admin key" mentions stay true in scope `full`.
- Other rows naming "with the admin key" for a route (external ids,
  auto-deletion reset, erasure ledger, delegation invite): true in scope
  `full`; under `break-glass` those routes need an administrator session
  (`customer-resources/admin-roles` lists the permission of each).
  Not rewritten one by one; the general statement is on
  `iso-27001.A.8.2` and `hipaa-security.164.312(a)(2)(ii)`.
- Not walked here: the rc.96 security fix on consent revokes
  (`consent/revoke-cmc` refused at write) and the `create-only` access
  creation rule, which belong to the CMC rows' own walk.

**Walked 2026-12-02 for open-pryv.io master `f832cdca` (merged since
2.0.0-rc.97); released 2026-12-03 in 2.0.0-rc.98, tag on `195e7bbd`.**
Public evidence: CHANGELOG-v2 "Unreleased" on master. Commits: delegation
merge `fec4ebcd` (`8e800eb0`..`86209c60`), CMC ledger read and backup usage
`37011718`, EDNS(0) `92ed3113`, OAuth offer scopes `6e8a4791`, managed store
listing and root mint `b653a006`, account list fields `6adf45d5`,
`reconcile-user-cores --fields` and integrity reservation `541583d0`..
`ac042109`, accepter app-code, `none` entries and CMC docs `168e3939`,
`93917e03`, `fad36614` (merge `c4adaddd`, then `fa85aa56`), dependency
`b4c07a62`. The OAuth review member rules of the same release are walked in
Section A (two entries, merge applied the same day). No Section A slug, no
`planned:` chip, no tier shift; `reviewed_at` left unchanged. Codes joined
`tests:` at this walk (the validator resolves them against master). What
changed:
- **New error id `delegation-chain-not-allowed`** (403, security,
  behaviour change for delegate tokens): a delegate token used on the
  account it manages is refused a delegate token for, the acceptance of an
  invite for, and the creation of, an account that account controls, also
  in a batch call; one level works as before; every client-facing
  delegation method is classified at boot `[DCN1]`..`[DCN7]`. A chain
  token obtained before the upgrade does not expire on its own (operator
  action in the rows and the context note).
- **Access credential rule** (security): delegation's internal accesses
  are listed by `accesses.get` / `accesses.getOne` without `token` and
  `apiEndpoint` to every caller but the access itself `[DNT1]`..`[DNT5]`,
  `[ADCR2]`; app ids starting with `delegation:` are refused at sign-in and
  registration (`400 invalid-operation`) `[DRAP1]`, `[DRAP2]`, `[DGC07]`; a
  client-written `clientData.delegation` is refused also with delegation
  off (`delegation-clientdata-forbidden`) `[DFRG1]`..`[DFRG3]`.
- **Embedded DNS: EDNS(0)**; UDP answers may reach 1232 octets, and every
  UDP answer above 512 octets counts against the per-network response
  rate limit whatever the name `[DNE01]`..`[DNE12]`, `[DNW19]`..`[DNW29]`
  (limits: B.11 below).
- **Managed storage fixes**: `streams.get` at `:_managed:` lists the
  readable part of the store instead of `403` `[MGU14]`..`[MGU16]`;
  `bin/admin.js managed-storage root create` prints the token and refuses
  without an API endpoint, the root route answers `400` there (was `500`)
  `[MGS8]`, `[MGS9]`.
- **Behaviour changes, not security**: a `none` permission needs no
  `defaultName` and never creates or untrashes a stream
  `[NONE1]`..`[NONE7]`; the accepter's CMC `appCode` comes from the
  offer's stream, not the self-declared `requesterMeta.appId`
  `[CNAC1]`, `[AOAC1]`..`[AOAC3]`, `[HAAC1]`, `[BCAC1]`, `[BCAC2]`; an
  OAuth app-account client's two `cmcOffers` on one scope stream end each
  other's grant, now warned (no refusal) `[PMRG18]`, `[OCLI25]`.
- **Operator tools**: `reconcile-user-cores --fields` and the single-core
  recovery runbook `[RCF1]`..`[RCF16]`; the platform integrity check no
  longer reports a pre-registered account's reservation `[PIRV1]`,
  `[PIRV2]`; the CMC member ledger retries a failed read once and logs it
  `[MA37]`; `bin/backup.js --help` lists the restore exit codes correctly
  (no behaviour change).
- **Administration**: `GET /system/admin/users` carries the account
  fields marked shown (`isShown`), never the hidden ones nor the password.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| hipaa-security | 164.312(a)(1) | delegate-token paragraph: one level, the operator action for chain tokens, credentials not listed, reserved app ids, marker refused with delegation off | `DCN1`..`DCN6`, `DNT1`..`DNT3`, `DRAP1`, `DRAP2`, `DFRG1`, `DFRG2` |
| hipaa-security | 164.312(d) | delegation's accesses listed without credentials; reserved app ids | `DNT1`, `DNT2`, `DRAP1`, `DRAP2` |
| hipaa-security | 164.308(a)(4)(ii)(B) | the CLI root mint of rc.97 and its fix | `MGS8`, `MGS9` |
| gdpr | Art.32 | delegate-account bullet: one level, credentials, reserved app ids, marker | `DCN1`, `DCN6`, `DNT1`, `DNT2`, `DRAP1`, `DFRG2` |
| gdpr | Art.8 | the guardian's authority does not pass to the guardian's delegates | `DCN1`, `DCN6` |
| gdpr | Art.20 | the store-root listing the export starts from: rc.97 limit and fix | `MGU14`, `MGU15` |
| gdpr | Art.15 | pointer to Art.20 for that listing | none |
| iso-27001 | A.5.15 | delegate-token paragraph: one level | `DCN1`, `DCN2`, `DCN3`, `DCN4`, `DCN6` |
| iso-27001 | A.8.13 | new paragraph: a platform store lost or partly restored (`--fields`, runbook, integrity reservation) | `RCF1`, `RCF2`, `RCF3`, `RCF5`, `RCF10`, `RCF15`, `PIRV1`, `PIRV2` |
| iso-27001 | A.8.21 | EDNS(0) and the metering of UDP answers above 512 octets | `DNE01`, `DNE07`, `DNE08`, `DNE11`, `DNE12` |
| soc2 | CC6.1 | delegate-account path: one level, credentials, reserved app ids | `DCN1`, `DCN5`, `DCN6`, `DNT1`, `DNT2`, `DRAP1` |

Also updated: `docs/pryv-primitives.md` (`delegation`: "One level only";
`permissions`: masking with `none`; `managed-storage`: the listing and the
CLI), `context/delegation-model.md` (new section "One level only: no
chains of delegates"), `context/cmc-consent-primitives.md` ("One app-code
on both sides"; the OAuth offer scope rule), and
`context/rate-limiting-and-dos-protection.md` (EDNS(0) metering).

Walked without change:
- **Other delegation rows** (`iso-27001.A.5.16`, `A.5.17`, `A.8.5`,
  `hipaa-privacy.164.502(g)`, `gdpr.Art.7`): they describe one
  delegate's owner-equivalent control and its teardown, still true; the
  one-level rule and the credential listing are on the rows above.
  `iso-27001.A.5.17` keeps the sealed record credentials; the accesses'
  own credentials are on `hipaa-security.164.312(d)`.
- **Audit rows** (`hipaa-security.164.312(b)`, `iso-27001.A.8.15`): a
  refused delegation call is audited like any refused call; no new audit
  method.
- **`none` level** (`iso-27001.A.8.3`, `soc2.CC6.3`,
  `hipaa-security.164.312(a)(1)`, `gdpr.Art.18`): they describe `none` as
  hiding a stream, still true; the stream it names is no longer created,
  recorded on the primitive.
- **CMC rows** (`gdpr.Art.7`, `iso-27701.A.7.3.4`): no row names the
  accepter's `appCode`; recorded in the context note as consent-record
  attribution. The member ledger retry `[MA37]` changes no row claim
  (`hipaa-security.164.312(a)(1)` cites `memberLedger.ts` as code only).
- **OAuth rows** (`soc2.CC6.3` `[PMRG2]`, B.9): the replace rule between
  consents on one scope stream predates this release; only the warning is
  new, recorded in the context note.
- **Account list fields**: no row describes what `GET
  /system/admin/users` returns; the list is under `users:read` as before
  and never carries hidden fields. Its test is `[SYAU24]` in the
  2.0.0-rc.98 tag (release-branch commit `28f03c31`; it reused `SYAU8` on
  master at this walk, and master gets the new code with the release's
  merge-back). `SYAU8` stays the platform-trail filter test that
  `iso-27001.A.8.15` and `hipaa-security.164.312(b)` cite. No row cites
  `SYAU24`: no row describes the list.
- **`iso-27001.A.8.6`, `diga.A1.4.3`**: the lookup-answer limit they cite
  is unchanged; the EDNS metering is on A.8.21.
B.2 (no new event type), B.3, B.4 (no new primitive), B.5 to B.10: none.
B.11: below.

At release: replace "2.0.0-rc.98 (not yet released at this walk)" (and "not
yet released at this note's update") by the tag in the rows and notes of
the table and list above, after checking every cited code is in the tag's
test files (`npm run validate` against the tag checkout); rename this
walk's heading line to name the tag and its date. If a change is left out
of the tag (cut from a release branch), remove its sentences and codes.

Applied 2026-12-03: tag 2.0.0-rc.98 on `195e7bbd` (release branch off
master `689a7537`; the only change cut from it is the account transfer,
which this walk does not cover). The release wording is removed from the
rows of the table and from the primitives and context notes listed above;
the heading names the tag. `npm run validate` against the tag's tree: every
cited code resolves. Nothing of this walk is pending.

**Walked 2026-12-02 for the DNS zone in the platform store (open-pryv.io
branch `feat/dns-zone-in-store`, head `4da7fbc8` at this walk); merged to
master (`689a7537`), released 2026-12-03 in 2.0.0-rc.98, tag on
`195e7bbd`.** Public evidence once merged: CHANGELOG-v2 "DNS:
the zone in the platform store", INSTALL.md, `config/default-config.yml`
and `config/lockdown-profiles/gitops.yml` comments, the developer site's
DNS configuration and administrator roles pages. Code on the branch:
`components/business/src/admin/permissions.ts` (`dns:zone` in the owner
and platform-only sets), `components/api-server/src/methods/systemAdminOps.ts`
(`system.dnsRecords.set` / `.delete` checks, `system.dnsZone.get` /
`.refresh`), `components/api-server/src/methods/helpers/dnsRecords.ts`
(guards), `components/business/src/admin/lockdown.ts` and
`lockdownBoot.ts` (`permissions.refused`), `bin/dns-records.js` (trail
records), `components/audit/src/apiMethods/adminOps.ts` (method ids). No
Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Every sentence added says "2.0.0-rc.98 (not yet released at
this walk)"; the test codes stay in prose until the merge (the validator
resolves `tests:` against the default branch). What changed:
- **New admin methods** `system.dnsZone.get` (`GET
  /system/admin/dns/zone`) and `system.dnsZone.refresh` (`POST
  /system/admin/dns/refresh`), `dns:read`: what a core's DNS serves (the
  bare domain type by type with its source, static entries against the
  store, the names the platform answers, cores not ready, a digest)
  `[DNSZ9]`, `[DNSZ16]`, `[DNSZ17]`, `[DNZ6]`.
- **New permission `dns:zone`** (owner only, scope platform, recent
  second factor): writing or deleting the bare domain's row `@`, moving a
  static entry to the store `[DNSZ1]`..`[DNSZ3]`, `[DNSZ7]`, `[DNSZ13]`,
  `[DNSZ14]`.
- **New error ids** `dns-cores-not-ready`, `dns-caa-blocks-certificates`,
  `would-lock-out` (409 guards, the last two with acknowledgements)
  `[DNSZ4]`..`[DNSZ6]`, and `admin-lockdown-permission` (403) `[LK25]`,
  `[DNSZ15]`, `[DNSZ18]`.
- **Audit**: the platform trail keeps the bare domain's values before and
  after and the acknowledgements `[DNSZ10]`; new CLI trail records
  `admin.cli.dnsRecords.set` / `.delete` with the OS user, `adopted`,
  `force`, and a write refused when its record cannot be written
  `[DC11]`..`[DC13]`.
- **Lockdown setting** `admin.lockdown.permissions.refused` (B.11 below)
  `[LK24]`..`[LK26]`.

| Scope | Ref | What changed | Tests added at this walk | To add at the merge |
|---|---|---|---|---|
| iso-27001 | A.8.2 | allocation: `dns:zone` split out of `dns:write`, the guards, lockdown by permission | none | `DNSZ1`, `DNSZ2`, `DNSZ3`, `DNSZ4`, `DNSZ5`, `DNSZ6`, `DNSZ7`, `DNSZ15`, `DNSZ18`, `LK25` |
| iso-27001 | A.5.15 | access rules for administration: `dns:zone`, `permissions.refused` | none | `DNSZ1`, `DNSZ2`, `DNSZ18`, `LK24` |
| iso-27001 | A.8.15 | new paragraph "DNS acts in the platform trail" | none | `DNSZ10`, `DC11`, `DC12`, `DC13` |
| iso-27001 | A.8.18 | `bin/dns-records.js` trail records, not bound by lockdown | none | `DC11`, `DC12` |
| hipaa-security | 164.312(b) | platform trail: DNS values before and after, CLI records | none | `DNSZ10`, `DC11`, `DC12` |
| gdpr | Art.32 | administrator access bullet: lockdown by permission | none | `DNSZ18`, `LK25` |
| soc2 | CC6.3 | segregation: the DNS zone is the owner's | none | `DNSZ1`, `DNSZ2` |

Also updated: `docs/pryv-primitives.md` `platform-administrators`
(Lockdown bullet, new "DNS zone" bullet).

Walked without change:
- **Network rows** (`iso-27001.A.8.21`, `A.8.6`, `A.8.14`): the store
  rows change what is served, not how queries are limited or answered
  without a leader; the generated NS / SOA upgrade note is operational
  (CHANGELOG operator notice), no row claim rests on the old seeding.
- **Break-glass admin key** (`iso-27001.A.8.2` "The admin key",
  `hipaa-security.164.312(a)(2)(ii)`, the primitive): under `break-glass`
  the key still does not reach `/reg/records` `[DNSZ15]`; unchanged.
- **Certificates** (`letsEncrypt-integration` rows): the CAA guard keeps
  the platform's own renewal from being blocked by a DNS write; no row
  claimed CAA handling before.
- **Records of processing** (`gdpr.Art.30`): the trail's new values are
  public DNS data, no personal data.

At release:
1. **Merge.** When `feat/dns-zone-in-store` merges to open-pryv.io master,
   record the merge SHA here, add the codes of the last column to the
   rows' `tests:` and `admin.lockdown.permissions.refused` to the
   `config_keys:` of `iso-27001.A.8.2` and `gdpr.Art.32`, then run `npm
   run validate`. If the merge changes the contract (permission, guards,
   lockdown names, trail record shape), re-walk the paragraphs.
2. **rc.98 release.** Replace "2.0.0-rc.98 (not yet released at this
   walk)" by the tag in the seven rows and the primitive.
3. **Not in rc.98.** If the branch does not ship in the tag, rename the
   release in each sentence to the release that carries it (or remove the
   sentences if withdrawn).

Applied 2026-12-03:
1. **Merge.** The branch reached open-pryv.io master by fast-forward: its
   last commit `3647be2d` (a merge of master into the branch, after
   `4da7fbc8`) is the parent of master `689a7537`. No contract file
   changed after this walk's head (`git diff 4da7fbc8 689a7537` on the DNS
   helper, the admin permissions and lockdown, `systemAdminOps.ts`,
   `bin/dns-records.js`, the lockdown profiles and the DNS server: empty),
   so no paragraph is re-walked. The codes of the last column joined the
   seven rows' `tests:` (`iso-27001.A.8.18` gets its first `tests:` list);
   `admin.lockdown.permissions.refused` joined the `config_keys:` of
   `iso-27001.A.8.2` and `gdpr.Art.32`.
2. **rc.98 release.** Tag 2.0.0-rc.98 on `195e7bbd` carries the branch
   whole. The release wording is removed from the seven rows and the
   `platform-administrators` primitive. Every code (`DNSZ1`..`DNSZ7`,
   `DNSZ9`, `DNSZ10`, `DNSZ13`..`DNSZ18`, `DNZ6`, `DC11`..`DC13`,
   `LK24`..`LK26`) is in the tag's test files; `npm run validate` against
   the tag's tree resolves them.
3. **Backup of the zone (B.11 check).** The platform data of `bin/backup.js`
   holds the account rows (`user-unique/`, `user-indexed/`), the external-id
   namespaces and the erasure ledger; no `dns-record/` row is in it, the
   bare domain's `@` row as well as the runtime records of earlier releases.
   So the `@` row is no worse off than the other DNS rows: it lives in the
   platform store (rqlite) only. A platform store lost and rebuilt with
   `reconcile-user-cores` gets its account rows back, not its DNS rows; each
   core then serves the bare domain from its files' `dns.records.root`
   again. No row claims that DNS records are in the backup; recorded here
   for the operator runbook.
4. **DNS records in the platform backup (2026-12-03, open-pryv.io
   `48df3b2a`, merged to master after 2.0.0-rc.98, not yet released).**
   The gap of item 3 is closed: a whole-core `bin/backup.js` run carries
   the `dns-record/` rows (`@` included, ACME challenge rows left out) and
   a whole restore writes the absent ones, never replacing a live row.
   Rows updated: `iso-27001.A.8.13` (new paragraph, codes `DNSB1`..`DNSB3`,
   `DNSBK1`, `BKDN1` in `tests:`), `context/operator-backup-coverage.md`
   (new table row). Same commit corrected a stale claim of the server's
   docs that `dns-record/` keys are hashed in `piiMode: hashed`: they are
   keyed by name in clear in both modes. The matrix never claimed the
   hashing, but it listed `dns/<subdomain>` as a per-user PII mapping:
   corrected in `context/cross-border-platformdb-implications.md`,
   `gdpr.Art.44`, `gdpr.Art.46` and `docs/implementer-faq.md`. At the
   release that carries `48df3b2a`, name the release in the A.8.13
   paragraph and the coverage row.
5. **Released in 2.0.0-rc.99 (tag on `896d4a86`, 2026-12-04).** `48df3b2a`
   reached master through `9107ae1c` and `edf49459`, both in the tag. The
   A.8.13 paragraph and the coverage row name 2.0.0-rc.99; the codes of item
   4 (and `DNSB4`, cited in the coverage row) are in the tag's test files.

**Walked 2026-12-02 for the delegation invite and creation bounds
(open-pryv.io branch `fix/delegation-invite-bounds`, commits
`ad17ed15`..`9630cfda` on master `f832cdca`, then the review follow-up
`f3ecc0ae`, `9c2b4676` (walk text updated 2026-12-03); released in
2.0.0-rc.99, tag on `896d4a86`, 2026-12-04, see "Applied" below).** Public evidence once merged: CHANGELOG-v2 "Security,
behaviour change: pending delegation invites are bounded, expire, and no
longer hide active relationships" and "Security, behaviour change:
`delegations.createAccount` follows the registration policy", INSTALL.md
(invitation tokens), `config/default-config.yml` (`delegation` block), the
developer site's account delegation guide ("Limits") and API reference.
Code on the branch: `components/delegation/src/store.ts` (reads by status
and relationship id, `readAllStored`, `truncated`, expiry sweep),
`attach.ts` (caps, expiry, refuse on pending invites only, 429 mapping),
`errorIds.ts`, `components/api-server/src/methods/delegations.ts`
(`createAccount` gate and daily counter, lists, deletion guard and
teardown), `methods/helpers/delegationInvites.ts` (limits),
`methods/helpers/delegationAccounts.ts` (invitation token claim and give
back, email conflict), `business/src/admin/registrationGate.ts`. No
Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Every sentence added says "2.0.0-rc.99 (not yet released at
this walk)"; the test codes stay in prose here until the merge (the
validator resolves `tests:` against the default branch). What changed:
- **Reads by status** (security, availability; any account could send
  invites): an account that received more than 1000 invites lost its older
  relationships from `getToken`, `acceptAttach`, `refuseAttach`,
  `listControlled` and the deletion guard; records are now read by status
  and relationship id `[ICAP1]`..`[ICAP3]`, `[DRDS1]`..`[DRDS5]`; lists
  answer `truncated` past 20 000 of one status and the deletion guard
  holds the deletion when cut `[ICAP2]`, `[DRDS8]`, `[DRDS9]`; the
  deletion teardown reads every record before it visits any, so a visit
  that deletes a record no longer leaves another unvisited `[DRDS7]`.
- **Behaviour change `refuseAttach`**: pending invites only, `404
  delegation-not-found` on an active or stale relationship, which it used
  to remove on the delegate's side `[DRDS6]`.
- **New error id `delegation-too-many-pending-invites`** (429, `data.side`
  `received` / `sent`, `data.limit`): caps on invites received and sent,
  transfer invites outside them `[DCAP1]`..`[DCAP14]`; an account already
  holding 1000 or more older invites is refused every new one until they
  are deleted; known disclosure: `side: received` tells the requester that
  the named account is at its limit.
- **Invite expiry** (behaviour change): 30 days, left out of the lists, no
  longer blocking a new invite, accept `410 delegation-invite-expired`
  deleting it; deleted at most 200 per write by the requester's next
  invite request and by the next invite the delegate receives, accepts or
  refuses (`cancelInvite` and the lists delete none); an expired transfer
  invite is sent again; a request written by an earlier release expires
  with its capability, else 30 days after it `[DEXP1]`..`[DEXP8]`.
- **`delegations.createAccount`** (security, behaviour change on
  closed-registration platforms): new parameter `invitationToken`, `400
  invitationToken-invalid`, `403 forbidden` while setup is pending (also
  checked by the core that creates the account, whatever the entry
  point), opt-out `delegation.accountCreation.followRegistrationPolicy`;
  new error id `delegation-too-many-accounts-created` (429,
  `Retry-After`); an email conflict answers `409 item-already-exists`
  `data: { email }` (was `delegation-username-taken`); a creation refused
  for a wrong token or a taken email counts against the daily limit
  `[DCAL1]`..`[DCAL13]`.
- **Configuration checked**: a malformed `delegation.*` limit stops the
  delegation methods from starting (0 or below means the default)
  `[DLIM1]`.
- **Not changed, now stated**: the email given to `createAccount` is not
  proved where the platform does not require it (`emailStatus: asserted`);
  elsewhere see "The email of a created account" in
  `context/delegation-model.md` (reworded at the rc.99 release, when the
  email proof walked in Section A shipped in the same tag).
- Config keys: B.11 below.

| Scope | Ref | What changed | Tests added at this walk | To add at the merge |
|---|---|---|---|---|
| iso-27001 | A.8.6 | new paragraph "Delegation invites and created accounts": invite caps (and the 1000-invite legacy refusal), expiry and its deletion, reads by status, daily creation limit and what counts, malformed limits refusing the start | none | `DCAP8`, `DCAP9`, `DCAP13`, `DEXP7`, `DEXP8`, `DCAL6`, `DCAL7`, `DCAL13`, `ICAP1`, `DLIM1` |
| gdpr | Art.32 | "Delegate-account control" bullet: invites cannot hide active relationships, bounded and expiring; refuse on pending invites only; creation under the registration policy with a daily limit | none | `ICAP1`, `ICAP2`, `DRDS6`, `DRDS9`, `DCAP8`, `DCAL2` |
| soc2 | CC6.2 | "Delegate-credential issuance" paragraph: create-from-delegate under the registration policy (token, setup on both cores), daily limit and what counts, opt-out | none | `DCAL2`, `DCAL3`, `DCAL5`, `DCAL6`, `DCAL9`, `DCAL13` |

Also updated: `context/delegation-model.md` (new section "Bounded invites
and controlled-account creation", "Where this shows up" entry),
`context/rate-limiting-and-dos-protection.md` (per-account caps bullet).

Walked without change:
- **Other delegation rows** (`hipaa-security.164.312(a)(1)`, `164.312(d)`,
  `soc2.CC6.1`, `CC6.3`, `iso-27001.A.5.15`, `A.5.16`, `A.5.17`,
  `hipaa-privacy.164.502(g)`, `gdpr.Art.7`, `gdpr.Art.8`): they describe a
  delegate's owner-equivalent control, its token class and its teardown,
  unchanged. `gdpr.Art.8` and `hipaa-privacy.164.502(g)` describe a guardian
  creating a dependant's account: still true where registration is open; on
  a closed platform the guardian needs an invitation token, recorded on
  `soc2.CC6.2`.
- **Account deletion rows** (`gdpr.Art.17`, the auto-deletion rows): the
  "controlled accounts without email" guard now reads active relationships
  by status and fails closed when cut; the rows do not describe the guard's
  read, no claim changes.
- **Audit rows** (`hipaa-security.164.312(b)`, `iso-27001.A.8.15`): a
  refused call is audited like any refused call; no new audit method. The
  account-creation audit record of `delegations.createAccount`
  (`hipaa-security.164.312(b)`, rc.90) is unchanged.
- **Email verification rows** (`EMAIL-VERIFICATION`): the unproved address
  on this path predates the branch; stated in the context note, no row
  claimed a proof here.
B.2 (no new event type), B.3, B.4 (no new primitive; the `delegation`
entry of `docs/pryv-primitives.md` describes the relationship, not its
bounds), B.5 to B.10: none. B.11: below.

At release:
1. **Merge.** When `fix/delegation-invite-bounds` merges to open-pryv.io
   master, record the merge SHA here, add the codes of the last column to
   the rows' `tests:`, add `delegation.maxPendingInvitesReceived`,
   `delegation.maxPendingInvitesSent` and `delegation.accountCreation.maxPerDay`
   to the `config_keys:` of `iso-27001.A.8.6`, and
   `delegation.accountCreation.followRegistrationPolicy` and
   `delegation.accountCreation.maxPerDay` to those of `soc2.CC6.2`, then run
   `npm run validate`. If a Fable review changes the contract (ids,
   defaults, refusal shapes, the refuse rule), re-walk the paragraphs.
2. **rc.99 release.** Replace "2.0.0-rc.99 (not yet released at this
   walk)" (and "not yet released at this note's update") by the tag in the
   three rows and the two context notes; rename this walk's heading line
   to name the tag and its date.
3. **Not in rc.99.** If the branch does not ship in the tag, rename the
   release in each sentence to the release that carries it (or remove the
   sentences if withdrawn).

Applied 2026-12-04, **released in 2.0.0-rc.99 (tag on `896d4a86`,
2026-12-04)**:
1. **Merge.** The branch reached open-pryv.io master as `97565cc4`..
   `a0dbb241`, all in the tag (the branch's own SHAs, `f3ecc0ae` and
   `9c2b4676` included, were rewritten on the way and are not on master);
   the contract walked above is the one the CHANGELOG of the tag states. The codes of the last column joined the rows'
   `tests:`, except `DEXP7`: it lives in the account-transfer test file,
   which the release branch reverts (the account transfer is not released),
   so no row cites it. The config keys joined `iso-27001.A.8.6` and
   `soc2.CC6.2` as listed.
2. **rc.99 release.** The release wording is removed from the three rows
   and the two context notes. The account-transfer exemption of the invite
   limits and the re-sent expired transfer invite (stated in the prose
   above) are master behaviour only: they are removed from
   `iso-27001.A.8.6` and `context/delegation-model.md` until the transfer
   ships.

**Walked 2026-12-04 for the CMC counterparty identity check, group
`memberAttribution` and the counterparty-author rule (open-pryv.io
2.0.0-rc.99, tag on `896d4a86`, released 2026-12-04; merges `166dbb42`
(identity, the grant check, OAuth review memberships), `b78613c3`
(`memberAttribution`), `011b1314` (author rule)).** Public evidence:
CHANGELOG-v2 2.0.0-rc.99 "Security: a CMC counterparty is verified against
the host it names", "Behaviour change (CMC): handshakes the identity check
refuses, and `cmc.trustedPeers`", "Security: a counterparty changes only the
messages it wrote", "Group accounts: what a member's chat reply discloses to
the patient (`memberAttribution`)", "OAuth review: a membership's member id is
recorded for verified members only"; the developer site's cross-account
messaging and group accounts guides. Code:
`components/business/src/outbound/peerIdentity.ts`,
`components/cmc/src/counterpartyIdentity.ts`, `handleAccept.ts`,
`handleIncomingAccept.ts`, `handleIncomingBackChannel.ts`, `capability.ts`,
`hooks.ts` (`counterpartyNotAuthorRefusal`,
`createAccessInternalPermissionsGuardHook`, `chatEventForReader`),
`memberPseudonym.ts`, `components/business/src/cmcGroupSettings.ts`,
`components/api-server/src/methods/accountGroupSettings.ts`. No Section A
slug, no `planned:` chip, no tier shift; `reviewed_at` unchanged. Released
at this walk, so codes and keys went straight into the rows.
- **New API methods** `account.getGroupSettings` and
  `account.setGroupSettings` (`GET` / `PUT /<username>/account/group-settings`,
  personal token of the owner or of a delegate administrator only; both
  audited, listed in `components/audit/src/ApiMethods.ts`)
  `[MSBA1]`, `[MSBA2]`, `[MSBA5]`.
- **New failure and error ids:** `cmc-counterparty-unverified`,
  `cmc-counterparty-verification-unavailable`,
  `cmc-capability-offer-not-minted`, `cmc-back-channel-endpoint-mismatch`,
  `cmc-mint-identity-unavailable`, `cmc-protected-stream-grant`,
  `cmc-incoming-accept-grant-mismatch`, `cmc-incoming-accept-grant-unreadable`,
  `cmc-counterparty-not-author`.
- **Behaviour changes:** a peer platform whose service information is at
  neither well-known URL is refused until pinned in `cmc.trustedPeers`;
  invites minted by an earlier release without the requester's identity are
  refused at accept; a counterparty access no longer edits messages it did
  not write.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| gdpr | Art.7 | new paragraph "Who the counterparty is": identity bound to the endpoint, grant minted for this account, offer provenance; the accept event and record name the grant's holder | `CSPF1`, `CSPF3`, `CSPF4`, `CSPF9`, `CSPFG`, `CSPFH`, `CHID1`, `CIAV3`; key `cmc.trustedPeers` |
| gdpr | Art.25 | by-default item 10: `memberAttribution`, default `member`, the group's choice of less | `MSBA1`..`MSBA5`, `MSBA7`, `SBPS2`, `SBPS3`, `SBPS6`, `SBPSB`; primitive `CMC`, docs `guides/group-accounts.md` |
| gdpr | Art.32 | access control: the counterparty-author rule; identity bound to the endpoint | `CPWR1`, `MSBAB`, `MSBAC`, `CSPF1`, `CSPF3`, `CSPFG` |
| hipaa-security | 164.312(d) | new paragraph "The account at the other end of a consent relationship", limits, OAuth review memberships | `CSPF1`, `CSPF3`..`CSPF6`, `CSPF8`, `CSPF9`, `CSPFG`, `CSPFH`, `CSPFA`, `PIDV3`, `PIDV8`, `CHID1`, `CHID3`, `CHID4`, `CIAV3`, `CMIN1`, `CBCE2`, `RCON21`; key `cmc.trustedPeers`, primitive `CMC` |
| hipaa-security | 164.312(e)(1) | new paragraph "Checking a counterparty before calling it": the service information and `access-info` reads, their guard, the pin | `PIDV1`, `PIDV6`, `PIDV7`, `PIDVA`, `PIDVC`, `PIDVE`, `PIDVF`, `CIAV4`; key `cmc.trustedPeers` |
| soc2 | CC6.3 | separation of duties: the member id recorded for verified members only, the membership offer checked (closes the limit stated with 2.0.0-rc.98) | `CSPFA`, `RCON21` |

Also updated: `context/cmc-consent-primitives.md` (new section "Who the
counterparty is: identity bound to its endpoint"; group accounts bullets
"What a member's reply discloses: `memberAttribution`" and "A counterparty
changes only the messages it wrote").

Walked without change:
- **Group-account rows** (`gdpr.Art.26` reading, `context/workforce-access-patterns.md`):
  the member access a member opens on a patient's data still names the member;
  `memberAttribution` covers chat only.
- **Audit rows** (`hipaa-security.164.312(b)`, `iso-27001.A.8.15`): the two new
  methods are audited like any account method; a refused handshake is a
  failed trigger on the account, not an audit act.
B.2: catalogue 1.6.0 (below). B.3, B.4 (no new primitive), B.5 to B.10: none.
B.11: `cmc.trustedPeers` (below).

**Walked 2026-12-04 for the platform configuration foundations and the DNS
rows of the platform backup (open-pryv.io 2.0.0-rc.99, tag on `896d4a86`,
released 2026-12-04; branch `feat/platform-config-foundations` merged up to
`e1fecab6` and `4ac21b05`, the backup rows `48df3b2a` through `edf49459`,
the CMC loop handover `8591059b` through `f5aeaae1`, the `atRestKey` boot
check `0c886c39`).** Public evidence: CHANGELOG-v2 2.0.0-rc.99 "Platform
configuration: restarts from the API, history, validation, files report",
"Operators: the platform backup carries the runtime DNS records"; the
developer site's platform configuration, administrator roles, backup and DNS
pages. No Section A slug, no chip, no tier shift.
- **New routes and method ids:** `POST` / `GET
  /system/admin/core/restart-workers` (`system.coreWorkers.restart`,
  audited, `cores:write` with a recent second factor, refused by the `cores`
  lockdown; `system.coreWorkers.get`, `cores:read`, not audited); `GET
  /system/admin/platform-config/history` (`system.platformConfig.history`,
  `config:read`, not audited); `validateOnly` on `PUT
  /system/admin/platform-config/<key>` answers as
  `system.platformConfig.validate`, **not audited** (a dry run writes
  nothing; listed in `notAudited` of
  `components/audit/src/apiMethods/platformConfig.ts`). `GET
  /system/admin/cores` gains `release` and `secretFingerprints` (to
  `config:security` holders only); the effective configuration gains
  `files`.
- **New permission `config:security`** (owner role only, platform scope):
  writes keys marked owner-only (none in this release; twelve from
  2.0.0-rc.100, walked at the end of Section A) and deletes the row of
  a key the release does not know; sees the secret fingerprints.
- **Configuration check:** `letsEncrypt.atRestKey` with Let's Encrypt on is
  held to the rule of the other required secrets (B.11).

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| iso-27001 | A.8.9 | new paragraph "Changing the platform configuration: history, checks, restarts" | `SYPC20`..`SYPC23`, `SYPC25`..`SYPC27`, `PLCF1`, `PLCF3`, `PLCM2`, `MC07B`, `MC07C`, `WRRS1`, `WRRS2`; primitive `platform-administrators`, docs `customer-resources/platform-configuration.md` |
| iso-27001 | A.8.24 | the at-rest key of the certificates checked at boot | `CVWS2B` |

Also updated: `docs/pryv-primitives.md` (`platform-administrators`, new
bullet "Platform configuration changes"). The DNS rows of the backup were
walked on 2026-12-03 (B.1 DNS walk, "Applied" item 4) and are released (item
5).

Walked without change:
- **Privileged access rows** (`iso-27001.A.8.2`, `A.5.15`, `soc2.CC6.3`):
  they describe the role model and the step-up, which the new permission and
  route follow; `config:security` is listed in the primitive.
- **Audit rows** (`hipaa-security.164.312(b)`, `iso-27001.A.8.15`): the
  restart is recorded in the platform trail like the other administration
  acts; reads and dry runs are not, as before for reads.
- **Availability rows** (`iso-27001.A.8.14`, `soc2.A1.2`): the rolling
  restart keeps a core answering, but each old worker gets 10 seconds to
  finish, during which a webhook can be sent twice; no row claims
  exactly-once webhooks (see `context/webhooks-signal-only.md`).
B.2 to B.10: none. B.11: below.

**Walked 2026-12-21 for the OAuth launch context and the group-account
member bound (open-pryv.io 2.0.0-rc.110)**, rows in the Section A entry of
the same name:
- **New request parameter** `launch` on `GET /oauth2/authorize` (registry
  clients, with the extension's `verifyLaunch` hook); the signed-in `POST
  /oauth2/authorize/offer` answers `launch: { display? }` to the bound
  account. New `reason` values on `/oauth2/authorize/*`:
  `launch-wrong-account` (403), `launch-expired`, `launch-used` (400).
- **Server-owned field** `clientData.oauth.launch` on sessions and the
  accesses they create, refused on `accesses.create` / `update`, answered on
  `access-info`, `accesses.get`, the create, update and `checkApp` answers
  to the personal access only.
- **`consent/member-access-cmc`**: an ask beyond the patient's grant as it
  stands now fails the trigger (`failure.reason:
  cmc-member-access-permissions-not-subset`) instead of `400` at write; a
  grant the patient deleted answers `cmc-member-access-peer-rejected`.
  **`consent/request-cmc`** with a `none` entry: refused at write (`400`;
  before, accepted and then refused by every accept,
  `cmc-offer-invalid-permissions`).

**Walked 2026-12-21 for the shared-access exchange, bound client
credentials and relationship reach (open-pryv.io master, the release after
2.0.0-rc.110, not yet released)**, rows in the Section A entry of the same
name:
- **New methods** `cmc.reachRoster` (`GET /{username}/cmc/reach/roster`)
  and `cmc.reachAccess` (`POST /{username}/cmc/reach/access`), both also in
  a batch call, on the requesting account; audited (`cmc.reach.minted`,
  `cmc.reach.reused`; `cmc.reach.refused` in syslog). New error ids
  `cmc-reach-disabled`, `cmc-reach-forbidden`, `cmc-reach-rate-limited`,
  `cmc-reach-unavailable`, `cmc-reach-scope-required`,
  `cmc-reach-permissions-not-subset`, `cmc-reach-expiry-out-of-range`,
  `cmc-reach-in-flight`, `cmc-reach-peer-unreachable`,
  `cmc-reach-peer-rejected` (requesting core); `cmc-stamp-required`,
  `cmc-reach-stamp-refused`, `cmc-reach-stamp-invalid`,
  `cmc-reach-child-update-refused` (accepting core);
  `cmc-scope-update-feature-refused` (a scope update's `features` other than
  `reach: false`).
- **New content fields**: `request.features.reach` on an offer,
  `features.reach` on an accept, `features: { reach: false }` on a scope
  update; the relationship record gains `reach` and `delegable`.
- **OAuth token endpoint**: subject token type
  `urn:pryv:params:oauth:token-type:access` (with `subject_account`,
  `resource`, `scope`); `grant_type=client_credentials` for a bound registry
  client; `invalid_client` for an assertion whose `jku` is not the
  registered `jwks_uri` (every client). New consent refusal reason
  `client-bound-elsewhere` (403).
- **Server-owned field** `clientData.oauth.lineage` (`registry`, `cmc`,
  `access`), refused on `accesses.create` / `update`; feature permission
  `relationshipReach` (default deny).
- **New CLI**: `bin/oauth-client.js` `--can-exchange-access`,
  `--access-exchange-ttl`, `--account-binding`, `bind`, `unbind`
  (`--force`), `--allow-feature relationshipReach`.

**Walked 2026-12-22 for the OpenID Connect signing keys (open-pryv.io
2.0.0-rc.111)**, rows in the Section A entry "OpenID Connect signing keys:
one sealed platform row, rotated by the core":
- **New routes** `GET /system/admin/oauth/signing-keys` (`config:read`,
  method `system.oauthSigningKeys.get`, not audited), `POST
  /system/admin/oauth/signing-keys/generate { force?, ifRev? }`, `POST
  .../promote { kid, force?, ifRev? }`, `POST .../retire { kid, force?,
  ifRev? }` (`config:write`, then `config:security` and `oauthClients:write`
  at scope platform, a recent second factor; methods
  `system.oauthSigningKeys.generate` / `.promote` / `.retire`).
- **New error ids** (409): `oauth-signing-key-not-published`
  (`data.secondsLeft`, `data.cores`), `oauth-signing-key-in-use`
  (`data.secondsLeft`, `data.last`, `data.cores`), `oauth-signing-keys-full`,
  `oauth-signing-keys-cores-behind`, `oauth-signing-keys-files-not-adopted`,
  and `oauth-signing-keys-use-acts` (`data.key`, `data.acts`) on the generic
  `PUT /system/admin/platform-config/oauth.signingKeys`; the acts also answer
  `platform-config-key-root-change-declared` (`data.key`) while a change of
  the key root is declared, and `platform-config-secret-unreadable`.
- **New platform-trail acts** `admin.cli.oauthSigningKeys.generate`,
  `.promote`, `.retire`, `.adopt`; the trail record of `set --secret` /
  `unset` of `oauth.signingKeys` and the audit record of its generic
  `DELETE` carry the kids and thumbprints.
- **New CLI**: `bin/platform-config.js signing-keys status | generate |
  promote <kid> | retire <kid> [--force] | adopt [--force]`.
- **Core-info row**: `features: ['platform-signing-keys']`.

**Walked 2026-12-23 for open-pryv.io 2.0.0-rc.112** (tag on `5ab0a1de`), rows
in the Section A entry "`auth.keyRoot` mandatory, the TOTP secrets moved to a
key of their own, ...":
- **No new API method.** Changed answers: `/oauth2/authorize/offer` and
  `/accept` refuse a consent for an account-bound client while none is bound
  (403 `access_denied`, `reason: 'client-not-bound'`); the refresh and code
  grants of such a client answer `invalid_grant` for an account it is not
  bound to; `cmc.reachAccess` answers 429 `cmc-reach-rate-limited` with
  `data.reason: 'accepting-core-cap'` and `Retry-After: 60` (a create past the
  cap: `cmc-reach-stamp-refused`, `data.reason: 'too-many'`); `accesses.create`
  and `accesses.update` refuse (`forbidden`) a shared access holding
  `relationshipReach: allowed` on a relationship scope its app access does not
  anchor; with `accesses.childClip: enforce` a shared access whose app access
  expired or was deleted answers "Access has expired."
- **New platform-trail act** `admin.cli.keys.envelopesRekeyed` (`bin/keys.js
  rekey-envelopes run` / `forget`: check values and counts only).
- **New CLI**: `bin/keys.js rekey-envelopes prepare | status | run | forget`
  (`--purpose totp`, `--accept-unopened`, `--lose-previous`, `--yes`);
  `bin/access-scope-audit.js` new sections; `bin/oauth-client.js bind` is the
  only writer of a binding.

**Walked 2026-12-28 for open-pryv.io 2.0.0-rc.113** (tag on `97c7b903`), rows
in the Section A entry "A core starts on its boot cache while the platform
store does not answer, ...":
- **No new API method.** Changed answers: `GET
  /system/admin/platform-config/history` and `GET
  /system/admin/core-config/:coreId/history` mask each value by the key's
  definition at the read (`{ set: true, fingerprint }`, `{ set: true }` for an
  unknown key; such an entry not revertible); `GET /system/setup/checks`
  gains the check `cluster-credentials` (`warn`) and shows `key-root`
  `blocking` while a core started on its boot cache has not checked its
  root; during such a start the OAuth endpoints and DPoP-bound accesses
  answer 503, and on a multi-core platform a name outside this core's users
  index answers 503; a process that never read the revoked clients or keys
  answers the store's error (503) for an OAuth token instead of accepting
  it. Access usage: `calls` / `usage` count a batched call once.
- **No new audit method id, no new platform-trail act.** `bin/platform-config.js`
  refuses (exit 1) a write whose trail record it cannot write; with
  `--force` (where taken) the record is missing and it exits 3, as before.
- **CLI**: every `bin/` tool and `bin/master.js` refuse a bad `--config`
  (missing file or directory, no file, repeated, in every form; exit 1, or 2
  for `admin.js`, `platform-config.js`, `audit-chain.js`, `erasures.js`,
  `breach-scope.js`); every tool that takes `--config <file>` takes
  `--config=<file>`; `bin/oauth-client.js` takes `--config` on every
  command; `bin/check-config.js` warns about rqlite without a password and
  `cluster.peerAuth: adminKey`; `bin/access-scope-audit.js` reads
  `accesses.childClip` from the platform rows.

**Walked 2026-12-28 for open-pryv.io 2.0.0-rc.114** (tag on `8a3c96cfd`,
released 2026-12-29; walked on master `6af378051`), rows in the Section A
entry "Join by certificate request, node certificates renewed by each core,
`remove-core`, the at-rest key rotated, rqlite 10.11.1, background
passes":
- **New API methods.** `system.cores.join` (`POST
  /system/admin/cores/join`, on the CA holder: authenticated by a MAC
  under a key derived from a join token, no admin key; refusals
  `400 invalid-body`, `401 join-refused`, `429 too-many-attempts`,
  `503 ca-unavailable`) and `system.cores.cert` (`POST
  /system/admin/cores/cert`, on the CA holder: proof of possession of the
  current node key; `400 invalid-body`, `401 renewal-refused`, the shared
  `429`, `503 ca-unavailable`). `POST /system/admin/cores/ack` unchanged,
  for bundles of the earlier form only. `GET /system/admin/cores` gains
  `nodeCertNotAfter` and `caHolder` per core, and the fingerprint of
  `letsEncrypt.atRestKeyPrevious` in `secretFingerprints`.
- **New platform-trail acts.** `system.cores.join`, `system.cores.cert`
  (accepted only; a refusal is a log line), `admin.cli.cores.removed`
  (refused, nothing done, when it cannot be written),
  `admin.cli.certificates.delete`. In `iso-27001.A.8.15` and
  `hipaa-security.164.312(b)`.
- **CLI**: `bin/bootstrap.js` `reissue-cert`, `request-cert`,
  `remove-core` (exit 2 a step left, 3 the record not written),
  `new-core --keep-accounts`; `new-core` refuses the DNS service names
  and a core id with assigned accounts and no row; `revoke-token` says
  which case applies ("unused token(s)"). New tool `bin/certificates.js`
  (`status`, exit 2 for a row under neither key or unreadable; `drop --yes
  [--account]`).

### B.2: New event-type formats (`data-types` repo)

**Correction of record 2026-11-25 (no code change).** The matrix said
that an event of an unknown type is rejected with 400, that a custom
catalogue is deep-merged, that an invalid one stops the server, and that
an unset `service.eventTypes` falls back to the bundled types. In
open-pryv.io an unknown type is accepted with any content once the
catalogue is loaded `[ETD1]`, a catalogue is applied entry by entry, an
invalid one leaves the core on the bundled types, refusing unknown types
until it loads `[ETD2]`, `[ETD3]`, and the key is required at boot.
Corrected: `gdpr.Art.5`, `Art.20`, `Art.25`, `soc2.PI1.2`, the `data-types`
primitive, FAQ Q14, Q21, Q27, and the notes `custom-event-type-catalogues`,
`data-accuracy-structural-vs-semantic`, `special-categories-operator-facilitated`,
`privacy-by-design-and-default`. No tier changed in this pass.

Add to the per-row `pryv_primitives: [data-types]` citations. May
affect:
- `gdpr.Art.20` (portability via canonical schemas).
- `iso-13485` (excluded_items: device classes).
- `hipaa-privacy.164.514` (de-identification, new format flags).
- `soc2.PI1.1`, `soc2.PI1.2`, `soc2.P7.1` (processing-integrity /
  data-quality rows cite the `data-types` validation pipeline).

**Refreshed 2026-06-22:** `calendar/ical-event` (new `calendar` class)
added to `pryv/data-types`. Primary matrix impact: `gdpr.Art.20`,
portability to the iCalendar (RFC 5545) standard via the calendar
adapter, which is also advertised in the new `/service/info`
`adapters` field (a thin list of adapter base URLs; each adapter
serves its own `manifest.json`).

**Walked 2026-10-08 for open-pryv.io branch feat/email-verification-sibling-event
(unreleased at the walk; released in open-pryv.io 2.0.0-rc.44)**, with data-types branch `feat/verification-email-type`
(dictionary version 1.2.0): new types `verification/email` (the read-only,
server-derived proof state of the primary account address, `{ verified,
method, verifiedAt }`) and `email/string` (the account address). No tier
shift, no `planned:` chips involved. Full change list and the disclosure
note under B.1 (same date).
- `gdpr.Art.20`: detail extended (account fields export as typed events; the
  derived event is skipped on import, the receiving deployment derives its
  own; account event times make `modifiedSince` exports exact). Already cites
  `data-types`.
- Walked without change: `iso-13485` excluded items (no device class),
  `hipaa-privacy.164.514(a)` (neither type is a de-identification format;
  `email/string` types an identifier the account already held),
  `soc2.PI1.1` (the catalogue gains two definitions; prose is generic),
  `soc2.PI1.2` and `soc2.P7.1` (ingest validation: `verification/email` is
  never written by a client, so it is not an input).

**Pre-release walk 2026-10-14 for group accounts over CMC (designed, NOT
released; data-types work in progress)**: new formats
`consent/member-access-cmc` (a member's request for an access on a patient
account; server-owned outcome fields) and `consent/member-revoke-cmc`
(server-written offboarding sweep; client writes refused), and
`request.membership` (boolean) on `consent/request-cmc`. Walked without
change: `gdpr.Art.20` (protocol records on the group account, not subject
data to port; they export with the account like any event),
`iso-13485` excluded items (no device class), `hipaa-privacy.164.514(a)` (no
de-identification format), `soc2.PI1.1`, `PI1.2`, `P7.1` (the formats are
validated by the CMC plugin on write, as the other `consent/*` formats). The
consent-record rows these formats feed are walked under B.8.
`context/cmc-consent-primitives.md` notes the two planned formats beside the
eight shipped ones. Re-walk at release, when data-types publishes them.

**Release walk 2026-10-15 for open-pryv.io 2.0.0-rc.53**: the server bundles
event-type catalogue 1.3.0 with both formats and `request.membership`, plus
the fields of the late-notice protection (`acceptEventId` and `revokedAt` on
`consent/revoke-cmc`, `superseded` on its arrival, `deliveryQueued` on the
trigger). The pre-release walk holds: `gdpr.Art.20`, `iso-13485`,
`hipaa-privacy.164.514(a)`, `soc2.PI1.1`, `PI1.2`, `P7.1` walked without
change. `context/cmc-consent-primitives.md` lists the ten formats; the
`gdpr.Art.7` technical note says ten.

**Walked 2026-10-20 for data-types 1.3.1 and 1.3.2** (description changes
only; no new format, no schema change). 1.3.1: `consent/invalidate-link-cmc`
also withdraws a single-use invite nobody accepted yet (server behaviour of
open-pryv.io 2.0.0-rc.56, walked under B.8). 1.3.2: `consent/revoke-cmc`
names the server-written fields of a delivered notice and says `superseded`
is set by the receiving core only (server behaviour unreleased at this walk,
open-pryv.io `d4fa7acc` on master). open-pryv.io 2.0.0-rc.56 still bundles
catalogue 1.3.0; the bump to 1.3.1 / 1.3.2 lands in the next release. No row
cites either description: `gdpr.Art.7` (technical note: ten formats in
catalogue 1.3.0 bundled with 2.0.0-rc.53, still true),
`context/cmc-consent-primitives.md` (format table updated under B.8 for the
behaviour, not the description), `gdpr.Art.20`, `iso-13485`,
`hipaa-privacy.164.514(a)`, `soc2.PI1.1`, `PI1.2`, `P7.1` walked without
change. Re-walk the catalogue version cited in `gdpr.Art.7` and the context
note at the release that bundles 1.3.2.

**Pre-release walk 2026-12-01 for the relationship record and member
replies (open-pryv.io 2.0.0-rc.97, not merged or released; data-types
1.5.0 not published)**: new format `consent/relationship-cmc`
(server-written roster of accepted relationships; client creates
refused) and the server-set `from` and `sentBy` fields of
`message/chat-cmc`. Walked without change: `gdpr.Art.20` (protocol
records, they export with the account like any event), `iso-13485`
excluded items (no device class), `hipaa-privacy.164.514(a)` (no
de-identification format; `sentBy` names a group member, already named
on the patient's account by each member access), `soc2.PI1.1`, `PI1.2`,
`P7.1` (validated by the CMC plugin on write; a malformed `sentBy` is
dropped before content validation). The consent and attribution rows
these formats feed are walked under the Section A entry of the same
date. Until the catalogue is published the core accepts the type
unvalidated, as any type the catalogue does not know; re-walk the
format count in `context/cmc-consent-primitives.md` and `gdpr.Art.7` at
the release that bundles 1.5.0.
Release applied 2026-12-02: open-pryv.io 2.0.0-rc.97 (tag on
`57b61fe5`) bundles catalogue 1.5.0 (published 2026-12-01); the format
count reads eleven in the context note and in `gdpr.Art.7`.

**Walked 2026-12-04 for data-types 1.6.0** (published with open-pryv.io
2.0.0-rc.99, served at `https://pryv.github.io/event-types/flat.json`; the
core's bundled copies carry it): `message/chat-cmc` `sentBy` gains
`pseudonym` and `disclosure` and requires either `username` and `host` or
`pseudonym` (additive: every content valid before stays valid) `[MSBA6]`.
Rows: the `memberAttribution` paragraph of `gdpr.Art.25` and
`context/cmc-consent-primitives.md` name the catalogue. A core still
validating against an older catalogue refuses a pseudonym and the group's
core sends the message once more without `sentBy` `[SBPSD]`, `[MSBAA]`. The
published catalogue holds no account-transfer field (transfer-free line of
the catalogue, as for 1.4.0 and 1.5.0).

### B.3: New storage engine (`storages/engines/<new>/`)

Affects:
- `gdpr.Art.17` (engine-dependent erasure semantics; per-user
  granularity).
- `gdpr.Art.32` (data-at-rest semantics).
- `gdpr.Art.5(1)(c)` (data minimisation, engine isolation behaviour).
- `hipaa-security.164.312(a)(1)` (technical safeguards, engine ACL
  enforcement).
- `iso-27001.A.8.10` (information deletion semantics per engine).
- `soc2.CC6.5`, `soc2.C1.2`, `soc2.P4.3` (engine-dependent disposal /
  destruction rows).
- The audit primitive doc (`audit` entry in `docs/pryv-primitives.md`).
- `context/per-engine-isolation.md`.

### B.4: New `pryv_primitive` (added to `docs/pryv-primitives.md`)

Reverse-check: which rows should cite the new primitive in their
`pryv_primitives: [...]` array? Greppable from
`docs/pryv-primitives.md`.

Walked 2026-12-21 for relationship reach, the launch context and the
lineage stamp (Section A entries of that date): no new primitive.
Relationship reach is a consent term of the cross-account relationship, so it
is a bullet of `CMC`, and the server-owned `oauth.launch`, `oauth.lineage` and
`reach-child` stamps are in `clientData`; the rows that cite them already
cite `CMC` (`gdpr.Art.7`, `Art.25`, `hipaa-security.164.312(a)(1)`,
`164.312(a)(2)(i)`, `iso-27001.A.5.15`, `soc2.CC6.2`, `CC6.3`). Should the
feature grow beyond one consent term (reach across platforms, a public
roster), reconsider a primitive of its own.

Most recent: `audit-chain` (walked 2026-12-15, open-pryv.io master
`1d18837d`, released in 2.0.0-rc.108 on 2026-12-16),
cited on `hipaa-security.164.312(b)` / `(c)(1)` / `(c)(2)`,
`iso-27001.A.8.15` / `A.5.24`, `gdpr.Art.30`, `hipaa-breach.164.414`,
`pipeda.s.10.1`, `soc2.CC7.4` / `P6.6` / `PI1.3` / `PI1.5`,
`diga.A1.2.10`, `hipaa-privacy.164.528`, `iso-13485.7.3.10`. See the
Section A entry `AUDIT-LOG-CHAINING`.

Before it: `managed-storage` (walked 2026-12-01, released 2026-12-02 in
open-pryv.io 2.0.0-rc.97), cited on `gdpr.Art.5` /
`Art.13` / `Art.14` / `Art.15` / `Art.17` / `Art.20` / `Art.25` /
`Art.30`, `hipaa-security.164.308(a)(4)(ii)(B)` / `164.312(b)`,
`iso-27001.A.5.15` / `A.8.10` / `A.8.13` / `A.8.15`, `soc2.CC6.5`. See
the Section A entry "Managed user storage".

Before it: `platform-administrators` and `oauth-control-levels`
(2026-12-01, open-pryv.io 2.0.0-rc.91 to 2.0.0-rc.96).
`platform-administrators` is cited on `iso-27001.A.8.2` / `A.5.15` /
`A.5.16` / `A.5.18` / `A.8.15`, `soc2.CC6.1` / `CC6.2` / `CC6.3`,
`hipaa-security.164.308(a)(3)(ii)(C)` / `(a)(4)(ii)(B)` / `(a)(4)(ii)(C)` /
`164.312(a)(2)(i)` / `(a)(2)(ii)` / `(b)` / `(d)`, `gdpr.Art.30` /
`Art.32`; `oauth-control-levels` on `gdpr.Art.7` / `Art.32`,
`soc2.CC6.2` / `CC6.3`, `iso-27001.A.5.15` / `A.5.16`. See the B.1 walk
of the same date.

Before them: `external-id-index` (2026-10-26, open-pryv.io 2.0.0-rc.58),
cited on `gdpr.Art.4` / `Art.17` / `Art.25` / `Art.32`, `ccpa.1798.105`,
`iso-27001.A.8.11` / `A.8.13`, `hipaa-privacy.164.514(c)`. See the B.1 walk
of the same date. Second wave (2.0.0-rc.59 and the next release, same
date): also cited on `gdpr.Art.12`, `hipaa-security.164.312(b)`,
`iso-27001.A.8.15`.

Before it: `delegation` (2026-09-15), cited on `gdpr.Art.7` / `Art.8` /
`Art.32`, `hipaa-privacy.164.502(g)`, `hipaa-security.164.312(a)(1)` /
`164.312(d)`, `soc2.CC6.1` / `CC6.2` / `CC6.3`, `iso-27001.A.5.15` / `A.5.16`.
See the `ACCOUNT-DELEGATION` entry in Section A.

### B.5: Open-pryv.io major version bump (2.x → 3.x)

Mass-touch: `applies_to_versions` field on every row that's expected
to change behaviour. Today the default is `*` (every row applies to
every version). When the v3 line opens, many rows will need
`applies_to_versions: ">=2.0.0 <3.0.0"` or equivalent.

### B.6: New scope (`scopes/<new>.yml`)

Update `MEMORY.md` workspace overview + scope-list documentation;
check `derives_from` cross-references on existing scopes that might
benefit from pointing at the new scope.

### B.7: Major Pryv-side architectural change

Touches `context/*.md` notes. Recent examples:
- Relationship reach (open-pryv.io master, the release after 2.0.0-rc.110,
  walked 2026-12-21): applications a requesting account authorized reach
  that account's counterparties, within each consent grant as it stands;
  the authority split (the person's grant is the bound, the requesting
  account chooses its applications, the operator turns the feature on) and
  what is not promised are in `context/cmc-consent-primitives.md` ("The
  `reach` term"). The anchor rule (registry clients read nothing under
  `:_cmc:`) is in the same note's OAuth2 section. See the Section A entry of
  that date.
- Account auto-deletion (open-pryv.io 2.0.0-rc.66, walked 2026-10-29 and
  at the release 2026-10-30): a new per-core background loop in the
  designated API worker that erases accounts on a schedule; recorded in
  `context/data-retention-operator-owned.md` ("Account-level
  auto-deletion"), whose "voluntarily missing" framing now holds for
  records inside an account only. See `ACCOUNT-AUTO-DELETION` in
  Section A.
- External ids (open-pryv.io 2.0.0-rc.58, 2026-10-26): a new PlatformDB row
  family (`ext-id-ns/`, `ext-id/` mapping a blinded id to a core id) and a
  home-core local table holding the account; added to the PlatformDB
  catalogue of `context/core-affinity-architecture.md` with the stated
  boundary (what a core learns with and without the namespace key). See the
  B.1 walk of the same date. Second wave (2.0.0-rc.59 and the next
  release): the forced-mode holder check is a core-to-core call
  (`system.extIdHolds`, a boolean), the admin release acts on the
  holding core only (`307` elsewhere), and a core rename moves the
  core's `ext-id/` rows; recorded in the same context note.
- Apps granted access for a controlled account (server-stamped
  `delegated-child` lineage attribute on accesses, revoked at detach;
  `context/delegation-model.md` gained a section, 2026-09-18). See the
  follow-up under `ACCOUNT-DELEGATION` in Section A.
- Account delegation (owner-equivalent control of one account by another,
  genuine-login-gated authoritative detach; added
  `context/delegation-model.md`, 2026-09-15). See the `ACCOUNT-DELEGATION`
  entry in Section A.
- Multi-core data-residency model (touched
  `context/core-affinity-architecture.md`).
- `cluster_kv` + `access-state` (added to PlatformDB catalogue
  listed in the core-affinity context note).
- Storages-as-plugins refactor (touched engine references in the
  audit + data-residency primitives).
- CMC gates on access-state-mutating triggers, personal-token on
  `consent/accept-cmc` + `consent/scope-update-cmc` (mint + widen);
  access-permission gate (`AccessLogic.canDeleteAccess` honouring
  `selfRevoke`) on `consent/revoke-cmc`. Touched
  `context/cmc-consent-primitives.md`'s "Gates on access-state-mutating
  consent triggers" section + the Art.7 demonstrability + withdrawability
  claims in the same file.

### B.8: Token-class enforcement on consent-bearing API methods

When a method's accepted token classes change (e.g. a method gated to
personal-only, or relaxed to allow shared/app), refresh:
- `context/cmc-consent-primitives.md` if the gate touches CMC triggers
  (consent-bearing). The Art.7 demonstrability + Art.32 security claims
  cite the gate.
- GDPR Art.7 + Art.32 scope rows in `scopes/gdpr.yml`.
- HIPAA-Security §164.312(a)(1) (access control) + §164.312(d)
  (person/entity authentication) in `scopes/hipaa-security.yml`.
- SOC 2 CC6.1 + CC6.2 + CC6.3 (logical access) in `scopes/soc2.yml`.
- ISO 27001 A.5.15 (access control) / A.5.16 (identity management) in
  `scopes/iso-27001.yml`.

Most recent: 2026-06-24, CMC gates refined in two waves:
1. (`open-pryv.io 7fb6e165`) `consent/{accept,scope-update,revoke}-cmc`
   initially gated to personal tokens only via the
   `cmc-accept-requires-personal-token` hook; `@pryv/cmc@3.8.0` shipped
   `requestAccept` / `requestAcceptUrl`; `app-web-auth3` shipped
   `/cmc-accept`.
2. (`open-pryv.io efe66b69`) Revoke un-gated from the personal-token
   set; instead `handleRevoke` runs `triggerAccess.canDeleteAccess(target)`
   (honours `selfRevoke` feature permission). Rejection:
   `cmc-revoke-forbidden`. `handleSystemScopeUpdate` gained the chain
   check (`canUpdateAccess` + `canCreateAccess`), defense in depth on
   top of the events.create gate. `@pryv/cmc@3.9.0` shipped
   `requestScopeUpdate` / `requestScopeUpdateUrl`; the old
   provider-side `requestScopeUpdate` renamed to `proposeScopeUpdate`
   (breaking, see lib-js CHANGELOG); `app-web-auth3` shipped
   `/cmc-scope-update`. No `requestRevoke` lib helper or `/cmc-revoke`
   page, revoke goes through the standard access-permission gate
   directly.

Compliance-side note updated in `context/cmc-consent-primitives.md`.

**2026-09-15, account delegation adds a new token class**: the delegate
personal token (owner-equivalent over another account, but unable to remove a
delegation; detach gated on a genuine login of the controlled account). Rows
refreshed: `gdpr.Art.7` + `Art.32`, `hipaa-security.164.312(a)(1)` +
`164.312(d)`, `soc2.CC6.1` / `CC6.2` / `CC6.3`, `iso-27001.A.5.15` / `A.5.16`.
See the `ACCOUNT-DELEGATION` entry in Section A + `context/delegation-model.md`.

**2026-09-18, delegation-derived tokens refused on grant paths**: a delegate
token, or an access granted through a delegation, may not write
`consent/accept-cmc`, `consent/scope-update-cmc` or `consent/request-cmc`
(`delegation-grant-requires-owner`), nor consent through OAuth2 (`403
access_denied`), because those grants would outlive the delegation. Rows
refreshed: `gdpr.Art.7` + `Art.32`, `hipaa-security.164.312(a)(1)`,
`iso-27001.A.5.15`; `context/cmc-consent-primitives.md` gates section. See the
follow-up under `ACCOUNT-DELEGATION` in Section A.

**2026-10-01, `consent/accept-cmc` leaves the delegation-gated set**
(open-pryv.io 2.0.0-rc.30, `9ba9c78c`): a delegate token may now write
`consent/accept-cmc` for the managed account, because the data grant it mints
records the delegation lineage (`clientData.delegation`) and the accept event
records the delegate (`content.approvedBy`, server-stamped); the grant is
deleted at detach and the requester notified. The gated set is now
`consent/request-cmc` + `consent/scope-update-cmc`
(`delegation-grant-requires-owner`) plus OAuth2 consent (`403 access_denied`).
An app or shared access the delegate granted is still refused on accept by the
CMC personal-token gate. Rows refreshed: `gdpr.Art.7`, `gdpr.Art.8`,
`gdpr.Art.32`, `hipaa-security.164.312(a)(1)`, `iso-27001.A.5.15`;
`context/cmc-consent-primitives.md` gates section;
`context/delegation-model.md`. See `CARER-CONSENT-LINEAGE` in Section A.

**Walked 2026-10-06 for open-pryv.io 2.0.0-rc.38** (tag commit `37819f45`;
merges `7aab1e85` for the CMC changes and `461f3c4c` for the concurrent-update
fix). No token-class change, but two new refusals on consent-bearing writes
and new server-owned fields, so the B.8 rows were walked. No new API method
(B.1), no tier shift, no `planned:` chips involved (none was queued on these
rows); `reviewed_at` left unchanged so the added prose awaits the next review
pass.
- **Relationship `features` resolved by the server**
  (https://github.com/pryv/open-pryv.io/issues/149): `chat` /
  `systemMessaging` come from the offer (each true unless set to `false`),
  the accept may only narrow them, the resolved pair is stamped on the
  accept trigger, both relationship accesses and the requester's inbox
  mirror, and kept on update. With chat off: no per-peer chat stream and no
  chat permission on either side. An accept that does not arrive through the
  capability can only narrow an existing relationship. Tests `[FE01]` to
  `[FE06]`, `[HA43]`, `[HA44]`, `[HA45]`, `[IA18]` to `[IA23]`, `[CD28]`,
  `[APB16]`, `[CN62]`, `[CN63]`, `[CN64]`, `[CN66]`, `[CN68]`, `[AN05]`,
  `[VA04]`, `[VA05]`.
- **Counterparty feature gate** (new refusal): a counterparty's direct write
  of `message/chat-cmc` (create, edit, retype) answers `403 forbidden`,
  `cmc-chat-disabled`, when the relationship's `features.chat` is false;
  alerts / acks likewise (`cmc-system-messaging-disabled`). Relationships
  accepted earlier keep their chat stream; one recording no features stays
  permissive. Tests `[CH07]` to `[CH11]`, `[CN65]`.
- **Self-accept refused** (new refusal,
  https://github.com/pryv/open-pryv.io/issues/150): an accept of the
  account's own offer fails with `cmc-self-accept-forbidden` before anything
  is provisioned; deleting a legacy self-relationship records the withdrawal
  on its accept event and delivers nothing. Tests `[HA46]`, `[HA47]`,
  `[HA48]`, `[CN67]`, `[CN69]`, `[DH23]` (`[DH24]`: an ordinary relationship
  is not mistaken for one).
- **Server-written event fields survive a concurrent client update**
  (`461f3c4c`): `events.update`, trash and attachment deletion merge onto the
  event as stored at write time (a shared-secret trash excepted, which is a
  compare-and-set; atomic on the built-in PostgreSQL and SQLite
  stores, a read then an update on a custom data store without the merge);
  CMC `status` / `failure` server-owned on every CMC type; non-object content
  on a CMC event refused. Tests `[ESR1]` to `[ESR8]`, `[ESR6A]` to `[ESR6C]`,
  `[UEA1]` to `[UEA3]` (SQLite store), `[APB13]` to `[APB15]`.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| gdpr | Art.7 | §3 note: server-written records survive a concurrent write; new §1 paragraph: features resolved from the offer and recorded, self-accept refused | `HA43`, `HA44`, `IA18`, `IA22`, `CD28`, `APB16`, `HA46`, `HA48`, `CN67`, `CN69`, `DH23`, `ESR1`, `ESR4`, `ESR5`, `APB13` |
| gdpr | Art.25 | default 10: channels bounded by the consent (narrow-only, no chat stream without chat); chat on unless the offer turns it off | none (prose cites `HA43`, `HA44`, `CN62`, `CN63`) |
| gdpr | Art.32 | access-control bullet: counterparty feature gate; new integrity-of-stored-records bullet | `CN63`, `CN65`, `CH07`, `CH10`, `ESR1`, `ESR4`, `ESR6A` |
| hipaa-security | 164.312(a)(1) | relationship accesses bounded by the negotiated channels | `CN62`, `CN63`, `CN65`, `CH07`, `CH10` |
| hipaa-security | 164.312(c)(1) | new detail: concurrent-write merge and its limits; overview: event history only with `versioning.forceKeepHistory: true` | `ESR1`, `ESR2`, `ESR3`, `ESR4`, `ESR6A` |
| soc2 | PI1.3 | concurrent writes do not drop data; event history only with `versioning.forceKeepHistory: true` | `ESR1`, `ESR4`, `ESR5`, `ESR6A` |
| iso-27701 | A.7.2.4 | the accept records the resolved features; no consent to one's own offer; record survives concurrent update | `HA43`, `CD28`, `HA46`, `CN67`, `ESR1` |

Walked without change: `gdpr.Art.5` (purpose limitation and minimisation are
stated per stream permission; features are one more instance, no claim
shifts), `iso-27701.A.7.3.4` and `hipaa-privacy.164.508` (withdrawal mapping
unchanged; the self-relationship deletion path is a legacy edge),
`iso-27701.A.7.4.2` and `soc2.P3.1` (the permission-shaped limit already
stated covers the chat permission), `soc2.CC6.1` / `CC6.3` and
`iso-27001.A.5.15` (no token-class change, the gate is CMC-internal and
cited on the HIPAA access-control row), `hipaa-security.164.312(c)(2)`,
`soc2.PI1.5` (the fix is a lost-update guard, not a tamper-detection
mechanism or stored-information completeness), `iso-27001.A.8.26` (no new
application-security requirement surface), `gdpr.Art.26` (two distinct
accounts is already the premise). Context note updated:
`context/cmc-consent-primitives.md` (offer `features` comment; new sections
"Relationship features" and "An account cannot consent to itself"; Art.7
demonstrability bullet; server-owned fields and the concurrent-update merge;
code references). Release names corrected in the same pass: the work walked on
2026-10-05 (B.1 above) shipped as open-pryv.io 2.0.0-rc.36 and `@pryv/cmc`
3.18.0, so "the release after 2.0.0-rc.35 (expected ...)" now reads
2.0.0-rc.36 in `gdpr.Art.7`, `gdpr.Art.8`, `iso-27001.A.8.26`,
`iso-27701.A.7.3.4`, `hipaa-privacy.164.508`,
`context/cmc-consent-primitives.md`, `context/delegation-model.md` and FAQ
Q19. B.2 (no new event-type format; `consent/accept-cmc` `content.features`
is now validated by the CMC plugin; data-types 1.1.3 declares it on
`consent/accept-cmc`, the runtime check stays the plugin's), B.3, B.4, B.6, B.9,
B.10: none. B.11: no new config key, header, platform DB or backup change;
the integrity rows it lists were walked here.

**Correction made in the same pass: event history is opt-in.** Rows said or
implied that an event update always keeps the prior value. In open-pryv.io
both built-in stores keep event history only with
`versioning.forceKeepHistory: true`, and the default configuration ships
`false` (accesses are always versioned; that part was right). The audit log
records who changed which event and when (for an update, the event key and
the integrity hash as written), never the prior value. New context note
`context/event-history.md`. Tier change: `hipaa-privacy.164.526` `implemented`
to `configurable` (effort `high`, one setting, config key
`versioning.forceKeepHistory`), because §164.526(c)(1) asks for the
amendment to be appended to or linked from the amended record, which the
default configuration does not keep. Reworded, no tier change: `gdpr.Art.5`
(overview, §1(d)), `gdpr.Art.7` (overview), `gdpr.Art.12`, `gdpr.Art.13`,
`gdpr.Art.16`, `ccpa.1798.106`, `pipeda.Principle.4.6`,
`swiss-nlpd.Art.6`, `swiss-nlpd.Art.19`, `hds.Activity.6`,
`hipaa-privacy.164.508`, `164.530(i)`,
`hipaa-security.164.312(c)(2)` (now cites the integrity hash in the audit
row, `[WNWM]`), `164.316(b)(1)`, `164.316(b)(2)(iii)`, `iso-13485.4.2.4`, `iso-13485.7.3.10`, `iso-27701.A.7.2.4`,
`A.7.4.3`, `soc2.PI1.3`, `PI1.5`, `P5.2`, `P7.1`; context notes
`cmc-consent-primitives.md`, `data-accuracy-structural-vs-semantic.md`;
`docs/pryv-primitives.md` (event), `docs/facilitation-typology.md`, FAQ
accuracy entry.

**Walked 2026-10-13 for open-pryv.io 2.0.0-rc.46 to 2.0.0-rc.50**: no change
to the token classes of consent-bearing methods. The credential methods
refused inside batch calls and over socket.io (rc.47) are credential entry
points, recorded on the authentication / rate-limit rows. See
`SECURITY-REVIEW-2026` in Section A.

**Pre-release walk 2026-10-14 for group accounts over CMC (designed, NOT
released; `GROUP-ACCOUNTS-CMC` in Section A)**. A new consent-bearing trigger
with its own gate, and a new access role:
- `consent/member-access-cmc` (mints an access on a patient account through
  the group's grant) may be written only by a membership access
  (`clientData.cmc.role: 'member'`) or the group's personal token
  (`cmc-member-access-not-member` otherwise), within the membership's team
  streams, with permissions inside the patient's offer, bounded expiry, a
  rate limit and one mint in flight per membership.
- The membership access is NOT exempt from the personal-token gate:
  `consent/accept-cmc` and `consent/scope-update-cmc` on the group account
  stay owner / delegate only, so a member cannot accept patient invites or
  widen grants on the group's behalf.
- Membership offers (`request.membership: true`) are constrained at write
  and at accept (team streams only, `read` / `contribute`, no feature
  permissions, never delegable, never `:_cmc:inbox`).
- Delegation rules unchanged: a delegate token may accept a membership
  (lineage, ends at detach unless kept), and stays refused on
  `consent/request-cmc` / `consent/scope-update-cmc`.
Rows: `gdpr.Art.7` and `gdpr.Art.32`, `hipaa-security.164.312(a)(1)`,
`soc2.CC6.2`, `soc2.CC6.3`, `iso-27001.A.5.15`, `iso-27001.A.5.16` get a
chip (Section A); `hipaa-security.164.312(d)` and `soc2.CC6.1` walked
without change (members authenticate as their own accounts through the
existing sign-in; no new authentication mechanism). Context notes:
`context/cmc-consent-primitives.md` (new sections "Who can read the grants an
account received" and "Group accounts"), `context/delegation-model.md`.
Re-walk at release.

**Release walk 2026-10-15 for open-pryv.io 2.0.0-rc.53**: shipped as above,
with three differences the rows now state. The mint gate admits a membership
access only: the group's personal token is refused too
(`cmc-member-access-not-member`), so the first bullet's "or the group's
personal token" did not ship. The delegation grant guard exempts
`consent/request-cmc` written through a membership a delegate approved, and
nothing else, so members publish the group's patient invites `[DDG04]`; a
delegate cannot approve a membership requested from their own account
`[MB34]`. Offers of any kind (not only memberships) can no longer ask the
streams the plugin manages on the accepter's account (`:_cmc:inbox`,
`:_cmc:_internal`, chats / collectors, the `:_cmc:apps` root) `[CN71]`,
`[MB35]`, `[VC09]`. Rows rewritten as listed under `GROUP-ACCOUNTS-CMC` in
Section A; `hipaa-security.164.312(d)` and `soc2.CC6.1` walked again without
change.

**Walked 2026-10-20 for open-pryv.io 2.0.0-rc.56** (tag `2.0.0-rc.56`, commit
`d8556b84`; merges `61a94e69` for the store-prefixed-id guards, `2975ead2` for
the counterparty destination guard, `e5a6df0d` for stream moves, `0886dab5`
for the deletion-record retention, `fb6da02d` for platform names). A security
release. No token-class change on consent-bearing methods, but several guards
the rows cite had a gap this release closes, so the access-control rows were
walked; rows that stated a protection the gap contradicted now say, neutrally,
from which release it holds. No tier shift, no `planned:` chips involved,
`reviewed_at` left unchanged.
- **Store-prefixed stream ids** (every guard judges the canonical spelling:
  `:local:<id>` and the account store's prefix): plugin-managed regions of
  `:_cmc:` and `:_delegation:*` closed to user writes for every token, the
  owner's included, also as the parent of a created or moved stream, and
  plugin-managed streams cannot be moved or trashed `[CNRP1]` to `[CNRP7]`,
  `[CRPP1]`, `[CRPP2]`, `[DSC05]`, `[CSU01]`, `[CSU02]`, `[DSU01]`,
  `[DSU02]`, `[CNM2A]`, `[CNM2C]`; account-field guards (primary email only
  through `account.update`, non-editable and hidden fields, level caps on
  account-stream permissions) on events and on access creation and update,
  the creator's own permission check included `[ASA1]` to `[ASA7]`; the
  capability re-read before an accept mints `[IA24]`, `[IA25]`.
- **Retry worker processes only server-written records** (author, stream and
  type checked; foreign records retired `cmc-retry-foreign-record`) `[RQ32]`,
  `[CNM2B]`; a retried accept the server authored is refused `[RQ30]`,
  `[RQ31]`.
- **Stream moves** need manage on the whole moved subtree for an app or shared
  access, trashed descendants included; a parent inside the moved subtree is
  refused for every access; the permission walk stops on a stored cycle
  `[STMV]` (`[SMV1]` to `[SMV12]`).
- **Single-use invite withdrawal**
  (https://github.com/pryv/open-pryv.io/issues/160):
  `consent/invalidate-link-cmc` withdraws an open single-use invite; a
  withdrawal racing an accept wins; a consumed one stays a no-op; the offer
  stays readable through the withdrawn link until expiry `[CN100]` to
  `[CN103]`, `[IS13]`, `[CMCIL-C]`, `[CMCIL-C2]`.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| gdpr | Art.32 | access-control bullet: single-use invite withdrawal, stream-move rule, account-field guards (with what the earlier releases allowed); delegate-account bullet: namespace closed by every spelling and as a parent, CMC regions likewise, retry worker; new "Calls to a counterparty" bullet (B.11) | `CN100`, `CN102`, `CNRP1`, `CNRP6`, `CNRP7`, `DSC05`, `DSU02`, `CNM2A`, `CNM2B`, `RQ32`, `ASA1`, `ASA6`, `SMV1`, `SMV10` (+ B.11 codes) |
| gdpr | Art.7 | §3 note: a revoke notice to a refused destination is not queued; the retry loop acts only on server-written records | `HR41`, `RQ33`, `RQ32` |
| iso-27001 | A.5.15 | new paragraphs: plugin-managed and account streams judged by every spelling (correction: earlier releases held for canonical ids only); stream-move rule | `CNRP1`, `CNRP6`, `CNRP7`, `DSC05`, `ASA3`, `ASA6`, `SMV1`, `SMV4`, `SMV10` |
| iso-27001 | A.8.2 | new detail: account-field guards; correction, earlier releases let an access holding `contribute` on the email field change the primary email, and a `*` app grant an account field | `ASA1`, `ASA2`, `ASA3`, `ASA6` |
| iso-27001 | A.8.3 | new detail: stream-move rule; correction, earlier releases let a lower-granted child move into the target parent's permissions | `SMV1`, `SMV2`, `SMV3`, `SMV4`, `SMV5`, `SMV10` |
| hipaa-security | 164.312(a)(1) | new paragraphs: plugin-managed and account streams by every spelling, retry worker, stream moves (with the earlier gap) | `CNRP1`, `CNRP6`, `CNRP7`, `DSC05`, `ASA1`, `ASA2`, `ASA3`, `ASA6`, `CNM2B`, `RQ32`, `SMV1`, `SMV4` |
| soc2 | CC6.1 | new paragraph: privileged streams by every spelling (with the earlier gap) | `ASA1`, `ASA2`, `ASA6`, `CNRP6`, `CNRP7` |
| soc2 | CC6.3 | new paragraph: least privilege when streams move; correction, the overview's "cannot touch out-of-scope data" did not hold for stream moves before rc.56 | `SMV1`, `SMV2`, `SMV3`, `SMV4`, `SMV10` |

Context notes: `context/cmc-consent-primitives.md` (table row and paragraph
on `consent/invalidate-link-cmc`; new sections "Plugin-managed regions are
closed by every spelling of an id" and "Calls to a counterparty: destination
guard"; revoke-notice delivery residual; code references),
`context/delegation-model.md` (namespace guard posture: rc.56 closure and the
earlier gap), `docs/pryv-primitives.md` (stream primitive: move rule,
plugin-managed streams by every spelling).

Walked without change: `soc2.CC6.2`, `iso-27001.A.5.16`,
`hipaa-security.164.312(d)` (no authentication change);
`iso-27001.A.5.18` (lifecycle of access rights unchanged; the move rule is
recorded on A.5.15 / A.8.3); `iso-27701.A.7.3.4`, `hipaa-privacy.164.508`
(withdrawal of a consent given is unchanged: withdrawing an unaccepted invite
is the requester's act, before any consent exists; it is recorded on
`gdpr.Art.32` and the CMC context note); `gdpr.Art.8` (no change to the
carer / delegate consent paths); `gdpr.Art.25` default 10 (consent still
required; the invite withdrawal narrows exposure, already covered by Art.32);
`hipaa-security.164.312(c)(1)` and `soc2.PI1.3` (the retry-worker fix stops a
crafted record being acted on, recorded as access control; no stored-record
integrity claim shifts). B.1: no new API method; `consent/invalidate-link-cmc`
gains the single-use case and new error ids (`cmc-reserved-stream`,
`delegation-reserved-stream`, `cmc-retry-foreign-record`,
`cmc-retry-system-authored`, `cmc-handler-destination-refused`,
`cmc-capability-destination-refused`) are cited where the rows need them.
B.3, B.4, B.6, B.9, B.10: none.

**Not row-relevant**: usernames and the platform's DNS names share one
namespace (registration, `check_username`, username change, admin
pre-registration and delegated account creation refuse core ids,
`dns.staticEntries` keys and runtime DNS record names; a new DNS record or
core id under an account's name is refused; `[RR13]`, `[RR14]`, `[PLH7]`,
`[PLH8]`, `[BNCX4]`): a reachability fix no row claims against. The backup
rows' "a restore refuses names the platform routes itself" (`[BKRN1]` on
`hipaa-security.164.308(a)(7)(ii)(A)`, `iso-27001.A.8.13`, the
`backup-restore` primitive) holds and now covers these names too: walked
without change. `streams.update` refusing a `parentId` inside the moved
subtree for every access (`[SMV10]`) is cited with the move rule.

**Next release (unreleased on open-pryv.io master at this walk, not claimed by
any row)**: the receiver-owned fields of a received revoke notice
(`superseded`, `backChannelAccessId`, `dataGrantAccessId`,
`revokedAccessIds`) written by the receiving server only (`d4fa7acc`); event
type catalogue 1.3.1 and 1.3.2 (description changes, B.2 below); upgrade
advice wording; licence headers on three scripts; a test made independent of
its neighbour. `context/cmc-consent-primitives.md` says a late notice "is
marked `content.superseded` on arrival", which holds before and after; re-walk
`gdpr.Art.7` and that note at the release that carries `d4fa7acc` in case the
server-owned wording is wanted.

**Walked 2026-11-09 for open-pryv.io 2.0.0-rc.64 to 2.0.0-rc.77** (record
under B.9). Token-class rules added: `POST /oauth2/authorize/accept` takes
the account holder's personal token only (rc.68, `403 access_denied`
otherwise); account fields are writable by the personal access only, a
consent asking to write them is refused (rc.65, BREAKING); the address-alias
methods take the personal token only (rc.76). Rows `gdpr.Art.7`,
`hipaa-security.164.312(a)(1)` updated; the CMC consent triggers are
unchanged.

**Walked 2026-12-01 for the revoke gate (open-pryv.io 2.0.0-rc.96, merged
`71da746d`, not released) and app-token leave (2.0.0-rc.97, not merged or
released)**. Token-class change on `consent/revoke-cmc`, in two steps:
- rc.96: the `accesses.delete` rule (personal token; the access itself
  unless `selfRevoke` is forbidden; an app access for the shared accesses
  it created) is now applied when the trigger is written (`403`,
  `cmc-revoke-forbidden`, nothing stored), and a replay is judged
  against the access that wrote it. Before, a refused revoke could be
  carried out later by the retry loop for any app or shared token able
  to write in a `:_cmc:apps` scope `[RVGT1]`, `[RVGT2]`, `[HRRP4]`,
  `[HRRP5]`, `[RQRF1]`. The token classes allowed do not change; the
  gap closes.
- rc.97: an `app` access holding `contribute` or `manage` on a
  `counterparty` relationship's scope stream may also end it. `shared`
  accesses (memberships included) never take this branch, and a
  membership seen from the group's side stays an administrator's act.
  Widens who may end a consent, never who may grant one.
Rows: `gdpr.Art.7`, `gdpr.Art.32`, `hipaa-security.164.312(a)(1)`,
`iso-27001.A.5.15`, `iso-27001.A.5.18`, `soc2.CC6.3` updated;
`hipaa-security.164.312(d)`, `soc2.CC6.1`, `soc2.CC6.2`,
`iso-27001.A.5.16` walked without change (no authentication change, the
removal path is the same sweep). Context note
`context/cmc-consent-primitives.md` gates section. Detail and the "At
release" steps: the Section A entry of the same date.
Released: rc.96 (tag on `3db9d23b`, 2026-12-01) and rc.97 (tag on
`57b61fe5`, 2026-12-02); at the release step the rows also state that an
app holding `*` at `contribute` or `manage` covers every scope stream
`[HRAP7]`.

**Walked 2026-12-21 for relationship reach (open-pryv.io master, the
release after 2.0.0-rc.110, not yet released)**. Token-class rules added:
- `cmc.reachRoster` / `cmc.reachAccess` take the personal access, or an
  access holding `relationshipReach: allowed` (the one feature permission
  never held by default, given to a child only by an access that holds it)
  that anchors the relationship's scope stream; for an OAuth session or an
  access it created, the consent grant is judged too, live at each call
  `[RFO5]`, `[RRO1]`, `[RRM3]`, `[RAS12]`.
- On a relationship with reach, the accepting core refuses an access
  created through the consent grant without a stamp naming who it is for
  (`cmc-stamp-required`); a reach access's permissions and expiry change
  through the personal access only `[RST5]`, `[RST7]`.
- A consent offer, a scope request and a scope update cannot hold
  `relationshipReach: allowed` `[RFO12]`, `[RFO12B]`, `[RFO12C]`.
- Registry-lineage accesses (and any OAuth session holding the feature)
  read, list and write nothing under `:_cmc:` `[RFO8]`, `[RFO13]`.
The CMC consent triggers' personal-token gates are unchanged. Rows: the
Section A entry of that date (`gdpr.Art.7`, `hipaa-security.164.312(a)(1)`).

### B.9: OAuth2 authorization server (`open-pryv.io/components/oauth2/`)

New in `open-pryv.io 2.0.0-rc.8` (squash `8abb86a4`): a standards-based
OAuth2 authorization-code + PKCE authorization server, discovery
(`GET /.well-known/oauth-authorization-server`), `GET /oauth2/authorize`,
`POST /oauth2/token` (`authorization_code` / `refresh_token` /
`client_credentials`), curated-only client registration via
`bin/oauth-client.js`, exact-match redirect-URI validation (loopback-port
carve-out; fragments rejected), mandatory PKCE (S256), short-TTL access
tokens + single-use rotating refresh tokens, and a granular consent screen
whose durable record is a cross-account CMC data-grant.

Config lives under the `oauth:` block (`oauth.accessTokenTTL`,
`oauth.refreshTokenTTL`, `oauth.refreshTokenAbsoluteTTL`,
`oauth.clientRegistration.mode`, `oauth.requireAppAccountMfa`,
`oauth.grantTypesSupported`, `oauth.audAllowList`).

**Consent granularity extended 2026-09-17** (open-pryv.io
`feature/consent-permission-optionality`, released in 2.0.0-rc.21):
an `optIn` annotation joins `mandatory` in the consent lexicon, and the
ORIGINAL auth-request path (`POST {serviceInfo.access}`) gains both a consent
form and the server-side grant validation it never had. Rows refreshed:
`gdpr.Art.7` (§4 granular consent + the new validated legacy path, `tests:`
gains `RA71`, `RA72`, `PS11`, `PS13`) and
`context/cmc-consent-primitives.md` (new "Per-permission annotations"
section). ⚑ The cited test codes exist on that branch only, so this matrix
change lands with the merge, not before it.

Rows refreshed on this landing (delegated-app authN/authZ + consent):
- `hipaa-security.164.312(d)` (person/entity authentication) +
  `164.312(a)(1)` (access control).
- `soc2.CC6.1` / `CC6.2` / `CC6.3` (logical access, credential issuance,
  access modification/removal).
- `iso-27001.A.5.15` (access control) / `A.5.16` (identity management) /
  `A.5.17` (authentication information).
- `gdpr.Art.32` (security of processing) + `gdpr.Art.7` (conditions for
  consent, granular consent screen as a second demonstrability path).
- `context/cmc-consent-primitives.md` (consent-record inventory).

**Audit family refreshed 2026-07-21** (was deliberately deferred while
`components/oauth2/src/audit.ts` was a no-op stub): `oauth.*` audit
emission shipped in open-pryv.io `07b6d3b6` (merge of the audit-wiring
branch; consent lifecycle / code exchange incl. replay / token
lifecycle, user-less events syslog-only) and refresh-token
reuse-detection with chain revocation + `oauth.token.reuse_detected` in
`829f7238`. Rows updated accordingly: `hipaa-security.164.312(b)`,
`iso-27001.A.8.15`, `soc2.P6.2`, `gdpr.Art.30` (all now cite `OE07`
and/or describe the authorization-activity coverage). New config key:
`oauth.refreshReuseGraceSeconds` (replay grace window, default 10 s,
0 = strict).

**DPoP sender-constrained tokens landed 2026-07-21** (open-pryv.io
`9a874599`): RFC 9449 proof-of-possession, a client proves it holds a
key on each request, the issued token is bound to that key's thumbprint,
so a stolen DPoP token is useless without the private key. Opt-in and
additive (Bearer unchanged); ES256 only in v1. `hipaa-security.164.312(d)`
(person/entity authentication) now describes it; the same authentication /
logical-access family remains a refresh candidate as the property
strengthens token-theft resistance, walk `soc2.CC6.1`, `iso-27001.A.5.17`,
`gdpr.Art.32` when next touched. New config key: `oauth.dpop.clockSkewSeconds`
(proof freshness window, default 120 s). ⚠️ Deployment note captured in the
row + config: DPoP requires a trusted proxy that overwrites X-Forwarded-Host
/ -Proto. Client helper (lib-js) + operator revoke-by-key-thumbprint are
follow-ups, not yet shipped. *(Both landed since, see the next entry.)*

**DPoP client + operator revocation landed 2026-07-22/23**: the two
follow-ups above plus client-revoke live propagation:
- **lib-js DPoP client** shipped in `pryv` 3.10.0 (`SignedConnection`,
  `OAuth2Client({dpop: true})`), the client side of the
  `hipaa-security.164.312(d)` story is no longer pending.
- **Operator revoke-by-key** (open-pryv.io `4c0a5ade`): platform-wide
  tombstone by RFC 7638 thumbprint; live DPoP-bound tokens rejected on all
  cores within `oauth.dpop.keyRevokeCheckSeconds` (default 30 s); advisory
  per-client key inventory (`list-keys`). Recorded in
  `hipaa-security.164.312(d)`.
- **Client revocation reaches live tokens** (open-pryv.io `7b6321aa`):
  `revoke <clientId>` now cuts existing access tokens cluster-wide within
  `oauth.clientRevokeCheckSeconds` (default 30 s), incl. a socket.io sweep,
  previously issued tokens lived out their TTL. Recorded in `soc2.CC6.3`.
  Next-touch refresh candidates for the removal/termination family:
  `hipaa-security.164.308(a)(3)(ii)(C)`, `iso-27001.A.5.18`, `gdpr.Art.32`.

**Owner-only consent, 2026-09-18**: `POST /oauth2/authorize/accept` refuses a
token obtained through account delegation (`403 access_denied`, nothing
minted, `[OE27]`), since the OAuth access carries no delegation lineage and
would outlive the delegation. Rows refreshed: `gdpr.Art.7`,
`hipaa-security.164.312(a)(1)`, `iso-27001.A.5.15` (with the B.8 entry of the
same date). Released in open-pryv.io 2.0.0-rc.23.

**Walked 2026-10-13 for open-pryv.io 2.0.0-rc.46 to 2.0.0-rc.50**: PKCE values
must have the RFC 7636 form (rc.50, `[PKCF1]`, `[PKCV1]`) and a signed `state`
with a non-ASCII signature is refused (rc.47, `[OE29]`); no row change (the
rows already claim mandatory S256 PKCE). See `SECURITY-REVIEW-2026` in
Section A.

**Walked 2026-11-09 for open-pryv.io 2.0.0-rc.64 to 2.0.0-rc.77** (tags
rc.64 `0e614118`, rc.65 `f4d99a49`, rc.66 `18c60698`, rc.68 `92a73bbe`, rc.69
`784a9a47`, rc.70 `5b54bdf0`, rc.71 `ba3b8c2b`, rc.72 `a95b3478`, rc.73
`6c6a97eb`, rc.74 `4cac81e3`, rc.75 `21c7c54a`, rc.76 `6e3b241b`, rc.77
`c963e25a`; all released and deployed; SECURITY-AUDIT.md revisions for each).
The OAuth2 arc of these releases, walked once across the rows it touches. No
Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. Public description: [OAuth2](https://pryv.github.io/customer-resources/auth-oauth2/)
and [Adapter routes](https://pryv.github.io/customer-resources/adapter-routes/)
(sources `dev-site2/src/content/docs/customer-resources/auth-oauth2.md`,
`adapter-routes.md`). What shipped:
- **Withdrawal and narrowing reach live tokens**: grant deletion deletes the
  app's live sessions and the accesses they created (rc.64, Medium in the
  audit report), a refresh mints the meet of session and grant (rc.66), a
  narrowed grant re-cuts live sessions (rc.68) and the accesses sessions
  created (rc.70, Medium) `[OE31]`, `[PMRG2]`, `[OSUB1]`, `[OSUB3]`; account
  fields writable by the personal access only (rc.65, BREAKING, Medium)
  `[ACSW1]`; a consent refused for its permissions is final (rc.65)
  `[RQAS1]`.
- **Operator-registered clients and the OAuth extension** (rc.68):
  `bin/oauth-client.js create-registry`, mandatory `--subject-type`,
  `customExtensions.oauthExtension`, `oauth.extensionOptions`,
  `oauth.extensionHookTimeoutMs`; core guards on every consent (no account or
  system streams, `*`, `manage`), default-forbidden `webhooks`,
  `secretSharing` and (rc.70, BREAKING) `accessCreation`; durable record an
  app access `oauth-grant:<clientId>`; the session minted at consent is
  written by the system (no `accesses.create` audit row); vetting `review`
  status, suspension reaching the data API and `client_credentials`
  (rc.71, Low), `purge-grants`, regions, `oauth.logoHosts`, entry ceiling
  `[OACR1]`, `[OCLI19]`, `[ORF1]`, `[ORGP1]`.
- **OpenID Connect, revocation, introspection, pseudonymous subjects**
  (rc.69): `oauth.signingKeys`, `oauth.idTokenTTL`, single-use nonces
  (`oauth.nonce.reused`), `POST /oauth2/revoke`, `POST /oauth2/introspect`
  (`oauth.token.introspected`, syslog), pairwise subjects and **alias-bound
  addressing** (Medium; lifts the alias limit every citing row stated, see
  below), `oauth.refreshRetireGraceSeconds` (60 s), a refused refresh no
  longer consumes its token (Medium), refresh ids hashed in audit rows,
  `oauth.audAllowList` removed `[OXD01]`, `[OXN02]`, `[ORVK1]`, `[OXI06]`,
  `[AL13]`, `[OPSE5]`, `[ORET1]`, `[ORL04]`, `[ORL12]`.
- **State keys** `oauth.stateKey` / `sso.stateKey` (rc.69, required rc.70,
  admin-key fallback removed) `[OXSK1]`, `[CKOC2]`.
- **Client authentication** (rc.70, rc.74): pinned assertion algorithms
  (`RS256` added rc.74), `kid` required in multi-key sets (BREAKING),
  `jwks_uri` through the outbound guard, per-client lifetimes, a 30-day
  secret rotation window, an 8 KiB scope cap, RFC 8707 `resource` with
  `invalid_target` (BREAKING), a quadratic-regex fix (Medium), `auth_time` =
  last sign-in `[OCAK2]`, `[OCAK7]`, `[OCAK14]`, `[OCAK23]`, `[ORI03]`,
  `[OREG17]`.
- **Removed `oauth.requireAppAccountMfa`** (rc.71): never enforced.
- **Token exchange** (RFC 8693, rc.73): `--can-exchange`,
  `oauth.audienceBoundSessions` (default `false` from rc.73 to rc.81, `true`
  since rc.82), `oauth.token.exchanged` /
  `oauth.token.exchange_refused` `[OTX03]`, `[OTX05]`, `[OTXE02]`,
  `[OTXE04]`, `[OTXE10]`.
- **Adapter routes** (rc.73): `adapterRoutes` (default `{}`), unauthenticated
  forwarding to an operator sidecar, `adapter` a reserved username
  `[ADRI03]`, `[ADRI09]`, `[ADRC03]`, `[ADRE05a]`.
- **Client metadata documents** (rc.74, `oauth.clientMetadataDocuments.*`,
  `mode: off` by default): URL-identified clients, reach from the operator's
  template, guarded fetch, `oauth.client.metadata_fetched` /
  `metadata_refused` (syslog); revoke epoch with a 5 s margin for every client
  kind (Low); OAuth-only CORS policy; consent `421 wrong_core` `[OCMD01]`,
  `[OCMD03G]`, `[OCMDE06]`, `[OCMDE13]`, `[OCMD18]`, `[OACO1]`.
- **Per-user addresses** (rc.75): `{username}` audience entries bound to the
  signed-in account (`audience-account-mismatch`, `audience-not-listed`),
  `subject_token_resource`; adapter ingress by username (`X-Adapter-Name`,
  `X-Adapter-Base`, client copies removed, `421 wrong-core`, not audited)
  `[OPUE2]`, `[OPUX11]`, `[ADRU3]`, `[ADRU4]`.
- **Address aliases** (rc.76): `account.addressAliases.create` / `.list` /
  `.delete` (B.1) `[OPAL1]`..`[OPAL4]`.
- **Per-user issuer** (rc.77): `oauth.perUserIssuer` (default `false`,
  platform-wide, DNS topology only), audit reason `issuer-account-mismatch`
  under `oauth.consent.refused`; consent at another issuer `400
  issuer-mismatch` (not audited) `[OPIU1]`, `[OPIU3]`, `[OPIS4]`,
  `[OPIS5]`, `[OPIS6]`, `[CKPU1]`, `[CVOA11]`.
- **Audit outcome** (rc.77): a streamed call the client cut short is
  audited as an error (`client-closed-request`) `[AUAB3]`.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| hipaa-security | 164.312(d) | correction: `oauth.requireAppAccountMfa` was never enforced (removed rc.71), key dropped from `config_keys`; new paragraph on client authentication, OpenID Connect, state keys, per-user issuer | `OCAK2`, `OCAK7`, `OCAK14`, `OCAK23`, `OTPA1`, `OTPA3`, `OXD01`, `OXD04`, `OXN01`, `OREG17`, `OXSK1`, `OREG16`, `OPIS4`..`OPIS6`, `OPIU3` |
| hipaa-security | 164.312(a)(1) | new paragraph: what an OAuth2 grant can reach (withdrawal, narrowing, registry guards, alias binding, per-user addresses, suspension, token exchange and the `audienceBoundSessions` default, adapter routes) | `OE31`, `OSUB1`, `OSUB3`, `ACSW1`, `ACSW2`, `OACR1`, `OACR2`, `AL13`, `OPSE5`, `OPUE2`, `OPAL2`, `ORF1`, `OTX05`, `OTXE04`, `OTXE02` |
| hipaa-security | 164.312(b) | new paragraph: OAuth2 audit additions, what is not audited, correction on streamed calls cut short | `OXN02`, `OPUE2`, `OPIU3`, `OXI06`, `OTX03`, `OCMDE13`, `ORL12`, `OPAL2`, `AUAB3` |
| hipaa-security | 164.312(e)(1) | key sets and metadata documents https only; adapter `upstream` in clear warned | `OCMD03B`, `OCMD03G`, `ADRC03`, `ADRI13` |
| soc2 | CC6.1 | new paragraph: the OAuth2 surface since rc.64 | `ORVK1`, `OXI01`, `OXD01`, `ORI03`, `OTX05`, `OCMDE06`, `OACO1`, `OPUE2`, `OPIS4` |
| soc2 | CC6.2 | registry clients and vetting; **correction**: "curated only" holds while `oauth.clientMetadataDocuments.mode` is `off` | `OCLI19`, `ORF1`, `OCAK14`, `ORF4`, `OCMD01`, `OCMD05`, `OCMDE03`, `OCMDE06`, `OCMDE13` |
| soc2 | CC6.3 | new paragraph: removal and modification reach live tokens (with the earlier gaps named) | `OE31`, `OSUB3`, `PMRG2`, `ORVK1`, `ORET1`, `ORL04`, `ORF1`, `ORGP1`, `OCR02`, `OCMD18`, `OPAL4` |
| soc2 | CC6.6 | outbound guard covers key sets and metadata documents; adapter routes as part of your boundary | `OCMD03B`, `OCMD03G`, `OCMD03H`, `ADRI03`, `ADRI06`, `ADRI09`, `ADRU3`, `ADRU4` |
| soc2 | P6.2 | token exchange recorded as a disclosure to a resource server; introspection in syslog | `OTX03`, `OTXE10`, `OXI06` |
| iso-27001 | A.5.15 | new paragraph: OAuth2 access rules | `OE31`, `OSUB3`, `OACR1`, `AL13`, `OPUE2`, `OTX05`, `OTXE02` |
| iso-27001 | A.5.16 | metadata-document identities; identities an app sees (subject types, address aliases, per-user issuer) | `OCMDE06`, `OPSE1`, `OXD08`, `OPAL1`, `OPAL2`, `OPUE9`, `OCMP11`, `OPIS5` |
| iso-27001 | A.5.17 | refresh retire grace, refused refresh not consumed, hashed ids, key pinning, signing and state keys YAML-only | `ORET1`, `ORL04`, `ORL12`, `OCAK14`, `OCAK2`, `OCAK7`, `OCAK23`, `OXK01`, `OXSK1`, `CKOC2` |
| iso-27001 | A.8.15 | OAuth2 events added; streamed-call outcome | `OXN02`, `OXI06`, `OTX03`, `OCMDE13`, `OPIU3`, `AUAB3` |
| iso-27001 | A.8.26 | outbound guard for key sets and metadata documents (and the `cmc.allowedPrivateHosts` side effect); new adapter-routes block | `OCMD01`, `OCMD03B`, `OCMD03D`, `OCMD03G`, `OCMD03H`, `OCMDE17`, `ADRI03`, `ADRI06`, `ADRI09`, `ADRI13`, `ADRC03`, `ADRC08`, `ADRU3`, `ADRU4` |
| iso-27001 | A.8.11 | alias limit lifted from rc.69 | `AL13`, `OPSE5` |
| gdpr | Art.7 | withdrawal and narrowing at once, re-consent and subject change, refused consent final, registry clients' consent record | `OE31`, `OSUB1`, `OSUB3`, `OCMP7`, `OCMP11`, `RQAS1` |
| gdpr | Art.32 | delegated-app bullet brought to rc.77 (with the "curated-only" correction); pseudonymisation bullet: alias limit lifted from rc.69; counterparty bullet: key sets and metadata documents; new adapter-routes bullet | `AL13`, `AL03`, `OPSE5`, `OPSE16`, `OPSE17`, `OE31`, `OSUB3`, `OPSE1`, `OXD08`, `OTX05`, `OCAK7`, `OPUE2`, `OPIU3`, `OCMD03B`, `OCMD03G`, `ADRI09`, `ADRU3` |
| gdpr | Art.4 | pseudonymisation mapping: alias limit lifted from rc.69 | none |
| hipaa-privacy | 164.514(c) | alias limit lifted from rc.69; de-identification determination stays yours | `AL13`, `OPSE5` |
| iso-27701 | A.7.4.5 | alias limit lifted from rc.69 | none |
| ccpa | 1798.140(ae) | alias-only pattern: limit lifted from rc.69 | none |
| soc2 | C1.1 | alias limit lifted from rc.69 | none |

**Correction carried across rows: the alias limit.** The 2026-10-29 re-check
(Section A, `ALIASES`) put on every row citing `randomAlias` that a holder who
guesses the username can confirm it, "lifted only when alias-bound addressing
ships". It shipped in 2.0.0-rc.69 (`784a9a47`): every such row, the
`randomAlias` primitive (now also describing pairwise subjects and address
aliases), `docs/implementer-faq.md`, `context/privacy-by-design-and-default.md`,
`context/data-masking-projection-vs-transformation.md` and the proposal now say
so, naming earlier releases as the gap.

Also updated: `context/cmc-consent-primitives.md` (registry clients' consent
record; correction: the note said OAuth2 audit emission was a no-op stub, true
only before `07b6d3b6`). Walked without change:
- **Authentication family, other rows** (`hipaa-security.164.308(a)(5)(ii)(D)`,
  `soc2.CC6.1` sign-in parts): no change to account-holder sign-in; the
  second factor protects the sign-in that grants consent.
- **DSAR and erasure families** (`gdpr.Art.15`, `Art.17`, `Art.20`, …): address
  aliases are deleted with the account like any alias (rc.76); OAuth grants
  and sessions are accesses, already covered.
- **Records of processing** (`gdpr.Art.30`): the register derivation from the
  audit trail holds; new events listed on the audit rows.
- **Transport rows, other** (`hipaa-security.164.312(e)(2)(*)`,
  `iso-27001.A.8.20`, `soc2.CC6.7`): no change to TLS; the OAuth-only CORS
  policy (rc.74) is recorded on `soc2.CC6.1`.
- **Privacy by default** (`gdpr.Art.25`): every new switch defaults to the
  narrower behaviour (`mode: off`, `perUserIssuer: false`, adapter routes
  off, registry default-forbidden features, the metadata template's
  `subjectType: pairwise`); `audienceBoundSessions` was the one wider
  default (`false`, rc.73 to rc.81) and is `true` since rc.82.
B.1 (address aliases), B.8 (token classes) and B.11 (config keys) carry
pointers to this entry. B.2, B.3, B.5, B.6, B.10: none.

**Walked 2026-11-12 for open-pryv.io 2.0.0-rc.79 and 2.0.0-rc.80** (tags
rc.79 `61805f71`, rc.80 `26f07a8e`; both released and deployed). No Section A
slug, no `planned:` chip, no tier shift; `reviewed_at` left unchanged. What
shipped:
- **`address-alias-held`** (rc.79): the account owner consenting at one of
  their address aliases that another app's grant holds is refused `403
  access_denied` with `reason: address-alias-held` at
  `/oauth2/authorize/offer` and `/accept`, audited under
  `oauth.consent.refused` with that reason (no alias in the audit row),
  instead of `audience-account-mismatch`. The refusal itself is not new
  (the alias was already held), only its reason; every other case keeps
  `audience-account-mismatch`, so another account learns nothing; the owner
  already sees the holding app in `account.addressAliases.list` (`heldBy`,
  rc.76) `[OPUE22]`, `[OPUE9]`, `[OPUE17]`.
- **Registry client stamp** (rc.80): the consent grant and every session of
  an operator-registered client carry `clientData.oauth.client = { name?,
  origin: "operator" }` (the name the operator registered, never one from a
  request); a metadata-document client's stamp (since rc.74, `{ name?, host,
  url }`) gains `origin: "metadata-document"`. Server-owned, refused by
  `accesses.update`; re-stamped at the next consent (grant) and refresh
  (session); a derived session (token exchange) carries none
  `[OCMP22]`, `[OREG12]`, `[OCMD13]`, `[OCMDE15]`.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| gdpr | Art.7 | registry clients' consent record names the app (`clientData.oauth.client`, server-owned) | `OCMP22`, `OREG12`, `OCMDE15` |
| gdpr | Art.15 | recipients that are OAuth2 apps are named by Pryv on the subject's accesses | `OCMP22`, `OCMDE15` |
| hipaa-security | 164.312(b) | `address-alias-held` added to the `oauth.consent.refused` reasons; no alias in the payload | `OPUE22` |

Also updated: `context/cmc-consent-primitives.md` (registry clients' record
names the app) and `docs/pryv-primitives.md` (`clientData`: the server-owned
keys a client cannot set). Walked without change:
- **Access control and identity** (`hipaa-security.164.312(a)(1)`,
  `iso-27001.A.5.15`, `iso-27001.A.5.16`): an address alias held by one
  app's grant was refused to another app before rc.79 as well; only the
  reason the owner reads changed.
- **Audit, other rows** (`iso-27001.A.8.15`, `soc2.P6.2`, `gdpr.Art.30`):
  A.8.15 lists reasons "including" and points to
  `hipaa-security.164.312(b)` for the full list; P6.2 and Art.30 name the
  `oauth.*` family, not its reasons.
- **Alias rows** (`gdpr.Art.32` alias-bound addressing, `soc2.CC6.3`
  alias deletion `[OPAL4]`, `iso-27001.A.8.11`): no change to what an
  aliased token answers or to alias withdrawal.
- **Client identity and issuance** (`soc2.CC6.2`, `hipaa-security.164.312(d)`):
  the stamp is a record of the app on the user's side, not a credential;
  registration and vetting unchanged.
- **Consent rows elsewhere** (`soc2` privacy criteria, `iso-27701`,
  `hipaa-privacy`, `pipeda`, `swiss-nlpd`): they cite the access +
  `clientData` as the record, which still holds; the OAuth detail lives on
  `gdpr.Art.7`.
The CMC member-access budgets of rc.79 (new `cmc:memberAccess:*` keys) are
recorded in `context/workforce-access-patterns.md` and walked under B.11
("Walked 2026-11-12 for open-pryv.io 2.0.0-rc.79, CMC member-access
budgets"), not in this entry. B.1, B.8: no entry (no new method or token
class for these two changes).

**Walked 2026-12-01 for OAuth registration modes, validation levels,
review and the developer API (open-pryv.io 2.0.0-rc.91 to 2.0.0-rc.96)**.
`oauth.clientRegistration.mode: delegated` beside `curated` (default;
`open` refused at boot `[OCVL4]`), the server-decided level (App
Validated, Publisher Validated, Non-Validated) in `POST
/oauth2/authorize/offer` and in the grant stamp `[OCVL5]`, `[OCVL9]`,
`[OCVL11]`, per-level policies (`consent: refuse` also stops refreshes)
`[OCVL12]`..`[OCVL15]`, `[OCVL20]`, developer clients not served under
`curated` `[OCVL19]`, review over HTTP by `app-reviewer` administrators
with the region rule `[ADMO2]`, separation of duties since rc.96
`[ASEP1]`, `[ASEP2]`, `[ASEP5]`, developer API `[OAPP1]`..`[OAPP8]`.
The statements "curated registration only" are gone from the matrix:
`soc2.CC6.1` / `CC6.2`, `gdpr.Art.32`, `iso-27001.A.5.16`,
`hipaa-security.164.312(d)` now say "curated by default, delegated under
your policy". Rows and the full table: the B.1 walk of the same date.
`context/cmc-consent-primitives.md` (the OAuth2 consent section) is
unchanged: the consent record is the same access; the level is a new
stamp field, cited on `gdpr.Art.7`.

**Walked 2026-12-21 for the launch context (open-pryv.io 2.0.0-rc.110)**:
`launch` on `/oauth2/authorize` with the optional extension hook
`verifyLaunch` (fail closed, bounded by `oauth.extensionHookTimeoutMs`);
the verified context sealed (AES-256-GCM under a key derived from
`oauth.stateKey`) in the signed state; subject binding by salted digest or
by account name; one consent per launch (the burn kept 24 hours at least);
`clientData.oauth.launch` server-owned, kept through refresh and token
exchange, answered to the personal access only; the hooks get
`ctx.launch`; audit `launch: true`, `launchId`, four refusal reasons. No
configuration key. Rows and codes: the Section A entry "OAuth launch
context; group-account member accesses bounded by the patient's grant as
it stands".

**Walked 2026-12-21 for the shared-access exchange, bound client
credentials, registry offers with relationship reach and the `jku` check
(open-pryv.io master, the release after 2.0.0-rc.110, not yet
released)**:
- **Token exchange of a shared access**: subject type
  `urn:pryv:params:oauth:token-type:access`, registry flags
  `canExchangeAccess` and `accessExchangeTTL` (at most 90 days, not capped
  by `oauth.accessTokenTTL`), a read-only session bound to the shared access
  through `dataGrantId`, one per access, caller, resource and scope (16 live
  at most), `grantType: 'access-exchange'` in the hooks; audit
  `oauth.token.access_exchanged` / `oauth.token.access_exchange_refused`.
  App review version 3 covers the vetted fields added since version 2;
  reviews stored under versions 1 and 2 keep their digest, so adding the new
  flags takes no client's App Validated level away `[OCVL6]`.
- **`client_credentials` for a registry client bound to one account**:
  registry flag `accountBinding` (vetted), binding row
  `oauth-client-binding/<clientId>` in the platform store (user id and
  core, never a username), `bind` / `unbind` / `show`, five-minute
  sessions of the grant usable through the resource server's token
  exchange only (requires `oauth.audienceBoundSessions` on the core), 16
  scopes per grant; audit `oauth.client.account_bound`,
  `oauth.client.account_unbound`, `oauth.token.client_credentials_refused`,
  `bound: true` on the issuance row; consent refusal
  `client-bound-elsewhere`.
- **Client assertions**: a `jku` other than the registered `jwks_uri` is
  refused for every client; with an inline key set any `jku` is refused.
- **Registry offers and relationship reach**: `--allow-feature
  relationshipReach`, `read` entries on `:_cmc:apps:` streams as anchors
  only, the anchor rule, `clientData.oauth.lineage`.
Rows and codes: the Section A entry "Shared-access exchange,
`client_credentials` for a client bound to one account, relationship
reach". B.1 (methods, fields, error ids), B.8 (token classes) and B.11
(configuration keys, platform store row) carry their parts.

**Walked 2026-12-22 for the OpenID Connect signing keys (open-pryv.io
2.0.0-rc.111)**: `oauth.signingKeys` can be one sealed platform row, read at
each use (discovery, JWK Set, signer, the `openid` gate), replacing the files'
list on every core that applies it without a restart; the first stored key
turns OpenID Connect on there. Rotation by acts with waits the core enforces
(publish 300 s plus two polls before promote, `oauth.idTokenTTL` plus two
polls plus a minute before retire, every core on the current revision; four
keys at most); `force` recorded. id tokens, their claims, the JWK Set's
members (public only) and its cache lifetime are unchanged. The OAuth
extension's options can be a sealed platform row, handed whole to the
extension at the next start of the workers. Rows and codes: the Section A
entry "OpenID Connect signing keys: one sealed platform row, rotated by the
core". B.1 (routes, error ids, trail acts) and B.11 (store keys) carry their
parts.

**Walked 2026-12-23 for open-pryv.io 2.0.0-rc.112** (tag on `5ab0a1de`):
**BREAKING** for registry clients registered with `--account-binding`: no
consent binds the client any more, only the operator's `bind`; until then
every consent is refused (`client-not-bound`), and the refresh and code grants
read the binding (none, or another account: `invalid_grant`, the refused chain
ends); the core warns at boot for an account-bound client with no binding. A
`private_key_jwt` assertion's `jti` stays burnt until `ceil(exp)` plus the
clock-skew tolerance (it was until `exp`); a DPoP proof's `jti` at least to the
end of its `iat` window. A stream moved, or deleted for good, ends the sessions
exchanged from the account's shared accesses and their resource-server copies;
a session bound to a resource server is refused by the previews server with
its `WWW-Authenticate` challenge, as at the API and the series (`[RGD2]`,
`[RGD1]`, not cited: the refusal stood, the header was missing at the
previews). A shared access's forced streams
reach the session its exchange mints. Rows and codes: the Section A entry
"`auth.keyRoot` mandatory, the TOTP secrets moved to a key of their own, ...".

**Walked 2026-12-28 for open-pryv.io 2.0.0-rc.113** (tag on `97c7b903`):
**fail-open fixed**: a process that never read the revoked OAuth clients,
the revoked DPoP keys or a client's status (started while the platform
store did not answer) accepted the tokens of a revoked or suspended client;
the caches now fail closed (the store's error, 503) until a first read
succeeds, and keep the last known set during a later outage as before. A
core started on its boot cache refuses every OAuth session and DPoP-bound
access until the store answers. `bin/oauth-client.js` takes `--config` on
every command (the rc.112 `bind` upgrade step could not be run with a
core's own `--config` before; the environment form was the workaround). No
grant, token or endpoint change otherwise. Rows and codes: the Section A
entry "A core starts on its boot cache while the platform store does not
answer, ..." (`soc2.CC6.3`, `iso-27001.A.8.18`).

### B.10 Observability emitted-surface changes

**Where the work lives**: `open-pryv.io`
`components/business/src/observability/`, and specifically
`schema.ts`. Any change to what may be emitted is a subprocessor
data-flow change and must walk the rows citing the
`observability-provider` primitive.

⚑ **The allow-list IS the control.** Telemetry is constructed from the
compile-time vocabulary in `schema.ts`; a field absent from it has no
code path to any backend. So the review question is narrow and
answerable: does this change add a metric name, an attribute key, an
enum value, or a new vocabulary entry? If yes, it needs the three-layer
proof (constants pinned by tests, the emitter's validation decisions
asserted for accepted *and* refused inputs, and wire-level enumeration
from a running deployment). If no, the posture is unchanged. Never
accept a posture claim proved only against our own exported object:
that is what produced the 2026-07-27 correction.

**Trigger pass outcome (2026-07-28)**: the vendor agent was removed and
the integration rebuilt as an allow-list emitter over OTLP/HTTP
(open-pryv.io `cf4cac7`). This supersedes the 2026-07-27 pass below
rather than extending it: enumerating what must not escape a collector
that sees everything is a control whose strength depends on that
collector's defaults, so the collector is gone. Emitted surface is now
per-method call counts, durations and error counts (labelled with a
registered method id, a status class and an `ErrorIds` code), service
and instance identity, and sanitized stack traces for server-side
faults; error messages, URLs, headers, parameters, bodies, usernames
and log records have no schema key. The outbound-host residual
(`peer.hostname` / `server.address`) is gone with the agent.

**Anonymity controls added the same day (operator ruling: privacy
outranks observability).** Error reports are aggregated by fault and
stamped at the reporting interval rather than the instant of failure,
and the instance id is the machine hostname, never derived from
`core.url` / `dns.domain` (user-facing hosts are `<username>.<domain>`
in DNS-ful deployments, so a URL-derived value was one config change
from putting a username on every datapoint). Reports carry a hard-coded
message chosen by error code. Verified by `[OBSP]`, which sweeps the
serialized payload for ten identifier strings pushed through the real
entry point, and `[OBSL]`, which proves the schema refuses an unsafe
stack even if the sanitizer produced one. **The claim to cite is
"anonymous by construction, with a residual correlation risk at very
low traffic volumes"**, never an unqualified guarantee.

Rows and docs refreshed:
`context/subprocessor-posture-and-data-flow.md` § "Observability
backend" (retains the dated correction of record) and its § 3 data-flow
guarantee, `docs/pryv-primitives.md` (`observability-provider` entry),
`docs/implementer-faq.md` (Layer 3 block, the subprocessor-category
bullet and the integrations table), `gdpr.Art.28` Layer 3 detail and
its integrations table, plus vendor-naming in
`context/rate-limiting-and-dos-protection.md`, `iso-27001.A.8.16`,
`mdr` PMS and `hipaa-security.164.308(a)(1)(ii)(D)`.

**No tier shifts.** `gdpr.Art.28` stays `facilitated`: the posture is
strengthened, not newly covered. The prose passages that describe only
the subprocessor relationship and "default disabled"
(`hipaa-security.164.314(a)(2)(i)(B)`, then keyed `(a)(2)(ii)(B)`, the `gdpr.Art.28` DPO-visibility
note, `swiss-nlpd.Art.9`) remain accurate unchanged.

**Config keys**: `observability.otlp.endpoint` plus the PlatformDB rows
`otlp-endpoint` and `otlp-headers` (encrypted at rest). The agent-era
keys (`observability.newrelic.*`, `newrelic-license-key`,
`newrelic-high-security`, and the `NEW_RELIC_*` environment opt-ins)
are removed.

**Trigger pass outcome (2026-11-24, lost audit records)**: open-pryv.io
`12b43736` (2.0.0-rc.90) adds one metric name,
`audit.records.lost`, and two attribute keys with closed values,
`audit.record.kind` (3) and `audit.loss.reason` (4): at most twelve
series, no method, account or message. Proof: constants pinned
`[ALRS1]`, validation decisions for accepted and refused inputs
`[ALRS2]`, wire enumeration of the sent payload `[ALRS3]`. Refreshed:
`context/subprocessor-posture-and-data-flow.md`, `docs/pryv-primitives.md`
(`observability-provider`), `docs/implementer-faq.md` (Layer 3),
`gdpr.Art.28` Layer 3. The claim is unchanged. Also corrected: three of
them still named the core FQDN as instance identity (the machine hostname
since 2026-07-28).

**Running deployment enumerated (2026-11-26, 2.0.0-rc.90 code)**: a core
started with `bin/master.js` (two API workers, PostgreSQL audit storage)
exporting to an OTLP/HTTP receiver on 127.0.0.1 that kept every request it
got. Traffic: registration, sign-in, streams and events created and read,
access-info, a wrong token in the query string, an unknown event id shaped
like an attachment name, an unknown stream, then 8 audit writes refused by
a database trigger. Everything the receiver got, listed:
- requests: `POST /v1/metrics` only (no log records: no server fault);
- metric names: `api.method.calls`, `api.method.duration`,
  `api.method.errors`, `audit.records.lost`;
- resource keys: `service.name`, `service.version`, `service.instance.id`
  (the machine hostname), `service.worker`;
- data point keys: `method.id`, `status.class`, `error.code`,
  `audit.record.kind`, `audit.loss.reason`, every value from the closed
  lists (8 registered method ids, `2xx` / `4xx`, two error ids; kinds
  `valid` and `error`, reason `storage-write-failed`, 4 + 4 for the 8
  refused writes);
- none of the ten planted strings (username, token, password, email,
  insurance number, event content, stream ids, the attachment-shaped id,
  the forced error message, the core's address) in any payload.

Still owed by the operator: the same enumeration on the backend the
operated platform reports to, over the time since its rc.90 deploy.

**Superseded pass (2026-07-27), kept for the audit trail**: the shipped
New Relic adapter had been inert since observability first shipped, so
enabled deployments ran on vendor defaults (no attribute exclusion,
obfuscated rather than suppressed SQL, application log records
forwarded). Fixed in open-pryv.io `4fc63d87` with identifier exclusions,
whole-path URL obfuscation, log forwarding off and a working
`high_security` opt-in. That fix was deployed and wire-validated before
the rebuild replaced it.

### B.11 New security-relevant config keys, response headers, platform DB and backup behaviour

**When it fires**: an open-pryv.io release adds a config key that
changes a security property (transport, headers, integrity checks), or
changes how responses are served, how the platform DB (rqlite) stores
and recovers its data, or what `bin/backup.js` carries. Walk the
transport rows (`hipaa-security.164.312(e)(*)`, `iso-27001.A.8.20` /
`A.8.24`, `soc2.CC6.6` / `CC6.7`, the encryption-in-transit bullet of
`gdpr.Art.32`), the application-security rows (`iso-27001.A.8.26`,
`soc2.CC6.8`), the availability / integrity rows (`gdpr.Art.32` §1(b),
`iso-27001.A.8.14` / `A.8.22`, `soc2.A1.2`,
`hipaa-security.164.308(a)(7)(ii)(B)`), and the backup rows
(`hipaa-security.164.308(a)(7)(ii)(A)`, `iso-27001.A.8.13`,
`hds.Activity.5`, `soc2.PI1.5`, the `backup-restore` primitive,
`context/operator-backup-coverage.md`,
`context/encrypted-offhost-backups.md`). Add any new key to the rows'
`config_keys:` and its `[CODE]` tests to `tests:`.

**Walked 2026-10-03 for open-pryv.io 2.0.0-rc.34** (tag `2.0.0-rc.34`,
commit `9d0de352`). The rc.34 changes themselves shift no tier; ten
rows are re-tiered by the corrections listed after this list. No
`planned:` chips involved.
- **`hostedSites.<name>.hsts`** (`auto` | `always` | `never`; HSTS on
  hosted-site answers behind a TLS-terminating proxy; `[HSHT]`):
  `hipaa-security.164.312(e)(2)(ii)`, `iso-27001.A.8.20`, `soc2.CC6.7`,
  `gdpr.Art.32`. The core never adds HSTS to API answers on a separate
  API host.
- **Attachments with an active content type served in a sandbox**
  (`Content-Security-Policy: sandbox; default-src 'none'`; `[ACTY]`):
  `iso-27001.A.8.26`, `soc2.CC6.8`, `gdpr.Art.32`.
- **rqlite 10.5.1** (crash-safe, checksummed snapshot store; a node
  stops on a node-local SQLite error; one-way data directory upgrade;
  HTTP port 4001 unauthenticated, keep it closed): `gdpr.Art.32`,
  `iso-27001.A.8.14`, `iso-27001.A.8.22`, `soc2.A1.2`,
  `hipaa-security.164.308(a)(7)(ii)(B)`. The 2.0.0-rc.33 periodic
  platform DB integrity check (`storages.platform.integrityCheckIntervalMs`)
  is cited on `gdpr.Art.32` at the same time.
- **Backups carry high-frequency series data** (earlier backups held
  none; InfluxDB series now restore; manifest `coreVersion` real;
  `[BKSR]`, `[BKVR]`): `hipaa-security.164.308(a)(7)(ii)(A)` / `(B)`,
  `iso-27001.A.8.13`, `hds.Activity.5`, `soc2.A1.2`, `soc2.PI1.5`,
  `gdpr.Art.32`, the `backup-restore` primitive,
  `context/operator-backup-coverage.md`,
  `context/per-engine-isolation.md`, the implementer FAQ's engine-switch
  answer. The two backup rows that cited audit-API tests (`[AT04]`,
  `[AT05]`, `[AT06]`) as backup evidence now cite the backup tests.

**Corrections made in the same pass** (claims the code at 2.0.0-rc.34
did not support):
- **TLS was described as default-on TLS 1.3 with no plaintext path.**
  The core serves HTTPS only when `http.ssl.*` is configured
  (`letsEncrypt.*` keeps that certificate issued); otherwise it serves
  plain HTTP for a reverse proxy to front, and it sets no TLS version
  of its own (Node.js defaults). Re-tiered `implemented | high` to
  `configurable | medium` (multi-step setup, and behind a proxy Pryv
  carries none of the TLS): `hipaa-security.164.312(e)(1)`, `164.312(e)(2)(i)`,
  `164.312(e)(2)(ii)`, `iso-27001.A.8.20`, `soc2.CC6.6`, `soc2.CC6.7`,
  `diga.A1.2.1`, `hds.Activity.3.cryptography`. Wording only:
  `gdpr.Art.32`, `iso-27001.A.8.24` / `A.8.27`, `soc2.CC6.1`,
  `hds.Activity.3`, `hipaa-breach.164.400` / `164.402` / `164.402(2)`,
  `ccpa.1798.150`, the `letsEncrypt-integration` primitive,
  `context/privacy-by-design-and-default.md`.
- **Backups were described as unencrypted by design.** `bin/backup.js`
  has opt-in built-in encryption since 2.0.0-rc.5
  (`--recipient-pubkey` / `--encrypt-passphrase`):
  `hipaa-security.164.308(a)(7)(ii)(A)`, `iso-27001.A.8.13`, FAQ Q15
  and the places citing it.
- **Multi-core replication was described as protecting user data.**
  Only the platform DB is replicated; user data is core-affine:
  `hipaa-security.164.308(a)(7)(ii)(B)`, `iso-27001.A.8.13` / `A.8.14`,
  `soc2.CC7.5` / `A1.2`.
- **Operator backup integrity was attributed to `pg_dump` / SQLite WAL.**
  Corrected in `context/operator-backup-coverage.md`.
- **Malware rows re-tiered** `out-of-scope` to `facilitated | low |
  infrastructure` (attachment sandbox): `iso-27001.A.8.7`,
  `hipaa-security.164.308(a)(5)(ii)(B)`.

**Walked 2026-10-06 for open-pryv.io 2.0.0-rc.38**: no new config key,
response header, platform DB or backup behaviour. Its event-update integrity
fix (server-written fields survive a concurrent client update, merge
`461f3c4c`) is recorded with the CMC changes under B.8 (`gdpr.Art.32`,
`hipaa-security.164.312(c)(1)`, `soc2.PI1.3`).

**Walked 2026-10-13 for open-pryv.io 2.0.0-rc.46 to 2.0.0-rc.50** (the
security-review releases): rate and resource limits, logging, integrity,
response headers, backup and restore. Recorded with the rows and test codes
under `SECURITY-REVIEW-2026` in Section A, including two corrections
(password logins are throttled in-process since rc.47; recipient-key backup
encryption gives confidentiality, not authenticity). Releases 2.0.0-rc.40 to
2.0.0-rc.45 are not walked yet (see "Not yet walked" in that entry).

**Walked 2026-10-14 for open-pryv.io 2.0.0-rc.51**: incremental backup chain
(`incrementals/<runId>/`, `chain.json`, `--through-run`, `--allow-incomplete`,
`--inspect`, per-run envelope and decrypt script, erased accounts dropped on
restore) and `custom.systemStreams.other` refused at boot. Recorded with the
rows and test codes under `SECURITY-REVIEW-2026` in Section A ("Section B walk
for 2.0.0-rc.51").

**Walked 2026-10-15 for open-pryv.io 2.0.0-rc.53** (group accounts,
`GROUP-ACCOUNTS-CMC` in Section A). New keys `cmc.memberAccess.defaultTtl`,
`minTtl`, `maxTtl`, `ratePerMinute`, `maxInFlightPerMembership`,
`allowNameOnly`, `sweepIntervalMs`; `cmc.retryLoop.*` now declared in
`default-config.yml` with **`cmc.retryLoop.enabled` defaulting to `true`**
(behaviour change: the loop that re-sends revoke notices, retries member
sweeps and runs the periodic ledger pass runs on every core) and a new
`cmc.retryLoop.startScheduler`. Added to `config_keys:` where a row cites
the behaviour they govern: `hipaa-security.164.308(a)(3)(ii)(C)`,
`164.312(a)(1)`, `164.312(a)(2)(i)` (`allowNameOnly`), `iso-27001.A.5.15`,
`A.6.5`, `gdpr.Art.7` (`retryLoop.enabled`). Transport, header,
application-security, platform DB and backup rows: not affected (a core that
ran with the loop off retires its old retry records as `cmc-retry-stale`
instead of replaying them; an operational note, no row claim).

**Walked 2026-10-20 for open-pryv.io 2.0.0-rc.56** (tag `2.0.0-rc.56`, commit
`d8556b84`). Two new config keys; no new response header, platform DB or
backup behaviour. The access-control half of the release is under B.8 (same
date). No tier shift, no `planned:` chips involved.
- **`cmc.allowedPrivateHosts`** (default `[]`; merge `2975ead2`). Calls to a
  counterparty (consent deliveries, chat, revocations, scope updates, the
  capability read of an accept, delegation notices, OAuth revocation notices)
  are refused before any connection toward a loopback, private, link-local or
  otherwise reserved address (the webhook address rules, checked again at
  connect time), over `http:` unless `cluster.allowInsecurePeerUrl`, or with
  credentials in the URL; a redirect or an answer over 1 MiB is refused; the
  platform's own host names are always allowed (never an IP literal by that
  rule); the key lists private peers (host names, IPs, CIDR ranges, same
  grammar as `webhooks.allowedPrivateHosts`, checked at boot); a refused
  delivery is permanent and never queued. Tests: business `[PFR1]` to
  `[PFR11]`, cmc `[CO20]` to `[CO23]`, `[HC13]`, `[HR41]`, `[RQ33]` (and
  `[HA08b]`, `[HA08c]`, `[HMA16b]`, `[MR44b]`, cited in prose only: the
  matrix `tests:` field takes upper-case codes).
  - `iso-27001.A.8.26`: third example block (outbound calls); `config_keys`
    `cmc.allowedPrivateHosts`; tests `PFR1`, `PFR2`, `PFR4`, `PFR5`, `PFR6`,
    `PFR10`, `CO21`, `CO22`, `RQ33`.
  - `iso-27001.A.8.20`: outbound-side paragraph; `config_keys`
    `cmc.allowedPrivateHosts`, `cluster.allowInsecurePeerUrl`; tests `PFR1`,
    `PFR2`, `PFR3`, `PFR4`, `CO22`.
  - `soc2.CC6.6`: new detail (the boundary holds outbound); `config_keys`
    `cmc.allowedPrivateHosts`; tests `PFR1`, `PFR2`, `PFR3`, `PFR5`, `CO22`.
  - `soc2.CC6.7`: counterparty calls refuse `http:`; `config_keys`
    `cluster.allowInsecurePeerUrl`; test `PFR4`.
  - `hipaa-security.164.312(e)(1)`: "Calls to a counterparty" paragraph
    (deliveries carry a data grant's endpoint; earlier releases applied
    neither check); `config_keys` `cluster.allowInsecurePeerUrl`,
    `cmc.allowedPrivateHosts`; tests `PFR1`, `PFR4`, `CO22`.
  - `gdpr.Art.32`: new "Calls to a counterparty" bullet; `config_keys`
    `cmc.allowedPrivateHosts`, `cluster.allowInsecurePeerUrl`; tests `PFR1`,
    `PFR2`, `PFR4`, `PFR5`, `PFR6`, `CO22`.
  - `gdpr.Art.7`: a revoke notice to a refused destination is not re-sent
    (B.8 table); `config_keys` `cmc.allowedPrivateHosts`.
  - `context/cmc-consent-primitives.md`: new section "Calls to a
    counterparty: destination guard".
  - Walked without change: `soc2.CC6.8` (malicious-software prevention; the
    guard protects the network, not content), `iso-27001.A.8.24`,
    `hipaa-security.164.312(e)(2)(i)`, `164.312(e)(2)(ii)` (no change to the
    cryptography Pryv applies; the `http:` refusal is recorded on the
    transmission rows above), `context/subprocessor-posture-and-data-flow.md`
    (outbound calls go to the counterparties the implementer's users choose,
    no new subprocessor).
- **`accesses.deletionRecords.retentionDays`** (default 0 = kept until the
  account is deleted; merge `0886dab5`). Above 0 the master purges, once a
  day, the deletion records of accesses deleted more than that many days ago,
  with their version rows and access-index rows; past it an audit row or an
  event's author shows such an access by id only, and
  `/system/accesses/:accessId` no longer resolves it; a bad value stops the
  boot. Tests `[ADPG]` (`[ADP1]`, `[ADP2]`), `[ADRP]` (`[ADR1]` to `[ADR5]`).
  - `hipaa-security.164.312(b)`: deletion records resolve audit rows while
    kept; `config_keys`; tests `ADP1`, `ADR5`.
  - `hipaa-security.164.316(b)(2)(i)`: new "Access deletion records"
    paragraph (a retention below six years shortens attribution);
    `config_keys`; test `ADP1`.
  - `gdpr.Art.33`: the breach-scope lookup resolves revoked accesses unless
    purged; `config_keys`; test `ADP1`.
  - `gdpr.Art.25`: "Still in your hands" retention bullet; `config_keys`;
    tests `ADP1`, `ADR5`.
  - `gdpr.Art.15`: deleted accesses listed while their records are kept;
    `config_keys`.
  - `gdpr.Art.5` (§1(e)): "no TTL / auto-delete primitive" now reads "for
    account data", with the one narrow built-in purge named. `reviewed_at`
    left unchanged.
  - Context notes: `context/data-retention-operator-owned.md` (background
    loops list; it named two loops as the only ones, now lists the CMC retry
    loop too), `context/account-backup-coverage.md` (Art.15(1)(c) recipients
    of the past).
  - Walked without change: `iso-27001.A.8.15` (the audit rows themselves are
    kept, each with its access id), `iso-27001.A.5.18`, `soc2.CC7.2`,
    `soc2.P6.6`, the breach rows of `hipaa-breach`, `pipeda` and
    `swiss-nlpd`, `context/breach-notification-delivery-operator-owned.md`
    (they cite `bin/breach-scope.js` or the reverse index without claiming
    that revoked accesses resolve; `gdpr.Art.33` carries the caveat).

**Walked 2026-10-26 for open-pryv.io 2.0.0-rc.58** (external ids, full
surface under B.1 of the same date). No new config key or response header.
Platform DB and backup behaviour:
- **New platform DB rows** `ext-id-ns/<namespace>` and
  `ext-id/<nsToken>/<valueToken>` (value: a core id); new PlatformDB
  primitives `claimCoreRow` / `getCoreRow` / `deleteCoreRowIfValue` /
  `getAllCoreRows`; a home-core local table (PostgreSQL `external_ids`,
  SQLite `external-ids.db`).
- **Backups**: the namespace rows travel in the platform data stream with
  their salts (an older restore skips them); a restore keeps a live
  namespace whose salt differs and reports it
  (`extIdNamespaceSaltMismatch`) `[XIDB1]`. The `ext-id/` rows are not
  backed up; the per-user backup does not carry the account's links in
  this release.
- **New operator tool**: `bin/reconcile-user-cores.js --ext-ids
  [--old-pepper <BASE64>] [--dry-run]` (token refresh after a pepper
  rotation or a PII-mode switch, stale rows deleted, missing rows claimed
  again, ids of deleted accounts released, refusal with exit code 3 when
  the local table is empty and the index holds the core's ids);
  `bin/platform-pii-rotate.js` refreshes the core's ids itself.
Rows: `iso-27001.A.8.13` (new paragraph, `XIDB1`), the `backup-restore`
primitive, `context/operator-backup-coverage.md` (new symmetry row and gap
note). Walked without change: `hipaa-security.164.308(a)(7)(ii)(A)` / `(B)`,
`hds.Activity.5`, `soc2.PI1.5`, `soc2.A1.2` (they describe the per-user
backup and its encryption, which are unchanged; the missing per-user links
are recorded in the context note), the integrity rows (`gdpr.Art.32`
§1(b), `iso-27001.A.8.14` / `A.8.22`: no change to the platform DB
integrity check), the transport and application-security rows (no new
header or transport setting). Erasure (`gdpr.Art.17`, `ccpa.1798.105`)
recorded under B.1.

**Walked 2026-10-26 for open-pryv.io 2.0.0-rc.59 and the next release**
(external ids, second wave; full surface under B.1 of the same date).
- **2.0.0-rc.59**: no new config key, header, platform DB or backup
  behaviour. The forced-mode holder check is a core-to-core call that
  uses the admin key and refuses `http:` unless
  `cluster.allowInsecurePeerUrl`, and gives no admin key to a home core
  URL that is not a usable core URL `[XIDFC4]`; recorded on
  `gdpr.Art.32` (which already lists the key).
- **Next release, new config keys**:
  `services.email.enabled.externalIdReleased` and
  `services.email.externalIdReleasedTemplate` (the holder notice of the
  admin release); added to `gdpr.Art.12` `config_keys`.
- **Next release, backup**: the per-user backup of `bin/backup.js`
  carries each account's ids (`users/<userId>/external-ids.jsonl[.gz]`:
  namespace, blinded value, claim date), incremental chains included;
  the restore links them again after the platform rows; an id held
  meanwhile by another account or core stays with its holder (`lost`),
  an id of an absent namespace is `skipped`; a backup written earlier
  restores without ids; an account rolled back by `--verify-integrity`
  keeps its restored ids `[XIDB2]`..`[XIDB4]`, `[XIDBK1]`, `[XIDBK2]`,
  `[XIDS18]`. Sensitivity: a blinded value can claim its id, so the
  per-user backup must be protected like a claim credential. Rows:
  `iso-27001.A.8.13` (paragraph extended), `gdpr.Art.32` Restoration
  bullet, `gdpr.Art.17` (B.1), the `backup-restore` and
  `external-id-index` primitives, `context/operator-backup-coverage.md`
  (row and gap note).
- **Next release, platform DB**: a core rename moves the core's
  `ext-id/` rows (only those naming it) and reports the number
  (`externalIds`) `[ADRN2]`, `[XIDP7]`; `context/core-affinity-architecture.md`.
Walked without change: `hipaa-security.164.308(a)(7)(ii)(A)` / `(B)`,
`hds.Activity.5`, `soc2.PI1.5`, `soc2.A1.2` (they describe the per-user
backup and its encryption in general; the backup now holding more of the
account changes no claim, and the sensitivity note is on
`iso-27001.A.8.13`), the integrity, transport and application-security
rows (no change).

**Walked 2026-10-29 for 2.0.0-rc.66** (alias and
username-change hardening, open-pryv.io `4547b32a`).
- **New config keys**: `accesses.maxAliasesPerAccount` (default 1000,
  aliases one account may hold; past it `randomAlias` is refused
  `invalid-operation`, `[AL12]`): added to `gdpr.Art.32` `config_keys`
  (pseudonymisation bullet), the `randomAlias` primitive.
  `auth.usernameChangeLimit` (default 2, `0` disables; declared in
  `default-config.yml` for the first time, the behaviour is unchanged):
  the `randomAlias` primitive; no row cites username changes, none
  changed.
- **Config refusal**: custom account stream ids `username` /
  `usernameChangeCount` refused at boot (`[SDB3]`): `gdpr.Art.32`,
  the `randomAlias` primitive, the ALIASES proposal.
- **Backup**: the per-user manifest carries the account's aliases and
  the restore reserves them; series under former usernames exported and
  restored under the username (`[BKAL1]`, `[BKAL3]`). Rows:
  `iso-27001.A.8.13` (paragraph added), `gdpr.Art.32` pseudonymisation
  bullet, the `backup-restore` and `randomAlias` primitives,
  `context/operator-backup-coverage.md` (new row; the stale
  `pseudonymise` note corrected).
- **Platform DB**: name to core rows written for aliases and changed
  usernames on a single core too; `bin/reconcile-user-cores.js` now
  applies on a single core (one run after upgrading; refuses an empty
  users index, exit 3); the platform integrity check now reports user
  ids unknown to the users index (it could not before; blind on SQLite).
  `context/core-affinity-architecture.md` not changed (routing model
  unchanged). One-time repair `bin/gather-former-series.js` for series of
  accounts renamed earlier: no row change.
Walked without change: `hipaa-security.164.308(a)(7)(ii)(A)` / `(B)`,
`hds.Activity.5`, `soc2.PI1.5`, `soc2.A1.2` (per-user backup in general),
the integrity rows (`gdpr.Art.32` §1(b), `iso-27001.A.8.14` / `A.8.22`:
the users-index check now reports orphans, no claim relied on it), the
transport and application-security rows. Once 2.0.0-rc.66 was tagged
(2026-10-30), the codes cited in prose joined the rows' `tests:` arrays:
`gdpr.Art.32` (`ALRT1`, `BKAL1`, `AL12`, `SDB3`, `AL08`),
`hipaa-privacy.164.514(c)` (`BKAL1`, `ALRT1`), `iso-27001.A.8.13`
(`BKAL1`, `BKAL3`). The validator resolves them against an open-pryv.io
checkout holding 2.0.0-rc.66 or later.

**Pre-release walk 2026-10-29 for account auto-deletion (released in
open-pryv.io 2.0.0-rc.66, 2026-10-30; `ACCOUNT-AUTO-DELETION` in Section A)**. New per-core
block `account.autoDeletion.*` (`enabled`, `dryRun`, `inactivity.defaultDays`
/ `minDays` / `maxDays`, `userOverride`, `allowUserOptOut`,
`date.minLeadDays`, `reminders.leadDays` / `minNoticeDays`, `sweepIntervalMs`,
`maxDeletionsPerPass`, `transfer.claimWindowDays`,
`transfer.identitySecretsKey` (a YAML-only secret, unused until the transfer
ships)); boot check: an inactivity preset with `accessTracking.isActive: false`
refuses the boot, a preset without mail or `service.account` is a warning.
Mail switches `services.email.enabled.accountDeletionScheduled` /
`accountDeletionReminder` / `accountDeletionBlocked`. Closest precedent
`accesses.deletionRecords.retentionDays` (a built-in purge with an opt-in
period). Not security-transport keys: the rows they govern are the retention
and erasure rows chipped in Section A; their `config_keys:` were added at the
release (Section A table). No transport, header, platform DB or backup change.

**Walked 2026-11-09 for open-pryv.io 2.0.0-rc.64 to 2.0.0-rc.77** (OAuth2
arc, record under B.9). New security-relevant keys, each added to the
`config_keys:` of the rows that cite its behaviour: `oauth.stateKey`,
`sso.stateKey` (rc.69, required rc.70), `oauth.signingKeys`,
`oauth.idTokenTTL`, `oauth.refreshRetireGraceSeconds` (rc.69),
`customExtensions.oauthExtension`, `oauth.extensionOptions`,
`oauth.extensionHookTimeoutMs` (rc.68), `oauth.logoHosts` (rc.71),
`oauth.audienceBoundSessions`, `adapterRoutes` (rc.73),
`oauth.clientMetadataDocuments.*` (rc.74), `oauth.perUserIssuer` (rc.77);
removed `oauth.audAllowList` (rc.69) and `oauth.requireAppAccountMfa`
(rc.71, dropped from `hipaa-security.164.312(d)`). Response headers: the
OAuth-only CORS policy on `/oauth2/*` and `/.well-known/*` (rc.74,
`soc2.CC6.1`); `Vary: Host` / `X-Forwarded-Host` on discovery while
`oauth.perUserIssuer` is on. Outbound: key sets and metadata documents
through the counterparty guard (`iso-27001.A.8.26`, `soc2.CC6.6`,
`hipaa-security.164.312(e)(1)`, `gdpr.Art.32`). Platform DB: one session
index row per minted OAuth2 session (`oauth-at/<hash>`, user id, client and
core, no token, no username; rc.68) and metadata-document client rows
(rc.74); no row claims against their absence. Backup: address aliases are
carried like any alias (rc.76); no backup row changed.

**Walked 2026-11-12 for open-pryv.io 2.0.0-rc.79, CMC member-access
budgets** (tag `2.0.0-rc.79`, commit `61805f71`; released and deployed). No
Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. What shipped:
- **New keys** `cmc.memberAccess.mintBurst` (default 5000),
  `cmc.memberAccess.askRatePerMinute` (3000) and `cmc.memberAccess.askBurst`
  (10000); **`cmc.memberAccess.ratePerMinute`** goes from 30 to 1000 and now
  counts new member accesses only. Each membership has two token buckets,
  counted for the whole core (in the core-local `cluster_kv` shared by its
  workers, no longer per worker process): new member accesses (`mintBurst`,
  then `ratePerMinute`) and requests of any kind, re-asks included
  (`askBurst`, then `askRatePerMinute`; raised to the new-access budget, with
  a log line, when set lower). Asking again for a live access, or an ask
  that fails, gives its new-access token back `[GA16]`, `[GA17]`, `[MA20]`,
  `[MA22]`, `[MA25]`, `[MA42]`.
- **Response**: a spent budget answers `429 too-many-attempts` with
  `Retry-After` and `error.data.retryAfterSeconds` instead of `400`
  (`error.data.id` unchanged, `cmc-member-access-rate-limited`) `[GA16]`,
  `[MA40]`; `Access-Control-Expose-Headers` is `API-Version, Retry-After`.
- **Fixes**: a failed `events.create` after the gate releases the in-flight
  lock and the token `[GA1A]`; a re-ask after an expired, settled access
  deletes the expired access of that name and mints again `[GA1B]`; the
  member ledger is read whole (earlier releases read at most 100,000 records
  per group account, so the sweep could miss accesses beyond them, each
  bounded by its own expiry) `[MA32]`.
- One `info` log line (`cmc/memberMintBudget`) when a membership falls below
  half its new-access burst.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| hipaa-security | 164.312(a)(1) | member access bounds: the per-worker `ratePerMinute` ask limit replaced by the two core-wide budgets, `429` with `Retry-After`; budgets pace, expiry and revocation end the reach | `GA16`, `GA17`, `MA20`, `MA22` | `cmc.memberAccess.mintBurst`, `askRatePerMinute`, `askBurst` |
| hipaa-security | 164.308(a)(3)(ii)(C) | sweep reads the whole ledger since rc.79; the 100,000-record ceiling of earlier releases stated | `MA32` | |

Also updated: `context/rate-limiting-and-dos-protection.md` (new bullet,
per-membership budgets, among the in-code budgets);
`context/workforce-access-patterns.md` already described the budgets.
Walked without change:
- **Access control and least privilege, other rows**
  (`iso-27001.A.5.15`, `iso-27001.A.5.18`, `iso-27001.A.8.2`,
  `iso-27001.A.8.3`, `hipaa-security.164.308(a)(4)(ii)(B)` / `(C)`,
  `soc2.CC6.2`, `soc2.CC6.3`, `gdpr.Art.25`, `gdpr.Art.29`,
  `gdpr.Art.32`): those describing member accesses state what one may
  reach (membership, offer, grant, lifetime, revocation), never its rate,
  and A.8.2, A.8.3 and Art.25 do not describe them; the budgets pace a
  membership and narrow nothing it reaches. `iso-27001.A.5.15` keeps its
  lifetime keys only.
- **Termination and attribution, other rows** (`iso-27001.A.6.5`,
  `hipaa-security.164.312(a)(2)(i)`, `hipaa-security.164.312(b)`): A.6.5
  derives from `hipaa-security.164.308(a)(3)(ii)(C)`, which carries the
  ledger note, and its residual bound (the access's expiry) still holds;
  member stamp and mint records unchanged.
- **Network services** (`iso-27001.A.8.21`): it names examples of the
  in-code budgets and points to `context/rate-limiting-and-dos-protection.md`
  for the full list, which gains the bullet.
- **Monitoring** (`iso-27001.A.8.16`, `soc2.CC7.2`): one operational `info`
  log line; no row lists Pryv's log lines.
- **Response headers** (`soc2.CC6.1`, OAuth CORS policy): exposing
  `Retry-After` to cross-origin readers widens no access; the OAuth-only
  CORS policy is unchanged.
Transport, application-security, platform DB and backup rows: not affected
(the budget counters live in the core-local `cluster_kv`, not in the
platform DB; no backup content changes).

**Walked 2026-11-13 for open-pryv.io 2.0.0-rc.84** (full record under
B.1, same date). New key **`account.storageUsed.intervalHours`** (default
`24`, `0` turns the job off, a value that is not a number >= 0 stops the
boot): the core now computes `account.get` `storageUsed` itself, for its
own accounts, about 15 minutes after boot and then at that interval
(before, the figure stayed zero unless the operator scheduled
`bin/nightly`). Not a security property: no row cites `storageUsed`, so
no `config_keys:` added and no row changed. The access integrity
recompute is a one-time storage migration (PostgreSQL) or first-start
pass (SQLite), recorded on `hipaa-security.164.312(c)(2)` under B.1; no
response header, platform DB or backup change. Transport,
application-security, availability / integrity (`gdpr.Art.32` §1(b),
`iso-27001.A.8.14` / `A.8.22`, `soc2.A1.2`) and backup rows: walked
without change.

**Walked 2026-11-17 for open-pryv.io 2.0.0-rc.86, backup and envelope
integrity** (tag `2.0.0-rc.86`, commit `70e28786`; released and deployed
2026-11-17; `CHANGELOG-v2.md` `## 2.0.0-rc.86`, sections "Backup and
restore: authenticated files, signed runs", "Cluster and configuration" and
"Per-user storage: deleted accounts, closed handles, failed restores";
public report `SECURITY-AUDIT.md` revision 25, "Fixed in 2.0.0-rc.86"; operator
page `customer-resources/backup` on the developer site). No Section A slug
and no `planned:` chip covered this work (the remaining chips are audit
chaining, end-to-end encryption, MFA methods, config exposure and the account
transfer), so none discharged; no tier shift; `reviewed_at` left unchanged.
The release's other parts are walked elsewhere: `audit.getSummary` under B.1
(2026-11-13 entry, corrected to rc.86), the `custom.dataStores`
`override: true` fix under `BUILTIN-STORE-OVERRIDE` in Section A. No new
config key: the new options are `bin/backup.js` flags (`--signing-key`,
`--signing-key-passphrase` / `PRYV_BACKUP_SIGNING_KEY_PASSPHRASE`,
`--signing-pubkey`, `--inspect --verify-files`), not configuration.
What shipped:
- **Backup file table and run binding**: each run's manifest lists every
  file with its size and SHA-256 hash; a restore refuses a file added,
  removed, resized or changed, a `chain.json` entry that disagrees with the
  run's manifest, and a file the backup did not write (operating-system and
  storage-appliance litter ignored with a notice); an account's files are
  checked before anything of it is written; a backup refuses to start in a
  directory holding other files `[BKSM1]` to `[BKSM3]`, `[BKSM7]`,
  `[BKSM8]`, `[BKSM9]`, `[BKRS9]`.
- **Bound blocks**: encrypted files of the new format end with a marked
  final block, each block tied to its file, position and run (truncation at
  a block boundary, an emptied file, a file swapped between accounts are
  refused); first-format files still decrypt. `[BKAD1]` to `[BKAD6]`
  (`open-pryv.io/storages/test/`, outside the validator's test glob: cited
  in prose only).
- **Signed runs**: `--signing-key` (Ed25519, `manifest.sig`),
  `--signing-pubkey` at restore and `--inspect` makes every run's signature
  mandatory; an unsigned recipient-key backup warns `[BKSM4]`, `[BKSM5]`,
  `[BKIS1]`, `[BKIS2]` (`[BKDS1]` for the bundled script, prose only).
- **Verification without restoring**: `--inspect --verify-files` `[BKIS3]`;
  the bundled `decrypt-backup.mjs` applies the same checks
  (`--ignore-damaged`, `--signing-pubkey`; `[BKDS2]` for its plaintext
  mirror).
- **Compatibility**: earlier runs restore as "file list not verified"; an
  earlier release's run appended after a run of this release is refused; a
  backup written by this release restores with this release or later
  `[BKSM6]`. New passphrase backups: scrypt N = 2^17. `chain.json` lock
  `[BKLK1]` to `[BKLK3]`.
- **Per-user lifecycle**: an account erased during a full backup is left out
  of it `[BKDU1]`; a failed restore no longer leaves an account half-restored
  `[RSFC1]` to `[RSFC4]`.
- **Envelopes**: at-rest envelopes (TLS and ACME keys, authenticator
  secrets, observability credentials, transfer identities) READ in an
  authenticated version 2, still WRITTEN in version 1 (the write switch is a
  later release, which needs every core on rc.86 first) `[AREV1]` to
  `[AREV3]`; the bootstrap bundle is written authenticated (version, salt,
  nonce) and a joining core must run rc.86 or later `[BNEV1]`.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| hipaa-security | 164.308(a)(7)(ii)(A) | overview: three procedure points (format compatibility after a rollback, backup directory for the backup only, sign recipient-key runs); detail: authenticity bound now "unless signed", the "not signed" chain sentence limited to rc.85 and earlier, new paragraph "Authenticated files and signed runs"; technical: file-table code paths; `docs:` backup page | `BKSM1`..`BKSM8`, `BKLK1`, `BKLK2`, `BKIS1`..`BKIS3`, `BKDU1` |
| hipaa-security | 164.308(a)(7)(ii)(B) | detail: "What a restore checks before it writes" (refusals, `--verify-files`, failed-restore cleanup, authenticated bootstrap bundle and the joining-core version); `docs:` backup page | `BKSM2`, `BKSM4`, `BKIS3`, `RSFC1`..`RSFC3`, `BNEV1` |
| hipaa-security | 164.312(a)(2)(iv) | technical: module paths corrected (`.ts`, bootstrap path), envelope version 2 read, writes still version 1 | (prose only) |
| iso-27001 | A.8.13 | overview: three policy points; detail: authenticity sentence, rc.85 bound, new paragraph "Authenticated files and signed runs" (`--verify-files` as the "regularly tested" step); `docs:` backup page | `BKSM1`..`BKSM8`, `BKIS1`..`BKIS3`, `BKDU1`, `RSFC1`, `RSFC3` |
| iso-27001 | A.8.24 | overview: Ed25519 run signatures in the cryptography catalogue; new detail (backup format, scrypt N = 2^17, signing key pair in the key inventory, bundle and at-rest envelope versions) | `AREV1`, `AREV2`, `BNEV1`, `BKSM4` |
| hds | Activity.5 | detail: "Outsourced copies you can check" (file table, signing against a destination writer, `--verify-files` after each transfer, appliance litter, compatibility); `docs:` backup page | `BKSM1`, `BKSM2`, `BKSM4`, `BKSM5`, `BKSM7`, `BKIS3` |
| soc2 | A1.2 | detail: rc.86 change to plan for (rollback starts a new chain; file checks, signatures, failed-restore cleanup) | |
| soc2 | PI1.5 | overview: the recoverable copy is checked for completeness and accuracy before use | `BKSM1`, `BKSM2`, `BKIS3` |
| gdpr | Art.32 | Restoration bullet: file checks, optional run signatures, failed-restore cleanup | `BKSM2`, `BKSM4`, `RSFC1` |
| gdpr | Art.17 | backup paragraph: an account erased during a full backup is left out of the run (no empty directory and databases re-created) | `BKDU1` |

Also updated: `docs/pryv-primitives.md` (`backup-restore`: "Authenticated
runs" and "Accounts erased or failing"; `backup-payload-encryption`:
authenticity bound "unless signed", new "Bound blocks and signed runs";
`encryption-at-rest-secrets`: key sources stated precisely (the TLS and ACME
keys derive from `letsEncrypt.atRestKey`, not `auth.adminAccessKey`) and
"Envelope versions"; `multi-core-mTLS`: authenticated bundle),
`context/operator-backup-coverage.md` (header; "Integrity manifest" row
rewritten, asymmetry now "symmetric in kind"; concurrency bullet; integrity
bound limited to rc.85; new section "Authenticated files and signed runs";
intentional-asymmetry bullet), `docs/implementer-faq.md` Q15 (authenticity
paragraph; the signing key in key custody),
`context/code-security-review-2026.md` (the rc.51 backup finding's second
step shipped, report revision 25). **Correction** made in the same pass: the
`encryption-at-rest-secrets` primitive named `auth.adminAccessKey` as the
only key source.
Walked without change:
- **Backup and restore, other rows**: `soc2.A1.3` (recovery testing is the
  operator's drill; `iso-27001.A.8.13` carries `--verify-files`),
  `soc2.CC7.5`, `hipaa-security.164.310(d)(1)`, `iso-27001.A.7.10`
  (backup media are the operator's; the rows cite per-user backup files and
  their encryption, unchanged), `hipaa-security.164.312(c)(1)` /
  `164.312(c)(2)` (stored-data integrity of events and accesses, not of
  backup files).
- **At-rest and transport cryptography**: `soc2.CC6.1`,
  `hds.Activity.3.cryptography`, `diga.A1.2.1`, `hipaa-security.164.312(e)(*)`, `gdpr.Art.32` encryption
  bullet (they state AES-256-GCM at rest for operator secrets and encrypted
  bootstrap bundles, which still hold; no row claimed the envelope was bound
  to its row, and no row is written in version 2 yet; tracked in Section C).
- **Availability and integrity** (`gdpr.Art.32` §1(b), `iso-27001.A.8.14` /
  `A.8.22`): no change to the platform DB or its integrity check.
- **Not row-relevant**: the SQLite per-user handle fix (a call reaching a
  database the server was closing answered `500`; `[SQXC]`), the
  `--inspect` FAILED / UNKNOWN exit codes of pre-chain backups.

**Walked 2026-11-17 for two resource limits of open-pryv.io (unreleased at
the walk; released in 2.0.0-rc.87, tag `2.0.0-rc.87`, commit `cca7face`,
released and deployed 2026-11-18; rc.86 shipped without them)**:
password checks on master `a63574b8`; PostgreSQL time limits on master
`90ff4638`. The rows name open-pryv.io 2.0.0-rc.87 (updated 2026-11-18,
when the tag was cut). No Section A slug, no `planned:`
chip, no tier shift; `reviewed_at` left unchanged. What changed:
- **Password checks: a bounded number at a time per API worker.** New keys
  `auth.passwordCheckConcurrency` (default 2, `0` disables) and
  `auth.passwordCheckQueue` (default 50; at most 10 s of waiting); both
  integers >= 0 or the boot refuses the config, a concurrency not below the
  thread pool size warns (boot and `bin/check-config.js`). Password hashing
  and verification and OAuth client-secret verification take a slot; past
  slots and queue the call is refused before anything is checked. **New
  error answers on existing methods**: `auth.login`,
  `account.changePassword`, the password reset, `mfa.recover`, the MFA
  step-up by password and `auth.register` answer `429 too-many-requests`
  with `Retry-After: 5`; the OAuth token endpoint (client secret),
  introspection and revocation answer `503 temporarily_unavailable` with
  `Retry-After: 5`. A refusal is never a failed attempt (no tally, no delay,
  never `invalid-credentials` or `invalid_client`); a refused code exchange
  spends the single-use code and revokes its access; a refused registration
  leaves name and email free. API workers of the clustered server only;
  command-line tools never limited. Tests: utils `[CLIM1]`..`[CLIM5]`,
  `[CLIB1]`, `[CLIB2]`; oauth2 `[OPCL1]`..`[OPCL4]`; api-server
  `[PCLM1]`..`[PCLM3]`, `[PCLC1]`, `[PCLC2]`, `[PCLH1]`, `[PCLH2]`,
  `[CKPC1]`, `[CKPC2]`.
- **PostgreSQL: time limits on the database work of API requests** (on by
  default). New keys `storages.engines.postgresql.statementTimeoutMs`
  (default 30000) and `storages.engines.postgresql.idleInTransactionTimeoutMs`
  (default 60000), `0` switches either off, integers >= 0 or the boot refuses
  the config, a non-zero value below 1000 warns. They apply to the pools of
  the request-serving workers (API, HFS, previews) of `bin/master.js`;
  streamed reads are limited per batch; erasure (self-service, admin,
  auto-deletion), background jobs, boot DDL, the command-line tools and
  `system.checkPlatformIntegrity` run unlimited on a separate pool of up to 2
  connections per pool. **New error answer**: a stopped statement answers
  `503 api-unavailable` (no `Retry-After`) and logs one warning line with
  the statement text, never its parameters. Tests: storage engine
  `[PGLM1]`..`[PGLM5]`, `[PGSS1]`..`[PGSS4]`, `[PGSI1]`..`[PGSI4]`,
  `[PGSX1]`, `[PGSX2]`, `[PGSB3]`; errors `[UNXS1]`..`[UNXS4]`; utils
  `[PROL1]`, `[PROL2]`; api-server `[MNSC1]`..`[MNSC3]`, `[STMC1]`,
  `[STMC2]`, `[CKPT1]`..`[CKPT3]`. Merged to open-pryv.io master `90ff4638`
  on the day of the walk: `STMC1`, `MNSC1` and `UNXS1` are in the `tests:` of
  `iso-27001.A.8.6`; the storage-engine codes live in
  `open-pryv.io/storages/`, outside the validator's test glob, and stay in
  prose.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.6 | new detail paragraph: password checks per worker, PostgreSQL statement and idle-transaction limits, the unlimited maintenance work and its connection headroom, `503 api-unavailable` | `CLIM1`, `CLIM2`, `CLIM3`, `CLIB2`, `PCLM1`, `PCLM2`, `STMC1`, `MNSC1`, `UNXS1` (storage-engine codes in prose) | `auth.passwordCheckConcurrency`, `auth.passwordCheckQueue`, `storages.engines.postgresql.statementTimeoutMs`, `storages.engines.postgresql.idleInTransactionTimeoutMs` |
| iso-27001 | A.8.21 | in-code budgets list: password checks per worker (429 / 503, never a failed attempt), database time pointer to A.8.6 | `CLIM2`, `PCLM1`, `PCLM2` | `auth.passwordCheckConcurrency`, `auth.passwordCheckQueue` |
| iso-27001 | A.8.5 | new paragraph "Password checks under load": the methods that answer 429, not a failed attempt, registration retry, OAuth 503 | `PCLM1`, `PCLM2`, `PCLM3`, `OPCL2` | `auth.passwordCheckConcurrency`, `auth.passwordCheckQueue` |
| hipaa-security | 164.312(d) | new paragraph: busy refusal instead of a check; OAuth token, introspection and revocation 503, `invalid_client` kept for failed client authentication; retry semantics per grant, code spent | `CLIB2`, `PCLM1`, `PCLM2`, `OPCL2`, `OPCL3`, `OPCL4` | `auth.passwordCheckConcurrency`, `auth.passwordCheckQueue` |
| hipaa-security | 164.308(a)(5)(ii)(C) | new paragraph: a busy refusal is not a failed attempt, `too-many-requests` distinct from `too-many-attempts`, monitoring rules key on the failure ids | `PCLM1`, `PCLM2` | `auth.passwordCheckConcurrency`, `auth.passwordCheckQueue` |
| diga | A1.4.3 | detail: password checks no longer stall other requests, runaway statements stopped | (none) | (row has none) |

Also updated: `context/rate-limiting-and-dos-protection.md` (intro; two new
bullets among the in-code budgets, with the keys, answers and test codes).
Walked without change:
- **Capacity, derived rows** (`soc2.A1.1`): derives from `iso-27001.A.8.6`
  and carries no detail of its own.
- **Availability / integrity** (`gdpr.Art.32` §1(b), `iso-27001.A.8.14` /
  `A.8.22`, `soc2.A1.2`): they describe cluster topology, platform DB
  integrity and backups; none claims anything about request time or
  password-check load.
- **Monitoring** (`iso-27001.A.8.16`, `soc2.CC7.2`): one warning line per
  stopped statement; no row lists Pryv's log lines.
- **Erasure** (`gdpr.Art.17` and the B.1 family): account deletion is
  exempt from the limit, so no erasure claim changes.
Transport, response-header (no new header: `Retry-After` is already sent
by the earlier budgets), platform DB and backup rows: not affected
(backup and restore are command-line tools, never limited). B.1 (no new
method; new error answers recorded here), B.2 to B.10: none.

**Walked 2026-11-18 for unfinished registrations (unreleased at the walk;
open-pryv.io 2.0.0-rc.90, which shipped without them)**:
operator pass on master `9024b4c6`; registration without a PostgreSQL
transaction and the compensation fix on master `4ac4f637`, both merged
2026-11-18. The rows say "open-pryv.io 2.0.0-rc.90":
name the tag once it is cut. No Section A slug, no `planned:` chip, no
tier shift; `reviewed_at` left unchanged. No new config key, response
header or API method. What changed:
- **Registration compensation** (`4ac4f637`): registration and account
  update open no database transaction (on PostgreSQL it covered none of
  their writes while its client sat idle, so as many registrations in
  flight as pool connections stalled the pool), and a failed
  registration's compensation now removes its account-store rows on
  PostgreSQL (a failed first registration in a freshly started worker
  kept its account fields, email included, with no owner) `[URB2]`,
  `[URT1]`.
- **New operator pass** `bin/reconcile-user-cores.js --registrations`
  (`usersRepository.reconcileUnfinishedRegistrations`): reports by
  default, deletes only with `--apply`. Account-store rows
  (`account_fields`, `passwords`, `store_key_values`, PostgreSQL) under
  an id the users index lacks are cleared only when they hold account
  fields alone, no erasure record, older than `--grace` (default 24
  hours), read again before the delete `[RCRG1]`, `[RCRG2]`. Indexed
  accounts with no password (both engines) are erased with the account
  deletion's erasure (trigger `unfinished-registration`, resumable
  through the record of the erasure in progress; the core's
  auto-deletion sweep completes a
  stopped one) only when named with `--user-id` and passing every check
  (no data beyond fields and one access, no erasure record, grace,
  settle, index re-read) `[RCRG3]`..`[RCRG5]`, `[RCRG10]`, `[MCUR2]`;
  a login on such an account answers invalid credentials `[RCRG8]`. An
  empty users index facing account rows is refused (exit 3) `[RCRG7]`;
  the bin's flag rules `[RCRG9]`. Log lines carry ids and counts, never
  a username, email or value (the operator's report names indexed
  accounts by username).
- **Platform DB**: the default username pass (`reconcileUserCoreMap`)
  now deletes the unique and indexed rows (a reserved email) a stale
  self-routed name owns before its routing row
  (`Platform.deleteUserRowsByPreHashedUsername`, also called by
  `deleteUser`), counted in `platformRowsReleased`, dry run included
  `[RCRG6]`, `[MCUR1]`. A name routed to the core whose account is
  missing for another reason loses its reserved email too: the dry run
  comes first.
- Docs: open-pryv.io `INSTALL.md` "Unfinished registrations";
  `CHANGELOG-v2-back.md` `## Unreleased`.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| gdpr | Art.5 | §1(e) storage limitation: new paragraph "Leftovers of unfinished registrations" (compensation fix, the pass and its safeguards, the username pass releasing the email, dry run first, log lines) | `URB2`, `RCRG1`, `RCRG2`, `RCRG3`, `RCRG5`, `RCRG6`, `RCRG7`, `MCUR1`, `MCUR2` |
| gdpr | Art.17 | detail: data of a failed registration may sit under no account, out of reach of `system.users.delete`; the pass answers such an erasure request, pointer to Art.5 §1(e) | `RCRG1`, `RCRG3` |
| iso-27001 | A.8.10 | detail: new paragraph "Unfinished registrations", pointer to gdpr.Art.5 §1(e) | `URB2`, `RCRG1`, `RCRG3`, `RCRG6` |

Walked without change:
- **Erasure, derived and sibling rows** (`ccpa.1798.105`,
  `iso-27701.A.7.4.5`, `pipeda.Principle.4.5`, `swiss-nlpd.Art.6`,
  `soc2.P4.3`, `soc2.C1.2`, `hipaa-security.164.310(d)(1)`): they
  describe the erasure of an account a subject or the operator addresses,
  and retention policy; none claims anything about failed registrations,
  and the erasure the pass uses is the account deletion's, unchanged.
  The `account-auto-deletion` primitive already states that an
  interrupted erasure completes later; `context/data-retention-operator-owned.md`
  lists background loops, and the pass is an operator-run tool, not one.
- **Integrity** (`gdpr.Art.32` §1(b), `iso-27001.A.8.14` / `A.8.22`): the
  platform DB integrity check is unchanged; releasing a stale name's
  unique rows is cleanup, not a check.
- **Capacity** (`iso-27001.A.8.6`, `soc2.A1.1`): the idle registration
  transaction is gone, so registrations no longer hold a second pool
  connection; no row claimed registration throughput, and A.8.6's
  PostgreSQL time limits are unchanged. `iso-27001.A.8.5` `[PCLM3]`
  (a refused registration leaves name and email free) still holds.
- **Backup** (`iso-27001.A.8.13`, `hipaa-security.164.308(a)(7)(ii)(A)` /
  `(B)`): no backup content change. A restore in flight looks like an
  account with no password until it writes the password; it holds streams
  or events, which the pass's checks refuse.
- **Monitoring** (`iso-27001.A.8.16`, `soc2.CC7.2`): no row lists Pryv's
  log lines.
B.1 (no new method), B.2 to B.10: none.

**Walked 2026-11-19 for the at-rest envelope write switch (unreleased at
the walk; open-pryv.io 2.0.0-rc.90, which shipped
without it)**: merged on master `e74e7721` 2026-11-19. The rows say "the
release open-pryv.io 2.0.0-rc.90": name the tag once it is cut,
then move the Section C clause on envelope versions to Discharged. No
Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. No new config key, response header or API method (the
`envelopeVersion` option of the certificate renewer is code, not
configuration). What changed:
- **Writes switched**: keys stored encrypted at rest (TLS and ACME
  account keys, authenticator secrets, observability credentials,
  transfer identities) are written in envelope version 2, bound to the row
  that holds it, tag pinned; version 1 stays readable, and is written only
  on explicit request `[AREV1]` to `[AREV3]`. Rows already stored are
  rewritten when written again (the ACME account key once, at its next
  check).
- **Upgrade contract**: every core of a platform must run 2.0.0-rc.86 or
  later before the release is deployed on any of them; going back to
  2.0.0-rc.86 or rc.87 stays possible, going back to an earlier release
  is not without restoring the rows (`CHANGELOG-v2.md` `## Unreleased`).
- **Restore under another user id**: the account-transfer identity, bound
  to its account in version 2, is re-bound to the new id `[RSER16]`
  (the account transfer is itself unreleased).

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| hipaa-security | 164.312(a)(2)(iv) | technical: at-rest rows written in version 2 from the release after rc.89 (rc.86 to rc.89 still write version 1) | `AREV3` |
| iso-27001 | A.8.24 | detail: same, with the upgrade contract | `AREV3` |

Also updated: `docs/pryv-primitives.md` (`encryption-at-rest-secrets`,
"Envelope versions": the write switch, the rollback bound, the restore
re-bind).
Released 2026-11-26 in 2.0.0-rc.90 (tag `44a849db`): the two rows and the
primitive state the written behaviour under that release's name, and the
Section C clause on envelope versions is discharged.
Walked without change:
- **At-rest and transport cryptography** (`soc2.CC6.1`,
  `hds.Activity.3.cryptography`, `diga.A1.2.1`,
  `hipaa-security.164.312(e)(*)`, `gdpr.Art.32` encryption bullet): they
  state AES-256-GCM at rest for operator secrets, which still holds; none
  named the envelope version.
- **Backup** (`iso-27001.A.8.13`, `hipaa-security.164.308(a)(7)(ii)(A)` /
  `(B)`): the backup format is unchanged; the re-bind applies only to a
  restore with `remapUserId`.
- **Not row-relevant**: the test harness's integrity check now runs once
  per test file and at the end of the run (no product change).
B.1 (no new method), B.2 to B.10: none.

**Walked 2026-11-19 for per-account, per-access and per-connection limits
(unreleased at the walk; open-pryv.io 2.0.0-rc.90)**:
open-pryv.io feature commit `e433ed3a`, merged to master `a29dbc93`
(2026-11-19). The rows say "the
release open-pryv.io 2.0.0-rc.90": name the tag once it is cut. The
validator passes against master `a29dbc93`. No Section A slug, no `planned:` chip, no tier
shift; `reviewed_at` left unchanged. No new API method or response header
(`Retry-After` is already sent by earlier budgets). Each ceiling is on by
default, applies per API worker (socket.io: per server process), and `0`
turns it off. What changed:
- **Calls in progress per account and per access**: new keys
  `limits.requests.maxInflightPerUser` (default 64) and
  `limits.requests.maxInflightPerAccess` (default 32). Authenticated HTTP,
  batch (counted once, inner calls not again) and socket.io calls running
  at once; past either, **new error answer on every authenticated method**:
  `429 too-many-requests` with `Retry-After: 1`, without running. Calls
  without an access (`auth.login`, password reset) are not counted; a
  streamed read counts until sent (released after 10 minutes if never
  read, with a warning). Tests `[APLM3]`..`[APLM5]`, `[APLM7]`..`[APLM9]`.
- **Shape of call parameters**: new keys `limits.json.maxDepth` (default
  64; the parameters object is level 1) and `limits.json.maxObjectKeys`
  (default 10000); past either, `400 invalid-parameters-format` before the
  method runs (deeply nested content used to reach recursive code and
  could fail with an unexpected error). Tests `[APLM1]`, `[APLM2]`,
  `[APLM6]`.
- **socket.io ceilings**: new keys `socketIO.maxConnectionsPerAccess`
  (default 20) and `socketIO.maxConnectionsPerUser` (default 100), refused
  at the handshake (`connect_error` with `data.id: 'too-many-requests'`)
  `[SIOL1]`..`[SIOL4]`; `socketIO.maxInflightCallsPerConnection` (default
  16), a call past it answered `too-many-requests` without running
  `[SIOL5]`; `socketIO.maxScopesPerConnection` (default 100), a
  `subscribe` past it refused with `invalid-operation`, all or nothing
  (a scope prepared before a failing one is no longer kept), a scope key
  over 256 characters refused with `invalid-parameters-format` `[SIOL6]`,
  `[SIOL7]`. Access changes re-check an account's open connections at most
  once per second (a burst costs one more pass at the end of that second)
  `[SIOL8]`.
- **socket.io per-call context (fix)**: calls running at once on one
  connection shared one context and could swap their method id, so the
  audit row and the access usage count of one call could name the other
  call's method; each call now has its own context `[SKMC]`.
- Not row-relevant: the test runner stops when a component's tests are
  killed or its starter is gone; the nginx sample asks operators to keep
  nginx patched (a core serving TLS itself runs no nginx).

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.6 | new detail paragraph: calls in progress per account and per access, parameter shape, socket.io connections, calls and scopes per connection, coalesced revalidation; concurrency, not request rates | `APLM1`, `APLM2`, `APLM3`, `APLM5`, `APLM9`, `SIOL1`, `SIOL3`, `SIOL5`, `SIOL6`, `SIOL8` | the eight keys above |
| iso-27001 | A.8.21 | in-code budgets list: the new ceilings, pointer to A.8.6, "concurrent work, not request rates" | `APLM1`, `APLM3`, `APLM9`, `SIOL1`, `SIOL3`, `SIOL5` | the eight keys above |
| iso-27001 | A.8.15 | detail: socket.io calls running at once audited under their own method (before: method id could be swapped) | `SKMC` | (none) |
| hipaa-security | 164.312(b) | new paragraph: the socket.io per-call context fix, audit row and usage count | `SKMC` | (none) |
| diga | A1.4.3 | detail: bounded calls and connections per account, access and connection, oversized parameters refused | (none) | (row has none) |

Also updated: `context/rate-limiting-and-dos-protection.md` (intro; three
new bullets among the in-code budgets, with keys, defaults, answers and
test codes); Section A `RATE-LIMITING-RECIPES` (trigger noted for the
developer-site page).
Walked without change:
- **Capacity, derived rows** (`soc2.A1.1`): derives from `iso-27001.A.8.6`
  and carries no detail of its own.
- **Log-in monitoring** (`hipaa-security.164.308(a)(5)(ii)(C)`,
  `hipaa-security.164.312(d)`, `iso-27001.A.8.5`): calls without an access
  (sign-in, password reset) are not counted, so no password or attempt
  claim changes; the new `429 too-many-requests` is the same id as the
  password-check refusal, distinct from `too-many-attempts`.
- **Availability / integrity** (`gdpr.Art.32` §1(b), `iso-27001.A.8.14` /
  `A.8.22`, `soc2.A1.2`): topology, platform DB integrity and backups;
  none claims anything about per-account concurrency.
- **Audit, other rows** (`gdpr.Art.5` §2, `soc2.CC7.2`, `iso-27001.A.8.16`):
  they state that every call is audited, which held for the row's
  existence; the method-id swap is recorded on `hipaa-security.164.312(b)`
  and `iso-27001.A.8.15`, which carry the per-call detail.
- **Revocation reaching socket.io** (`soc2.CC6.3` client revocation,
  `context/webhooks-signal-only.md`): open connections are still dropped
  on revocation; within a burst of access changes the re-check may come
  up to one second later, and no row states a sub-second bound.
Transport, platform DB and backup rows: not affected. B.1 (no new method;
new error answers recorded here), B.2 to B.10: none.

**Walked 2026-11-20 for stream tree, stalled readers and mail budgets
(unreleased at the walk; open-pryv.io 2.0.0-rc.90)**:
open-pryv.io feature commit `c60bbce9`, review fixes `270425ed` and
the audit-read wait `348c9292`, merged to master `348c9292`
(2026-11-20). Same release as the walk of 2026-11-19 above: the rows
say "open-pryv.io 2.0.0-rc.90" or "same release";
name the tag once it is cut. The validator passes against `348c9292`. No Section A slug, no `planned:`
chip, no tier shift; `reviewed_at` left unchanged. No new API method or
response header. Each cap is on by default and `0` turns it off; a cap
refuses the write or call that would pass it, what an account already
holds stays readable. What changed:
- **Stream tree**: new keys `limits.streams.maxDepth` (default 32, a
  root stream is level 1; on creation and on a move, the moved subtree
  counts) and `limits.streams.maxPerAccount` (default 10000 in the
  account's own store, trashed ones and built-in account streams
  included, other data stores not counted). Past either,
  `streams.create` / `streams.update`, and `accesses.create` /
  `accesses.update` creating a stream from a permission's
  `defaultName`, answer `400 invalid-operation` naming the limit (a
  chain a few hundred levels deep used to fail stream creation with an
  unexpected error). Soft limits: creates running at once can pass a
  cap by a few streams. Tests `[STLM1]`..`[STLM3]`, `[STLM5]`,
  `[STLM6]`.
- **Stream ids per event**: new key `limits.events.maxStreamIds`
  (default 100 distinct, duplicates count once); past it
  `events.create` / `events.update` answer `400
  invalid-parameters-format` `[STLM4]`.
- **Idle connections**: new key `http.responseIdleTimeoutMs` (default
  120000); an HTTP connection with no traffic either way for that long
  is closed, so a client that stopped reading no longer holds its
  database cursor and call slots. The timer runs on traffic: a call
  silent server-side for longer is cut too (keep the value above the
  slowest call and above the worker ingress's 60 s upstream timer).
  socket.io websockets are not affected `[RIDL1]`, `[RIDL2]`.
- **Streamed audit reads per access**: new keys
  `limits.audit.maxConcurrentReadsPerAccess` (default 1 per worker)
  and `limits.audit.maxReadWaitMs` (default 30000; `0` refuses at
  once). A streamed read of `:_audit:` streams past the cap waits for a
  slot, served oldest first, so parallel reads from one client run one
  after the other and all succeed `[RIDL4]`, `[RIDL5]`; only a read
  that gets no slot within the wait answers `429 too-many-requests`
  `[RIDL3]`. This wait settles the concern raised during the walk that
  the reference account app, which reads the audit log for several
  Activity cards at once with one token, would get 429 on all but one
  read: those reads now queue and succeed (`[RIDL4]` covers that
  pattern).
- **Mail a caller can trigger**: new keys
  `account.emailVerification.registrationCodesPerIpPerHour` (default
  10; past it `429 too-many-attempts`, `data.reason: 'ip-limit'`)
  `[MLBG1]`; `account.emailVerification.addressesPerAccountPerDay`
  (default 10 distinct addresses; past it an added address gets no mail
  and `emails.resend` answers `429 too-many-attempts`, `data.reason:
  'account-address-limit'`) `[MLBG2]`; `services.email.maxPerHour`
  (default 500 per core and per hour, counted apart for registration
  mails, codes and welcome, and account mails, verification and
  password reset; past it that class is refused for the rest of the
  hour, `429 too-many-requests` where the request waits for the mail,
  the welcome mail skipped, one warning per worker) `[MLBG3]`..`[MLBG5]`.
  Notices the platform sends on its own (deletion, MFA, transfer) are
  not counted.
- Not row-relevant: the welcome-mail system test runs with the breaker
  off (test-only); a metered send whose delivery or callback throws is
  logged and its callback called once, never an unhandled rejection
  `[MLBG5]`.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.6 | new detail paragraph: stream tree depth and count, stream ids per event, idle connections, one streamed audit read per access, hourly mail breaker per class | `STLM1`, `STLM2`, `STLM3`, `STLM4`, `STLM6`, `RIDL1`, `RIDL3`, `RIDL4`, `RIDL5`, `MLBG3` | `limits.streams.maxDepth`, `limits.streams.maxPerAccount`, `limits.events.maxStreamIds`, `http.responseIdleTimeoutMs`, `limits.audit.maxConcurrentReadsPerAccess`, `limits.audit.maxReadWaitMs`, `services.email.maxPerHour` |
| iso-27001 | A.8.21 | in-code budgets list: idle connection timeout, registration codes per client address, verification mails per account, mail breaker per core | `RIDL1`, `MLBG1`, `MLBG2`, `MLBG3` | `http.responseIdleTimeoutMs`, `account.emailVerification.registrationCodesPerIpPerHour`, `account.emailVerification.addressesPerAccountPerDay`, `services.email.maxPerHour` |
| hipaa-security | 164.312(b) | new paragraph: one streamed audit read at a time per access, further reads wait for a slot (oldest first) and succeed, 429 only past the wait | `RIDL3`, `RIDL4`, `RIDL5` | `limits.audit.maxConcurrentReadsPerAccess`, `limits.audit.maxReadWaitMs` |
| diga | A1.4.3 | detail: stream tree and stream ids bounded, idle connections closed, caller-triggered mail capped | (none) | (row has none) |

Also updated: `context/rate-limiting-and-dos-protection.md` (intro; the
Node.js timeouts line now names the idle timeout; three new bullets
among the in-code budgets: stream tree and stream ids per event,
stalled readers, mail a caller can trigger, with keys, defaults,
answers and test codes); Section A `RATE-LIMITING-RECIPES` (trigger
noted for the developer-site page).
Walked without change:
- **Capacity, derived rows** (`soc2.A1.1`): derives from `iso-27001.A.8.6`
  and carries no detail of its own.
- **Authentication and MFA** (`iso-27001.A.8.5`,
  `hipaa-security.164.308(a)(5)(ii)(C)`, `hipaa-security.164.312(d)`):
  no password, attempt or second-factor budget changes; the mail breaker
  is the e-mail counterpart of the per-core SMS cost cap those rows cite,
  but it gates no sign-in. A password reset refused by the breaker
  answers `429 too-many-requests`, distinct from `too-many-attempts`.
- **Availability / integrity** (`gdpr.Art.32` §1(b), `iso-27001.A.8.14` /
  `A.8.22`, `soc2.A1.2`): topology, platform DB integrity and backups;
  none claims anything about stream tree size or idle connections.
- **Application security** (`iso-27001.A.8.26`, `soc2.CC6.8`): they cite
  examples of requirements Pryv implements (attachment sandboxing among
  them); none states a stream tree or stream id bound,
  and the new `400` answers are recorded on A.8.6.
- **Audit, other rows** (`iso-27001.A.8.15`, `gdpr.Art.15` audit access,
  `soc2.CC7.2`): every call is still audited and nothing is dropped from
  the log; the read cap is recorded on `hipaa-security.164.312(b)`,
  which carries the per-call detail (`iso-27001.A.8.15` points there).
- **Mail sub-processor rows** (`gdpr` SMTP relay table,
  `context/subprocessor-posture-and-data-flow.md`): what a mail carries
  and where it goes are unchanged; only how many a caller can trigger.
Transport, platform DB and backup rows: not affected. B.1 (no new method;
new error answers recorded here), B.2 to B.10: none.

**Walked 2026-11-20 (routing lookups) (unreleased at the walk; the
release open-pryv.io 2.0.0-rc.90)**: open-pryv.io feature commits
`c7bdd4c6` and `0b77aa01` (review fixes), merged to master as
`6152036a` (2026-11-20). Same release as the two walks above: the rows say "the
release open-pryv.io 2.0.0-rc.90" or "same release"; name the tag
once it is cut. The validator passes against `6152036a`. No Section A
slug, no `planned:` chip, no tier shift; `reviewed_at` left unchanged. No
new API method, error answer or response header. It answers the audit
finding that every unauthenticated multi-core request and every
embedded-DNS query cost an uncached strong rqlite read, with no DNS
response rate limit. What changed:
- **Routing cache**: new keys `cluster.userCoreCache.positiveTtlMs`
  (default 30000) and `cluster.userCoreCache.negativeTtlMs` (default
  5000), per process, `0` turns either off. The wrong-core check (`421
  wrong-core`) and the embedded DNS answer for `<username>.<domain>` keep
  a found mapping 30 s and an unknown name 5 s; concurrent misses share
  one read, a failed read or one that overlapped this process's own
  user-core write is not cached, a name over 100 characters is never
  cached `[PUCC1]`..`[PUCC7]`. Uniqueness checks (registration, renames)
  never use the cache. Accepted staleness: an account moved to another
  core can be routed to its former core for up to 30 s, a name just
  registered can be unknown for up to 5 s, on another core and on another
  process of the same core (the embedded DNS runs in the master process,
  registrations in the API workers).
- **Read level**: the cached routing read is rqlite `linearizable`
  instead of `strong` (same freshness, no Raft log entry per read); the
  other reads of the mapping stay `strong` `[RQRC1]`, `[RQRC5]`. It fails
  while the cluster has no leader, as before. An external rqlited
  (`storages.engines.rqlite.external`) must support `linearizable`; the
  bundled rqlite is 10.6.0.
- **Empty rqlite result**: a `strong` or `linearizable` read that rqlite
  answers with no result (no leader yet) is now an error instead of "no
  such row", so a taken name no longer reads as free during an election
  `[RQRC6]`.
- **DNS response rate limit**: new keys `dns.responseRateLimit.perSecond`
  (default 20) and `dns.responseRateLimit.slip` (default 2). UDP answers
  that need a platform lookup (`<core>.<domain>`, `<username>.<domain>`,
  found or not) per client network (/24 IPv4, /56 IPv6), all names
  counted together; past it dropped except every `slip`-th, sent
  truncated (TC=1); a refused query costs no lookup and is logged
  `[DRRL1]`..`[DRRL5]`. Apex, static, service and hosted-site names and
  TCP are not limited by it `[DRRL6]`.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.6 | new detail paragraph: routing lookups cached per process, accepted staleness, uniqueness checks uncached, pointer to the DNS limit (A.8.21) and the read level (A.8.14) | `PUCC1`, `PUCC2`, `PUCC4`, `PUCC6`, `PUCC7`, `DRRL5` | `cluster.userCoreCache.positiveTtlMs`, `cluster.userCoreCache.negativeTtlMs` |
| iso-27001 | A.8.21 | embedded DNS sentence: response rate limit per client network, slip, lookup answers only, resolver sizing note | `DRRL1`, `DRRL2`, `DRRL5`, `DRRL6` | `dns.responseRateLimit.perSecond`, `dns.responseRateLimit.slip` |
| iso-27001 | A.8.14 | new detail paragraph: routing read `linearizable`, empty result at `strong` / `linearizable` an error, external rqlited requirement | `PUCC6` (storage engine tests `RQRC5`, `RQRC6` cited in the prose only: the validator reads component tests) | `storages.engines.rqlite.external` (row had none) |
| diga | A1.4.3 | detail: routing lookups cached and DNS lookup answers limited on a multi-core platform | (none) | (row has none) |

Also updated: `context/rate-limiting-and-dos-protection.md` (intro; new
bullet among the in-code budgets, "Routing lookups and DNS answers,
multi-core", with keys, defaults and test codes);
`context/core-affinity-architecture.md` (the `user-core/<username>` entry
now says the wrong-core check and the embedded DNS read it, cached per
process, with the staleness bound); Section A `RATE-LIMITING-RECIPES`
(trigger noted for the developer-site page).
Walked without change:
- **Capacity, derived rows** (`soc2.A1.1`): derives from `iso-27001.A.8.6`
  and carries no detail of its own.
- **Network services, other rows** (`iso-27001.A.8.20`, `A.8.22`): TLS,
  Raft mutual TLS and the closed rqlite HTTP port are unchanged; the
  `linearizable` read travels the same way as `strong`.
- **Availability / integrity** (`gdpr.Art.32` §1(b), `soc2.A1.2`,
  `hipaa-security.164.308(a)(7)(ii)(B)`): topology, replication and
  backups unchanged; the election behaviour is recorded on
  `iso-27001.A.8.14`, from which `soc2.A1.2` derives.
- **Registration and uniqueness** (`gdpr.Art.5` rows on unfinished
  registrations, reconcile tool): uniqueness pre-checks keep `strong` and
  never use the cache.
- **Account transfer and rename** (`gdpr` rows on the planned account
  transfer): the transfer is implemented and not released; when it is,
  its rows should say that routing to the former core can last up to
  30 s after the move (`positiveTtlMs`). Renames are uniqueness-checked
  uncached; an old name can still route to its core for up to 30 s, where
  it no longer exists.
- **Platform DB personal data** (`PLATFORMDB-PII-HASHING` rows,
  `context/core-affinity-architecture.md` "What PlatformDB carries"): the
  cache is per-process memory, never written anywhere; nothing new is
  stored in the platform DB.
- **Monitoring** (`iso-27001.A.8.16`): the refusal log line is a new
  operator signal but no row lists DNS log lines.
Transport and backup rows: not affected. B.1 (no new method or error
answer), B.2 to B.10: none.

**Walked 2026-11-21 (routing miss budget) (unreleased at the walk; the
release open-pryv.io 2.0.0-rc.90)**: open-pryv.io feature commit
`30a9cccb`, merged to master as `c68dabf0`. Same release as the
routing-lookups walk above: name the tag once it is cut. The validator
passes against `c68dabf0`. No Section A slug, no `planned:` chip, no
tier shift; `reviewed_at` left unchanged. No new API method or response
header. It closes most of the residual the routing-lookups walk left:
distinct random names over HTTP each cost one platform read. What
changed:
- **Unknown names per client**: new key
  `limits.routing.unknownNamesPerClientPerMinute` (default 60, per API
  worker, `0` turns it off). A client (IPv4 address or IPv6 /64, through
  `http.trustedProxies`) whose `/{username}/*` lookups found no account
  more than that many times in a minute gets `429 too-many-requests` (an
  existing error id, new on this path) for names not already in the
  routing cache until the minute ends; cached names and other clients
  go on `[CUCB1]`..`[CUCB4]`.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.6 | routing paragraph: one sentence on the per-client budget of unknown names | `CUCB2` | `limits.routing.unknownNamesPerClientPerMinute` |

Also updated: `context/rate-limiting-and-dos-protection.md` (the
"Routing lookups and DNS answers, multi-core" bullet: key, default,
429, test codes); Section A `RATE-LIMITING-RECIPES` (the HTTP budget
added to the routing-lookups trigger note).
Walked without change:
- **Per-address budgets** (`iso-27001.A.8.21`): it lists the
  unauthenticated lookup budgets of the embedded DNS and the API; this
  one guards a platform read, recorded with the routing cache on A.8.6,
  to which A.8.21 points.
- **Derived and sibling capacity rows** (`soc2.A1.1`, `diga.A1.4.3`):
  `soc2.A1.1` derives from A.8.6; the `diga.A1.4.3` detail already says
  random names no longer each cost a cluster-wide read.
Transport, platform DB and backup rows: not affected. B.1 (no new
method; the 429 on this path recorded here), B.2 to B.10: none.

**Walked 2026-11-20 for keyed address and email hashes, the chosen-token
floor and the CMC retry-row sweep (unreleased at the walk; the release
open-pryv.io 2.0.0-rc.90)**: open-pryv.io `8fc11a4f`, review fixes
`732bdd3b` and `22a992fd`, merged to master at `22a992fd`. The rows say "the release after open-pryv.io
2.0.0-rc.89": name the tag once it is cut. The validator passes against
that commit. No Section A slug and no `planned:` chip involved (no
proposal mirrors this work); no tier shift; `reviewed_at` left
unchanged. No new config key, response header or API method. What
changed:
- **Keyed hashes for stored keys**: the keys built from a client address
  or an email (platform database: failed-password and password-reset
  budgets per address, the `/reg/access` creation budget, registration
  email challenges, verification-mail send slots; each core's cluster
  store: per-address budgets of the unauthenticated lookup routes, mail
  budgets) were a plain SHA-256, which a listing reverses by enumeration
  or a mailing list. They are now an HMAC-SHA256 under a key derived
  from `auth.adminAccessKey` (identical on every core, nothing to
  configure) `[SKHA1]`..`[SKHA4]`. Upgrade: what is in flight is not
  found under the new keys (budgets restart, at most one window of
  extra attempts; a pending code, or a verified address not yet used,
  is requested again; during a rolling upgrade cores on different
  versions count an address separately).
- **Chosen access tokens**: `accesses.create` with an explicit `token`
  refuses one shorter than 16 characters after slugification (`400
  invalid-parameters-format`) `[TKMN1]`. Behaviour change for an
  integration that chooses short tokens; existing tokens unchanged.
- **New operator tool**: `bin/reconcile-user-cores.js --cmc-retries
  [--apply]` lists, and with `--apply` deletes, the CMC retry rows
  (`cmc-internal/retry-cmc`, each holding a counterparty's invite URL
  with its token) left under ids the users index does not hold by
  erasures on releases before 2.0.0-rc.72; only for an id holding
  nothing else (account fields and passwords included) and with no
  erasure record, re-checked in the delete
  `[RCCR1]`, `[RCCR2]`; an empty users index facing such rows is
  refused (exit 3) unless `--force-empty-local` `[RCCR3]`; the bin's
  flag rules `[RCCR4]`. PostgreSQL only; on SQLite the rows stay in the
  erased account's directory (kept with `audit.onUserDelete: keep`). It
  replaces the manual query given in the 2.0.0-rc.72 notes, which no
  matrix row or context note had cited.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| gdpr | Art.17 | detail: new paragraph "CMC retry rows left by erasures on earlier releases" (residue before rc.72, the tool and its safeguards, SQLite leftovers) | `RCCR1`, `RCCR2`, `RCCR3` |
| gdpr | Art.32 | pseudonymisation bullet: address and email keys of the platform database keyed by HMAC, what the key protects against | `SKHA1`, `SKHA3` |
| iso-27001 | A.8.10 | detail: new paragraph on the CMC retry-row sweep, pointer to gdpr.Art.17 | `RCCR1`, `RCCR2`, `RCCR3` |
| iso-27001 | A.8.11 | detail: new bullet, keyed hashes of client addresses and emails in stored keys | `SKHA1`, `SKHA2`, `SKHA3`, `SKHA4` |
| iso-27001 | A.8.5 | detail: new paragraph "Access tokens chosen by the caller" (16-character floor, generated tokens, existing ones unchanged) | `TKMN1` |
| iso-27001 | A.5.17 | detail: new paragraph "Strength of chosen access tokens", pointer to A.8.5 | `TKMN1` |
| hipaa-security | 164.312(d) | detail: new paragraph, a chosen access token cannot be short | `TKMN1` |

Also updated: `context/cross-border-platformdb-implications.md` (the
`access-state/` keyspace row: email challenge rows and per-address
budgets keyed by HMAC, plain SHA-256 before; personal-data class
note); Section A `PLATFORMDB-PII-HASHING` (note on these keys, which sit
outside `platform.piiMode`).
Walked without change:
- **Derived authentication rows** (`soc2.CC6.1`, derived from
  `iso-27001.A.8.5`; `hipaa-security.164.308(a)(5)(ii)(D)` password
  management): no row claimed a length or entropy for chosen tokens;
  the floor is recorded on the rows that carry token detail.
- **Cryptography** (`iso-27001.A.8.24`,
  `hipaa-security.164.312(a)(2)(iv)`, `soc2.CC6.1`): they describe
  encryption at rest and in transit; a keyed hash for store keys is
  pseudonymisation, recorded on `gdpr.Art.32` and `iso-27001.A.8.11`.
  `auth.adminAccessKey` was already the root of derived keys.
- **Privacy by design, Swiss and ISO 27701 rows** (`gdpr.Art.25`,
  `swiss-nlpd.Art.7` / `Art.8`, `iso-27701.A.7.4.5`, `iso-27701.A.7.4.9`):
  none named the hashing of the platform database keys or the CMC
  retry rows; the erasure they describe is the account deletion, unchanged.
- **Cross-border rows** (`gdpr.Art.44`, `gdpr.Art.46`): the PlatformDB
  keyspace they cite is the context note, updated above; the
  pseudonymised rows remain personal data, so the Art.46 analysis holds.
- **Erasure, derived and sibling rows** (`ccpa.1798.105`,
  `pipeda.Principle.4.5`, `soc2.P4.3`, `hipaa-security.164.310(d)(1)`):
  the account deletion is unchanged; the sweep is an operator-run tool
  for residue of earlier releases, recorded on `gdpr.Art.17` and
  `iso-27001.A.8.10`.
- **CMC context** (`context/cmc-consent-primitives.md`): it carries no
  erasure-residue text; no Section C known-gap clause named the manual
  query.
Transport, response-header and backup rows: not affected. B.1 (no new
method; the new `invalid-parameters-format` refusal recorded here), B.2
to B.10: none.

**Walked 2026-11-20 for generated tokens from the crypto RNG and
inter-core certificate extensions (unreleased at the walk; the release
open-pryv.io 2.0.0-rc.90)**: open-pryv.io `559c0ee0`, review
fixes `f89460ed` and `e4eb4e36`, merged to master at `771503e3`. The
rows say "the release after open-pryv.io
2.0.0-rc.89": name the tag once it is cut. The validator passes
against `771503e3` (the `SCTK*` / `CLCX*` codes resolve). No Section A slug and no `planned:` chip
involved (no proposal mirrors this work); no tier shift; `reviewed_at`
left unchanged. No new config key, response header or API method. What
changed:
- **Generated bearer secrets**: access tokens (the `token` omitted),
  personal (session) tokens, password-reset tokens and the default token
  of a cross-account (CMC) access are drawn from `node:crypto` directly
  (rejection sampling, no bias between symbols), instead of an id
  library that falls back to `Math.random` on a platform without a
  crypto API. Same shape (24 lowercase letters and digits, a letter
  first); tokens already issued unchanged; record ids keep their
  generator `[SCTK1]`..`[SCTK3]`. The earlier walk today wrote 25
  characters for a generated token on three rows; corrected to 24.
- **Inter-core certificates**: a newly created cluster CA carries
  `basicConstraints CA:TRUE, pathlen:0` and `keyUsage keyCertSign,
  cRLSign` `[CLCX1]`; node certificates carry `CA:FALSE`, `keyUsage
  digitalSignature` and extended key usage `serverAuth`, `clientAuth`
  `[CLCX2]`, so a node key cannot sign a certificate a peer accepts
  `[CLCX3]`; `issueNodeCert` refuses a core id or hostname that is not
  DNS labels and an ip that is not an address `[CLCX4]`. Existing CAs
  and certificates are not reissued.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| iso-27001 | A.8.5 | detail: generated token length corrected to 24; new paragraph "Tokens Pryv generates come from the secure random source" | `SCTK1`, `SCTK2`, `SCTK3` |
| iso-27001 | A.5.17 | detail: "Strength of chosen access tokens" paragraph, generated tokens from the secure random source, 25 corrected to 24 | `SCTK2`, `SCTK3` |
| iso-27001 | A.8.24 | detail: new paragraph "Changes in open-pryv.io 2.0.0-rc.90" (random secrets, inter-core PKI, key inventory note) | `SCTK1`, `SCTK2`, `CLCX1`, `CLCX2`, `CLCX3` |
| iso-27001 | A.8.20 | detail: new paragraph "Inter-core certificates" (CA path length, node certificate purpose, name and address checks) | `CLCX1`, `CLCX2`, `CLCX3`, `CLCX4` |
| hipaa-security | 164.312(d) | detail: chosen-token paragraph, generated length corrected to 24, generated tokens from `node:crypto` | `SCTK2`, `SCTK3` |
| hipaa-security | 164.312(e)(1) | detail: cluster CA sentence extended (end-entity only CA, node certificate purpose) | `CLCX1`, `CLCX2`, `CLCX3` |

Also updated: `docs/pryv-primitives.md` (`multi-core-mTLS`: the CA and
node certificate extensions).
Walked without change:
- **Derived authentication rows** (`soc2.CC6.1`, derived from
  `iso-27001.A.8.5` / `A.5.15` / `hipaa-security.164.312(a)(1)`;
  `hipaa-security.164.308(a)(5)(ii)(D)` password management): no token
  length or random source was stated; the change is recorded on the
  rows that carry token detail.
- **Identifiers** (`hipaa-security.164.312(a)(2)(i)`,
  `context/access-versioning.md`, `docs/pryv-primitives.md` access
  entry): they describe account and access ids as cuids, which is still
  true; only bearer secrets changed generator.
- **Encryption rows** (`hipaa-security.164.312(a)(2)(iv)`,
  `hipaa-security.164.312(e)(2)(ii)`, `gdpr.Art.32`,
  `hds.Activity.3.cryptography`, derived from `iso-27001.A.8.24`):
  they state that Raft runs over mTLS on a cluster CA, still true; the
  extensions are recorded on `iso-27001.A.8.20` / `A.8.24` and
  `hipaa-security.164.312(e)(1)`.
- **Transport and boundary rows** (`soc2.CC6.6`, `soc2.CC6.7`, derived
  from `iso-27001.A.8.20` / `A.8.24` and `hipaa-security.164.312(e)`;
  `iso-27001.A.8.21`; `diga.A1.2.1`; `hds.Activity.3`): they name the
  inter-core mTLS surface without describing certificate content; no
  claim changes.
- **Context notes** (`context/core-affinity-architecture.md`,
  `context/privacy-by-design-and-default.md`): they mention mTLS
  between cores in passing, without certificate detail.
Response-header, platform DB and backup rows: not affected. B.1 (no new
method), B.2 to B.10: none.

**Walked 2026-11-21 for signed webhook calls and
`access.openedOnlyByAuthPage` (unreleased at the walk; open-pryv.io
2.0.0-rc.90)**: open-pryv.io `e938a570`, `5dd2734a`, review
fixes `3631a7a8`, merged to master at `dee5720c`. The rows say "the
release open-pryv.io 2.0.0-rc.90": name the tag once it is cut.
The validator passes against `dee5720c` (the `WHSG*` / `WHSR*` /
`WHST1` / `WHSP1` / `WHSM1` / `RAU3` / `RAU4` codes resolve). No Section A
slug and no `planned:` chip involved (no proposal mirrors this work); no
tier shift; `reviewed_at` left unchanged. B.1 fires (new API method
`webhooks.rotateSecret`) and B.11 fires (new config key
`access.openedOnlyByAuthPage`). What changed:
- **Signed webhook calls**: `webhooks.create` returns a per-webhook
  `secret` (`whsec_` and 32 random bytes from `node:crypto`, base64url)
  once; no other method returns it, and the read model gains `signed`
  `[WHSG5]`, `[WHSG8]`. Every call of a webhook with a secret carries
  `Pryv-Signature: t=<unix seconds>,v1=<hex>`, the HMAC-SHA256 under the
  secret of `t`, `.` and the exact body bytes `[WHSG1]`, `[WHSG2]`,
  `[WHSG9]`; retries and `webhooks.test` are signed afresh `[WHSG3]`,
  `[WHSG4]`. The secret is stored in clear with the webhook (like the
  access token), kept by a server backup and restore `[WHSR5]`, removed
  from a deleted webhook's row `[WHSR4]`, and never carried by the
  messages that start or reload a webhook across processes `[WHSG7]`,
  `[WHSM1]`. Webhooks created before the release stay unsigned
  (`signed: false`) until rotated `[WHSG6]`, `[WHSR6]`. Not a breaking
  change.
- **New API method** `webhooks.rotateSecret` (`POST
  /{username}/webhooks/{id}/rotate-secret`): replaces the secret at once
  and returns the new one; the running webhook reloads and signs with
  the new secret only `[WHSR1]`, `[WHSR7]`, with one running copy per
  webhook and a stopped copy that neither retries nor writes its run
  `[WHSP1]`, `[WHST1]`. Access rules of `webhooks.update`; refused to
  another app's access `[WHSR2]` and to an account delegate for a
  webhook whose URL it may not read in full, the owner allowed
  `[WHSR3]`. Listed among the audited methods and classed `write` in
  the breach-scope report.
- **New config key** `access.openedOnlyByAuthPage` (default `false`,
  unchanged behaviour): when `true`, only a read of a pending
  `/reg/access` request carrying `?authPage=1` opens it; the app's polls
  no longer stretch its unopened life (`access.unopenedRequestTtl`)
  `[RAU3]`, `[RAU4]`. A courtesy flag, not a control: anyone can add it,
  and the per-address budget is unchanged.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| hipaa-security | 164.312(e)(1) | detail: signal-only webhook paragraph extended with signed calls, rotation and legacy webhooks | `WHSG2`, `WHSG3`, `WHSG5`, `WHSG6`, `WHSR1` |
| iso-27001 | A.8.20 | detail: outbound paragraph, webhook calls signed so receivers can refuse others | `WHSG2`, `WHSG6`, `WHSR1` |
| iso-27001 | A.8.24 | detail: "Changes in open-pryv.io 2.0.0-rc.90" extended with the webhook signing secret (generation, storage in clear, backups, rotation, key inventory) | `WHSG1`, `WHSG8`, `WHSR5` |
| iso-27001 | A.8.21 | `config_keys:` + `access.openedOnlyByAuthPage`; detail: unopened request life and the new key in the in-code budgets list | `RAU1`, `RAU3`, `RAU4` |
| soc2 | CC6.6 | detail: new paragraph, signed webhook calls and rotation rules | `WHSG2`, `WHSG6`, `WHSR1`, `WHSR2`, `WHSR3` |
| soc2 | PI1.4 | overview: webhook calls signed | none (prose only) |
| gdpr | Art.32 | detail: new bullet "Webhook calls" (signal-only and signed); `pryv_primitives:` + `webhooks` | `WHSG2`, `WHSG5`, `WHSG6`, `WHSR1` |

Also updated: `context/webhooks-signal-only.md` (comparison table rows
on HMAC signing and replay windows, new section "Signed calls", rows
table); `context/rate-limiting-and-dos-protection.md` (unauthenticated
entry points: `access.openedOnlyByAuthPage`);
`context/operator-backup-coverage.md` (webhook rows carry the signing
secret; the API export never sees it); `docs/pryv-primitives.md`
(`webhooks`: signed calls); `docs/implementer-faq.md` (Q7 update).
Walked without change:
- **Transmission integrity and encryption** (`hipaa-security.164.312(e)(2)(i)`,
  `164.312(e)(2)(ii)`, `soc2.CC6.7`, `pipeda.Principle.4.7`): webhook
  bodies carry no ePHI or personal data, so these rows' TLS claims hold;
  the signature is recorded on `164.312(e)(1)` and the context note.
- **Network services** (`iso-27001.A.8.21`, webhook side): the webhook
  address rules and the `webhooks.test` interval are unchanged; signed
  calls are recorded on `A.8.20`, from which it derives.
- **Data minimisation** (`gdpr.Art.5` §1(c)): the body is unchanged
  (scope key names only); the signature adds a header, no data.
- **Access control and delegation** (`hipaa-security.164.312(a)(1)`,
  `soc2.CC6.1`, `soc2.CC6.3`, `context/delegation-model.md`): the new
  method takes the rules of `webhooks.update`, no new grant path; the
  delegate refusal follows the existing credential-view rule.
- **Audit rows** (`iso-27001.A.8.15`, `hipaa-security.164.312(b)`):
  the new method is audited like every other; the audit records the
  call, not the returned secret.
- **Backup rows** (`iso-27001.A.8.13`,
  `hipaa-security.164.308(a)(7)(ii)(A)`, `hds.Activity.5`, the
  `backup-restore` primitive): coverage unchanged; the secret in the
  webhook row is recorded in `context/operator-backup-coverage.md` and
  on `iso-27001.A.8.24`.
- **DSAR and portability** (`gdpr.Art.15`, `gdpr.Art.20`,
  `context/account-backup-coverage.md`): the subject export reads
  `webhooks.get`, which never returns the secret; `signed` is server
  metadata, nothing new to port.
- **Sign-in request state** (`gdpr.Art.32` pseudonymisation bullet,
  `iso-27001.A.8.11`, `context/cross-border-platformdb-implications.md`,
  `context/core-affinity-architecture.md`): `/reg/access` state stays in
  each core's cluster store and the creation budget keys are unchanged;
  the new key only shortens the life of requests nobody opens.
- **Edge recipes** (Section A `RATE-LIMITING-RECIPES`): the new key is
  an in-code lifetime choice, not an edge budget; no recipe text to
  change.
Response-header and platform DB rows: not affected. B.2 to B.10: none.

**Walked 2026-11-21 for the 10-symbol email code and erasure
completeness (unreleased at the walk; open-pryv.io 2.0.0-rc.90)**: open-pryv.io `b2a8e516`, `b690b744`, `30430fa5`, merged
to master at `64307310`. The rows say "the release after open-pryv.io
2.0.0-rc.89": name the tag once it is cut. The validator passes against
`64307310` (the `ERMK*` / `PGUG*` / `CMCER*` codes resolve). No Section A
slug and no `planned:` chip involved (no proposal mirrors this work); no
tier shift; `reviewed_at` left unchanged. No new API method or config
key; the erasure family (B.1) and backup behaviour (B.11) fire. What
changed:
- **Registration email codes**: the code `POST /reg/email-challenge`
  mails has 10 symbols (about 50 bits), shown `XXXXX-XXXXX`, same
  alphabet and attempt budgets; codes mailed before the upgrade still
  verify `[EMCH1]`, `[EMCH20]`, `[EMCR5]`.
- **SQLite keep-mode marker**: with `audit.onUserDelete: keep`, the
  erasure leaves the account's directory with its `audit-*` files and
  an `erased.json` marker (no username) only `[CMCER3]`, `[CMCER4]`;
  while the marker is there no new file is created in the directory, in
  every process and across restarts `[ERMK1]`..`[ERMK3]`; indexing the
  id again (registration, every restore form) removes it
  `[ERMK4]`, `[ERMK5]`, a refused index insert keeps it `[ERMK6]`.
  Residual: one empty file in a millisecond window, no row.
- **PostgreSQL unindexed-user guard**: a `BEFORE INSERT` trigger on
  `events`, `streams`, `accesses`, `profile`, `webhooks`,
  `account_fields`, `passwords`, `store_key_values` refuses a row for an
  id the users index does not hold (SQLSTATE `PU001`), locking the index
  entry so an insert in flight is seen by the data removal
  `[PGUG1]`..`[PGUG4]`; registration indexes before its personal access
  `[PGUG5]`; an erased account refused until restored `[PGUG6]`; such a
  refusal answers `404` and logs at warn `[PGUG7]`, `[PGUG10]`; a
  disabled or missing trigger is restored at boot `[PGUG8]`;
  `event_streams` links are written only while their event exists
  `[PGUG9]`; a write bypassing the CMC guard is refused `[CMCER6]`.
  Session setting `pryv.unindexed_writes = 'allow'` for a data-only
  `pg_restore`; rolling back needs the guard dropped first (SQL in the
  release notes and on the developer site's backup page).

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| gdpr | Art.17 | detail: CMC retry-row sentence points at the marker; new paragraph "Work still running when the account is erased"; `docs:` + `customer-resources/backup.md` | `ERMK1`, `ERMK3`, `ERMK5`, `PGUG6`, `CMCER6` |
| hipaa-security | 164.316(b)(2)(i) | detail: keep-mode paragraph, the kept directory holds the audit files and the marker only, nothing re-created next to the retained audit | `ERMK1`, `ERMK3` |
| iso-27001 | A.8.10 | detail: new paragraph "Nothing stored after the deletion" | `ERMK1`, `ERMK3`, `PGUG6` |

Cited in prose only, not in `tests:`: `[CMCER3]` / `[CMCER4]` are titles
built from a table in `cmc-erased-account-writes.test.js`, so the
bracketed code never appears literally. The validator now also reads
the storage engines' tests (`storages/engines/*/test`), so `[PGUG1]`,
`[PGUG3]` and `[PGUG9]` are in `tests:`.

Also updated: `context/operator-backup-coverage.md` (new section
"Erased accounts and restores": restore clears the marker, filesystem
copies keep it, data-only `pg_restore` needs the setting or
`--disable-triggers`).
Walked without change:
- **Erasure, derived and sibling rows** (`ccpa.1798.105`,
  `pipeda.Principle.4.5`, `swiss-nlpd.Art.32`, `soc2.P4.3`,
  `hipaa-security.164.310(d)(1)`): they state the deletion call and the
  engine-dependent backup reach, still true, and defer to
  `gdpr.Art.17` for completeness, where the guards are recorded.
- **Email code** (`gdpr.Art.32`, `iso-27001.A.8.5`, `soc2.CC6.1`,
  `context/rate-limiting-and-dos-protection.md`, Section A
  `EMAIL-VERIFICATION`): no row or note states the code length or its
  entropy; the budgets they cite are unchanged.
- **Backup rows** (`iso-27001.A.8.13`, the `backup-restore` primitive):
  `bin/backup.js` indexes an account before its data and is not
  affected; the marker and the `pg_restore` note are recorded in the
  context note.
- **CMC context** (`context/cmc-consent-primitives.md`): it carries no
  erasure-residue text; the CMC guard is unchanged, the storage refusal
  behind it is recorded on `gdpr.Art.17`.
- **Audit retention** (`context/audit-archival-via-custom-datastore.md`,
  `context/data-retention-operator-owned.md`, `context/event-history.md`):
  the audit under `keep` is read and written as before.
Transport, response-header and platform DB rows: not affected. B.1 (no
new method; the `404` for a refused late write recorded here), B.2 to
B.10: none.

**Walked 2026-11-21 for the erasure ledger (unreleased at the walk;
released in 2.0.0-rc.89, tag on `4683a217`, 2026-11-26)**: open-pryv.io
`83e14c94`, https://github.com/pryv/open-pryv.io/issues/154. The rows name
open-pryv.io 2.0.0-rc.89 (updated 2026-11-26, when the tag was cut). Section A
`ERASURE-LEDGER` created as shipped (no `planned:` chip existed); no tier
shift; `reviewed_at` left unchanged. Triggers: B.1 (two new admin
methods), B.11 (three new config keys, a new platform DB row family,
backup and restore behaviour), a new operator tool. What changed:
- **Durable record per erasure**: new last erasure step
  `writeErasureLedger` writes platform KV row
  `account-erasure/<userIdHash>` (`keyId`, `usernameHash`, `startedAt`,
  `deletedAt`, `trigger`, `coreId`, `stepsCompleted`, `auditMode`,
  `attempts`, `serverVersion`, optional `restoredAt`, `firstDeletedAt`,
  `firstTrigger`), for the holder, admin, auto-deletion,
  unfinished-registration and replay erasures `[ERLG3]`; trigger
  `unknown` for an unfinished erasure of an earlier version `[ERLG9]`;
  no username, id, email or account data in clear `[ERLG4]`; none for a
  failed creation's rollback `[ERLG5]`; a failed write fails the erasure
  and the sweep writes it once `[ERLG6]`; a second erasure replaces it
  (after a restore marked it restored, as a new record `[ERLG7]`; a
  replay keeps the first erasure's date and trigger `[ERLT3]`); off with
  `enabled: false` `[ERLG8]`. One log line per record (`account erased`,
  hash, trigger, core).
- **New API methods** `system.erasures.list` (`GET
  /system/admin/erasures?since&limit&after`, oldest first, `next` cursor;
  a poller overlaps its `since` windows, records can arrive late) and
  `system.erasures.get` (`POST /system/admin/erasures/lookup`, `userId` or
  `username`, the name held when erased; answers `erased`, `erasures`,
  `keyId`, `otherKeyRecords`), admin key, `404` without it, audited
  without a user `[ERLA1]`..`[ERLA6]`; any core answers for an erasure
  made on another `[2CEL1]`. No delete route.
- **New config keys** `accountErasure.ledger.enabled` (`true`),
  `.retentionDays` (1825; `0` keeps; boot warning under 365; every core
  purges the shared ledger with its own value, so the shortest one set
  applies) `[ERLT4]`, `[ERLT5]`, `.hmacKey` (base64 of 32 bytes, YAML
  only; empty: derived from `auth.adminAccessKey`; records carry a
  `keyId`; a key change disarms the lookup, the restore check and the
  replay for older records unless the old key is kept, and they warn with
  the count `[ERLA6]`).
- **Platform DB and backup**: the platform backup now exports the
  `account-erasure/` rows (it exported only the unique and indexed rows),
  and a restore merges them, newer erasure wins, nothing removed
  `[ERLR4]`. **Behaviour change of `bin/backup.js --restore`**: an account
  erased after its backup is not restored, whether the ledger records it
  (and no restore since) or an erasure of it started on the core after
  the backup is unfinished (a plain restore used to withdraw it); an
  account that still exists gets the `--overwrite` refusal first (whole
  restore: listed, others restored, exit 3 when nothing else; `--user`:
  fails) `[ERLR1]`, `[ERLR3]`, `[ERLR8]`; refused when the ledger key
  cannot be built `[ERLR7]`; `--restore-erased` restores and stamps
  `restoredAt` `[ERLR2]` only after a passing `--verify-integrity`
  `[ERLR6]`, a failed stamp is listed and exits 4 (new code) `[ERLR9]`;
  chains dated per account `[ERLR5]`; a restore check on one core refuses
  an account erased on another `[2CEL1]`.
- **New tool** `bin/erasures.js` (`--list`, `--check`, `--replay
  [--apply]`, the replay listing the ids it would erase, dry run by
  default) `[ERLT1]`..`[ERLT3]`.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| gdpr | Art.5 | detail: §2 accountability, proof of erasure paragraph (shortest retention applies, key kept across rotations); §1(e) "resumable through the record of the erasure in progress" (was "recorded in the erasure ledger") | `ERLG3`, `ERLG4`, `ERLG6`, `ERLA2`, `ERLA4`, `ERLA6`, `ERLT4` | `accountErasure.ledger.enabled`, `.retentionDays` |
| gdpr | Art.17 | detail: new paragraph "Proof of erasure and restores" | `ERLG3`..`ERLG9`, `ERLA1`..`ERLA6`, `ERLR1`..`ERLR9`, `ERLT1`..`ERLT4` (`2CEL1` in prose, see below) | `accountErasure.ledger.enabled`, `.retentionDays`, `.hmacKey` |
| gdpr | Art.30 | detail: one register line for the ledger (purpose, data, retention, recipients) | `ERLG4`, `ERLT4` | |
| ccpa | 1798.105 | overview: a deletion can be confirmed later | `ERLG4`, `ERLA4` | |
| iso-27001 | A.8.10 | detail: new paragraph "Record of each deletion"; `docs:` + `customer-resources/backup.md` | `ERLG3`, `ERLG4`, `ERLG6`, `ERLA2`, `ERLA4`, `ERLA6`, `ERLT1`, `ERLT3`, `ERLT4`, `ERLR1`, `ERLR8` | `accountErasure.ledger.retentionDays` |
| iso-27001 | A.8.13 | detail: new paragraph "Erased accounts stay erased" | `ERLR1`..`ERLR9`, `ERLT3` | |
| hipaa-security | 164.316(b)(2)(i) | detail: ledger retention (1825) under the six-year floor, set 2190 or `0` on every core; key kept across rotations; `docs:` + `customer-resources/backup.md` | `ERLG3`, `ERLG4`, `ERLT4`, `ERLA6` | `accountErasure.ledger.retentionDays`, `.hmacKey` |

Not in `tests:`: `[ERLG1]` / `[ERLG2]` are titles built from a table in
`erasure-ledger.test.js`, so the bracketed code never appears literally
(as `[CMCER3]` above); `[ERLG3]` covers the trigger family in `tests:`.
`[2CEL1]` (the two-core test: an erasure on one core found by the other's
lookup and refused by its restore check) is cited in prose on
`gdpr.Art.17` only: the requirement schema allows test codes starting
with a letter (`^[A-Z][A-Z0-9]+$`) and the validator's code scan reads the
same shape, so a code starting with a digit cannot go in `tests:`.

Also updated: `proposals/erasure-ledger.md` (new),
`proposals/account-auto-deletion.md` (pointer: the ledger shipped later),
`context/data-retention-operator-owned.md` ("What remains after a
deletion": the ledger, its own retention),
`context/operator-backup-coverage.md` ("Erased accounts and restores": the
restore refusal, the platform backup rows, the replay).
Walked without change:
- **Erasure, derived and sibling rows** (`pipeda.Principle.4.5`,
  `swiss-nlpd.Art.32`, `soc2.CC6.5`, `soc2.P4.3`, `soc2.C1.2`,
  `iso-27701.A.7.4.5`, `hipaa-security.164.310(d)(1)`): they state the
  deletion and its backup reach and defer to `gdpr.Art.17`, where the
  record is described; none claims proof of deletion is missing.
- **Retention** (`soc2.P4.2`): its subject is the retention of personal
  information inside accounts; the ledger's own retention is recorded in
  `context/data-retention-operator-owned.md`.
- **Records of processing, other scopes** (`swiss-nlpd.Art.12`,
  `iso-27701.A.7.4.7`, `iso-27701.B.8.5.4`): register derivation unchanged;
  the one line for the ledger is on `gdpr.Art.30`.
- **Backup rows, other scopes** (`hipaa-security.164.308(a)(7)(ii)(A)`,
  `soc2.A1.2`, `hds.Activity.5`, the `backup-restore` primitive): coverage
  unchanged; the restore refusal is recorded on `iso-27001.A.8.13` and in
  the context note.
- **Audit rows** (`iso-27001.A.8.15`, `hipaa-security.164.312(b)`): the
  two methods are audited like the other `/system` admin methods (syslog);
  `audit.onUserDelete` is unchanged and is only copied into the record.
- **Platform DB at rest and residency** (`context/cross-border-platformdb-implications.md`,
  `context/core-affinity-architecture.md`): the rows are pseudonymous
  hashes replicated like other platform rows, no new cross-core flow of
  account data.
- `gdpr.Art.17` line "open-pryv.io#154" in the `keep` paragraph: kept, it
  cites the issue for the rc.46 keep-mode fix and stays true.
Transport and response-header rows: not affected. B.2, B.3, B.4 (no new
primitive: `backup-restore` and `account-auto-deletion` extended), B.5 to
B.10: none.

**Walked 2026-11-23 for the access-request `returnURL` check and
`access.returnOrigins` (unreleased at the walk; open-pryv.io
2.0.0-rc.90)**: open-pryv.io `380eb78d` + review follow-ups
`9228b6fb`, master `9228b6fb`. The row says "the release after
open-pryv.io 2.0.0-rc.89": name the tag once it is cut. No Section A slug,
no `planned:` chip, no tier shift; `reviewed_at` left unchanged. No new
API method (B.1: `POST /reg/access` gains a refusal, an existing error id).
What changed:
- **Shape check, always** (BREAKING for a client sending such a value):
  `returnURL` is absent (`undefined`, `null`, `false`, `""`, `"false"`) or
  an absolute URL without control characters or `user:password@`, an
  http(s) one with its `//`, whose scheme is not `javascript:`, `data:`,
  `vbscript:` or `blob:`; otherwise `400 invalid-parameters`,
  `data.param: "returnURL"`, before the request exists `[RAO8]`,
  `[RAO9]`, `[RTO5]`, `[RTO10]`, `[RTO11]`, `[RTO13]`. `file:` stays
  accepted (hybrid apps; an http(s) page cannot navigate there).
- **New config key `access.returnOrigins`** (optional, `auth.trustedApps`
  grammar): a bound app id may only return to its registered origins
  `[RAO2]`, `[RAO3]`, `[RTO2]`, `[RTO3]`, `[RTO8]`; unbound ids and an unset
  key unchanged `[RAO1]`, `[RAO5]`; an invalid entry refuses the boot and
  `bin/check-config.js` `[CVRO1]`, and fails closed at runtime `[RTO12]`.
  Redirect hygiene only: the request creator still reads the outcome by
  polling; client binding is the OAuth2 flow's.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.26 | detail: new paragraph on the `returnURL` check and the origin binding, after the `REDIRECTED` example | `RAO3`, `RAO8`, `RTO10`, `RTO12` | `access.returnOrigins` |

Walked without change:
- **Secure authentication** (`iso-27001.A.8.5`, `soc2.CC6.1`): the change
  authenticates no client and changes no sign-in step; recorded on A.8.26
  as an application-security requirement, with its limit stated.
- **Per-address budgets** (`iso-27001.A.8.21`): the refusal happens before
  the request takes a place in the `/reg/access` budget; no new limit.
Transport, availability, platform DB and backup rows: not affected. B.2 to
B.10: none.

**Walked 2026-11-23 for the Mandrill merge-tag language (unreleased at the
walk; open-pryv.io 2.0.0-rc.90)**: open-pryv.io
`29977794`, master `0b33af16`. The row says "the release after
open-pryv.io 2.0.0-rc.89": name the tag once it is cut. No Section A slug,
no `planned:` chip, no tier shift; `reviewed_at` left unchanged. No new API
method. What changed: **new optional config key
`services.email.mergeLanguage`** (`handlebars` or `mailchimp`), sent to
Mandrill as `merge_language` `[RSLK7]`; `handlebars` escapes `{{VAR}}`;
unset keeps the account default (escaping undocumented by Mandrill) with a
boot warning, any other value refuses the boot `[CV-GA9]`, `[CKML1]`.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| iso-27001 | A.8.26 | detail: paragraph on Mandrill variable escaping, after the `returnURL` paragraph | `RSLK7`, `CKML1` | `services.email.mergeLanguage` |

Walked without change: `soc2.CC6.8` (cites no mail path), `gdpr.Art.34`
(names Mandrill as a delivery service only). Transport, availability,
platform DB and backup rows: not affected. B.2 to B.10: none.

**Walked 2026-12-01 for the requester display on access requests
(open-pryv.io 2.0.0-rc.94; released 2026-12-01, tag on `9784747f`)**:
open-pryv.io `9e78cbe7` + review fixes `e7975741`, master merge
`209a44a7` (in the tag); app-web-user-account merges `35bfae0` and
`a050a17` on `main`, released in app-web-user-account 0.40.0 (tag
`v0.40.0`). The rows name open-pryv.io 2.0.0-rc.94 and
app-web-user-account 0.40.0, see "At release" below. No
Section A slug, no `planned:` chip, no tier shift; `reviewed_at` left
unchanged. No new API method (B.1: `POST /reg/access` gains an optional
body field, its `201` an echo, the `NEED_SIGNIN` poll a key). What
changed:
- **New optional field `requesterDisplay`** on `POST /reg/access`:
  `{ name, logoUri?, purpose? }`, texts plain or a map by language code,
  `name` 1 to 64 and `purpose` 1 to 140 UTF-16 code units of the NFC,
  trimmed form, control, format, private-use, unassigned, separator and
  invisible filler characters refused, a `name` needs a letter or digit;
  malformed is `400 invalid-parameters` naming the key, never the value
  `[RQDC]`, `[RQDD]`, `[RQDE]`, `[RQDL]`; `null` is "not sent", unknown
  inner keys dropped `[RQDK]`. Stored with the pending request, echoed on
  the `201`, served on the `NEED_SIGNIN` poll only, never in the auth URL
  `[RQDA]`, `[RQDB]`, `[RQDJ]`; the auth page's answer cannot write it
  `[RQDI]`; not copied onto the created access, not audited, absent from
  log lines `[RAL5]`. Nothing proves who sent it: every row says it is
  a claim, never a verified identity.
- **New config key `access.logoHosts`** (per-core, default `[]`): a
  declared logo is kept only on a listed host (`host` or `host:port`),
  stored and served in canonical https form; any other is dropped, the
  request still succeeds `[RQDF]`, `[RQDG]`, `[RQDN]`. Privacy default:
  the user's browser contacts no host the requester picks. A list that is
  not a list, or an entry not in canonical form, warns at boot `[RQDO]`.
- **New config key `access.requesterDisplay`** (`declared`, the default
  when unset, or `off`): `off` accepts and ignores the field (no store,
  no echo), a malformed value is still refused `[RQDH]`; any other value
  reads as `off` with a boot warning `[RQDM]`.
- **Reference account app** (app-web-user-account, not a matrix test
  source, cited in prose): catalog first (`apps[]`, now also
  `partnerApps[]`), then the declared name with fixed small print "Name
  and logo provided by the app, not verified. Identifier: <id>", then the
  raw id; a declared name folding to another catalogued app's name is not
  shown; the purpose in a fixed attributed frame, plain text, never under
  a catalogued name; declared identity held back until the catalog
  lookup settles `[RQUA]` to `[RQUK]`.

| Scope | Ref | What changed | Tests added | Config keys added |
|---|---|---|---|---|
| gdpr | Art.7 | detail: new paragraph "Who is asking, on the original authorization path" after "Intelligible form (§2)" | `RQDA`, `RQDB`, `RQDF`, `RQDG`, `RQDH`, `RQDI`, `RQDJ`, `RQDK` | `access.requesterDisplay`, `access.logoHosts` |
| gdpr | Art.13 | detail: new paragraph "Naming the app that asks": the declared name is not the §1(a) / §1(e) disclosure | none | none |
| gdpr | Art.25 | "Still in your hands": new bullet on logo hosts (default empty, `img-src`) | `RQDF`, `RQDG` | `access.logoHosts` |
| soc2 | CC6.2 | detail: new paragraph "Access requests outside OAuth2 name themselves, unverified", after the client metadata documents | `RQDE`, `RQDF`, `RQDG`, `RQDH`, `RQDN`, `RQDO` | `access.logoHosts`, `access.requesterDisplay` |
| iso-27001 | A.8.26 | detail: new paragraph on text from an anonymous sender on the sign-in page, after the `returnURL` paragraph | `RQDC`, `RQDD`, `RQDE`, `RQDF`, `RQDG`, `RQDI`, `RQDL`, `RQDM`, `RQDN`, `RQDO`, `RAL5` | `access.requesterDisplay`, `access.logoHosts` |
| hipaa-privacy | 164.508 | detail, "description of authorized recipients": the declared name is not an identification of the recipient | `RQDA`, `RQDH`, `RQDJ` | `access.requesterDisplay` |

Walked without change:
- `gdpr.Art.12` (the stored notice artefacts; nothing declared is kept),
  `hipaa-privacy.164.520`, `swiss-nlpd` and `ccpa` notice rows (the notice
  stays the operator's editorial content; the app name is not a notice).
- **Authentication rows** (`iso-27001.A.8.5`, `soc2.CC6.1`): no client is
  authenticated and no sign-in step changes.
- **Per-address budgets** (`iso-27001.A.8.21`): the field counts against
  the existing `access.maxRequestBytes` ceiling `[RQDL]`; no new limit.
- **Audit and logs** (`iso-27001.A.8.15`): nothing new audited; log
  redaction is cited on A.8.26.
- `docs/pryv-primitives.md`, context notes: no primitive changes meaning
  (B.4 none); the OAuth2 consent section of
  `context/cmc-consent-primitives.md` is unchanged (B.9 none).
- Known limit, not encoded as a row claim: the app id itself is stated
  by the requester, and the catalog name is keyed by it; the rows say
  that every identity element of this path is a claim and point to OAuth2
  for a curated identity.

At release: replace "the release after open-pryv.io 2.0.0-rc.93" (with
its "not yet released") by the release tag (e.g. "open-pryv.io
2.0.0-rc.94") in the six rows of the table above; in `gdpr.Art.7` also
replace "app-web-user-account, first release after 0.39.0" by that app's
released version once it is published (the two releases are separate:
name each only when it is out). Rename this walk's heading line to name
the release and record the tag and its date. If `209a44a7` reaches
`origin/master` under another SHA, correct this entry's citation. Before
the tag, check each code above against the tag's test files (`npm run
validate` resolves them); the test codes and config keys were added at
the walk, as for `access.returnOrigins`. If the feature is withdrawn
before the release, remove the six paragraphs and the codes and keys of
the table.

Release applied 2026-12-01 (open-pryv.io 2.0.0-rc.94, tag on
`9784747f`, which contains `209a44a7`; `209a44a7` is also on
`origin/master`, so the citation stands): the six rows name
2.0.0-rc.94, every code of the table is in the tag's test files
(`RQDA`..`RQDO`, `RAL5`), no key or code changed. App release applied
2026-12-01: app-web-user-account 0.40.0 (tag `v0.40.0`, contains
`a050a17`) is named in `gdpr.Art.7`. Nothing of this walk is pending.

**Walked 2026-12-01 for the administration config keys (open-pryv.io
2.0.0-rc.91 to 2.0.0-rc.96, released)**. Security-relevant keys added to
the rows' `config_keys:` (row list in the B.1 walk of the same date):
`auth.adminAccessKeyScope` (`full` default, `break-glass`),
`admin.session.requireMfa`, `admin.session.stepUpMinutes`,
`admin.session.ttlMinutes`, `admin.localPolicy.acceptReplicatedGrants`,
`admin.localPolicy.requireLocalScope`, `admin.lockdown`,
`audit.platformTrail.filter`, `oauth.clientRegistration.mode`,
`oauth.clientRegistration.whoMayRegister`,
`oauth.clientRegistration.levels`, `oauth.clientRegistration.audiences`,
`oauth.clientRegistration.limits`. Not added to rows (no security claim
rests on them): `setup.*` (codeTtlHours, codeHash, printCode,
registrationWhilePending; described in the `platform-administrators`
primitive), `portal.*`, `platform.configStore.*`,
`platform.configPollSeconds`, `hostedSites.<name>.forwardQuery`
(keeps the portal's query out of the upstream's logs). Transport,
header, platform DB and backup rows: not affected (the platform trail
is not part of an account backup, stated on `hipaa-security.164.312(b)`).

**Walked 2026-12-01 for the member chat budget (open-pryv.io
2.0.0-rc.97, on branch `feat/cmc-group-relationships-member-chat`, not
merged or released)**: two new per-core keys,
`cmc.memberAccess.chatRatePerMinute` (60) and `cmc.memberAccess.chatBurst`
(120), the per-membership budget of member replies on patient chats,
counted for the whole core; past it `429` `cmc-member-chat-rate-limited`
with `Retry-After` `[MBCH8]`, `[MA25]`. **Security-relevant**, in the
same sense as the other `cmc.memberAccess.*` budgets the rows already
cite: they bound how fast a stolen or misused membership can send
messages to patients in the group's name; they do not protect data
(a reply reaches no data). Cited in prose on `gdpr.Art.32` and
`hipaa-security.164.312(a)(1)`; the keys join those rows' `config_keys:`
when the branch merges (Section A entry of 2026-12-01, "At release"
step 2). No response header, platform DB or backup behaviour changes.
Released 2026-12-02 in open-pryv.io 2.0.0-rc.97 (tag on `57b61fe5`):
both keys are in the `config_keys:` of `gdpr.Art.32` and
`hipaa-security.164.312(a)(1)`.

**Walked 2026-12-02 for open-pryv.io 2.0.0-rc.98 (released 2026-12-03, tag
on `195e7bbd`)**, rows in the two B.1 walks of the same date:
- **Existing key, wider meaning: `dns.responseRateLimit.perSecond`**
  (master `92ed3113`). With EDNS(0), every UDP answer sent whole above 512
  octets now counts against it whatever the name (apex, service, static,
  hosted-site names included), besides the lookup answers it already
  counted; answers of 512 octets or less on those names, and TCP, stay
  unlimited `[DNE11]`, `[DNE12]`. Already in `iso-27001.A.8.21`
  `config_keys:`; the paragraph there and
  `context/rate-limiting-and-dos-protection.md` say it. No new key.
- **Access credential rule** (master `fec4ebcd`, no config key): the
  accesses delegation keeps are listed without `token` and `apiEndpoint`
  to every caller but the access itself; app ids starting with
  `delegation:` are reserved. Rows: `hipaa-security.164.312(a)(1)`,
  `164.312(d)`, `soc2.CC6.1`, `gdpr.Art.32`.
- **New key `admin.lockdown.permissions.refused`** (branch
  `feat/dns-zone-in-store`, not merged at this walk; per core, files
  only): the acts only a listed permission allows answer `403
  admin-lockdown-permission` to administrator sessions and the admin key
  alike, `/reg/records` included; `dns:zone` is the one that release
  knows; the `gitops` profile lists it; a core warns at boot while rows of
  `dns:zone`'s acts are kept in the store; a release without the key
  refuses to start with it `[LK24]`..`[LK26]`, `[DNSZ18]`.
  **Security-relevant**: it keeps the files' DNS zone authoritative where
  configuration is managed elsewhere. Cited in prose on `iso-27001.A.8.2`,
  `iso-27001.A.5.15` and `gdpr.Art.32`; it joins the `config_keys:` of
  `iso-27001.A.8.2` and `gdpr.Art.32` at the merge (B.1 DNS walk, "At
  release" step 1). Config comments on the branch:
  `config/default-config.yml` (`dns.records.root` replaced type by type by
  the store's `@` row, generated NS / SOA, `publicIp`, `admin.lockdown`
  `permissions` block), `config/lockdown-profiles/gitops.yml`,
  `bin/init.js` appendix. Released in 2.0.0-rc.98 (merged on master
  `689a7537`): the key is in the `config_keys:` of `iso-27001.A.8.2` and
  `gdpr.Art.32`.
- **Platform DB** (same branch): core-info rows carry `release`, `dns` and
  `domainMismatch`; the platform store holds the bare domain's row `@` and
  MX / CAA records. No account data. Backup rows: checked at the release
  (B.1 DNS walk, "Applied" step 3): no DNS row is in the platform data of
  `bin/backup.js`, `@` included, as for the runtime records before; the
  rows live in the platform store only.
No response header changes.

**Walked 2026-12-02 for the delegation invite and creation bounds
(open-pryv.io branch `fix/delegation-invite-bounds`, not merged at this
walk, to ship in 2.0.0-rc.99)**, rows in the B.1 walk of the same date:
- **New keys `delegation.maxPendingInvitesReceived` (default 50) and
  `delegation.maxPendingInvitesSent` (default 20)**, platform-wide policy
  (same value on every core; not store-writable, `delegation.**` is outside
  the platform config store): pending invites an account holds as a
  delegate and as the account asking; past either `429
  delegation-too-many-pending-invites`. A positive integer (a decimal
  string too, from the environment); 0 or below means the default (never
  "off"); above 500 counts as 500; any other value stops the delegation
  methods from starting (`Invalid delegation configuration`) `[DLIM1]`.
  The same parsing applies to the two `accountCreation` keys (a boolean
  for the switch).
  **Security-relevant**: availability of an account's relationships
  against invites any account can send.
- **New key `delegation.accountCreation.maxPerDay`** (default 20): accounts
  one account creates through `delegations.createAccount` a day, counted
  in the platform store (a windowed counter keyed by the account id);
  `429 delegation-too-many-accounts-created` with `Retry-After`; a
  creation refused for a wrong token or a taken email counts.
- **New key `delegation.accountCreation.followRegistrationPolicy`**
  (default `true`): `createAccount` needs an invitation token where
  registration does and is closed while the setup is pending (on the core
  the request reaches and on the core that creates the account); `false`
  restores the previous behaviour. **Security-relevant**: turning it off
  lets any account provision accounts on a closed-registration platform.
- **Platform DB**: the daily counter rows (no account data beyond the
  account id in the key); invitation tokens consumed by a creation are
  recorded like a registration's. Backup rows: not walked (counters are
  short-lived; confirm at the merge whether the platform backup carries
  windowed counters).
The four keys join the `config_keys:` of the rows named in the B.1 walk's
"At release" step 1. Config comments on the branch:
`config/default-config.yml` (`delegation` block), `bin/init.js` appendix,
INSTALL.md (invitation tokens). No response header change beyond
`Retry-After` on the new 429. Released in 2.0.0-rc.99 (tag on
`896d4a86`, 2026-12-04): the keys are in the `config_keys:` of
`iso-27001.A.8.6` and `soc2.CC6.2`. The platform data of `bin/backup.js`
(account rows, external-id namespaces, erasure ledger and, from this
release, the DNS records) holds no windowed counter, so a restored store
starts the daily creation counts again.

**Walked 2026-12-03 for the platform trail retention (open-pryv.io branch
`feat/platform-trail-retention`, not merged at this walk, to ship in
2.0.0-rc.99)**, rows and chips in the Section A entry
`PLATFORM-TRAIL-RETENTION`:
- **New key `audit.platformTrail.retentionDays`** (per core, configuration
  files only; classified core; unknown to the platform configuration store,
  so `/system/admin/platform-config` refuses it `[PTRC3]`). `null` (default)
  keeps the trail; 30 to 36500 days removes older records daily, each
  removal recorded before the cut `[PTRC1]`, `[PTRT2]`..`[PTRT5]`.
  **Security-relevant**: it deletes audit evidence, and keeping it out of
  the administration API is what stops an administrator session from
  shortening the record of its own acts. Cited in prose on
  `iso-27001.A.8.15`, `hipaa-security.164.312(b)`,
  `hipaa-security.164.316(b)(2)(i)`, `gdpr.Art.5`, `gdpr.Art.25`,
  `gdpr.Art.30`; it joins their `config_keys:` at the merge (Section A,
  "At release" step 1). Config comments on the branch:
  `config/default-config.yml`, `bin/init.js` appendix.
- **New key `audit.platformTrail.pruneOnlyExported`** (phase 2, per core,
  files only, `false` by default): no removal past what the recorded exports
  cover `[PTRW1]`..`[PTRW7]`. Cited in prose on `iso-27001.A.8.15` and
  `hipaa-security.164.316(b)(2)(i)`; joins their `config_keys:` at the merge.
- **Shell tool, not config:** `bin/admin.js audit export` (recorded as
  `admin.cli.trail.exported`) and, in phase 2, `bin/admin.js audit prune`
  (recorded as `admin.platformTrail.pruned`, `trigger: 'cli'`).
- **Platform DB:** two expiring keys per core (`trail-prune/<coreId>`, the
  daily window of the pass; `trail-prune-run/<coreId>`, one removal at a time); no account data. **Backup:** unchanged; the
  platform trail is still outside account backups, the export is its
  archive path.
No response header changes. Released in 2.0.0-rc.99 (tag on `896d4a86`,
2026-12-04): both keys are in the rows' `config_keys:` (Section A,
`PLATFORM-TRAIL-RETENTION`, "Applied").

**Walked 2026-12-04 for open-pryv.io 2.0.0-rc.99 (tag on `896d4a86`,
released 2026-12-04): CMC peers and the platform configuration** (rows in
the two B.1 walks of the same date):
- **New key `cmc.trustedPeers`** (default `[]`, checked at boot
  `[PIDVE]`): `[{ host, api }]`, `host` as the peer names itself, `api` its
  URL template with `{username}` once, https (http only with
  `cluster.allowInsecurePeerUrl`). A pin replaces the service-information
  lookup for that host; the endpoint must still be the pin's `[PIDVC]`.
  **Security-relevant**: a pin decides which endpoint speaks for a whole
  peer platform's accounts; there is no switch that turns the check off.
  In the `config_keys:` of `gdpr.Art.7`, `hipaa-security.164.312(d)` and
  `164.312(e)(1)`.
- **`letsEncrypt.atRestKey` checked like the other required secrets**
  (`0c886c39`): with Let's Encrypt on, a published development value or, in
  production, a value shorter than 16 characters refuses the start and is
  listed by `bin/check-config.js` `[CVWS2B]` (`iso-27001.A.8.24`, already
  in its `config_keys:`).
- **New permission `config:security`** (an admin permission, not a config
  key): see the B.1 walk; the owner-only marking of keys is in the
  platform store's schema (no key of this release is marked; 2.0.0-rc.100
  marks twelve and gates the mail templates that carry a one-time secret
  with it: see its walk at the end of Section A).
- **Platform DB:** the configuration history (`platform-config-history/<rev>`,
  the last 100, sensitive values as set with a fingerprint at most), the
  restart revisions (`platform-config-restart-rev`, `core-config-rev/<coreId>`
  boot fields), the cores' `secretFingerprints` and `release` on their rows
  (fingerprints are 8 hex characters of a keyed HMAC, only for strong
  secrets), and for `memberAttribution` the account field `cmcGroup` (on the
  account, not the platform store); no account data in the new platform
  rows. **Backup:** the platform data of `bin/backup.js` carries the
  `dns-record/` rows from this release (B.1 DNS walk, item 5); the
  configuration rows are not in it (the platform configuration has its own
  `bin/platform-config.js export`).
- **Operational:** a rolling restart gives each old worker 10 seconds to
  finish its requests, during which a webhook can be sent twice; the CMC
  retry loop is handed from a replaced worker to its replacement without
  overlap (`8591059b`).
No response header changes.

**Walked 2026-12-15 for the audit chain (open-pryv.io master
`1d18837d`, released in 2.0.0-rc.108, tag on `2c3078a7`, 2026-12-16)**,
rows in the Section A entry `AUDIT-LOG-CHAINING`:
- **New platform-wide keys** (files only; never in the platform store's
  schema, so `/system/admin/platform-config` cannot change them; the same
  value is expected on every core): `audit.chain.active` (`true` by
  default from this release: the shipped default turns the chain on at
  upgrade), `audit.chain.checkpoint.everyRows` (1000, 1 to 100 000 000),
  `audit.chain.checkpoint.everySeconds` (3600, 1 to 31 622 400).
  **Security-relevant**: turning the chain off makes every record written
  meanwhile an `unchained-row` finding in a chained trail, and keeping the
  keys out of the administration API is what stops an administrator
  session from weakening the evidence of its own acts.
- **New per-core keys** (files only, `null` by default):
  `audit.chain.checkpoint.privateKeyFile` (Ed25519 PEM; `null` = hash-only,
  nothing signed), `.keyId` (pins the key's `sha256:` id: the boot refuses
  another key), `.anchorFile`, `.anchorCommand` (argv list, no shell; its
  credentials must come from its own environment or files, never its
  arguments). The boot and `bin/check-config.js` refuse an unreadable or
  non-Ed25519 key, a `keyId` that does not match, an anchor or `keyId`
  without a key file; they warn when the key file or its directory is
  readable or writable by others and when the anchor file's directory is
  missing. The key is never printed.
- All seven are in the `config_keys:` of `hipaa-security.164.312(b)` and
  `iso-27001.A.8.15`; subsets on `164.312(c)(1)`, `164.312(c)(2)`,
  `gdpr.Art.30`, `hipaa-breach.164.414`, `hipaa-privacy.164.528`.
- **Shell tool, not config:** `bin/audit-chain.js verify` (offline,
  read-only: nothing created or changed; on PostgreSQL a role with
  `SELECT` on the four audit tables suffices; exit 0 / 1 / 2),
  `keygen --out <file>` (mode 600, never over a file), `checkpoint
  [--user <id>] [--reanchor]` (signs idle trails; run from cron as the
  server's OS user). `bin/admin.js audit prune` refuses with the class
  and the seq when the range it would remove fails its check.
- **Storage at rest:** three tables beside the audit records in each
  audit store (`audit_chain`, `audit_chain_head`, `audit_checkpoints`;
  SQLite: in each audit file; PostgreSQL: in the schema), about 200 bytes
  per record. New file at rest when configured: the anchor file (one JSON
  line per signed checkpoint: user id, seq, row hash, time, reason, key
  id, signature; no record content). **Platform DB:** unchanged.
- **Backup:** the chain tables are not in backups; each account's entry of
  a run manifest gains `auditChain` (head seq and hash, last checkpoint),
  covered by the run's signature when runs are signed; a restore links
  the records it imports (origin `restore`), records it in
  `account.restored` (`record.auditChain`) and checkpoints the head; the
  platform trail refuses an import. Older backups restore as before.
No response header changes.

**Walked 2026-12-16 for the accounts' trail retention (open-pryv.io
master `f2d1983d`, released in 2.0.0-rc.109, tag on `987a3194`,
2026-12-17)**, rows in the
Section A entry "Accounts' audit trails: opt-in retention":
- **New key `audit.accountTrails.retentionDays`** (per core, configuration
  files only; classified core; unknown to the platform configuration
  store `[ATRC6]`). `null` (default) keeps every account trail; 30 to
  36500 days cuts each trail daily down to the period, each cut recorded
  in the account's trail before anything goes `[ATRC1]`, `[ATRC8]`,
  `[AAPR15]`. Boot and `bin/check-config.js` warnings: under 365 days,
  nothing removable (audit off, or `audit.storage.filter` dropping
  `account.auditPruned`), `audit.chain.active: false`,
  `audit.onUserDelete: keep` `[ATRC2]`..`[ATRC5]`, `[ATRC10]`; boot log
  line `Audit retention: account trails cut at N days` `[ATRC7]`.
  **Security-relevant**: it deletes audit evidence, and keeping it out of
  the administration API is what stops an administrator session from
  shortening the record of its own acts. In the `config_keys:` of
  `hipaa-security.164.312(b)`, `164.316(b)(2)(i)`,
  `hipaa-privacy.164.528`, `iso-27001.A.8.15`, `gdpr.Art.5`, `Art.17`,
  `Art.25`, `Art.30`, `hds.Activity.3.audit`. Config comments:
  `config/default-config.yml`, `bin/init.js` appendix.
- **Shell tools, not config:** `bin/admin.js audit prune-users (--before
  <when> | --days <n>) [--user <id>]... --dry-run | --yes` (never later
  than the retention, 30 days ago with none set; never while the pass
  runs; each cut recorded first, `trigger: 'cli'`; the run recorded as
  `admin.accountTrails.pruned`; with SQLite never opens another OS
  user's audit file) `[AAPU1]`..`[AAPU10]`. `bin/audit-chain.js verify`
  reads account trails from their prune anchor; new flag
  `--no-account-cuts` (finding `unexpected-cut`) `[AAPR14]`; without
  `--pubkey` a planted unsigned cut reads `unsigned-cut` (warning) where
  earlier releases read `seq-gap`.
- **Platform DB:** three expiring keys per core
  (`account-trails-prune/<coreId>`, the daily window;
  `account-trails-prune-run/<coreId>`, one run at a time, shared by the
  pass and the hand command; `account-trails-prune-cursor/<coreId>`,
  where a pass stopped: an account id and the cut-off, kept 7 days). No
  account data beyond that id.
- **Storage at rest:** the audit storage interface's `pruneRange` /
  `pruneThrough` take a seq ceiling (third argument): an operator script
  calling them on accounts' trails without it breaks those trails' chain
  for good (operator notice in the CHANGELOG); with SQLite audit storage
  the files keep their size after a removal (`VACUUM` with the core
  stopped).
- **Backup:** unchanged; the retention does not reach backups, which keep
  what they held; a restored record waits for the records chained before
  it and may stay up to one period longer than its age.
No response header changes.

**Walked 2026-12-16 for the secrets in the platform store (open-pryv.io
master `b8cf7ee0` and `5286d0ed`, released in 2.0.0-rc.109, tag on
`987a3194`, 2026-12-17)**, rows in the Section A
entry "Secrets in the platform store":
- **New key `core.secretsKey`** (per core, configuration files only,
  classified secret; at least 32 characters used as is; generated by
  `bin/init.js` and at the join into `bootstrap-config.yml`, never in a
  bootstrap bundle; the boot and `bin/check-config.js` refuse a short or
  placeholder value or one equal to `auth.keyRoot` or
  `auth.adminAccessKey`) `[PSEC4]`. **Security-relevant**: it seals the
  core's own secrets; a copy shared between cores lets each open the
  other's (`secretsKeySharedWith`, `[PSECH]`, `[MC07D]`). In the
  `config_keys:` of `iso-27001.A.8.24`, `A.5.17`, `A.8.9`,
  `hipaa-security.164.312(a)(2)(iv)`, `gdpr.Art.32`, `soc2.CC6.1`.
- **New key `platform.configStore.secrets`** (per core, files only,
  default `true`; `false`: no secret row applied, cached or written
  through the core, `403 platform-config-secrets-off`; any other value
  reported and treated as `false`) `[PSEC9]`, `[PSRW5]`, `[PSBK2]`. In
  the `config_keys:` of `iso-27001.A.8.24`, `A.5.17`, `A.8.9`, `A.8.2`,
  `hipaa-security.164.312(a)(2)(iv)`.
- **New store keys**: per core, `services.email.smtp.host`, `.port`,
  `.secure`, `services.email.url` (owner only, second factor, live) and
  the secrets `services.email.smtp.auth`, `services.email.key` (bound to
  those); platform-wide with a per-core override, the secret
  `services.mfa.methods.sms.endpoints`; platform-wide, the SMS settings
  `services.mfa.defaultMethod`, `services.mfa.methods.sms.active`,
  `.mode`, `.contentKeys`, `.codeLength`, `.codeTtlSeconds`,
  `.sendLimits.*` (owner only, second factor, floors for those with an
  order). `NEVER_IN_STORE`: the closed list of keys that never enter the
  store (what opens it, database credentials, key roots, at-rest and
  ledger keys, core-to-core and file-token keys, state keys, settings
  that run code or name a path) `[PLCS5]`. The `gitops` lockdown profile
  lists the new platform keys.
- **Platform DB:** no new row kind: secret rows are platform
  configuration rows whose value is a sealed object; each core's
  core-info row gains `secretsKey` (boolean) and `secretsKeyCheck` (8 hex
  characters, never the key).
- **Files at rest:** the boot cache holds secrets as their sealed object
  and is signed from the key root (`[PCB21]`, `[PSBK1]`);
  `bin/platform-config.js export` writes sealed values (`--no-secrets`
  leaves them out) `[PSCL2]`.
- **Logs:** the boiler redaction adds `secretskey`, `keyroot`, `pass`; a
  scope reload logs key names only `[PSRW6]`.
- **Backup:** `bin/backup.js` unchanged (no configuration row); keep
  `auth.keyRoot` and each `core.secretsKey` with the configuration
  export.
No response header changes.

**Walked 2026-12-21 for the secrets in the platform store, second part
(open-pryv.io master `784cb817`, released in 2.0.0-rc.110)**, rows in the Section A entry "Secrets in the
platform store, second part":
- **New per-core store keys** `sso.enabled`, `sso.landingPageURL`,
  `sso.callbackBaseURL` and the secret `sso.providers` (owner only,
  second factor, `appliesAt: restart`, `early`: applied through the boot
  cache, `notApplied` without one; at most 10 providers, issuer an https
  URL without user information, the row replacing the files' providers
  whole) `[PSSO1]`. `sso.stateKey` stays files only. **Security-relevant**:
  a client secret is sealed with its issuer and never sent to another
  `[PSSO2]`. In the `config_keys:` of `iso-27001.A.8.9` (all four),
  `A.5.17`, `A.8.2`, `hipaa-security.164.312(a)(2)(iv)` (`sso.providers`).
- **`observability.otlp.headers`** leaves the secret group of
  `NOT_IN_STORE` for the own-row group: the headers keep their own
  platform row, now sealed with the endpoint they were entered for (v2
  envelope, context `observability:otlp-headers:v2`) `[PSOH1]`. In the
  `config_keys:` of `iso-27001.A.8.9`, `A.5.17`,
  `hipaa-security.164.312(a)(2)(iv)`.
- **Platform DB:** no new row kind; the headers row changes form (an
  earlier release cannot open the new one and sends no header).
- **Files at rest:** the boot cache holds the sealed sign-in providers
  as it holds the other secrets `[PSBK4]`.
- **Shell tools:** `bin/platform-config.js secrets rekey
  --old-root-file`, `core secrets rekey --old-key-file` (key file mode
  checked, never printed, exit codes 0 / 1 / 2) `[PSRK3]`;
  `bin/observability.js show` prints no header name `[PSOH4]`.
- **Backup:** unchanged; a restore onto other keys can be sealed again
  from the former key.
No response header changes.

**Walked 2026-12-21 for the shared-access exchange, bound client
credentials and relationship reach (open-pryv.io master, the release after
2.0.0-rc.110, not yet released)**, rows in the Section A entry of the same
name:
- **New configuration keys** `cmc.reach.*`: `enabled` (`false`),
  `sameCoreOnly` (`true`), `minTtl` / `defaultTtl` / `maxTtl` (60 / 300 /
  7200 s), `ratePerMinute`, `mintBurst`, `askRatePerMinute`, `askBurst` (per
  principal), `inFlightWaitMs` (5000); YAML only in that release (not in the
  platform store), all listed in `default-config.yml`. **Security-relevant**:
  `enabled` opens a cross-account read path, `sameCoreOnly` off opens it
  across cores, and every core of a platform must run the release before
  `enabled` is set on any. In the `config_keys:` of
  `hipaa-security.164.312(a)(1)` (`enabled`, `sameCoreOnly`, `maxTtl`),
  `iso-27001.A.5.15`, `gdpr.Art.7` (`enabled`), `gdpr.Art.25` (`enabled`,
  `sameCoreOnly`).
- **Platform DB:** a new row kind `oauth-client-binding/<clientId>` (the
  bound account's user id and core); the revoke tombstone of a bound client
  is kept while the binding lives. The launch burns of 2.0.0-rc.110 live in
  their own keyspace too (no new configuration key).
- **Registry rows:** new fields `canExchangeAccess`, `accessExchangeTTL`,
  `accountBinding`, `relationshipReach` in `allowFeatures`, all vetted.
- **Account storage:** the reach key and ledger records live in the hidden
  members stream (`:_cmc:_internal:members`), carried by a core's backup and
  not by an API export.
No response header changes.

**Walked 2026-12-22 for the OpenID Connect signing keys and the OAuth
extension's options (open-pryv.io 2.0.0-rc.111)**, rows in the Section A
entry "OpenID Connect signing keys: one sealed platform row, rotated by the
core":
- **`oauth.signingKeys` enters the platform store** (it was in the "never in
  the store" list of the Section A entry "The services settings in the
  platform store", 2.0.0-rc.103): a platform secret, scope
  platform, a closed list of 1 to 4 `{ kid, privateKeyPem, createdAt,
  signingSince?, signedUntil? }` (no file path in a stored list), owner only
  with a recent second factor, capability `oauthClients`, read at each use
  (`live`); changed only by its acts, the generic `PUT` refused `[PSSK10]`,
  `[PSSK4]`. **Security-relevant**: the first stored key turns OpenID Connect
  on on every core that applies the row; the key root opens the private keys.
  In the `config_keys:` of `iso-27001.A.8.24`, `A.8.9`, `A.8.2`,
  `hipaa-security.164.312(a)(2)(iv)` (already on `iso-27001.A.5.16`,
  `A.5.17`, `soc2.CC6.1`, `hipaa-security.164.312(d)`).
- **`oauth.extensionOptions` enters the platform store** (same list): a
  platform secret, write-only, plain JSON of at most 16 KiB and 8 levels, no
  `__proto__` / `constructor` / `prototype` member, no `:` in a member name,
  `early` (applied at the next start of the workers through the boot cache)
  `[PSXO1]`. In the `config_keys:` of `iso-27001.A.8.24`, `A.5.17`, `A.8.9`,
  `A.8.2`, `hipaa-security.164.312(a)(2)(iv)`.
- **Platform DB:** no new row kind (both are platform configuration rows
  whose value is a sealed object); the core-info row gains `features`.
- **Files at rest:** the boot cache holds both rows sealed `[PSSK6]`.
- **Lockdown:** the `gitops` profile lists both keys read-only.
- **Backup:** unchanged; both travel sealed in the configuration export and
  are sealed again by `secrets rekey` at a change of the key root.
No response header changes.

**Walked 2026-12-23 for open-pryv.io 2.0.0-rc.112** (tag on `5ab0a1de`), rows
in the Section A entry "`auth.keyRoot` mandatory, the TOTP secrets moved to a
key of their own, ...":
- **`auth.keyRoot` mandatory** (BREAKING): a core without it exits 1 at start;
  `bin/check-config.js` reports an error, the `key-root` setup check is
  `blocking`; the tools that check the root refuse to run (`bin/keys.js
  status` excepted). No new key.
- **New configuration key `services.mfa.methods.totp.secretsKeyPrevious`**
  (secret, YAML only, platform-wide, empty by default, fingerprinted like
  `secretsKey`; refused without `secretsKey`, equal to it, or not 32 bytes).
  **Security-relevant**: a core refuses to start when its TOTP key changed
  without the former value here, or when it is removed before the re-key of
  that core is recorded done. In the `config_keys:` of `iso-27001.A.8.24`,
  `A.5.17`, `hipaa-security.164.312(a)(2)(iv)`, `164.312(d)`.
- **New configuration key `accesses.childClip`** (`off` | `enforce`, per core,
  `off` by default in this release, planned `enforce`; a per-core row of the
  platform store can only set `enforce`, read at each call; any other value
  counts as `enforce` and is warned about). **Security-relevant**: `enforce`
  limits every shared access an app access manages. In the `config_keys:` of
  `iso-27001.A.8.3`, `hipaa-security.164.312(a)(1)`, `soc2.CC6.3`.
- **New configuration key `cmc.reach.maxLivePerGrant`** (32, YAML only, read at
  each create; a positive integer, anything else the default). In the
  `config_keys:` of `hipaa-security.164.312(a)(1)`.
- **Platform DB:** new row kind `key-root/envelopes/<core id>` (the TOTP key's
  check value at the last start and the re-key state), written by core starts
  (insert-if-absent or compare-and-set) and `bin/keys.js rekey-envelopes` only.
  `accesses.deletionRecords.retentionDays`: the purge keeps the deletion record
  of an access a live shared access names as its managing access.
- **Account storage:** the reach ledger record gains two optional fields
  (`storedDigest`, `boundDigest`).
- **Backup:** `bin/backup.js --restore` with `secretsKeyPrevious` set seals a
  TOTP secret found under the previous key under the key in effect.
Response headers: the previews server now sends the `WWW-Authenticate`
challenge it lacked when refusing an audience-bound session (as the API
already did); nothing else.

**Walked 2026-12-28 for open-pryv.io 2.0.0-rc.113** (tag on `97c7b903`), rows
in the Section A entry "A core starts on its boot cache while the platform
store does not answer, ...":
- **New configuration key `platform.configStore.startWithoutStore`** (per
  core, files only, boolean, default `true`; a value that is not a boolean
  stops the boot; governs the master's start only). **Security-relevant**:
  `true` lets a core serve before its key root is checked (bounded by the
  mark of a checked start under the same key settings, exit 1 on a mismatch
  once the store answers); `false` keeps the fail-closed start. In the
  `config_keys:` of `iso-27001.A.8.14`, `A.8.9`, `A.8.24`,
  `hipaa-security.164.308(a)(7)(ii)(C)`, `gdpr.Art.32`.
  `storages.engines.rqlite.readyTimeoutMs` (existing) now also bounds the
  wait before such a start: named in the `config_keys:` of A.8.14 and
  164.308(a)(7)(ii)(C).
- **Files at rest:** the boot cache gains `checked` (release, key posture:
  an HMAC under a root-derived key of the key settings), covered by its
  `mac`; written after a start whose key-root check matched, removed when
  the check refuses a start; a store holding no configuration row gives a
  file with no value at revision 0 (it was removed). An earlier release
  ignores the mark and drops it at its next write.
- **Platform DB:** no new row kind; a master started on its boot cache
  writes nothing to the store until its key-root verdict.
- **Warnings, nothing refused:** rqlite platform database without
  `storages.engines.rqlite.auth.password`, and a multi-core node on
  `cluster.peerAuth: adminKey` (boot, `bin/check-config.js`, setup check
  `cluster-credentials`).
- **Configuration history:** values masked at read by the key's current
  definition; the stored entries unchanged (a value recorded in clear
  before its key became sensitive stays in the store and its backups).
- **Backup:** unchanged. Do not start a core restored from an older copy
  while the store does not answer (`INSTALL.md`).
No response header changes.

**Walked 2026-12-28 for open-pryv.io 2.0.0-rc.114** (tag on `8a3c96cfd`,
released 2026-12-29; walked on master `6af378051`), rows in the Section A
entry "Join by certificate request, node certificates renewed by each core,
`remove-core`, the at-rest key rotated, rqlite 10.11.1, background
passes":
- **New configuration keys.** `cluster.ca.nodeCertDays` (CA holder, files,
  default **30**; node certificates lived 365 days before; a whole number 1 to 3650, checked at
  boot and by `bin/check-config.js`; **security-relevant**: the lifetime
  of a node certificate, and so how long a removed core keeps a valid
  Raft identity) and `cluster.ca.url` (per core, default `null`, written
  into `bootstrap-config.yml` at a join by certificate request: where the
  core renews). `letsEncrypt.atRestKeyPrevious` (SECRET, files only,
  never in the platform store, base64 of 32 bytes, other than
  `letsEncrypt.atRestKey`; fingerprinted in `secretFingerprints`; sent to
  a joining core with the platform secrets). In the `config_keys:` of
  `iso-27001.A.8.20`, `A.8.24`, `A.8.14`,
  `hipaa-security.164.308(a)(7)(ii)(B)`, `164.312(e)(1)`.
- **Files at rest:** the CA holder's node certificate ledger
  `node-certs.json` (beside `cluster.tokens.path`, 0600: per core id the
  certificates signed, fingerprints, serials, ends of validity, the deny
  mark of a removed core); each core's `renewals.json` in its TLS
  directory (its key generated here, its certificate fingerprints). Back
  both up with the CA directory (the ledger) or the core's configuration.
- **Bootstrap bundle version 8**: a request ticket, no platform secret and
  no node key (BREAKING: a core of an earlier release refuses it).
- **Platform DB:** each core-info row gains `nodeCertNotAfter`, `caHolder`,
  `caUrl`; no new row kind. The Let's Encrypt rows may be rewritten under
  the key in effect by the `certRenewer` core.
- **Background passes:** the auto-deletion sweep reads in batches and skips
  accounts with nothing due (deletion timing unchanged); the storage-size
  job records the end of each complete pass per core as an expiring
  platform-store entry (`storage-used-last-pass:<core id>`), so a restart
  within the interval runs no pass. No new configuration key, no schema
  change.
- **Backup:** unchanged (the account backup). Response headers: `429`
  answers of the join and renewal routes carry `Retry-After`.

**Walked 2026-12-30 for the event deletion records retention** (the
open-pryv.io release after 2.0.0-rc.114, not released at this walk; merged
on master `156711c68`). One new config key; no new response header. No tier
shift, no `planned:` chips involved.
- **`versioning.deletionRecords.retentionDays`** (default 0 = event deletion
  records kept until the account is deleted, as before; a whole number of
  days, at most 36500, anything else refuses the boot). Above 0, a pass once
  a day on each core, in the worker of the account auto-deletion sweep and
  after a sweep pass (at most 100,000 records a pass, the rest at the next
  sweep pass), removes the records deleted more than that many days ago,
  with the event's earlier versions and the files a record still holds
  (`keep-everything`); accounts under erasure are left out; only the local
  store is purged. **Platform DB:** a data policy row next to
  `versioning.deletionMode` (owner only, `config:security`, recent second
  factor, read at each pass) is lengthen-only: a write that would shorten it
  on the core it goes through is refused (409 `platform-config-lengthen-only`,
  `bin/platform-config.js set` too unless `--force`), and a core whose files
  keep the records longer does not load it. **Interactions:** a sync client
  with an older `modifiedSince` misses those deletions (and an offline retry
  of an old `events.create` with its own id re-creates the event); the audit
  trail of the deletions is untouched; **backup:** a backup restored after a
  pass brings its records back, the next pass removes them; series points
  whose drop failed at `events.delete` are not dropped (residual); the CMC
  relationship record is still found when a deletion record at a lower id
  was removed `[RLRCE]`. Tests: api-server `[EDPG]` (`[EDP1]` to `[EDP10]`),
  business `[EDRP]` (`[EDR1]` to `[EDR6]`), `[PDX8B]`.
  - `gdpr.Art.5` (§1(e)): a sixth built-in purge paragraph; `config_keys`;
    tests `EDP1`, `EDP2`, `EDP6`, `PDX8B`. `reviewed_at` left unchanged.
  - `gdpr.Art.25`: "Still in your hands" retention bullet; `config_keys`;
    tests `EDP1`, `EDP2`.
  - `iso-27001.A.8.10`: new "Deletion records of events" paragraph;
    `config_keys`; tests `EDP1`, `EDP2`, `EDP5`, `EDP6`, `EDP9`, `EDP10`,
    `PDX8B`.
  - `iso-27701.A.7.4.5`: the one per-record trace purged on request;
    `config_keys`; tests `EDP1`, `EDP2`.
  - `soc2.P4.2`: new paragraph (state the period, apps resync past it);
    `config_keys`; tests `EDP1`, `EDP2`.
  - `pipeda.Principle.4.5`: one sentence; `config_keys`; tests `EDP1`,
    `EDP2`.
  - `hipaa-security.164.316(b)(2)(i)`: new "Event deletion records"
    paragraph (a `keep-everything` history kept as documentation shortens
    with the period); `config_keys`; tests `EDP2`, `PDX8B`.
  - `hds.Activity.6`: overview sentence; `config_keys`.
  - Context notes: `context/data-retention-operator-owned.md` (background
    loops list), `context/event-history.md` ("How long the tombstone
    stays").
  - Walked without change: `gdpr.Art.17` and `soc2.P4.3` (they claim
    nothing about the record a deleted event leaves; the erasure of an
    account removes it as before), `iso-27001.A.8.15`,
    `hipaa-security.164.312(b)` (audit rows untouched), the backup rows of
    B.11 (the restore behaviour is the one recorded above, no backup format
    change), `context/account-backup-coverage.md`.

**Walked 2026-12-30 for the event deletion records retention follow-ups**
(open-pryv.io `5d608d531`, branch `fix/deletion-retention-followups`, being
merged to master at this walk; same release as the walk above, after
2.0.0-rc.114, not released). No tier shift, no `planned:` chips involved.
- **Platform trail record of a pass:** a pass that removed records writes
  `admin.eventDeletionRecords.pruned` (declared in
  `components/audit/src/apiMethods/adminAudit.ts`, platform trail only,
  listed in `withoutUser`), subject `system`, after the removals: the
  retention in days and counts only (records, version rows, accounts,
  accounts failed, `capped`), no account nor event id. A pass that removed
  nothing writes none; not written with the audit off; a record not written
  is a warning, never a failure of the pass. `GET /system/admin/audit` and
  `bin/admin.js audit` list it. Tests `[EDP12]` (through the real platform
  trail), `[AUG8]` (the act listed).
- **Same commit, evidence for the rows above:** SQLite opens a user's
  database only when its file is there, so an account erased between a
  check and the open gets no events file again `[EDP11]`; `capped` is true
  only when a record past the retention is left at the pass limit
  `[EDP13]`, `[EDR7]`; the sweep chain removes a due record `[EDP7]`
  (behavioural); `bin/platform-config.js set` refuses a value shorter than
  the core's files unless `--force` `[PDX8C]`.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| iso-27001 | A.8.15 | new paragraph "Event deletion records retention" (the record, its content, a report after the removals rather than a gate, audit off, listing); config key `versioning.deletionRecords.retentionDays` | `EDP12` |
| iso-27001 | A.8.10 | deletion records paragraph: sweep chain, CLI lengthen-only refusal, the trail record, cap boundary, SQLite erased account | `EDP7`, `EDP11`, `EDP12`, `EDP13`, `EDR7`, `PDX8C` |
| hipaa-security | 164.312(b) | platform trail paragraph: the new act after the rc.114 acts; config key `versioning.deletionRecords.retentionDays` | `EDP12` |
| hipaa-security | 164.316(b)(2)(i) | "Event deletion records": each pass recorded in the platform trail; CLI refusal | `EDP12`, `PDX8C` |
| gdpr | Art.5 | §1(e) sixth purge: the trail record as Art.5 §2 evidence | `EDP12` |
| gdpr | Art.25 | retention bullet: the trail record | `EDP12` |
| iso-27701 | A.7.4.5 | detail: the trail record, no principal's account | `EDP12` |
| soc2 | P4.2 | detail: the trail record as evidence of operation | `EDP12` |
| pipeda | Principle.4.5 | detail: the trail record | `EDP12` |
| hds | Activity.6 | overview: the trail record; `tests:` added | `EDP12` |

Also updated: `context/data-retention-operator-owned.md` (background loops
list), `context/event-history.md` ("How long the tombstone stays").

Walked without change: `gdpr.Art.30` (the platform trail entry names its
data subjects as administrators and accounts acted on; the new record holds
neither), `gdpr.Art.5` §2 bullet and `soc2.CC7.2` (no list of trail acts),
`docs/pryv-primitives.md` (the platform trail bullet lists the trail's own
retention record only, not the other passes' reports).

Section B:
- **B.1** (API methods): no new API method, route or error id. One new
  audit method id: `admin.eventDeletionRecords.pruned` (platform trail,
  group `admin-acts`, written by the server).
- **B.3, B.4**: none (no new engine, no new primitive).
- **B.2, B.5 to B.10**: none.

**Walked 2026-12-31 for the Let's Encrypt exposure tooling** (open-pryv.io
branch `fix/acme-exposure-tooling`, head `e60ac13d3`, being merged to
master at this walk; same release, after 2.0.0-rc.114, not released). No
tier shift, no `planned:` chips involved.
- **Revocation and account deactivation:** `bin/certificates.js retire
  --account <url> --yes` deactivates the named ACME accounts of the
  platform store's account row, each at its directory (RFC 8555, section
  7.3.6; a bare `--account` with `--yes`, or a URL not in the row, is
  refused); `retire --certificates <folder> --yes` revokes the former
  certificates set aside, reason `keyCompromise`, each request signed
  with the certificate's own key, and refuses (nothing done) a
  certificate stored as live, served by this core (`letsEncrypt.tlsDir`,
  `http.ssl.certFile`), whose hostname has no served file, or whose names
  have no certificate row yet; an expired one is left out. Without
  `--yes` both print the plan and exit 2; a CA refusal is reported and
  the other acts done (exit 1). Code: `bin/certificates.js`,
  `components/business/src/acme/AcmeClient.ts` (`deactivateAccount`,
  `revokeCertificate`), `components/business/src/acme/formerCertificates.ts`.
- **Platform trail:** two new audit method ids in
  `components/audit/src/apiMethods/adminOps.ts` (`CLI_ACTS`):
  `admin.cli.certificates.revoke` (reason, directory, per certificate its
  serial, names, end of validity, outcome) and
  `admin.cli.certificates.deactivate` (per account its directory, URL,
  outcome), never a key; the tool is refused before any act when it
  cannot write the record, and exits 3 when a record after an act was not
  written (the refusal path has no test of its own at this walk; code
  `bin/certificates.js`).
- **Narrower drops and status:** `drop --yes --hostname <name>` (one
  certificate row), `drop --yes --account-only` (the account row alone,
  the certificate rows kept); `status` prints each stored account URL and
  the fingerprints of the two at-rest keys.
- **Fingerprints on decoded bytes:** `letsEncrypt.atRestKey`,
  `letsEncrypt.atRestKeyPrevious` and `accountErasure.ledger.hmacKey` in
  `secretFingerprints` (`GET /system/admin/cores`, the portal's drift
  view, `status`); a core of an earlier release shows another value for
  the same key until every core is upgraded.
- **CAA guard:** `dns-caa-blocks-certificates` (`POST
  /system/admin/dns/records`, `/reg/records`) judges RFC 8657
  `accounturi` pins against the stored account of the directory in use
  (no stored account: the CA name alone, as before); the 409 `data` names
  `pinned` and `accounts`.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| iso-27001 | A.8.24 | rc.114 paragraph corrected (no longer "no command revokes"); new paragraph "After an exposure of the keys": retire, refusals, narrower drops, status, fingerprints on decoded bytes, what stays yours | `CRTV1`..`CRTV7`, `CRTC7`..`CRTC9`, `ACFC1`..`ACFC6`, `ACMK4`, `ACMK5`, `PLCF5` |
| iso-27001 | A.8.15 | new paragraph "Former certificates revoked, ACME accounts deactivated": the two acts, refused without the record, exit 3 | `CRTV1`, `CRTV4`, `CRTV5` |
| iso-27001 | A.8.20 | new paragraph "CAA records pinning the platform's ACME account": the guard on `accounturi`, the recipe, what stays yours | `CAAP1`..`CAAP3`, `DNSZ19`, `DNCA1` |
| iso-27001 | A.8.2 | `dns:zone` guard sentence: the pins judged | `DNSZ19` |
| iso-27001 | A.8.9 | "Files report and secret drift": fingerprints of the two at-rest keys and the ledger key on decoded bytes, mixed-release note | `PLCF5`, `PLCF6` |
| hipaa-security | 164.312(b) | platform trail paragraph: the two acts after the rc.115 retention record | `CRTV5` |
| hipaa-security | 164.308(a)(7)(ii)(B) | rebuild paragraph: `drop --account-only`, `retire` after an exposure | `CRTC8`, `CRTV1`, `CRTV4` |

Also updated: `docs/pryv-primitives.md` (`encryption-at-rest-secrets`: a
bullet on the revocation and deactivation; "DNS zone": the CAA pins).

Walked without change: `hipaa-security.164.312(e)(1)` and
`164.312(a)(2)(iv)`, `hds.Activity.3.cryptography` (they cite `letsEncrypt.atRestKey` as a
setting held in the core's files; unchanged), `iso-27001.A.5.17` (the
cluster credentials' boot-line fingerprints, not `secretFingerprints`),
`hipaa-security.164.308(a)(8)` (the configuration digest, not the
fingerprint values), `gdpr.Art.30` (the new records name no data subject).

Section B:
- **B.1** (API methods): no new API method or route. Two new audit method
  ids: `admin.cli.certificates.revoke`, `admin.cli.certificates.deactivate`
  (platform trail, written by the CLI). One changed behaviour of an
  existing route's guard: `dns-caa-blocks-certificates` on `POST
  /system/admin/dns/records` and `/reg/records` judges `accounturi` pins
  (same error id and status, `data.pinned` and `data.accounts` added).
- **B.11** (security-relevant config, platform DB, backup): no new config
  key; the fingerprints of three existing secrets change value (decoded
  bytes); the account rows unchanged (`accountUrl` read from their public
  part); no backup change.
- **B.3, B.4**: none (no new engine, no new primitive).
- **B.2, B.5 to B.10**: none.

**Walked 2026-12-31 for the CMC ids a caller can compute** (open-pryv.io
2.0.0-rc.115, not released: master `e13dbcea8`, `f9f9db295`, `49fdc3978`,
`246f702fa`, `d8df3fdac`, not walked until now, then branch
`fix/cmc-deletions-wholestore`, head `cd3c4399e`, commit `8da0815d8`,
being merged to master at this walk; same release, after 2.0.0-rc.114).
No tier shift, no `planned:` chips involved.
- **By-id answers:** the CMC relationship record (`consent/relationship-cmc`,
  id `cmcrl_` + a digest of the scope stream and the counterparty)
  answers `404 unknown-resource` to an access that cannot read it on every
  call naming an event by id (`events.getOne`, `.update`, `.delete`,
  `.deleteAttachment`, attachment download, preview, HF series reads and
  writes), exactly as an id that holds nothing (was `403 forbidden`);
  random ids keep `403` `[CPI1]`..`[CPI4]`, `[HFX4]`, `[PVX4]`.
- **Channel streams** (`<scope>:chats:<counterparty-slug>`,
  `<scope>:collectors:<counterparty-slug>`, their parents): answered as an
  absent stream to an access that cannot read them (`400
  unknown-referenced-resource` / `404 unknown-resource`; a `create-only`
  lister keeps `403`) `[CPS1]`..`[CPS5]`.
- **Relationship access names** (`cmc-back-channel-*`,
  `cmc:<x>:<y>@<z>`, `cmc-member:<x>:<y>@<z>`): refused on their shape for
  every token, whether such an access exists or not (`400
  invalid-operation`, `data.id` `cmc-reserved-access-name`), in
  `accesses.create`, `accesses.update`, an accept's `content.accessName`
  and `POST /reg/access` `cmcInvites[].accessName` `[CPN1]`..`[CPN3]`,
  `[HA3R]`.
- **Deletion records** (the refinement of `8da0815d8`): a deletion record
  at a computable id (a relationship record) is given to the personal
  token, and to an access reading the whole store only when it reads
  `:_cmc:apps`; any other access gets `404 unknown-resource` and no entry
  in the deletions listing (`events.get` with `modifiedSince` and
  `includeDeletions`); the deletion records of the plugin's hidden events
  (ledgers, keys) go to the personal token only. Between `f9f9db295` and
  `8da0815d8` only the personal token got them; before `f9f9db295` every
  access reading the whole store did. Code:
  `components/business/src/accesses/computableEventIds.ts`
  (`computableEventHomeStreamId`),
  `components/api-server/src/methods/streams/ReadableDeletionsStream.ts`
  `[CPI5]`, `[DLS8]`.

| Scope | Ref | What changed | Tests added |
|---|---|---|---|
| iso-27001 | A.8.3 | new paragraph "Ids a caller can compute" (by-id answers, channel streams, access names, deletion records, what stays yours); hidden regions sentence: the CMC ledgers' and keys' deletion records to the personal token only | `CPI1`..`CPI5`, `HFX4`, `PVX4`, `CPS1`..`CPS5`, `CPN1`..`CPN3`, `HA3R`, `DLS8` |
| hipaa-security | 164.312(a)(1) | new paragraph "Ids a caller can compute" | `CPI1`, `CPI2`, `CPI4`, `CPI5`, `CPS2`, `CPN1`, `DLS8` |

Also updated: `context/cmc-consent-primitives.md` ("The relationship
record": its computable id, the by-id answer, who gets its deletion
record).

Walked without change: `context/code-security-review-2026.md` (the
"deletion records only for an access reading the whole store" line
records the rc.50 change, still true for random ids), the `gdpr.Art.7`
relationship record paragraphs (they describe what the record holds and
who reads it live; unchanged), `docs/pryv-primitives.md` (the
CMC primitive lists no answer codes), `context/event-history.md` (the
deletion records' content and retention, not who gets them).

Section B:
- **B.1** (API methods): no new API method or route. One new error data
  id: `cmc-reserved-access-name` (under `invalid-operation`). Changed status
  codes on existing methods (BREAKING for some clients): `403 forbidden`
  becomes `404 unknown-resource` or `400 unknown-referenced-resource` at
  the computable ids, and the deletion records at those ids are withheld
  from accesses that could not read the record live.
- **B.3, B.4**: none (no new engine, no new primitive).
- **B.2, B.5 to B.11**: none.

## Section C: Maintenance reminders

- **Quarterly review**: run a full pass of authored rows and check
  that `pryv_primitives` + `tests:` + `config_keys:` references still
  resolve. The validator catches most stale references at CI time;
  this pass catches semantic drift (e.g., a primitive whose meaning
  evolved).
- **At each gap-probing sweep close**: full review of this file
  against the current matrix state, confirm every Section A entry
  is still accurate + every shipped item has been removed.
- **At each new gap-probing Q close** (an implementer-perspective
  question answered against the matrix): if the Q produced a new
  backlog slug, add a Section A entry alongside the proposal mirror
  + planned chips.

### Temporary "Known gap" clauses (remove when the fix ships)

Clauses that disclose a shipped behaviour expected to change with a
fix. Each one must be removed (or rewritten as the fixed behaviour,
with the release name and test codes) in the walk of the release that
ships the fix.

| Added | Where | Gap | Remove when |
|---|---|---|---|
| (none open) | | | |

Discharged: the 2026-11-17 clause on at-rest envelopes read in the
authenticated version 2 but still written in version 1 (TLS and ACME
keys, authenticator secrets, observability credentials, transfer
identities; open-pryv.io 2.0.0-rc.86 to rc.89; in the
`encryption-at-rest-secrets` primitive ("Envelope versions"),
`iso-27001.A.8.24` detail and `hipaa-security.164.312(a)(2)(iv)`
technical). The write switch ships in 2.0.0-rc.90 (tag `44a849db`,
2026-11-26; merged on master `e74e7721`, B.11 walk of 2026-11-19); each
place was rewritten on 2026-11-26 as the written behaviour, naming the
release and `[AREV3]`, with the upgrade contract: every core of a
platform must run 2.0.0-rc.86 or later before 2.0.0-rc.90 is deployed on
any of them.

Discharged: the 2026-11-09 clause on `oauth.audienceBoundSessions`
defaulting to `false` (open-pryv.io 2.0.0-rc.73 to rc.81; in
`hipaa-security.164.312(a)(1)`, `iso-27001.A.5.15`, `gdpr.Art.32` and
B.9), rewritten as the default in 2.0.0-rc.82 `[OTXE02]` (2026-11-12).

Discharged: the 2026-10-26 clause on external ids missing from the
per-user backup (observed on open-pryv.io 2.0.0-rc.58 and rc.59; in
`iso-27001.A.8.13`, the `external-id-index` and `backup-restore`
primitives and `context/operator-backup-coverage.md`). Fixed in
2.0.0-rc.60 (`f3db0564`); each place now names that release as the fix
and keeps the gap for rc.58 and rc.59 only, citing `[XIDB2]`..`[XIDB4]`,
`[XIDBK1]`, `[XIDBK2]` (re-walk recorded under B.1, 2026-10-26).

Discharged: the 2026-10-14 clause on CMC withdrawal of delegable grants
(derived accesses surviving every teardown path but `accesses.delete`,
observed on open-pryv.io 2.0.0-rc.51; in `gdpr.Art.7`,
`hipaa-security.164.312(a)(1)`, `context/workforce-access-patterns.md`
Pattern 2 and `context/cmc-consent-primitives.md`). Fixed in 2.0.0-rc.52
(`96af58ad`); each clause was rewritten on 2026-10-15 as the fixed
behaviour, naming the release, `[MAAC]`, `[CMCHS-APPGRANT]`, `[GA24]` and
`bin/access-scope-audit.js` for accesses an earlier withdrawal left behind
(walk recorded under `GROUP-ACCOUNTS-CMC` in Section A).
