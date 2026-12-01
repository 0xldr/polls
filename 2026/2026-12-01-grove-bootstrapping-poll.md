---
title: Bootstrapping Atlas Edit Proposal - December 1, 2026
summary: This bootstrapping Atlas edit 1) permits the temporary use of Genesis Capital by Grove, 2) authorizes a transfer of 5,000,000 USDS to the Grove Foundation Multisig, 3) defines Genesis Capital In Use, 4) establishes transfer restrictions, reporting requirements, and the conditions under which the temporary permission ends.
discussion_link: https://forum.skyeco.com/t/bootstrapping-governance-poll-december-1-2026-temporary-use-of-genesis-capital-by-grove/28555
parameters:
    input_format:
        type: single-choice
        abstain: [0]
    victory_conditions:
        - { type: 'and', conditions: [ { type: plurality }, { type: comparison, comparator: '>=', value: 480000000 } ] }
        - { type: default, value: 2 }
    result_display: single-vote-breakdown
version: v2.0.0
options:
    0: Abstain
    1: Yes
    2: No
start_date: 2026-12-01T17:45:00
end_date: 2026-12-03T16:00:00
---

# Bootstrapping Atlas Edit Proposal - December 1, 2026

The Core Facilitators have placed a [Bootstrapping Governance Poll](https://sky-atlas.io/#abd2a3e6-897c-4a2a-af5c-b06da3429912) into the [voting system](https://vote.sky.money/polling). This Governance [Poll](https://sky-atlas.io/#416c18a1-f11a-4158-b00f-29f8822ca170) will conclude on Thursday, December 3 at 16:00 UTC.

**This is a binary vote.**

- **You may vote for a single option.**
- **You should vote for the option which you prefer.**
- **If you would accept either option, you should vote 'Abstain'.**

## Review

The community may vote in this poll to express support or opposition to the following bootstrapping Atlas edit:

- [Atlas Edit Pull Request](https://github.com/sky-ecosystem/next-gen-atlas/pull/399)
- [Proposal Discussion Thread](https://forum.skyeco.com/t/bootstrapping-governance-poll-december-1-2026-temporary-use-of-genesis-capital-by-grove/28555)

This proposal establishes a temporary framework permitting Grove to utilize a portion of its Genesis Capital to facilitate the Strategic Investment outlined in the [Grove Artifact Edit Proposal: Strategic Investment in SKY Tokens](https://forum.skyeco.com/t/grove-artifact-edit-proposal-strategic-investment-in-sky-tokens/28552).

_This proposal includes the following edits:_

- _**Authorize Temporary Use Of Genesis Capital By Grove** - Permits Grove to temporarily utilize a portion of its Genesis Capital to fund a Strategic Investment specified in the Grove Artifact._
- _**Authorize Transfer From The Grove SubProxy** - Authorizes the transfer of 5,000,000 USDS from the Grove SubProxy to the Grove Foundation Multisig at `0xE3EC4CC359E68c9dCE15Bf667b1aD37Df54a5a42` in the Sky Core Spell included in the December 3, 2026 Executive Vote._
- _**Define Genesis Capital In Use** - Defines Genesis Capital In Use as the amount by which the USDS balance of the Grove SubProxy falls below Grove's Eligible Genesis Capital of 25,000,000 USDS, and specifies that the Genesis Capital In Use following the authorized transfer is 1,229,791 USDS._
- _**Establish Restrictions And Termination Conditions** - Restricts subsequent transfers from the Grove SubProxy to authorized Grove Foundation grants, Purchase Tranches under the GROVE Purchase Plan, and transfers required by the Sky Core Atlas. Requires Core GovOps to report the Genesis Capital In Use in the Final Calculation of each Monthly Settlement Cycle until it is reduced to zero, at which point the temporary permission ends._

## Outcomes

This poll implements a **Minimum Positive Participation** value. The Minimum Positive Participation for this proposal is set to **480,000,000 SKY**.

**If the votes for the 'Yes' option exceed the votes for the 'No' option AND the votes for the 'Yes' option equal or exceed 480,000,000 SKY, then the following actions will be taken:**

- The associated Pull Request will be merged into The Atlas.
- The transfer of 5,000,000 USDS from the Grove SubProxy to the Grove Foundation Multisig will be authorized for inclusion in the Sky Core Spell of the December 3, 2026 Executive Vote, subject to the applicable governance and risk approval requirements.

---

## Resources

If you are new to voting in the Sky Protocol, please see the [voting guide](https://manual.makerdao.com/governance/voting-in-makerdao/on-chain-governance) to learn how voting works.

Additional information about the Governance process can be found in the [Operational Manual](https://manual.makerdao.com).

To add current and upcoming votes to your calendar, please see the [Sky Governance Calendar](https://manual.makerdao.com/makerdao/calendars/governance-calendar).
