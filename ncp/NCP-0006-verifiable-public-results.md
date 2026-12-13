# NCP-0006: Verifiable Public Results Without Per-Reader Consensus

| Field | Value |
| :--- | :--- |
| **Status** | Draft for discussion; not adopted |
| **Created** | 2026-12-13 |
| **Kind** | Protocol proposal (GOVERNANCE.md §5.2) |
| **License** | CC BY-SA 4.0 |

## 1. Motivation

A public dashboard should serve the same verified result to many readers without assigning a new task to workers for every view. Readers need to see what was checked, what remains uncertain, and when an old result has been withdrawn. A pilot with public observations (such as Mission 01) can test these properties without exposing private records. Concurrent readership is not the same as verification throughput.

## 2. Proposal

### 2.1 Separate verification and publication

1. Verification operators schedule work from new observations or an explicit, recorded recheck. A public read MUST NOT enqueue work, change a score, trigger a canary, or write a checkpoint. For the same mission and revision of an observation, repeated submissions MUST resolve to the same recorded decision or in-flight work, rather than creating duplicate decisions. A correction or authorized recheck gets its own revision with a reason and a link to the prior decision; it is not a replay of the old packet.
2. Existing packet validation, worker selection, zone caps, quorum and checkpoint rules remain authoritative (see [Protocol and Consensus](../spec/PROTOCOL_AND_CONSENSUS.md)). Checkpoint status and head membership MUST be assessed against the current audit state. An accepted vote is not proof that the source observation is true.
3. Any independent publisher MAY mirror public results. Mirrors MUST NOT receive authority to sign for a mission, vote, or expose the node console. A frontend or read-only API can serve prebuilt, cacheable artifacts; no single mirror is required for the protocol to operate.

### 2.2 Evidence and public status

Each public artifact MUST identify its network and mission, observation window with timezone, units, observation and publication timestamps, revision, decision and policy version, checkpoint hash when present, and public references for evidence, worker count and aggregate quorum result. Report evidence-source independence separately from the number of workers. Two fetchers of the same upstream record corroborate retrieval, not the independence or accuracy of the measurement. Public artifacts MUST NOT contain raw private records, private keys, bearer tokens, private worker identifiers, or non-public source locators.

A mission's published policy MUST define freshness, the required class and diversity of source evidence, and the unit of observation before results are produced. Missing or incompatible evidence MUST be disclosed rather than guessed or averaged. Distinguish:

- **Verified result:** current checkpoint, eligible under the existing audit rules, and mission evidence requirements met. Show the scope of verification and any disagreement; do not label it absolute truth.
- **Pending / insufficient evidence:** no eligible checkpoint, no quorum, a hold, or insufficient source evidence. Show a reason and optionally the last verified result with its original timestamp and a clear historical label.
- **Stale / withdrawn:** past the freshness limit, tainted, or removed by rollback. Never display as a current verified result. A reviewer override, where the existing protocol permits one, is disclosed rather than equated with independent source corroboration.

### 2.3 Integrity, corrections and mirrors

Use immutable, content-addressed snapshots plus a small, short-lived signed index of current publication state for each mission. Before launch, define a versioned canonical encoding, signature domain, public-key distribution and rotation, expiration, and shared valid/invalid vectors. Clients pin a trusted mission publisher configuration through an independent channel; they MUST NOT trust keys supplied only by the mirror being checked. Publication signatures attest to the publisher and bytes, not to physical truth or to a quorum certificate unless independent evidence for the quorum is actually present and validated.

The signed index binds the mission/network, a monotonic index sequence, snapshot digest, expiry, and withdrawals or replacements. Withdrawals MUST be published before replacement results are presented as current. Never promote an older index over a newer authenticated index already observed. If the index is expired, invalid, or unreachable, the client MAY show a historical result with its timestamp but MUST show current validity as unconfirmed. A fresh signed index limits, but cannot eliminate, withdrawal propagation delay. Set expiry and cache policy per mission and measure that delay. Independent mirrors must serve identical signed bytes without obtaining signing credentials.

## 3. Security and collusion impact

No public write/worker routes on the read host. Give publishers only allowlisted, public result fields. Sign indexes with mission-scoped publication keys separate from mission execution keys. Separate source provenance from worker independence; document operator independence in the pilot rather than treating distinct keys as proof of distinct operators. If adequate independence or provenance cannot be established, publish the limitation, not a stronger assurance label. During a mirror outage, protect verification progress even at the cost of showing an older result as historical. This proposal does not fix collusion or source fraud by itself.

## 4. Compatibility and rollout

The proposal is an optional, versioned publication layer. No change to existing wire packets, consensus thresholds, node roles, governance, or rollback semantics. Previous nodes can continue to verify as before; clients must not confer current status on an unsupported publication schema. Pilot one public mission first, using separate mirror operators and a publication fixture. There is no runtime change in this draft. Acceptance and implementation remain separate decisions under [Governance](../GOVERNANCE.md).

## 5. Reproducible acceptance criteria

- Given the same observation revision submitted twice, observe only one recorded decision; a correction creates a linked revision. Confirm repeated public reads cause zero worker jobs and zero checkpoint writes.
- Exercise missing quorum, held result, insufficient independent evidence, stale observation, taint and rollback. Confirm the visible status and explanation change; an expired or older signed index cannot make a withdrawn result appear current.
- Check valid and invalid signatures and digests, wrong mission/network, untrusted and rotated keys, and unavailable mirrors. Inspect published bytes and logs for excluded fields. Verify a second mirror can operate independently.
- Load-test an isolated deployment, not the public service. Report concurrent sessions **and** requests per second, workload and cache hit ratio, duration, p50/p95/p99 response time, error rate, origin traffic, verification lag and maximum withdrawal visibility delay. Run warm-cache, cold-cache and update/withdrawal scenarios. A target of 100,000 concurrent readers is a test scenario, not a capability claim. Do not advertise capacity until a reproducible report defines the tested workload and its results.
### 5.1 Comparison gate

Pre-register the test inputs, pass/fail thresholds and software revisions. Measure correctness against a separately labeled reference set, provenance coverage, task completion by first-time users, time to first useful result, p95 latency and cost per successful result. Include privacy checks for what leaves the client, outage recovery, and correction/withdrawal lag. Compare the same user task only where both systems support it; report “not comparable” for use cases with no equivalent, including chat-only versus checkpoint-only paths. Include both project-specific baselines and publish regressions and untested cases alongside wins. Do not claim overall superiority based on one workload.
