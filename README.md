# IAM Permissions Explorer

Product design assignment by Bhumika Sharma: a view to identify and fix excessive or unused IAM permissions.

**Figma file:** [IAM Permissions Explorer](https://www.figma.com/design/Qvc2ikmaL72SW5tFKMHc2O/IAM-Permissions-Explorer)

Contents: [Problem statement](#problem-statement) · [User persona](#user-persona) · [Wireframes](#wireframes) · [Write-up](#features-prioritisation-and-metrics) · [Development action items](#bonus-development-action-items)

## Problem statement

Cloud permissions are easy to grant and risky to remove. Teams give broad access to unblock work, and it stays long after the need has passed. Each unused permission widens the damage a leaked credential or a mistake can cause. Finding unused access is only half the job: people hold back from removing it because they fear breaking production.

**How might we help a security engineer find the riskiest excess access and remove it with confidence?**

## User persona

**Priya, Cloud Security Engineer** (assumed persona, to be validated through interviews). She looks after access across about 12 AWS accounts and shares ownership of fixes with engineering teams.

- **Goals:** reduce risk, pass access reviews, and avoid causing outages.
- **Pain points:** long finding lists with no priority, raw JSON policies, unclear owners, and no way to know what a removal will break.
- **Needs:** a ranked worklist, evidence for each recommendation, owner sign-off and an undo.
- **Secondary user:** the service owner, a developer lead who approves changes and wants a short, plain summary.

## Wireframes

The three screens follow one task: find, understand, then fix safely. All data is sample data, and each screen carries numbered design notes. Screen 3 shows the full vision, including P1 items.

### 1. Overview: Where should I start?

![Overview](1-overview.svg)

### 2. Identity detail: What can I remove, and why?

![Identity detail](2-identity-detail.svg)

### 3. Test and roll out: Will this break anything?

![Test and roll out](3-test-and-rollout.svg)

## Features, prioritisation and metrics

The core idea is to make removal safe, not just to list what is unused. AWS IAM Access Analyzer already [reports unused access and can recommend policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-findings-remediate.html). This design focuses on the decision and rollout around those findings.

| Priority | Feature | Why here |
| --- | --- | --- |
| P0 | Worklist ranked by risk, with owner | Tells the user where to start |
| P0 | Used, unused and can't verify breakdown | Builds trust in the evidence |
| P0 | Recommended policy as an editable diff | Turns a finding into a fix |
| P0 | Test against past activity, save old version, roll back | Removes the main reason people don't act |
| P1 | Owner approval and 7-day watch period | Needs notifications and live evaluation |
| P1 | Terraform pull request, exceptions with expiry | Makes fixes last in real team workflows |
| P2 | Bulk fixes, auto-expiring access, other clouds | Scale only after single fixes prove safe |

**Prioritisation logic:** P0 completes one safe fix from start to finish. In the first release, the user applies one change at a time, only after the test. Auto-remediation waits until rollback rates show the recommendations can be trusted.

**Original idea: "Can't verify" is its own state.** Last-accessed data has gaps. For example, AWS [does not track iam:PassRole there](https://docs.aws.amazon.com/en_us/IAM/latest/UserGuide/access_policies_last-accessed.html), and action-level data excludes data events. Showing these as unused could break a service, so the user decides, with Keep as the default.

**Success metrics** (proposed targets, to be reset against a baseline)

| Metric | Target in first 90 days |
| --- | --- |
| North star: unused high-risk permissions | Down 50% |
| Median time from finding to fix | Under 7 days |
| High-risk findings fixed or given an exception within 30 days | At least 60% |
| Guardrail: changes rolled back for broken access | Under 2% |

**Key risks:** rare jobs, such as quarterly or disaster recovery tasks, may look unused. Exceptions, owner review and rollback reduce this risk but do not remove it.

## Bonus: development action items

| # | Action item | Question to discuss | Priority |
| --- | --- | --- | --- |
| 1 | Collect policies, last-accessed data and CloudTrail logs across accounts | How fresh must data be, and what do storage and queries cost? | P0 |
| 2 | Calculate effective permissions | How do we include SCPs, permissions boundaries, resource and session policies? | P0 |
| 3 | Detect coverage gaps | Which services and actions go into "can't verify"? | P0 |
| 4 | Define risk and confidence rules | Which actions are high-risk? What exactly qualifies as "Safe"? | P0 |
| 5 | Build the replay engine | Can logs give enough context to evaluate resources and conditions? | P0 |
| 6 | Apply and roll back changes | How do we version inline and managed policies and handle shared ones? | P0 |
| 7 | Secure the tool itself | Can we keep read and write roles separate, with a full audit log? | P0 |
| 8 | Evaluate live calls during the watch period | What delay is acceptable, since this only observes and does not block? | P1 |
| 9 | Integrate Terraform | How do we map a role to its code and detect drift? | P1 |
| 10 | Instrument success metrics | Which events do we log, and how do we link a rollback to a change? | P0 |

**Suggested first step:** a two-week spike on items 2, 3 and 5. They decide whether the "Safe" label can be trusted.
