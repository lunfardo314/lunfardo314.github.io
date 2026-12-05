# How a branch is chosen

> These rules apply from slot 448020, Thursday 10 December 2026, 08:54 UTC (library upgrade 9).

Every slot (10.24 seconds), the sequencers that build the ledger may each close the slot with a **branch**: a transaction that fixes the ledger state at the slot's end. Several branches can compete for the same slot, and only one of them becomes part of the agreed history. That choice decides two things: which sequencer earns the **branch bonus**, and, where competing branches disagree, which of the slot's transactions stay. This page explains how the choice is made. How branches fit into consensus in general is in [Cooperative consensus](overview/consensus.md).

## Capital

The choice depends on a sequencer's **capital**: its own balance, that is the tokens on its sequencer chain output, plus the coverage frozen with it by delegations.

- Delegations count toward a sequencer's chance only while they are frozen with it; a freeze that has run out no longer counts.
- Tokens in the controller's ordinary wallet outputs do not count.

## Who may make a branch

In every slot each sequencer has one **random draw**. Nobody can choose or predict it in advance: it is computed from the previous branch and the slot with a cryptographic function under the sequencer's own key, and anyone can check it. A branch is valid only if its sequencer's draw for the slot falls under a threshold that grows with its capital. A sequencer with more capital is allowed to branch in more slots; a very large one may branch in every slot.

As a result far fewer branches are made per slot than before, about a dozen when most of the capital takes part, however many sequencers there are. The bootstrap sequencer, the one that started the network, may always make a branch, so that the network never runs out of them; it wins only a slot no other eligible branch reaches.

## Which branch wins

No ledger rule picks the winner. The ledger decides which branches are valid, and every node agrees on that; which valid branch to build on is each sequencer's own choice, its strategy, and the branch most of the capital builds on is the one that survives (see [Cooperative consensus](overview/consensus.md)). What follows is the strategy of the reference sequencer, the one shipped with the node. It is built so that following it is what pays: a sequencer that builds on the branch the others build on keeps its transactions in the agreed history.

The reference sequencer builds on the branch that gives its next transaction the most coverage. A branch's own contribution is counted only over what the other sequencers could see and take in during the slot, so holding transactions back until the end of the slot and publishing them only in one's own branch brings nothing.

The branches that took in everything the network shared therefore tie, and among them it prefers the winner of a **lottery weighted by capital**. The same random draw that let a branch in also ranks it: the smaller the draw compared with the sequencer's capital, the better. Winning a slot follows capital.

A sequencer's chance of winning grows with its capital. For each PROX of capital, the chance rises up to about 1% of the supply, stays flat between about 1% and 2%, and declines slowly above 2%; a heavier sequencer still always has a better chance than a lighter one. Between about 1% and 2% of the supply, splitting the same capital over several sequencers does not raise the chance.

## The bonus

The winning branch earns its sequencer a fixed **1 PROX**, always added on top of the branch's chain inflation. Nobody bids for it, and winning never costs the winner anything.

**The bonus is the only thing at stake.** Winning or losing a slot does not change how much chain inflation a sequencer earns, the cut it takes from its delegators' inflation, or the tag-along fees it collects. Those come from its ordinary transactions, which every sequencer issues in every slot and which end up in the agreed history whichever branch wins. A sequencer that never wins a branch still earns all of them; the winner earns 1 PROX more.

## Capital counts only once it has been held

Time is divided into periods of 60 slots, about ten minutes. The capital a branch is weighed with is the least the sequencer held, without interruption, since the start of the previous period. So capital moved in, or a new chain, counts only after one to two full periods: capital cannot be moved in to target a draw that is already known. Capital moved out stops counting at once.

| Case | When it starts to count |
|---|---|
| a new sequencer chain | 60 to 120 slots after it is created |
| capital moved in, a delegation frozen with the sequencer included | once held through a full period: 60 to 120 slots |
| capital moved out | at once: the weight drops |
| a sequencer that was idle and comes back | at once, with what it held throughout |
| a change of the draw's key (below) | after one period: 60 slots |

Coverage itself, and what a delegator earns, are not delayed: a frozen delegation counts toward coverage and inflation at once, as before. Only the lottery waits.

## What keeps the network moving

The threshold is set so that some sequencer is eligible in almost every slot. Backstops make sure a slot without a branch does not last:

- after an empty slot, every sequencer's chance doubles;
- four empty slots in a row switch the threshold off: every sequencer may branch;
- when less of the capital takes part, the threshold opens: gradually below 80% participation, and below 60% there is no threshold at all.

## The key of the draw

Each sequencer output records the key its random draw is checked against, its **VRF key**. It is the key that signed the chain's origin. It can change only in the first slot of a 60-slot period, and only to the key of whoever signs that transaction; a branch that changes it has no lottery weight for the rest of that period. So a sequencer cannot shop among keys for a better draw.

The sequencer's controller key, the key that signs its transactions, can now change at any transition. This prepares for one-time keys rotated at every transition, a step toward resistance to quantum attacks.

## Why it works this way

- **Capital decides, not speed.** Before, every sequencer could branch in every slot, and the one that reached the others first usually won. Now the sequencers following the reference strategy prefer, among the branches that took in what the network shared, the winner of a lottery in proportion to capital.
- **Fewer branches, less work.** Every branch costs every node work to check and store. A dozen eligible branches per slot replace one from every sequencer.
- **No gain from splitting or from moving capital around.** Within the efficient range, several small sequencers have no better chance than one with the same capital. Capital moved between sequencers counts nowhere for a full period, so it cannot follow the draws.
- **No run of wins keeps itself going.** A winning branch sets the starting point of the next slot's draws, but the capital and the keys those draws are weighed with were fixed a full period earlier, so a winner cannot steer its way to the next win.

