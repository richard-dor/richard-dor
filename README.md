# Richard Dor · CISSP, CISM, AAISM

**Cybersecurity · Security architecture · GRC engineering**

[Professional Résumé](resume/README.md) · [Download Résumé (PDF)](resume/Richard-Dor-Resume.pdf?raw=true) · [LinkedIn](https://linkedin.com/in/richarddor) · [Featured Engineering Projects](#featured-engineering-projects)

I help teams turn regulatory obligations into controls they can operate, test and explain. My 20 years in security and technology span Big Tech, SaaS, managed services, professional services and financial services.

My current engineering work explores how to make assurance repeatable in code. I’m also developing my practice in enterprise AI architecture, agentic systems and AI governance.

## Featured engineering projects

### [NovaTrust — An Enterprise Assurance System](https://github.com/richard-dor/novatrust)

*Independent GRC Engineering Commons initiative · Synthetic prototype in active development · December 15, 2026*

When several frameworks ask about access control, teams often collect the same evidence repeatedly. A harder question remains after an account is disabled. **What did the fix resolve, and what still blocks approval?**

NovaTrust uses an installable Python application to evaluate ten sampled controls against fictional company records. Deterministic checks produce PASS, FAIL or UNKNOWN. Missing or stale evidence stays visible. Reviewers get a Markdown report and downstream tools get JSON.

| Synthetic run | Pass | Fail | Unknown | Storage decision |
| --- | ---: | ---: | ---: | --- |
| Baseline | 6 | 3 | 1 | Block |
| After disabling A01 | 7 | 2 | 1 | Block |

Disabling a former worker’s account in memory clears CTL01 on reevaluation. The separate storage issue still blocks approval.

- **Execution evidence.** [30 passing automated tests](https://github.com/richard-dor/novatrust/blob/main/docs/engineering/nvt-5.md) and a [successful GitHub Actions run on Python 3.12](https://github.com/richard-dor/novatrust/actions/runs/49695079300). The maintainer also reports successful runs on Ubuntu ARM64 with Python 3.12.3 and macOS ARM64 with Python 3.13.3.
- **Scope.** Mappings across four frameworks are candidates for human review. The [roadmap](https://github.com/richard-dor/novatrust/blob/main/docs/roadmap.md) identifies 14 capabilities in initial scope out of 30 targeted. The prototype has no production readiness or certification claim.

[Target architecture](https://github.com/richard-dor/novatrust/blob/main/docs/architecture/logical-architecture.md) · [Evaluation logic](https://github.com/richard-dor/novatrust/blob/main/src/novatrust/core.py) · [Test suite](https://github.com/richard-dor/novatrust/blob/main/tests/test_assurance.py) · [Reproduce the runs](https://github.com/richard-dor/novatrust#run-operation-customer-trust)

## Engineering disciplines

| Discipline | Questions I work on |
| --- | --- |
| Enterprise AI Engineering | Where does a model improve a workflow, and how can we measure that improvement? |
| Security Architecture | Which trust boundaries limit the impact of a compromised identity? |
| GRC Engineering | How can one tested control support several obligations without losing context? |
| Cloud Security and DevSecOps | Which infrastructure-as-code checks catch risky changes before deployment? |
| Agentic Systems | What may an agent do independently, and when must a person approve an action? |
| AI Security and Governance | What evidence should a launch reviewer require for data protection and model safety? |

## Operating philosophy

**First Principles · Systems Thinking · Outcomes**

1. **First principles** — Define the problem, the mechanism that creates risk and the assumptions a test must challenge.
2. **Systems thinking** — Trace dependencies and trust boundaries. Identify who owns each decision and who can fix a failure.
3. **Outcomes** — Measure the change in risk, cost or capability. Rerun the test and document what remains open.

## Professional impact

These highlights come from my [career history](resume/README.md#professional-experience). Employer and client work remains private.

- **130+ programs** across compliance, audit and implementation, with **1,000+ controls, policies and process maps** built over my career.
- **420+ obligations at Google** translated into 200+ reusable controls and 20+ process maps across product teams.
- **Eight full-cycle implementations at CBIZ Pivot Point Security** with 100% certification success across those engagements.

## Engineering and delivery methodology

**Problem Definition → Architecture → Implementation → Security Review → Evaluation → Remediation → Verification → Documentation**

I use AI to explore designs, draft code and propose edge cases. I review the assumptions, permissions and data flows, then run the implementation independently. Automated tests check expected behavior. After remediation, I compare the results and document how another engineer can reproduce them.

## Professional connections

[LinkedIn](https://linkedin.com/in/richarddor) · [richard.dor@outlook.com](mailto:richard.dor@outlook.com)
