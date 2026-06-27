# Product Spec — Point 4: Trust and Permanence

## Summary

This is the most critical point of the product. All of Automemory's emotional value depends on one question: **will the recipient be able to live this memory in 15, 20, or 30 years?** If the answer is not clearly yes, there's no product. Trust is not a feature — it's the foundation on which everything else is built.

This spec defines the product's posture on permanence, public commitments to users, the memory ownership model, and contingency plans for scenarios where Automemory is no longer here.

---

## 4.1 Product Posture

### The promise
**"Your memories exist as long as we exist, and if we stop existing, we give them back to you first."**

We don't promise "forever" — that would be dishonest. We promise:
1. **Active permanence** while the company operates
2. **Sufficient notice** if the company closes (minimum 6 months)
3. **Guaranteed portability** — the user can always export their memories
4. **User loyalty over business loyalty** — company decisions prioritize not breaking emotional trust

### Perceived trust vs. real trust
- **Real trust:** technical, legal, and operational guarantees that ensure memories persist
- **Perceived trust:** what the user believes before paying — clear communication, transparency, public signals of commitment

Both must be aligned. If perceived trust exceeds real, we betray. If real exceeds perceived, we don't convert.

### Foundational context (transparency)
Automemory starts as a bootstrapped side project by its founders (software engineers with big tech experience). The product is designed to grow with investment aligned with the vision of user loyalty, not with short-term return pressure that compromises the permanence promise.

This transparency is communicated to the user — not as weakness, but as commitment. The user must know who they're building their trust with.

---

## 4.2 Ownership Model

Memory ownership changes based on state:

| Memory state | Owner |
|-------------|-------|
| In creation / draft | Creator |
| Scheduled (awaiting delivery) | Creator |
| Delivered / opened | **Recipient** |

**Memories always belong to the creator from their creation, whether free or paid.** Once delivered to the recipient, ownership transfers irrevocably to them.

### Implications
- Memories are **never the platform's**. The platform is custodian, not owner.
- Once delivered to the recipient, ownership transfers irrevocably to them — Automemory cannot access or modify the content without recipient consent
- The creator can modify or cancel a memory while it's under their ownership (pre-delivery). After delivery, they cannot revoke it — that would break trust with the recipient
- **Ownership is irrevocable, but service level depends on the pricing tier.** The delivered memory lives in active storage during the window defined by the creator's plan (see pricing section). When that window expires:
  - The recipient (now owner) can pay the extension to keep it in active storage
  - If no one extends, the memory moves to **deep archive** (never deleted, but normal access is replaced by a special recovery process)
  - The recipient can also delete it immediately after opening if they don't want it (see Point 2.4)

The key distinction is: **content ownership doesn't expire, but the level of active access does depend on current payment.** The memory is never lost — but the cost of keeping it accessible must be covered.

### Free memories
The first memory is free and **belongs to the creator from the first moment**, with the same ownership rights as a paid memory. The free aspect applies to service access, not content ownership.

However, free memories have **usage limits** that the platform explicitly defines (e.g. maximum size, content types, maximum delivery window). For memories exceeding those limits, the creator must pay a plan. The platform can use aggregated and anonymized data from any memory (free or paid) to improve the product, which is transparently communicated.

---

## 4.3 Memory Portability

### Guaranteed export
**The user can always export their memories.** At any time, without justification, without friction.

- **Format:** portable package (zip) with files in open formats (plain text, JPEG, MP3, etc.) + structured metadata (JSON with dedications, dates, recipients)
- **Availability:** from the user panel, immediate download
- **No penalty:** exporting doesn't cancel the memory, doesn't degrade service, doesn't create friction
- **Applies to creators and recipients** — both can export memories that belong to them

### Why this is critical
Portability is the strongest proof that the platform doesn't hold the user hostage. If the user knows they can leave with everything at any time, they trust more. And if Automemory disappears, the user already has a local copy of what matters.

---

## 4.4 Contingency Plan

### If Automemory shuts down
**Public commitment:** in the event of company closure, users will receive notice with a minimum of **6 months in advance** to distribute, recover, or share their memories before final shutdown.

During that period:
- **Proactive notification** to all creators and recipients (email + in-platform)
- **Facilitated export** — tools to download all memories in bulk
- **Early delivery of scheduled memories** — the creator can opt to deliver pending memories before closure, or the system can deliver them automatically on the last day
- **Custody transfer** — if the creator has memories under custody, the custodian is notified and given the option to download memories under their responsibility

### Trust / Technical escrow for sudden bankruptcy scenarios
The 6-month notice commitment only works in orderly shutdowns. For scenarios of sudden bankruptcy, insolvency, or unforeseen events where the company cannot operate the notice period, **a trust or technical escrow mechanism must be considered from the design phase that activates automatically** and allows:

- Maintaining memories in cold storage with costs covered for a predefined period
- Activating automatic mass export to users
- Guaranteeing delivery of scheduled memories within an extended period

**Implementation considerations:**
- Must be designed from day one — adding it later is prohibitively complex
- Possible forms: percentage of monthly revenue reserved in trust, prepaid agreement with external cold storage provider, open source code with auto-activatable migration plan
- Not necessarily costly if well designed — must scale with user volume and revenue

