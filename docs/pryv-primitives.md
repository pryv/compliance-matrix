# Pryv primitives: compliance-relevant building blocks

The matrix's coverage claims rely on these primitives. Each is cited from
requirement rows via `pryv_primitives: [<id>, ...]` in the scope YAML.

When a primitive's semantics change in `open-pryv.io`, update this file +
re-verify the citing rows.

## Primitive catalogue

### `access`

A grant of permission to act on a user's data.

- **Types**: `personal` (owner), `app` (third-party app), `shared` (peer).
- **Versioned**: `app` + `shared` accesses are immutable per version.
  `accesses.update` writes a full snapshot of the prior head into history,
  bumps `serial`, applies changes to head. Wire-format `id` is the bare
  `cuid` until first update, then `"<cuid>:<serial>"`. See
  [`../context/access-versioning.md`](../context/access-versioning.md).
- **Carries**: `permissions[]` (per-stream + level), `clientData` (free-form
  metadata), `name`, expiry, telemetry counters (returned to the account
  owner as `usage`, approximate lifetime call counts per method, since
  open-pryv.io 2.0.0-rc.84 `[AUG1]`, `[AUG3]`), an `integrity` checksum
  (verifiable on the returned form also after an update since 2.0.0-rc.84
  `[AIWF]`; `usage` is not part of it).
- **Stored form of the token** (open-pryv.io 2.0.0-rc.92): up to
  2.0.0-rc.91 access tokens and personal session ids are stored in
  clear; from 2.0.0-rc.92, as a keyed hash (HMAC-SHA256, the lookup
  key) plus an AES-256-GCM encrypted copy, keys from
  `auth.accessTokensKey`, else derived from `auth.adminAccessKey` (from
  open-pryv.io 2.0.0-rc.108, from
  `auth.keyRoot` when it is set, see `encryption-at-rest-secrets`);
  `accesses.get` still returns the token. The `integrity` checksum
  covers the token; in the same release it is sealed
  at rest the same way (the returned value is unchanged), audit records
  of access creations carry the key only, and deleted accesses and
  their earlier versions keep no token, so a dump no longer lets a
  low-entropy chosen token be tested offline. Backups written by
  `bin/backup.js` keep tokens in clear. Operator tool
  `bin/access-tokens.js` (`status`, `rekey`, `unprotect`). See
  `iso-27001.A.8.5`.
- **Server-only peer endpoints** (open-pryv.io 2.0.0-rc.94): on a
  cross-account (CMC) relationship access, the URLs the core calls the
  other account with, token included, are a sealed server-only property
  (`peerEndpoints`), bound to the account and the access row that holds
  it (a value copied onto another access does not open there), never
  returned by any API and not covered by the `integrity` checksum;
  `clientData.cmc` names those endpoints without their token. See
  `iso-27001.A.8.5`.
- **Compliance role**: the access IS the durable, versioned consent /
  authorization contract. `clientData` can carry the consent text shown +
  the lawful-basis + the purposes + retention metadata. Permissions enforce
  the scope technically.

### `randomAlias`

A routable, platform-unique de-identifying name substituted for the username.

- **Set at**: `accesses.create` with `randomAlias: true`, mints an
  `r-XXXXXXXX` alias (random by construction, no PHI/PII encoded) reserved
  platform-wide. The resolved value is returned as the access's `alias`.
- **Routable**: the alias replaces the username in the access's `apiEndpoint`
  and resolves to the user exactly like the username (including across cores);
  the real-username↔alias mapping stays with the platform, never exposed to
  the aliased access. Since open-pryv.io `4547b32a` (2.0.0-rc.66) this holds on a single core answering DNS too (`[ALRT1]`;
  aliases minted earlier on such a core need one run of
  `bin/reconcile-user-cores.js`) and after a backup and restore (manifest
  `aliases`, `[BKAL1]`).
- **Bounded**: an account holds at most `accesses.maxAliasesPerAccount`
  aliases (default 1000; its access aliases plus its former usernames;
  `[AL12]`). An expired access keeps its alias until it is deleted.
- **Configuration guard**: a custom account field named `username` or
  `usernameChangeCount` is refused at boot (`[SDB3]`): the server keeps those
  fields itself, and such a stream would expose them to an aliased access.
- **Reported by**: `access-info` returns the alias as `user.username`, so a
  counterparty holding the access sees only the alias.
- **Also underpins**: `account.changeUsername`, a superseded username is
  demoted to a (non-`r-`) alias so accesses issued under it keep working
  (sign-in with it too; an `r-` access alias is never a sign-in name). The
  number of changes is capped by `auth.usernameChangeLimit` (default 2, `0`
  disables).
- **Bound to its alias** (alias-bound addressing, open-pryv.io 2.0.0-rc.69):
  an aliased access is accepted only under its own alias (HTTP host or path,
  socket.io namespace, series URLs, attachment `readToken`); under the
  username, a former username or another alias it answers like an unknown
  token. A non-aliased access is accepted only under the username and former
  usernames; the owner's personal token under any name. Sign-in and password
  reset at an alias get one fixed answer before any password check, with no
  failed sign-in counted. An access an aliased access creates inherits its
  alias. So a holder who suspects which account it is cannot confirm the
  guess with the token, and holders of two aliases cannot test whether they
  are the same person (`[AL13]`, `[AL03]`, `[AL14]`, `[OPSE5]`, `[OPSE16]`,
  `[OPSE17]`). Earlier releases accepted the token under every name of the
  account; accesses an aliased app created before rc.69 kept an endpoint
  naming the username.
- **OAuth2 pairwise subjects** (open-pryv.io 2.0.0-rc.69): an OAuth2 client
  registered with `subjectType: pairwise`, or a consent offer with
  `randomAlias: true`, gets one alias per user and client, stable across
  refreshes and re-consents and released when the grant is deleted; the app
  sees only the alias (`sub` of token responses, id token and introspection,
  `api_base`) `[OPSE1]`, `[OPSE7]`, `[OXD08]`.
- **Address aliases** (open-pryv.io 2.0.0-rc.76): the account holder mints up
  to 10 extra names of the account with `account.addressAliases.create`
  (personal token only; server-chosen `a-` + 8 characters, never a chosen
  value), lists and deletes them; `<alias>.<dns.domain>` routes to the
  account like the username. An OAuth2 consent at such an address adopts the
  alias (one grant per alias); deleting it withdraws that grant. New
  usernames of either alias shape are refused. Counted in
  `accesses.maxAliasesPerAccount` `[OPAL1]`, `[OPAL2]`, `[OPAL3]`, `[OPAL4]`,
  `[OPUE9]`, `[OPUE18]`.
- **Limit**: the alias hides the username from the holder; the data stays
  linked to the account on the platform, which holds the mapping. Describe it
  as pseudonymisation towards the holder, not as de-identification.
- **Compliance role**: Pryv-native pseudonymisation primitive (GDPR Art.4(5) /
  Art.32(1)(a)) and the HIPAA §164.514(c) re-identification code. Released when
  the access is deleted. See
  [`../proposals/aliases-as-pseudonymization-primitive.md`](../proposals/aliases-as-pseudonymization-primitive.md).

### `external-id-index`

