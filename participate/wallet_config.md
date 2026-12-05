# Proxi wallet configuration (`proxi.yaml`)

This document describes the configuration profile read by the `proxi` CLI wallet
(`proxi.yaml`). Every tag below was verified against its `viper.Get*` read-site
in the code, so the defaults and semantics reflect the actual implementation.

`proxi` is a simple CLI front end for the Proxima network, intended mostly for
admin tasks and as a demo. Most commands build and sign transactions and talk to
a node over the HTTP API (configured by `api.node_url`). The exception is the
`proxi db …` family, which opens a local BadgerDB directly and does not use this
profile's API settings. The node itself is configured separately — see
[`node_config.md`](participate/node_config.md) for `proxima.yaml`.

## File location and profile selection

- `proxi` loads a profile named **`proxi.yaml`** from the current working
  directory by default.
- The `--config <name>` / `-c <name>` global flag selects a different profile:
  `proxi -c mywallet …` loads `./mywallet.yaml`. (Default name: `proxi`.)
- Environment variables are also read (viper `AutomaticEnv`), so any tag can be
  overridden by its upper-cased env var.
- A profile is created with `proxi config wallet` (see below).

> This file documents the **wallet profile** only. For node (`proxima.yaml`)
> configuration see [`node_config.md`](participate/node_config.md).

## Quick reference

| Tag | Type | Purpose                                                         |
|-----|------|-----------------------------------------------------------------|
| `default_sequencer_id` | hex chain ID | Fallback sequencer used when own / tag-along sequencer is unset |
| `wallet.key_file` | path | Keystore (`.key`) file holding the wallet's private key         |
| `wallet.holder_id` | hex | Optional consistency check against the key file                 |
| `wallet.sequencer_id` | hex chain ID | Sequencer controlled by this wallet (for `seq withdraw` etc)    |
| `api.node_url` | URL | Base URL of the node API `proxi` talks to (legacy name: `api.endpoint`) |
| `api.node_urls` | list of URLs | Witness nodes that confirm the branch the ledger library is proven against; nothing else is fetched from them. Empty disables the check with a warning |
| `api.timeout_sec` | int | Optional HTTP client timeout (seconds)                          |
| `tag_along.fee` | uint64 | Preferred tag-along fee; the sequencer's declared minimum wins if larger |
| `tag_along.sequencer_id` | hex chain ID or `random` | Tag-along sequencer (`random` = pick an active one; falls back to default only when unset) |
| `tag_along.max_fee` | uint64 (motes) | The most ever paid as a tag-along fee; default 1 PROX. A sequencer asking more is refused, not paid |
| `delegate.minimum_cut` | uint (promille) | Delegator cut this wallet requires from a delegation target. Default `900` |
| `consolidate.threshold_prox` | uint (PROX) | `proxi node consolidate` acts once the consumable balance exceeds this, over at least two outputs. Default `300` |
| `consolidate.minimum_balance_prox` | uint (PROX) | Balance the consolidator always keeps in the wallet on plain outputs. Default `100` |
| `consolidate.max_inputs` | int | Outputs one consolidating transaction consumes (2–256). Default `30` |
| `consolidate.compact_at` | int | Fold the outputs into one once this many have piled up, even below the threshold. Default `10` |
| `consolidate.send_to_sequencer` | `own`, hex chain ID or empty | Where the miner sends its rewards and the consolidator what is above the minimum. Default empty |
| `consolidate.autodelegate` | `random`, hex chain ID or `none` | Delegation target of the miner and the consolidator when `send_to_sequencer` is empty. Default `random` |
| `consolidate.target_delegations` | int | Number of delegations the miner and the consolidator build up to. Default `5` (the older key `max_delegations` is read when absent) |
| `consolidate.target_delegation_prox` | uint (PROX) | Size a delegation is grown to before the next one is started. Default `10000` |
| `mine.payout_address` | holder ID or empty | From upgrade 6: every reward to this holder as a plain output, less the inclusion fee, instead of being placed. Empty means placed as usual |
| `mine.seeker.listen` | address | Address `proxi node mine` serves jobs on to external nonce seekers. Empty means none |
| `mine.seeker.token` | string | Shared secret the seekers present. Empty means none |
| `mine.seeker.spawn` | bool | `true` makes the miner start the reference seeker itself, wired up automatically. Default `false` |
| `mine.seeker.binary` | path | The seeker binary to spawn. Empty means `nonce_seeker` on the PATH or beside `proxi` |
| `mine.seeker.threads` | int | Search threads of the spawned seeker. `0` means every core |
| `cold_wallet.holder_id` | holder ID | The cold account of `proxi node consolidate --target-cold`. Default empty, no cold wallet |
| `cold_wallet.key_file` | path | Keystore file of the cold key. Required in key mode, optional in address mode |
| `cold_wallet.address_mode` | bool | `true` moves by the cold account's holder ID alone, the cold key off the machine. Default `false` |
| `watch` | mapping of names to holder IDs | Accounts `proxi node summary` shows beside `wallet` and `cold`. Default empty |

