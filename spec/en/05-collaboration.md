# Product Spec — Point 5: Collaboration

> ⚠️ **NOT MVP.** All of this functionality is entirely post-MVP. This spec documents the product vision and requirements for when it's implemented, but **no collaboration element will be available in the MVP**. The MVP focuses exclusively on memories created by a single creator.

## Summary

Collaboration turns an individual memory into a **collective portrait**. It's the difference between "what your dad left you" and "what your dad, his college friends, his sister, and his best friend left you about who he was." In the legacy scenario, this is transformative. In time capsules, it adds warmth to shared gifts.

This point defines how others will be able to add layers to a memory without compromising the primary creator's intention or content authenticity — once implemented post-MVP.

---

## 5.1 Use Cases

### Collaborative legacy
A group of people add their memories about someone who is no longer here, building a richer emotional portrait than a single perspective.

> Example: the partner of a deceased father creates a memory for their children. They invite college friends, siblings, and colleagues to add their own memories: anecdotes, audio, photos of the father that the partner didn't have. The children receive a multidimensional portrait.

### Group gift
A group of people jointly create a memory for someone celebrating a birthday, getting married, graduating, etc.

> Example: 10 friends create a time capsule for their friend's 50th birthday. Each adds their own layer.

### Pre-mortem legacy with third-party contributions
The primary creator (e.g. a person with terminal illness) invites close family to contribute while they're creating their own memory — so the recipient receives the creator's voice accompanied by the voices of those around them.

---

## 5.2 Roles in Collaboration

### Primary creator
- Person who initiates the memory and defines its purpose, recipient, and delivery moment
- Has **full control**: invites, approves, edits, or rejects contributions
- Decides which contributions are included in the final delivery
- The only person who can modify the overall narrative structure

### Collaborator
- Person invited by the primary creator to add content
- Can contribute: text, photos, audio, video, songs — the same types of inputs as the primary creator
- **Cannot see the complete memory content** — only their own contribution (privacy)
- Has no visibility into who the other collaborators are (unless the primary creator explicitly allows it)
- Can withdraw at any time before delivery

### Custodian
- Just as in the individual legacy scenario, the custodian can be assigned in collaborative memories
- If the primary creator becomes incapacitated, the custodian takes over coordination of pending contributions

---

## 5.3 Collaboration Flow

### Invitation
1. The primary creator invites collaborators via email (or shareable link)
2. The invitation includes:
   - Who is making the memory
   - Who it's for (revealing this can be optional, depending on privacy)
   - What type of contribution is expected (free, or with specific guidance)
   - Deadline to contribute (if applicable)
3. The collaborator accepts and enters their own contribution flow (similar to the creation flow in point 1, but more bounded)

### Contribution
- The collaborator goes through their own mini essence-capture interview (shorter, focused on their relationship with the recipient)
- Contributes their content in the available formats
- The AI operates as empathic editor for collaborators too
- The collaborator previews their contribution before submitting

### Primary creator approval
- Each contribution reaches the primary creator for review
- The creator can approve, reject, or request changes
- In case of rejection, the collaborator is notified respectfully with an optional explanation
- The creator can decide the order and position of each contribution in the final narrative

### Delegable configuration
The creator can define more relaxed approval rules if desired:
- **Manual approval** (default): each contribution requires their OK
- **Automatic approval**: all contributions from invited collaborators go through directly (useful for small trusted groups)

---

## 5.4 Privacy Between Collaborators

By default, collaborators **don't see each other**. This is important because:
- It allows honest and vulnerable contributions without group pressure
- It protects the primary creator from toxic group dynamics
- Each contribution is a private conversation between the collaborator and the creator

### Visibility levels (configurable by primary creator)
- **Fully private** (default): collaborators don't know other collaborators exist
- **Visible list**: collaborators know who the others are but don't see their contributions
- **Everyone sees everything**: collaborators see each other's contributions (useful for coordinated group gifts)

---

## 5.5 Recipient Experience

### Transparency about collaborators
The recipient, upon receiving the memory, knows it is **collaborative**. The experience presents:
- The primary creator as the memory's "host"
- Contributions from others, clearly identified (with name and relationship, if shared)
- Primary creator's option to keep some contributions anonymous if so agreed

### Narrative structure
A collaborative memory is not a chaotic aggregate of contributions. The primary creator (with AI assistance) defines a **narrative structure** that integrates the contributions coherently:
- Contributions can be grouped by moments, by relationship, by type
- The AI can suggest an order based on content
- The creator always approves the final structure

---

## 5.6 Post-mortem Collaboration

### The special case
After the creator's death, other people (family, friends) may want to add contributions to an existing memory or create a new collective memory about the creator, to be delivered to other recipients.

### Flow
- **Only through the custodian** — the custodian is the only figure who can authorize new contributions to memories of the deceased creator
- **New collective memories** — a group can create a new memory with the deceased as central subject. In this case, there's no living primary creator — the "host" is chosen democratically or by prior designation of the deceased (if any)
- **Clear distinction for the recipient** — post-mortem contributions must be marked as such. It cannot be implied that the deceased creator approved something they didn't approve in life

### Prior consent
The creator can define, during the creation of their memories, whether they authorize post-mortem contributions:
- **Yes, open** (anyone authorized by the custodian can add)
- **Yes, closed list** (only people pre-approved by the creator while alive)
- **No** (the memory stays as the creator left it)

---

## 5.7 Content Validation in Collaborations

The harmful content validator (Point 4.6) **applies equally to collaborator contributions**. Special cases:

- A contribution can be automatically blocked if it violates limits
- The primary creator receives notification of flagged contributions
- The collaborator is not informed of the block unless the creator decides to communicate it
- Disputes between primary creator and collaborator about content are resolved by the primary creator's final decision — their memory, their call

---

## 5.8 Implementation Roadmap (all post-MVP)

All collaboration functionality is implemented post-MVP. Within post-MVP, a gradual sequencing is proposed:

### Phase 1 (first post-MVP implementation)
- Collaboration available only in the **Heritage** plan — because it adds complexity and operational cost
- Maximum collaborators per memory: **10** (enough for typical cases, avoids early scale engineering)
- Only **fully private** privacy level (collaborators don't see each other)
- Mandatory manual approval of each contribution
- No post-mortem collaboration in this phase (requires additional legal flows)

### Phase 2 (later evolution)
- Collaboration in the Standard plan as well
- Configurable visibility levels (private/visible list/everyone sees everything)
- Optional automatic approval
- Post-mortem collaboration with custodian authorization
- More collaborators per memory
- Coordination flows between collaborators (chat, internal notes)

---

## Open Decisions

- [ ] Define the copy for collaboration invitations (must feel like a warm invitation, not transactional)
- [ ] Define how collaborator contributions are presented visually in the opening experience
- [ ] Define whether the collaborator can see the final result of the memory once delivered (with recipient consent)
- [ ] Explore whether collaborators also have associated costs or if the primary creator covers everything
- [ ] Define "reminder" mechanism for collaborators who haven't sent their contribution near the deadline
