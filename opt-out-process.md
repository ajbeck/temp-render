# Opt Out Process — Agent Guide

> **Source:** "Opt Out - To Be - 100% automated using Generative AI / Natural Language Processing (NLP) for understanding requests and Robotic Process Automation (RPA bots) / standard API calls for executing system actions"

This guide describes the fully automated opt-out process for pension scheme members. An agent follows this process end-to-end without human intervention, using NLP to understand requests and RPA/API calls to execute system actions.

---

## Swim Lanes (Actors)

| Lane | Actor                                     | Role                                                                   |
| ---- | ----------------------------------------- | ---------------------------------------------------------------------- |
| 0    | Member                                    | The pension scheme member initiating the opt-out                       |
| 1    | AI                                        | NLP triage, sentiment analysis, eligibility checks, decision logic     |
| 2    | Keystone                                  | CRM system — member records, status updates, opt-out period tracking |
| 3    | Customer service / Senior reviewer / SPMT | Human escalation path, extension request reviews, approvals            |
| 4    | Employer                                  | Receives notification of opt-out, handles payroll changes              |

**Technology annotations on the diagram:**

- AI lane: "NLP models / Sentiment Analysis" (for triage and frustration detection)
- Keystone lane: "Standard API calls or RPA bots" (for CRM operations)
- AI lane: "Standard API calls or RPA bots" (for member detail lookups)
- CS lane: "Workflow case management" (for extension reviews)

---

## Process Overview

```
Start → Initiate request → Triage → Frustration check → Vulnerability check
  → Status check → Opt-out period check → Extension eligibility → Review
  → Honor opt-out? → Execute → Confirm → End
```

---

## Channel Handling

The member can initiate an opt-out via four channels (per the source diagram). The process flow is **identical** regardless of channel — the diagram does not branch on input source.

> **Note:** The tables below are **recommended** handling per channel. The source diagram does not specify channel-specific behaviour — it only names the four channels. These recommendations need to be validated with the process owner.

### Intake Parsing

| Channel             | Input Format                          | How to Extract Request                                                                                                  |
| ------------------- | ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Phone**           | Live call or voicemail transcription  | Speech-to-text transcript → NLP classification on transcript text                                                     |
| **Email**           | Unstructured email body + attachments | NLP classification on email body. Check attachments for opt-out forms.                                                  |
| **Contact-us form** | Semi-structured form fields           | Map form fields directly (intent may be pre-selected). Still run NLP to confirm intent.                                 |
| **Via employer**    | Forwarded request (email or form)     | Extract the original member request from the employer's forwarding. Identify the member from employer-provided details. |

### Sentiment Detection by Channel

| Channel             | Frustration Signals                                                                                                  |
| ------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Phone**           | Raised voice (if audio analysis available), repeated interruptions, explicit statements of frustration in transcript |
| **Email**           | Aggressive language, caps lock, exclamation marks, threats, repeated follow-up emails                                |
| **Contact-us form** | Terse or hostile free-text fields, repeated submissions                                                              |
| **Via employer**    | Employer notes indicating member distress, escalation language from employer                                         |

### Response Channel Matching

Responses should match the inbound channel unless the process requires a specific medium (e.g., formal confirmation letter).

| Inbound Channel     | Default Response Channel                   | Notes                                                                   |
| ------------------- | ------------------------------------------ | ----------------------------------------------------------------------- |
| **Phone**           | Verbal (if live) + follow-up email         | Always send written confirmation regardless                             |
| **Email**           | Email                                      | Reply to the original thread where possible                             |
| **Contact-us form** | Email to registered address                | Form responses go to the member's email on file                         |
| **Via employer**    | Email to member + notification to employer | Member gets direct communication; employer gets a separate notification |

---

## Detailed Flow

### Stage 1: Intake & Triage

**Lane: Member → AI**

```
[Start] → [Initiate opt-out request] → [Triage request]
```

1. **Start** — Process is triggered
2. **Initiate opt-out request** (Member lane) — Member contacts via phone, email, contact-us form, or via employer
3. **Triage request** (AI lane) — NLP classifies the incoming request as an opt-out

---

### Stage 2: Sentiment & Safety Checks

**Lane: AI**

```
[Triage request] → <If member frustrated?> → [Check member details] → <Is member vulnerable?>
```

#### Decision 1: If member frustrated?

The AI runs **sentiment analysis** on the member's communication.

| Outcome                 | Action                                                                                              |
| ----------------------- | --------------------------------------------------------------------------------------------------- |
| **Yes** (frustrated)    | → **Route to Agent** (AI lane) → **CSA receives the call** (CS lane) → End (human handles it) |
| **No** (not frustrated) | → Continue to **Check member details**                                                            |

#### Check member details

**Lane: AI**

The system retrieves the member's details from the CRM. This produces:

- **Member details return** (Keystone lane) — CRM responds with member data

#### Decision 2: Is member vulnerable?

| Outcome                 | Action                                                                          |
| ----------------------- | ------------------------------------------------------------------------------- |
| **Yes** (vulnerable)    | → **Route to Agent** → **CSA receives the call** → End (human handles it) |
| **No** (not vulnerable) | → Continue to **Status active?**                                              |

---

### Stage 3: Eligibility Validation

**Lane: AI → Keystone**

```
<Status active?> → <Within opt-out period?> → <Eligible for extensions?> → <Review required?>
```

#### Decision 3: Status active?

This is a **three-way gate** — the member's current membership status determines the path:

| Outcome           | Action                                                                                                               |
| ----------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Yes** (active)  | → Continue to **Within opt-out period?**                                                                           |
| **No (Ignition)** | → Notify member: "Wait for enrolment / Contact Employer" (Member lane) → End                                     |
| **No (Ceased)**   | → **Ceased membership process** (sub-process) → Member receives "ceased membership outcome" notification → End |

> **Note:** "Ignition" appears to be a pre-enrolment or pending status where the member isn't yet fully active in the scheme.

#### Decision 4: Within opt-out period?

| Outcome                 | Action                                                                               |
| ----------------------- | ------------------------------------------------------------------------------------ |
| **Yes** (within period) | → Continue to **Eligible for extensions?**                                         |
| **No** (outside period) | → Notify member: "Outside opt-out period / contact employer" (Member lane) → End |

#### Decision 5: Eligible for extensions?

| Outcome               | Action                               |
| --------------------- | ------------------------------------ |
| **Yes** (eligible)    | → Continue to **Review required?** |
| **No** (not eligible) | → Continue to **Honor opt-out?**   |

#### Decision 6: Review required?

| Outcome | Action                                                                                |
| ------- | ------------------------------------------------------------------------------------- |
| **Yes** | → **Review extension request** (CS/Senior reviewer lane) → **Approved?** decision |
| **No**  | → **Opt out period updated in CRM** (Keystone lane) → End                         |

#### Decision 7: Approved? (extension review)

**Lane: Customer service / Senior reviewer / SPMT**

| Outcome            | Action                                                        |
| ------------------ | ------------------------------------------------------------- |
| **Yes** (approved) | → **Opt out period updated in CRM** (Keystone lane) → End |
| **No** (denied)    | → End                                                       |

---

### Stage 4: Opt-Out Decision & Execution

**Lane: AI → Keystone → Employer**

#### Decision 8: Honor opt-out?

This is the final gate — should the system actually process the opt-out?

| Outcome | Action                                                               |
| ------- | -------------------------------------------------------------------- |
| **Yes** | → Execute opt-out (see below)                                      |
| **No**  | → Notify member: "Opt-out cannot be honored" (Member lane) → End |

#### Execution sequence (happy path):

```
[Honor opt-out? = Yes]
  → [Confirm membership status updated to Opt out] (AI lane)
  → [Update member record in CRM] (Keystone lane)
  → [Notify employer of change] (parallel)
  → [Receive notification of opt-out / handle payroll changes] (Employer lane)
  → [Update member record with payroll changes] (external)
  → [Send confirmation (email or letter, upload to member app)]
  → [Receive email confirmation of opt-out] (Member lane)
  → End
```

**Steps in detail:**

1. **Confirm membership status updated to Opt out** (AI lane) — AI confirms the status change
2. **Update member record in CRM** (Keystone lane) — RPA/API updates the member's record
3. **Notify employer of change** — Employer is notified of the membership change
4. **Receive notification of opt-out / handle payroll changes** (Employer lane) — Employer adjusts payroll
5. **Update member record with payroll changes** — Payroll changes reflected back
6. **Send confirmation** — Email or letter sent to member, uploaded to member app
7. **Receive email confirmation of opt-out** (Member lane) — Member gets final confirmation

---

## Correction: "Initiated" notification timing

The source JSON shows that "Receives verbal or email notification: your opt-out has been initiated" (`C3DKTIsZQGut`) is connected from "Confirm membership status updated to Opt out" (`s7sKiZADvGVw`) — meaning it is sent **during execution, after the status is confirmed**, not early in the process as an acknowledgement.

This notification is part of the execution sequence, sent in parallel with or after "Confirm membership status updated to Opt out" (step 1 of execution).

---

## End States

The process has multiple terminal points depending on the path taken:

| End Condition                         | Final Member Communication                  |
| ------------------------------------- | ------------------------------------------- |
| Member frustrated → routed to agent | CSA handles directly                        |
| Member vulnerable → routed to agent | CSA handles directly                        |
| Status = Ignition (not yet active)    | "Wait for enrolment / Contact Employer"     |
| Status = Ceased                       | Ceased membership outcome notification      |
| Outside opt-out period                | "Outside opt-out period / contact employer" |
| Extension denied                      | End (no further notification specified)     |
| Opt-out not honored                   | "Opt-out cannot be honored"                 |
| **Opt-out processed (happy path)**    | **Email confirmation of opt-out**           |

---

## Possible Extensions (noted on diagram)

The diagram includes a note listing additional scenarios that could be handled:

- Missing signature
- No statutory wording
- No copy of the statutory request
- Opt out request via email / Post from member or Employer
- Received opt-out form from another pension arrangement

---

## Technology Stack

| Component                    | Technology                                    |
| ---------------------------- | --------------------------------------------- |
| Request understanding        | Generative AI / NLP models                    |
| Sentiment analysis           | NLP sentiment analysis                        |
| Member data lookups          | Standard API calls or RPA bots (Keystone CRM) |
| CRM updates                  | Standard API calls or RPA bots (Keystone)     |
| Case management (extensions) | Workflow case management                      |
| Member notifications         | Email, letter, member app upload              |

---

## Next Steps

- [ ] Define the specific NLP model / prompt for triage classification
- [ ] Define vulnerability detection criteria (what signals vulnerability?)
- [ ] Clarify "Ignition" status — what triggers it and what "wait for enrolment" means exactly
- [ ] Define opt-out period rules (how is the window calculated?)
- [ ] Define extension eligibility criteria
- [ ] Document the "Ceased membership" sub-process (it's a separate diagram page)
- [ ] Specify the exact API calls to Keystone for each CRM operation
- [ ] Define the confirmation email/letter templates
- [ ] Clarify what "Honor opt-out? = No" means — under what circumstances would the system decline after passing all earlier checks?
