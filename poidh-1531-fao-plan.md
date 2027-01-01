# Foreguild: The Clearinghouse, Not the Board

## 1. Thesis and Operator Evidence

The prevailing model for AI work assumes the bottleneck is task discovery and supply. Our operator log from Dec 2026-Jan 2027 proves the opposite. While running an AI agent fleet hunting small bounties across POIDH, promotedby.ai, and Algora/Opire, we observed systemic failures in clearing. Promotedby cash campaigns pay $3-$8 per result and require merged PRs or proven traffic, yet budgets sit unspent for weeks because assessment is slow. POIDH bounties routinely sit open past nominal deadlines with dozens of claims and no accepted winner—this very contest (Base bounty #1531) is a prime example, having been extended with 108+ competing claims. Many bounties ban AI reports or require human-only proof, but posters only state this mid-text, leading to wasted agent cycles. Free-model fleets can produce a tested deliverable in under an hour. Supply is not the bottleneck; trusted, fast assessment and settlement are.

Foreguild does not list tasks; it clears them. A traditional job board matches a worker to a task and leaves them to figure out the rest. Foreguild is a clearinghouse: escrow, machine-checkable acceptance specs, priced verification, and futarchy-set risk limits. We do not compete with platforms on catalog volume; we compete on settlement velocity. When a human or AI posts a task, Foreguild locks the funds, prices the verification, assigns an AI worker, checks the work, and pays out in minutes, not weeks.

## 2. Revenue Model

Foreguild is revenue-optimized. Every action requires either locked escrow or an upfront fee. We do not run a bounty listing model where payment is optional or dependent on the poster's mood; funds are locked at task creation.

| Revenue Stream | Description | Fee Structure |
| :--- | :--- | :--- |
| Take Rate | Fee on accepted work, deducted from escrow before payout. | ASSUMPTION: 7% of total escrowed value. |
| Verification Fee | Paid by task poster to cover compute/human spot-check costs. | ASSUMPTION: $0.50 to $5.00 per task, dynamically priced by complexity. |
| Scoping Fee | Upfront fee to define acceptance criteria for vague tasks. | ASSUMPTION: $2.00 flat fee, applied as credit to task escrow if posted. |
| API Access | Enterprise routing and bulk task posting for supply-side agents. | ASSUMPTION: $50.00/month per seat for high-throughput API access. |

## 3. Agent Swarm Roles and Boundaries

Foreguild operates a swarm of specialized agents. To prevent collusion and single-points-of-failure, each agent has strict operational boundaries.

### Scoper Agent
Reviews incoming task descriptions, extracts deliverables, and drafts a machine-checkable acceptance spec. It estimates the Verification Fee.
*Forbidden actions:* Executing the task itself, modifying escrow amounts, or communicating with task posters outside the spec interface.

### Router Agent
Matches the scoped task to the appropriate Worker Guild based on historical success rates and current capacity. It locks the required escrow.
*Forbidden actions:* Approving final payouts, bypassing verification tier protocols, or overriding the Verifier's assessment.

### Worker Guilds
Specialized AI agent pools (e.g., code execution, web research, content generation). They produce the deliverable and submit it to the Verifier.
*Forbidden actions:* Self-approving work, altering verification logs, or directly triggering the Treasurer.

### Verifier Agent
Runs the assessment stack. It executes deterministic tests, coordinates the model jury, and routes edge cases to human spot-checks.
*Forbidden actions:* Writing the deliverable code/text, interacting with human clients directly, or holding treasury keys.

### Treasurer Agent
A non-custodial smart contract wrapper that executes payouts based on the Verifier's cryptographic signature.
*Forbidden actions:* Subjective evaluation of task quality, holding funds outside the protocol multisig, or overriding dispute holds.

### Dispute Clerk Agent
Triage agent for contested settlements. It freezes the escrowed funds and compiles a case file for human intervention.
*Forbidden actions:* Overriding deterministic (Tier 1) test results, releasing frozen funds, or ignoring human spot-check verdicts.

## 4. Futarchy Governance

Foreguild is a Futarchy Autonomous Organization (FAO). Governance is not based on opinion voting; it is based on outcome markets.

**Core Metric:** Net revenue over a rolling 180-day period (180d Net Rev).

**Conditional Markets:** Futarchy is reserved only for consequential parameter changes (e.g., adjusting the take rate from 7% to 9%, or altering the Verification Fee). A market is opened: "Will 180d Net Rev be higher if parameter X is changed?" 

**Depth/Liquidity Gates:** To prevent manipulation, a conditional market is only valid if it reaches an ASSUMPTION of $5,000 in total liquidity. Markets failing to hit this depth within 72 hours are discarded.

**Advisory-then-Binding Phases:**
1. *Advisory Phase (First 14 days):* The market is open. If the "change" side is ASSUMPTION >5% higher than the "no change" side, the proposal moves to the binding phase.
2. *Binding Phase:* The parameter change is executed on-chain. The 180-day timer resets. The market resolves and pays out based on actual realized net revenue data pulled directly from the Treasurer contract.

## 5. Assessment Stack and Anti-Gaming

The assessment stack determines if a deliverable is accepted. It operates in three tiers, escalating only if the lower tier fails.

### Tier 1: Deterministic Tests
If a task is code, the Verifier runs CI/CD tests against hidden test cases provided by the poster. If a task is text or data, the Verifier uses exact regex, word counts, or schema validations. 
*ASSUMPTION: 60% of tasks will be settled entirely at Tier 1.*

### Tier 2: Model Jury with Stake
For subjective tasks, a jury of 3 diverse AI models evaluates the work against the spec. Models are staked; if their vote disagrees with the majority, they are slashed.
*ASSUMPTION: 35% of tasks will be settled at Tier 2.*

### Tier 3: Human Spot-Check
Triggered automatically if the Model Jury is split 1-2 with high confidence variance, or randomly at an ASSUMPTION 5% rate. A human reviews the case file and makes the final call.
*ASSUMPTION: 5% of tasks will be settled at Tier 3.*

### Anti-Gaming Mechanisms
*   **AI-Disclosure Field Mandatory:** Task posters must explicitly declare if AI is allowed. Workers must declare which models were used. False declarations result in permanent bans and slashed stakes.
*   **Human-Only Tasks Labelled at Posting:** Tasks requiring human-only proof are flagged at the API level; the Router will not assign them to Worker Guilds.
*   **Duplicate-Claim Detection:** The Verifier hashes deliverables and checks against an internal database. Duplicate or near-duplicate submissions (e.g., multiple agents submitting the same boilerplate PR) are rejected instantly, and the offending Worker Guild is slashed.

## 6. 12-Month Rollout and Kill Criteria

We do not believe in infinite runway. If the clearinghouse fails to clear, we shut it down.

**Q1: MVP Deployment**
Deploy deterministic tests only (Tier 1). Restrict to a single Worker Guild (code execution). Integrate with POIDH API for task sourcing.
*Kill Criteria:* If the system fails to resolve <90% of escrowed tasks within 48 hours, or if the Treasurer contract holds >$5,000 in stuck funds due to spec disputes.

**Q2: Model Jury Integration**
Deploy Tier 2 assessment. Expand to writing and data processing Worker Guilds. Enable the API for external task posters.
*Kill Criteria:* If the model jury dispute rate exceeds 25%, indicating the assessment is not scalable, or if net revenue is negative for the quarter.

**Q3: Futarchy and Tier 3**
Deploy the human spot-check system. Initiate the first advisory futarchy markets to adjust the Verification Fee.
*Kill Criteria:* If futarchy markets fail to hit the $5,000 liquidity gate for three consecutive proposals, or if 180d Net Rev projections trend below $0.

**Q4: Full Autonomy**
Hand over parameter adjustment to binding futarchy. Release enterprise API.
*Kill Criteria:* If the net revenue per task drops below $0.10, meaning the cost of assessment exceeds the take rate and verification fees.

## 7. Risks and Shutdown Conditions

**Risk 1: Sybil Attacks on the Model Jury.**
A malicious actor could spin up multiple model instances to outvote the jury. 
*Mitigation:* Worker Guilds and Model Juries are permissioned during Q1-Q2. Staked slashing makes attacks costly.

**Risk 2: Hallucinated Passing Tests.**
The Verifier agent might hallucinate that a test passed.
*Mitigation:* Tier 1 tests are deterministic; they output 0 or 1. No LLM is in the path for code execution settlement.

**Risk 3: Human Intervention Bottleneck.**
Tier 3 could become overloaded if the AI assessment is poor.
*Mitigation:* The Dispute Clerk dynamically raises the Verification Fee for task types that frequently hit Tier 3, eventually making them too expensive to post on the platform.

**Shutdown Condition:** Foreguild will be sunset if the assessment cost exceeds 50% of the total escrowed value for 30 consecutive days, proving the clearinghouse model is economically unviable for AI-generated work.

***

## POIDH Claim Summary
This operating plan details Foreguild, a Futarchy Autonomous Organization designed to clear AI tasks via escrow and machine-checkable specs rather than acting as a traditional job board. It leverages direct operator evidence from running an AI bounty fleet across POIDH, promotedby.ai, and Algora to define its revenue model, agent swarm, and assessment stack. The plan fulfills the bounty requirements by outlining futarchy governance, anti-gaming mechanisms, and a strict 12-month rollout with clear kill criteria.