# Running a sequencer node

A **sequencer** is an optional process that runs *inside* a node. It actively
builds a **sequencer chain** by endorsing/consolidating other sequencers' chains,
by consuming the **tag-along** outputs that users attach to their transactions,
and by consuming **delegated** outputs and freezing them (the frozen amount counts
toward the sequencer's coverage). Pulling those transactions in is how ordinary
transactions reach the ledger, and the tag-along fees plus token inflation are the
sequencer's reward.

Sequencers act in their own interest, but a sequencer only comes out ahead when it **cooperates**
with the others — converging on the ledger state with the biggest coverage. That
emergent cooperation *is* Proxima's decentralized consensus: **sequencers make the
consensus**.

Sequencers are also what keep the network **live**. By proactively issuing
transactions every slot they push the tangle — and the consensus — forward; access
nodes only validate and relay, so without sequencers the ledger would not advance.

- A node that runs a sequencer is a **sequencer node**.
- A node that does not is an **access node** ([Running an access node](participate/run_access.md)).

The node core supports multiple sequencers, but the current version allows **one
sequencer per node**.

> A sequencer is a token holder that puts **its own tokens** to work: its balance is
> what lets it operate and what makes it worth trusting. Nothing is staked, locked up
> or handed to anyone: the tokens stay yours, on your own chain. The risk is yours in
> the same way. A sequencer that is down contributes nothing to the consensus and
> receives no inflation on its balance, so it is diluted like any idle holding — and
> worse, the advances it has already paid its delegators become an outright loss,
> because a sequencer only recovers them out of inflation it is no longer generating.
>
> The balance is what pays the **delegation advance**: a sequencer advances a
> delegator's share of the inflation up front, so it can only take on as much
> delegated capital as its own balance can afford.
>
> How often a sequencer wins a branch, and with it the branch bonus, follows its
> capital: its own balance plus the delegations frozen with it, both counting the
> same. Speed no longer decides: the reference sequencer prefers, among the branches
> that took in what the network shared, the winner of a lottery weighted by
> capital, most efficient for a sequencer holding between about 1% and 2% of the
> supply. See [How a branch is chosen](overview/branch_lottery.md), which also
> gives practical advice on size, delegations and the cut. Winning a branch earns
> only that fixed 1 PROX bonus: the sequencer's chain inflation, its cut of its
> delegators' inflation and the tag-along fees it collects do not depend on it.
>
> The ledger deliberately leaves this to competition: a sequencer's cut is a price
> it publishes, delegators and senders choose among sequencers, and nothing sets the
> balance from above.
>
> Most delegations do not come from someone choosing by hand. `proxi node mine` places
> its rewards, and the optional consolidator a wallet's surplus, with a sequencer drawn
> by a rating: the cut it keeps weighs as much as the other two criteria together,
> its uptime over the last 360 slots and how much the delegation would add to its
> lottery weight. A sequencer keeping a cut of 0 is left out. `proxi node seq_rating`
> shows where your sequencer stands.

## Prerequisites

A sequencer runs as part of a normal node, so first get an **access node running
and synced** following [Running an access node](participate/run_access.md). You also need a funded
wallet ([Wallet configuration](participate/wallet_config.md)) — the key that creates the
sequencer chain is the key that controls it. Check that the machine's clock is
synced to real time ([Keep the clock synced](participate/run_access.md?id=keep-the-clock-synced));
a sequencer is the node that suffers most from a clock that is off.

## How much the sequencer needs

* **To start a sequencer chain:** at least **10,000 PROX of its own** on the chain.
* **To issue branches and freeze new delegations:** from
  library upgrade 7 (slot 283000, 20 November 2026), either
  **20,000 PROX of its own** or **100,000 PROX of coverage**, its own balance plus the
  delegations frozen to it. Below both, the sequencer keeps running: it issues milestones,
  takes tag-alongs and keeps its frozen delegations until they expire, but it issues no
  branches and freezes no new delegations.
* **Above that,** the sequencer branches only in the slots where its random draw allows
  it, more often the more capital it has (see
  [How a branch is chosen](overview/branch_lottery.md)).

The sequencer's own balance is controlled by a key that sits on an always-online server.
To keep less there, qualify by coverage: delegate the rest to your own sequencer from a
wallet whose key stays offline. The server's key can freeze that delegation but cannot take
it. `proxi node seq info` shows where your sequencer stands against both amounts.

## Create the sequencer chain origin

This is a **wallet-side** step. From the wallet that holds your tokens:

```
proxi node seq init_genesis <amount> --name <1-6 chars>
```

(`seq` is an alias for `sequencer`.) This builds and submits a normal wallet
transaction whose output is a fresh **sequencer chain origin** holding `<amount>`
tokens, and records the new chain ID in your `proxi.yaml` as
`wallet.sequencer_id`. It does **not** touch `proxima.yaml` — node-side
configuration is a separate, manual step (below).

The key that signs the origin also becomes the chain's **VRF key**, the key its
random draw for the branch lottery is checked against; there is no separate key to
give. The draw's key can change only in the first slot of a 60-slot period, to the
key that signs that transaction. So if you later change the controller key, the
sequencer cannot branch until the next period starts and the draw's key moves to the
new controller, and its capital counts in the lottery again only one full period after
that: up to 20 minutes without a branch. A new chain weighs in the lottery only 60 to
120 slots after it is created.

Leave enough tokens in your wallet, say 100 PROX, for ongoing fees and spending —
don't put your entire balance into the chain. Optional flags seed the chain's initial sequencer
parameters: `--fee`, the minimum tag-along fee, 0.1 PROX unless given, and `--margin`, the
sequencer's cut in promille, 50 unless given, so that it meets the delegators' default
cut of 900; `--greedy` and `--pace`; and the immutable delegation params `--epoch-slots`
and `--max-frozen-epochs`. The mutable parameters can be changed later on-chain with
`proxi node seq set-params`. Run without flags, `set-params` only shows the current
parameters and asks for no key; with `-q <chain ID>` it shows those of any other
sequencer.

One of them, `--min_topup`, is the smallest
[top-up](participate/delegate.md) your sequencer accepts into a delegation, given in
motes (1 PROX = 1,000,000 motes). A new sequencer takes top-ups from 90 PROX up, and
a value below 90 PROX counts as 90 PROX, so a mined reward of 95 PROX can always be
placed. For example, to take top-ups only from 500 PROX:

```
proxi node seq set-params --min_topup 500000000
```

`proxi node seq info` shows the minimum in effect.

The branch bonus is a fixed 1 PROX, added on top of the branch's chain inflation;
`set-params --bonus` has no effect and only warns. `proxi node seq info` shows the
sequencer's lottery capital, the efficient range at today's supply, how much one more
PROX would add, and about how often the sequencer may branch.

Verify the new chain:

```
proxi node allchains            # list all chains
proxi node seq info <chain ID>  # details of one sequencer chain
```

Or look at it in the browser: every access node serves a **chain explorer** at
`/chain_explorer`, which lists the chained accounts in the latest reliable branch
and lets you filter for sequencers and open yours to see its current output. On
the initial access points that is
[beta](http://79.137.70.25:8001/chain_explorer) or
[gamma](http://51.254.47.76:8001/chain_explorer).

## Configure the sequencer section in `proxima.yaml`

On the node, add a `sequencer` section. The easiest way to get a correct template
is to (re)generate the node config with `proxi config node --sequencer`, which
writes a **disabled** sequencer section already pointing `controller_key_file` at
your wallet key file. Then edit it: set the real `chain_id` and flip `enable` to
`true`.

```yaml
sequencer:
  enable: true
  name: <sequencer name>      # 1-6 chars; shown in logs and on-chain
  chain_id: <chain ID hex>    # the sequencer ID created above (no 0x / $/ prefix)
  controller_key_file: proxima.key
  pace: 12
```

- **`controller_key_file`** must point to the key that controls the chain — the
  same wallet key that ran `init_genesis`. Copy, symlink or encrypt that file as
  you see fit; keep it `chmod 0600`. (`controller_key_file` is **required**; there
  is no inline-key option.)
- **`pace`** is the minimum number of ticks between two consecutive sequencer
  transactions. One tick is 80 ms, so the default/minimum `12` is ≈ 1 second. The
  node clamps any smaller value up to the ledger minimum.
- `enable: false` keeps the node a plain access node.

- **Branches need no setting.** Every sequencer above the minimum branches in the
  slots its draw allows. `produce_branches` is still read but has no effect.
- **Quiet slots.** In a slot where the sequencer has no tag-along or delegation
  request to process, it sends only a few transactions: one to start the slot, one
  backing the slot's best transactions and, when it may branch, its final transaction
  and branch. As soon as work arrives it sends as usual for the rest of the slot.
  This saves every node work, and its pattern shows nothing about its draws. Set
  `never_lazy: true` to keep the sequencer sending all its transactions in every
  slot.

The other sequencer options (`max_tag_along_inputs`, `tag_along_drain_rate`,
`logging`, `force_activity`, `standalone`, …) are documented in
[Node configuration reference](participate/node_config.md).

## (Optional) Encrypt the controller key

For better security, encrypt the controller key file:

```
proxi util key encrypt --file proxima.key
```

This prompts for a passphrase and rewrites the file as an encrypted JSON keystore
(AES-256-GCM, Argon2id key derivation). At node startup the passphrase is read
from the `SEQUENCER_KEY_PASSPHRASE` environment variable; if it is unset, the node
prompts on stdin.

**The interactive prompt is only usable when you start the node by hand.** A node
run as a system service has no terminal to prompt on, so an encrypted key would
simply fail to unlock and the sequencer would not start — see *The controller key
when running as a service* below.

Inspect or verify a key file with:

```
proxi util key info --file proxima.key --verify
```

## Start the node

Start the node as usual:

```
proxima
```

A sequencer node serves the same public API as an access node, on all interfaces by
default. Firewall the API port on a sequencer node, or set `api.disable: true` in
`proxima.yaml`, and point your wallet at an access node instead: the node that holds
the controller key should not be the one taking requests from strangers.

The log shows the sequencer configuration on startup. It typically takes ~10–15
seconds (to fill its tip pool) before the sequencer begins issuing transactions
and earning inflation, plus the fixed 1 PROX bonus whenever it wins a branch.

## Point your wallet at your own sequencer

`init_genesis` already set `wallet.sequencer_id` to your chain. With that in
place you can withdraw funds from the running sequencer chain **without stopping
it**:

```
proxi node seq withdraw <amount> [-t <target address>]
```

(The withdrawn amount must be at least 1 PROX and cover the storage deposit of
the output it creates, 9.25 PROX for a plain address; `proxi` refuses a smaller
amount before sending the request.) It is also smart to set your
wallet's tag-along sequencer to your **own** sequencer in `proxi.yaml`:

```yaml
tag_along:
  sequencer_id: <your sequencer ID>
```

Then the tag-along fees on your own transactions go back to you — making your
transactions effectively fee-less.

If you also [mine](participate/mine.md) with this wallet, send the rewards to your
sequencer:

```yaml
consolidate:
  send_to_sequencer: own
```

`proxi node mine` then pays every reward, in full, into your sequencer chain while it is
active, and falls back to delegating it while it is not.

## The controller key when running as a service

For production you typically run the node under `systemd` (see
[Running as a systemd service](participate/run_access.md) in the access-node guide). One
caveat applies specifically to the sequencer's controller key:

**Do not encrypt the controller key when the node is controlled by `systemctl`.**
A service started by systemd has no interactive terminal, so the node cannot prompt
for a passphrase on stdin — an encrypted key would simply fail to unlock and the
sequencer would refuse to start. Use a **plaintext** key file, protected by
filesystem permissions (`chmod 0600`, owned by the service user) on a secured host.

If you nonetheless must keep the key encrypted, supply the passphrase
non-interactively in one of two ways:

- set the `SEQUENCER_KEY_PASSPHRASE` environment variable for the service, e.g. via
  a restricted `EnvironmentFile`:

  ```ini
  # in the [Service] section
  EnvironmentFile=/home/proxima/node/.seqpass   # 0600; contains SEQUENCER_KEY_PASSPHRASE=...
  ```

- or place a **passphrase file** named after the key's holder ID, containing the
  passphrase, in the node's working directory.

Note that either method stores the passphrase in plaintext next to the node, which
largely defeats the point of encrypting the key — so on a single dedicated host an
unencrypted, permission-locked key file is usually the simpler and equally
reasonable choice.

## Limit what the sequencer freezes

When your sequencer freezes a delegation, it pays the delegator in advance the
delegator's share of the inflation for the whole freeze, up to 60 epochs. An epoch is
600 slots, about 1 hour 42 minutes, so a freeze lasts up to about 4.3 days. The
sequencer earns the advance back over that time. The advance comes out of the
sequencer's own balance: when the balance cannot pay it for the whole freeze, the
sequencer freezes the delegation for the longest span it can pay for, and when it
cannot pay even one epoch, it does not freeze the delegation at all. Two parameters on
the sequencer's chain limit how much it takes on:

* `--max_frozen <motes>`: the most delegated tokens the sequencer holds frozen at once
  (1 PROX = 1,000,000 motes). There is no limit unless you set one;
  `--max_frozen unlimited` removes it.
* `--max_frozen_delegations <n>`: the most delegations the sequencer freezes into any
  one epoch, 300 unless you set it; `--max_frozen_delegations default` goes back to 300.
  All delegations frozen into one epoch become free at the same moment, and this keeps
  the work of freezing them again within one or two of the sequencer's transactions.

`--max_frozen` also keeps the sequencer within the lottery's efficient range: above
about 2% of the supply each further PROX of capital counts only half (see
[How a branch is chosen](overview/branch_lottery.md)). Set it to about 2% of the supply
less your own balance, and raise it as the supply grows. Wallets also stop placing
delegations that would take a sequencer above that.

Both are set like the other parameters, for example:

```
proxi node seq set-params --max_frozen 5000000000000
```

Wallets read them from the chain. When the sequencer has no room for a delegation,
`proxi node delegate` refuses it, and the random draws of `proxi node consolidate` and
`proxi node mine` pass the sequencer over. Delegations already frozen are not affected.
`proxi node seq info` shows both limits. Setting either to 0 means the sequencer freezes
nothing more, which is how you shut it down (next section).

The node configuration key `sequencer.max_frozen_delegations` is no longer read.

## Vote and signal with oracle data

A sequencer can declare key/value pairs, its **oracle data**, in the transactions it
produces anyway. Every branch collects the declarations of its slot into one table of
who declared what, and every node checks the hash of that table, which the branch
carries. The first use is voting: when a change to the protocol is proposed, the
proposer names a key, such as `vote1`, and sequencers declare their position under it.
Nothing is binding: the table is a public record of what each sequencer declared, slot
by slot, and anyone can weigh it, for example by each sequencer's capital. The idea is
explained in [Oracle data in Proxima](blog/oracle_data.md).

**Every node must run v1.9.4 or later before slot 542000** (Monday 2026-12-21 12:13:38
UTC). From that slot nodes reject a branch whose hash does not match its table, and a
node on an earlier release would keep following branches the network rejects. Before
the slot, a mismatch is only logged. A sequencer on an earlier release declares nothing.

Set a value with `set-params`. The key is 1 to 8 printable ASCII characters, with no
spaces; the value is a UTF-8 string, or `0x` followed by hex for raw bytes, up to 255
bytes:

```
proxi node seq set-params --set-oracle-value vote1:y --until-slot 560000
```

* `--set-oracle-value <key>:<value>` sets a value. The key runs up to the first `:`.
  The option may be repeated to set several keys in one command.
* `--until-slot <slot>` makes the values set by the same command stop after that slot
  (inclusive). Without it, a value is declared until you remove it.
* `--remove-oracle-value <key>` removes a key. It may be repeated.

Each command is one set-params request, at its usual fee. To change a vote, set the key
again with the new value; to withdraw it, remove the key. `proxi node seq info` lists the
values your sequencer is set to declare under `oracle`, each key with its value and
either its until slot or "until removed". The values are stored in the
sequencer's chain, so they stay in effect whatever node runs the sequencer. The sequencer
declares them once per slot, in its first transaction of the slot other than a branch.
A slot in which that transaction does not make it into the next branch has no value from
your sequencer.

A node can also declare values from its configuration, without a request on the chain,
in a `sequencer.oracle` section of `proxima.yaml` with the same format. A key set on the
chain takes precedence over the same key in the node configuration:

```yaml
sequencer:
  oracle:
    vote1: "y"
```

To read the results, open the oracle data page of any node, `http://<node>:8001/oracle_data`.
It shows the table of the latest reliable branch: the keys ranked by the capital of the
sequencers declaring them, each with every sequencer's value and capital, refreshed every
10 seconds. The same data is in the API at `/api/v1/get_oracle_data`: the latest
reliable branch by default, `?branch=<transaction ID>` for one branch, and `&back=1` for
the branch before it on the same line. A branch built by a node on an earlier release
carries no hash, and the API reports it as uncommitted.

## Shut down a sequencer

Stopping a sequencer while delegations are frozen to it costs you and the network. You
lose the part of every advance the sequencer has not yet earned back, since a stopped
sequencer earns nothing. The network loses the coverage of your sequencer and of every
delegation frozen to it, and those delegators' tokens stay locked, earning nothing,
until their freezes end. Stopping costs nothing once no delegation is frozen. To get
there:

1. Announce the shutdown, name a sequencer to take your delegations, and stop freezing:

   ```
   proxi node seq set-params --decommissioning true --alt_target <chain ID> --max_frozen 0
   ```

   Keep the node running. Each frozen delegation becomes free when its freeze ends, at
   most about 4.3 days later. Delegators who run `proxi node consolidate` are then moved
   automatically: to the sequencer named by `--alt_target` if it can take them, otherwise
   to one drawn at random. Others can take their tokens back themselves.

   The three settings do different things:

   * `--decommissioning true` is only an announcement to wallets. They stop drawing
     your sequencer at random for new delegations, and the consolidator moves delegations off it as
     soon as it can. It does not change what your sequencer does.
   * `--alt_target <chain ID>` suggests where those delegations should go. It must be a
     sequencer chain the ledger knows, and not your own; `set-params` refuses anything
     else. Wallets take it only if that sequencer can take the delegation by the same
     rules as one drawn at random: it is running, is not itself shutting down, leaves
     delegators a share and has room. They do not follow its own `--alt_target` further.
     Wallets also follow it when your sequencer has been down for more than one epoch,
     so it is worth setting even with no shutdown planned. `--alt_target none` removes it.
   * `--max_frozen 0` is what stops your sequencer freezing. Without it, it keeps
     freezing delegations that are still sent to it, for example by wallets that
     chose it explicitly.

   You can announce the shutdown earlier than you stop freezing, and set the three
   separately. `proxi node seq info` shows all three.
2. Check progress with `proxi node seq info`. Its decommissioning section shows how many
   delegations are still frozen, when the last freeze ends, the advance you would lose by
   stopping now, and how many requests are still waiting for the sequencer. When nothing
   is frozen and nothing is waiting, it says the sequencer can be stopped at no loss.
3. Stop the node, and wait a few slots for its last transactions to settle.
4. End the sequencer chain. Its whole balance goes to your wallet:

   ```
   proxi node endchain <sequencer chain ID>
   ```

   Do not end the chain while the node is running: the two would compete for the same
   chain output.
5. Put the tokens back to work, for example with `proxi node delegate` or
   `proxi node consolidate`. Sitting in the wallet, they earn nothing and add nothing to
   the network's coverage, and your sequencer's own balance is usually the largest part
   of what it contributed.

## Notes

- **Clock sync matters most here.** A sequencer issues timestamped transactions
  continuously at its own clock time. A clock that is off by a fraction of a slot
  costs it endorsements and inflation; a clock off by a few slots takes it out of
  the consensus while the rest of the network runs fine. Keep the clock synced
  with NTP, preferably `chrony`, and check it before every start (see
  [Keep the clock synced](participate/run_access.md?id=keep-the-clock-synced)).
- **Logging.** Use the `logger` and `sequencer.logging` options to control how
  much sequencer activity is written, and to a separate file if desired (see
  [Node configuration reference](participate/node_config.md)).
- Everything from the access-node guide (snapshots, sync, browser tools, state
  cleanup, running as a service) applies unchanged — a sequencer node *is* a full
  node that additionally issues transactions.