This mechanism is what turns the permanence promise from "paper-thin" to an operationally-backed commitment.

### If Automemory is acquired
Public commitment: any acquisition or change of control must respect the original terms of service with existing users. Permanence and ownership guarantees are not modified retroactively.

If the new owner wants to change terms for new users, that's their right. For existing users, original terms are inviolable.

**Legal structure as commitment support:**
A standard contractual promise can be modified by a buyer. For the commitment of "inviolable original terms" to be credible and legally sustainable, **the legal entity and contracts must be structured from the start to make this commitment resistant to acquisition**. Options to evaluate:

- **B-corp structure or local equivalent** that legally requires balancing user loyalty with financial return
- **Contractual restrictions in terms of service** that survive control changes (with legal advice)
- **"Non-revocable user rights" clauses** limiting what a new owner can change for existing users
- **Foundation or non-profit entity** to sustain the permanence commitment (in extreme scenarios)

This is an active product risk that requires early legal planning, not an open decision to postpone.

### Alignment between pricing and long-term storage costs
A permanence promise funded by a single payment is structurally unsustainable if long-term storage isn't modeled in pricing. To resolve this mismatch, **the pricing model is unified across all scenarios (time capsule and legacy) and is built on two variables: storage duration and content volume.**

**Principle:** no pricing tier should promise permanence that its price does not cover. Duration and volume are the two dimensions that determine real cost, and therefore must determine the price.

### MVP pricing model

| Plan | Coverage | Price (reference) |
|------|----------|-------------------|
| **Free** | 1 memory delivery. Maximum 1 week from creation to delivery — if not sent within that window, data is deleted. Bounded content (~200MB). The user can keep creating more memories in their account, but once the free delivery is used, they must upgrade to a paid plan to send new memories. | $0 |
| **Standard** | 1 memory, scheduled delivery up to 5 years, post-delivery storage of 5 years, up to 1GB of content. | ~$19 |
| **Heritage** | 1 memory, scheduled delivery up to 30 years, post-delivery storage of 10 years, up to 3GB of content. | ~$49 |
| **Storage add-on** | +$5 per additional GB on any plan | — |
| **Extension add-on** | +$15 per each additional 10 years of storage when expiration nears (can be paid by creator or recipient after delivery) | — |

### Logic behind the model
- **Three tiers are sufficient for MVP** — minimizes decision friction and allows validating the market before adding complexity
- **The Standard plan covers most cases** — casual time capsules and mid-term emotional memories
- **Heritage covers the legacy case** — programmable future delivery over decades, with post-delivery storage that allows the recipient to live the memory with time
- **Add-ons keep the math aligned with real cost** — whoever uses more storage pays more
- **Extension at expiration provides an exit without breaking the promise** — the recipient (now owner) can keep the memory alive paying a fraction
- **Without renewal, the memory goes to perpetual deep archive** — it's never deleted (see storage policy in Point 2)

### Special case: payment continuity in legacy
For legacy scenarios where the creator may not be available to extend the plan (e.g. terminal illness), the creator can **pre-pay extensions from the start** or **designate the custodian as responsible for extension** at the moment of configuring custody.

Pricing model details are developed in Point 6: Business Model.

### If an infrastructure provider fails
At product level, what must be guaranteed — independent of how it's technically implemented:

- **Permanence under outages:** memories are not lost when a provider fails. This requires some form of storage redundancy (geographic, multi-provider, or both — the technical decision is addressed in the technical spec).
- **Documented recoverability:** a clear procedure must exist to recover all memories in case of major provider failure, executable by the team in reasonable time.
- **Distinction between availability and permanence:** the product's core promise is **permanence** (memories exist in 15+ years), not **continuous availability** (memories accessible 24/7 without downtime). Temporary access degradations are acceptable if memories remain safe.
- **Honest communication with the user:** the "How we care for your memories" page clearly communicates the promise (always recoverable) without promising what isn't guaranteed (always available).

The specific decision between technical strategies (single-cloud with robust backups vs. multi-cloud from the start) is evaluated in the technical spec, balancing cost, operational complexity, and guarantee level. What matters at product level is that **any chosen technical solution must meet these requirements.**

---

## 4.5 Legal and Ethical Framework

### Legal compliance
Automemory operates under the legal framework of the countries where the service is offered (initially Chile, expanding to Latam, Brazil, USA). This means:

- Compliance with data protection laws (GDPR in Europe, LGPD in Brazil, local laws in Chile and USA)
- Compliance with legitimate legal requests (court orders, digital inheritance)
- Clear documentation of jurisdiction and applicable terms

### Stance on legal requests
The stance is **comply with applicable legal framework while protecting the user as much as possible within the law**. This includes:

- Transparency with the user when legally possible to notify (e.g. transparency reports)
- Resist requests that exceed the law
- Do not deliver content without valid court order
- Document every request received and how it was handled

### Ethical decisions that may clash with business
It's explicitly recognized that there will be decisions where the ethical and the financially optimal don't coincide. The product's stance is to **prioritize the ethical**, within a sustainable cash flow that allows continued operation. Loss of trust is irreversible — a public mishandling destroys more value than any savings.

