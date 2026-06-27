# Product Spec — Point 3: Opening Experience

## Summary

The opening experience is where 90% of the product's value is concentrated. It's the moment the recipient receives and lives what someone prepared for them. If this feels like opening an email with attachments, we failed. If it feels like entering a place where someone left you something prepared with love, we won. All the effort of creation, essence capture, and delivery converges in this moment.

---

## 3.1 Design Principles

### The experience is lived, not read
It's not a page with text and photos. It's an **immersive experience with rhythm**. It has a beginning, development, and closing. The recipient doesn't navigate — they're guided through an emotional journey.

### The first opening is special but revisitable
The first time carries a unique emotional weight — like opening a gift. But the recipient can re-live the full experience as many times as they want. Although the first time has irreplaceable value, we don't take away from the recipient the possibility of experiencing it again with full immersion.

### No app, no friction
The experience is lived in the browser. A link opens a world. No app download, account creation, or registration required to live the experience.

### Audio as protagonist
The voice of someone who is no longer here is the most powerful thing in the world. It's the first thing you forget and the hardest to replicate. If the memory includes creator audio, the audio is the central element of the experience, not a secondary attachment.

---

## 3.2 Entry Flow

### Verification before the experience
Identity verification (email code) is **the first thing that happens**, before entering the emotional experience. We accept a small initial configuration trade-off to protect immersion:

- The recipient reaches the link
- Email code verification is requested (fast, minimal friction)
- **While verifying, memory assets begin pre-loading** in the background — so by the time they enter the experience, everything is ready
- **Network speed check during pre-loading** — before allowing playback to start, the system validates that the connection is sufficient to play the experience without interruptions (especially critical on mobile with unstable connections). If the network is insufficient:
  - The recipient is informed of the issue with a clear and respectful message
  - Offered to wait for pre-loading to complete (showing progress)
  - Or switch to a more conservative loading mode (reduced quality but stable)
  - Never start the experience if there's a risk of cutting off mid-way
- Once verified and connection validated, they access the anticipation moment

### "I'm ready" button
Before starting the immersive experience, a single intentional click from the recipient:

- Action: clear button like "I'm ready" or "Begin"
- Technical function: requests necessary browser permissions (audio autoplay, fullscreen if applicable)
- Emotional function: intentional pause. Marks the moment the recipient decides to open themselves to the experience

This solves the technical limitation of autoplay (browsers block audio without user interaction) and at the same time creates a ritual entry moment.

---

## 3.3 Experience Structure

### Anticipation moment
After the "I'm ready" click, a brief moment of context:
- Who created this memory
- When it was created
- A brief anticipation message: "Someone prepared this for you"

This moment generates the necessary emotional pause before the revelation. It's not a splash screen — it's part of the experience.

