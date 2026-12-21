# Vince DiPaola

**I started building AI tools while carrying a sales quota.** At Cision, I managed 125+ SaaS accounts with about $1.6M in contracts up for renewal each year.

When customers moved to CisionOne, some of their saved media searches broke. I built a Boolean query translator in Claude Projects. Our account managers adopted it to turn old searches into drafts they could test on the new platform.

I now run **teamvince**, a Brooklyn AI studio. I’m open to full-time roles in **Applied AI, AI Deployment or Solutions Engineering**.

[Email me](mailto:vincentjdipaola@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vincent-dipaola/) · [Portfolio](https://teamvince.com/work)

## Selected work

**[RefereeOS](https://github.com/VJDiPaola/RefereeOS) · First place, AG2 Hackathon Scientific Track**<br>A sample paper reports a macro F1 score of 0.91. A sandbox rerun yields 0.77. My Python prototype flags the gap in a [reviewer packet](https://github.com/VJDiPaola/RefereeOS/blob/86ba664cb3bb328a6dcaca130d9eeec925074887/examples/sample_reviewer_packet.md#reproducibility-receipt).

**[Gatehouse](https://teamvince.com/gatehouse) · Runner-up, 2026 Zapier AI Builder Contest**<br>This renewal demo uses 12 fictional accounts. In one test, I changed a 22% usage drop to an 18% gain. Gatehouse blocked the plan before a sales rep could approve it.

**[Agent Ontology Kit](https://github.com/VJDiPaola/agent-ontology-kit) · Shared project history for AI assistants**<br>I built this to stop repeating the same corrections across [three coding assistants](https://github.com/VJDiPaola/agent-ontology-kit/blob/c1e9e1ef757cbbc6337130afa00d2a31bb2d12d2/docs/field-guide.md). The kit matches renamed projects, flags conflicting records for review and creates a [shared brief with sources](https://github.com/VJDiPaola/agent-ontology-kit/blob/c1e9e1ef757cbbc6337130afa00d2a31bb2d12d2/example/brief.md).

**[Slate Audit](https://github.com/VJDiPaola/halo/blob/f3c37f044c1446dae5f44222dc68d3c63bb84a66/competition/SUBMISSION.md) · Model fine-tuning and evaluation**<br>I fine-tuned gpt-oss-20b to infer eligibility rules from past decisions. In [one run on 300 fresh synthetic cases](https://slate-audit-halo.lovable.app/#results), the base model averaged 0.619 and my model averaged 0.889.

**[SpendForge](https://github.com/VJDiPaola/SpendForge) · TypeScript and payment APIs**<br>An agent proposes a purchase. [Run the simulation](https://spendforge.vercel.app/missions/atlas-launch-v1) or [read the policy checks](https://github.com/VJDiPaola/SpendForge/blob/13dbcde544e4fac5ff46af430a86a58e302c1f6f/src/lib/decision/policy.ts#L201-L236) that enforce budgets and block duplicates.

**[ResumeTailor](https://github.com/VJDiPaola/LinkedIn-Resume-Builder) · Live Next.js app**<br>[Try the app](https://resumetailor.teamvince.com/) to get résumé edits for a specific job. The [API tests](https://github.com/VJDiPaola/LinkedIn-Resume-Builder/blob/85e46311aff5b72ba907bdc960b92e3f8ad24d2c/src/app/api/optimize/__tests__/route.test.ts#L61-L130) cover invalid sessions, rate limits and input validation.

<details>
<summary><strong>Three tests I’d show in a code review</strong></summary>

- **[Missing evidence](https://github.com/VJDiPaola/RefereeOS/blob/86ba664cb3bb328a6dcaca130d9eeec925074887/tests/test_orchestrator.py#L105-L130)** · When a paper arrives without the files needed to reproduce a result, RefereeOS marks the check `not_run` and leaves the sandbox idle.
- **[Duplicate purchases](https://github.com/VJDiPaola/SpendForge/blob/13dbcde544e4fac5ff46af430a86a58e302c1f6f/tests/unit/policy.test.ts#L166-L190)** · If an agent retries a completed order, SpendForge recognizes the same request and blocks it.
- **[First-pass success](https://github.com/VJDiPaola/software-factory/blob/c7cf7dc94f0d902e3a3f8c387041258e6285c1f5/tests/test_yield_and_release.py#L87-L103)** · In a recorded example, all three code changes pass after one repair. The test checks that only two count as first-pass successes.

</details>

## Teaching teams to use AI

I taught [Build Your First Agent Loop](https://teamvince.com/blog/loop-lab-workshop) with Vonage and TechWalk. One participant later reported adding a verification step and a clearer stop condition to an existing agent. [Download the worksheet](https://teamvince.com/downloads/loop-contract-template.md).
