# The wallet consolidator

> **Pre-launch notice.** The network is in its centralized pre-launch phase. The founder can
> stop or reset it at any time, without notice. Tokens mined or held on a pre-launch network
> confer no rights, will not be carried over, and cease to exist when the network is reset.
> Nothing is sold and nothing is promised; take part for the exercise. See
> [Please read before taking part](README.md).

Any wallet that receives tokens in many small pieces ends up with a pile of outputs: mine
rewards, incoming payments, fees returned by a sequencer that never took them. Each piece
is permanent state that every node carries, and tokens sitting in a pile earn nothing and
are slowly diluted (see [Put your tokens to work](participate/active_tokens.md)). You can tidy up by
hand: `proxi node compact` sweeps the outputs into one, and `proxi node delegate amount`
puts them to work. For a wallet that keeps receiving, that is not convenient. So there is
a process that does it for you, continuously, in the background. It is a command of its
own, run beside anything else on the same wallet profile, `proxi node mine` included:

```
proxi node consolidate
```

The consolidator is a general wallet utility. It only looks at the wallet account, never
at what fills it, so it serves a shop receiving payments, a miner, or anyone who wants a
tidy wallet whose surplus keeps earning. Like the miner and the sequencer, it
acts on behalf of the token holder and earns the holder as much as it can, which in
Proxima means keeping the tokens in consensus.

**Every miner must run it.** On every mining wallet, GPU miners included, run
`proxi node consolidate` permanently beside `proxi node mine`. Earlier versions of these
pages called it optional for miners; that no longer holds. The miner places each new
reward (see [Mining](participate/mine.md)); the consolidator looks after the delegations
the rewards are already in, and without it they slowly stop earning:

* it re-delegates a delegation whose sequencer stopped, can no longer freeze it, or has
  announced that it is shutting down, to one that can, since a delegation earns only
  while it is frozen;
* it folds small delegations together and sweeps plain outputs into consensus;
* it moves delegations off small sequencers, which from
  library upgrade 6 cannot freeze them; see
  [Delegations at small sequencers](participate/consolidate.md?id=delegations-at-small-sequencers)
  below. This works only while those sequencers still run, so start the consolidator now.

It does all this without asking. It needs **a few PROX of the wallet's own** on plain
outputs, to pay the fee of a stop request; it always keeps `minimum_balance_prox` there.
A mining wallet's rewards all go into consensus, so a new one has none: send it a few PROX
from another wallet, or let one reward go to the wallet itself with `mine.payout_address`
(see [Mining](participate/mine.md)).

## Running the consolidator

Run it on the wallet profile to keep tidy, and leave it running. Every 10 seconds it
reads the wallet account and, when there is enough to act on, builds one transaction and
submits it. It does not wait for the transaction to settle; the next check sees the
result. A check that finds nothing to do costs nothing; every 5 minutes one of them
prints a status line: what the wallet holds, and why nothing was done.

**What it consumes.** Plain outputs of the wallet, which is what a mine reward or an
incoming payment is, and tag-along fee outputs the wallet once sent to a sequencer that
never took them. Nothing else is touched. It consumes the smallest outputs first, up to a cap per transaction, and
whatever does not fit is picked up on a later pass.

**When it acts.** Two settings decide it. The **threshold**, 300 PROX by default, is the
balance worth acting on: the consolidator acts once the consumable outputs hold more than
that and there are at least two of them, since one large output is not scattered and is
left alone. Independently of the balance, it acts once a set number of outputs have piled
up, 10 by default, whatever they hold; in that case it only folds them into one output and
nothing leaves the wallet.

The **minimum balance**, 100 PROX by default, is the pocket change above: the wallet
always keeps that much on plain outputs, and only what is above it moves.

**Where the tokens go.** Everything above the minimum goes to one of three places,
chosen in the wallet profile:

* **to your own sequencer**, if you run one: `send_to_sequencer: own`. The tokens join the
  sequencer's capital and earn inflation without a cut. Before each transfer the
  consolidator checks that the sequencer is really controlled by this wallet and is
  currently active;
* **into a delegation**, the default: `autodelegate: random` draws an active sequencer on
  every action, `autodelegate: <sequencer ID>` always delegates to that one. How the draw
  and the delegations work is described below;
* **nowhere**: with `autodelegate: none` the tokens stay in the wallet, folded into a
  single output. Better than a pile, but still diluted.

Sending takes precedence over delegating. If the chosen destination cannot be used right
now, for example the target sequencer has not produced anything recently, the consolidator
says so and folds the outputs into one instead. It never silently turns a transfer into a
delegation.

## How it delegates

