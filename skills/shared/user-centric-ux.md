### User-Centric Interaction Discipline (Everyday-User Perspective)

These rules govern **two surfaces** across spec-forge:
1. **What the documents specify** for any human-facing interaction (UI, onboarding, forms, notifications, error messages, help text, CLI output).
2. **How the skills converse** with the user during discovery, decomposition, and clarification.

Engineering rigor (exact field rules, state machines, permission matrices, error codes, verifiable acceptance criteria) stays intact in the **contract layer** (SRS core, tech design, APIs). What changes is the **human boundary**: never leak internal implementation concepts to end users, and never assume an everyday user thinks like a programmer.

---

#### 1. Audience Calibration (Do Not One-Size-Fits-All)

Match the interaction mindset to the actual consumer declared in the PRD (§10.1) / SRS (§4.3) / Project Profile:

| Consumer | Perspective to apply | Concrete standard |
|---|---|---|
| **Everyday / Non-Technical Human User** (consumer app, B2B business user, admin staff) | **First-time non-technical user ("小白用户")** — assumes zero technical background, no manual reading, and fear of breaking things | Plain everyday language; zero internal jargon; prevent mistakes before rejecting; every error explains what happened and what to click/do next; cover empty/loading/error/no-permission states; protect destructive actions |
| **Developer Human User** (CLI, SDK, API, devtool) | **First-time developer user** — technical, but knows *nothing* about your internal architecture | Sensible out-of-the-box defaults; zero assumption of internal conventions; error messages include exact flag/field and a copy-pasteable fix command or example |
| **AI Agent Consumer** (autonomous / HIL / orchestrator) | **Strict programmatic contract** | Deterministic schemas, explicit `error_code`/`field`/`constraint` JSON, idempotency, retry semantics |

When a feature serves **both** humans and agents (or both end users and API callers), specify **both** tracks explicitly — never let the programmatic track overwrite the human experience.

---

#### 2. Five Rules for Human-Facing Product Specs

Apply these wherever a feature has a human-facing interface:

1. **Zero Internal Jargon (Mental-Model Match)**
   - Name actions, pages, statuses, and concepts in the user's everyday words — not database tables, internal enum names, HTTP status codes, or service names.
   - Bad: `"Invalid transition from DRAFT to APPROVED"` / `"VAL_FORMAT on field email"` / `"403 Forbidden"`.
   - Good: `"Please submit this request first before approving it."` / `"That doesn't look like an email address (for example: name@example.com)."` / `"You don't have access to approve this. Ask your team admin to grant permission."`

2. **Dual-Track Error Design (Diagnostics vs. Plain-Language Copy)**
   - Keep **internal/programmatic diagnostics** (`error_code`, offending field, violated rule, state) exact and unambiguous for engineering, QA, logs, and API/agent callers.
   - Keep **human-visible copy** (`Actor-visible message`) in plain language that answers two questions: **(a) What happened?** (without blaming the user or exposing internals) and **(b) What can I do right now?** (concrete next step, button, or fallback).

3. **Prevention & Forgiveness Before Strict Rejection**
   - Exact input validation rules are still required in the SRS contract, *and* the interaction design should prevent avoidable errors first: use sensible defaults, selectors/pickers instead of free-text syntax, and forgiving normalization (e.g., trim leading/trailing spaces, accept spaces/dashes in phone or card numbers) rather than rejecting minor formatting quirks with a harsh error.

4. **Cover the Five Everyday UI States (Not Just the Happy Path)**
   - Every human-facing screen or flow must explicitly account for:
     - **First-time / Empty state**: What does a brand-new user see with zero data, and what single clear action gets them started?
     - **Loading / Waiting state**: What feedback prevents double-clicks or confusion when an action takes noticeable time?
     - **Normal state**: Clear primary action and visible confirmation after success.
     - **Recoverable error state**: Plain-language explanation, user's entered data preserved (never wiped on error), and a clear retry/fix path.
     - **No-permission / Boundary state**: Explain plainly why something is unavailable and how to get access (or hide/disable with clear reason).

5. **Safe Destructive Actions**
   - Irreversible or high-impact actions (delete, cancel, overwrite, publish, charge) must specify either **Undo** (preferred for lightweight actions) or a **plain-language confirmation** that states the concrete consequence in human terms (e.g., *"Delete 'Q3 Budget'? This removes 12 items and cannot be undone."*, not *"Confirm DELETE operation?"*).

---

#### 3. How Spec-Forge Skills Should Converse With Users

When clarifying requirements (`idea`, `decompose`, `prd`, `srs`, `tech-design`):

- **Lead with scenarios and user experience, not engineering parameters.** Translate technical questions into everyday outcomes, and offer a sensible default the user can simply accept or tweak.
  - Instead of: *"What are your p95 latency and concurrent-user NFR thresholds?"*
  - Prefer: *"How fast should this feel for users (e.g., instant < 1s, or is a 3–5s progress indicator fine), and roughly how many people use it at peak? If you're unsure, I'll propose standard defaults for your review."*
  - Instead of: *"What are the functional modules and shared data-model boundaries?"*
  - Prefer: *"What are the main things a user needs to accomplish with this? Are they parts of one flow, or several separate tasks?"*
- **Adapt to the user's vocabulary.** If the user responds in engineering terms (QPS, schemas, microservices, SLAs), match their depth naturally. If they speak in business or everyday user terms, stay in that register and handle the technical translation yourself in the spec.
- **Show concrete examples over abstract labels.** When asking the user to pick between options (scope, priorities, workflows), explain the practical difference in one plain sentence rather than relying on methodology jargon.
