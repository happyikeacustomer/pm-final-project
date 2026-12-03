# RouteLogic One-Tap Mark Delivered — GTM Launch Plan

**Scenario:** Existing B2B product feature  
**Goal:** Engagement · **Launch tier:** M (Targeted) · **Status:** Pilot-ready, subject to owner assignment and analytics instrumentation  
**Feeds:** Final GTM launch presentation

---

## 1 · Feature & goal

| | |
|---|---|
| **Feature** | **One-Tap Mark Delivered:** A mobile-first feature that lets frontline delivery drivers mark an active delivery complete with one tap, receive immediate confirmation, and update dispatch status without navigating the existing three-screen flow. |
| **Goal** | **Engagement.** Increase adoption and use of One-Tap Mark Delivered among existing RouteLogic frontline drivers, shifting completed-stop reporting from off-platform messages to direct in-app completion. |

**Why this goal:** This is an improvement to an existing product and user base, not a new-market awareness campaign. The problem is behavioural: drivers currently face a three-screen completion flow and may text dispatch instead. The launch should therefore drive feature use and a measurable increase in the share of completed stops recorded in-app.

The launch must also protect the existing experience:
- Driver Core Dispatch CSAT: **at least 4.3**
- Live Dispatch Board adoption: **at least 88%**

## 2 · Target audience

**Primary**

**Frontline delivery drivers in the three pilot customer accounts**, especially drivers who:
- Complete dozens of delivery stops each day.
- Work outdoors and may have a package in one hand.
- Currently use the three-screen Mark Delivered workflow.
- Sometimes text dispatchers rather than recording completed deliveries in the app.
- Need a fast, reliable way to complete a stop and move to the next one.

**Persona anchor — Diego, frontline delivery driver**

Diego's goal is to finish his route without unnecessary delays and record each stop as delivered as soon as it is complete. His moment of misery is standing at a customer's doorstep, often in the rain and with a package in one hand, while navigating three screens to mark the delivery complete.

**Secondary operational audience**

Fleet managers, dispatch coordinators and the Customer Success teams supporting the three pilot accounts. They need accurate, timely delivery statuses and must help enable driver adoption; they are not the primary feature user.

## 3 · Launch tier

> **Tier: M (targeted).** Run a four-week pilot across three selected customer accounts, focused on frontline drivers and the delivery-completion workflow.

This tier is proportionate to the current reach and evidence. A targeted pilot provides enough exposure to test whether the one-tap flow changes driver behaviour, collect feedback and validate operational guardrails before a wider rollout. A multi-channel L launch or full-scale XL campaign would be premature before the pilot demonstrates measurable value.

**Why not simply ship it?** Treat this as a targeted pilot launch, not an unannounced release. Customer Success must brief the pilot accounts, drivers need a short walkthrough and feedback route, and the team must monitor adoption and guardrails throughout the pilot. Broader GA availability is conditional on the pilot review.

## 4 · Channels

The plan uses three **owned** channels because the initial audience is a defined group of existing customer users. No earned or paid channel is proposed for this pilot.

- **OWNED — In-app communication.** Place an announcement and contextual prompt on the driver's active delivery screen. This reaches drivers inside the workflow where they complete stops and can prompt immediate use of the feature.
- **OWNED — Customer Success-led onboarding and demonstrations.** Run short walkthroughs for drivers in the three pilot accounts. Demonstrate the one-tap action and immediate confirmation, and provide a route for questions and feedback.
- **OWNED — Targeted customer email.** Send launch information to fleet managers and dispatch coordinators at the pilot accounts. Explain the reduced driver friction, improved in-app completion recording and operational visibility.

**Channel rationale:** All three channels are directly accessible to the existing pilot audience or the people responsible for enabling them. Earned and paid channels are intentionally out of scope for this controlled pilot; they would add reach beyond the audience needed to validate the feature.

## 5 · Enablement & assets

Prepare the following before the pilot begins:

- **One-page feature guide:** How to use One-Tap Mark Delivered.
- **60-second demo video:** Show the previous three-screen process beside the new one-tap completion flow.
- **Driver quick-start guide:** Simple, visual instructions that can be used in the field.
- **Customer Success enablement deck:** Talking points, FAQs, pilot instructions and rollout checklist.
- **Pilot measurement tracker:** In-app delivery completion rate, Driver Core Dispatch CSAT and Live Dispatch Board adoption.

**Core message**

> “One tap. One completed delivery. No unnecessary navigation.”

**Internal enablement:** Brief Customer Success and Support on the feature behaviour, expected status updates, common questions, feedback escalation and known pilot limitations. Ensure the team can explain that the feature is intended to simplify completion without changing the broader dispatch workflow.

## 6 · Ownership & budget

