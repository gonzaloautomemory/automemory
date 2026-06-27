# Product Spec — Point 1: Creation & Essence Capture

## Summary

The creation flow is the heart of the product. Its goal is to capture the creator's emotional and communicative essence to compose an authentic experience for the recipient. The AI acts as an **empathic editor**: it never generates original content unsupervised, but helps the creator shape what they want to express, in their own voice.

---

## 1.1 Accepted Inputs

| Type | Description | Availability |
|------|-------------|--------------|
| Text | Messages, phrases, written dedications | MVP |
| Audio | Creator's voice recordings | MVP |
| Photos | Meaningful images | MVP |
| Video | Video clips | Post-MVP |
| Songs | Song selection with emotional significance (streaming integration or link) | MVP |

---

## 1.2 Essence Capture — Adaptive System

### Phase 1: Warm Interview (Primary Flow)

Guided conversation of 5-8 questions designed to feel like an intimate conversation, not a form. Users can respond via text or audio.

**Guiding questions (non-exhaustive):**
- Who is this memory for? What do you call them?
- What's the reason behind this memory?
- Do you have any inside jokes or a special way of talking to each other?
- What's the first thing you want this person to know?
- How would you describe your relationship with this person?

**Real conversation suggestion (optional but high value):**
During the interview, the creator is suggested to share a fragment of a real conversation with the recipient (e.g. a WhatsApp chat, text messages). It's not required, but presented as a powerful way to capture essence: it represents how the creator communicates with that person day to day — vocabulary, tone, inside jokes, relationship rhythm. It's the most authentic calibration source possible.

> "If you'd like, you can share a piece of a conversation with [name]. It helps us a lot to understand how you two talk."

**The interview IS the beginning of the experience.** There's no separation between onboarding and creation. From the first answer, the user is already building their memory.

### Phase 2: The Mirror

After the interview, the AI generates a short fragment written in the creator's detected tone and style. This is not memory content — it's a calibration test.

> Example: "Based on how you talked to me, this is how you'd sound telling [name] something..."

The user evaluates: **"Does this feel like you?"**

User corrections ("no, I'd never say that, I'd say something more like...") are the richest input for calibrating essence. Each correction fine-tunes the tone model.

### Phase 3: Refinement Loop

If the mirror is off, the AI iterates (max 2-3 cycles):
- Asks more specific questions based on what was missing
- Shows another mirror fragment
- Asks the user to rewrite the fragment as they would say it

If after 3 iterations there's no match, more direct user content (written fragments, audio) is needed rather than more questions.

---

## 1.3 Adaptation for Reserved or Introverted Users

The system detects short or generic responses and adapts the extraction format automatically, without telling the user "we need more." Adaptation strategies:

### Switch to audio
> "Would it be easier to tell me this by talking?"

### Reaction mode (choose instead of create)
Concrete options instead of open questions:
> "Is your relationship with her more hugs or more quiet looks?"
> "Do you want the tone to be more heartfelt or with some humor?"

### Concrete object mode
Ask for a photo, song, or specific memory as an anchor:
> "Is there a photo with [name] that you really like? Upload it."
> "What was happening that day?"

Remembering is easier than expressing. Essence emerges when someone tells a memory with detail.

### Binary choices
For the user who can barely produce anything:
> "Is this for when they're older or for right now?"

Three questions, three taps, zero writing. Enough for tone, emotional register, and context.

---

## 1.4 The Introverted User — Specific Design

### Design Principle
**The floor of the experience must be dignifiedly low.** The act of opening the app is already an act of love. We cannot waste that courage with friction.

### Flow for this profile
1. **Accept the minimum without judgment.** If they wrote one sentence, that sentence is enough to start. Never communicate that "more is needed."
2. **The AI proposes, the user confirms.** Complete draft, short, no grandiloquence. Include expressive awkwardness as part of the essence, not as a flaw.
3. **Non-verbal content carries the weight.** A photo (one tap), a song (one tap), a 5-second audio saying a name.

### Expressive awkwardness is part of the essence
A memory from an introvert should sound like an introvert. "I'm not good with words, but..." is authentic and valid.

---

## 1.5 AI Role in Composition

### Principle: Empathic editor, not ghostwriter

| AI does | AI does NOT |
|---------|-------------|
| Suggests structure ("want to start with a memory or what you feel today?") | Generate emotional content without real user input |
| Weaves user fragments into coherent narrative | Replace the user's voice with generic prose |
| Proposes versions for approval | Publish anything without explicit confirmation |
| Adapts intervention level to user profile | Push for more input when the user can't give more |

### Composition Flow
1. AI suggests structure, not content
2. User writes, records, or chooses
3. AI proposes a woven version with calibrated tone
4. User approves, edits, or discards
5. **Always in control**

### Transparency About AI Assistance
AI-assisted content must be transparent to the creator (they can always edit). For the legacy scenario, consider transparency toward the recipient: "Your dad chose these words with our help" — more honest and potentially more tender than pretending full authorship.

---

## 1.6 Minimum Viable Capsule

### Time Capsule Scenario (casual)
- One dedication (short phrase, AI-assisted)
- One sensory element (photo, song, or short audio)
- An opening date

This is sufficient because the emotional expectation is proportional.

### Legacy Scenario
Requires more substance to match the emotional promise:
- Dedication + at least one developed message/letter
- At least 2 sensory elements
- The AI must guide the creator to leave something substantial — not in one session, not necessarily via text, but the product has the responsibility to ensure content matches the weight of the opening moment

**Warning:** the expectation generated by the concept "what your dad left you" must match what is delivered. Promising something big and delivering little causes more harm than having no memory at all.

---

## 1.7 Return Mechanism

Introverted or casual users will likely not finish in one session. The spec must address:

- **Automatic progress saving** at all times
- **Gentle nudge** (soft notification after 3 days) without pressure: "Your memory for [name] is waiting for you. No rush."
- **Summary of where they left off** when returning: "Last time you chose this photo and wrote this. Shall we continue?"
- **Never expire** the draft — if they come back in 6 months, everything is still there

---

## Open Decisions for Future Iteration

- [ ] Define exact question set for warm interview per scenario
- [ ] Design the mirror conversational experience (UI/UX)
- [ ] Define detection thresholds for triggering flow adaptation
- [ ] Explore importing existing conversations (WhatsApp) as essence source (post-MVP)
- [ ] Define AI tone and personality as interviewer