---

## `default_sequencer_id`

Top-level tag. A hex-encoded chain ID used as the fallback sequencer whenever a
more specific sequencer is not configured — both `wallet.sequencer_id` and
`tag_along.sequencer_id` fall back to it. Read by `GetDefaultSequencerID`
(`proxi/glb/profile.go`); an invalid value is treated as "unset".

`proxi config wallet` seeds this with the **bootstrap sequencer ID**
(`ledger.BoostrapSequencerIDHex`,
`50726f78696d612e626f6f7473747261702e636861696e2e`).

```yaml
default_sequencer_id: 50726f78696d612e626f6f7473747261702e636861696e2e
```

---

## `wallet.*`

The wallet account: its key file, an optional holder-ID check, and the
sequencer it controls.

| Tag | Type | Default | Description |
|-----|------|---------|-------------|
| `wallet.key_file` | path | `proxima.key` (when created via `proxi config wallet`) | Path to the JSON keystore (`.key`) file holding the wallet's ED25519 private key. Loaded (and decrypted if needed) by `GetPrivateKey`. Managed with `proxi util key` (below). |
| `wallet.holder_id` | hex | "" (no check) | If set, `proxi` asserts it matches the holder ID derived from the key file's public key, failing fast on a mismatched key/profile. Read by `GetWalletData`. |
| `wallet.sequencer_id` | hex chain ID | "" (→ `default_sequencer_id`) | The sequencer chain controlled by this wallet's key. Used e.g. by `proxi node seq withdraw` to pull tokens off the sequencer chain. If empty, falls back to `default_sequencer_id`. Written by `proxi node seq init_genesis` when it creates the chain; `proxi config wallet` leaves it commented out. Read by `GetOwnSequencerID`. |

The holder ID is `hex(blake2b(sigType || publicKey))` — the same value the
keystore stores as `holder_id`.

```yaml
wallet:
  key_file: proxima.key
  holder_id: 7d3142a5af76d4be9de683d8f492dce2110936d553415102be768cf4df8cacc1
  # sequencer_id: <own sequencer ID>
```

---

## `api`

How `proxi` reaches the node's REST API.

| Tag | Type | Default | Description |
|-----|------|---------|-------------|
| `api.node_url` | URL | (required) | Base URL of the node API, e.g. `http://127.0.0.1:8000`. Must point at the node's `api.port` (see [`node_config.md` § `api`](participate/node_config.md)). Overridable per-command via the `--api.node_url` flag on `node`/`snapshot` subcommands. |
| `api.endpoint` | URL | — | Legacy name of `api.node_url`, still read (and still accepted as `--api.endpoint`) so existing profiles keep working. `api.node_url` wins if both are set. |
| `api.node_urls` | list of URLs | empty (the generated profile lists the public nodes) | Witness nodes. Asked to confirm the branch the node's ledger library is proven against, and nothing else. Every reachable witness must confirm it; see below. Entries equal to `api.node_url` and repeats are ignored. |
| `api.timeout_sec` | int | (client default) | HTTP client timeout in seconds. Only applied when `> 0`; otherwise the client default is used. Not written by `proxi config wallet` — add it manually if needed. |

