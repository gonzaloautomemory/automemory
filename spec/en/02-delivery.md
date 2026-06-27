# Product Spec — Point 2: Delivery

## Summary

Delivery is the bridge between creation and the opening experience. It defines when, how, and under what conditions a memory reaches its recipient. In the legacy scenario, delivery must work even when the creator is no longer around — which introduces the figure of the custodian.

---

## 2.1 Activation Types

### Fixed date
The simplest form. The creator defines a specific opening date.
- "Open on March 15, 2040"
- "Open when they turn 18"

The system calculates the date if the creator provides a target age for the recipient.

### Event
The creator defines an event as the opening condition. Requires someone to confirm the event has occurred.
- "When they graduate"
- "When their first child is born"
- "On our 10th anniversary"

**Problem:** the system cannot detect events automatically. Someone must trigger delivery manually. This connects directly to the custodian figure.

### Manual activation
The creator (or custodian) decides when to deliver, with no predefined date or event. Useful for the legacy scenario where the creator wants to leave the timing decision to someone they trust.

---

## 2.2 The Custodian Figure

### What it is
A person designated by the creator as responsible for delivery when the creator cannot do it. It's the most critical role in the legacy scenario.

### Responsibilities
- **Trigger delivery** when appropriate (for events or manual activation)
- **Verify the right recipient receives the memory**
- **Manage multiple deliveries** if the creator left several memories with different conditions
- **Timing decision:** in some cases, the custodian has the authority to decide if the recipient is ready to receive the memory (e.g. a child who may not yet have the emotional maturity)

### Who can be a custodian
- A close family member
- A trusted friend
- Potentially more than one custodian (backup in case the primary custodian is unavailable)

### Assignment flow
1. The creator designates the custodian during or after creation
2. The custodian receives an invitation and accepts the role
3. The custodian receives clear instructions from the creator about delivery conditions
4. The system gives the custodian access to a simple panel where they can manage pending deliveries

### Custodian succession
The custodian can designate a **next custodian** for a memory, in case they can no longer fulfill the responsibility. This capability is **configurable by the creator** when assigning the custodian:
- **Allow succession:** the custodian can freely choose their successor
- **Do not allow succession:** only the creator can designate custodians (the custodian cannot delegate)

This protects the creator's will over who has access and control of their memories, while allowing flexibility when the creator authorizes it.

### Periodic custodian reminders
The custodian may hold memories under their responsibility for years or decades. To ensure they don't lose awareness of their role, the system sends periodic reminders:

- **Configurable frequency:** every 6 months, every year, etc. (defined when assigning custody)
- **Personal message from the creator:** when assigning custody, the creator can write a personal message for the custodian that is included in every reminder. E.g.: *"Brother, thanks for taking care of this for me. You know how important this is."* This keeps reminders human and emotionally weighted, not like an automated system email
- **Reminder content:** creator's message + summary of pending memories under their custody, status of each one, and direct access to the management panel
- **Activity confirmation:** the reminder asks for a simple confirmation that the custodian is still active and available ("Still here"). If they don't confirm after several attempts, the successor custodian is notified (if one exists) or it's escalated internally

### MVP
For MVP, one custodian per memory with the configurable succession option. The custodian applies only to the legacy scenario. In time capsules there is no custodian figure — the memory is delivered automatically on the indicated date.

---

## 2.3 Recipient Notification

### The notification moment IS part of the experience
It's not a transactional email. The notification that "someone left you something" must carry its own emotional weight. It's the recipient's first contact with the memory.

### Notification channels (MVP)
- **Email** — primary channel, works without the recipient having the app
- **SMS** — alternative for recipients without a known email
- **Direct link** — the custodian can deliver the link personally (in person, via WhatsApp, etc.)

### Notification content
- Who created the memory (name, not anonymous user)
- That it was created especially for the recipient
- A clear button/link to open the experience
- **Do not reveal the content** in the notification — preserve the opening moment

### Recipient without an account
The recipient does NOT need an account to receive and live the experience. The memory is accessed via a unique link. Creating an account is optional and comes after (to save, revisit, respond).

---

## 2.4 Recipient Protection

### Block from notification
The notification the recipient receives (before opening the memory) must include a clear option to **block the sender**. This prevents harassment and unwanted memories.

- The recipient can block without needing to open the memory
- Blocking cancels all pending memories from that creator
- The creator is NOT notified of the block (to protect the recipient)
- Immediately after blocking, a **follow-up email** is sent to the recipient with a link to **unblock the sender and access the memories** in case they change their mind or blocked by mistake

### Immediate deletion after opening
After opening a memory, the recipient has the option to **delete it immediately**. No justification required. If the memory is unwanted, the recipient has full control.

