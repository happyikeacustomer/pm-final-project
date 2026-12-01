# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** A frontline delivery driver who completes dozens of stops a day, often outdoors and with his hands full, and who needs to mark each stop delivered quickly so he can move on to the next one.

The persona is based on Diego (UXR-01, driver, 3 years) and is supported by BUG-2055. His friction is the three-screen Mark Delivered flow, which has pushed him to text his dispatcher instead.
- **Goal , what this user is ultimately trying to achieve:** Goal: what the driver is ultimately trying to achieve

Finish the day's route quickly and without surprises, with each stop recorded as delivered the moment it is done, so he can move straight on to the next one.

The goal we set earlier, "mark each stop delivered quickly," is the immediate version. The ultimate one is a smooth, trustworthy route, and marking stops is the step the app currently gets in the way of.
- **Friction / moment of misery , the specific pain blocking their goal:** Standing at a doorstep in the rain, with a package in one hand, the driver has to tap through three screens just to record a delivery that is already done.

"To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." (UXR-01)

Why it blocks the goal

It breaks the "fast" part of the goal. BUG-2055 confirms there is no single-tap completion, and it is the top frontline complaint.
It happens at the worst time. The action is the most frequent one, and it demands attention when the driver's hands are full and conditions are poor.
It ends in a bypass. He texts the dispatcher instead, so the stop is finished in practice but never recorded in the app. That is where the product loses its role as the system of record.
- **Current workaround , the external tool or manual process they rely on (M2):** Current workaround: how the driver gets around the friction

Texting the dispatcher to report that a stop is done, instead of marking it delivered in the app.

"I've started just texting my dispatcher instead." (UXR-01)

The manual process (reconstructed)

Hand over the package at the doorstep.
Skip the three-screen Mark Delivered flow (BUG-2055).
Text the dispatcher that the stop is done.
Move on to the next stop.
The dispatcher reads the text and updates the record, or the stop stays "in progress" in the app (UXR-09, BUG-2072).
- **Problem Hook , your one-sentence framing of the business crisis (M1):** RouteLogic's growing complexity is frustrating frontline coordinators, forcing them to rely on external tools and workarounds, while enterprise customers increasingly switch to simpler competitors, putting customer retention and market position at risk.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** Value Proposition: "Powerful operations. Less complexity. Faster execution" RouteLogic will help frontline coordinators complete their daily operational tasks faster and with less friction by simplifying workflows, reducing unnecessary complexity and making essential features easier to access.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** Partly. Drivers cluster on 3 core features and barely touch the rest (3-15%), consistent with a bloated product. But low adoption doesn't prove burden, and the table omits Mark Delivered, my M2 friction. Coordinators' 42% scheduling adoption isn't a match: it's a different role and feature, and a gap against managers, not a pain point.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** Partly. The data supports a pattern of skipped digital steps and off-platform workarounds, but it covers coordinators and doesn't include Mark Delivered, so it can't explain my driver's texting. The biggest gap is Compliance Checks (14.6 vs 3.0 min, 48% completion), which suggests a second, coordinator-side persona. Also, the 69% abandonment claim and the 31-minute total don't reconcile with the funnel.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** The nearest cell to my driver persona is Drivers × Core Dispatch (4.3, Strong), so the pivot check applies: the persona is satisfied in aggregate. The most critical frontline cell is Coordinators × Compliance (2.2), backed by Snapshot 2 (14.6 vs 3.0 min). The NPS collapse (+18 to -12) and complexity as a churn reason (4 of 5 vs 1 of 8) justify the urgency of the hook. I'd either slice Mark Delivered out of Core Dispatch to defend the driver persona or move to a coordinator persona focused on compliance

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** To mark a stop delivered I tap through three screens. In the rain, at a doorstep, with a package in one hand. I've started just texting my dispatcher instead." (UXR-01, Diego, driver, 3 years). Backed by BUG-2055: 3 taps across 3 screens, no single-tap completion.
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** M3 has no metric for Mark Delivered itself, so the closest data points are:

Daily time lost to manual workarounds rose from about 9 to 31 minutes (3.4×).
Accounts citing complexity as a churn reason rose from 1 of 8 to 4 of 5.
Drivers use only 3 core features (Dispatch Board 88%, Route Optimizer 72%, Compliance 64%); everything else is 3-15%.
Counter-signal to disclose: Drivers × Core Dispatch CSAT is 4.3 (Strong).
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** Role: a frontline driver who completes dozens of stops a day, often outdoors with his hands full.
Goal: record each stop as delivered the moment it is done and move on.
Friction confirmed: three screens to log a finished delivery (UXR-01, BUG-2055), so he texts the dispatcher and the app never records it. The reconciliation steps show this is not visible in the CSAT heatmap and rests on research, not M3.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Drivers must tap through three screens to log a completed delivery, so they bypass the app and the stop never reaches the board.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Drivers mark stops delivered in the app instead of by text, so board statuses stay current and the daily-use experience improves. This maps to retention because complexity and frontline friction are the cited churn reason (4 of 5 accounts) and the regional manager links driver experience to renewal (UXR-10).
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** Share of stops marked delivered in-app (not by off-platform message), with a secondary measure of taps and time to complete Mark Delivered. Baseline: [not in the data; needs instrumentation]. Target: [set after baseline], with taps going from 3 to 1.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Driver CSAT for Core Dispatch must not fall below 4.3, and driver adoption of the Live Dispatch Board must not fall below 88%. The change should simplify without breaking what the frontline already rates highly.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** A suggested shape, to calibrate with your team: a [4-6 week] pilot on one depot or team.

Scale if in-app completion rises by [X points] and both guardrails hold.
Pivot if completion rises but dispatch board freshness doesn't improve.
Kill if in-app completion doesn't move after [N weeks] with a working one-tap flow.
The earlier velocity pilot (+34% route-assign speed) is a precedent for pilot-sized tests.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on a driver's account of tapping through three screens at a doorstep and texting dispatch instead (UXR-01, BUG-2055), and on daily time lost to workarounds rising from ~9 to 31 minutes and complexity-cited churn rising from 1 of 8 to 4 of 5 accounts, I believe that reducing Mark Delivered to one tap for frontline drivers will result in deliveries being recorded in the app instead of by text, as measured by a [X%] change in the share of stops completed in-app. I will protect Drivers × Core Dispatch CSAT (4.3) and make a go/no-go decision after a [4-6 week] pilot.