```yaml
api:
  node_url: http://127.0.0.1:8000
  node_urls:
    - http://79.137.70.25:8001
    - http://51.254.47.76:8001
  # timeout_sec: 30
```

> Cross-reference: `api.node_url`'s port must equal the node's `api.port`
> (`proxima.yaml`). The public access nodes serve the API on `:8001`.

### Witness nodes: why the wallet talks to more than one node

`proxi` builds every transaction with the ledger library, the set of rules in force,
which it fetches from the node at `api.node_url` over plain HTTP. Nothing the wallet
spends can be stolen through that connection: a transaction commits to the exact
outputs it consumes, so a node that lies about your balance or your outputs only
makes the network reject what you sign. The one thing a lying or intercepted node
could do is hand the wallet a doctored library, and so change what the outputs it
*creates* mean.

So the wallet does not take the library on trust. The node returns it together
with a proof that the ledger commits to it: a recent branch of the ledger, and a
Merkle proof that the state behind that branch holds exactly this library. The
wallet checks the proof itself. What it cannot check alone is that the branch is
real, and that is what the witnesses are for: before the library is used, `proxi`
asks every node in `api.node_urls` whether it has committed that branch. A branch
the other nodes have committed is one the network produced.

The rules, once per `proxi` command:

- every witness that answers must confirm the branch; one that does not know it
  fails the command, with the witness and the branch named in the message;
- a witness that does not answer at all is skipped with a warning;
- if no witness answers, the command fails rather than proceed unconfirmed;
- an empty list skips the check with a warning. Use that on a standalone or
  private network, where the public nodes know nothing of your branches.

The witnesses are asked about branch IDs and nothing else. Balances, outputs and
the transactions you submit go only to `api.node_url`.

---

## `tag_along`

Outgoing transactions reach a sequencer's backlog via a small **tag-along**
output (fee). Only one tag-along sequencer is supported at a time.

| Tag | Type | Default | Description |
|-----|------|---------|-------------|
| `tag_along.fee` | uint64 | `1` (template) | *Preferred* fee, not the price paid. See below. Read by `GetTagAlongFee`. |
| `tag_along.max_fee` | uint64 (motes) | `1000000` (1 PROX) | The most this wallet ever pays as a tag-along fee. See below. Not in the generated profile. Read by `GetTagAlongMaxFee`. |
| `tag_along.sequencer_id` | hex chain ID or `random` | `random` (template) | Sequencer that should pick up the transaction. `random` picks one that is currently active. Empty falls back to `default_sequencer_id`. Read by `GetTagAlongSequencerID`, which also validates (via the node) that an explicitly named ID is a live sequencer chain. |

```yaml
tag_along:
  fee: 1
  sequencer_id: random
```

### The fee is a floor, not the price

Every sequencer publishes a **minimum tag-along fee** in its on-chain sequencer
data. Its own operator sets it with `proxi node seq set-params --fee`; anyone can
read it with `proxi node delegate target_info <sequencer ID>`. A transaction
paying less than that minimum is refused by the target: it is dropped at the door
of the sequencer's backlog and never sequenced.

So the fee actually attached is:

```
fee paid = max(tag_along.fee, minimum fee declared by the target sequencer)
```

`tag_along.fee` is therefore only a *preference*, and it has an effect just when
it is the larger of the two. Raise it above the sequencer's minimum to outbid
other senders — a sequencer consumes its backlog biggest-fee-first — and leave
it alone otherwise. Every `proxi` command that builds a tag-along resolves the
figure this way, so no command can underpay a sequencer by relying on a stale
profile.

### The fee has a ceiling

A sequencer sets its minimum fee itself, and nothing in the ledger limits it. So
`tag_along.max_fee` (in motes, 1 PROX when not set) caps what the wallet pays. When the
fee worked out above would be larger, the command fails instead of paying it:

```
tag-along fee above tag_along.max_fee: sequencer <ID> requires 5 PROX, profile fee 0.000001 PROX, ceiling 1 PROX
```

A `tag_along.fee` set above the ceiling makes every command fail the same way. Raise `max_fee` only if you
mean to pay a sequencer that asks more; otherwise pick another target or use
`random`, which leaves such sequencers out. The default is ten times the minimum fee a
sequencer declares unless its operator changes it.

