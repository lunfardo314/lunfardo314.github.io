# CLI wallet program `proxi`

`proxi` is a small command-line program with basic tools for Proxima. It works as a
wallet (sending and receiving tokens, looking at balances) and as an administration
tool for a node.

You can compile it by typing `go install` in the `<root>/proxi` directory of the
Proxima source. The resulting program is called `proxi`.

Typing `proxi -h`, `proxi node -h`, `proxi db -h`, and so on, displays help text for
each group of commands.

Most commands need a *wallet profile* in the working directory (see below). A few
commands, such as `proxi util key generate`, are completely stand-alone and do not
need a profile.

The wallet profile is usually a file named `proxi.yaml`. If you use a file with a
different name, say `proxi2.yaml`, you tell `proxi` about it with the `-c` flag and
the profile name without the `.yaml` extension, for example
`proxi node balance -c proxi2`.

Command `proxi wallet` displays the main parameters of the profile.
Command `proxi version` displays build information.

Most `proxi` commands have the form `proxi <group> <subcommand> <arguments and flags>`,
where `<group>` is one of:

* `proxi config` — creates wallet and node configuration profiles
* `proxi init` — creates the genesis snapshot of a new ledger (see
  [Creating a new ledger](#creating-a-new-ledger) below)
* `proxi util` — small helper commands (key generation, parsing, and similar)
* `proxi db` — commands that read or change the node's database files **directly**,
  bypassing the node. They will fail if the node is running. Direct access to the
  database may also change file permissions, so the node might fail to open the
  database afterwards if it runs under a different user.
* `proxi snapshot` — commands for working with state snapshots
* `proxi node` — commands that talk to a running node over its API. They all need a
  configuration profile and the address of a running node.

## Create a wallet profile

The command `proxi config wallet` creates a new wallet. It:

* generates an ED25519 private key from system entropy — or, if a key file is
  already there, offers to reuse it instead;
* saves the private key into a separate **key file** (a `.key` file). You may
  optionally protect this file with a passphrase;
* creates the profile file `proxi.yaml`.

By default the profile is named `proxi`. You can pass a different name, for example
`proxi config wallet myname`, which creates `myname.yaml`.

The profile is written without its explanatory comments. Add `-v` to keep them
(`proxi config wallet -v`); the settings are the same either way.

To check that a key file opens with your passphrase, without sending anything, run
`proxi util key info --file <key file> --verify`. It asks for the passphrase and prints
`Verification OK` or `Verification FAILED`. To check several key files that share one
passphrase, put it in the environment variable `PROXIMA_KEY_PASSPHRASE` for that one
terminal session, so you type it once:

```
read -rs PROXIMA_KEY_PASSPHRASE && export PROXIMA_KEY_PASSPHRASE
for f in *.key; do proxi util key info --file "$f" --verify; done
unset PROXIMA_KEY_PASSPHRASE
```

The generated `proxi.yaml` looks like this when created with `-v` (the
`holder_id` value below is just an example — yours will differ):

```yaml
# default sequencer ID is used when own or tag-along sequencer is not specified
default_sequencer_id: 50726f78696d612e626f6f7473747261702e636861696e2e

wallet:
    key_file: proxima.key
    holder_id: dcc2f3be5c019d15108d6169d3f826ac20c73a31db8ad5c5d58e9ab01d3a903a
    # sequencer_id is the sequencer ID controlled by the private key of the wallet.
    # The controller wallet can withdraw tokens from the sequencer chain with command
    # 'proxi node seq withdraw'
    # sequencer_id: <own sequencer ID>
api:
    node_url: http://127.0.0.1:8000
    # public access points, offered as hints:
    # oseq1: http://79.137.70.25:8001
    # oloc2: http://51.254.47.76:8001
    # witness nodes: asked only to confirm the branch the ledger library is proven against
    node_urls:
        - http://79.137.70.25:8001
        - http://51.254.47.76:8001

tag_along:
    # preferred tag-along fee, and which sequencer to tag along to
    fee: 1
    sequencer_id: random

delegate:
    # delegator cut required of a delegation target, in promille
    minimum_cut: 900

consolidate:
    # where tokens are put to work: 'proxi node mine' places its rewards by
    # these, 'proxi node consolidate' (which every miner must run) by all of them
    threshold_prox: 300
    minimum_balance_prox: 100
    max_inputs: 30
    compact_at: 10
    send_to_sequencer:
    autodelegate: random
    target_delegations: 5
    target_delegation_prox: 10000
```

**You usually need to adjust the profile before using it** — in particular the API
endpoint.

`wallet.key_file` is the name of the key file that holds the private key (`proxima.key` by default). Keep this
file secret. The private key is **not** stored in `proxi.yaml`.

`wallet.holder_id` is the identifier of the wallet account. It is the hash of the
wallet's public key. The wallet uses it as a consistency check against the key file.

`default_sequencer_id` is used whenever a tag-along or own sequencer ID is not given
explicitly. `proxi config wallet` sets it to
`50726f78696d612e626f6f7473747261702e636861696e2e`, which is the ID of the
*bootstrap sequencer* (a built-in constant).

`wallet.sequencer_id` matters only if you run a sequencer. It is the ID of the
sequencer controlled by this wallet's private key, needed for the
`proxi node seq withdraw` command. `proxi node seq init_genesis` writes it when
it creates the chain; while it is unset, `default_sequencer_id` is used instead.

`api.node_url` must contain the address of a node's API, in the form
`http://<host>:<port>`. The generated profile points at a local node
(`http://127.0.0.1:8000`). **Change it to the address of the node you want to use** —
for example one of the public access points of the
[launch phase network](participate/launch_network.md).

`api.node_urls` lists the witness nodes. The wallet accepts the ledger rules it
builds transactions with only together with a proof that the ledger commits to them,
and asks these nodes to confirm the branch that proof is anchored to, so a lying or
intercepted `api.node_url` cannot hand it doctored rules. The generated list holds the
public nodes and needs no change for the launch phase network. See
[Wallet configuration](participate/wallet_config.md) for the rules.

`delegate.minimum_cut` is the delegator cut this wallet requires of any sequencer it
delegates to, in promille — the share of the delegation's inflation that must come back
to you. It is the default of the `--cut` flag of `proxi node dlg`; the miner and the
consolidator do not read it and take the cut each sequencer offers.

`tag_along.fee` and `tag_along.sequencer_id` describe the *tag-along* mechanism, which
every token-sending command relies on. Each transaction you send carries a small extra
output, the **tag-along output**, that pays a fee to the sequencer in
`tag_along.sequencer_id`. That sequencer consumes the tag-along output in its own
transaction, which is what pulls your transaction into the ledger. Without this, your
transaction would not be picked up.

The fee paid is `max(tag_along.fee, the minimum fee the target sequencer declares)`.
A sequencer refuses anything under its declared minimum, so `tag_along.fee` is a
preference that matters only when it is the larger of the two — raise it to outbid
other senders, since a sequencer serves its backlog biggest-fee-first. The fee is
capped by `tag_along.max_fee`, 1 PROX unless set: a sequencer asking more is refused,
never paid, and the command fails with a message saying so.

`tag_along.sequencer_id` takes a chain ID or the literal `random`, which draws a
sequencer active within the last five slots and asking a fee within the ceiling,
favouring the ones asking a lower fee, holding a larger balance and working steadily,
and fails if there is none. Naming a
sequencer explicitly is the common source of a puzzling failure: if the ID is wrong,
or that sequencer has stopped, `proxi` builds a transaction tagged along to nobody.
Everything looks fine but the transaction never confirms. `random` avoids that by
choosing from sequencers known to be alive; the generated profile uses it by default.
Leaving `sequencer_id` empty falls back to `default_sequencer_id`.

## How to read transaction and other IDs

A **transaction ID** is 32 bytes. The first 5 bytes are the transaction's timestamp.
The 6th byte holds the number of outputs the transaction produced, minus one. The
remaining 26 bytes are taken from the `blake2b` hash of the transaction.

A transaction ID is shown in a *dashed* form, for example:

```
s58514-30-a1b2c3...
58579-25-0b55...
```

The first number is the slot (decimal). The second number is the number (decimal) of ticks within the
slot. The rest is the hex-encoded hash part.

A leading `s` means the transaction is a **sequencer transaction**. A sequencer
transaction whose tick count is `0` sits exactly on a slot boundary and is called a
**branch transaction** (for example `s58565-0-...`) and it represents a committed ledger state. A transaction with no `s` prefix
is an ordinary transaction produced by a user wallet.

An **output** (also called a UTXO) belongs to the transaction that produced it and has
an index from 0 to 255 within that transaction. The **output ID** or **UTXO ID** if made from the transactions ID by appending index in the end.
The index is shown after the transaction ID with a `#`, for example:

```
s58579-25-010b55...#3
```

is output number 3 of that transaction.

A **chain ID** is 24 bytes, shown in hex sometimes with a `$/` prefix, for example
`$/6393b6781206a652070e78d1391bc467e9d9704e9aa59ec7`. Chain ID identifies a **chained account**, a cornerstone concept of Proxima's UTXO ledger.

An ordinary **address**, an ID of a conventional (`sigLock`) account known in crypto is shown as `a/<holder ID hex>`, for example
`a/370563b1f08fcc06fa250c59034acfd4ab5a29b60640f751d644e9c3b84004d0`. 
The hex part contains the hash of the type of the signature and public key. It is called **holder ID**.
Addresses are used in the `sigLock` spending condition of the UTXO.

Chain IDs may also be used in `chainLock` UTXO spending condition, that is a spend target different from usual `sigLock`. 
In tha case it is written as `c/<chain ID hex>`.

Commands that take the flag `-t` or `--target`, such as `proxi node seq withdraw`, expect an address:
`-t a/<holder ID hex>` means tokens are sent to the address and will be spendable with the private key of the holder.
If the `-t` flag is omitted, the target defaults to the wallet's own account.

The plain send commands `proxi node send_to_wallet` and `proxi node send_to_chain` do not use `-t`: each takes the
bare hex ID, without the `a/` or `c/` prefix, because the command itself says what kind of target it is.

`proxi` never produces an output locked with `chainLock`. Tokens locked to a chain are lost for good if the chain
is deleted, and nothing stops the controller of a chain from deleting it. When you send tokens to a chain, `proxi`
produces a **tag-along** output instead. The chain can take it within the tag-along window of 30 slots (5 minutes),
which a sequencer does automatically. After the window your wallet can reclaim it with `proxi node compact`. After
390 slots (about an hour) anyone may sweep it, so reclaim what a chain did not take.

## Some useful `proxi node` commands

* `proxi node lrb` displays information about the **latest reliable branch (LRB)**. The
  LRB is the ledger state that all current healthy ledger states agree on — in other
  words, the **consensus ledger state**, with high probability. Usually you want your
  transaction to be included in the LRB or an earlier branch.

  If the LRB is more than a few slots behind the current time, the node may be out of
  sync with the network.

  The LRB information also shows the sequencer that produced the branch, the total
  supply of tokens in that ledger state, and its **ledger coverage**. For a branch to
  be considered *healthy*, its ledger coverage must be larger than the supply; the
  maximum possible coverage is twice the supply.

* `proxi node balance` displays the token balance of the wallet's account in the LRB —
  both on the ordinary address and on chains controlled by the account. The balance is
  the sum of tokens in ordinary outputs plus the balances held in chains. The command
  also lists any *delegations* to sequencers.

* `proxi node summary` shows several accounts side by side, with a total: for each, the number and total of its plain outputs, and the number and total of the delegations it is master of. The accounts are the wallet, the cold wallet of the consolidator when one is configured, and those listed under `watch` in the wallet profile (see [`watch`](participate/wallet_config.md?id=watch)), each under the name given there. With `-t <holder ID>` it shows that one account instead. With `-v` it also lists every delegation: its chain ID, balance, target sequencer and whether it is frozen; `-w` sorts that list by the end of each delegation's [safe revocation window](participate/delegate.md?id=taking-your-tokens-back) instead of by balance. `--lrb-depth N` reads the ledger state N branches before the LRB. It needs no private key. A sequencer's chain counts among the plain outputs of the account that controls it; outputs of any other kind, such as tag-alongs, are left out, and `proxi node balance -t <holder ID>` shows them.

* `proxi node holders` lists, per holder ID, the total capital in the LRB and the
  *idle* part of it, which is neither in a sequencer chain nor frozen in a delegation:
  a delegation that is not frozen earns nothing, so it counts as idle. A plain
  output belongs to its holder, a delegation to its master; outputs under any other
  lock are totalled separately, so the rows add up to the supply. Sorted by total,
  `-i` sorts by idle. The node answers only when its configuration enables
  `api.get_holders` (see the [node configuration reference](participate/node_config.md)),
  because the scan walks the whole UTXO set. The same view is served as the `/holders`
  page of such a node.

* `proxi node send_to_wallet <amount> <holder ID>` sends tokens from the wallet to an
  address. The amount is in **motes**, the smallest unit — 1 PROX is 1,000,000 motes.
  The holder ID is the 32-byte hex without the `a/` prefix. For example:

  ```
  proxi node send_to_wallet 10000000 370563b1f08fcc06fa250c59034acfd4ab5a29b60640f751d644e9c3b84004d0
  ```

  sends 10 PROX. Before building the transaction the command asks the node whether
  that holder already owns anything in the ledger. If not, it warns and asks you to
  confirm, with *no* as the default answer: a mistyped holder ID is an unknown holder
  too, and tokens sent to it are lost. If the target really is a brand-new wallet,
  answer *yes*. Such a wallet can spend only after this transfer has settled, because
  the node ignores transactions signed by a holder it does not know yet. With the
  `-f` (force) flag the command prints the warning and proceeds without asking.

* `proxi node send_to_chain <amount> <chain ID>` sends tokens from the wallet to a
  chain, typically a sequencer. The chain ID is the 24-byte hex without the `$/` or
  `c/` prefix. The output is a tag-along to that chain, as explained above, not a
  `chainLock`. The chain must already exist in the ledger; otherwise the transfer is
  refused. If the chain is not a sequencer, the command warns and asks for
  confirmation, because nothing picks the tag-along up automatically and `proxi`
  has no command to claim it on a chain's behalf.

  A send to a wallet minds the **minimum storage deposit**: an ordinary output has to
  be worth keeping in the ledger state, which for a plain `sigLock` output means at
  least 9,250,000 motes. A smaller send is refused, so the amounts here are not
  arbitrarily small. The transaction includes the tag-along fee output described above.
  The global `-v` (verbose) flag makes the command print the whole transaction, which
  is a good way to get acquainted with Proxima's transaction model. Run
  `proxi node send_to_wallet -h` to see advanced options (such as a deadline or an
  attached tag); `send_to_chain` accepts the same ones.

  The older `proxi node send <amount> -t "<target>"` still works but is deprecated and
  prints a notice pointing at the two commands above. It is hidden from the command
  list.

* `proxi node compact [<max inputs>]` gathers up to `<max inputs>` of the account's
  outputs into a single output by sending them to yourself. This is useful when the
  account has accumulated many small outputs and you want to reduce the storage they
  occupy. The default is 100 inputs and the maximum is 256. Like any send, this still
  requires a tag-along fee.

* `proxi node mine` competes for the mine chain, which is how tokens are acquired
  during the launch phase — it needs no tokens to start. It places every reward in
  consensus, into a delegation or on your own sequencer, as set in the `consolidate`
  section of the profile. To mine faster, keep it and plug in a faster
  [nonce seeker](participate/nonce_seeker.md). See [Mining](participate/mine.md).

* `proxi node consolidate` looks after a wallet, and runs permanently in the background
  on a wallet profile. **Every mining wallet must run it** beside `proxi node mine`. Every 10 seconds it looks at the
  account and, once enough small outputs have piled up, sweeps them into one
  transaction that sends everything above a kept minimum to a sequencer or into a
  delegation, as configured in the `consolidate` section of the profile. It also
  re-delegates delegations that stopped working, moves them off sequencers too small to
  freeze them, and folds several into one. It only looks at the wallet, so it serves
  any wallet: one receiving payments, or a miner's. See [The wallet consolidator](participate/consolidate.md) for the
  settings, and [Put your tokens to work](participate/active_tokens.md) for why.

* `proxi node compact scan` reports everything the account can consume, by category,
  without building any transaction. Useful before compacting.

* `proxi node utxo` lists the outputs (UTXOs) in the account. Add the global `-v` flag
  to show the parsed contents of each output.

* `proxi node info` displays information about the node.

Beyond these, `proxi node` has commands for chains (`mkchain`, `endchain`, `chain`,
`allchains`), delegation (the `proxi node delegate` group), native tokens
(`proxi node foundry`), sequencer control (`proxi node seq`, below), peers and sync
status, and more. Run `proxi node -h` to see the full list, and `proxi node <command> -h`
for the details of each.

For sequencer control, `proxi node seq info` shows a sequencer's details, its oracle
entries included, and `proxi node seq set-params` changes its parameters: its fee, cut
or minimum top-up; oracle data such as votes, with `--set-oracle-value` (see
[Vote and signal with oracle data](participate/run_sequencer.md?id=vote-and-signal-with-oracle-data));
or that it is being shut down, with `--decommissioning true` and `--alt_target <chain ID>`
(see [Shut down a sequencer](participate/run_sequencer.md?id=shut-down-a-sequencer)).
Without flags, `set-params` only shows the current parameters and asks for no key; with
`-q <chain ID>` it shows those of another sequencer.

## Delegation

See [delegation](participate/delegate.md).

## Creating a new ledger

You do not need this to join the running network. It is for starting a **new ledger
from scratch**, for example a private test network.

```bash
proxi init genesis
```

It reads the wallet's private key, which becomes the genesis controller, and writes a
**genesis snapshot** (`*.snapshot`) into the current directory (another directory with
`-o <dir>`). The genesis time is the moment the command runs. Any node that starts
without a database and finds the snapshot in its snapshot directory restores its
ledger from it.

The command asks for a **ledger description**: a short free text, up to 255 bytes,
that is written into the ledger identity and stays with the ledger for its whole life.
Press Enter to keep the default text. The description can also be passed with
`-d "<text>"`; with the global `-f` flag the question is skipped and the flag value,
or the default, is used. The same description is shown in the launch phase monitor
of every node, next to the hash of the ledger constraint library.

Before writing anything, the command prints the ledger constants, the library hash and
the ID of the bootstrap sequencer, and asks for confirmation.

`proxi config node --standalone` writes a genesis snapshot of its own, with a generated
description, so a standalone developer node does not need `proxi init genesis`. See
[Running a standalone developer node](participate/run_standalone.md).
