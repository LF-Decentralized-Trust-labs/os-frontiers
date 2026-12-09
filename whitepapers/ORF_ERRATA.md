# ORF citation errata (v1.0 entries, v1.1 status)

These entries were written against the ORF v1.0 PDF. As of 9 December 2026 the author's v1.1 PDF, [`orf-v1.1.pdf`](./orf-v1.1.pdf), carries them, except where an entry is marked **Open** below. The v1.1 PDF is the paper. This file is the record of what was corrected and why, plus the open items. It no longer controls over the PDF.

Status key: **Applied in v1.1** means the PDF text now matches the entry, or a later and better-sourced figure that replaces it.

## Evidence summary — replace the Low Superchain row

> Cumulative Superchain revenue and Retro Funding totals are stated in the Optimism Foundation's Year 3 budget update (Collective forum, 24 June 2025): 17,756 ETH in all-time Superchain revenue, described as primarily driven by Base revenue share (6,210 ETH) and OP Mainnet (11,170 ETH), and 26.4M OP committed via Retro Funding across 437 grantees. Those two chain figures do not sum to the all-time total; the residual is not itemized. This is a Foundation budget narrative, not an independent audit. A later primary post, the 8 January 2026 buyback proposal, reports 5,868 ETH collected over the preceding twelve months — a different window, not a revision of the all-time figure.
> — https://gov.optimism.io/t/collective-year-3-budget-update-and-year-4-budget-outlook/10057 ; https://optimism.io/blog/op-token-buybacks

Confidence: High for the existence of the statements; Medium for treating them as audited cash. Under Gate 2 they are still a single publisher's report.

**Status: Applied in v1.1** (Overview table and Evidence Summary: 17,756 ETH cumulative revenue by June 2025; 26.4M OP to 437 grantees).

## Section 2, Optimism paragraph — one sentence after the mechanism

> The formula above is the standard-chain rule. Current Collective documentation carves out OP Mainnet, which contributes 100% of its revenue to the shared treasury rather than the greater-of split. The August 2024 Collective post that introduced the formula said there were no exceptions. That sentence is superseded.
> — https://docs.optimism.io/governance/capital-allocation

Replace "approving the routing of 50% of revenue to OP buybacks" with:

> Governance approved, in late January 2026, a twelve-month pilot beginning in February that allocates 50% of Superchain sequencer revenue to OP buybacks. The Foundation's 8 January post describes the proposal as 50% of incoming Superchain revenue; contemporaneous reporting of the vote describes it as 50% of net Superchain sequencer revenue, passed with 84.4% in favor. Cite the vote, not only the proposal.
> — https://optimism.io/blog/op-token-buybacks ; https://www.coindesk.com/business/2026/01/28/optimism-governance-approves-op-token-buyback-plan-tied-to-superchain-revenue

**Status: Applied in v1.1.** OP Mainnet's 100% carve-out is in the Optimism paragraph. The buyback sentence now cites the vote: 50% of Superchain sequencer revenue, 12-month pilot, passed with 84.4% in favor (CoinDesk, 2026). Added 9 December 2026.

## Section 2, ENS paragraph — replace the stacked sentence

> ENS is the closest thing the industry has to a working closed loop, and the numbers have to be dated or they contradict each other. Canonical registration revenue is real: the KPK 2025 review, posted 21 January 2026, reports $18.22 million in operational revenue and $17.54 million in operational expenses, with endowment revenues covering 20.3% of those expenses, and a December 2025 endowment AUM of $113.86 million. The passed May 2026 Investment Policy Statement (EP 6.46) describes a later snapshot: approximately $93.4 million in non-custodial assets under management and more than $8 million in net DeFi returns since inception, and it sizes the three-year stablecoin runway off a different 2025 expense figure, $16.4 million per Steakhouse. Same institution, two closes. The instructive limitation survives either print: endowment yield covers about a fifth of operating expenses. It is a resilience layer, not a foundation.
> — https://discuss.ens.domains/t/kpk-2025-review-for-the-ens-endowment/21829 ; https://docs.ens.domains/dao/proposals/6.46/

**Status: Applied in v1.1** ($18.22M 2025 revenue, $17.54M expenses, $113.86M year-end AUM, $93.39M later AUM, both dated).

Also fix the spelling in the research-finding box and the bibliography: **Hoffmann**, not Hoffman. The HBS page is https://www.hbs.edu/faculty/Pages/item.aspx?num=65230 . Do not change the ORF draft's split between Synopsys (96% of codebases, as stated on Synopsys's own 17 March 2024 SBOM post) and Hoffmann/Nagle/Zhou ($4.15 billion supply-side, $8.8 trillion demand-side). The OMF paper merges those and writes "$4.15 trillion." Leave OMF for a separate erratum. Do not copy the error forward.