A platform-wide "one account per record id" index for a third-party
identifier (an EHR patient id, for example), without the platform ever
seeing the identifier. Since open-pryv.io 2.0.0-rc.58
(https://github.com/pryv/open-pryv.io/issues/161).

- **Blinded by the caller**: the service that knows the record id sends
  `blindedValue = HMAC(K_namespace, recordId)`, computed with a key it
  keeps per namespace. The key and the record id never reach Pryv.
- **Namespaces**: admin-managed (`system.extIdNamespaces.*`, admin key,
  routes under `/system/admin/ext-id-ns`); each has a server-generated
  salt that is never returned. One id per account per namespace, one
  account per id on the whole platform.
- **Account methods, personal token only** (an app or shared access gets
  `403`): `account.externalIds.claim`, `.list` (namespaces and claim
  dates, never a value), `.replace`, `.release`. A claim held elsewhere
  answers `409 external-id-already-claimed` without naming the account.
- **Lookup**: `POST /reg/ext-id/cores` (`auth.extIdCores`, no
  credentials) answers the core that holds an id, never the account; an
  unknown namespace and an unclaimed id give the same 404. Lookups and
  refused claims share a per-address budget (10 a minute per core, then
  `429`). From open-pryv.io 2.0.0-rc.100 the refused claims count whatever the transport and per account
  too, and the lookup is refused inside a batch call or over socket.io
  `[XIDLU4]`..`[XIDLU6]`.
- **Sign-in and registration**: an auth request (`/reg/access`) or a
  registration (`POST /users`) may carry `externalId`. Hint mode
  (2.0.0-rc.58): the page offers the link, the user may decline. Forced
  mode (2.0.0-rc.59, release commit `927919ba`): the app receives a
  credential only for the account that holds the id; at `ACCEPTED` the
  server checks that the posted token is an app access of the posted
  username, on that account's own core, and that this account holds
  the id, else `400 external-id-mismatch` (`token-invalid` /
  `not-holder`, the request stays open) `[XIDFF1]`..`[XIDFF8]`,
  `[XIDFFS]`; a check that cannot run is `503`, never a pass
  `[XIDFF9]`; the auth request never claims. A forced registration
  refuses an id another account holds before anything is reserved
  `[XIDFR7]`..`[XIDFR9]`. Across cores the check asks the account's
  home core `POST /system/ext-id/holds` (`system.extIdHolds`, admin key,
  or a call signed with `cluster.peerKey` from open-pryv.io
  2.0.0-rc.93 when `cluster.peerAuth` is `signed` or
  `signed-only`; a boolean, not audited) `[XIDH1]`..`[XIDH3]`, `[XIDFC1]`..`[XIDFC4]`.
- **Admin release** (2.0.0-rc.60): `POST /system/admin/ext-id/release { namespace,
  blindedValue, reason }` (`system.extIdRelease`, admin key) frees an id
  claimed by the wrong account. The answer never names the account
  (`404` when nobody holds the id, `307` to the holding core); the
  holder gets an `account.externalIds.adminRelease` entry in its own
  audit trail (namespace and reason, never the value) and the
  `external-id-released` mail when mail is configured
  (`services.email.sendExternalIdReleased` from open-pryv.io
  2.0.0-rc.91, `services.email.enabled.externalIdReleased`
  up to rc.90; `externalIdReleasedTemplate`); a failed mail never undoes the release
  `[XIDAR1]`..`[XIDAR6]`, `[XIDS19]`. From open-pryv.io 2.0.0-rc.100 the mail is not sent to a stored address
  another account holds now (an account restored from an older backup):
  `notified: 'audit-only'` `[XIDAR8]`.
- **Where it lives**: the replicated platform DB holds
  `ext-id-ns/<namespace>` rows (label, default mode, salt) and
  `ext-id/<nsToken>/<valueToken>` rows that map a token of the blinded
  value to a **core id**, never to an account; the tokens are keyed by
  the platform pepper in hashed PII mode (the default). Only the home
  core knows which of its accounts holds an id (local table:
  account, blinded value, claim date).
- **Never exposed**: no response, error, listing, log line or audit
  record carries the blinded value (`[XIDG1]`, `[XIDFG1]`); the auth
  page never puts it in a URL or browser storage.
- **Erasure**: deleting an account releases its ids at once, no trace
  kept (`[XIDD2]`).
- **Backups**: the namespace rows (with their salts) travel in the
  platform backup of `bin/backup.js` `[XIDB1]`; the index rows are
  rebuilt by `bin/reconcile-user-cores.js --ext-ids` from each core's
  local table. In 2.0.0-rc.58 and 2.0.0-rc.59 the per-user backup does
  not carry the account's ids: the local table is covered by your
  database-level backup of the core. From 2.0.0-rc.60 it does (namespace, blinded value,
  claim date, incremental chains included), and a restore links them
  again on the restoring core; an id another account holds by then
  stays with it (`lost` in the restore report) `[XIDB2]`..`[XIDB4]`,
  `[XIDBK1]`, `[XIDBK2]`, `[XIDS18]`. The blinded values make a
  per-user backup as sensitive as a claim credential.
- **Core rename** (2.0.0-rc.60):
  `/reg/admin/servers/<old>/rename/<new>` moves the core's index rows
  with its accounts and reports how many (`externalIds`) `[ADRN2]`,
  `[XIDP7]`; run it with the renamed core stopped.
- **Boundary** (public statement: the developer-site guide
  [External ids](https://pryv.github.io/customer-resources/external-ids/),
  "Privacy boundary"): a core alone learns, from the index, how many
  ids each core holds per namespace; a core that also holds
  `K_namespace` can test whether a record id is on the platform and on
  which core. Residual: whoever holds a blinded value before the
  patient claims it (an unused invitation link) can claim it first. A
  denial, never a data flow: data reaches an account only through an
  access its holder grants. Remedy from 2.0.0-rc.60:
  the audited admin release above, the holder being told; the patient
  can claim the id right after `[XIDAR1]`. Until then the only remedy
  is the holder's own release. Forced mode binds the credential to the
  account that holds the id, which is whoever claimed it first: who
  receives a blinded value before the patient stays the implementer's
  to protect.
- **Compliance role**: pseudonymous cross-service identity matching
  (GDPR Art.4(5) / Art.25 / Art.32(1)(a)); the re-identification code
  stays with the caller, not the platform (HIPAA §164.514(c));
  record-bound credential delivery (forced mode, GDPR Art.32); the
  operator's correction of a wrong link is audited on the subject's
  trail and notified to them (GDPR Art.12, HIPAA §164.312(b), ISO
  27001 A.8.15). Tests: `[XIDC1]`..`[XIDC7]`, `[XIDLU1]`..`[XIDLU3]`,
  `[XIDA1]`, `[XIDA2]`, `[XIDN4]`, `[2C50]`, `[2C51]`, `[XIDFF1]`..
  `[XIDFF9]`, `[XIDH1]`..`[XIDH3]`, `[XIDAR1]`..`[XIDAR6]`.

### `permissions`

The set of stream+level tuples carried by an access.

- **Levels**: `none`, `create-only`, `read`, `contribute`, `manage`.
- **Granularity**: per `streamId` (incl. wildcards like `*`).
- **Enforcement**: blocked at the API surface; every read/write request
  is checked against the access's permissions for the relevant streams.
- **Events in several streams**: reads hide an event from an app or
  shared access when one of its streams is held at `none` or
  `create-only` (own grant or inherited), or when it lies outside the
  forced streams of an access migrated from v1. From open-pryv.io
  2.0.0-rc.92 `events.update`, `events.delete` and
  `events.deleteAttachment` refuse such an event with the same
  `403 forbidden`; up to 2.0.0-rc.91 `contribute` on any one of its
  streams was enough to write it. Series appends and `streams.delete`
  keep their own rules. See `iso-27001.A.8.3`.
- **Masking with `none`** (open-pryv.io 2.0.0-rc.98): a `none` entry needs no `defaultName`, so an auth request
  that masks a stream next to a wider grant passes `accesses.checkApp`, and
  `accesses.create` / `accesses.update` never create nor untrash the stream a
  `none` entry names (before, a `defaultName` there created an empty stream the
  access was then denied) `[NONE1]`..`[NONE7]`.
- **Compliance role**: technical purpose-limitation control. The
  consent-granted scope is the scope the API enforces, not a policy /
  documentation control.

### `clientData`

Free-form structured metadata slot present on accesses, streams, and
events.

- **Free-form**: arbitrary JSON. Implementer-defined schema.
- **Server-owned keys on accesses**: a few keys are written by Pryv and
  cannot be set or changed by a client: `clientData.oauth` on OAuth2 grants
  and sessions (including `clientData.oauth.client`, the app's name and
  origin, on every operator-registered client's since open-pryv.io
  2.0.0-rc.80 `[OCMP22]`, `[OCMDE15]`), the CMC member stamp `clientData.cmc` and the delegation
  marker `clientData.delegation`. From open-pryv.io 2.0.0-rc.94
  `clientData.cmc`
  carries no credential: the token-bearing peer endpoints are a sealed
  server-only property of the access (see `access`); `clientData` an
  app wrote itself is stored and returned as given. From open-pryv.io
  2.0.0-rc.110 `clientData.oauth.launch`, the launch context of an
  authorization, is server-owned too, and is answered on the wire to the
  account's personal access only `[OLNC15]`, `[OLNC16]`. From
  open-pryv.io 2.0.0-rc.111 sessions and the
  accesses they create record their lineage, `clientData.oauth.lineage`
  (`registry`, `cmc` or `access`), refused on `accesses.create` and
  `accesses.update` `[RFO16]`, `[RFO18]`; a relationship-reach access
  carries `clientData.cmc.role: 'reach-child'`, rebuilt by the accepting
  core from the grant `[RST4]`.
- **Versioned**: on accesses, included in every version snapshot (see
  `access`). On events, included in event version history.
- **Compliance role**: the carrier for legally-binding metadata that the
  underlying primitive doesn't have a native field for, consent text,
  purposes, lawful basis, recipients, retention period, originating
  `consent/request-cmc` event id, etc.

### `stream`

A hierarchical container for events, owned by one user.

- **Purpose**: organize events by topic / context / classification.
- **Permissions handle**: access permissions reference streams; `level`
  applies to the stream and its descendants (per Pryv semantics). Since
  open-pryv.io 2.0.0-rc.56 an app or shared access moves a stream only
  with manage rights on the whole moved subtree `[SMV1]`, `[SMV4]`.
- **System streams**: privileged streams (account, password, mfa, etc.)
  managed by the core; not user-creatable. Plugin-managed streams
  (e.g., `:_cmc:*`, `:_delegation:*`) follow similar conventions. Since
  open-pryv.io 2.0.0-rc.56 their guards judge the stream an id resolves
  to, whatever store-prefixed spelling a request uses, and refuse a
  plugin-managed parent on create and move `[ASA1]`, `[CNRP7]`,
  `[DSC05]`.
- **Compliance role**: data classification + purpose-scoping primitive.

### `event`

The atomic data record.

- **Carries**: type (class/format), content, time, streamIds,
  attachments, `clientData`.
- **Type validation**: `class/format` validated against the data-types
  repo schemas (`https://raw.github.com/pryv/data-types/master/dist/event-types.json`).
- **Versioned on request**: with `versioning.forceKeepHistory: true`,
  `events.update` snapshots prior state into event history (similar to
  access versioning, which is always on). The default is `false`: an
  update overwrites the event, and the audit log records who changed
  which event and when, not the prior value. See
  `../context/event-history.md`.
- **Immutability when needed**: write the event once; never update.
  Pryv does not enforce this for ordinary events: it is an app
  convention (append-only streams), useful for audit / consent /
  attestation.
- **Compliance role**: where the data subject's actual data lives;
  also the carrier for `consent/*` state-transition events
  (see [`../context/cmc-consent-primitives.md`](../context/cmc-consent-primitives.md)).

### `audit`

Records API method invocations per user.

- **Scope, and what is outside it**: on by default, not invariant: the
  operator can switch it off (`audit.active`) or filter it by method
  (`audit.storage.filter`, unset by default). An account's trail holds the
  API calls made on that account over HTTP, in a batch or over socket.io,
  except a short list of unaudited reads (`NOT_AUDITED_METHODS` in
  `components/audit/src/ApiMethods.ts`). Calls with no resolved user
  (registration, administration calls, OAuth and SSO steps before a user is
  known) are not in any trail: they are recorded only in the syslog mirror,
  off by default (`audit.syslog.active`); four administration acts also
  leave a record in the trail of the account they concern. High-frequency
  series calls and image preview calls are not audited, nor are the lookups
  the server makes for itself inside a flow (OAuth consent, sign-in,
  delivery), whose writes are. The server also writes records about the
  account itself in its trail (type `audit-log/account`): its creation
  (`account.created`, from open-pryv.io 2.0.0-rc.90) and, from
  2.0.0-rc.91, its deletion where the trail is kept after it
  (`account.deleted`, `audit.onUserDelete: keep` only) and its restore
  from a backup (`account.restored`), and, from 2.0.0-rc.109, each cut of the
  trail by its retention (`account.auditPruned`). Corrected
  2026-11-24: several places of this matrix said "every API call" and
  "invariant, no opt-out".

- **Stored**: per-user SQLite by default, or shared PostgreSQL tables when the
  operator selects the PostgreSQL audit engine, which the installation wizard
  does for PostgreSQL platforms (see `components/audit/` and the engines under
  `storages/engines/`). The audit engine is chosen independently of the engine
  serving user data, so a PostgreSQL platform does not imply a PostgreSQL audit
  store or the reverse.
- **Write timing, and what that means for completeness**: the audit row is
  written after the response, so a failure to write it does not fail the call
  the subject made; it is logged and that record is lost. Storage pressure is
  therefore the failure mode to watch rather than a rejected request. Corrected
  2026-09-16: an earlier version of this entry said "records every API method
  invocation", which overstated a best-effort write as a guarantee. On the
  PostgreSQL audit engine the known cause of such loss, streamed audit reads
  occupying the connections that writes needed, is removed by giving those reads
  a separate pool (`auditReadPoolSize`); operators sizing audit storage should
  keep the two pools' budgets distinct.
- **Captures**: timestamp, user, access reference (`accessId` +
  `accessSerial`), method, source (transport + ip), URL query string,
  success / error, and an optional integrity checksum of the affected
  event (`{ key, integrity }`) when the method mutates an event.
- **Does NOT capture**: the request body. Event content, attachments,
  user-profile fields submitted in POST/PUT bodies never enter the
  audit row. The `auth=` query parameter is explicitly stripped.
  Consequence: the audit log is data-minimal *by construction*, it
  proves *who did what when* without storing *what data was written*.
  This is a deliberate design property, not a configuration toggle.
  One nuance: caller-supplied **search values** (e.g. `events.get`
  `content` / `clientData` query conditions sent over HTTP GET) are
  part of the URL query and are recorded as-is, the query is the
  action being audited. See
  [`../context/content-query-audit-semantics.md`](../context/content-query-audit-semantics.md).
- **Read surface**: `audit.get` API method (subject to permissions).
- **Compliance role**: end-to-end accountability chain. With access
  versioning, the audit row points at a specific contract version,
  the consent state at the moment of the call is recoverable. The
  no-content guarantee means the audit log itself raises no
  data-minimisation (GDPR Art.5(1)(c)) or audit-PII-residue concerns
  when the original event is erased.
- **Time semantics**: audit row `time` is `timestamp.now()` on the
  serving core (machine wall-clock). Pryv is core-affine, each
  user's audit lives on their home core only (see
  [`../context/core-affinity-architecture.md`](../context/core-affinity-architecture.md)),
  so per-core monotonic time suffices; cross-core ordering is not
  meaningful by design. Clock synchronization between hosts is the
  operator's responsibility (NTP); since open-pryv.io `5266b697`
  Pryv detects skew at bootstrap-join and at certificate load
  (`iso-27001.A.8.17`, `proposals/clock-skew-cluster-checks.md`).
- **`meta.serverTime` for clients**: every API response carries
  `meta.serverTime` (Unix timestamp seconds;
  `components/api-server/src/methods/helpers/setCommonMeta.ts:49`)
  + webhook payloads include the same. Clients use this to detect
  their own clock skew vs the server, the client-side primitive
  that pairs with the server-side skew checks.
- **Tamper evidence**: from open-pryv.io 2.0.0-rc.108 (merged on master
  `1d18837d`) every stored record is
  linked into a hash chain, on by default; see `audit-chain` below for
  what it proves and what it does not. Before that release, the
  protection of stored records rests on the host alone.
- **Retention**: an account's trail is kept for the account's life (and
  after it under `audit.onUserDelete: keep`) unless the operator sets
  `audit.accountTrails.retentionDays` (per core, configuration files only,
  `null` by default, else 30 to 36500 days; from open-pryv.io 2.0.0-rc.109). A daily
  pass then cuts each trail down to the period, an oldest prefix, after
  writing `account.auditPruned` in that trail (no record, no removal);
  `bin/admin.js audit prune-users` does the same by hand. The removed
  records stay only in backups. See `audit-chain` for what a cut proves,
  and open-pryv.io INSTALL.md "Account trails: retention".

### `audit-chain`

Tamper evidence for the audit log: open-pryv.io 2.0.0-rc.108, merged on
master `1d18837d`. Operator and auditor
guide: open-pryv.io `docs/audit-chain.md`; developer site, "Pryv.io audit
configuration", "The audit chain: tamper evidence", and the "Audit logs"
guide, "Tamper evidence: the audit chain".

- **What it is**: every stored audit record, in each account's trail and
  in the core's platform trail, on both audit engines, is linked to the
  record before it by a SHA-256 hash over every stored field of the
  record, its position (`seq`), its origin (`live`, `restore`, `restart`)
  and the previous hash, written in the same transaction as the record
  `[ACH01]`..`[ACH30]`, `[ACHV1]`..`[ACHV8]`, `[PGCL1]`..`[PGCL7]`. The
  first chained record of a trail starts from a genesis hash bound to the
  trail's id, the number of records the trail already held and the time
  the chain started. The chain rows live in tables beside the records;
  the records and the audit read API are unchanged.
- **On by default, hash-only by default**: `audit.chain.active`
  (platform-wide, `true`). Without `audit.chain.checkpoint.privateKeyFile`
  (per core, `null` by default) nothing is signed. With an Ed25519 key
  (`node bin/audit-chain.js keygen`), Pryv signs the head of a trail after
  1000 chained records or one hour with a record chained
  (`audit.chain.checkpoint.everyRows`, `.everySeconds`, platform-wide)
  `[ACKP1]`..`[ACKP9]`; `node bin/audit-chain.js checkpoint` signs the
  trails nobody writes to (run it from cron) `[ACCK1]`..`[ACCK4]`. Each
  signed checkpoint can also be copied outside the store, the anchor
  (`audit.chain.checkpoint.anchorFile`, `.anchorCommand`, per core,
  optional, off by default). Every `audit.chain.*` key is set in the
  configuration files only: the platform configuration API cannot change
  them.
- **Verification**: `node bin/audit-chain.js verify` reads the audit store
  offline, opened read-only (verify a copy; on PostgreSQL a role holding
  `SELECT` on the audit tables), with `--pubkey` (every public key the
  core signed with), `--anchors` (the anchor copy), `--chain-since`,
  `--json`. It names the class and the position of each finding and lists
  the records outside the chain `[ACV01]`..`[ACV19]`,
  `[ACVU1]`..`[ACVU23]`, `[ACCL1]`..`[ACCL11]`.
- **What it finds**: an edit, a deletion, an insertion, a reordering or a
  hiding of stored records made by anyone who does not also recompute the
  chain after it (SQL on the audit tables, a bug, a restore gone wrong);
  with signed checkpoints and `--pubkey`, a rewrite of the chain below a
  signed checkpoint by anyone who does not hold the key; with `--anchors`
  and an anchor copy out of the writer's reach, a rewrite that also removed
  or replaced the stored checkpoints, and a cut of the most recent records;
  records of one trail grafted into another.
- **What it does not find** (the limits the guide states): no secret
  enters a hash, so in hash-only mode (the default) whoever can write the
  store can recompute the chain from any position, cut its tail, rebuild a
  trail or drop the chain's tables (`no-chain`, a warning). Without an
  anchor copy out of reach, signed checkpoints do not stop someone who
  deletes or replaces them (warnings at most, nothing once the server has
  signed the rewritten chain again). Not covered either: someone holding
  both the store and the checkpoint key (only an anchor copy out of their
  reach shows it); the most recent records since the last signed
  checkpoint (at most 1000 records or one hour while the trail is written
  to; an idle trail until its next record or `checkpoint` run), protected
  by the hash chain only; records written before the chain started
  (counted, not protected); records suppressed before they are written (a
  patched server); clocks (a record's `time` is not checked).
- **Fail open**: a failure of the chain never loses a record and never
  fails a call. The record is written once outside the chain with an
  ERROR log, and `verify` reports it (`unchained-row`); a lost head gives
  a `restart` row, a permanent finding the operator explains once.
- **Platform trail retention**: with `audit.platformTrail.retentionDays`
  set, each removal first checks the range it removes against its hashes
  and links, then leaves a prune anchor at its cut (signed when the core
  has a key), from which `verify` starts the platform trail; a failed check
  removes nothing `[ACPA1]`..`[ACPA21]`.
- **Account trails retention** (open-pryv.io 2.0.0-rc.109): with
  `audit.accountTrails.retentionDays` set, each cut of an account's trail
  checks its range the same way, writes `account.auditPruned` in that
  trail with a prune anchor bound to the account, then removes
  `[AAPR1]`, `[AAPR2]`, `[AAPR15]`; a trail whose chained records were
  removed by other means is never cut `[AAPR7]`. `verify` reads a cut
  account trail from its latest prune anchor (with keys given, the
  latest one they signed). Without `--pubkey` a deletion of an account's
  oldest records behind a planted unsigned anchor reads as
  `unsigned-cut`, a warning (earlier releases read it as `seq-gap`, a
  failure); with the keys it still fails. `--no-account-cuts`, for a core
  whose policy is to keep the accounts' trails, makes any cut a failure
  (`unexpected-cut`) `[AAPR14]`. A verifier of an earlier release reads
  a cut account trail as `seq-gap`. Stored checkpoints are never removed,
  so their times outlive the records.
- **Backup and restore**: the chain tables are not in backups; a backup
  run records each account's chain head in its manifest. A restore links
  the records it imports with origin `restore` (history the chain did not
  witness), states what it did in `account.restored` (`record.auditChain`)
  and checkpoints the head `[ACRS1]`..`[ACRS9]`. An overwrite restore
  starts a new chain that passes `verify --pubkey`; only the anchor copy
  shows the trail it replaced.
- **Still yours**: whether to configure a key and its custody (off the
  database volume, readable by the core's OS user only; `keyId` set);
  handing the auditor every public key the core ever signed with; where
  the anchor copy lives (another host or a write-once store: the guide
  ships an S3 Object Lock recipe); running `checkpoint` from cron and
  `verify` in your audit review; upgrading every process of a platform
  together (records written by an older image are `unchained-row`); and
  explaining permanent findings (a `restart`, a gap left by an earlier
  removal) once to your auditor.
- **Cost** (guide, laptop measure): about 200 bytes per audit record;
  about 0.4 to 0.5 ms more per record on PostgreSQL, 0.05 ms on SQLite.

### `system-streams`

A privileged stream namespace managed by the core (not user-creatable).

- **Members**: account fields (username, email, language), security
  state (password, MFA), etc.
- **Special permissions**: access requires explicit grant of system
  stream permissions (different from regular streams).
- **Account fields read as events**: since open-pryv.io 2.0.0-rc.44
  they carry the time their value was set (not the
  read time), so `modifiedSince` and time filters apply and their
  integrity hash is stable across reads. On request by type, the email
  stream (`:system:email`) also returns a read-only, server-derived
  `verification/email` event (`verified`, `method`, `verifiedAt`) for
  the primary address, to every access that can read that stream; a
  read without that type returns the address only.
- **Compliance role**: technical isolation of privileged data (e.g.,
  authentication state) from ordinary user content. Auditable
  independently.

### `MFA`

Multi-factor authentication via the `mfa.*` API methods
(`mfa.activate`, `mfa.confirm`, `mfa.challenge`, `mfa.verify`,
`mfa.deactivate`, `mfa.recover`). **Enabled by default** (authenticator-app
TOTP works out of the box, no configuration); set `services.mfa.active: false`
to disable. Nothing is forced on users (login only challenges enrolled
accounts). `service.info().features.mfa.methods` advertises the active methods.

**Two built-in methods, TOTP-default**: every method implements the
`MfaMethod` interface and is built by name from a closed registry in
`components/business/src/mfa/` (a new method is a change to the core,
not a plugin; the contributor contract is that folder's `README.md`).
When an operator enables MFA, an
**in-process authenticator-app factor (TOTP, RFC 6238) is the
default method**; SMS remains fully supported. Config shape:
`services.mfa.active` + `defaultMethod` + `methods.{totp,sms}`
(the legacy single-valued `services.mfa.mode` is still honoured via
an in-memory shim, so existing SMS deployments are unchanged).

Shipped methods:

- **`TotpService`** (in-process, no third-party service): generates
  the secret, serves an `otpauth://` URI + Base32 secret at
  enrolment, verifies RFC 6238 codes with a drift window and a
  per-user single-use replay guard. **Secrets are encrypted at rest**
  (AES-256-GCM) under an operator key (`methods.totp.secretsKey` or
  derived from `auth.adminAccessKey`; from open-pryv.io 2.0.0-rc.108,
  derived from `auth.keyRoot` when it
  is set, so an admin-key rotation no longer voids enrolments `[KRT6]`,
  `[KRAC1]`); enrolment fails closed when no key is available.
- **`ChallengeVerifyService`** / **`SingleService`** (SMS): the code is
  sent through any HTTP message provider configured by URL templates,
  two-step (`challenge-verify`: the provider sends and verifies) or
  one-step (`single`: the core generates and verifies, the provider only
  sends). The contract is code-send and verify: push approvals do not
  fit it.

The developer site's MFA page ("Assurance level of each method")
states the level each method reaches. WebAuthn is not yet shipped; it
is tracked under backlog slug `MFA-MODERN-METHODS` (matrix-side mirror
at `proposals/mfa-modern-methods.md`).

- **Compliance role**: authentication strength control (ISO 27001
  A.8.5, HIPAA-Security 164.312(d), GDPR Art.32 multi-aspect, DiGA
  Annex 1.2.4, PIPEDA Principle 4.7). With the in-process TOTP factor,
  a deployment can claim **NIST SP 800-63B Rev 3 AAL2 out of the box,
  without any third-party service** (TOTP is a multi-factor OTP
  authenticator); SMS/PSTN is a "restricted" authenticator (AAL1) under
  the same guidance.

### `shared-secrets`

One-time hand-off of a secret to a third party, addressed by a random
key instead of embedding the credential in a URL
(`open-pryv.io/components/shared-secrets/`).

- **Endpoints**: `POST /:username/shared-secrets` creates an item and
  returns the clear key **exactly once**;
  `POST /:username/shared-secrets/retrieve` redeems it,
  unauthenticated by design, the key IS the credential;
  `POST /:username/shared-secrets/status` lets the creator inspect an
  item without consuming it. Client helper: `pryv.SharedSecrets`
  (lib-js).
- **One-shot + mandatory TTL**: a key is redeemable exactly once
  (concurrent retrievals atomically yield a single winner); a positive
  TTL is required and capped by `sharedSecrets.maxTtl` (default 30
  days), an open-ended secret is never valid.
- **Hash-only storage**: Pryv stores only the SHA-256 of the key's
  random half, so a database dump cannot reconstruct a live key. The
  secret payload is scrubbed the moment the item leaves the pending
  state: on redemption, on a signature mismatch, and on the first
  retrieval attempt made after the TTL has passed. Scrubbing covers
  event history too, so what remains is a payload-free record of the
  hand-off. Note what expiry does and does not do for you: up to
  open-pryv.io 2.0.0-rc.93 it is enforced only when someone reaches for
  the item, so an expired secret that nobody touches again keeps its
  stored payload until something reaches it or you remove it with
  `events.delete`. From open-pryv.io 2.0.0-rc.94 the core also moves
  every expired pending
  item to `discarded` (info `expired`) after each pass of the account
  auto-deletion sweep (every `account.autoDeletion.sweepIntervalMs`,
  6 h by default, whatever `account.autoDeletion.enabled` says; at
  most 1000 items a pass), dropping the secret and the signature
  value. Schedule your own deletion only if your retention policy needs
  a shorter deadline.
- **Not readable through the events API** (open-pryv.io
  2.0.0-rc.94): `events.get`,
  `events.getOne` (history included), the `events.delete` result and
  scoped notifications return an item without `content.secret`, the
  signature value or `content.keyHash`, for every reader, personal
  tokens included (before, the account's personal token and the
  creating access could read a pending secret this way without
  consuming it); `content` query conditions other than on readable
  metadata are refused (`shared-secret-content-query`), in socket.io
  and webhook scopes too. `sharedSecrets.retrieve` is the only way to
  the secret. An operator backup still holds pending payloads.
- **Optional signature gate on retrieval**: `secret` (recipient must
  present a passphrase; a mismatch discards the secret for good) or
  `hmac-sha256` (recipient proves possession of a verifier secret that
  never reaches the server).
- **Per-access isolation + opt-out**: items live under the reserved
  `:_shared-secrets:<accessId>` namespace, an access only sees its
  own, the namespace being a named-only region of the platform's
  table of stream regions
  (`open-pryv.io/components/business/src/streams/hiddenRegions.ts`,
  the same rule on every read path, listing and deletion records
  included, whatever the stream id's `:local:` spelling; from open-pryv.io 2.0.0-rc.110, another access's substream is refused whether it exists or
  not) `[NMR3]`, `[NMR6]`, `[NMR7]`, `[NMRE]`, items stay out of wildcard `events.get`, and the events API
  refuses to create, modify, or move `shared-secret/item` events (no
  forged redeemables). A `{ feature: "secretSharing", setting:
  "forbidden" }` permission opts an access out; it is inherited by
  child accesses and cannot be stripped by `accesses.update`.
- **Config**: `sharedSecrets.enabled` / `sharedSecrets.maxTtl` /
  `sharedSecrets.maxSizeBytes` (payload cap, default 4 KB).
- **Compliance role**: security-of-processing control for credential
  hand-off (GDPR Art.32; ISO 27001 A.5.17 + A.8.12; HIPAA-Security
  164.312(e)(1); SOC 2 CC6.1). Handing a credential (e.g. an access
  token) to a counterparty previously meant a query parameter that
  persists in browser history, referrer headers, and server access
  logs; the one-time key removes the live credential from those
  surfaces and bounds the exposure of any leaked key to one redemption
  within the TTL.

### `audit-event-stream`

A separate, append-only audit channel emitted into the user's own
streams (configurable). Distinct from the per-method audit DB.

- **Compliance role**: subject-visible audit trail; HIPAA-Security
  164.312(b) "Audit controls" subject-side.

### `webhooks`

Per-access HTTP POST notifications subscribed via the `webhooks.*`
API methods. **Signal-only by design.** The webhook body contains
a notification that something changed for the subscribing access;
it does **not** contain the changed data.

To consume the change, the receiver makes an **authenticated GET**
back to Pryv (using the access token it already holds) and reads
the current state via the standard `events.get` / `streams.get`
flow.

- Security consequence: the webhook surface itself does not carry
  PHI / PII / sensitive content, so the receiver's incoming-POST
  surface is **not a data-leak vector**. A forged or replayed
  webhook signal at worst causes the receiver to make an extra
  authenticated GET (which returns the same data Pryv would have
  served via push). No tokens in webhook bodies (because the
  receiver already holds its own token to make the GET).
- This sidesteps the classic webhook security minefield (HMAC
  signing, per-delivery nonces, replay windows) for the data-
  integrity dimension. TLS-on-delivery + delivery retry semantics
  still matter operationally.
- **Signed calls** (open-pryv.io 2.0.0-rc.90): so
  that a receiver can tell a call comes from the platform,
  `webhooks.create` returns a per-webhook `secret` once, every call
  carries `Pryv-Signature: t=<unix seconds>,v1=<HMAC-SHA256 of t and
  the body>`, and `webhooks.rotateSecret` replaces the secret. The
  read-only `signed` property shows webhooks created before the
  release, unsigned until rotated `[WHSG2]`, `[WHSG5]`, `[WHSR1]`,
  `[WHSG6]`. From open-pryv.io 2.0.0-rc.94 the secret is stored
  sealed (see
  `encryption-at-rest-secrets`); a webhook whose secret does not open
  reads `inactive`, unsigned, and makes no call until
  `webhooks.rotateSecret`.
- **Scopes and delegates** (open-pryv.io 2.0.0-rc.100): a webhook or socket.io scope cannot name the
  internal streams of CMC or account delegation (`400`; a stored one is
  dropped at the next rescope) `[WHSI1]`, `[WHSI2]`, and from open-pryv.io 2.0.0-rc.110 the notification engine also drops any scoped signal naming
  such a stream, whatever the scope was prepared with `[HDNF]`; a delegate's
  personal access changes (update, delete, test, rotate) only the
  webhooks it created `[ADCR12]`, `[DPRN3]`.
- **The core's own writes** (open-pryv.io 2.0.0-rc.104): the events Pryv writes outside an API call
  (the CMC accept copy in `:_cmc:inbox`, trigger statuses, relationship
  records, ...) notify scoped webhooks and socket.io scopes as an API
  write does, matched against each scope's access, scope keys only
  `[CISN1]`, `[CISN2]`.
- **Compliance role**: notification primitive for any row about
  "real-time change detection" / event-driven integrations
  (GDPR Art.32, HIPAA-Security 164.312(e)(1) transmission security,
  ISO 27001 A.8.20 + A.8.21 network services, monitoring patterns).
  See `context/webhooks-signal-only.md` for the full design
  rationale.

### `backup-restore`

`bin/backup.js` produces per-user backups; `--restore` rebuilds a user
from a backup file.

- **Per-user granularity** (key for engine-dependent erasure semantics
  in GDPR Art.17 + ISO 27001 A.8.10).
- **Contents**: account data, streams, accesses, profile, webhooks,
  events, attachments, audit and high-frequency series. Series are
  carried only since open-pryv.io 2.0.0-rc.34: earlier backups hold
  none (on every series engine, with no warning), so take a new backup
  after upgrading. Restores work across engines, series included
  (InfluxDB series backups could not be restored before 2.0.0-rc.34).
  The manifest's `coreVersion` reports the core's release. Tests:
  `[BKSR]`, `[BKEV]`, `[BKVR]`.
- **Restore safety** (open-pryv.io 2.0.0-rc.49, 2.0.0-rc.50): a restore
  refuses, before writing anything, user ids or usernames that are not
  one safe file name, symbolic links where the backup keeps its data,
  names the platform routes itself, and a single-user restore onto a
  username another account now holds. Backups are written with
  directories `0700` and files `0600`. Tests: `[BKRS1]`, `[BKRS4]`,
  `[BKRN1]`, `[RSOW1]`.
- **Incremental chain** (open-pryv.io 2.0.0-rc.51): `--incremental`
  runs are written next to the full backup (`incrementals/<runId>/`,
  indexed by `chain.json`) and never rewrite an earlier file; a restore
  replays the chain, deletions included, or stops at a run with
  `--through-run`; `--inspect` lists a directory and says whether it is
  sound. Before 2.0.0-rc.51 an incremental run overwrote the full
  backup it continued: such a directory restores only its last delta
  and a restore refuses it (`--allow-incomplete` overrides). A
  whole-core run records the accounts it covers, so a restore does not
  re-create an account deleted between runs. On SQLite, a running core
  reads an account file a restore replaced. Tests: `[BKC1]`-`[BKC7]`,
  `[BKCC1]`, `[BKCU1]`, `[BKCE2]`, `[BKIC1]`-`[BKIC4]`, `[UASF1]`,
  `[UASF2]`.
- **External-id namespaces** (open-pryv.io 2.0.0-rc.58): the platform
  backup carries the `ext-id-ns/` rows with their salts (a lost salt
  orphans every id of its namespace); a restore never overwrites a live
  namespace whose salt differs, it keeps the live one and reports it
  (`extIdNamespaceSaltMismatch`) `[XIDB1]`. The `ext-id/` index rows
  are not backed up (each core's reconcile rebuilds them), and the
  per-user backup does not carry the account's ids in 2.0.0-rc.58 and
  2.0.0-rc.59. From 2.0.0-rc.60 it does (`users/<userId>/external-ids.jsonl[.gz]`:
  namespace, blinded value, claim date); a restore links them again,
  after the platform rows, and an id another account holds by then
  stays with it (`lost` in the restore report) `[XIDB2]`..`[XIDB4]`,
  `[XIDBK1]`, `[XIDBK2]`. The blinded values make the per-user backup
  as sensitive as a claim credential: encrypt it. See
  `external-id-index`.
- **Account aliases** (open-pryv.io `4547b32a`, 2.0.0-rc.66): the per-user manifest lists each account's aliases (access
  aliases and former usernames, `aliases`) and the restore reserves them
  again; an alias another account or core holds by then stays with it and
  is reported `[BKAL1]`. The series an account still holds under a former
  username are exported too and restored under the username `[BKAL3]`.
  Backups written before list no aliases.
- **Authenticated runs** (open-pryv.io 2.0.0-rc.86): each run's manifest
  lists every file of the run with its size and SHA-256 hash and is
  bound to its run; a restore refuses a run with a file added, removed,
  resized or changed, a `chain.json` entry that disagrees with the run's
  manifest, and a file the backup did not write (files that operating
  systems and storage appliances create by themselves are ignored with a
  notice); an account's files are checked before anything of it is
  written. A backup refuses to start in a directory holding other files.
  `--inspect` shows each run's file count and whether it is signed;
  `--inspect --verify-files` reads and checks every file. Runs written
  by earlier releases restore as before ("file list not verified"); a
  run an earlier release appends after a run of this release is refused,
  and a backup written by this release restores with this release or
  later. Signatures: see `backup-payload-encryption`. Tests: `[BKSM1]`
  to `[BKSM9]`, `[BKIS1]` to `[BKIS3]`, `[BKLK1]` to `[BKLK3]`,
  `[BKRS9]`.
- **Accounts erased or failing** (open-pryv.io 2.0.0-rc.86): an account
  erased while a full backup runs is left out of the run `[BKDU1]`; an
  account whose restore fails once its data is being written is cleared
  and removed from the core's index (its routing row released), and one
  that was on the core before an `--overwrite` restore is left empty
  `[RSFC1]` to `[RSFC4]`.
- **Compliance role**: data restorability (GDPR Art.32 §1(c)) +
  per-user erasure path for SQLite engine.

### `backup-payload-encryption`

`bin/backup.js` can encrypt its output on demand so plaintext PHI/PII
never touches the backup destination disk, the bytes written to the
media are ciphertext only. Opt-in; absent the flags, output is plaintext
as before.

- **Two key models**: a recipient **public key** (a random per-backup
  data key is RSA-OAEP-wrapped to the recipient, the backup host holds
  no secret that can decrypt its own output), or a scrypt-derived
  **passphrase**.
- **Construction**: per-file authenticated AES-256-GCM (per-file HKDF
  subkey, chunked streaming), applied after gzip; a cleartext
  `encryption.json` envelope carries crypto headers + the wrapped key
  only, never user data. Each encrypted backup ships a zero-dependency
  standalone decrypter so the key holder can recover it without Pryv.io.
- **Compliance role**: backup-media at-rest encryption (GDPR Art.32
  §1(a); HIPAA 164.312(a)(2)(iv) addressable encryption) at backup
  creation, complementing operator-level volume encryption rather than
  depending on it.
- **DR caveat**: key/passphrase loss makes the backup unrecoverable,
  key management is the operator's responsibility.
- **Authenticity bound**: the per-chunk GCM tags detect alteration of
  an existing encrypted backup, but recipient-key (hybrid) encryption
  gives confidentiality, not authenticity: whoever holds the public key
  and can write to the backup destination can produce a backup that
  restores, unless the runs are signed (2.0.0-rc.86, below). Since open-pryv.io 2.0.0-rc.47 a restore given a decryption
  secret refuses a plaintext backup (`--require-encrypted` refuses one
  even without a secret); since 2.0.0-rc.50 a plaintext backup is
  announced on stderr and `--passphrase-file` keeps the passphrase out
  of the process list. Tests: `[BKRE1]`, `[BKRE4]`, `[BKPW1]`,
  `[BKPF1]`.
- **Incremental runs** (open-pryv.io 2.0.0-rc.51): each run of an
  encrypted chain carries its own `encryption.json` envelope and key,
  plus the current `decrypt-backup.mjs` and `RESTORE-README.md`; the
  chain keeps its key model (a wrong passphrase or another public key
  is refused before anything is written), and a recipient-key chain is
  continued with the public key alone. Up to 2.0.0-rc.85 the chain index
  and run manifests are checked for consistency, not signed. Tests:
  `[BKC5]`, `[BKCS1]`, `[BKIC3]`.
- **Bound blocks and signed runs** (open-pryv.io 2.0.0-rc.86): a second
  file format whose header names the file, its run and its chain; each
  block's authenticated data carries the header hash, the block index
  and a final flag, and the last block is marked and required, so a file
  cut at a block boundary, an emptied file, or a file presented under
  another name or run is refused (files of the first format still
  decrypt). `--signing-key <ed25519 pem>` signs each run (`manifest.sig`,
  over the chain id, the run id and the manifest's hash); the full run
  pins the chain as signed, and `--signing-pubkey` at restore, at
  `--inspect` and in the bundled `decrypt-backup.mjs` requires every run
  to be signed by that key. With a recipient public key and no signing
  key the backup warns that it is not signed; a signed backup read
  without `--signing-pubkey` warns that the signatures are not verified.
  New passphrase backups derive their key with scrypt N = 2^17 (about
  134 MiB once per run at restore). Residuals: an unsigned hybrid run,
  and any run read without `--signing-pubkey`, is authenticated only
  against someone without the data key; files a restore does not read
  are not hashed (`--inspect --verify-files` does). Tests: `[BKSM4]`,
  `[BKSM5]`, `[BKIS1]`, `[BKIS2]` (and `[BKAD1]` to `[BKAD6]`,
  `[BKDS1]` in `open-pryv.io/storages/test/`).

### `account-backup-tool`

`pryv-account-backup` (`@pryv/account-backup`) is the subject-driven
export tool. **Distribution is git-clone-based, NOT on the npm
registry**: clone the tagged release, `npm install`, `npm start`,
supply service-info URL + username + password, and get a
`./backup/<apiEndpoint>/` folder. As of v0.6.0 it is also a
programmatic, browser-isomorphic library (`require('@pryv/account-backup').Backup`
over pluggable `StorageWriter` + `StateStore` adapters), and a sample
browser webapp (`pryv-account-backup-webapp`) ships on the same core
modules.

- **Two flavours**:
  - **CLI (complete)**: covers every read-side resource: account
    info, public + private profiles, app profiles, streams tree,
    accesses (current snapshot + `accesses-all` revoked/expired +
    opt-in per-access version history), events (monthly-chunked initial
    + incremental via `events.get?modifiedSince=T`), audit log, HF
    series data points, webhooks, attachments, plus a per-file sha256
    integrity manifest.
  - **Webapp** (v0.2.0, on the library from v0.7.0): the same
    read-side resources (attachments and access history are opt-in, HF
    series and webhooks opt-out), except the sha256 manifest, which
    stays CLI-only. Route non-technical subjects here; route one who
    needs the manifest to the CLI.
  - **Neither completes a second factor** (checked in library v0.9.0 and
    webapp v0.2.0: both sign in with username and password, and the
    sign-in stops when the account has MFA active). Plan how you answer
    such a subject's request.
- **Audit-as-events (v0.6.0+)**: audit is fetched via the standard
  events API on the `:_audit:*` store streams
  (`events.get?streams=[':_audit:accesses',':_audit:actions']`), not
  the dedicated `audit.getLogs` route, which was **removed** from
  open-pryv.io on 2026-06-15. **v0.6.0 is the minimum required tool
  version** against current deployments; v0.5.0 and earlier produce
  empty/404 audit sections.
- **DSAR completeness shipped** (v0.4.0 2026-05-27 → v0.5.0 2026-06-13
  → v0.6.0 2026-06-15). The earlier gaps (single-shot events, no audit
  / HF / webhooks, no access history, v1-only `/followed-slices`) are
  all closed; `proposals/account-backup-dsar-completeness.md` is
  `Status: SHIPPED`, all chips discharged. See
  [`../context/account-backup-coverage.md`](../context/account-backup-coverage.md)
  for the per-data-type matrix.
- **Compliance role**: GDPR Art.15 (right of access) + Art.20 (data
  portability) substrate. Subject-runnable, no operator dependency
  for routine DSARs (the subject has their own credentials).
- **Operator security note**: `profile_private.json` carries the
  subject's MFA enrolment (`profile.mfa` as `{ method, content, totp:
  { confirmedAt, algorithm, digits, periodSeconds } }`) but no usable
  MFA secret: since open-pryv.io 2.0.0-rc.27 (`7ce9ea6f`) the
  private-profile read leaves out the encrypted TOTP secret, the replay
  step and the recovery-code hashes. Treat any backup as confidential
  personal data (it can hold the SMS phone number); it is not MFA-bypass
  material.
- **Restore path** stays experimental + CLI-only, audit / webhooks /
  accesses are deliberately not replayed; HF series + multi-attachment
  round-trip is the known-lossy edge.
- **Informational gaps (no chips)**: jurisdiction-per-host inference
  for CMC counterparties is implementer-side (no host-to-country
  registry in the API).

### `encryption-at-rest-secrets`

AES-256-GCM encrypted storage for operator-supplied secrets in the
platform DB (rqlite). HKDF-derived key from `auth.adminAccessKey`,
per-key purpose label (TLS certificate and ACME account keys: from
`letsEncrypt.atRestKey`).

- **The at-rest key of the certificates rotated** (open-pryv.io
  2.0.0-rc.114):
  `letsEncrypt.atRestKeyPrevious` holds the former key while
  `letsEncrypt.atRestKey` changes; rows under it are read, and the
  `certRenewer` core seals them again under the key in effect at its
  start `[ARKP1]`, `[ARKP10]`. `bin/certificates.js status` reports the
  key each row opens under; `drop --yes [--account]` removes the rows for
  a fresh issuance after an exposure (recorded as
  `admin.cli.certificates.delete`) `[CRTC2]`..`[CRTC4]`.

- **After an exposure: revocation and account deactivation**
  (open-pryv.io 2.0.0-rc.115): `bin/certificates.js
  retire --account <url> --yes` deactivates the named ACME accounts of
  the account row (RFC 8555, section 7.3.6) and `retire --certificates
  <folder> --yes` revokes the former certificates set aside (reason
  `keyCompromise`, signed with each certificate's own key), refusing a
  certificate still live or served; recorded in the platform trail as
  `admin.cli.certificates.deactivate` / `.revoke` (URLs, serials, names,
  outcomes, never a key; refused before any act when the record cannot be
  written) `[CRTV1]`..`[CRTV7]`. `drop --yes --hostname <name>` and `drop
  --yes --account-only` narrow a drop `[CRTC7]`, `[CRTC8]`; `status`
  prints the stored account URLs and the fingerprints of the two at-rest
  keys, computed on their decoded bytes `[CRTC9]`, `[PLCF5]`.

- **The key root** (open-pryv.io 2.0.0-rc.108): every key derived without a dedicated setting (stored
  tokens and session ids, TOTP secrets, the erasure ledger, transfer
  identities and links, store-key hashes, SMS destination counters,
  telemetry credentials) comes from `auth.keyRoot` when it is set, else
  from `auth.adminAccessKey` `[KRT1]`. A root equal to the former admin
  key gives every key byte for byte, so the admin key rotates with no
  migration `[KRT2]`, `[KRT5]`, `[KRAC1]`. The platform store row
  `key-root/check` (a 16-hex check value, written once by the first core
  of the release, never by a CLI) makes a core with another root refuse
  to start `[KRG1]`..`[KRG6]`. Optional in that release (a warning while
  unset, `[KRT4]`, `[CKKR1]`), not changeable in it; the exposed-root
  remedy is a dedicated key per purpose. Carried by bootstrap bundles
  version 6; generated by `bin/init.js`. From open-pryv.io 2.0.0-rc.111 it
  can be changed by a declared change (`bin/keys.js change-root`, the row
  holding both check values meanwhile): tokens, platform secrets and
  telemetry credentials move to the new root, the pinned TOTP,
  transfer-identity and ledger keys stay those of the former one
  `[KRC2]`, `[KRCA1]`, `[KRCA5]`.

- **Secrets in the platform store** (open-pryv.io 2.0.0-rc.109; master `b8cf7ee0`): a
  third-party credential held in the platform configuration store is
  sealed in the version 2 envelope (AES-256-GCM, the key, the core and the
  row's time in the authenticated data, the plaintext padded to a multiple
  of 256 bytes) `[PSEC1]`, `[PSEC3]`. A secret of the whole platform (the
  SMS provider's endpoints) under a key derived from `auth.keyRoot` (never
  from the admin key: no write while `auth.keyRoot` is unset); a secret of
  one core (its SMTP credential, its mail service key, its own SMS
  endpoints) under a key derived from that core's new `core.secretsKey`,
  which the other cores do not hold `[PSEC4]`, `[PSECA]`. A key check
  tells "sealed under another key" from a damaged envelope; a row that does
  not open is never applied and never fails a boot `[PSMG2]`. Never
  answered by a route, kept in the history, an export, an audit record, a
  log or the boot cache in clear: a fingerprint instead `[PSRW6]`,
  `[PSRWA]`, `[PSBK1]`.

- **Sign-in client secrets, telemetry headers, re-key** (open-pryv.io 2.0.0-rc.110; master `784cb817`): a core's third-party sign-in providers are a secret of that core,
  each issuer sealed with its client secret `[PSSO2]`, `[PSSO4]`; the
  telemetry headers row is sealed with the endpoint it was entered for and
  sent to no other `[PSOH1]`, `[PSOH3]`. Every change of a secret row goes
  through one function that never overwrites a row it could not open
  `[PSECL1]`..`[PSECL4]`; shell commands seal the rows again from a former
  key root or `core.secretsKey`, read from a private file, never printed
  `[PSRK1]`..`[PSRK4]`.

- **OpenID Connect signing keys, the OAuth extension's options** (open-pryv.io 2.0.0-rc.111): `oauth.signingKeys`
  can be one platform secret row, sealed under the key root: RSA-3072 private keys generated on a core, never taken
  nor returned by a route (`kid` and RFC 7638 thumbprint instead), read at each use so every core publishes the same
  JWK Set `[PSSK5]`, `[PSSK6]`, `[PSSK10]`; rotated by acts whose waits the core enforces `[PSSK11]`; refused
  while a change of the key root is declared, unless forced `[PSKR2]`. `oauth.extensionOptions` is an early
  platform secret applied at the next start of the workers `[PSXO1]`.

- **Compliance role**: protects secrets (Let's Encrypt account keys,
  observability provider licence keys, future CMC keys) at rest.
- **Envelope versions** (read since open-pryv.io 2.0.0-rc.86, written
  since 2.0.0-rc.90): a second envelope version authenticates the row
  that holds it (an envelope moved to another row of the same purpose
  fails to decrypt) and pins a 16-byte tag; 2.0.0-rc.86 to rc.89 read
  both versions and wrote the first, so a core of the previous release
  kept reading every row during an upgrade and after a rollback.
  open-pryv.io 2.0.0-rc.90 writes version 2 (the first only on explicit
  request): every core of a platform must run 2.0.0-rc.86 or later
  before it is deployed on any of them, and going back to a release
  before 2.0.0-rc.86 is not possible without restoring the rows. Rows already stored are rewritten
  when written again; a restore under another user id re-binds the
  account-transfer identity to the new id `[RSER16]`. The version 2
  envelope binds an authenticator (TOTP) secret to its purpose key, not
  to its account. Tests: `[AREV1]` to `[AREV3]`.
- **Access tokens and session ids** (from open-pryv.io 2.0.0-rc.92):
  the same version 2 envelope holds the encrypted copy of each stored
  access token and personal session id, in the user-data store, under
  keys derived from `auth.accessTokensKey` (else
  `auth.adminAccessKey`). See `access`. In the same release it also
  holds each access's stored `integrity` value (bound to the account)
  and the endpoint of a pending revoke notice to a peer platform (bound
  to the notice), under two more keys derived from the same root. From
  open-pryv.io 2.0.0-rc.94, with no new key, it also holds the
  token-bearing peer endpoints of each cross-account relationship
  access (bound to the account and the access row), each webhook
  signing secret (bound to the account), the credential strings of a
  pending CMC retry record (bound to the account and the record), and
  the credentials of the account-delegation records (bound to the
  account, the record and the field).

### `encryption-at-rest-user-data`

Modular encryption-at-rest for the full user-data surface (events,
attachments, series, audit, platform DB), delivered by the
`container-encrypted-volume` companion. It provisions and mounts an
encrypted volume inside the container on boot and points the data roots
at it, so the application stores ciphertext at rest. Two pluggable seams:
storage **backend** (LUKS reference + gocryptfs; near-native AES-NI) and
**key provider** (`env` / `file` / `exec` / `clevis` for TPM2·Tang·PKCS#11
/ `aws-kms` envelope). Layered onto the stock image at build time; opt-in
via one switch; no application code change.

- **Compliance role**: a switch-on mechanism to encrypt and decrypt
  user PHI/PII at rest (HIPAA §164.312(a)(2)(iv); GDPR Art.32(1)(a)) with
  breach-safe-harbor-grade volume encryption (NIST SP 800-111). Key
  custody stays with the operator (or an identity-bound KMS/TPM, so no
  copyable key is held), which is intrinsic to the control; rotation uses
  LUKS key-slots (no bulk re-encrypt).

### `letsEncrypt-integration`

Built-in ACME client that issues + renews certificates, replicates
across cluster via rqlite, hot-swaps via cluster IPC. Opt-in
(`letsEncrypt.enabled`, off by default); the core serves HTTPS only when
`http.ssl.keyFile` / `http.ssl.certFile` are set, and the integration
keeps the certificate behind those paths issued and renewed. Without
`http.ssl.*` the core serves plain HTTP and TLS belongs to your
reverse proxy. The core sets no TLS version or cipher options of its
own: Node.js defaults apply (TLS 1.2 floor on Node 24).

- **Compliance role**: TLS guaranteed-fresh when enabled; encryption-in-transit
  (GDPR Art.32, HIPAA-Security 164.312(e), ISO 27001 A.8.24).

### `data-residency`

Per-user data-residency choice across a Pryv platform that spans multiple
hostings (different countries / cloud regions / on-premise locations).

- **Hostings model**: a Pryv platform can publish a `hostings` config that
  groups its cores into zones → hostings. Each core carries a `hosting`
  label set at bootstrap time (`bin/bootstrap.js --hosting <region-label>`).
- **Discovery API**: `auth.hostings` (under `/reg/hostings`) returns the
  available zones / hostings / cores hierarchy so a registration UI can
  show the choice to the end-user.
- **Assignment**: at registration, the end-user (or the implementer's app
  acting on their behalf) picks a hosting. The chosen core hosts that
  user's data permanently. `system.users.get` exposes the per-user
  `hosting` field so the implementer can show "your data is in <region>"
  in the app. From open-pryv.io 2.0.0-rc.90, a
  registration naming a hosting that no available core serves is refused
  (`400 invalid-parameters-format`, `data.reason` `hosting-unknown` or
  `hosting-unavailable`) before anything is reserved, instead of being
  created on the core that received it; a core without a hosting label is
  the hosting `default`; a registration without a hosting goes to any
  available core. From open-pryv.io 2.0.0-rc.108, on a platform without `dns.domain`, a registration
  for the hosting of a core whose address the receiving core does not know
  yet (a core that joined moments ago) answers `503
  cross-core-registration-failed` and is not created, where it could be
  created on the receiving core for up to 30 s after the join; `/reg/hostings`
  lists such a hosting as unavailable `[DLRF1]`, `[DLCU1]`.
- **Hierarchy in the platform store; closed cores** (open-pryv.io
  2.0.0-rc.106): the hierarchy can be
  held once for every core (platform configuration key `hostings`, owner
  only with a recent second factor; it replaces each core's files'
  hierarchy, a change that would leave a core's hosting or an active
  administrator grant's scope out is refused), while `core.hosting` stays in
  each core's files; an administrator can close a core to new accounts
  (`PUT /system/admin/cores/:coreId/availability`, permission
  `cores:availability`), and `/reg/hostings` then counts it as unavailable.
- **A core's own hosting as a row of that core** (open-pryv.io
  2.0.0-rc.107): `core.hosting` may also
  be held in the platform store as a row of the core concerned, written only
  from a grant at scope platform holding `config:security`, with a recent
  second factor, and only to a hosting of the hierarchy; it moves no data
  but changes the hosting the platform lists for the core (registrations
  naming a hosting, scoped grants) `[PCR5]`, `[PCK6]`.
- **Two policies the implementer chooses between**:
  1. **End-user choice**: implementer's registration UI presents the
     available hostings; user picks. Useful for consumer apps where
     subjects assert their own residency preference (e.g., "store my
     data in Switzerland").
  2. **Operator / regulatory routing**: implementer's app auto-routes
     to a hosting based on contract / jurisdiction / regulatory rules
     (e.g., EU subjects → EU hosting; French health data → HDS-certified
     French hosting). End-user doesn't see the choice.
- **Compliance role**:
  - **GDPR Art.3 / Ch.V**: data-residency choice satisfies "where is the
    data" both as territorial-scope determination and as transfer control
    (no Art.44-50 international transfer if user data never leaves the
    chosen hosting).
  - **HDS (France)**: French health data routed to an HDS-certified
    hosting + French jurisdiction.
  - **Swiss nLPD**: Swiss data routed to a CH hosting + CH jurisdiction.
  - **HIPAA-Security** (when applicable), US data routed to a HIPAA-aware
    hosting.
- **Single platform, multiple hostings**: this is the key, it's one
  logical Pryv platform (one `auth.hostings` namespace, one user
  registration surface) backed by multiple physically-distributed cores.
  The implementer doesn't run separate deployments per jurisdiction.
- **Guarantee level, core-level**: the residency guarantee is
  enforced by the architecture itself, not by per-event tags or
  admission checks. **Cores share no event/stream/audit data with
  each other**, the only horizontal data is PlatformDB, which
  carries a strictly limited set: `user-core/<username>` lookups,
  `emailIndex/<email-hash>` uniqueness, DNS records, TLS materials,
  and since open-pryv.io 2.0.0-rc.58 the external-id rows
  (`ext-id-ns/*` namespaces, `ext-id/*` blinded id to core id, see
  `external-id-index`). The short-lived sign-in request state and the
  MFA sessions are not in it: they live in `cluster_kv`, an in-memory
  store of each core's master, never replicated. No event content, no streams,
  no attachments, no audit. So a user assigned to an EU core has
  *all* their events, streams, accesses, audit log, attachments
  exclusively on that EU core's storage. Cross-region data
  movement is **not a Pryv-native primitive**; moving a user
  between cores requires operator action (`bin/backup.js` on the
  source core + `--restore` on the target). Recorded with full
  detail in
  [`../context/core-affinity-architecture.md`](../context/core-affinity-architecture.md).
- **No intermediary in the data path**: client ↔ core data flow
  is direct over TLS, no Pryv-shipped reverse-proxy, API gateway,
  CDN, or backend hop. Each core terminates TLS itself (the optional
  ACME integration runs the cert on the same Node process serving
  the API + HFS). Operators *can* place a reverse-proxy in front
  (sample nginx config in
  `open-pryv.io/docs/nginx-ingress-sample.conf`) but that's an
  operator choice + an operator-side compliance concern, not a
  Pryv-native intermediary. The residency story therefore extends
  to "no third party in the read/write path that could log,
  cache, or replicate data" by default.
- **CMC-counterparty consideration**: when an EU user shares a
  stream with a US user via the Cross-Modular Capability primitive,
  the US user's client connects to the **EU user's `apiEndpoint`**
  (the EU core). The EU data does *not* replicate to the US core,
  it's fetched on-demand by the US client. From the EU
  subject's regulator (GDPR Art.44), this fetch *is* an
  international transfer, but the data-at-rest residency is
  preserved (no copy in the US).

### `multi-core-mTLS`

Bootstrap CLI issues passphrase-encrypted bundles; new cores join over
mTLS-protected Raft. PlatformDB pre-registration + DNS auto-publish.
Since open-pryv.io 2.0.0-rc.86 a bundle's version, salt and nonce are
authenticated with its content (pinned 16-byte tag); a joining core must
run that release or later to read it, while bundles of earlier releases
are still read `[BNEV1]`. From open-pryv.io 2.0.0-rc.90, a newly created cluster CA is limited to end-entity
certificates (`pathlen:0`, signs certificates and CRLs only) and node
certificates state their purpose (end entity, digital signature, TLS
server and client authentication) `[CLCX1]`..`[CLCX3]`; existing CAs and
certificates are unchanged.

- **Cluster credentials** (open-pryv.io 2.0.0-rc.93; opt-in on existing
  platforms, turned on for new installs made by `bin/init.js`):
  `storages.engines.rqlite.auth.{password,username,enforce}` puts HTTP
  basic credentials on every platform database call and starts the
  embedded rqlited with `-auth` / `-join-as` (`/readyz` stays open);
  `cluster.peerKey` + `cluster.peerAuth: adminKey | signed | signed-only`
  signs the calls between cores (delegation invite, controlled-account
  creation, external-id holds check) with HMAC-SHA256 over destination
  host, method, path, body and time instead of sending the admin key;
  `signed-only` refuses the admin key on those routes and on the
  forwarded registration, which is signed with the same key. Bootstrap
  bundle version 4 carries both secrets to a core added later (version 3
  still read).
- **Bundle version 6** (open-pryv.io 2.0.0-rc.108): carries `auth.keyRoot` (`platformSecrets.auth.keyRoot`)
  when the issuing core has one; a joining core on an earlier release
  refuses it (upgrade the joiner first). A bundle plus its passphrase then
  holds the key root too, which cannot be changed in that release: after
  an exposed bundle, the stored data is moved to dedicated keys (see
  `encryption-at-rest-secrets`).
- **DNSless join** (open-pryv.io 2.0.0-rc.108): a core without `dns.domain` has no DNS discovery; the
  bundle (still version 6, optional field `rqlite.joinAddresses`) carries
  the issuing core's Raft address (`core.ip:<raft port>`), written on the
  new core as `storages.engines.rqlite.joinAddresses`, through which it
  joins over the same mTLS `[DLJN3]`, `[DLJN8]`, `[DLJN9]`. A bundle
  that gives no way to join is refused before the ack (token unused)
  `[DLJN6]`; a failed first join is retried at the next start from a
  cleared Raft data dir (`join-pending` marker), for DNS joins too
  `[DLJN4]`, `[DLJNC]`. Only the issuing core's address is carried: it
  must be reachable at the new core's first start.
- **Join by certificate request, node certificates renewed by each core,
  `remove-core`** (open-pryv.io 2.0.0-rc.114): bundle version 8 is a request ticket (no platform
  secret, no node key); the joining core generates its key and gets its
  certificate and the platform secrets from the CA holder
  (`POST /system/admin/cores/join`), encrypted to its own ephemeral key
  and the join token `[SCJN1]`, `[BV81]`, `[BE8J12]`. Node certificates
  live `cluster.ca.nodeCertDays` (30 days by default) and each core
  renews its own by proof of possession (`POST /system/admin/cores/cert`)
  under a node certificate ledger (`node-certs.json`: one new key per
  certificate, one live line per core id) `[SCCR1]`, `[NCLG3]`,
  `[CJMT2]`; `reissue-cert` / `request-cert` for an expired certificate
  `[CJMT4]`; `bin/bootstrap.js remove-core` stops a core's renewals and
  removes its Raft node, row and DNS entries `[RMCR1]`, `[CJMT5]`. The
  CA holder must be upgraded first, read its CA directory as the
  server's user, and stay up (down two thirds of the lifetime, the
  other cores' certificates start to expire).
- **Compliance role**: high availability (GDPR Art.32 §1(b) "ongoing
  CIA"); inter-core authentication separate from end-user auth.

### `observability-provider`

**Allow-list telemetry emitter**. The primitive is a single
choke point at `components/business/src/observability/` that
constructs every datapoint from a compile-time allow-list
(`schema.ts`) and ships it over OTLP/HTTP. No vendor or
OpenTelemetry SDK runs in the process and nothing is
auto-instrumented, so the emitted surface is a property of our
source rather than of an external agent's defaults. Any
OTLP-ingesting backend can be the destination, including an
OpenTelemetry Collector the operator hosts themselves; the
posture is identical whichever is chosen, because the curation
happens before egress.

- **Compliance role**: monitoring (ISO 27001 A.8.16) without
  leaking PII to the backend.
- **Emitted surface (complete)**: per-API-method call counts,
  duration histograms and error counts, labelled only with
  `method.id` (from the platform's own API method registry),
  `status.class` and `error.code` (from the published error id
  list); service name, service version, **machine hostname** and
  worker index as resource identity; and, for server-side faults
  only, the error class, a hard-coded message chosen by error
  code, and a stack rebuilt from repository-relative frames. Plus
  `telemetry.dropped`, which counts datapoints the emitter
  refused, by reason, and (from open-pryv.io 2.0.0-rc.90) `audit.records.lost`, which counts audit records
  that could not be written, labelled only with
  `audit.record.kind` and `audit.loss.reason`.
- **Anonymity controls**: error reports are aggregated by fault
  and stamped at the reporting interval, not the instant of
  failure; the instance id is the machine hostname and is never
  derived from the service URL or DNS domain (user-facing hosts
  are `<username>.<domain>` in DNS-based deployments). Claim:
  anonymous by construction, with a residual correlation risk at
  very low traffic volumes.
- **Excluded by construction**: request URLs, query and route
  parameters, bodies, headers, usernames, record identifiers,
  log records and error **message** text, none has a key in the
  schema, so no code path can emit them. Validation runs on every
  datapoint before buffering; anything outside the vocabulary is
  dropped and counted rather than sent.
  ⚑ **Correction of record**: before 2026-07-27 this primitive was
  an in-process vendor agent whose scrubbing config lived in a
  file the agent does not discover, so it was inert and
  deployments ran on vendor defaults. See
  `context/subprocessor-posture-and-data-flow.md` for the full
  correction, and for why the agent was removed rather than
  reconfigured.
- **No-op when disabled**: every entry point returns immediately
  when no emitter is attached, so callers can invoke them
  unconditionally with zero overhead.

### `CMC`

`components/cmc/`. Federation fabric: cross-platform consent flows,
typed `consent/*` event lifecycle, capability accesses, bidirectional
shared accesses, scope-update via composite-id `accesses.update`.

- **Compliance role**: cross-account / cross-organization consent +
  data sharing primitive. Critical for any data-governance scope.
- **Member accesses bounded by the grant as it stands** (open-pryv.io
  2.0.0-rc.110): a group account's member access is bounded by the
  patient's consent grant read on the patient's core when the member asks,
  not by the offer as first accepted `[GAB1]`, `[GAB2]`; an offer holding a
  `none` mask is refused when written `[VRNM1]`.
- **Relationship reach** (open-pryv.io 2.0.0-rc.111; off unless
  `cmc.reach.enabled`): a consent
  term, `reach`, set only when the offer and the accept both say so on a
  delegable offer, and withdrawn alone by the accepting account's scope
  update `[RCH1]`, `[RCH4]`. With it, an access of the requesting account
  holding the feature permission `relationshipReach: allowed` (never held
  by default) lists its relationships by ids carrying no identity
  (`cmc.reachRoster`) and obtains read-only accesses of two hours at most on
  the accepting account within the grant as it stands (`cmc.reachAccess`),
  named after the requesting account and its application `[RRO5]`,
  `[RAS1]`, `[RAS2]`; on such a relationship every access created through
  the grant must name who it is for `[RST5]`. Registry OAuth clients'
  accesses read nothing under `:_cmc:`; their entries on app scope streams
  only designate the relationships they may reach `[RFO8]`, `[RFO13]`.
- **Details**: [`../context/cmc-consent-primitives.md`](../context/cmc-consent-primitives.md).

### `data-types`

Canonical `class/format` JSON Schemas at
`https://raw.github.com/pryv/data-types/master/dist/event-types.json`.
Includes `consent/*`, `notification/*-cmc`, `message/chat-cmc`.

- **Compliance role**: standardised data semantics; auditable type
  conformance; structural-accuracy enforcement at ingest
  (Art.5(1)(d) layer 1).
- **Server-side validation**: `events.create` AND `events.update`
  validate the content of every event whose type is in the
  catalogue against that type's schema; a violation is rejected with
  HTTP `400`. No truncation. **A type that is not in the catalogue is
  accepted with any content** `[ETD1]` (a free type: the catalogue
  validates, it does not restrict, and no setting refuses unknown
  types), except on a core that has not been able to load its
  catalogue since it started, which refuses it with `400` until it
  does `[ETD2]`, `[ETD3]`, and for a `series:` type. Backed by **`ajv-draft-04`** + `ajv-formats` under the
  `components/utils/src/jsonValidator.ts` façade (validation
  errors are reshaped to the legacy `z-schema` wire-shape for
  back-compat; consumers don't need to care).
- **What the validator enforces**: everything expressible in JSON
  Schema draft-04, `type`, `required`, `enum`, `pattern`,
  `properties`, `additionalProperties`, `minimum` / `maximum` /
  `exclusiveMinimum` / `exclusiveMaximum`, `minLength` /
  `maxLength`, format strings. Event content is validated as given:
  the string `"42"` fails a `number` type. Only the values of a
  series are converted to their type before they are stored
  (`components/business/src/types/basic_type.ts`).
- **Built-in default**: `components/business/src/types/event-
  types.default.json` (mirroring upstream `pryv/data-types`) is
  bundled; a core validates against it until its catalogue is loaded
  (`service.eventTypes` is required at boot). **Bounds usage is sparse in defaults**, only `mood/rating`
  (0..1) and `note/*` (4 MB `maxLength`) declare numerical or
  length limits. Physical-measurement types (`mass/kg`,
  `temperature/c`, `pressure/mmhg`, `frequency/bpm`, …) ship as
  `"type": "number"` with no bounds, so the operator opts into
  strictness by extending via the custom-catalogue model.
- **Extension model, no fork required.** Implementers needing
  custom event types (e.g., niche health measurements not in the
  upstream catalogue, FHIR-R4 bindings, regulated-deployment-
  specific schemas) maintain a **sibling data-model repo**,
  publish a merged catalogue to a URL, and point
  `service.eventTypes` at that URL. The server fetches it at
  startup and applies it on top of the bundled defaults, entry by
  entry (a type it carries replaces the bundled one whole, the
  others stay;
  `components/business/src/types.ts` `TypeRepository.tryUpdate`).
  **Custom types are first-class**,
  same ajv-draft-04 validation pipeline, same canonical
  serialisation in `events.get`, same portability in
  `events.json` exports. The **HDS data-model exemplar** declares
  28 `minimum` / 23 `maximum` / 7 `pattern` constraints across
  its health-data types, the working reference for how to
  tighten structural-accuracy guarantees beyond the defaults.
  Full extension-pattern detail + HDS exemplar in
  [`../context/custom-event-type-catalogues.md`](../context/custom-event-type-catalogues.md);
  structural-vs-semantic accuracy split in
  [`../context/data-accuracy-structural-vs-semantic.md`](../context/data-accuracy-structural-vs-semantic.md).

### `app-web-auth3`

The customer-facing consent / auth / register / password-reset web
page template. Forked + rebranded per platform.

- **Compliance role**: the consent UX surface. The technical consent
  record lives on the back-end (access + `consent/request-cmc`); the
  UI must surface it correctly per Art.7(2) (presented in clear plain
  language, distinguishable, etc.).

### `delegation`

Owner-equivalent control of one account by one or more **delegate accounts**,
implemented as a plugin (reserved `:_delegation:*` stream-id namespace + guard
hooks; `open-pryv.io/components/delegation/`), not a storage engine — all state
lives in the controlled account's standard per-user storage.

- **Delegate token**: a personal-class, session-backed token minted on the
  controlled account. It carries full owner authority over that account's data
  with ONE exception — it can never remove a delegation.
- **Genuine-login detach gate**: dissolving a delegation requires an
  interactive login on the controlled account (a `type:'personal'` access with
  NO forge-protected `clientData.delegation` marker). The marker's absence — not
  the token type — proves a genuine login; the marker is forge-guarded on
  create and update, so no delegate can forge one or tear a relationship down.
  Teardown on the controlled account is authoritative; the delegate's mirror is
  advisory.
- **Handshake**: controlled-account-initiated invite → delegate accept/refuse;
  the only no-credential step is the operator-admin-key-gated invite, everything
  after rides forge-protected marker accesses. Create-from-delegate provisions a
  fresh controlled account (optional email/password seed). Same-core and
  cross-core (same platform). From open-pryv.io 2.0.0-rc.93 both listings
  (`delegations.listDelegates`, `delegations.listControlled`) name how each
  relationship was made: a read-only `origin`, `created` or `attached`, set
  by the core (derived from the timestamps for relationships made earlier).
- **Credentials of the records sealed at rest** (open-pryv.io
  2.0.0-rc.94): the
  notify endpoint on the controlled account's record, the control
  endpoint (it mints delegate tokens) and, during an invite, the invite
  capability URL on the delegate's record are stored sealed with the
  access-token key, bound to the account, the record and the field; no
  API result ever returned them. Records of an earlier release are
  sealed at their first read or by `node bin/access-tokens.js
  seal-records`; `status`, `rekey` and `unprotect` cover them. A value
  that does not open reads absent and that delegation is made again.
  Backups carry them sealed. Still in clear: earlier versions
  (`versioning.forceKeepHistory`) and whole deletion records
  (`versioning.deletionMode: keep-everything`) written before the
  upgrade. See `iso-27001.A.8.5`.
- **One level only** (open-pryv.io 2.0.0-rc.98): a delegate token is refused a delegate token for, an invite
  acceptance for, and the creation of, an account controlled by the account it
  manages (`403 delegation-chain-not-allowed`, also in a batch call); the
  account's own sign-in still can `[DCN1]`..`[DCN6]`. Every client-facing
  delegation method is classified at boot `[DCN7]`. The same release lists the
  accesses the plugin keeps (control and notify channels, invite capability,
  delegate token) without `token` and `apiEndpoint` to every caller but the
  access itself `[DNT1]`..`[DNT3]`, reserves app ids starting with
  `delegation:` at sign-in and registration `[DRAP1]`, `[DRAP2]`, and refuses a
  client-written `clientData.delegation` also with delegation off `[DFRG2]`.
- **Attribution**: audit on the controlled account stamps `content.delegation`
  and attributes each delegate's actions under its own delegate-token stream
  (same-core + cross-core parity). `accessInfo` exposes an additive `delegation`
  field.
- **Apps granted through a delegation**: a delegate can grant an app an
  ordinary `app` access on the controlled account (the app never holds the
  delegate token). Such an access carries a server-stamped lineage attribute
  (`clientData.delegation.kind: 'delegated-child'`, reported by `accessInfo` as
  `grantedVia: 'app'`), its actions are audited with the delegate named, and
  detach revokes it. OAuth2 consent and CMC grants refuse delegation-derived
  tokens.
- **Compliance role**: the technical mechanism for a party to act on behalf of
  an account holder — parental holder of responsibility (GDPR Art.8), personal
  representative (HIPAA §164.502(g)) — with per-actor audit attribution and
  owner-reclaim by genuine login. See
  [`../context/delegation-model.md`](../context/delegation-model.md).

### `account-auto-deletion`

Whole-account deletion at a date or after a period without use, with reminder
mails (open-pryv.io 2.0.0-rc.66, `8521c8d5`; per-core block
`account.autoDeletion.*`; `components/api-server/src/methods/helpers/autoDeletionSweep.ts`).

- **Two sources of a schedule**: the holder's own setting
  (`account.getAutoDeletion` / `account.setAutoDeletion`, personal token; `date`,
  `inactivity` within the operator's bounds, `never` or `default`), or the
  operator's inactivity preset (`account.autoDeletion.inactivity.defaultDays`,
  default none: nothing is deleted). A holder can schedule a deletion only where
  `user-account.delete` lists `personalToken` `[ACST10]`; arming or bringing the
  deletion nearer needs the account password `[ACST3]`, a delegate can read but
  not set it `[ACST5]`. A preset covers plain accounts with an email address on a
  core that sends mail, never group accounts or accounts under a delegation
  `[ACST14]`, and its clock starts the day it first applies `[ACXP2]`.
- **Activity**: the latest `lastUsed` of the account's `personal` accesses, a
  delegate's own token included; `app` accesses only with
  `account.autoDeletion.inactivity.countAppUse` (default false, since
  2.0.0-rc.81) `[ACST20]`; `shared` accesses never count; a sign-in records
  `lastUsed` `[ACAC1]`, `[ACAC2]`, `[ACAC7]`, `[LGLU3]`. Needs
  `accessTracking.isActive` (a preset without it refuses the boot `[CVAD3]`).
- **Notice**: confirmation mail on every change `[ACST15A]`, `[ACST15B]`;
  reminders at 60, 30, 7 and 1 days `[ACXP3]`; no deletion less than
  `reminders.minNoticeDays` (7) after the first notice actually sent `[ACXP8]`.
- **Sweep**: one per core, in the API worker the master designates `[ADSW18]`;
  re-reads activity, runs `auth.delete`'s deletion guards (a refusal holds the
  erasure, mailed once `[ADSW8]`) and erases exactly as `auth.delete` does;
  WARN log line before and after, an `account.autoDeletion.erase` audit row with
  `audit.onUserDelete: keep` `[ADSW17]`; `dryRun` `[ADSW13]`,
  `maxDeletionsPerPass` `[ADSW12]`; an interrupted erasure completes later
  `[ADSW19]`. Since open-pryv.io 2.0.0-rc.90 it reads the
  setting, the schedule and the transfer record again before acting and never
  writes over a change made meanwhile `[ADCLR]`, `[ADCLS]`.
- **Support reset** (open-pryv.io 2.0.0-rc.90):
  `system.autoDeletion.reset` (`POST /system/admin/auto-deletion/clear`, admin
  key) restarts a pending schedule from now, or with `removeSetting: true`
  removes the holder's own one; reasoned, mailed to the holder, recorded in the
  account's trail `[ADCL3]`, `[ADCL5]`, `[ADCL6]`, `[ADCLI]`.
- **Suspension before erasure** (open-pryv.io 2.0.0-rc.106; opt-in `account.autoDeletion.suspension.graceDays`, default 0):
  a due deletion suspends the account (every call with its accesses refused,
  `account-suspended`, on every transport) and erases it `graceDays` later
  unless the holder calls `account.reactivate`; mails at the suspension and
  the day before the erasure; transfers (not released yet) never suspended
  `[ASUS2]`, `[ASUL1]`, `[ASUR1]`, `[ASUM1]`, `[ASUS10]`.
- **Not covered**: retention of events and streams inside an account (the
  operator's job, `context/data-retention-operator-owned.md`); transfer to a
  beneficiary (implemented, not released, `proposals/account-auto-deletion.md`).
- **Compliance role**: account-level storage limitation (GDPR Art.5 §1(e), PIPEDA
  Principle 4.5, ISO 27701 A.7.4.5, SOC 2 P4.2) and erasure scheduled by the
  data subject (GDPR Art.17, CCPA 1798.105, Swiss nLPD Art.32). Operator page:
  `customer-resources/account-auto-deletion` on pryv.github.io.

### `managed-storage`

Per-account streams and events that the platform owner controls (usage records
of a paid service, budgets, service secrets), in a data store of the account,
`_managed`, reached with `:_managed:` stream ids through the standard API
(open-pryv.io 2.0.0-rc.97, merged `7c37dfc8`, released 2026-12-02; off by
default, `managedStorage.active`). Source: `storages/shared/managedStore.ts`,
`components/business/src/accesses/managedStorePolicy.ts`,
`components/business/src/accesses/platformAccess.ts`,
`components/business/src/managedStorage/retention.ts`; operator page in
open-pryv.io `docs/managed-storage.md`.

- **Kept apart from the account's own data**, on the account's core: its own
  PostgreSQL tables (or database, `storages.managed.postgresql`) or one SQLite
  file per account under its own root (`storages.managed.sqlite.path`, refused
  inside the users directory) `[MGEP20]`..`[MGEP22]`, `[MGES20]`..`[MGES24]`.
  Each core has its own managed location, never shared: the first boot stamps
  it with the core id, and a core finding another core's id refuses to start
  `[MGEP23]`, `[MGES26]`.
- **Explicit only**: a query without `:_managed:` streams never includes it, a
  `*` permission does not cover it `[MGU2]`; the data layer routes every
  spelling of a `:_managed:` id to the store and refuses what this version does
  not carry (attachments, high-frequency series, events across stores)
  `[MGM1]`..`[MGM11]`.
- **Platform accesses**: one root per account (an `app` access named
  `platform:root`, `manage` on `:_managed:`), minted by
  `POST /system/admin/managed-storage/accounts/:username/root` (administrator
  session with `managedStorage:write` and a recent second factor, or the admin
  key), and its children, `shared` accesses carrying the server-owned marker
  `clientData.managedStorage`. They hold managed-store permissions only, never the
  account's own data, no webhook, shared secret or alias; the holder never
  sees, changes or deletes them, and no client can forge the marker
  `[MGR1]`..`[MGR4]`, `[MGC1]`..`[MGC4]`, `[MGV1]`..`[MGV8]`, `[MGU10]`.
- **User policy** (`managedStorage.userAccess.permissions`, platform-wide,
  default `[]`): what the holder's personal token may do on the store, and the
  cap of every access the holder creates, evaluated at each use; a malformed
  value gives nothing `[MSP1]`..`[MSP8]`, `[MSA1]`..`[MSA18]`,
  `[MGU1]`..`[MGU9]`. A managed stream the policy withholds answers exactly as
  an absent one on every events and streams method (no 403) `[MGU11]`; a
  webhook scope of the holder's apps is told of a change only while the policy
  gives that stream `[MGU13]`. From open-pryv.io 2.0.0-rc.98 `streams.get` at `:_managed:` lists the part of the
  store the access may see, without the withheld streams, where it answered 403
  when the policy had no entry for the store root; no read or write right
  changes `[MGU14]`..`[MGU16]`; `bin/admin.js managed-storage root create`
  prints the root's token on production configurations, and refuses before
  minting without an API endpoint `[MGS8]`, `[MGS9]`.
- **Account erasure**: under `managedStorage.onUserDelete: keep` (default) the
  managed data is retained for the platform under a retention record (user id,
  keyed username hash, core, erasure time), read and purged through
  `/system/admin/managed-storage/retained` routes, expired after
  `managedStorage.retentionDays`; `erase` purges it with the account. The
  erasure ledger row says `managedData: none | erased | retained`
  `[MGD1]`..`[MGD11]`, `[MGN1]`..`[MGN7]`, `[MGW1]`..`[MGW3]`. Orphan managed
  data (an id neither live, retained nor being erased) is adopted into retention
  on its second sighting (`origin: 'orphan'`, `deletedAtSource: ledger |
  adoption`), never purged for looking orphaned `[MGO1]`..`[MGO9]`.
- **Audit**: calls made with platform accesses are in the account's own audit
  (the holder reads them in `:_audit:`) `[MGA1]`; the administration routes, the
  CLI acts, the retention pass and orphan adoptions are in the core's platform
  trail (`system.managedStorage.*`, `admin.cli.managedStorage.*`,
  `admin.managedStorage.*`) `[MGS1]`..`[MGS6]`, `[MGN1]`, `[MGN6]`, `[MGW3]`,
  `[MGO8]`.
- **Backup**: `bin/backup.js` carries each account's managed data and, on a
  whole-core run, the retained data, never overwriting managed data the core
  already holds; `--skip-managed` restores without it `[MGB1]`..`[MGB11]`.
  `bin/integrity-check.js` covers managed events `[MGK1]`, and retained data
  with `--retained` or `--user <retained id>` `[MGK2]`.
- **Compliance role**: data the platform owner keeps as controller about an
  account (GDPR Art.5 §1(e), Art.13 / Art.14, Art.15, Art.17, Art.20, Art.30),
  under access control and audit (HIPAA 164.308(a)(4), 164.312(b), ISO 27001
  A.5.15, A.8.10, A.8.13, A.8.15, SOC 2 CC6.5). The services writing it on the
  platform owner's instructions are its processors (Art.28); a partner setting
  its own purposes is a separate or joint controller; Pryv, as software
  provider, is neither (operator reading 2026-12-02, on gdpr.Art.30 with the
  readings of Art.13 / Art.14, Art.15, Art.17 and Art.20 on their rows).

### `platform-administrators`

Administration of a Pryv platform by named Pryv.io accounts holding roles,
beside the shared admin key (open-pryv.io 2.0.0-rc.91 to 2.0.0-rc.96;
`open-pryv.io/components/business/src/admin/`, routes under `/system/setup/*` and
`/system/admin/*`; guides `customer-resources/administrators`,
`customer-resources/admin-roles`, `customer-resources/admin-audit` and
`customer-resources/platform-configuration` on pryv.github.io).

- **Setup and first administrator** (rc.91): a fresh platform's first core
  prints a one-time setup code (130 bits; only its SHA-256 is stored, single
  use, 24 h, 10 tries per 15 min then 429) `[ADCD1]`, `[ADMS2]`, `[ADMS3]`;
  the built-in setup page `/system/setup/` (strict CSP, no external resource)
  makes an existing or new account the first `owner` `[ADMS4]`, `[ADMS19]`;
  registration stays closed until setup is finished (fresh installs only)
  `[ADMS5]`. An upgraded platform is recorded as set up, with no change.
- **Roles and scopes** (rc.91, six roles from rc.92): `owner`, `operator`,
  `support`, `auditor`, `app-reviewer`, `viewer`, each a fixed bundle of
  `<capability>:<action>` permissions `[ADRO1]`, granted at a scope
  (`platform`, `region:`, `zone:`, `hosting:`, `core:`) matched against the
  core's place in the `hostings` hierarchy `[ADSC3]`, `[ADRO4]`, `[ADRO5]`.
  Platform-wide writes (role grants, claim codes, configuration, DNS, mail)
  come only from `platform` grants `[ADRO6]`, `[ADRO7]`. Grants live in the
  platform store keyed by account id, hold no credential, may expire, and the
  last lasting `owner` cannot be revoked `[ADMR3]`, `[ADRO18]`. Granting needs
  `roles:grant` with a recent second factor `[ADMR2]`; a grant names an
  existing account of the core that answers (rc.95) `[ADMR12]`.
- **Claim codes** (rc.91): a platform owner (or the admin key) mints a one-time
  code for a fixed role and scope; whoever claims it signed in with a personal
  token gets the role, once `[ADMS13]`, `[ADMS14]`.
- **Administrator sessions** (rc.91): `Authorization: AdminSession <token>`,
  opened on the account's home core from a personal sign-in (with its second
  factor when `admin.session.requireMfa` applies), stored as a hash only,
  checked against the account's grants on every request on every core;
  sensitive acts need a step-up `[ADMS8]`, `[ADMS9]`, `[ADMS10]`, `[ADMS12]`,
  `[ADSS4]`. A revocation takes effect at the next request `[ADMS15]`,
  `[ADMS23]`. Calls from a browser are accepted only from the platform's own
  portal origin `[ADMS17]`, `[ADMS28]`.
- **No administration through a delegation** (rc.95): a delegate token opens
  no administrator session, claims no role and makes no first administrator,
  and an account with a delegate cannot hold or use a grant `[ADDG1]`,
  `[ADDG3]`, `[ADDG7]`, `[ADDG9]`.
- **The second factor bound to the sign-in** (rc.104, open-pryv.io master
  `5c2a076b`): a session records whether
  its sign-in passed a second factor (`secondFactor`); a password-only sign-in
  that gets back an earlier sign-in's token does not count as having passed it;
  removing an account's second factor ends its administrator sessions on every
  core `[SYPF15]`, `[SYPF16]`, `[SYPF17]`. A session without a second factor
  cannot write the administrators' second-factor requirement into the platform
  store `[SYPF11]`.
- **Per-core local policy** (rc.92): `admin.localPolicy` in a core's own files
  can refuse replicated grants or require a local grant for named permissions
  (e.g. `audit:read`, `users:erase`) on that core `[ADLP2]`, `[ADRO10]`,
  `[ADRO13]`.
- **Break-glass admin key** (rc.91): `auth.adminAccessKeyScope: break-glass`
  limits the shared admin key to core-to-core calls, setup code, claim codes,
  role listing and revocation and status routes; outside `/system` it no longer
  deletes accounts nor reaches `/reg/records` and `/reg/admin/*`. Default
  `full` (unchanged on upgrade); `bin/init.js` offers `break-glass` from rc.93.
- **Platform trail** (rc.92): each core stores its administration acts (who
  acted: admin key, session with account, role and scope, setup or CLI; on
  what; done or refused; no body, token, code or username in clear) in its
  audit storage under the reserved id `platform-trail`; also in the acting
  administrator's and the target account's own trails `[SYAU1]`, `[SYAU3]`,
  `[SYAU5]`, `[ADMR7]`, `[ADMR9]`. Read per core with `GET /system/admin/audit`
  (`audit:read`) `[SYAU6]`; reads of the trail are themselves recorded since
  rc.96 `[SYAU20]`. No retention period by default (as every audit trail);
  chained like every trail from rc.108 (see
  `audit-chain`). From rc.99: an opt-in retention per
  core, `audit.platformTrail.retentionDays` (`null` keeps; 30 to 36500 days;
  configuration files only), applied by a daily pass that records each removal
  in the trail before it (`admin.platformTrail.pruned`; no record, no removal)
  `[PTRT3]`, `[PTRT4]`, and `bin/admin.js audit export` (JSON Lines with a
  SHA-256 manifest, recorded as `admin.cli.trail.exported`) `[PTRE2]`,
  `[PTRE6]`; opt-in `audit.platformTrail.pruneOnlyExported` (nothing removed
  that no recorded export holds) `[PTRW1]`, `[PTRW4]`; `bin/admin.js audit
  prune` (removal by hand, same rules, 30-day floor) `[PTRP2]`, `[PTRP4]`.
- **Lockdown** (rc.92): `admin.lockdown` in a core's own files marks
  capabilities or platform configuration keys as managed elsewhere; it binds
  every caller, the admin key included `[SL11]`, `[SL15]`, `[SL20]`. From
  rc.98
  `admin.lockdown.permissions.refused` also refuses the acts only a listed
  permission allows (`403 admin-lockdown-permission`, `/reg/records`
  included); `dns:zone` is the one that release knows, and the `gitops`
  profile lists it. A release without the setting refuses to start with it.
  From rc.106 `cores:availability`
  too (a core opened or closed to new accounts, the restart of workers
  staying allowed); the `gitops` profile refuses it and lists `hostings`
  read-only.
- **DNS zone** (rc.98): the bare
  domain's records (store row `@`) and the move of a static entry of a core's
  files to the platform store need `dns:zone` (owner only, scope platform,
  recent second factor); guards refuse a write while a core of an earlier
  release runs (`dns-cores-not-ready`), a CAA set stopping the platform's own
  certificate renewal (`dns-caa-blocks-certificates`; from rc.115 the RFC 8657
  `accounturi` pins are judged against the stored ACME account of the
  directory in use `[DNSZ19]`) and an NS set delegating
  away (`would-lock-out`) unless acknowledged; `GET /system/admin/dns/zone` and
  `POST /system/admin/dns/refresh` (`dns:read`, method ids
  `system.dnsZone.get` / `.refresh`) show what a core serves and a digest to
  compare across cores. The platform trail keeps the bare domain's values before
  and after; `bin/dns-records.js` writes its own trail records
  (`admin.cli.dnsRecords.set` / `.delete`).
- **Platform configuration changes** (rc.99): a history of the last 100
  changes with revert (`GET /system/admin/platform-config/history`,
  `config:read`; `bin/platform-config.js history | revert`) `[SYPC22]`;
  `validateOnly` dry runs (`system.platformConfig.validate`, not audited) and a
  write refused when the boot checks of its area would refuse the value
  `[SYPC20]`; new permission `config:security` (owner only, scope platform) to
  write keys marked owner-only and to see the fingerprints of the cores'
  platform-wide secrets `[SYPC21]`, `[MC07C]`; the cores to restart after a
  change of a key read at boot (`restartPending`) and `POST
  /system/admin/core/restart-workers` (`cores:write`, recent second factor,
  refused by the `cores` lockdown, audited as `system.coreWorkers.restart`),
  which replaces a core's workers one at a time `[SYPC23]`, `[SYPC25]`.
  From rc.100 the store also holds the
  sign-in pages, the allow-lists and the portal's address (`service.account`,
  `auth.*PageURL`, `access.*`, `oauth.consentUrl`, `oauth.logoHosts`,
  `portal.site`, `portal.url`, `portal.cors.allowedOrigins`, all owner-only
  with a recent second factor, and `portal.customCapabilities`) `[PCX9]`,
  `[PLCSA]`; a change that would lock the requesting portal out is refused
  (`would-lock-out`) `[PCXA]`; a value a core cannot apply is not loaded there
  (`notApplied`) `[PCB3]`; `POST /system/admin/platform-config/seed`
  (`system.platformConfig.seed`, audited, recent second factor) takes values
  over from a core's files `[PCXD]`, `[PCXE]`.
- **Values of one core** (open-pryv.io 2.0.0-rc.107): rows of one core in the platform store, read over the
  platform rows (`/system/admin/core-config/:coreId`, methods
  `system.coreConfig.list` / `get` / `history` / `set` / `validate` /
  `delete` / `seed`, served by that core only; `bin/platform-config.js
  core`) `[PCR1]`, `[PCR2]`, `[PCC2]`; permissions `coreConfig:write`
  (`owner`, `operator`) and `coreConfig:security` (`owner`), not
  platform-only, given by a grant covering the core `[ADRO22]`, `[PCR3]`;
  `core.hosting` needs `config:security` at scope platform `[PCR5]`,
  `[PCR11]`; lockdown capability `coreConfig` (the `gitops` profile sets it
  `readonly`) `[PCR6]`; writes in the core's platform trail
  (`system.coreConfig.set` / `.delete` / `.seed`, `admin.cli.coreConfig.set`
  / `.unset` / `.prune`) `[PCR7]`, `[PCK16]`.
- **Boot cache and values the boot requires** (open-pryv.io 2.0.0-rc.108): each core's master keeps a signed copy of the store values the core applied
  (`platform.configStore.cacheFile`, mode 600, never a sensitive key nor a secret) `[PCB18]`, `[PCBW6]`, read
  by every process at its start before the store answers, so a core restarted while the store is down runs
  on its last applied configuration `[PCB16]` (a full start of its master only from 2.0.0-rc.113: the file holds
  the mark of a checked start, the key root is checked once the store answers, per-core switch
  `platform.configStore.startWithoutStore` `[SDMS1]`, `[BCRC3]`), and keys read that early can be rows (`integrity.isActive.*`,
  `true` only; per-core log levels, `warn` at the least) `[PCK19]`, `[PCK24]`; removing the row of a value the
  boot requires answers `409 core-config-boot-required` unless forced `[SYPC29]`, and a forced removal is
  recorded with `force: true` `[SYPC31]`, `[PCR12]`; `bin/platform-config.js cache show | clear`.
- **The config file's floor** (open-pryv.io 2.0.0-rc.115): `bin/init.js --files=floor` writes only what a core
  needs before the store answers and the values its first boot requires, the rest being set in the portal as
  rows (`--files=full`, and a scripted run without a `files` answer, keep the complete file; the production
  profiles say `floor`) `[INWF1]`, `[INWF7]`; setup check `sign-in-pages` `[ADSIG]`; `bin/bootstrap.js new-core`
  refuses a store without the values a joining core boots with (`--allow-unseeded-store`) `[BNUS1]`, `[BNCU3]`.
- **Proxied sites and adapter routes as platform rows** (open-pryv.io 2.0.0-rc.108): `hostedSites` and `adapterRoutes` rows, owner only with a recent second factor, applied at a
  restart of the workers `[PSR1]`, `[PSRA2]`; a row only adds proxied sites (`https://` to a public host name,
  fetched through the outbound-call guard, a short header allow-list) `[PSR2]`, `[PSRA7]`; a site name an
  account, a core id or a name of the platform holds answers `409 hosted-site-name-in-use` `[PSRA3]`; a row
  site a core's boot checks refuse is left out there and not advertised `[HSB4]`; adapter route rows hold
  names and paths only, the upstream stays in each core's files `[PSR5]`.
- **Secrets, the mail transport and the second factor by SMS in the store** (open-pryv.io 2.0.0-rc.109): write-only secret keys (`secret: true`), owner only
  (`config:security` / `coreConfig:security`) with a recent second factor, on the existing routes, answered
  by fingerprint only `[PSRW1]`, `[PSEC2]`; per-core rows of a core's SMTP destination (owner only even with
  no credential stored) and credentials, each credential bound to its destination (`409
  platform-config-secret-bound` unless `clearSecrets`) `[PSEC7]`, `[PSEC8]`, `[PSRW3]`, `[PSRWB]`; the SMS
  settings as platform rows, owner only, a core's stricter value staying `[PLCS7]`; `platform.configStore.secrets:
  false` per core `[PSEC9]`, `[PSRW5]`; `GET /system/admin/cores` `secretsKey` / `secretsKeySharedWith`
  `[MC07D]`; `bin/platform-config.js set --secret` (stdin or a private file, never an argument), `secrets
  status`, `seed --with-secrets`, `export --no-secrets`, recorded in the platform trail by fingerprint
  (`admin.cli.platformConfig.set` / `.unset`) `[PSCL1]`, `[PSCL3]`.
- **Sign-in providers, telemetry headers, the guard on platform rows, re-key** (open-pryv.io 2.0.0-rc.110): a core's `sso.*` rows and its provider routes, owner only
  (`coreConfig:security`) with a recent second factor, recorded as `system.ssoProviders.set` / `.delete`
  `[PSSO3]`, `[PSSO5]`; the telemetry headers route, owner only (`config:security` at scope platform), recorded
  as `system.observability.setHeaders` / `.clearHeaders` by count and fingerprint `[PSOH2]`; a platform write of
  a destination guarded as a core's (`leftSecrets` for other cores' rows, never removed) `[PSDG1]`..`[PSDG6]`;
  `secrets rekey` / `core secrets rekey` recorded as `admin.cli.platformConfig.rekey` /
  `admin.cli.coreConfig.rekey` `[PSRK4]`.
- **OpenID Connect signing keys** (open-pryv.io 2.0.0-rc.111): `GET /system/admin/oauth/signing-keys`
  (`config:read`), `POST .../generate`, `.../promote`, `.../retire` (`config:write`, then `config:security` and
  `oauthClients:write` at scope platform, a recent second factor, the lockdown of `oauthClients` or of the key)
  `[PSSK4]`; the generic `PUT` of the row refused (`409 oauth-signing-keys-use-acts`); `force` recorded; audit ids
  `system.oauthSigningKeys.*` and the shell's `admin.cli.oauthSigningKeys.*` (with `.adopt`), by `kid` and
  thumbprint `[PSSK6]`, `[PSSK7]`.
- **Mail templates that carry a one-time secret** (rc.100): written or removed with `config:security` (owner) and a
  recent second factor, `mail:write` alone keeping the other notices
  `[MA61]`, `[MA64]`; placement and host rules (`services.email.templateLinkHosts`),
  a stored row that breaks them replaced by the shipped template at send
  `[MA65]`, `[MA70]`; `validateOnly` (`system.mailTemplates.validate`, not
  audited) `[MA68]`; the platform trail records digests, the secret variables
  and the hosts, never the text `[MA67]`.
- **Account erasure by an administrator** (rc.96): `users:erase` (owner only,
  recent second factor, strict deletion guards, home core only, erasure ledger
  row, recorded by id and keyed name hash) `[ADER2]`, `[ADER3]`, `[ADER4]`,
  `[ADER8]`, `[ADER21]`.
- **Not covered**: the admin key cannot be retired (it is the break-glass
  credential and, while `auth.keyRoot` is not set, the derivation root of
  several keys; from open-pryv.io 2.0.0-rc.108, setting `auth.keyRoot` lets it rotate freely, see
  `encryption-at-rest-secrets`) and in scope `full` keeps every power it had; who receives a
  role, and the custody of the admin key and of claim codes, are the operator's.
- **Compliance role**: privileged access attributed to a named, MFA-capable
  account (ISO 27001 A.8.2 / A.5.15 / A.5.18, SOC 2 CC6.1 to CC6.3, HIPAA
  164.308(a)(3)-(4), 164.312(a)(2)(i), 164.312(a)(2)(ii), 164.312(b)) and the
  record of administration acts (GDPR Art.30 / Art.32).

### `oauth-control-levels`

The operator's policy over which OAuth applications may ask users for consent,
and the validation level shown to users (open-pryv.io 2.0.0-rc.91 to
2.0.0-rc.96; `open-pryv.io/components/oauth2/`; guides
`customer-resources/oauth-app-review`, `customer-resources/oauth-review` and
`guides/publish-an-app` on pryv.github.io).

- **Registration modes**: `oauth.clientRegistration.mode: curated` (the
  default, the operator registers every client) or `delegated` (Pryv accounts
  also register registry clients through the developer API, rc.94, under
  `whoMayRegister: validatedPublishers | anyAccount`); `open` (anonymous RFC 7591
  registration) is refused at boot `[OCVL1]`, `[OCVL2]`, `[OCVL4]`. Under
  `curated` a developer's client is not served `[OCVL19]`; every developer API
  method answers unavailable `[OAPP1]`.
- **Validation level, decided by the server**: App Validated (operator-registered,
  or app review standing), Publisher Validated (owner is a validated publisher,
  or an allow-listed metadata document host), Non-Validated otherwise `[OCVL5]`;
  a change to a reviewed field drops App Validated `[OCVL6]`. Answered in the
  consent offer (`client.validation`) and stamped on the grant
  (`clientData.oauth.client.validation.level`) `[OCVL9]`, `[OCVL11]`.
- **Per-level policies**: `consent: allow | testers | refuse`, `scopeTemplate`,
  `maxGrants` `[OCVL12]`..`[OCVL15]`, `[OCVL22]`; `refuse` also stops the refresh
  of grants already given `[OCVL20]`.
- **Review**: by administrators holding `oauthClients:review` /
  `publishers:review` (role `app-reviewer`), region-scoped, recorded in the
  platform trail `[ADMO2]`, `[ADMO3]`; since rc.96 an administrator cannot review
  its own account's applications or those of an account it is a delegate of
  `[ASEP1]`, `[ASEP2]`, `[ASEP5]`, and from rc.98 those of an account it holds an active membership of, as a
  team member of a group account (`member-of-owner`, `membership-unverified`)
  `[ASEP7]`..`[ASEP9]`, or of an account one of whose members (on that
  account's home core) it is an active delegate of (`delegate-of-member`,
  `member-delegation-unverified`) `[ASEP10]`..`[ASEP12]`.
- **Developer API** (rc.94): personal or delegate token only, secret answered
  once and stored as a hash, limits per account `[OAPP2]`, `[OAPP3]`, `[OAPP5]`.
- **Compliance role**: who vouches for an app on the consent screen (GDPR
  Art.7), credential issuance to third-party apps (SOC 2 CC6.2).

## How to cite primitives in a scope YAML

```yaml
requirements:
  - ref: Art.7
    title: Conditions for consent
    coverage: implemented
    pryv_primitives: [access, permissions, clientData, audit, CMC]
    notes: |
      Access (with permissions + clientData) is the durable consent record.
      CMC carries cross-account consent state transitions. Audit chain
      proves the consent state at any time.
```

The validator checks every `pryv_primitives` entry resolves to a heading
in this document.

## Open items (need primitive doc additions later)

- `accesses.delete` semantics + cascade (events stay or go?).
- `events.update` history + which fields are mutable.
- `streams.delete` + `mergeEventsWithParent` semantics.
- `system.users.delete` end-to-end erasure flow incl. backups.
- Rate-limiting + throttling primitives (relevant to denial-of-service
  controls in ISO 27001 A.8.6). The targeted in-code budgets of
  open-pryv.io 2.0.0-rc.47 and 2.0.0-rc.50 are described in
  `context/rate-limiting-and-dos-protection.md`; not yet a catalogue
  entry.