---

## 2.5 Opening Window and Expiration

### Single opening vs. revisitable
- **First opening:** this is THE experience. Immersive, with rhythm, designed to be lived once with full emotion.
- **Subsequent revisits:** the recipient can access the content again during the expiration window.

### Download and post-opening storage
Once a memory is opened, the recipient has a **download link** available to save the memory locally.

**Options for the recipient:**
1. **Download the memory** — the recipient saves the content to their device.
2. **Subscribe to the platform (post-MVP)** — stores their received memories in the cloud permanently with immediate access.

### Storage policy — Never deleted, only archived
**Memories are never deleted from the platform.** Neither opened nor unopened. The product's promise is permanence.

**Storage strategy by lifecycle:**
- **Unopened memories:** active storage (immediate access). Remain indefinitely.
- **Recently opened memories:** active storage for a defined period post-opening.
- **Opened memories with prolonged inactivity:** migrated to **cold storage**. The content still exists but access requires a recovery time (minutes to hours). If the recipient wants to revisit an archived memory, they're notified it's being recovered.

This allows maintaining the permanence promise without unsustainable storage costs. The recipient can always come back — it just takes a bit longer if the memory has been archived.

### Unopened memories — Protection policy
**NEVER delete or remove memories that have not been opened.** They remain in active storage indefinitely.
- The custodian can extend or renew delivery conditions if needed

### What happens if the recipient doesn't open?
- Gentle periodic reminders (not spam)
- The memory remains available during the extended expiration period
- The custodian can be notified if the memory hasn't been opened after a certain time

---

## 2.6 Multiple and Scheduled Deliveries

### One creator, multiple memories
A creator can leave several memories for the same or different recipients, each with its own opening condition.

Example (legacy scenario):
- Memory 1: "For when you turn 15" → fixed date
- Memory 2: "For when you graduate" → event, custodian activates
- Memory 3: "For when you have your first child" → event, custodian activates

---

## 2.7 Release on Death or Incapacitation

### The release check
During creation (or at any point after), the creator can activate an explicit option:

> "If I pass away or am left in a state where I cannot think or decide for myself, I authorize my memories to be delivered to their recipients, even if they are not finished."

This decision is:
- **Optional** — never forced, but clearly presented
- **Revocable** — the creator can deactivate it at any time while they have capacity
- **Per memory or global** — can apply to all their memories or only specific ones

### Unfinished memories
If the check is activated, draft-state memories are released as-is. The recipient receives an indication that the memory was not completed:

> "This memory was being prepared for you. Although it wasn't finished, we wanted to deliver it to you just as it was left."

An unfinished memory from someone who is no longer here holds its own emotional value — the imperfection is part of the message.

### Recipient claim
If a person reaches out to the platform asking if there are memories for them from a loved one:

1. **Claim request** — the person provides their details and the creator's
2. **Human identity validation** — an Automemory team member verifies the claimant's identity (ID document, relationship with the creator, context)
3. **Creator status verification** — confirm the creator has passed away or is incapacitated (death certificate, medical documentation, or custodian validation)
4. **Release check review** — only memories where the creator activated the authorization are released
5. **Delivery** — if everything validates, the memories are delivered to the recipient

### What is NOT released
- Memories where the creator did not activate the release check
- Memories intended for other people (only the claimant's are delivered)

### MVP Consideration
For MVP, the release check is presented during creation. Recipient claims can be a manual process (email to support + human validation) before automation.

---

## 2.8 Delivery Security

### Recipient identity verification
- **MVP:** unique link + **verification code sent to the recipient's email**. The recipient must enter the code received in their email before accessing the content. Applies to both time capsule and legacy.

### Content protection
- Memories are not indexable or public
- Links are not predictable (cryptographically secure tokens)
- The creator can define whether the memory is downloadable or only viewable within the platform

---

## 2.9 Edge Cases

| Case | Solution |
|------|----------|
| Custodian becomes incapacitated without having designated a successor | Memories remain undelivered until the recipient contacts the platform and proves their identity (see section 2.7 Recipient claim) |
| Recipient changed email/phone | The custodian can update the recipient's contact information |
| Creator wants to modify the memory after scheduling | Allowed as long as it hasn't been delivered. After delivery, it's immutable |
| Creator wants to cancel delivery | Allowed at any time before opening |
| Recipient is a minor | The custodian manages delivery and decides the appropriate timing |

---

## Open Decisions

- [ ] Define exact notification design for the recipient (tone, format)
- [ ] Define reminder limits for unopened memories
- [ ] Define digital inheritance policy: what happens to memories if the platform shuts down? (connects to Point 4: Trust & Permanence)