The Synopsys bibliography URL is the SBOM blog, which does contain the 96% sentence and also a conflicting "2,400 codebases / 81%" line. Add the 27 February 2024 press release as the report announcement and note that the press release states the high-risk finding (74%) and does not restate 96%.

**Status:** Hoffmann spelling **applied in v1.1**. The Synopsys entry is **Open**: v1.1 cites "Synopsys OSSRA (2023), cited in Hoffmann, Nagle & Zhou (2024)" rather than the SBOM blog, so the press-release note was not added. The OMF v1.1 PDF already says $4.15 billion, not trillion.

## Protocol Guild — corrected scale (approved 9 October 2026)

This entry supersedes the earlier "downgrade, do not delete the precedent" paragraph, which held the 2025 dollar totals back until the 2025 annual report was quoted directly. That condition is now met. Keep the mechanism (voluntary 1% pledges, vesting, revocable). Replace the scale sentence with:

> Protocol Guild's 2025 Annual Report (29 January 2026) reports total 2025 donations of $7,231,668, valued at time of donation, from 6,202 unique donors. Its Q3 2026 membership audit (26 August 2026) records 190 funded members as of 5 August 2026, a net decrease of 6 from 196 the previous quarter.
> — https://www.protocolguild.org/blog/20260129-annual-report-2025 ; https://www.protocolguild.org/blog/20260826-q3-quarterly-audit

**Status: Applied in v1.1, with a later count.** The member count is now **172**, from the Q4 2026 membership audit (23 November 2026), which supersedes 190. On 9 December 2026 the PDF also gained: both dollar figures ($7.2M for 2025, $183M all-time) labelled as donation-day value; a caveat that the annual report values the 2025 donations at about $2.6M at report date and that $12.4M was vested and distributed in 2025; and "pledge commons, now under funding strain" in place of "continued donor growth", which the Q4 audit contradicted. The Q4 audit is in the v1.1 bibliography.

Confidence: High. Both pages are JavaScript-rendered. The rendered PDF and DOM captures taken 9 October 2026 were removed from the tree. Their URLs, access date, and SHA-256 are in [`docs/SOURCES.md`](../docs/SOURCES.md). The report also values the same donations at report-date value ($2,634,505); cite the time-of-donation figure unless the valuation basis is stated. "Commitments above $80 million" is not in the 2025 annual report and stays Unverified. The 196-member figure (22 May 2026, Q2 audit) is superseded, not wrong for its date. Verification record: [`docs/chains/researchy-chain-check.md`](../research-log/researchy-chain-check.md).

## Cardano POSM — 2025 treasury withdrawal confirmed on-chain (approved 9 October 2026)

Move "5.885M ADA" out of "Claims to mark unverified". Use:

> The Open Source Committee's 2025 budget for the Paid Open Source Model was funded by a Cardano treasury withdrawal of ₳5,885,000, governance action 8ad3d454f3496a35cb0d07b0fd32f687f66338b7d60e787fc0a22939e5d8833e#11, proposed in epoch 570, ratified in epoch 575 and enacted in epoch 576 (12 August 2025).
> — https://cardanoscan.io/govAction/gov_action13tfag48nf94rtjcdq7c06vhkslmxxw9h6c88sl7q5g5nnewcsvlqkqx0ecg ; https://api.koios.rest/api/v1/proposal_list?proposal_id=eq.gov_action13tfag48nf94rtjcdq7c06vhkslmxxw9h6c88sl7q5g5nnewcsvlqkqx0ecg

Confidence: High (on-chain record) for the amount and enactment. This is a single 2025 tranche. The ₳4,601,000 2026–27 OSC request exists only as text on the OSC GitBook and **has not been submitted or enacted on-chain**: there is no TreasuryWithdrawals action for that amount on Koios as of epoch 660 (checked 9 October 2026). Do not describe it as approved, ratified or enacted. Under the repo rule, treasury withdrawals are OMF deployment, not ORF replenishment. "$300K bounty fully utilized" stays unverified.

**Status: Applied in v1.1** (5.885M ADA 2025 budget). The bounty claim is replaced; see the next section. Verification record: [`docs/chains/researchy-chain-check.md`](../research-log/researchy-chain-check.md).

## Claims that were unverified — v1.1 status (9 December 2026)

The original entry moved these from High to "citation not yet attached". Each now has a sourced figure in the v1.1 PDF:

- Polkadot "~$70.6M 2025 treasury spend," Anemoy "$1.5M." **Applied in v1.1:** "$75M–$81M 2025 treasury spend (Parity); $1.5M USDC Anemoy allocation, later recalled". Sources: Parity Technologies 2025 treasury report; referendum #1122 (allocation) and #1633 (Anemoy position recalled to the treasury). The wiki page supports the legal design only: https://wiki.polkadot.com/general/pcf/
- POSM "$300K bounty fully utilized." **Applied in v1.1:** "₳600K bug bounty budget fully spent (program closed Jul 2026)". Source: Intersect Open Source Committee minutes, 23 July 2026. The planned allocation was ₳600K in the 2025 budget: https://governancespace.com/en-us/budget-discussions/152
- Octant "$15M+" / "Epoch 8: ~460 ETH (~$1.7M)." **Applied in v1.1:** "2,580+ ETH (~$8M) donated over nine epochs". Sources: Golem Foundation Octant page (2026); Octant Labs (January 2026).
- Deep Funding "$220K," "34 seed repos," "5,000+ dependencies." **Applied in v1.1:** "a $250K 2025 pilot, of which $170K went to repos by dependency weight, across 34 seed repos and 5,000+ dependencies". Source: Deep Funding (2025).
- Tidelift. **Corrected 9 December 2026.** The earlier instruction to write "definitive agreement" is withdrawn. Sonar announced the deal on 17 December 2024, and Sonar now presents Tidelift as part of Sonar, with Tidelift's customer features inside SonarQube Advanced Security, so the deal closed. No closing date was published. v1.1 says "acquired by Sonar, announced December 2024; now part of SonarQube Advanced Security". Named customers hold. See [`docs/landscape/profiles/tidelift-sonar.md`](../docs/landscape/profiles/tidelift-sonar.md).

## Bibliography lines to add

**Status: Applied in v1.1**, except the Gitcoin "Grants Program" line, which is **Open** (it belongs with the grants-era insert below). On 9 December 2026 these were also added: Deep Funding (2025), DL News (2026), Golem Foundation (2026), Intersect OSC minutes (23 July 2026), Octant Labs (2026), Parity Technologies (2026), Protocol Guild Q4 2026 Membership Audit (23 November 2026), Socket (2024) and Sonar (2024).

> Optimism Foundation (2025). Collective Year 3 Budget Update and Year 4 Budget Outlook. 24 June 2025. https://gov.optimism.io/t/collective-year-3-budget-update-and-year-4-budget-outlook/10057
>
> Optimism (current). Capital allocation. https://docs.optimism.io/governance/capital-allocation
>
> CoinDesk (2026). Optimism governance approves OP token buyback plan tied to superchain revenue. 28 January 2026. https://www.coindesk.com/business/2026/01/28/optimism-governance-approves-op-token-buyback-plan-tied-to-superchain-revenue
>
> Protocol Guild (2026). Annual Report 2025. 29 January 2026. https://www.protocolguild.org/blog/20260129-annual-report-2025
>
> Protocol Guild (2026). Q3 2026 Membership Audit. 26 August 2026. https://www.protocolguild.org/blog/20260826-q3-quarterly-audit
>
> Hoffmann, M., Nagle, F., and Zhou, Y. (2024). The Value of Open Source Software. Harvard Business School Working Paper 24-038. https://www.hbs.edu/faculty/Pages/item.aspx?num=65230
>
> Gitcoin. Grants Program. https://gitcoin.co/program

Point the existing buybacks URL at the 8 January 2026 proposal explicitly, so a reader does not think it is the vote record.

## Section 2 — grants-era insert, before the table

**Status: Open.** This paragraph is not in v1.1. Whether to add it is the author's call.

> The prior Web3 answer was not a fee. It was a round. Gitcoin Grants has run quarterly since 2019. Its own program page describes quadratic funding: a matching pool raised from donors, allocated by the number of contributors rather than by the size of any one check, with the operator keeping none of the funds. The page displays, without an audit trail on the page itself, 3,715 projects, 3.8 million unique donations, and more than $50 million. That is a serious public-goods institution. Under this framework it is not replenishment. It is Family D money plus an allocation engine: value that was already raised, then divided. Optimism's own budget narrative makes the same cut inside one ecosystem. The June 2025 Year 3 update reports ETH collected from chain revenue in one line and OP committed through Retro Funding in another, and it notes that the Foundation's operating budget comes from the initial token allocation rather than from that ETH. Retro Funding deploys resources. It does not replenish them. OMF is the right layer for that deployment. ORF starts where the round ends.

Source URLs for that paragraph: https://gitcoin.co/program and the Year 3 forum post already cited. The displayed Gitcoin counters are the site's counters. The paragraph already says so. Do not upgrade them.