If the target sequencer cannot be read, the command fails rather than falling
back to `tag_along.fee`: a transaction built on a guessed fee would be ignored
by the sequencer and would look lost rather than rejected.

### `sequencer_id: random`

Instead of a chain ID, `tag_along.sequencer_id` accepts the literal string
`random`:

```yaml
tag_along:
  sequencer_id: random
```

This is a **complete specification of the target**, not an absent one — it never
falls back to `default_sequencer_id`. `proxi` draws among the sequencers that are
currently **active**, meaning their latest settled milestone is no more than five
slots old, and that ask a fee within `tag_along.max_fee`. The draw is biased by a
rating: the minimum fee the sequencer asks (less is better, counted five times, so it
weighs as much as the rest together), its own balance (more is better), and how many
transactions its chain has made in all and per slot of its life (more is better, up to
the typical figure among the candidates; each counted twice). It fails with an error
when none is active, or none asks a fee within the ceiling:

```
no sequencer has a settled milestone in the last 5 slot(s): cannot pick a tag-along target at random
no active sequencer asks a tag-along fee within tag_along.max_fee 1 PROX: cannot pick a tag-along target at random
```

That is the point of the setting: naming a fixed sequencer that has since gone
quiet gets your transactions silently ignored, whereas `random` either finds a
live target or tells you the network has none.

Notes:

- Activity is judged in **ledger time** (the slot of the sequencer's latest
  settled milestone against the slot of the node's latest reliable branch), not
  by how recently the node happened to hear from it.
- The choice is made **once per `proxi` run** and reused for the whole command,
  so a command that prices the fee and then builds the output cannot end up
  addressing two different sequencers. Consecutive commands may well pick
  different sequencers.
- The candidate list comes from the node's own view of live sequencers
  (`/api/v1/last_known_milestones`), so `random` cannot be resolved offline.
  Display-only commands such as `proxi wallet` report the setting rather than
  resolving it.

---

## `delegate`

What this wallet requires of a sequencer it delegates to.

| Tag | Type | Default | Description |
|-----|------|---------|-------------|
| `delegate.minimum_cut` | uint, promille (0–1000) | `900` (`DefaultMinimumDelegatorCut`; the template writes it explicitly) | The share of a delegation's inflation that must go to the delegator, the rest being the target sequencer's own cut. Read by `GetMinimumDelegatorCut`; a value above 1000 is an error. |

```yaml
delegate:
  minimum_cut: 900
```

It is the default of the `--cut` / `--minimum_cut` flags of `proxi node dlg`. A
sequencer whose own cut would leave the delegator less than this refuses the
delegation; a new sequencer keeps `100` promille unless its operator sets another, so
the defaults meet. The miner and the consolidator do not read this key: they take the
cut each sequencer offers. See [The wallet consolidator](participate/consolidate.md).

---

## `consolidate`

Where the wallet's tokens are put to work, read by two commands. `proxi node mine`
reads `send_to_sequencer`, `autodelegate`, `target_delegations` and
`target_delegation_prox` to decide where each reward goes. All the keys are settings of the wallet consolidator,
`proxi node consolidate`, which looks after the delegations, sweeps the outputs scattered
over the wallet and puts what is above a kept minimum back into consensus. Every mining
wallet must run it beside the miner.
Every key has a command-line flag of the same name on `proxi node consolidate` that
overrides it. See [The wallet consolidator](participate/consolidate.md) for what the
process does.

| Tag | Type | Default | Description |
|-----|------|---------|-------------|
| `consolidate.threshold_prox` | uint, PROX | `300` | The consolidator acts once the consumable balance exceeds this and is spread over at least two outputs; a single large output is left alone. Must be at least `minimum_balance_prox`. Flag `--threshold-prox`. |
| `consolidate.minimum_balance_prox` | uint, PROX | `100` | Balance always kept in the wallet on plain outputs; only what is above it moves. Must be at least the storage deposit of one output, about 9.25 PROX. Flag `--minimum-balance-prox`. |
| `consolidate.max_inputs` | int, 2–256 | `30` | Most outputs one consolidating transaction consumes, smallest first; the rest wait for a later pass. Flag `--max-inputs`. |
| `consolidate.compact_at` | int | `10` | Fold the outputs into one as soon as this many have piled up, even below the threshold; in that case nothing leaves the wallet. Flag `--compact-at`. |
| `consolidate.send_to_sequencer` | `own`, chain ID or empty | empty | `own` sends everything above the minimum to `wallet.sequencer_id`, which must be controlled by this wallet; a sequencer ID sends it to that sequencer; empty disables sending. Flag `--send-to-sequencer`. |
| `consolidate.autodelegate` | `random`, chain ID or `none` | `random` | Applies only when `send_to_sequencer` is empty. `random` delegates to an active sequencer drawn on every action, biased by a rating on the share of the inflation it leaves, its balance, how much is already delegated to it and how steadily its chain has produced (see [The wallet consolidator](participate/consolidate.md)); a sequencer ID always delegates to that one; `none` only folds the outputs into one, and empty reads as `random`. Flag `--autodelegate`. |
| `consolidate.target_delegations` | int | `5` | Number of delegations the miner and the consolidator build up to; beyond it existing ones are topped up and extra ones folded together. The older key `max_delegations` is read when this one is absent. Flag `--target-delegations`. |
| `consolidate.target_delegation_prox` | uint, PROX | `10000` | Size a delegation is grown to before the next one is started. Flag `--target-delegation-prox`. |

```yaml
consolidate:
  threshold_prox: 300
  minimum_balance_prox: 100
  max_inputs: 30
  compact_at: 10
  send_to_sequencer:
  autodelegate: random
  target_delegations: 5
  target_delegation_prox: 10000
```

The amounts here are in **PROX**, unlike every other amount `proxi` takes, which is in
motes. The generated profile leaves `send_to_sequencer` empty, since it cannot know
whether the wallet controls a sequencer, and sets `autodelegate: random`, so the tokens
go into delegations unless you set otherwise. The
tag-along target and its fee come from `tag_along` and are resolved again before every
transaction. The consolidator does not read `delegate.minimum_cut`: each delegation it
makes requires exactly the cut its target sequencer leaves.

---

## `mine`

Settings of `proxi node mine`. The miner's flags stay as they are; where each reward
goes follows the `consolidate` section above (see [Mining](participate/mine.md)), and
the profile configures the nonce seekers, the external programs the search for a nonce
can be handed to. A faster seeker is the recommended way to mine faster: the search is
where all the speed is, and `proxi node mine` keeps placing every reward in consensus.
See [Pluggable nonce seekers](participate/nonce_seeker.md).

| Tag | Type | Default | Description |
|-----|------|---------|-------------|
| `mine.payout_address` | holder ID | empty | From library upgrade 6: the miner pays every reward, less the inclusion fee, as a plain output to this holder (64 hex characters) instead of placing it into delegations or a sequencer. The holder's own consolidator then puts it to work. Empty means the reward is placed as usual. |
| `mine.seeker.listen` | address | empty | Address the miner serves jobs on to seekers you run yourself, such as `127.0.0.1:8100`, or `0.0.0.0:8100` for seekers on other machines. Empty means no job server, unless `spawn` is set, which then uses a free loopback port. |
| `mine.seeker.token` | string | empty | Shared secret the seekers present with every call. Empty means none, reasonable only on a loopback address; a spawned seeker gets a fresh token when this is empty. |
| `mine.seeker.spawn` | bool | `false` | The miner starts the reference seeker beside itself, with the port, the token, the key file, its passphrase and the threads filled in, restarts it if it exits and stops it with the miner. Same as `proxi node mine --seeker`. The miner's own workers are then off; `--workers N` adds some. |
| `mine.seeker.binary` | path | empty | The binary to spawn. Empty means `nonce_seeker` on the PATH or next to `proxi`. |
| `mine.seeker.threads` | int | `0` | Search threads of the spawned seeker. `0` means every core; leave some free when the machine also runs a node. |

```yaml
mine:
  seeker:
    listen:
    token:
    spawn: true
    binary:
    threads: 0
```

Starting the miner with `--workers 0` and no seeker configured at all is refused with a
message, so a miner that was meant to hand the search away never quietly mines on one
core.

---

## `cold_wallet`

A second account for the wallet consolidator: with `proxi node consolidate --target-cold`, what the consolidator moves out of the wallet ends up controlled by this account instead of the wallet's own key, as its plain outputs or as delegations it is master of. No other command uses it to sign; `proxi node summary` shows it as `cold`. How the two modes work, and what each protects against, is in [A cold wallet](participate/consolidate.md?id=a-cold-wallet).

| Tag | Type | Default | Description |
|-----|------|---------|-------------|
| `cold_wallet.holder_id` | holder ID | empty | The cold account, 64 hex characters. Required when the section is present, and must differ from the wallet's own holder ID. |
| `cold_wallet.key_file` | path | empty | Keystore file of the cold key. Required in key mode, optional in address mode. When set, the key must belong to `holder_id`. Its passphrase is read from a passphrase file named after the cold holder ID or asked for on the terminal, never from `PROXIMA_KEY_PASSPHRASE`. |
| `cold_wallet.address_mode` | bool | `false` | `false`: key mode, the consolidator holds the cold key while it runs. `true`: address mode, only the holder ID is needed and the cold key can stay off the machine; `proxi` cannot then check that the key exists. |

```yaml
cold_wallet:
    holder_id: <cold holder ID>
    key_file: cold.key
    address_mode: false
```

Without the section `proxi` behaves as if there were no cold wallet, and `--target-cold` refuses to start.

---

## `watch`

The accounts `proxi node summary` shows side by side, each under a name of your choice. A mapping of names to holder IDs, 64 hex characters, with or without the `a/` prefix:

```yaml
watch:
    savings: <holder ID>
    my_sequencer: <holder ID>
```

Two entries are included without being listed, and come first: `wallet`, the account of `wallet.key_file` (read from the key file's public key, so no passphrase is asked), and `cold`, the `cold_wallet.holder_id` when configured. The others follow in the order of the file. The section only reads the ledger, so it needs no keys.

`proxi node summary` refuses to start, before asking the node anything, when a name appears twice, when `wallet` or `cold` is used as a name, when one holder ID is listed under two names (the two included entries count), or when a value is not a holder ID. A missing or empty section is not an error: the summary then shows `wallet` and `cold` alone. `proxi node summary -t <holder ID>` does not read the section.

---

## Generating a wallet profile: `proxi config wallet`

```
proxi config wallet [<profile name>]      # default name: proxi → proxi.yaml
```

The profile is written without its explanatory comments. Add `-v` to keep them:

```
proxi config wallet -v
```

The settings are the same either way; `-v` only keeps the comments, with every
option explained in place.

Writes a new `<name>.yaml` profile (refuses to overwrite an existing one) and
ensures a key file exists:

1. **Key file** — if `proxima.key` already exists, offers to reuse it; otherwise
   generates an ED25519 key from system entropy and optionally encrypts it with
   a passphrase.
2. **Profile** — renders the template (`proxi/config_cmd/wallet_profile.template`)
   with:
   - `wallet.key_file: proxima.key`
   - `wallet.holder_id:` derived from the generated/loaded key
   - `default_sequencer_id:` set to the bootstrap sequencer ID, and
     `wallet.sequencer_id:` left commented out
   - `api.node_url: http://127.0.0.1:8000`, plus the public nodes as commented hints
   - `api.node_urls:` the public nodes, as witnesses
   - `tag_along.fee: 1` and `tag_along.sequencer_id: random`
   - `delegate.minimum_cut: 900`

The file is written with `0600` permissions. Explanatory comments are included
only when the command is run verbosely (`-v`).

### Generated profile example

```yaml
# Proxi wallet profile

default_sequencer_id: 50726f78696d612e626f6f7473747261702e636861696e2e

wallet:
    key_file: proxima.key
    holder_id: <derived holder ID hex>
    # sequencer_id: <own sequencer ID>

# watch:
#     name1: <holder ID>
#     name2: <holder ID>

api:
    node_url: http://127.0.0.1:8000
    # oseq1: http://79.137.70.25:8001
    # oloc2: http://51.254.47.76:8001
    node_urls:
        - http://79.137.70.25:8001
        - http://51.254.47.76:8001

tag_along:
    fee: 1
    sequencer_id: random

delegate:
    minimum_cut: 900

consolidate:
    threshold_prox: 300
    minimum_balance_prox: 100
    max_inputs: 30
    compact_at: 10
    send_to_sequencer:
    autodelegate: random
    target_delegations: 5
    target_delegation_prox: 10000

mine:
    payout_address:
    seeker:
        listen:
        token:
        spawn: false
        binary:
        threads: 0
```

The commented API endpoints are the public access points a wallet is pointed at.
A node can be a static peer and a sync source without being one of them, so
`proxima.yaml` may list more nodes than this. The witness list under `node_urls`
holds every public node; whichever of them is also your `node_url` is skipped.

Out of the box the profile therefore tags along to whichever sequencer is
active, at whatever fee that sequencer requires. Replace `random` with a chain
ID to always use the same sequencer.

> Cross-reference: when you run `proxi config node --standalone`/`--sequencer`,
> the node's `sequencer.controller_key_file` is filled from this profile's
> `wallet.key_file` (or the default `proxima.key`). See
> [`node_config.md` § Generating a starting config](participate/node_config.md).

---

## Key management: `proxi util key`

The key file referenced by `wallet.key_file` is a JSON keystore holding an
ED25519 key (optionally encrypted with Argon2id + AES-256-GCM). Subcommands:

| Command | Purpose | Key flags |
|---------|---------|-----------|
| `proxi util key generate` | Generate a new ED25519 key pair into a `.key` file (from system entropy). | `--output`/`-o` (default `proxima.key`), `--encrypt`, `--hint` |
| `proxi util key encrypt` | Encrypt an existing unencrypted `.key` file with a passphrase. | `--file` (default `proxima.key`), `--hint` |
| `proxi util key decrypt` | Decrypt an encrypted `.key` file back to plaintext. | `--file` (default `proxima.key`) |
| `proxi util key info` | Print key-file metadata (version, type, encrypted, holder ID); `--verify` checks the private key matches the public key. | `--file` (default `proxima.key`), `--verify` |

Keystore fields: `version`, `key_type` (0 = ED25519), `public_key`, `holder_id`
(`hex(blake2b(sigType || publicKey))`), `private_key`, and — when encrypted —
the KDF/cipher parameters plus an optional `hint`.

### Passphrase for encrypted keys

When a command needs the private key from an encrypted file, `proxi` looks for
the passphrase in this order:
1. a **passphrase file** in the current directory, named after the key's holder ID
   (64 hex characters, no extension) and holding the passphrase;
2. the `PROXIMA_KEY_PASSPHRASE` environment variable (wallet key only: never for the
   key of `cold_wallet.key_file`);
3. an interactive prompt.

A passphrase file keeps the key's secret on disk in plain text: use it only on a
machine you trust, with the file readable by you alone (`chmod 600`).

The decrypted key is cached for the lifetime of the (short-lived) `proxi`
process, so each command prompts at most once.

> Cross-reference: on a **node**, the sequencer's controller key is loaded from
> `sequencer.controller_key_file` and uses the `SEQUENCER_KEY_PASSPHRASE` env
> var instead. See [`node_config.md` § `sequencer`](participate/node_config.md).

---

## Related global flags

These are command-line flags, not profile tags, but they affect how `proxi`
uses the profile:

| Flag | Effect |
|------|--------|
| `--config <name>` / `-c` | Load profile `<name>.yaml` instead of `proxi.yaml`. |
| `--target <lock>` / `-t` | Override the destination lock (EasyFL source); defaults to the wallet's own account. |
| `--force` / `-f` | Bypass yes/no confirmation prompts. |
| `--nowait` / `-n` | (node subcommands) Submit without waiting for ledger inclusion. |
| `--verbose` / `-v`, `--v2` / `-2` | Verbosity level 1 / 2. |

A couple of subcommands take a YAML/flag input that is *not* part of the wallet
profile: `proxi node fund --targets <file>` (default `distribute.yaml`) reads a
list of `{target, amount}` entries for a multi-output send.
