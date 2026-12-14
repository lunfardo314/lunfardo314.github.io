# Oracle data in Proxima

_Sequencers are the data feeds, consensus on the feeds is on L1, oracles are built on L2 rollups and vProgs_

<p style="text-align:center;"><img src="../static/img/oracle_flow.svg" alt="Sequencers declare values in one slot; the branch of the next slot fixes them in one table and commits to its hash"></p>

## The oracle problem, in one paragraph

A ledger knows only what happens on it. The price of bitcoin in dollars, voting results, the temperature in Lisbon: none of it is on any ledger, and none of it is deterministic. Two honest observers asking at different moments, or from different sources, get different answers. Yet every node of a ledger must reach exactly the same result from exactly the same data. Something has to turn an outside, subjective observation into data every node agrees on. That something is called an **oracle**, and it is the part of decentralized finance that is least decentralized: lending, stablecoins and derivatives all rest on a price that someone, somewhere, brings in.

Proxima's answer has two parts:

- **The sequencers are the data feeds, and consensus on the feeds is reached on L1.** The ledger itself fixes, for every slot, which claims about the outside world were made and by whom. The L1 UTXO ledger commits to this oracle data, so anyone can verify its integrity.
- **Aggregation and enforcement are left to L2.** How the claims are combined into a price, what that price triggers, and how the feeds are rewarded or penalised belong to specialized smart contracts on L2 rollups, dapps and vProgs.

## Sequencers are data feeds

In Proxima the ledger is a DAG of transactions, each of which represents a consistent ledger state. About every ten seconds, once per **slot**, a **branch** transaction fixes a new version of the ledger state and commits to it with a Merkle root. The participants who build branches and pull everyone's transactions into them are the **sequencers**. Each sequencer is a permanent chained account on the ledger, whose state moves forward with every transaction it issues, backed by its own tokens and the tokens delegated to it, and paid in inflation and fees for the work. (The [consensus overview](overview/consensus.md) explains the mechanics; this article needs only the words slot, branch and sequencer.)

That makes sequencers natural data feeds. They are L2 entities, run outside the ledger itself, online all the time and producing transactions every slot, and each has something to lose: its capital, its chained account and its income from sequencing. Each is a named, permanent identity whose whole history anyone can read.

So a sequencer simply **declares** what it observes, in the current state of its chained account: a small set of key/value pairs, written into the transactions it produces anyway. A key is a short name, such as `BTC/USD` or `vote1`; a value is a few bytes. There is no list of allowed keys: anyone running a sequencer can start a new feed under a new key, with no permission and no protocol change. A declaration costs no extra transaction.

## Consensus on the feeds, on L1

Declarations alone would be just data scattered over the DAG. What makes them oracle data is that the ledger reaches consensus on the whole set of them.

**Every branch fixes who claimed what.** For every branch, each node collects the declarations of the sequencers whose transactions the branch takes in, and arranges them into one table: key → (sequencer → value). Every node derives exactly the same table from the same branch. Nothing is averaged, voted on or weighted: the table records the claims as they were made, each signed by the chain that made it. It is kept bounded by giving room first to the keys the most capital stands behind, so a key invented by one small sequencer is the first to be left out.

**The ledger commits to it.** The branch carries the hash of its table, and every node checks that hash, refusing a branch whose hash is wrong just as it refuses a branch with any other wrong value. The hash is part of the ledger state. So once a branch is settled, the claims of its slot are settled with it, by the same consensus that settles the tokens.

The result is a new table every ten seconds: claims about the outside world, made by identifiable participants with capital on the ledger, agreed by every node, fixed forever.

**Committed, not stored.** The ledger state keeps only the hash; the table itself lives beside the ledger, with the nodes and in archives of the network's history. Its availability does not need to be the ledger's concern: a copy found anywhere can be checked against the hash.

That is the trick. A UTXO ledger cannot keep state of unbounded size, so keeping the tables is left to others, while the ledger keeps a commitment to them: a small hash of fixed size.

<p style="text-align:center;"><img src="../static/img/proof_path.svg" alt="A value is in the table; the table's hash equals the commitment on the branch; a Merkle proof places the commitment under the branch's state root"></p>

A single value can be proven to anyone who trusts a branch's state root: the value is in the table, the table hashes to the commitment, and a Merkle proof places the commitment under the state root. Nothing new has to be trusted, and in particular not whoever served the data.

**Consensus on the data, not by the data.** The ledger agrees on which claims were made in a branch, as one atomic set; it does not judge whether they are true, and the claims play no part in how consensus is reached. A sequencer declaring nonsense harms nobody's consensus, and a sequencer declaring nothing loses nothing in it. No rule of the ledger reads the values either: the ledger stays a ledger of tokens, and what is built on the data is built on top.

## Aggregation and enforcement, on L2

Consensus on the raw claims is where L1 stops, deliberately. Everything that gives a claim consequences belongs outside the L1 ledger: in rollups, vProgs and other L2 systems.