## What it means for you

### If you run a sequencer

**Only the bonus depends on winning.** Your chain inflation, the cut on your delegations and the tag-along fees you collect are earned by your ordinary transactions in every slot, whether or not your branch wins. The lottery decides only who gets the 1 PROX bonus of each slot.

**Your capital is what wins.** How often your sequencer may branch, and how often its branch wins, both grow with its capital, and own tokens and frozen delegations count the same. Over time your sequencer wins about its share of the capital taking part. The bonus is 1 PROX per won slot, about 3.08 million PROX a year shared among all sequencers. Today, with about 100 million PROX in existence, that is roughly 3 to 4 PROX a year for every 100 PROX of capital in the efficient range (below). It falls as mining grows the supply, to a few tenths of a PROX by the end of mining.

**The efficiency curve, in practice.** What a PROX of capital is worth in the lottery depends on the size of the sequencer it sits in, measured against the supply:

| Sequencer's capital | Each PROX it holds counts | Adding one more PROX |
|---|---|---|
| well below 1% of the supply | about half | counts about half, more as the sequencer grows |
| just below 1% | nearly fully | counts the most, up to one and a half times |
| between about 1% and 2% | fully | counts fully |
| above about 2% | less than fully, falling towards half | counts half |

At a supply of 100 million PROX the range runs from about 0.9 to 1.8 million PROX: a sequencer of 450,000 PROX wins about three quarters as much per PROX as one inside it, and so does one of 3.6 million. The range moves with the supply, which grows about tenfold while mining lasts, so a sequencer that stands still slides below it. `proxi node seq info` shows your capital, the range at today's supply and how much one more PROX would add.

**Grow toward the range, and attract delegations.** Below 1% of the supply, every PROX added, your own or delegated, counts at least as much as it would in a sequencer above 2%, and more the closer you get to 1%. Compared with what you already have, it raises your chance far more than it would raise a large sequencer's. That is why delegations matter most to small and medium sequencers, and why the wallets send them there: when `proxi node consolidate`, `proxi node mine` or `proxi node delegate` draws a target, one of the three things it compares is how much the delegation would add to that sequencer's weight. Sequencers just below 1% come first on it, then those in the range, and those above 2% last. A wallet does not place a delegation that would take a sequencer above 2%, unless every target is already that large.

**Above the range, cap your size.** Above about 2% each further PROX counts half. Set `max_frozen` so that your own balance plus what you freeze stays near 2% of the supply (see [Limit what the sequencer freezes](participate/run_sequencer.md?id=limit-what-the-sequencer-freezes)). If you hold much more than that, two sequencers in the range win more than one large one; each needs its own machine and its own minimum.

**The cut you ask is your price.** When a wallet draws a target, it weighs the cut a sequencer keeps from its delegators' inflation as much as the other two things together: uptime over the last 360 slots, about an hour, and how much the delegation would add to the sequencer's weight. A lower cut attracts more delegations. Each delegation earns you the cut on its inflation, and it also raises your chance in the lottery. Chain inflation is about 10% a year, so a 4% cut brings you about 0.4 PROX a year per 100 PROX delegated, while the same 100 PROX in the efficient range brings you roughly 3 to 4 PROX a year in bonus today. While mining lasts, the bonus is worth far more than the cut, and a modest cut that brings delegations pays better than a high one that keeps them away. As the supply grows the bonus shrinks, and by the end of mining the cut becomes the main income. A cut of 0 leaves you out of every wallet's draw: a sequencer keeping nothing would run at a loss.

**Stay up.** Uptime counts in the draw of every wallet, and the advances you paid on frozen delegations are lost while your sequencer earns nothing. Restart rarely, and one sequencer at a time.

**Plan capital moves.** Capital you add, including a delegation frozen with you, counts in the lottery only after 60 to 120 slots; capital you withdraw stops counting at once. Withdraw rarely, and in one go.

**Keep your key.** Changing the controller key is possible at any time, but your sequencer then cannot branch until the start of the next 60-slot period, when its draw's key moves to the new key, and its capital counts again only a full period after that: up to two periods, 10 to 20 minutes, without a branch.

**Nothing new to configure.** A sequencer with nothing to process in a slot sends only a few transactions in it: one to start the slot, one to back the slot's best transactions and, when it may branch, its final transaction and branch. This saves work for every node. To keep the sequencer sending all its transactions in every slot, set `sequencer.never_lazy: true` (see [Running a sequencer node](participate/run_sequencer.md)).

### Fairness: a big own capital is no head start

- **A PROX is a PROX.** Your own tokens and the tokens delegated to you count the same. A sequencer with little of its own and many delegations stands exactly where a rich one with the same capital does.
- **No reward for being big.** The weight per PROX is highest between about 1% and 2% of the supply and falls above it, so a very large own balance earns less per PROX in the lottery than a sequencer in the range. Splitting the same holding into several sequencers in the range wins only what the holding would win in proportion anyway.
- **No reward for speed.** Before, the sequencer whose branch reached the others first usually won the slot. Now holding back or racing brings nothing: among the branches that took in what the network shared, the reference strategy prefers the lottery's winner.
- **Proportional, not more.** A larger sequencer still wins more slots than a smaller one, in proportion to its weight. That is the fair share of what it puts at work, not a head start.

### If you delegate

A delegation adds to its sequencer's chance only while frozen, and only after a full period. The consolidator and `proxi node delegate` prefer sequencers where your delegation adds the most and avoid those it would take above the efficient range (see [The wallet consolidator](participate/consolidate.md)). Your own earnings do not depend on the lottery: you receive your share of the chain inflation as before.

### If you only hold tokens

Nothing changes for you.
