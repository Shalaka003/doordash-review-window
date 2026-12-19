# Review window · DoorDash

**Wait for the last review before judging the queue.** Fraud operations can compare Dasher review cohorts at equal ages so a fast queue does not obscure unresolved cases.

[Open the interactive concept](https://shalaka003.github.io/doordash-review-window/) · [One-page proposal](brief.pdf) · [Product reference](https://help.doordash.com/s/community-guidelines)

![Interactive preview of Review window](preview.png)

## Try both paths

Start in **Dasher reviews · Shadow analysis**. These examples use simulated records.

| Choose | Expected behavior |
| --- | --- |
| Inspect early cohort | Outcomes are still arriving. Keep the existing review process and set a follow-up date. |
| Audit mature cases | Sample the resolved cases for incorrect holds and losses before proposing any change to live reviews. |

Open **Explore the model** to inspect the underlying scenarios. You can change inputs and replay the decision without affecting a real account.

## Design rationale

The baseline clears 70 of 100 reviews. A lower cleared share can reflect different case mix or missed issues outside the queue. I’d sample unflagged cases independently and compare matched markets and tenure. No account action follows from this sample.

## Pilot and rollback

**Primary measure** · Time held per legitimate reviewed Dasher

Allow 30 days for outcomes. Report cleared reviews per 1,000 active Dashers alongside confirmed loss per delivery and appeal delay. Stop if legitimate interruptions rise or late appeals reverse the finding. Operations keeps human review throughout.

## Run locally

Download the repository and open `index.html` in a browser. The preview and `sandbox.html` work without dependencies, accounts, API keys or a build step. Open the proposal from the preview to inspect the experiment design. Reload to reset local state.

## Scope

Independent product exploration by [Shalaka Deshpande](https://github.com/Shalaka003). The examples illustrate a hypothesis. They do not report company performance or imply an affiliation with DoorDash. No production connections, transactions or live writes.