<p style="text-align:center;"><img src="../static/img/l2_oracle.svg" alt="On L1, sequencers declare and every slot's table is agreed and committed; on L2, smart contracts aggregate the claims, act on the result and reward or penalise the feeds"></p>

Picture a lending market running as smart contracts on an L2 rollup that settles on Proxima. It needs the price of PROX in dollars to know when a loan is under-collateralised. On another chain it would buy that price from an oracle network. On Proxima the raw material is already agreed on L1:

- **The claims are deterministic and provable.** The rollup follows a sequencer chain on L1 and reads the committed tables of the branches that chain builds on. Two rollup nodes reading the same branch read the same claims, and either can prove any of them to a third party against L1.
- **The feeds are on L1, so they need no trust.** What was claimed, by whom and when is fixed by the ledger's consensus, not by any party serving the data.
- **Aggregation is the contract's choice.** A capital-weighted median over the sequencers, an average over the last twenty slots, only the feeds the application has come to trust, or any other rule. L1 does not pick one, so it does not force one on every application.
- **Enforcement is the contract's too.** The aggregate drives liquidations, collateral checks, settlement of derivatives or the peg of a stablecoin, under the contract's own rules.
- **Trust in aggregation and enforcement lives on L2.** Users of the lending market trust its contracts and its rollup, as they would anyway; they do not have to trust the feeds' delivery.
- **So do rewards and penalties.** A contract on an L2 rollup can require collateral from the feeds, pay the sequencers whose claims stayed close to the aggregate, and stop counting, or penalise under its own rules, those that deviated. Every claim is attributed to a chain forever, so a feed's record is public and cannot be rewritten.
- **The weights are in the ledger state.** Each sequencer's capital, its own and delegated, is read off the same branch, so a contract can weigh claims by capital, if it wants to, without asking anyone.

The feeds come already incentivised from L1: a sequencer is paid for sequencing, holds capital on the ledger, and has a permanent chain whose history anyone can inspect. An application that adds a reward for accurate feeds adds it on top of a participant that is already there, already paid and already accountable, rather than recruiting and paying a whole oracle network of its own. And since every application may choose its own aggregation and enforcement, one feed can serve many oracles: a conservative lending market and a fast-moving derivatives exchange can read the same claims and draw different prices from them.

Prices are only the most familiar case. The same tables can carry any feed under any key: results of events for prediction markets, signals on proposed protocol upgrades (next section), or anything else an application needs to know about the world.

## Voting and signalling

The simplest oracle data is not about the outside world at all: it is the opinion of the sequencers themselves. Proxima is in effect owned by its token holders, and sequencers act for the capital behind them, their own and the tokens delegated to them. That makes oracle data a natural channel for signalling on proposed changes to the protocol.

- **A proposal gets a key.** Whoever proposes a change, a new library upgrade for example, announces a key such as `vote1` and the slot at which the vote closes. No permission and no protocol change are needed: any key can be declared.
- **Sequencers declare their position.** Each sequencer operator declares, for instance, `vote1 = y` or `vote1 = n`, and the sequencer repeats it in every slot until the vote closes. An operator can change its position at any time by declaring a new value, or withdraw by declaring nothing.
- **Every slot is a ballot count.** The table of each branch shows who declared what in that slot, fixed by consensus. Support is visible slot by slot, in the open, as it develops; a sequencer that is offline is simply not counted in that slot, so participation is visible too.
- **The weights are on the ledger.** The capital of each sequencer is read off the same branch, so support can be tallied by capital, by number of sequencers, or both. No one has to collect ballots or be trusted to count them: anyone can recompute the tally, and prove any vote against the ledger state.
- **Delegators see how their capital votes.** A token holder who delegates to a sequencer can see how that sequencer declares, and move the delegation elsewhere if they disagree. The vote is public and attributed to the chain forever.

Signalling binds no one. The ledger records the positions; it does not execute the outcome. What a proposer, the node operators or an L2 governance contract do with the result is up to them, just as what a lending market does with a price is up to it. What oracle data adds is a record that is open, continuous, weighted by real capital and provable, instead of polls on social media or votes counted by whoever runs them.

## Compared with Chainlink

Chainlink is the reference design for decentralized oracles, and the comparison shows what is different here.

| | Chainlink price feed | Proxima oracle data |
|---|---|---|
| Who supplies the data | A committee of node operators per feed, run as a separate network | The sequencers of the ledger itself, an open set |
| Who may become a feed | Operators selected for the feed | Any sequencer, under any key, without permission |
| What lands on chain | One aggregated value per update, written to a contract on the target chain | Every sequencer's own claim, in a table the ledger agrees on and commits to every slot |
| Aggregation | Fixed by the oracle network, before the value reaches the chain | Chosen by each application on L2, from the raw claims |
| How often | On a deviation threshold or a heartbeat, each update a transaction someone pays for | Every slot, about ten seconds, at no extra transaction; a sequencer missing a slot misses that update |
| Delivery and proof | Delivered synchronously, on call, by a contract the application trusts | A hash against the ledger state, provable from the state root |
| Accountability | Reputation, and for some feeds collateral locked in the network's own token | Capital on the ledger and a permanent chain, every claim attributed forever |

