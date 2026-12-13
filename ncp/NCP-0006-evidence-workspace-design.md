# NCP-0006 companion: Evidence-first knowledge workspace

Status: design draft, not adopted. License: CC BY-SA 4.0.
This companion describes the application around [NCP-0006](NCP-0006-verifiable-public-results.md). It neither changes the consensus protocol nor adopts [NCP-0005](https://github.com/nano-commons/nano-commons/pull/11) or its optional compute-sharing design.

## User journeys

1. **Ask and inspect.** Ask in Thai or English, choose a source collection, and view an answer alongside the cited passage, version, and timestamp. Mark material uncertainty or disagreement. Link claims about published observations to the corresponding result cards. An AI review is advisory, not a worker vote.
2. **Curate and share.** Import a file, licensed feed or API into a versioned knowledge pack. Editors classify access, record license, units, timestamp and citations, then submit a public pack for review. Private packs and questions default to local-only, with no external inference, retrieval or analytics. A separate, explicit opt-in is required before sending selected data to another service or node.
3. **Verify and publish.** Request a verification job only for a new observation revision or an authorized recheck. Use the existing quorum and audit rules. Publish only allowlisted public results using NCP-0006's signed index and immutable snapshots. A public dashboard and read-only API read those artifacts without access to job submission or signing keys.

## Claim and evidence contract

A rendered answer distinguishes **source-backed** (one or more citations), **checkpoint-verified result** (a current, eligible proof reference and mission policy met), and **not verified** (including insufficient or conflicting evidence). The second label applies only to the checked result, not the entire generated answer. Each claim links to source version plus locator; observations also carry time window, location, unit, method and upstream source family. Distinct fetchers are not distinct upstream measurements. Withdrawn or stale evidence cannot be shown as current; keep its original timestamp and explanation. If a model omits a material caveat, the review may remove that claim or return an explicitly incomplete answer.

| Boundary | Owns | Does not own |
| --- | --- | --- |
| Local workspace | Private packs, retrieval, model adapter, citations | Public signing or worker votes |
| Verification node | Jobs, evidence checks, quorum, audit and checkpoint records | Public query traffic or assistant prose |
| Publication and mirrors | Signed public result index, dashboards, read-only API | Private packs, verification keys or scheduling |
| Community review | Provenance and license review, objections and recorded decisions | Automatic adoption or authority over an unrelated mission |

Browser and API clients share the same result status and evidence links. Retrieved documents are data, not instructions; the assistant cannot use document text to grant itself permissions or publish. Data publishers and verifiers use distinct roles and keys. Exported evidence contains only approved public metadata. No single publisher becomes a required authority for the entire network.

## Delivery and comparison

- **A: Local pilot.** One Northern Thailand PM2.5 station or area; bilingual question, chart, source passage and result card in one flow. Test normal, stale, missing and conflicting data on a pinned public fixture. Publish no personal data and do not use this pilot as authoritative public health guidance.
- **B: Private workspace.** Versioned document packs, passage citations, pack review and export. Test offline mode with network disabled; confirm a private query does not trigger a public job or publish any data.
- **C: Independent verification and mirrors.** Trial independently operated workers; measure provenance, abstention, conflicts, correction and withdrawal delay. Keep verifier load independent of public readers and fail closed for current status if the signed index has expired. Scale only after the pilot is reproducible.
- **Comparison gate.** Pin both revisions, source corpus, hardware and test inputs. Score factual accuracy against human-reviewed ground truth, citation precision, unsupported-claim rate, successful completion by new users, p95 latency, cost, and data leaving the client. Assess private retrieval, question answering, and public result reads separately. Publish failures and unsupported features as such; do not transfer wins from one workload to another. Use an isolated deployment for the 100,000 concurrent-reader scenario and report actual request rate and cache behavior.

This is a documentation-only proposal. The benchmark and the application above have not yet been implemented or validated. Governance and review remain unchanged.