**A price taker.** A sequencer publishes the share of the inflation it keeps for itself.
The consolidator accepts that: every delegation it makes or renews requires exactly what
its target leaves. It does not read `delegate.minimum_cut`, and a delegation it made is
never refused by its target as unprofitable.

**A random draw biased by a rating.** With `autodelegate: random` the target is drawn
among the sequencers active in the last few slots. The draw is not uniform: the sequencers
are rated on several criteria and the better rated are drawn more often, though every
candidate keeps a chance. A sequencer that keeps no cut at all is not a candidate, since
a sequencer working for nothing would run at a loss. Nor is one asking a tag-along fee
above your `tag_along.max_fee`, since a stop request would have to pay it. A sequencer that has set limits on
what it freezes and has no room left for the delegation is left out of the draw (see
[Limit what the sequencer freezes](participate/run_sequencer.md?id=limit-what-the-sequencer-freezes)).
So is a sequencer below the minimum a sequencer needs to freeze delegations (see below),
and one whose operator has announced that it is shutting down (see
[Shut down a sequencer](participate/run_sequencer.md?id=shut-down-a-sequencer)).
A delegation is not placed where it would take its target above the efficient range of
the branch lottery, about 2% of the supply, unless every candidate is already that large
(see [How a branch is chosen](overview/branch_lottery.md)). The criteria are

* the cut it keeps from its delegators' inflation (less is better, counted twice, so the
  price weighs as much as the other two together);
* its uptime: in how many of the last 360 slots, about an hour, one of its ordinary
  transactions (not a branch) made it into the agreed history (more is better);
* how much the delegation would add to its weight in the branch lottery (more is
  better): most for a sequencer just below about 1% of the supply, fully for one between
  about 1% and 2%, about half for a very small one or one above about 2%.

`proxi node seq_rating` prints the current rating and each sequencer's draw chance.

**Where a moved delegation goes.** When the consolidator moves a delegation to another
sequencer, it picks the new one in this order:

1. the sequencer set in `autodelegate`, if there is one. It is used even when it has
   announced a shutdown, since you chose it; the consolidator logs a warning;
2. otherwise, when the sequencer the delegation leaves has announced a shutdown or has
   been down for more than one epoch (600 slots, about 1 hour 42 minutes), the
   alternative sequencer its operator named, if it could be drawn at random: active, not
   shutting down itself, keeping a cut, able to freeze and with room for the delegation, a tag-along fee within
   your ceiling (the efficient range of the lottery is not checked for it). Only that one alternative is tried: if it is itself shutting down or cannot
   take the delegation, its own alternative is not followed, and the log says why;
3. otherwise a random draw, as above.

A delegation still frozen cannot be moved: it is moved once its freeze ends.

**Two numbers shape the delegation set:** how many delegations to have, and how large
one should be. The defaults are **5 delegations of 10,000 PROX**. The consolidator grows
one delegation to that size before starting the next, up to that number; from then on
it tops up the smallest one. How the tokens are added depends on the delegation's state.
One the wallet can spend right now, because it is not frozen or its freeze has run out,
is re-delegated by the wallet with the added amount, for the tag-along fee. A frozen one
is topped up **through its target**: the consolidator sends the amount to the target
sequencer as a top-up request, and the sequencer adds it to the delegation in place,
within a tick, with the freeze and the share unchanged and your advance on the added
tokens paid up front. A top-up request pays no fee, and a sequencer takes one only from
a minimum amount, 90 PROX unless it set more. If the delegation the rule picks cannot be
reached this pass, because its target is quiet, the amount is under the target's
minimum, or the target now keeps more than the delegation leaves it, the consolidator
falls through to the next delegation in the order, then to a new one, so the payouts
never wait on one delegation.

A new delegation must hold at least the storage deposit of a delegation output, about
41.75 PROX today. The consolidator does not submit a smaller one; it waits until there
is more to move.

**It tidies what is already there.** Before sweeping anything, every pass looks at the
delegations the wallet can spend right now and does one of two things, paying the fee
out of the delegation itself:

* with more delegations than the target number, the smallest one is folded into the
  largest one, which is delegated again with the combined balance;
* a delegation whose target has gone quiet, or now keeps more than the delegation
  leaves it (its target refuses to renew it), or has no room left under the limits it
  set on what it freezes, or is below the minimum a sequencer needs to freeze delegations, or is not
  the sequencer you configured, is delegated again to
  a fresh target. So is a delegation its target has put on hold, and one its target has
  not frozen within 60 slots (about 10 minutes) of when it could have. When a freeze
  ends, the target cannot freeze the delegation again during the first 60 slots, which
  are reserved for you; the 10 minutes count from the end of that time;
  one too small to be delegated again on its own, because after the fee it would no
  longer cover the storage deposit of a delegation, is folded into the largest delegation
  the wallet can spend, or, when there is none, ended and its balance returned to the
  wallet, where the next sweep picks it up.