Chainlink is a mature product with years of hardened operation, many data sources and a long list of supported chains. The point is not that one replaces the other. It is a different division of labour: on Proxima the participants who already secure the ledger are also its feeds, the ledger reaches consensus on their raw claims, and the logic of the oracle, how claims are combined, what they trigger and who is paid for them, lives on L2, where it can differ from one application to the next.

Proxima's design follows from the basic properties of a UTXO L1. We also see it as more general than Chainlink's monolithic design.

## Compared with Kaspa's vision

Kaspa, a proof-of-work BlockDAG, has an oracle vision too, not yet implemented. It is the closest relative of Proxima's design, so the two are natural to compare.

**The idea.** In an essay of February 2026, [_In which it was never my choice to hold the fire we found_](https://hashdag.medium.com/in-which-it-was-never-my-choice-to-hold-the-fire-we-found-937314149402), Kaspa's founder Yonatan Sompolinsky proposes "delegating oracle-ness to miners, privileging them with attesting to external events", with "event-resolution authority … delegated to miners through majority vote". The argument for its security is Kaspa's high block rate: with many blocks a second, an attacker without a majority of the hashrate is unlikely to hold a majority of the blocks in any short window, so honest votes win. There is no slashing; a failed fraud costs the attacker its block rewards. The ordering protocol "remains 100% agnostic to the scheme", and the oracle is meant to be consumed by applications (vProgs and a VM called TangVM). The essay calls itself "a teaser"; it fixes no vote format and no fee mechanism.

**A first concrete design.** The [KSD whitepaper](https://kaspadollar.com/whitepaper) (November 2026, an independent project by a Kaspa contributor) builds a dollar token on that idea using the covenants and zero-knowledge verification Kaspa activated in June 2026: miners write a price vote into the coinbase of their blocks, the price is the median over about ten minutes of blocks, and anyone can post it to L1 with a zero-knowledge proof that the median was computed correctly. Its mainnet is planned for 2027.

The two designs agree on more than they differ, since both rest on essentially the same UTXO L1 / L2 architecture. Both bring the oracle to the participants who already secure the ledger, instead of to a separate network. Both keep it out of the ordering of transactions. Both leave its use to applications. The differences:

| | Kaspa (vision, and the KSD design) | Proxima oracle data |
|---|---|---|
| Who attests | Miners, anonymous hashpower, one vote per block | Sequencers: identified, yet permissionless, chained accounts with capital on the ledger |
| What makes a claim count | A majority of blocks in a short window | Declaring on L1 is open to sequencers, backed by the capital they sequence with; each application weighs claims as it chooses, for example by capital |
| Who is accountable | Nobody in particular; a miner is not identified beyond its blocks | The chain that signed the claim, forever |
| What L1 does with the votes | Nothing; an application extracts them and proves its aggregate (in KSD, by a ZK proof of the median) | Reaches consensus on them: one table per branch, checked by every node, committed in the ledger state |
| Aggregation and enforcement | A majority vote, or the median in KSD, consumed by vProgs applications (L2: outside the UTXO ledger, only committed to it) | Left to smart contracts and dapps on L2, by design. A value carried in a transaction with its proof could also be checked by L1 covenants, but we see that as a secondary use: the tables are too large for the ledger to handle routinely |

The main difference comes from the basic difference between PoW and PoS: **identity**. In Kaspa a vote comes from a block, and blocks come from mining pools, a critique already raised about KSD, where a few pools may cast most of the votes. A Proxima claim comes from a named chain with capital and a history, which is what lets an application reward and penalise feeds one by one.

## Open questions

Consensus on the feeds is the foundation; it leaves real design questions to those who build on it. Three are worth naming.

- **Copying.** A sequencer can see the previous slot's claims and repeat the median instead of observing the world. An application that rewards accuracy has to reward independent observation, not agreement, for instance by scoring claims against a later reference or against the spread of honest sources. This applies to every oracle design.
- **Sources.** Where a sequencer gets its values is its own business: its own observation, a public price source, a paid data service. Good feeds will come from sequencers that choose their sources well, and applications are free to prefer them.
- **Availability.** The ledger guarantees that a table can be checked, not that one is kept. Archives of the network's history keep the tables; an application that relies on a feed will want copies of its own.

## In short

- Sequencers are permissionless data feeds on L1 with skin in the game: they declare their observations in the transactions they produce anyway, under any key.
- Consensus on the feeds is on L1, and needs no trust: every branch fixes who claimed what, every node agrees, and the ledger state commits to it.
- Any claim can be proven against the ledger state, from a copy found anywhere.
- Aggregation and enforcement are on L2 rollups and vProgs: specialized smart contracts and dapps combine the claims, act on them, and reward or penalise the feeds.
