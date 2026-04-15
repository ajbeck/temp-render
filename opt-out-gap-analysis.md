# Opt Out Process — Gap Analysis

What's missing from `opt-out-process.md` and `opt-out-flowchart.md` to make this a truly executable guide for an agent or a human.

Organised by severity: **Critical** (agent cannot execute without this), **Important** (agent will produce inconsistent results), **Nice to have** (improves quality but won't block execution).

---

## Critical — Agent Cannot Execute Without These

### 1. Data model: What fields exist and what values they take

The guide references data ("member status", "opt-out period", "vulnerability") but never defines the schema. An agent needs to know what it's working with.

**What's missing:**

- What fields come back from "Check member details" / "Member details return"? At minimum we need:
  - `membershipStatus` — what are the valid values? We know "active", "ignition", and "ceased" from the diagram but are there others?
  - `optOutPeriodStart` / `optOutPeriodEnd` — are these dates? How is the window calculated? Is it from enrolment date, from auto-enrolment date, from a contribution date?
  - `vulnerabilityFlag` — is this a boolean already stored in Keystone, or does the agent need to assess vulnerability from the conversation?
  - `employerName` / `employerId` — needed for the employer notification step
  - `schemeId` / `schemeName` — is this single-scheme or does the member have multiple?
  - `contactEmail` / `contactPhone` — for response routing
  - `channel` — how the request came in (phone/email/form/employer)
- What does "Member details return" actually look like? JSON? A Keystone screen? A structured API response?

**Impact if missing:** The agent won't know what fields to check at each decision point. It will make assumptions that may be wrong.

---

### 2. Decision criteria: How each gate is evaluated

Every decision diamond says _what_ it checks but not _how_. An agent needs explicit, unambiguous rules.

| Decision                     | What we know                             | What's missing                                                                                                                                                                                                                                                                          |
| ---------------------------- | ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **If member frustrated?**    | Sentiment analysis is used               | What threshold? What model? Is it a score (e.g., >0.7 = frustrated) or a classification (positive/negative/neutral)? What if borderline?                                                                                                                                                |
| **Is member vulnerable?**    | It's checked                             | How? Is vulnerability a flag already stored in Keystone? Or is it assessed from the conversation? What definition of "vulnerable" is used? What are the specific criteria?                                                                                                              |
| **Status active?**           | Three outcomes: active, ignition, ceased | What are the exact Keystone status values that map to each? Are there other statuses (e.g., deferred, transferred-out, suspended) and what happens with those?                                                                                                                          |
| **Within opt-out period?**   | Yes/No                                   | What's the calculation? Is it 30 days from enrolment? From a specific date on the record? Is it calendar days or business days? What date is compared against — request date, or processing date?                                                                                     |
| **Eligible for extensions?** | Yes/No                                   | What criteria determine eligibility? Is it regulatory, discretionary, or both? What are the specific conditions?                                                                                                                                                                        |
| **Review required?**         | Yes/No                                   | What triggers this? Is it automatic if an extension was granted? Or is it based on the type of extension?                                                                                                                                                                               |
| **Honor opt-out?**           | Yes/No                                   | This is the biggest gap. The member has already passed all prior checks. Under what circumstances would the system still decline? Is this a document validation step (e.g., missing signature, no statutory wording — the "Possible Extensions" list)? Or is it a final sanity check? |

**Impact if missing:** The agent will either guess, hallucinate criteria, or stall at every decision point asking for clarification.

---

### 3. Tool/API bindings: What to call and how

Every process step says what action happens but not how to perform it. An agent needs:

| Step                                             | What we know            | What's missing                                                                                  |
| ------------------------------------------------ | ----------------------- | ----------------------------------------------------------------------------------------------- |
| **Check member details**                         | Queries Keystone        | API endpoint? Search by what — NINO, member ID, name + DOB? Authentication?                   |
| **Member details return**                        | Data comes back         | Response schema (see point 1)                                                                   |
| **Opt out period updated in CRM**                | Keystone is updated     | What API call? What fields are being changed? What's the payload?                               |
| **Confirm membership status updated to Opt out** | Status changes          | What API call changes the status? Is it a single field update or a multi-step process?          |
| **Update member record in CRM**                  | Record updated          | Same question — is this the same call as the status change or a separate one?                 |
| **Notify employer of change**                    | Employer gets notified  | Via what mechanism? Email? Employer portal notification? API call to employer system?           |
| **Send confirmation**                            | Email/letter/app        | Email template? Letter template? What triggers the app upload? Are these three separate calls?  |
| **Route to Agent**                               | Handoff to human        | What system is used for the handoff? What case record is created? What information is included? |
| **Review extension request**                     | Goes to senior reviewer | Via workflow case management — but which system? How is the case created? What's the SLA?     |

**Impact if missing:** An agent literally cannot perform any action. This is the difference between a process description and an executable runbook.

---

### 4. Identity verification: How do we know who the member is?

The process jumps straight from "Initiate opt-out request" to "Triage request" with no identity verification step. Every other process in the JSON (opt-in, transfer-in, general enquiry) includes member identification.

**What's missing:**

- How is the member identified? What identifiers are used?
- Is identity verification required before proceeding?
- Does the channel affect the verification method?
- What happens if the member can't be identified?

**Impact if missing:** Without identity verification rules, the agent has no guidance on how to confirm it's acting on the right member's record.

> **Source evidence:** The opt-in process (JSON page 0) has a "Check if Request is error" step and an "Email member to confirm if error" step — suggesting verification is a concern across processes. The opt-out process has no equivalent.

---

### 5. Authorisation: Who is allowed to request an opt-out?

The process accepts requests "via employer" as one of the channels. But:

- Can an employer opt out a member on their behalf? Or only relay the member's own request?
- Can a third party (power of attorney, spouse) make the request?
- If the request comes via email, how do we verify it's actually from the member and not someone else?

**Impact if missing:** Without authorisation rules, the agent has no guidance on whether to accept or reject third-party requests.

---

## Important — Agent Will Produce Inconsistent Results

### 6. Error handling and retry logic

What happens when things go wrong:

- Keystone API is unreachable — retry? Queue for later? Escalate?
- Member not found in CRM — ask for more details? Escalate?
- CRM update fails — roll back? Retry? Notify someone?
- Email send fails — retry? Use alternate channel?
- Employer notification fails — does this block the process?

Without this, the agent either crashes on errors or silently continues past failures.

---

### 7. Timing and SLAs

- How quickly should the agent respond to the initial request? (Same day? Within 1 hour?)
- What's the SLA for the full process end-to-end?
- How long does the extension review step take? Is the member notified it's pending?
- The "Initiated confirmation" is sent early — how early? Immediately on receipt? After triage?
- Is there a timeout? If the extension review doesn't complete in X days, what happens?

The transfer-in process in the JSON explicitly sets SLAs on cases and sub-tasks. The opt-out process has no equivalent.

---

### 8. Escalation handoff protocol

"Route to Agent" appears twice but the handoff is undefined:

- What information must be included in the case record? (Member details, conversation history, reason for escalation, what stage the process reached)
- Is the escalation synchronous (agent waits for human) or asynchronous (case created, process terminates)?
- Can the human agent resume the automated process, or do they start fresh?
- Is there a different escalation path for frustration vs. vulnerability? (The diagram routes both to "CSA receives the call" but the handling may differ)

---

### 9. Audit and logging requirements

No mention of what needs to be recorded:

- Should every decision be logged with the reason?
- Is the full conversation/request stored?
- Are there regulatory requirements for record-keeping on opt-outs (auto-enrolment legislation)?
- Who can access the audit trail?

The source data does not specify audit requirements, but this is a question that should be answered.

---

### 10. The "Ceased membership" sub-process

The opt-out flow references a "Ceased membership process" as a sub-process but doesn't define it. The JSON contains a full "Ceased Membership - To be" page (page index 3) with its own swim lanes, decision points, and flows.

**What exists (from the JSON):**

- Swim lanes: Member, AI (contact centre), Keystone, Employer, Customer service Agent
- Key decisions: "Is employee from ISS UK LIMITED?", "Is status ignition?", "Is status Active & outside of opt out period?"
- Includes its own frustration/vulnerability checks
- Generates letters, notifies employers, updates payroll

This either needs to be documented separately with a cross-reference, or inlined.

---

### 11. Related processes and cross-references

The JSON reveals that the opt-out process connects to several other processes:

- **Ceased membership** — directly referenced as a sub-process from the "Status active? = No (ceased)" path
- **Opt-in** — the reverse process. If a member opts out and later wants back in, the opt-in process applies. The opt-in page includes a "12-month rule" (can't opt back in within 12 months of opting out). Our opt-out guide should reference this.
- **Transfer-in** — no direct link but a member doing a transfer-in while also requesting an opt-out would be a conflict scenario

The guide should note these connections so the agent doesn't handle conflicting processes.

---

### 12. Notification templates and tone

The process sends several notifications (per the source diagram labels) but the content/tone is undefined. The "Tone guidance needed" column below captures **open questions**, not recommendations:

| Notification                                | Tone guidance needed                                             |
| ------------------------------------------- | ---------------------------------------------------------------- |
| "Your opt-out has been initiated"           | What tone? What content should be included?                      |
| "Wait for enrolment / Contact Employer"     | What tone? How much detail about why? What are the "next steps"? |
| "Outside opt-out period / contact employer" | What tone? What explanation of the window?                       |
| "Opt-out cannot be honored"                 | What tone? What reasons given? Any alternatives offered?         |
| "Confirmation of opt-out"                   | What tone? What practical information included?                  |
| Employer notification                       | What tone? What information does the employer need?              |

The transfer-in process in the JSON has explicit steps for "Adjust the language / Tone" and "Self correction 'double-check' output" — suggesting tone management is an important concern across all processes.

---

## Nice to Have — Improves Quality

### 13. Confidence scoring and uncertainty handling

The general member enquiry process (JSON page 6) includes explicit "If uncertain?" decision points and "Self correction / Anti-hallucination" steps. The opt-out process should similarly address:

- What if the NLP isn't confident the request is an opt-out? (Threshold for classification confidence)
- What if the sentiment analysis is borderline on frustration?
- Should there be a self-check step before executing the opt-out?

---

### 14. Multi-request handling

What if the member's communication contains multiple requests? ("I want to opt out and also change my address.") Does the agent:

- Process only the opt-out and ignore the rest?
- Process the opt-out and create separate cases for other requests?
- Route to a human because mixed-intent is too complex?

---

### 15. Duplicate/repeat request handling

What if the member has already submitted an opt-out request that's in progress? Or has already been opted out? The process doesn't check for existing cases before starting a new one.

---

### 16. Refund handling

The process has no mention of what happens to any contributions already made. Questions:

- Is there a refund process? If so, is it triggered automatically by the status change, or is it a separate step?
- Does the member need to be informed about refund timelines?
- Is this handled within Keystone or by a separate system?

The source data is silent on this. It may be out of scope for the opt-out process, or it may be an implicit consequence of the CRM status change — but either way it should be explicitly documented.

---

### 17. Regulatory context

The diagram's "Possible Extensions" note references items that suggest regulatory requirements exist:

- "Missing signature"
- "No statutory wording"
- "No copy of the statutory request"

These terms imply there are formal/legal requirements governing opt-out requests, but the source data does not specify what they are. Questions:

- What regulatory framework governs this opt-out process?
- What statutory requirements must an opt-out request meet?
- What record-keeping obligations exist?
- Are there employer obligations that need to be codified in the guide?

---

### 18. Metrics and monitoring

What should be tracked:

- Opt-out rate by employer (compliance monitoring)
- Time to process
- Escalation rate (are too many being routed to humans?)
- Sentiment distribution
- Error/failure rate per step

---

### 19. Process entry conditions: When does this process apply?

The guide has no front gate. An agent needs to know:

- What confirms this is an opt-out request and not a ceased membership request, a transfer, or a general enquiry? The triage step classifies the request, but what distinguishes "opt-out" from "ceased membership"? The JSON has separate processes for each, but the difference is undefined in our guide.
- What if triage classifies the request as something else entirely? The guide starts after triage succeeds — there's no "not an opt-out" path documented.

> **Source evidence:** The ceased membership process (JSON page 3) has its own "Triage Request" step and its own frustration/vulnerability checks. A member saying "I want to leave the pension" could be either opt-out or ceased membership depending on their status. The routing between these two processes is not defined.

---

### 20. The "Possible Extensions" list: Where does it plug into the flow?

The diagram note lists these scenarios:

- Missing signature
- No statutory wording
- No copy of the statutory request
- Opt out request via email / Post from member or Employer
- Received opt-out form from another pension arrangement

These are listed as "Possible Extensions" but they're not wired into any decision point. Questions:

- Are these sub-checks within the "Honor opt-out?" decision?
- Are they pre-conditions checked during triage?
- Are they handled as separate exception flows?
- Which of these would block the opt-out vs. which would trigger a request for more information?

---

### 21. The extension review path: What happens after the period is updated?

When the extension path succeeds (Review required? → Yes → Approved? → Yes → "Opt out period updated in CRM"), the process ends. But this only extends the opt-out _period_ — it doesn't process the actual opt-out.

Questions:

- After the opt-out period is extended, does the member need to re-submit their opt-out request?
- Or does the process loop back to the "Honor opt-out?" decision with the new extended period?
- The same question applies to the "Review required? → No" path — it updates the period and ends. Is the opt-out itself processed, or just the extension?

> **Source evidence:** From the JSON, the connections from "Opt out period updated in CRM" go directly to End — not back into the opt-out execution flow. This suggests the extension is a separate action from the actual opt-out, but this creates an incomplete member journey.

---

### 22. "Initiated confirmation" timing and trigger

The process doc notes a parallel notification: "Receives verbal or email notification: your opt-out has been initiated." But:

- At what point in the flow is this sent? After triage? After passing the frustration check? After all eligibility checks pass?
- Is it sent for every request, or only for requests that will be processed?
- If the member is later told "opt-out cannot be honored," they've already been told it was initiated — how is this contradiction handled?

> **Source evidence:** In the JSON, `C3DKTIsZQGut` ("Receives verbal or email notification: your opt-out has been initiated") is connected from `v3DKJpR8TWRe` which comes from `s7sKiZADvGVw` ("Confirm membership status updated to Opt out"). This means the initiation notification is sent **after** the status has been confirmed as opted out — it's not an early acknowledgement, it's part of the execution sequence.

This changes our understanding. The process doc currently says it's sent "early in the process" — that's wrong. It should be documented as part of Stage 4 execution, sent after the status is confirmed.

---

### 23. Payroll update sequence: Who does what?

The execution sequence includes:

1. "Notify employer of change"
2. "Receive notification of opt-out / handle payroll changes" (Employer lane)
3. "Update member record with payroll changes"

Questions:

- Is step 3 triggered by the employer confirming they've made changes? Or is it the system updating the record based on the notification being sent?
- Is there a dependency — does the agent wait for the employer to act before proceeding to send the member confirmation?
- What if the employer doesn't act? Is there a chaser/follow-up mechanism?
- The source JSON has a separate "Update member record with payroll changes" node (`CJAK.3gVKxZO`) — is this a Keystone update or an employer-side action?

---

### 24. Ambiguity between "Confirm membership status" and "Update member record in CRM"

The execution sequence has two steps that sound similar:

1. "Confirm membership status updated to Opt out" (AI lane)
2. "Update member record in CRM" (Keystone lane)

Questions:

- Is step 1 a read/verification (AI checks the status was changed) and step 2 the actual write?
- Or does step 1 trigger the change and step 2 is a broader record update (beyond just status)?
- Are these one API call or two?

---

### 25. What "Keystone" is and how it's accessed

The guide references "Keystone" throughout as the CRM system, but:

- Is Keystone the product name? (e.g., is it "Keystone CRM" by a specific vendor?)
- How is it accessed — REST API, SOAP, RPA screen interaction, database queries?
- Are there different access methods for reads vs. writes?
- What authentication/authorisation is needed?

> **Source evidence:** The JSON swim lane label is just "Keystone". The annotation says "Standard API calls or RPA bots" — this suggests both options exist but doesn't specify which is used where.

---

### 26. No rollback or compensation flow

The opt-in process (JSON page 0) includes:

- "Reverse the status in CRM"
- "Status will be reversed in CRM"
- A note: "Full API integration where the system 'rolls back' the change automatically if an error is detected."

The opt-out process has no equivalent. Questions:

- If the CRM status is updated to "Opt out" but a later step fails (e.g., employer notification fails, payroll update fails), is the status rolled back?
- If the opt-out is processed but later found to be in error (wrong member, fraudulent request), what's the reversal process?

---

### 27. Employer-specific rules

The ceased membership process (JSON page 3) includes a decision: "Is employee from ISS UK LIMITED?" with different handling.

Questions:

- Are there employer-specific rules that apply to the opt-out process too?
- Are some employers excluded from automated processing?
- Do different employers have different notification methods or requirements?

The source data for the opt-out process doesn't include employer-specific branching, but the existence of it in a related process raises the question.

---

### 28. Member communication preferences

The process sends notifications via email, verbal, and letter. But:

- Does the member have a stored communication preference?
- Is there a hierarchy (e.g., email preferred, letter if no email)?
- Can the member opt out of certain communication channels?
- Is there an accessibility requirement (e.g., large print, alternative formats)?

The source data does not address this.

---

### 29. Case lifecycle: Is there a case record?

The transfer-in process (JSON page 4) creates explicit cases with sub-tasks, SLAs, and status tracking ("Create case and auto assign based on skillset", "Create sub-task / activities under the case", "Close the case").

The opt-out process has no case concept. Questions:

- Is an opt-out request tracked as a case in a case management system?
- If so, when is the case created? What status transitions does it go through?
- If not, how is the request tracked through the process? How does someone know the current state of an in-flight opt-out?

---

### 30. Process version and change control

The guide is derived from a "To Be" diagram — this is a future-state design, not necessarily what's live today.

Questions:

- Is this process currently in production, or is it a target design?
- How will changes to the process be reflected in the guide?
- Who owns the process definition?
- Is there a version number or effective date?

---

## Summary: Priority Order for Resolution

If I were making this guide executable, I'd tackle these in this order:

**Tier 1 — Foundational (blocks everything else):**

1. **Process entry conditions** (#19) — agent needs to know when this process applies vs. another
2. **Data model** (#1) — everything depends on knowing what fields exist
3. **Identity verification** (#4) — must come before any processing
4. **Decision criteria** (#2) — can't route without rules
5. **Authorisation rules** (#5) — who can request

**Tier 2 — Required for execution:**

6. **Tool/API bindings** (#3) — can't act without tools
7. **Keystone access details** (#25) — need to know how to call the CRM
8. **Error handling & rollback** (#6, #26) — what happens when things fail
9. **Escalation protocol** (#8) — the human handoff needs to work
10. **Extension path completeness** (#21) — does the opt-out actually get processed after an extension?
11. **Initiated confirmation timing** (#22) — the process doc currently has this wrong (see source evidence)

**Tier 3 — Required for consistency:**

12. **Case lifecycle** (#29) — how is the request tracked?
13. **Timing and SLAs** (#7) — how fast should each step be?
14. **Notification templates and tone** (#12) — defines what the member sees
15. **Payroll update sequence** (#23) — who does what and in what order?
16. **Execution step ambiguity** (#24) — clarify confirm vs. update
17. **Possible Extensions integration** (#20) — wire the edge cases into the flow
18. **Audit and logging** (#9) — what needs to be recorded?

**Tier 4 — Required for completeness:**

19. **Ceased membership sub-process** (#10) — document the sub-process
20. **Related process cross-references** (#11) — prevent conflicts
21. **Confidence and uncertainty handling** (#13) — borderline cases
22. **Multi-request handling** (#14) — mixed-intent messages
23. **Duplicate request handling** (#15) — in-flight or already processed
24. **Refund handling** (#16) — what happens to contributions
25. **Regulatory context** (#17) — legal framework
26. **Employer-specific rules** (#27) — do any employers need special handling?
27. **Member communication preferences** (#28) — channel/format preferences

**Tier 5 — Operational maturity:**

28. **Metrics and monitoring** (#18) — what to track
29. **Process version and change control** (#30) — how the guide stays current

---

## Cross-Reference: Patterns from Other Processes

The JSON contains 6 other process pages. Several patterns appear consistently and are missing from our opt-out guide:

| Pattern                                                   | Where it appears                                      | Status in our guide                         |
| --------------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------- |
| Frustration → Route to Agent                            | Opt-in, Opt-out, Ceased, Transfer-in, General enquiry | Included                                    |
| Vulnerability → Route to Agent                          | Opt-out, Ceased, Transfer-in                          | Included                                    |
| Sentiment analysis as first gate after triage             | Opt-in, Opt-out, Ceased, Transfer-in, General enquiry | Included                                    |
| "Check if request is error" / self-correction             | Opt-in                                                | Missing                                     |
| Knowledge Hub / Knowledge Retrieval for answering queries | Transfer-in, General enquiry                          | Not applicable but good pattern             |
| Tone adjustment + self-correction double-check            | Transfer-in                                           | Missing                                     |
| Case management with SLAs and sub-tasks                   | Transfer-in                                           | Missing                                     |
| OCR for document reading                                  | Transfer-in                                           | Not addressed (opt-out forms?)              |
| ISS UK LIMITED special employer check                     | Ceased membership                                     | Not addressed (employer-specific rules?)    |
| 12-month rule (opt-in restriction after opt-out)          | Opt-in                                                | Missing (downstream consequence of opt-out) |