| Owner | Accountability |
|---|---|
| **Senior Product Manager (named individual to be confirmed)** | Own scope, priorities, launch coordination, success metrics, pilot review and scale/iterate/pause decision. |
| **Engineer 1 (named individual to be confirmed)** | Lead implementation of One-Tap Mark Delivered and delivery-status logic. |
| **Engineer 2 (named individual to be confirmed)** | Own testing and reliability, including duplicate-tap prevention, completion timestamps, error handling and QA. |
| **Product Designer (named individual to be confirmed)** | Own the mobile-first experience, UI consistency, driver quick-start guide and demo visuals. |
| **Customer Success Lead (named individual to be confirmed)** | Coordinate rollout across the three pilot accounts, onboard drivers, brief account contacts and collect feedback. |
| **Senior Product Manager + Customer Success Lead** | Monitor the in-app completion metric and the CSAT and dispatch-adoption guardrails. |

**Budget and resource plan**

The pilot is expected to use existing internal capacity: two engineers, one designer and one Customer Success lead. No additional engineering budget or external API integration is currently planned.

**Gaps and dependencies to resolve before sign-off**
- Confirm whether dedicated analytics support is needed to instrument and report in-app delivery completion accurately.
- Confirm design capacity for the demo video and training materials.
- Reserve sufficient Customer Success time for onboarding and feedback collection across all three accounts.
- Confirm whether driver-facing materials require translation for any pilot account.
- Assign actual individual names to each accountable role before the launch plan is approved.

**Budget decision:** Prioritise existing team capacity and internal tools. Do not commit to paid integrations, new software purchases or additional feature scope until the four-week pilot demonstrates measurable value.

## 7 · Timeline

- **Phase 1 — Beta pilot (Weeks 1–4)**
  - Finalise and QA One-Tap Mark Delivered.
  - Confirm analytics instrumentation and capture the pre-pilot baseline.
  - Launch with the three selected customer accounts.
  - Provide driver onboarding and quick-start materials.
  - Monitor in-app delivery completion and collect driver and dispatcher feedback.
  - Track Driver Core Dispatch CSAT (**≥4.3**) and Live Dispatch Board adoption (**≥88%**).

- **Phase 2 — GA launch decision and rollout (Weeks 5–8)**
  - Review pilot results against the primary metric and both guardrails.
  - Resolve critical usability or reliability issues.
  - Refine the experience using driver and dispatcher feedback.
  - Prepare customer-facing launch communication and Customer Success enablement.
  - Release to the broader customer base only if the pilot meets the agreed success criteria.

- **Phase 3 — Post-launch**
  - Monitor feature adoption and in-app completion rates.
  - Continue tracking customer satisfaction and operational guardrails.
  - Collect ongoing feedback from drivers and dispatchers.
  - Prioritise further improvements based on measurable customer value.

## 8 · Success metrics

- **Primary — In-app Delivery Completion Rate:** Increase the percentage of completed delivery stops recorded directly in RouteLogic rather than reported through external messages. Establish a pre-pilot baseline and measure change throughout the four-week pilot. The baseline and numeric improvement target must be agreed once instrumentation is confirmed.
- **Guardrail — Driver Core Dispatch CSAT:** Maintain a score of **at least 4.3**, ensuring the simplified workflow does not reduce driver satisfaction.
- **Guardrail — Live Dispatch Board adoption:** Maintain adoption at **88% or higher**, preserving dispatch teams' use of the platform to monitor delivery progress.

**Bad signals to watch for**
- In-app delivery completion remains unchanged or declines against the pre-pilot baseline: drivers may still be relying on off-platform messages.
- Driver Core Dispatch CSAT falls below **4.3**: the change may be introducing friction or reducing driver satisfaction.
- Live Dispatch Board adoption falls below **88%**: dispatch visibility or workflow adoption may be deteriorating.
- Duplicate or incorrectly associated completion events occur: the workflow has a reliability issue that must be resolved before scaling.
- Feature usage rises but the share of completed stops recorded in-app does not: clicks or feature opens are not translating into the intended behaviour change.

**Most likely post-launch decision**

- **Double down / expand** if in-app completion improves across the three pilot accounts and both guardrails remain healthy. Expand to additional customer accounts.
- **Iterate** if drivers try the feature but the in-app completion rate does not improve sufficiently, or feedback identifies usability or workflow reliability issues. Fix the issue and re-test before expansion.
- **Pause / deprioritise expansion** if CSAT falls below 4.3, Live Dispatch Board adoption falls below 88%, or duplicate/incorrect completion events occur. Resolve the underlying issue before scaling.

The decision must be based on the change in in-app completion and the guardrails—not feature usage alone.

---

## Launch-readiness summary

The plan is appropriately sized as a **targeted M-tier pilot** for an existing user base. The goal is engagement, the primary audience is the frontline driver persona, and the three owned channels reach the pilot users and their operational enablers directly. The key sign-off conditions are to confirm individual owners, analytics instrumentation and baseline measurement, Customer Success capacity, and any translation or production costs before the pilot starts.
