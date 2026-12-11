<div align="center">

<h1>🛡️ VERGE</h1>

<p><strong>Verified Evidence-Aware Release Governance and Execution for Shared Multi-Agent Memory</strong></p>

<p>
  <img alt="Accepted at AAAI-27" src="https://img.shields.io/badge/AAAI--27-Accepted-5B45A4?style=flat-square">
  <a href="https://doi.org/10.5281/zenodo.25070952"><img alt="Benchmark v1.0.0 on Zenodo" src="https://img.shields.io/badge/Zenodo-Dataset_v1.0.0-007F79?style=flat-square"></a>
  <img alt="Code release planned for January 2027" src="https://img.shields.io/badge/Code-January_2027-92521B?style=flat-square">
</p>

<p>Panayiotis Christou · Miguel Palma · Zefan Du · Terence Liu · Ying Mao</p>

<p><a href="https://doi.org/10.5281/zenodo.25070952"><strong>📦 Download the benchmark</strong></a></p>

</div>

When several agents share memory, a search can return records that are relevant but unsafe to share together. VERGE sits between retrieval and release. It selects which records can be shared, uses approved redactions where needed, and checks that the release is still allowed before the recipient sees it.

<p align="center">
  <a href="assets/policy-to-publication.png"><img src="assets/policy-to-publication.png" width="100%" alt="VERGE compiles evidence and policy, plans and verifies a release, then rechecks the live state before making the output visible."></a>
</p>

**Read left to right:** VERGE plans a release from the retrieved evidence. An independent checker verifies the plan, and a final check catches changes such as a source being revoked before release.

## 🔎 Walkthrough: a reimbursement request

Follow the support agent in the diagram: it needs both clinical and billing evidence to recommend a reimbursement. The recipient may see only a redacted clinical fact. Sharing the billing record alone would leave the recommendation unsupported. **Which memories can the agent release together?**

| Candidate | VERGE decision | Why |
|:---|:---|:---|
| Original clinical note | 🔒 Withhold | Contains details the recipient may not see. |
| Approved redaction | ✅ Include | Supplies the clinical fact needed for the recommendation. |
| Billing record | ✅ Include | Supplies independent billing evidence. |
| Disclosure notice | ✅ Include | Policy requires it whenever the redaction is shared. |

**What if the clinical source is revoked before the agent sends its answer?** VERGE rechecks the plan against the current state and stops the release. The recipient sees nothing from the stale plan.

## 📊 Inside the benchmark

| Track | What you can test | What we observed |
|:---|:---|:---|
| **A · Storage and hierarchy** | 10,000 cases across PostgreSQL/pgvector, Qdrant, Weaviate, and Milvus, with an in-memory reference. | VERGE blocked every unsafe attempt and preserved all **3,927 safe releases** on the tested stores. |
| **B · Release planning** | 10,000 scenarios with **17,220 decisions** about what can be released together as policy and memory change. | Exact and anytime VERGE had **zero observed policy violations** and matched **100% of the independent oracle’s utility** on this workload. |

Track B includes separate files for running and scoring a system: start with `system_cases.jsonl` for inputs, then use `cases.jsonl` and the oracle records for scoring. Both tracks, their checksums, and source-specific license notices are in the [versioned Zenodo release](https://doi.org/10.5281/zenodo.25070952).

## 🗓️ Code release

We plan to publish the implementation, runnable examples, and reproduction instructions **in this repository in January 2027**. The benchmark is available now.

<details>
<summary><strong>📚 Cite the paper and dataset</strong></summary>

```bibtex
@inproceedings{christou2027verge,
  author    = {Christou, Panayiotis and Palma, Miguel and Du, Zefan and Liu, Terence and Mao, Ying},
  title     = {{VERGE}: Verified Evidence-Aware Release Governance and Execution for Shared Multi-Agent Memory},
  booktitle = {AAAI Conference on Artificial Intelligence},
  year      = {2027}
}

@dataset{christou2026verge_data,
  author    = {Christou, Panayiotis and Palma, Miguel and Du, Zefan and Liu, Terence and Mao, Ying},
  title     = {{VERGE} Benchmark for Shared Multi-Agent Memory Governance},
  publisher = {Zenodo},
  year      = {2026},
  version   = {1.0.0},
  doi       = {10.5281/zenodo.25070952}
}
```

</details>