Delegations made by an earlier version of the consolidator, by `proxi node mine`, or by
hand are treated the same way, so a wallet with a pile of small or stalled delegations is
brought to the target count and put back to work without any action on your part.
Frozen delegations are left alone: they are earning, and they belong to their target
until they thaw. The one exception follows.

## Delegations at small sequencers

From library upgrade 7, slot 283000, a sequencer holding less
than **20,000 PROX of its own** and less than **100,000 PROX of coverage** (its own balance
plus the delegations frozen to it) can no longer freeze new delegations, produce branches
or work in the last ticks of a slot. It regains all of that once it reaches either bound.
(From upgrade 6 until then, the bound was 10,000 PROX of its own.)
A delegation already frozen at such a sequencer would stay there until its freeze runs
out, and could not be frozen there again.

The consolidator does not wait for that. For each delegation frozen at an active
sequencer under the minimum, it sends that sequencer a **stop request**, one per pass and
not repeated while the first may still be taken. The sequencer puts the delegation on
hold; on a later pass the consolidator re-delegates it to a sequencer that can freeze it,
as for any delegation that stopped working. The part of the inflation the sequencer paid
you in advance, for the time it will no longer hold the delegation, goes back to it.

The request fee comes from the wallet's own plain outputs. If there are not enough, the
consolidator says so in its log and the delegation waits for its freeze to end. Only a
running sequencer can take a stop request: once a small sequencer has shut down, its
delegations wait for their freezes to end. That is why the consolidator has to be running
while those sequencers still are.

`proxi node delegate status` shows where your delegations are, and
`proxi node delegate askstop` sends the same kind of request by hand.

**Configuration.** A section of the wallet profile, created by `proxi config wallet` with
every key at its default. Every key has a command-line flag of the same name that
overrides it:

```yaml
consolidate:
    # act once the consumable balance exceeds this, in PROX
    threshold_prox: 300
    # balance always kept in the wallet on plain outputs, in PROX
    minimum_balance_prox: 100
    # most outputs one consolidating transaction consumes
    max_inputs: 30
    # fold the outputs into one as soon as this many have piled up, even below the threshold
    compact_at: 10
    # 'own' sends everything above the minimum to wallet.sequencer_id;
    # a sequencer ID sends it to that sequencer; empty leaves it in the wallet
    send_to_sequencer:
    # applies only when send_to_sequencer is empty: 'random' (the default),
    # a sequencer ID, or 'none' to only fold the outputs
    autodelegate: random
    # number of delegations to build up to
    target_delegations: 5
    # size a delegation is grown to before the next one is started, in PROX
    target_delegation_prox: 10000
```

| Key | Flag | Default | Meaning |
|-----|------|---------|---------|
| `threshold_prox` | `--threshold-prox` | 300 | Balance over at least two outputs that triggers a consolidation, in PROX. Must be at least the minimum, and with delegation on, the threshold less the minimum should be at least the 90 PROX a top-up request must carry, or frozen delegations are never topped up; the consolidator warns at startup otherwise. |
| `minimum_balance_prox` | `--minimum-balance-prox` | 100 | Balance kept in the wallet, in PROX. Must be at least the storage deposit of one output, about 9.25 PROX. |
| `max_inputs` | `--max-inputs` | 30 | Outputs one transaction consumes, 2 to 256. |
| `compact_at` | `--compact-at` | 10 | Fold the outputs into one once this many have piled up, even below the threshold. |
| `send_to_sequencer` | `--send-to-sequencer` | empty | `own`, a sequencer ID, or empty. |
| `autodelegate` | `--autodelegate` | `random` | `random`, a sequencer ID, or `none`. Empty reads as `random`. Ignored while `send_to_sequencer` is set. |
| `target_delegations` | `--target-delegations` | 5 | Number of delegations to build up to; beyond it existing ones are topped up, extra ones are folded together. The older name `max_delegations` is still read when this key is absent. |
| `target_delegation_prox` | `--target-delegation-prox` | 10000 | Size a delegation is grown to before the next one is started, in PROX. |
| `status_period` | `--status-period` | `5m` | How often a status line is printed while nothing is done; `0` turns it off. Not in the generated profile. |

The tag-along fee and its target come from the `tag_along` section of the profile, as for
every other wallet command, and are read again before every transaction, so a sequencer
changing its fee or going quiet does not leave the consolidator building transactions
nobody picks up. `tag_along.max_fee` (1 PROX unless set) is the most it pays as a fee:
a random tag-along target asking more is not drawn, a configured one asking more gets no
transaction, and a stop request to a sequencer asking more is skipped, each with a line
in the log. Sending to a sequencer with `send_to_sequencer` is not limited by it, since
the whole amount is the tag-along. `delegate.minimum_cut` is not read: the consolidator
takes the cut each sequencer offers.

