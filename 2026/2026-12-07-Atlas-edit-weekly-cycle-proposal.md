---
title: Atlas Edit Weekly Cycle Proposal - December 7, 2026
summary: This Atlas edit proposal 1) adds the CRR Phase-In Plan and the CORE CRR, 2) establishes SKY holdings, voting and disclosure requirements for the Sky Frontier Foundation and Fortification Foundation, 3) adds Prime Agent SubProxy balance requirements and Allocation Instance fund usage restrictions, 4) authorizes the January 2027 Spark Foundation grants, 5) authorizes the December 2026 Grove Foundation grant, 6) clarifies the genesis token supply of SPK and GROVE, 7) sets the Osero SparkLend USDS deposit Rate Limit to 0, 8) archives five Skybase Invocations as failed, 9) adds Rate Limit IDs for Obex and Pattern and groups Osero Rate Limits by blockchain, 10) makes housekeeping updates. 
discussion_link: https://forum.skyeco.com/t/atlas-edit-weekly-cycle-proposal-week-of-2026-12-07/28578
parameters:
    input_format:
        type: single-choice
        abstain: [0]
    victory_conditions:
        - {
            type: 'and',
            conditions: [
                { type : plurality },
                { type : comparison, comparator : '>=', value: 480000000 }
            ]
        }
        - {type : default, value : 2 }
    result_display: single-vote-breakdown
version: v2.0.0
options:
   0: Abstain
   1: Yes
   2: No
start_date: 2026-12-07T16:00:00
end_date: 2026-12-10T16:00:00
---

# Atlas Edit Weekly Cycle Proposal - December 7, 2026

The Core Facilitators have placed an [Atlas Edit Weekly Cycle Proposal](https://sky-atlas.io/#14e99d92-71fc-44d9-9dbf-933bce2e1b32) into the [voting system](https://vote.sky.money/polling) [on behalf of Ranked Delegate BLUE](https://forum.skyeco.com/t/atlas-edit-weekly-cycle-proposal-week-of-2026-12-07/28578/2). This Governance Poll will be active for three days beginning on Monday, December 7 at 16:00 UTC.

**This is a binary vote.**

- **You may vote for a single option.**
- **You should vote for the option which you prefer.**
- **If you would accept either option, you should vote 'Abstain'.**

## Review

The community may vote in this poll to express support or opposition to the following Atlas Edit Weekly Cycle Proposal:

- [Atlas Edit Pull Request](https://github.com/sky-ecosystem/next-gen-atlas/pull/403)
- [Proposal Discussion Thread](https://forum.skyeco.com/t/atlas-edit-weekly-cycle-proposal-week-of-2026-12-07/28578)

A brief summary of this Atlas Edit has been provided by the Author and is shown below:

_This proposal includes the following edits:_

- _**Add The CRR Phase-In Plan And The CORE CRR** — Replaces the Temporary Capital Ratio Requirements with a plan that raises Prime Agent CRRs monthly through April 2027, and replaces the Instance Financial RRC process for lending markets with the CORE CRR._
- _**Add SKY Holdings, Voting And Disclosure Rules For Ecosystem Entities** — Bars the Sky Frontier Foundation and the Fortification Foundation from selling their SKY and from voting or delegating it outside a confirmed governance attack, from December 10, 2026, and requires them to disclose SKY transactions._
- _**Add A Prime Agent SubProxy Balance Requirement And Allocation Instance Fund Rules** — Bars Genesis Agent Prime Agents from reducing the USDS, Dai and sUSDS in their SubProxy below their Eligible Genesis Capital except for transfers the Sky Core Atlas requires or specifies, and limits funds sent to an Allocation Instance to use for that Instance._
- _**Authorize The January 2027 Spark Foundation Grant** — Authorizes grants of 865,000 USDS to the Spark Foundation and 45,000 USDS to the Spark Asset Foundation._
- _**Authorize The December 2026 Grove Foundation Grant** — Authorizes a grant of 800,000 USDS to the Grove Foundation._
- _**Clarify The Genesis Token Supply Of SPK And GROVE** — States that 10,000,000,000 of each token were minted at genesis rather than fixing their total supply, since bought-back SPK may be burned and Sky can mint Prime Agent tokens in some cases._
- _**Set The Osero SparkLend USDS Deposit Rate Limit To 0** — Sets the deposit Rate Limit of Osero's completed SparkLend USDS Instance to 0 and removes its off-chain operational parameters._
- _**Archive Five Skybase Invocations As Failed** — Moves five Skybase Distribution Reward and Integration Boost Invocations that were never active to Failed Invocations._
- _**Add Rate Limit IDs For Obex And Pattern And Group Osero Rate Limits By Blockchain** — Adds Rate Limit IDs to the Obex and Pattern Artifacts, groups Osero's Rate Limits by blockchain, and aligns Rate Limit naming; no values change._
- _**Housekeeping Updates** — Aligns Rate Limit naming in the Rate Limit Management documents, replaces "Diamond PAU Instance" with "Diamond PAU", and aligns the wording of the Allocator Role Addresses of Spark's X Layer Morpho USDC vault._

## Outcomes

This poll implements a **Minimum Positive Participation** value. The Minimum Positive Participation for Atlas Edit Weekly Cycle Proposals is currently set to **480,000,000 SKY**.

**If the votes for the 'Yes' option exceed the votes for the 'No' option AND the votes for the 'Yes' option equal or exceed 480,000,000 SKY, then the following actions will be taken:**

- The associated Pull Request will be merged into The Atlas.

---

## Resources

If you are new to voting in the Sky Protocol, please see the [voting guide](https://manual.makerdao.com/governance/voting-in-makerdao/on-chain-governance) to learn how voting works.

Additional information about the Governance process can be found in the [Operational Manual](https://manual.makerdao.com).

To add current and upcoming votes to your calendar, please see the [Sky Governance Calendar](https://manual.makerdao.com/makerdao/calendars/governance-calendar).