### Progressive revelation
Content is not shown all at once. It's revealed in blocks with rhythm:
- Each element (text, photo, audio, song) appears at its moment
- Transitions between elements are smooth
- The recipient advances at their own pace (it's not a video that plays on its own) but the experience guides them

### Experience elements

| Element | How it's presented |
|---------|-------------------|
| Text/Dedication | Appears progressively, with careful typography and space to breathe |
| Photos | Revealed with transition, full screen, with visual weight |
| Creator audio | Playback at the indicated moment in the narrative. The creator's voice fills the space |
| Song | Can function as emotional background for the entire experience or as its own moment |
| Video | Immersive playback, no visible controls during first opening (post-MVP) |

### Closing moment
The experience has a defined ending. It doesn't fade — it closes with intention:
- One last message or element from the creator
- A moment of silence/pause before showing post-experience options
- Never end with a commercial call-to-action. The closing is emotional, not transactional

---

## 3.4 MVP vs. North Star Scope

### MVP — Minimum version of the experience
The full cinematic promise is costly to build and easy to do poorly. For MVP, a **minimum version** is defined that maintains emotion without over-engineering:

- **Simple sequential revelation** with smooth fades between elements
- **A single standard visual style** — one beautiful, coherent visual theme for all memories
- **No complex animations** or advanced effects
- **Creator audio and song** with simple playback, no complex synchronization with visual narrative
- **Mobile-first** — functional and beautiful on mobile before perfect on desktop

### North Star — Post-MVP evolution
Based on user feedback and metrics:
- More complex cinematic transitions
- Multiple selectable visual styles/moods
- Advanced synchronization between audio and visual elements
- Video with immersive treatment (no controls, ritualized fullscreen)
- Advanced creator personalization

---

## 3.5 Experience by Scenario

### Time Capsule
- Lighter tone, can include humor
- More agile rhythm
- Celebratory or nostalgic closing depending on context

### Legacy
- Solemn but warm tone
- Slower rhythm, with more space between elements
- Creator audio has maximum hierarchy
- Emotionally weighted closing — this may be someone's last message

---

## 3.6 Post-Opening Experience

### Pause before actions
The moment after the emotional closing should not be invaded by transactional interface. **There must be an intentional pause** before showing available actions. Options to explore:

- Actions appear 30 seconds after closing
- Or actions appear on a separate screen, accessible with an explicit gesture
- Final decision to be defined in prototyping

### Immediate actions
- **View again** — the recipient can re-live the full experience as many times as they want
- **Download** — save the memory locally to their device
- **Delete** — remove the memory if unwanted (no justification required)

### Optional actions
- **Respond to the creator (post-MVP)** — create a memory back (if the creator is alive and has an account). This closes the emotional loop
- **Share that you received a memory** — not the content, but the fact. "Someone left me a memory on Automemory". Sharing is a key engine of engagement and life for the platform — it's your own gift and it's your decision to share it. To avoid regret or mistakes, the sharing flow requires **multiple explicit confirmations** before publishing
- **Create account** — to store received memories on the platform and receive future memories

---

## 3.7 Visual and Sensory Design

### Visual principles
- **Emotional minimalism** — nothing is superfluous, everything has purpose. No intrusive logos, no visible navigation, no distractions
- **Dark or neutral background** — the content is the protagonist, not the interface
- **Weighted typography** — the creator's words look important, not like a blog paragraph
- **Generous spacing** — content breathes. There's no rush to show the next element

### Audio principles
- If the memory has creator audio, it's prioritized as the central element
- The selected song can accompany the experience as background
- Intentional silence between elements — silence also communicates

### Responsiveness
- The experience must work flawlessly on mobile (most will open from the link on their phone)
- Mobile-first design
- On desktop, equally immersive experience with use of screen space

---

## 3.8 Experience Personalization

### MVP
A single standard and beautiful visual style for all memories. Personalization comes from the creator's content, not from templates or themes. This ensures coherence and quality without diluting design effort.

### Post-MVP (feedback-based evolution)
- **Multiple visual styles** the creator can select according to the tone of their memory (warm, solemn, luminous, intimate, etc.)
- **AI-assisted style suggestion** based on the content and captured tone
- **Advanced creator personalization** (color palette, typography, transitions)

### By the creator (in MVP)
- **Element order** — the creator defines the narrative sequence
- **Background song** — if they want music accompanying the experience

### By the AI (assisted, in MVP)
- The AI can suggest a narrative order based on the content and captured tone
- The creator always approves — the AI suggests, it doesn't decide

---

## 3.9 Technical Considerations (MVP)

- **Web experience** — not native app. Accessible from any modern browser
- **Pre-loading during verification** — while the recipient verifies their identity, memory assets are loaded in background so the experience is fluid
- **Fast loading** — the opening moment cannot have a 10-second loading screen. Assets must be pre-loaded or load progressively
- **Browser permissions** — requested after the "I'm ready" click (audio autoplay, fullscreen if applicable)
- **Offline resilience** — if the connection is unstable, the experience doesn't break. Text elements appear first, heavy assets load progressively
- **No visible external dependencies** — if the song is from Spotify and the recipient doesn't have Spotify, there must be a fallback (audio preview, or the experience works without the song)

---

## Open Decisions

- [ ] Define the MVP standard visual style (palette, typography, transitions)
- [ ] Design the simple transitions for progressive revelation in MVP
- [ ] Define how the song is handled (streaming integration, direct upload, or link)
- [ ] Define the exact format of the post-opening pause (30 seconds vs. separate screen)
- [ ] Design the multiple confirmation flow for sharing
- [ ] Prototype first-opening vs. revisit experience to validate the emotional difference