**What you see.** At startup a banner with the settings in force: the account, the
minimum, when it acts, the destination and the tag-along target. Then one line per event:
what was consumed, what moved and where, what was kept, and the transaction ID; or why an
action was deferred; or a node error, which is retried on the next pass. Run it with `-v`
to see every output classified and the retries.

**One transaction at a time.** The consolidator remembers the outputs it consumed and
stands still while any of them is still reported in the account. If they are still there
after 3 minutes the transaction is presumed lost and the next pass starts from a fresh
snapshot. This is what keeps it from spending the same outputs twice.

## A cold wallet

The wallet that receives the payouts, a miner's or the controller of a sequencer, needs its key on a machine that is always online: it is a hot key. Normally everything the consolidator creates is controlled by that same key. With a cold wallet, what the consolidator moves out ends up controlled by a second key instead: as plain outputs of the cold account, or as delegations whose master is the cold account. The hot wallet keeps receiving and keeps its minimum balance, so losing the hot key loses at most that minimum and what has arrived since the last pass.

Describe the cold wallet in a section of the wallet profile, next to `wallet`, and start the consolidator with `--target-cold`:

```yaml
cold_wallet:
    # the cold account; must differ from wallet.holder_id
    holder_id: <cold holder ID>
    # the cold key's file: required in key mode, optional in address mode
    key_file: cold.key
    # false (the default) for key mode, true for address mode
    address_mode: false
```

```
proxi node consolidate --target-cold
```

The section is read only with `--target-cold`, and the flag refuses to start without it. All other settings keep their meaning; only where the moved tokens land changes. With `autodelegate: none` they go to a plain output of the cold account; otherwise into delegations mastered by the cold account, or to the sequencer named by `send_to_sequencer`. There are two ways to run it.

**Key mode**, the default. The consolidator unlocks the cold key at startup and holds it for as long as it runs. A move to the cold account's plain outputs is one transaction, signed by the hot key. A move into a delegation or to a sequencer is two transactions: the hot key moves the tokens to the cold account, and the cold key moves them on. The two are built and sent together, and the first settles only with the second, since it pays no fee and no sequencer takes it alone. Key mode has two conditions:

* the cold account must already own an output, because nodes ignore a transaction from an account the ledger does not know. Send it any amount with `proxi node send` and start the consolidator once that has settled; until then it refuses to start and says so;
* the key file must belong to `holder_id`. Its passphrase is read from a passphrase file named after the cold holder ID, or asked for on the terminal. `PROXIMA_KEY_PASSPHRASE` is never used for the cold key: it is the hot key's.

**Address mode**, `address_mode: true`. Only the cold account's holder ID is needed, and the cold key can stay off the machine. Every move is one transaction signed by the hot key: a delegation with the cold account as its master, a top-up request, or a transfer to the sequencer. The ledger allows each of these without the cold key. A top-up request or a transfer to a sequencer is sent from the hot wallet, so one the sequencer never takes comes back to the hot wallet. The price is that `proxi` cannot check that the cold key exists or matches the holder ID: **a mistyped `holder_id`, or a key that was lost or never made, sends everything the consolidator moves to an account nobody can spend from.** The consolidator warns about this at startup.

**The delegations.** With `--target-cold`, the delegations the consolidator counts, grows and tops up are the ones mastered by the cold account. Tidying them as described above (folding, re-delegating, stop requests) spends them as their master, so it needs the cold key: in address mode without `key_file`, a cold delegation whose sequencer stops or no longer freezes it stays where it is until the consolidator runs with the key. Delegations still mastered by the hot key are moved to the cold master, one per pass, in both modes: each is re-delegated with the cold account as its new master, for the tag-along fee. A frozen one waits until its freeze lets the master spend it; one too small to stand alone is folded into another, or returned to the hot wallet and swept with the rest.

**The cold account's outputs.** Each move to the cold account's plain outputs leaves one more, and so do payments from elsewhere. When the cold key is present, in either mode, the consolidator also folds them into one once `compact_at` of them have piled up.

**What it protects against.** In key mode the cold key sits in the consolidator's memory. That protects against losing the hot key, which usually sits in more places: the miner, scripts, other `proxi` commands. It does not protect against someone taking over the machine that runs the consolidator. In address mode the cold key need not be on the machine at all, so a stolen hot key or machine loses only the hot wallet's minimum, what arrived since the last pass, and top-up requests not yet taken.
