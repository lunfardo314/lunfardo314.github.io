# The dagstore: long-term history of the tangle

The **dagstore** keeps the transaction history of the Proxima ledger, from the first transaction on, in a database built for it. It answers questions about that history through an API and a dashboard. Once it holds a part of the history, ordinary nodes may delete that part from their own storage.

This page is for two kinds of operators:

* the **dagstore operator**, who runs a dagstore ([Running a dagstore](participate/dagstore.md?id=running-a-dagstore));
* the **node operator**, whose node feeds a dagstore and may then delete its old history ([Feeding a dagstore from your node](participate/dagstore.md?id=feeding-a-dagstore-from-your-node)).

The dagstore is a separate program in its own repository, [`lunfardo314/dagstore`](https://github.com/lunfardo314/dagstore). Its full design is in [SPEC.md](https://github.com/lunfardo314/dagstore/blob/main/SPEC.md), the build and run commands in its [README](https://github.com/lunfardo314/dagstore/blob/main/README.md), and what is not done yet in [TODO.md](https://github.com/lunfardo314/dagstore/blob/main/TODO.md).

> **Early development.** The current release is [v0.1.7](https://github.com/lunfardo314/dagstore/releases/tag/v0.1.7), of December 2026. Two dagstores run against the live network, one of them outside the project, holding the history from genesis. The database format may still change; a new format comes either with a migration command or with a sync from an empty database.

## Why a dagstore

Proxima has no blocks. Its transactions form a graph, the *tangle*: each transaction points to the earlier transactions whose outputs it spends and to the ones it endorses. Every 10 seconds or so (a *slot*), sequencers produce *branches*: transactions that commit a ledger state. Each branch continues an earlier one, and the chain of branches the network agrees on is its history.

Every Proxima node keeps every transaction it has ever received, in its **transaction store** (the `proximadb.txstore` database). Nothing ever deletes from it. That has three consequences:

* the store of a node that has run from the start only grows, by gigabytes a day;
* it holds much that never became part of the history: transactions never included, branches that lost their slot, and everything only they referred to;
* it can be searched only by transaction ID or slot, so questions such as "what did this account do last month" have no answer.

The dagstore solves all three. It keeps the history once, checked, in a database that can answer such questions, and it tells the nodes which part of the history it holds safely, so they can delete it.

## How it works

### What it keeps

The dagstore keeps the **canonical history**: every transaction that is in the past of a branch on the chain of branches the network agreed on. Everything else that reaches it, transactions never included and branches that lost their slot with what only they referred to, is deleted about an hour after its slot. For each slot, the dagstore remembers how many branches lost it.

It records explicitly anything it could not find. Every link in the stored history (an input to the transaction that produced it, an endorsement to the endorsed transaction) points to a stored transaction or to a record saying the transaction is missing or lost. Nothing is silently left out.

### What it is not

The dagstore does not take part in consensus. It has no ledger state, no sequencer, and does not relay transactions between nodes. It does not validate transactions against the ledger rules: a transaction in the agreed history was already validated by the nodes that built it, and the dagstore relies on that. It checks only what it can check alone: that a transaction parses, that its bytes match its ID, and that its signature is valid.

### Feeders

A dagstore learns the history from **feeders**: nodes that the dagstore and the node have both declared to each other in their config. The relation is mutual and deliberate on both sides:

* a feeder sends the dagstore every transaction it takes in, right after its own first checks;
* the dagstore asks its feeders which branch is their *latest reliable branch* (the newest branch the node is confident is final), every 10 seconds;
* the dagstore asks its feeders for the list of branches they hold, and pulls from them any transaction it is missing.

All of this travels over the nodes' ordinary peer-to-peer connections. A node opens no API to the dagstore, so sequencer nodes, whose API is closed, can be feeders too.

The dagstore listens only to its feeders. Other nodes may connect to it and fetch old transactions from it, but what they send it unasked is ignored.

### Following the chain of branches

1. **The tip.** The dagstore takes the latest reliable branch most of its feeders agree on. It counts a branch as final once it is at least 120 slots (about 20 minutes) behind that branch. These final branches are the *canonical* ones.
2. **The branch table.** On first start, the dagstore asks its feeders for every branch in their transaction stores, from the oldest slot they hold, and links each branch to the one it continues. That gives the whole chain of branches back to the start. After that, new branches arrive with the feeders' pushes.
3. **The walk.** The dagstore walks the canonical chain slot by slot, from the oldest branch forward. For each branch it follows the links to every transaction in its past that no earlier branch has already included, and pulls the ones it does not have.
4. **Sealing.** A branch is *sealed* once everything in its past is stored, linked and its signatures checked, and the branch before it is sealed. A sealed branch never changes.

If the network ever moved to another chain of branches below the canonical tip (a real fork), the dagstore keeps the abandoned stretch as a record and carries on along the new chain.

### Pulling what is missing

When a transaction is missing, the dagstore asks for it in this order:

1. one feeder, chosen by the transaction's slot, so the load is spread over the feeders;
2. the next feeder, after 5 seconds without an answer, and so on through all of them;
3. any other dagstore it is connected to;
4. as a last resort, every connected node, at most once a second.

A transaction that no one has after three such rounds, 10 minutes apart, is recorded as **lost**. A lost record is kept for good and shown wherever a query crosses it. As long as a transaction is still being looked for, the branch that needs it waits.

Pulls are paced so that the feeders are not loaded: by default 5 per second per feeder and 20 per second in all. The first sync from genesis therefore takes days or weeks unless the pace is raised (see [The first sync](participate/dagstore.md?id=the-first-sync)).

### Telling the nodes what is safe to delete

Every 30 seconds the dagstore sends every connected node a short **heartbeat**: its newest sealed branch, its oldest branch, its canonical tip and its count of lost transactions. A node learns from it that this peer is a dagstore and stops sending it ordinary gossip.

A node that has declared the dagstore, *and* turned on purging, deletes from its transaction store everything older than the dagstore's newest sealed branch minus a margin of about two days (see [Deleting old history](participate/dagstore.md?id=deleting-old-history-optional)). A node deletes only behind a branch it has committed itself, never ahead of what the dagstore holds. If the dagstore stops, its sealed branch stops moving and the nodes stop deleting.

### Ledger rules and upgrades

To read a transaction, the dagstore needs the ledger's *library*: the definitions of the scripts that lock and unlock outputs, which change with each ledger upgrade. It stores every library in its own database, each fetched from a node's API together with a proof that it is the library the ledger commits to, so the database can be read years later without the program of that time.

When the network activates a new library, the dagstore fetches and proves it, and carries on. If a transaction arrives that its build cannot read, it keeps it unread, raises an alarm, and waits: sealing stops at that point until the dagstore is upgraded and restarted. Nothing is lost meanwhile, since the nodes stop deleting at the same point.

### Replicas and archives

* **A dagstore can feed another dagstore.** Declared the same way as a node feeder, it sends the other everything it receives and answers its pulls from its own database, at any age. Two dagstores can feed each other, each keeping its own copy. The receiving dagstore checks and seals everything itself: only transactions are copied, never conclusions. This is also the way to start a new dagstore without loading the nodes, or to put a read-only copy behind a public explorer.
* **Old history can be moved out of the database** into compressed archive files, *segments*, with the `dagstore-archive` program. A segment can be imported into any dagstore, which builds and checks the history from it again.

### Storage

The database is a single SQLite file. Each transaction's bytes are compressed. On the live network it takes about 1 KB per stored transaction, everything included: in December 2026 the history from genesis was about 134 million transactions in 137 GB, growing by about 1 GB a day at the network's load then.

## Running a dagstore

### What you need

* **A machine** that is always on, with a public IP address and one open UDP port for peer-to-peer connections. No sequencer, no tokens and no keys other than a peer-to-peer identity are needed.
* **Fast disks.** Use SSD or NVMe. On spinning disks the database works, but restarts after a long stop and some maintenance steps take hours instead of minutes.
* **Disk space** for the whole history (see [Storage](participate/dagstore.md?id=storage)), with room to grow, plus as much again if you plan to move old history into archive segments.
* **The programs**: a [release](https://github.com/lunfardo314/dagstore/releases) for Linux, Windows or macOS, or Go 1.26 to build them from source.
* **Feeders**: one or more node operators willing to declare your dagstore (see [Choosing feeders](participate/dagstore.md?id=choosing-feeders)). Without a feeder, a dagstore can only serve a database it already has.
* **A node API** to fetch the ledger libraries from, once, when the database is created. Any public access node will do, for example `http://79.137.70.25:8001`; the proof that comes with the libraries makes the choice of node a matter of convenience, not of trust.

### Getting the programs

Each [release](https://github.com/lunfardo314/dagstore/releases) has a zip for Linux, Windows and macOS with the four programs: `dagstore`, `dagstore-archive`, `dagstore-import` and `dagstore-migrate`. Unpack it and check:

```
./dagstore -version
```

To build from source instead:

```
git clone https://github.com/lunfardo314/dagstore
cd dagstore
git checkout v0.1.7          # the release tag, or main for the newest code
go build -o bin/ ./cmd/...
./bin/dagstore -version
```

The dagstore is built against an exact version of the Proxima code, named in its `go.mod`; you do not need a Proxima checkout.

### Peer-to-peer identity

The dagstore connects to its feeders like a node, so it needs a peer-to-peer identity: a private key and the peer ID derived from it. This is not a wallet key and holds no tokens. The simplest way to get one is to let `proxi` generate a node config in an empty directory and copy its `peering.host` section:

```
mkdir /tmp/dagstore-id && cd /tmp/dagstore-id
proxi config node
grep -A4 '^  host:' proxima.yaml
```

Give the feeders' operators the dagstore's address in multiaddress form, with the peer ID:

```
/ip4/<your public IP>/udp/<port>/quic-v1/p2p/<peer ID>
```

### Config file

The dagstore reads a YAML file with a `dagstore` section and a `peering` section; the latter has the same layout as a node's (see [Node configuration reference](participate/node_config.md)):

```yaml
dagstore:
  db: /var/lib/dagstore/dagstore.db       # the database file; created if missing
  listen: 127.0.0.1:8090                  # the API, the dashboard and /metrics
  library_api: http://79.137.70.25:8001   # a node API, to fetch the libraries of a new database
  pulls_per_second_per_feeder: 5          # default 5
  history_pulls_per_second: 20            # default 20, the total over all feeders

peering:
  host:
    id_private_key: <hex private key>
    id: <peer ID>
    port: 4004                            # UDP, open it in the firewall
  peers:                                  # every feeder, as a static peer
    nodeA: /ip4/<IP of node A>/udp/4000/quic-v1/p2p/<peer ID of node A>
    nodeB: /ip4/<IP of node B>/udp/4001/quic-v1/p2p/<peer ID of node B>
  feeders: [nodeA, nodeB]                 # names from peers
  # dagstores: [otherDagstore]            # dagstores this one feeds (replicas), names from peers
  max_dynamic_peers: 0
```

| Key | Meaning |
|-----|---------|
| `dagstore.db` | Path of the database file. The flag `-db` takes precedence. |
| `dagstore.listen` | Address of the query API, the dashboard and the Prometheus metrics. Default `127.0.0.1:8090`. |
| `dagstore.library_api` | A node API from which the libraries of a **new** database are fetched, with their proofs. Required for a new database. While running, the dagstore also checks it every 10 minutes for libraries of new upgrades. |
| `dagstore.pulls_per_second_per_feeder` | How many transactions a second the dagstore may pull from one node feeder. Default 5. |
| `dagstore.history_pulls_per_second` | How many a second in all, over all node feeders. Default 20. |
| `peering.peers` | Every feeder and every other dagstore this one exchanges with, as static peers. |
| `peering.feeders` | Names from `peering.peers` this dagstore takes transactions from. |
| `peering.dagstores` | Names from `peering.peers` of other dagstores this one feeds. Leave out unless you run replicas. |
| `peering.max_dynamic_peers` | Other nodes that may connect to the dagstore to fetch old transactions from it. 0 accepts none. |

The other limits (the 120-slot canonical depth, the one-hour deletion of what is not kept, the 5-second pull timeout, the retry rounds) are fixed in the program. The dashboard shows the values in force.

### Choosing feeders

* **How far back their transaction store reaches.** The dagstore can only get history some feeder still has. For a full history from genesis, at least one feeder must have run from the start and never deleted its transaction store. The dashboard shows, per feeder, the oldest slot it holds.
* **Holes.** A node restored from a snapshot has no transactions for the time before the restore, while still reporting an older slot as its oldest. The dagstore detects such holes and asks another feeder, but only if there is one. Two or more feeders are the safe choice.
* **Close ones.** Pulls go one at a time to each feeder, so a feeder far away on the network gives fewer per second.
* **Access nodes first** for the first sync, if you can choose: the pulls of the first sync cost a node little, but an access node has nothing more urgent to do.

Each feeder's operator follows [Feeding a dagstore from your node](participate/dagstore.md?id=feeding-a-dagstore-from-your-node). Without their side, the node neither sends to the dagstore nor answers its questions about branches.

### Starting it

```
./dagstore -config dagstore.yaml
```

Useful flags:

| Flag | Effect |
|------|--------|
| `-config <file>` | Live mode: follow the network through the feeders. Without it the dagstore only serves the database read-only. |
| `-db <file>` | The database file, overriding `dagstore.db`. |
| `-listen <address>` | Address of the API, overriding `dagstore.listen`. |
| `-log_level debug\|info\|warn\|error` | `debug` also logs every API request. |
| `-retry_lost` | At start, put every lost transaction back on the list to look for. Use after a feeder that was missing comes back. |
| `-version` | Print the version and exit. |

To keep it running, use a service manager. A minimal systemd unit:

```ini
[Unit]
Description=Proxima dagstore
After=network-online.target

[Service]
User=dagstore
WorkingDirectory=/var/lib/dagstore
ExecStart=/usr/local/bin/dagstore -config /var/lib/dagstore/dagstore.yaml
Restart=on-failure
TimeoutStopSec=60
LimitNOFILE=1048576

[Install]
WantedBy=multi-user.target
```

The config file holds the peer-to-peer private key: make it readable only by the service user.

### The first sync

On first start with an empty database, the dagstore:

1. fetches and proves the ledger libraries from `library_api`;
2. waits for its feeders to answer, up to 15 seconds;
3. fetches the list of branches from the oldest slot the feeders hold up to the present. This takes a while (a few hours for the first two months of the network) and the dashboard shows its progress;
4. walks the history from the oldest branch forward, pulling what it does not have, and seals branch after branch.

**The fastest way is from another dagstore.** If the operator of a running dagstore agrees to feed yours (see [Running a replica](participate/dagstore.md?id=running-a-replica)), yours receives the history as a stream, at several hundred to a few thousand transactions a second: the full history takes about two days, and the nodes are not loaded at all. Nodes as feeders are still needed for the present.

**From nodes only**, at the default pace of 5 pulls a second per feeder, a sync from genesis takes weeks. With the feeders' operators' agreement, raise the pace for the first sync, for example to 100 per feeder and 300 in all, and lower it again once the dagstore has reached the present. While raising it, ask the feeders' operators to watch their nodes' CPU and the `proxima_peering_outMsgDropped` metric: a node that starts dropping outgoing messages is being asked for more than its link can carry. More feeders speed the sync up more safely than a higher pace per feeder.

Once the walk reaches the present, the feeders' pushes deliver nearly everything before it is needed, and pulls become rare.

### Watching it

* **The dashboard** at the `listen` address (`http://127.0.0.1:8090/` by default): sync progress, where the store stands (oldest branch, newest sealed branch, canonical tip, the feeders' latest reliable branch), each feeder with its state, transactions received and pulled, missing and lost transactions, the database size, the libraries and any alarm.
* **`/status`** (JSON): the same in one cheap call, for scripts.
* **`/metrics`**: Prometheus metrics, every name starting with `dagstore_`. The ones to watch: `dagstore_lag_slots{point="sealed_canonical"}` (how far the newest sealed branch is behind the current slot), `dagstore_alarms`, `dagstore_feeders_alive`, `dagstore_lost_total` and `dagstore_db_bytes`. The full list is in [SPEC.md](https://github.com/lunfardo314/dagstore/blob/main/SPEC.md), under *Rollout*.
* **The log**, on standard error: start-up, a stats line every 10 seconds in live mode (sync phase, progress, rates, pending pulls, feeders alive), feeders and replicas connecting and disconnecting, warnings and errors.

In normal operation the newest sealed branch stays about 120 to 130 slots behind the present, the canonical depth. If it stops moving, look at the dashboard's gaps panel (a transaction no one has sent yet), the alarms (an unknown library), and whether any feeder is alive.

### The query API and the explorer

The API is read-only JSON, on the `listen` address. The main endpoints:

| Endpoint | Returns |
|----------|---------|
| `/tx/{txid}` | A transaction: raw, parsed and decompiled, its state, the branch that confirmed it, and who spent each of its outputs |
| `/output/{output ID}` | Who produced and who spent an output |
| `/slot/{n}`, `/range?from_slot&to_slot&kind&status` | The transactions of a slot or a range |
| `/branches?from_slot&to_slot&canonical` | Branches with coverage, supply and position on the chain |
| `/account/{holder}` | Outputs an account received and spent over time |
| `/chain/{chain ID}`, `/chains`, `/chain_outputs` | The outputs of a chain (a sequencer, a delegation, the mine chain) along the history, with the values each carries |
| `/past_cone/{txid}`, `/future_cone/{txid}` | What a transaction depends on, and what depends on it |
| `/confirmed_in/{branch}` | The transactions a branch confirmed |
| `/missing?state` | Missing and lost transactions |
| `/export?from_slot&to_slot` | Raw transactions in slot order, for bulk transfer |

Lists are paged and slot ranges limited to 1,000 slots; every endpoint and its limits are described in [SPEC.md](https://github.com/lunfardo314/dagstore/blob/main/SPEC.md), under *Query API*. The DAG explorer known from the node is served at `/dag_explorer`.

**The API has no access control.** Leave `listen` on `127.0.0.1` unless you want it public. To make the dashboard and the API public, put a reverse proxy (nginx, Caddy) in front of it with a rate limit per client, and refuse `/metrics` publicly. Consider refusing `/export` as well: it streams without limit.

### Maintenance

* **Stopping.** Stop the dagstore with SIGTERM (what `systemctl stop` sends) and let it finish. While it is stopped, the nodes that purge behind it stop deleting; nothing else is affected.
* **Upgrading.** Download the new release, or pull the repository and build, and restart. When the network announces a ledger upgrade that changes the transaction format, upgrade the dagstore before the upgrade's slot, or it stops sealing there until you do. Feeders on node release v1.9.4 or later need a dagstore of v0.1.6 or later: an older one keeps running, but its connections to them are interrupted again and again.
* **A new database format.** A new version may change the database format. It then either brings a migration command (`dagstore-migrate -db <file>`, run with the dagstore stopped; it can be run again if interrupted) or refuses the old database, in which case the history is synced again from an empty database. The repository's README says which.
* **After a long stop**, on a large database, the first queries are slow until the operating system has read the database into memory again. Reading the file once speeds that up: `cat dagstore.db > /dev/null`.
* **A long-held read.** SQLite keeps new writes in a separate log file (`dagstore.db-wal`) while any reader is still looking at an older version of the data. The dagstore keeps its own reads short and folds the log back every minute. The warning "WAL not truncated: a reader holds an old snapshot" repeated for a long time means something else holds a read open, such as an `sqlite3` shell left open on the database: close it.
* **Lost transactions.** Some are normal around the start of history and around a feeder's holes. If a feeder that was down comes back, restart once with `-retry_lost` to look for them again.

### Archiving old history

```
./dagstore-archive export -db dagstore.db -to <last slot> -out archive/
./dagstore-archive verify -db dagstore.db -segment archive/segment-<from>-<to>.json
./dagstore-archive prune  -db dagstore.db -segment archive/segment-<from>-<to>.json
```

`export` reads beside a running dagstore and refuses a range that is not sealed. `prune` deletes the range from the database, after checking the segment against it once more; it needs the dagstore stopped. A pruned transaction still shows in `/tx`, with the segment that holds it. Keep the segment files: they are now the only copy of that history in this dagstore.

`dagstore-archive import -db <new file> -segment <manifest> -library_api <node API>` builds a database from segments, in order.

### Running a replica

To keep a second copy, or to serve the public without loading the dagstore the nodes rely on, run a second dagstore fed by the first:

* on the replica: the first dagstore in `peering.peers` and in `peering.feeders`;
* on the first dagstore: the replica in `peering.peers` and in `peering.dagstores`.

Two dagstores may also feed each other. A replica far behind its source gets the history as a **stream**: the source sends it range by range, 500 slots at a time, everything it has sealed, and the replica's walk follows the stream. That is far faster than pulling, several hundred to a few thousand transactions a second, depending mostly on the replica's machine. What the stream does not carry is pulled from the source, at up to 200 a second. Nodes act only on dagstores they declared, so a replica nobody declared never causes a node to delete anything.

## Feeding a dagstore from your node

Any node, access or sequencer, can feed a dagstore. It costs little: the node sends each transaction it takes in once more, to each dagstore it feeds, and answers the dagstore's pulls and its requests for the list of branches, at a pace the dagstore operator sets. Feeding needs node release v1.7.6 or later.

Feed only a dagstore whose operator you know: you tell your node to send it everything and, if you also turn on purging, to trust its word about what is safe to delete.

### Declaring the dagstore

Add the dagstore as a static peer, under any name, and name it in `peering.dagstores`:

```yaml
peering:
  peers:
    # ... your other peers
    mydagstore: /ip4/<dagstore IP>/udp/<port>/quic-v1/p2p/<dagstore peer ID>
  dagstores: [mydagstore]
```

Restart the node. Give the dagstore operator your node's multiaddress (its public IP, peering port and peer ID from `peering.host.id`) for their `peering.feeders`.

From then on your node:

* sends the dagstore every transaction it takes in, and leaves it out of its ordinary gossip;
* answers its questions about the latest reliable branch and the branches in the transaction store;
* answers its pulls, as it would any peer's.

Nothing is deleted: your node behaves as before in every other respect. To stop feeding, remove the name from `peering.dagstores` and restart.

To check that it works, look for your node in the feeder list of the dagstore's dashboard: alive, with its latest reliable branch and the oldest slot of its transaction store.

### Deleting old history (optional)

Once a dagstore you trust holds the history, your node can delete the old part of its own transaction store and keep only the recent past. This is a separate setting: declaring a dagstore alone never deletes anything.

```yaml
txstore:
  purge: true
  keep_slots: 17480
```

| Key | Meaning |
|-----|---------|
| `txstore.purge` | Delete the transaction store behind the declared dagstores. Default `false`. Without at least one declared dagstore it does nothing. |
| `txstore.keep_slots` | How much history to keep behind the dagstore's newest sealed branch, in slots. Default 17480 (about two days); never less than 8740 (about one day), the reach of nodes catching up from yours. |

How it works:

* Every minute the node deletes everything older than the **floor**: the slot of the newest sealed branch announced by a declared dagstore, minus `keep_slots`. A sealed branch counts only if your node has committed that branch itself, so a node on a different chain of branches deletes nothing. The floor only rises. Without a heartbeat from a declared dagstore, nothing is deleted.
* With purging on, the transaction store is kept as **one database per day** of slots (8740 slots), in the directory `proximadb.txstores/`. Deleting is removing whole days, which is quick and does not slow the node. An existing `proximadb.txstore` is kept beside them, read but no longer written, and deleted whole once the floor passes its last slot: expect the first disk space back about `keep_slots` after turning purging on. Once `proximadb.txstores/` exists, the node keeps this layout even if purging is turned off again.
* A transaction older than `keep_slots` that your node needs is asked of the declared dagstores first, since they are now the only ones that hold it.

Turn purging on only with node release v1.9.2 or later, which keeps the store in day databases. Earlier releases delete inside a single database, which gives the disk back slowly and can slow the node.

**Before turning it on,** check that the dagstore's newest sealed branch is near the present (its dashboard, or its `/status`) and that it is healthy. When two dagstores are declared, one announcement is enough to delete; compare the two dashboards from time to time.

**What to watch:** the node's log lines starting with `[txstore purger]`, which report each deleted day, and the metrics `proxima_txstore_purge_floor` (the current floor) and `proxima_txstore_slots_purged` (slots deleted since start).

A purging node can no longer serve history older than `keep_slots` to anyone: not to peers, not to its own API (an old transaction answers *not found*), not to `proxi db txstore` tools. Ask the dagstore for that history instead.

## Further reading

* [README](https://github.com/lunfardo314/dagstore/blob/main/README.md) of the dagstore repository: build, import from a stopped node's transaction store, run.
* [SPEC.md](https://github.com/lunfardo314/dagstore/blob/main/SPEC.md): the full design, the database schema, the protocol messages, the measurements, every API endpoint and metric.
* [TODO.md](https://github.com/lunfardo314/dagstore/blob/main/TODO.md): what is not done yet.
* [Node configuration reference](participate/node_config.md): the rest of `proxima.yaml`, including the `peering` section.
* [Running an access node](participate/run_access.md): the transaction store of a node, and what deleting it means.