---

## 4.6 Harmful Content Validator

### The problem
The product can be used for:
- Asynchronous emotional harassment (memories with manipulative, abusive, threatening content)
- Post-mortem manipulation (messages designed to hurt the recipient at the worst moment)
- Illegal content (child pornography, incitement to violence)
- Identity impersonation
- Material that violates third-party rights (copyrighted music, images of people without consent)

### Validation strategy
A **harmful content validator** is implemented operating in multiple layers, **calibrated to minimize false positives on emotionally sensitive content**:

1. **Automatic validation at creation** — scanning of text, audio (transcription + analysis), images, and videos against known harmful content patterns. **Sensitivity must be calibrated to tolerate raw emotional language, expressive vulnerability, farewells, expressions of legitimate pain or anger** that are a natural part of the product's purpose. The automatic validator must be conservative in what it flags — prefer a false negative over a false positive in emotional content.
2. **Recipient reports** — the recipient can report a memory as harmful, triggering human review
3. **Human review as the real filter** — automatic scanning never blocks or removes content on its own in ambiguous cases. It only flags for human review. The human decides. This protects the product's emotional authenticity from the risk of algorithmic censorship.
4. **Creator blocking in extreme cases** — only after human review, not by automated decision. Users creating unambiguously harmful content are blocked from the platform

### Tension with privacy
Content validation implies the platform "reads" what the user creates. This must be transparently communicated to the user:
- Automatic scanning is for harmful content detection, not for commercial data mining
- Human review only occurs in cases triggered by reports or automatic validation flags
- Delivered and opened memories are not actively reviewed (ownership belongs to the recipient)

### MVP — Realistic operation
Trust & Safety operations must scale with honesty. For MVP, given that the team operates with limited resources (bootstrapped, side project), the following service level is defined:

- **Automatic validation from day one** — basic scanning using mature, proven content moderation services, not custom models. Covers obvious patterns: illegal content, explicit threats, evident abuse. Specific provider selection is addressed in the technical spec.
- **Preventive automatic blocking only in unambiguous cases** — automatic validation never blocks ambiguous cases. It only acts on its own when mature services have high confidence in detecting unambiguously illegal content.
- **Human review on best-effort within 48-72 hours** — during MVP, reports go to human review in that range. We don't promise 24/7 or immediate response.
- **Review team = the founders in MVP** — scaling to a dedicated team when volume justifies it.
- **Transparent communication to the user** — at the moment of reporting content, the user clearly sees the expected response time. We don't promise what we can't deliver.
- **Service level evolution** — as volume and revenue grow, we hire a dedicated team, reduce response times, and increase the sophistication of automatic validators.

This approach protects the product's trust promise without compromising operations with unsustainable expectations.

---

## 4.7 Public Trust Signals

### Communication to the user
Trust is not assumed — it's earned with constant and transparent communication:

- **"How we care for your memories" page** — explains in clear language the ownership model, contingency plan, technical guarantees
- **Terms of service in human language** — beyond legal, a readable version for normal people
- **Periodic transparency reports** — legal requests received, technical incidents, important changes
- **Public service status** — uptime, availability, incidents (status page)

### Verifiable public commitments
Some commitments are documented publicly and kept visible:
- "Minimum 6 months notice if we close"
- "Your memories always exportable"
- "We never share content without valid court order"
- "We validate against harmful content"

These commitments are included in terms of service and are publicly referenceable.

---

## 4.8 Recognized Risks (Product Spec)

Detailed technical risks are addressed in the technical spec. At product level, the following risks to manage are explicitly recognized:

| Risk | General strategy |
|------|------------------|
| Dependency on a single cloud provider | Multi-cloud strategy or technical portability (detail in technical spec) |
| Long-term file format obsolescence | Standardization to open formats + periodic migration plan (detail in technical spec) |
| Geographic data loss (regional catastrophe) | Geographic redundancy (detail in technical spec) |
| Regulatory changes affecting operation | Continuous legal monitoring, proactive adaptation |
| Loss of funding before break-even | Controlled bootstrapped model + documented contingency plan |
| Recipient unreachable long-term (changed email, died before opening) | Custody policy + extension by custodian + claim validated by family members |
| Loss of custodian without successor | Claim validated by recipient (defined in Point 2: Delivery) |
| Family disputes over memory access | Clear post-delivery ownership policy + human validation in ambiguous cases |
| Acquisition compromising original vision | Public commitment to respect original terms for existing users |

---

## Open Decisions

- [ ] Define exact copy of the "How we care for your memories" page
- [ ] Define format and frequency of transparency reports
- [ ] Define the detailed export flow (UX, exact package format)
- [ ] Define the specific policy of what content types are rejected in validation
- [ ] **(Active risk, non-postponable)** Define the legal structure of the entity to support the permanence promise (B-corp, foundation, contractual restrictions) — requires early legal advice
- [ ] Define if any external "insurance" mechanism is offered (e.g. backup of important memories in independent storage like an Archive.org-style trust)
