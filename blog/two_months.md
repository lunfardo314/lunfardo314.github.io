# Proxima take 1: two months on, and how it lives on

*18 December 2026*

## 0. Summary

- **Take 1 started on 18 October 2026.** Two months later it has gone through 74 releases, nine library upgrades, one exploit and many incidents, and it is still the same ledger. It was never reset or edited by decision; the only tokens ever removed were the exploit's, by a listed hardfork; no honest holder's balance was touched.
- **The founder already cannot advance the ledger alone.** That needs 7/12 of the supply, and the bootstrap capital is now below it.
- **It is a sound ledger, so there is no reason for a take 2.** From now on we call it the **mainnet**. The idea of resetting it is dropped from all wording.
- **The community made it.** Far more sequencers, miners and outside activity than anyone expected, and most bug and exploit reports came from the community (chapter 3).
- **It is still centralized.** The bootstrap capital held 55.7% of the supply on 18 December and keeps a large say for months. On the current mining pace it falls below half of the supply in early January, below 1/3 at the end of February and below 15% around July 2027 (section 2.4).
- **Nobody in particular owns the protocol.** There are no upgrade keys and the code is MIT. The ledger changes only when the majority of the sequencing capital runs the change, 7/12 of the supply in the current setup. Most of that capital is delegations, which move freely between sequencers.
- **How a change is made: a Proxima Improvement Proposal (PIP), signalled on the ledger.** Anyone can write a PIP. Sequencers state their support as declarations in the oracle data, delegators move to the sequencers whose position they back, and the result can be read objectively at the deadline. Sequencer operators still decide in the end, by upgrading or not.
- **Further development, research and promotion need an organization of their own, paid for by an on-ledger treasury.** Ideally, it should be created on the initiative of the biggest token holders and the community. The founder intends to support and develop the protocol, help the community and transfer knowledge to it, just like until now. While still a significant token holder, he will support credible initiatives of teaming up in the form of a foundation or a similar entity (the treasury in section 7.2, the founder's position in section 8).
- **All disclaimers stand:** no promises, no liabilities, no obligations. Only the words about a reset are removed.

---

# Part I. Progress report

## 1. What we started with

- **Take 0, the pre-launch, was stopped on purpose on 8 October** and its ledger erased, as announced. It had mined about 24.5M PROX, and the bootstrap share had come down to 70%. What it taught went into take 1 as breaking changes: the mining pace, the emission schedule, the delegation top-up and the mine payout options.
- **Take 1 launched on 18 October 2026.**
- **Genesis:** 60M PROX of bootstrap capital (6% of the 1,000M target base supply) on five bootstrap sequencers; 940M PROX to be mined.
- **Mining:** 95 PROX per transit, about one transit per slot, until 17 December; since then the reward rises linearly.
- **Ledger description:** `Proxima take 1. Hinc itur ad astra`.

## 2. Expectations against reality

### 2.1 What was expected

- **One pre-launch, then a reset that probably survives.** The published intention ([fair launch](overview/fair_launch.md), section 9) was one pre-launch and then a reset that "probably survives into the decentralized mainnet". Take 0 was the pre-launch; take 1 is that reset.
- **A centralized phase with a reset option.** Each take has one, in which the founder may reset at any time. The option was designed to run out on day 60 (17 December), when the mined supply brings the bootstrap capital below 7/12 of the supply.
- **Reset rules.** Lines on idle capital, the number of community sequencers, concentration, the bootstrap share, critical bugs and 30 TPS ([reset rules](blog/archive/reset_rules.md), section 2.5).
- **Expected difficulties** (fair launch, section 10): early concentration of mining, difficulty tuning, participation mechanics and the scalability of delegation, "new consensus, new tokenomics, unproven code. It may fail outright."
- **"After the reset ... the covenant is fixed"**, said of the mining rules (section 9). Reality differed (2.2).
- **Expectations never written down.** The design was for up to about 100 sequencers, with a theoretical maximum of about 100 TPS on today's hardware. Nothing was expected about mining pools, an exchange listing or independent development, including deep modifications of the sequencer strategies. People were expected to team up, in some organizational form, to carry on the research and development; that has not happened yet, and it is what Part II is about. Nor did we expect community attention this active, which is inspiring.

### 2.2 What happened

- **The network ran the whole time.** It halted for a few minutes twice on 8 November, crashed once on every node on 15 November (restarted automatically), and had one rollback on 9 November (section 4). It was never stopped or reset.
- **More change than expected.** 74 releases and 9 ledger library upgrades in 8 weeks, each activated live at an announced slot. Most were driven by things only a live network shows: for example the speed bias in the branch lottery, the settlement of competing mine transits, ledger holes exploited by hackers for profit, and ledger holes found by audits and by honest community developers.
- **The mining rules were simplified.** Upgrade 6 dropped the VRF, after exploits of VRF mining that broke fairness among miners, and moved to a pure hash-based proof of work, with the payout at the miner's choice. The emission schedule, the amounts and the pool stayed as published. The claim that the covenant is fixed after the reset was wrong, and we say so.
- **One serious exploit, contained without a reset** (section 4).
- **Participation far larger than expected.** Up to ~180 participating sequencers in mid-November, against the up to 50-100 expected; 44 active today (5 bootstrap, 39 community). The number fell in steps, each just after a hardfork that many small sequencers did not upgrade for (upgrades 7, 8 and 9). Throughput followed: confirmed transactions peaked at about 70 TPS sustained, with ~180 sequencers, in mid-November, against the planned theoretical maximum of 100 with the current hardware and the 30 TPS of the reset rules, and, after number of optimisations, run at about 12 TPS today.
- **Concentration in mining and sequencing**, as expected: before upgrade 2 one sequencer won 83% of the slots. The branch lottery was rebuilt three times.
- **An ecosystem nobody planned.** Many miners and mining pools, an exchange listing, and community development: several explorers and wallets, and about a dozen pull requests to the repository from five outside contributors since launch, most of them merged.
- **The bootstrap share falls more slowly than planned.** The exploit inflated the supply and then the burn shrank it, and mining paused for 1000 slots at upgrade 6. The design point, the bootstrap capital below 7/12, was reached around day 56.

### 2.3 Main figures (18 December 2026)

Read from the network monitor of a public node, [`http://79.137.70.25:8001/monitor`](http://79.137.70.25:8001/monitor).

| Figure                                                                                                  | Value                                                                                                       |
|:------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Supply                                                                                                  | 109.54M PROX                                                                                                |
| Bootstrap capital                                                                                       | 61.02M PROX, 55.7% of supply                                                                                |
| Mined                                                                                                   | 43.39M PROX in 460,986 transits, 39.6% of supply                                                            |
| Burned                                                                                                  | 5.01M PROX at slot 357000 (the exploit's frozen outputs)                                                    |
| Remaining to mine                                                                                       | 896.61M PROX                                                                                                |
| Mining                                                                                                  | 10 miners in the last hour, pace 1.10 slots per transit, difficulty 46; the reward rising since 17 December |
| Sequencers                                                                                              | 70 chains, 44 active (5 bootstrap, 39 community)                                                            |
| Nodes                                                                                                   | 147 known, 37 of them sequencer nodes, median 13 peers                                                      |
| Delegations                                                                                             | 1,636, holding 98.10M PROX, **89.6% of supply**                                                             |
| Controllers (accounts)                                                                                  | 1,268                                                                                                       |
| Capital at work on active sequencers                                                                    | 98.93M PROX, 90.3% of supply                                                                                |
| Idle capital                                                                                            | 9.15M PROX, **8.4% of supply**                                                                              |
| Carried by the bootstrap sequencers                                                                     | 35.74M PROX, 32.6% of supply                                                                                |
| Carried by the 39 active community sequencers                                                           | 63.19M PROX, 57.7% of supply, of which 2.94M (4.7%) their own                                               |
| Fewest sequencers able to stall the ledger (over 5/12 of the supply, own plus frozen delegated capital) | 7                                                                                                           |
| Fewest sequencers able to advance the ledger alone (over 7/12)                                          | 12                                                                                                          |

### 2.4 The bootstrap share ahead (projection)

On the current mining pace, with no pauses:

| Bootstrap capital below | Around             |
| ----------------------- | ------------------ |
| 1/2 of supply           | early January 2027 |
| 5/12                    | end of January     |
| 1/3                     | end of February    |
| 1/4                     | early April        |
| 15%                     | end of June        |
| 10%                     | mid-September 2027 |

The monitor shows 8 January for a different milestone: the mined tokens overtaking the bootstrap capital. The bootstrap share of the supply falls below 1/2 about a week earlier, because the supply also holds the inflation earned by everyone else.

A branch is healthy with 7/12 of the supply. Below 7/12, where the bootstrap capital is now, it can no longer advance the ledger alone; below 1/2 it is a minority; below 5/12 it can no longer stall the ledger by withdrawing either.

### 2.5 The reset rules, looking back

The [reset rules](blog/archive/reset_rules.md) were never strict rules. Some were vague (what counts as idle mined capital), some turned out to mean little (the own share of community sequencers, when nine tenths of the supply is delegated), and the rules themselves said that "the trend matters as much as the level". They were an expectation of a trend. Read on 18 December, that trend was essentially met and exceeded, enough to continue:

- **Community sequencers:** 39 active, against a floor of 15.
- **Concentration:** the largest sequencer carries 6.9% of the supply, under the 1/8 line.
- **Critical bugs and throughput:** every bug so far was fixed by a release or a live library upgrade, never by a reset, and the network sustained about 70 TPS with ~180 sequencers, against the 30 TPS with 20 sequencers the rules asked for.
- **Bootstrap share:** the mined capital at work delegated to the bootstrap sequencers is 6.6M PROX, 16.5% of all mined capital at work, under the 1/3 line. The bootstrap sequencers carry mostly the founder's own capital, and about half of the founder's capital is delegated to 13 community sequencers.
- **Idle capital:** 9.15M PROX, about a fifth of the 43.39M mined, of which about 3.0M sits in the exchange's wallets; above the 10% line, so not met.
- **Own share of community sequencers:** 4.7%, under the 1/10 the rules asked for, not met either.

What the rules also asked for, people teaming up to carry on the research and development, is not there yet; Part II is about it. The one rule a reset could actually address, critical bugs, is met. The others are what the community and the market improve over time, and a reset would set them back to zero rather than fix them.

## 3. The community

The attention, involvement and network development from the community side are the most exciting part of these two months:

- **Sequencers and capital.** Up to ~180 sequencers took part, and today 39 community sequencers carry more of the coverage than the five bootstrap ones (57.7% against 32.6%).
- **Mining.** Many miners and several mining pools, none of them expected.
- **Building.** Explorers, wallets and pull requests to the repository, all on the community's own initiative.
- **Security.** The community made most of the bug and exploit reports. The absolute majority of the holes reported were never exploited, and the reports helped fix the protocol. One exploit was used for profit; thanks to the community's quick reaction, it was fixed and the damage was limited: the sequencers that ran the emergency release carried the majority of the capital within hours, and the remaining funds were frozen and later burned.

There are many contributors, and we are grateful to all of them. We will not list them all here: there are too many, and their messages are scattered. We try our best to credit the contributors on Discord. To name a few: HD, hoplie, Buddhini, Ernie, TheAllFather, ocminer, J11K, Caspar, VatanCarlos, flyingpig6926, CorwinvonAmber, poca0308.

**The SafeTrade exchange** emerged naturally as a very important player. It holds about 22M PROX, about 20% of the supply, almost all of it delegated, which makes it a significant token holder securing the ledger. That is because much of the mined capital is sent directly to the exchange and held there as deposits. **We have to get used to the fact that exchanges and other custodians are and will be influential players in the security of the Proxima ledger**. This is how Proxima is designed. But that is the token holders' decision: whoever keeps tokens on an exchange hands it their role as a consensus participant. It is up to each token holder to decide.

---

# Part II. Main statement

## 4. Take 1 is a sound ledger

- **Every defect was fixed in place.** Nine ledger library upgrades were activated live at announced slots; none needed a reset. The emission schedule, the amounts and the mining pool are as published at genesis. Upgrade 6 changed how mining works, not what it pays, which we say openly.
- **The ledger state was never edited by decision, except once, openly, and only on the exploit's tokens.** The exploit of 15-16 November minted 8.6M PROX out of nothing. The hole was closed, what the attacker still held was frozen by the majority of the capital, and a listed hardfork burned 5.01M PROX at slot 357000, among it the attacker's own delegation of 99,116 PROX, all of it the attacker's. The exchange's wallet was unfrozen so buyers there kept what they bought. No honest holder's balance was touched.
- **One spontaneous rollback, due to a bug in the consensus.** On 9 November a branch on an old baseline won after a branchless slot, and about an hour of history was discarded: that hour's transfers were reverted and its inflation and mining rewards never issued. Nothing was created from nothing and nothing held before was taken. It was fixed the same day ([branch comparison](https://github.com/lunfardo314/proxima/blob/master/kb/branch_comparison.md)).
- **The upgrade machinery works.** It was designed in from the beginning, and nine ledger upgrades are now proof that it works well. This is solid ground for maintaining the ledger in the future.
- **A reset would cost more than it fixes.** It would wipe what the community has built, start the centralized period over, and tell everyone their work can still be discarded. With the bootstrap capital about to become a minority, that option is ending anyway.

**Therefore: no take 2.** The current network continues as the **mainnet**. Its genesis still reads `Proxima take 1. Hinc itur ad astra` and always will, as a historical artifact: the ledger description is fixed at genesis and cannot be changed, so the name "take 1" stays in the ledger whatever the network is called. The founder does not intend to reset it. He can already no longer advance it alone, and by late January he will not be able to stall it either.

## 5. Still centralized

Calling it the mainnet does not make it decentralized. The majority of the capital is still in a few pairs of hands: the bootstrap capital and the SafeTrade exchange together hold about three quarters of the supply.

- The bootstrap capital is 55.7% of the supply: too little to advance the ledger alone, enough to stall it until about the end of January, and a majority until early January.
- The bootstrap sequencers carry 32.6% of the supply, on five boxes run by one person: a single point of failure for liveness, until community sequencers carry enough.
- Development, releases, the public nodes, the docs site are all run by one person.
- In time, the bootstrap capital becomes just one large holder among others.
- The second largest known holder is the SafeTrade exchange, with about 22M PROX, about 20% of the supply, held for its customers (chapter 3). Its share will likely grow, as the trend shows.

## 6. How Proxima is governed, by its design

### 6.1 Nobody in particular owns the protocol

The protocol is "owned" by the majority of the tokens, the token holders acting permissionlessly. **This is the Nakamoto setup**.

- **There are no upgrade keys.** No key, the genesis controller's included, can change the ledger rules, the library or anyone's outputs. The genesis controller key, the genesis time and the ledger description are fixed at genesis; the bootstrap capital is held in ordinary sequencer chains and delegations, like everyone else's.
- **The code is open under the MIT licence.** Anyone may copy it, change it, build it and run it.
- **The protocol is what the nodes run.** A library upgrade is a node release that lists the upgrade with an activation slot. It takes effect for whoever runs that release.
- **Most sequencers run the stock code, which is believed to be close to optimal.** But sequencer operators are free to modify their code and strategies, and they do so in practice.

### 6.2 Consensus among token holders

Proxima is, by its design, a consensus among token holders: participants follow the biggest ledger coverage, and coverage is tokens. **Each token can be seen as a fungible vote:** the identity of the voter has no place in the consensus. This is the opposite of committee voting in other proof-of-stake protocols, where the identity of the voter matters.

**Proxima is built on the assumption that the participants, the token holders, respond rationally to incentives**. The incentives are enforced on the ledger, and by design they reward **cooperative behaviour** when it comes to the security of the ledger. At the same time, a secure ledger gives everybody the same rules to **compete by in the economic sense**: for fees, inflation rewards and profit.

That fixes how the protocol can change. **A change is live only when the majority of the sequencing capital runs it.** A minority that does not upgrade is left on branches that never become reliable, and follows or drops out.

Three consequences, stated because they matter:

- **7/12 of the supply, not of the participants.** Idle capital, 8.4% today, counts in effect against every change. With 90.3% at work, 7/12 of the supply is about two thirds of the participating capital.
- **There is no way around it.** No key, entity or founder can make a change live without that majority. Nor can anyone block a change that the majority runs.
- **If neither side reaches 7/12, the ledger stalls** until enough capital settles on one side. An upgrade should therefore go live only when its support is clear well before its slot. That is what signalling is for (6.4).

### 6.3 The sequencing capital is mostly delegations

The majority of the sequencing capital does not mean the wealthy sequencers. On 18 December, **89.6% of the supply is in delegations** (1,636 of them) and only 4.4% is sequencers' own balance. Delegation is a form of **chained account**. In Proxima, **delegation is a natural form of holding tokens long term in self-custody**. A delegation moves to another sequencer at its holder's will. Sequencers act for the capital behind them, and a sequencer whose position its delegators do not share can lose them.

So "the majority of the sequencing capital decides" means, in practice: the token holders decide, through where they delegate.

### 6.4 Proxima Improvement Proposals and signalling

Anyone may propose a change: a person, a company, a foundation, several of them, or none in particular. The scheme assumes no particular entity.

1. **The proposal.** The proposer publishes a Proxima Improvement Proposal (PIP): the specification, the code, and the reasons.
2. **The call.** The proposer opens a request for opinions as a declaration in the oracle data, with a voting deadline: a key such as `pip7`, the hash of the specification and the deadline slot.
3. **Time for delegators.** The deadline is far enough ahead for delegators to move their delegations to the sequencers whose position they support. The deadline could be, for example, several freeze periods ahead, so that moved delegations are counted.
4. **The answers.** Sequencers declare support or rejection under the PIP's key (`vote1: y` with `until_slot`). Each branch commits to the table of declarations on its stem, so who said what, and with how much capital behind it, can be read objectively for every slot, by anyone, from the DAG.
5. **The result.** At the deadline the proposer knows the result and either releases the upgrade or does not.
6. **The final call stays with the sequencer operators.** Signalling binds nobody. The upgrade is live only if the majority of the sequencing capital actually runs it (6.2).

[Oracle data](https://github.com/lunfardo314/proxima/blob/master/kb/oracle_data.md) is built for this in v1.9.4, the commitment enforced from slot 542000 (21 December 2026).

## 7. Who does the work?

### 7.1 An entity, open to anyone

A protocol nobody in particular owns still needs somebody to research, develop, review, release and document it, among other things. That is the job of an entity, likely a non-profit foundation, with its mission in its charter:

- research and development of the protocol;
- planning, maintaining and executing the roadmap;
- dissemination of knowledge about the protocol;
- marketing and promotion;
- management of the treasury (see 7.2);
- maintaining a testnet, the website, public access nodes and other public infrastructure, if necessary;
- community development, support and coordination in all forms, including projects transparently funded from the treasury.

It will need skilled people, hired and paid.

In the protocol, **such an entity has no privileged position**: it proposes like anyone else, needs enough support in the community to get its PIPs adopted, and can be replaced by the same process if needed.

### 7.2 Funding: a treasury on the ledger

The work needs funding. The proposed source is a treasury on the Proxima ledger, controlled by the entity under its charter.

**The treasury is the one privileged position, and it holds only with the support of the majority of the capital** that secures the ledger. The entity has to convince everybody, through a PIP, to cut a part of the miner's reward or of the branch bonus and send it to the treasury accounts. That is a hardfork. What is still to be proposed and decided, the form, the amount and the schedule, how the treasury is held and spent, as well as other important parts of the charter, shall be part of the same PIP, decided by the majority of the capital like any other change.

## 8. The founder's position

- **The entity is expected to be created on the initiative of the biggest token holders**, as part of the community, together with the decision about the treasury, which needs a hardfork.
- **No initiative from the bootstrap capital for now,** not until the system is firmly controlled by the mined capital. The benchmark is the bootstrap capital down to about 15% of the supply, around July 2027, but it is not set in stone. This is in the spirit of the fair launch statements made when Proxima launched. **Decentralization is our goal and we take it seriously**.
- **Support for sound initiatives.** The founder will support any sound initiative from the community, or from any party that acquires significant skin-in-the-game in Proxima.
- **Meanwhile,** the founder will keep supporting and developing the protocol, helping the community and transferring knowledge to it, and maintaining part of the infrastructure, just like until now. His resources and skills are limited, will not grow, and are very likely to shrink.
- **The bootstrap tokens stay.** The founder does not plan to sell, burn or otherwise dispose of the bootstrap tokens at least until the end of the mining period. At the same time, **the founder keeps his right to donate freely**, and that includes a donation of up to 10M PROX to a treasury. The shape of donations, schedule and amount are to be decided. The founder is committed to the success of Proxima and will act accordingly. **This is an intention, not a promise or a guarantee**.
- **The repository.** The code is open source, and the MIT licence allows forking it. The original Proxima repository will likely remain the authoritative source for upcoming upgrades, but this is not guaranteed. The repository itself will gradually be taken over.
- **No change to the known position:** no responsibilities, no promises, no liabilities.

## 9. Disclaimers

All existing disclaimers stand (the [docs site](https://lunfardo314.github.io) and the [fair launch](overview/fair_launch.md) page, section 11). Only the words about resets and pre-launch go.

- Proxima is experimental software, published under the MIT licence and provided as is, without warranty of any kind. Running it is the choice and the responsibility of whoever runs it.
- Nothing here is an offer, a sale, or financial, legal or investment advice. Nothing is sold, at any price, to anybody. There is no presale, no allocation, no fundraising, and no way to pay the founder for a token.
- PROX has no counterparty, no redemption, no backing, no support obligation, and no promise of value, liquidity, listing or a market. Its value is subjective. Anyone who acquires, mines or holds it does so entirely at their own risk and on their own judgement.
- Tokens minted through the mine chain are created by whoever mints them, under the ledger's rules, out of nothing. They are not transferred, granted or distributed by the founder.
- Nothing in this document is an undertaking, guarantee or commitment to anyone. Statements about the future describe the founder's present view and intentions, not obligations. The founder undertakes nothing: no obligation to continue, maintain or support the network, the code or the infrastructure, and carries no liability towards anyone.
- The intended donation and any other intention stated here may change or never happen.
- Where any document and the code disagree, the code is authoritative.
