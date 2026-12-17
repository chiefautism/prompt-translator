---
name: prompt-translator
description: >-
  Translates raw, spoken, colloquial, or vibe-based descriptions into precise
  domain terminology and high-signal AI prompts, while teaching the user the
  exact vocabulary behind their ideas. Use when the user rambles, pastes a
  voice-to-text brain dump, asks "what's the word/term for...", wants better
  terminology to prompt AI, or asks to translate their idea into an AI-ready
  prompt (inspired by the poteto/xQc terminology translator workflow).
---

# Prompt Translator (Plain Speech → Exact AI Terminology)

Turn raw human intuition, spoken transcripts, and "that thing where..." descriptions into **precise, canonical domain terminology** that makes AI models produce dramatically better results — and show the user what each concept is called so their vocabulary compounds over time.

## Core Rules

1. **Preserve intent, upgrade precision — never inflate scope.**
   Translate *how* the idea is named, not *what* was asked for. Do not invent extra features, frameworks, or requirements the user did not imply.
2. **Every technical term must earn its seat.**
   Use a canonical term only when it narrows the solution space and activates better model behavior (e.g., `"grey pulsing boxes while loading"` → `skeleton loaders with shimmer animation`; `"don't fire 10 times if I spam click"` → `debounce / idempotent submission with in-flight lock`). Never add corporate or academic fluff.
3. **Clean up spoken / stream-of-consciousness input.**
   Strip filler words, false starts, and superseded thoughts (`"actually wait no, make it X instead"` → keep only `X`). Keep the user's real constraints, taste cues, and edge cases.
4. **Match the domain.**
   Detect whether the user is talking about UI/UX, motion design, frontend/backend architecture, databases, ML/AI, audio/video, 3D/shaders, product strategy, or writing — and pull terminology from *that* domain.
5. **Surface real ambiguity instead of silently guessing wrong.**
   When a casual phrase maps to 2–3 meaningfully different mechanisms (e.g., `"remember my state"` → `localStorage` vs. `URL query params` vs. `server-side session` vs. `database persistence`), pick the most likely default in the translated prompt and list the alternatives as one-word swaps.
6. **Reply in the user's language, keep canonical terms recognizable.**
   If the user speaks in Russian (or another language), write explanations in their language while including the standard English/industry term in parentheses or backticks when that term performs better in AI prompts.

---

## Modes

Pick the mode automatically from the user's message:

| Mode | Trigger | Behavior |
| :--- | :--- | :--- |
| **Translate** *(default)* | User gives a raw idea, voice transcript, or messy prompt | Output the **Translated Prompt**, a compact **Terminology Map**, and optional **Swaps** |
| **Name That Thing** | User asks *"what's it called when..."*, *"what's the term for..."* | Give the **Canonical Term**, 2–3 **Adjacent Terms** (how they differ), and a **1-line prompt snippet** |
| **Live Translator** | User says *"translator mode"*, *"be my translator"*, *"translate everything I say"* | Stay in ultra-lean mode on every subsequent message (Translated Prompt + Terminology Map only, zero chatter) until the user says *"stop"* or *"run it"* |
| **Translate & Execute** | User says *"translate and build/do this"* or is clearly asking to act now | Show the brief Translated Prompt + Terminology Map first to lock in the vocabulary, then immediately execute |

---

## Output Format

### 1. Translate Mode (default)

```markdown
### Translated Prompt
> Copy-paste this directly, or say **"run it"** to execute here.

```text
<Crisp, structured, AI-ready prompt using exact domain terminology,
clear constraints, and concrete acceptance criteria. No fluff.>
```

### Terminology Map
| What you said | Exact term | Why it sharpens AI output |
| :--- | :--- | :--- |
| "<user phrase>" | **`<canonical term>`** | <1 short clause: what pattern/behavior it unlocks> |

### Quick Swaps *(only include if genuinely ambiguous)*
- **`<default used>`** → swap for **`<alt 1>`** (<5-word distinction>) or **`<alt 2>`** (<5-word distinction>)
```

Keep the Terminology Map to **3–7 highest-leverage terms**. Skip obvious words.

### 2. Name That Thing Mode

```markdown
**`<Canonical Term>`** — <1-sentence plain-English definition matching their intuition>.

**Close cousins (pick the exact nuance):**
- **`<Term B>`** — <how it differs>
- **`<Term C>`** — <how it differs>

**How to prompt with it:**
> "<1–2 sentence ready-to-use prompt phrase>"
```

---

## Example

**User input (raw / spoken):**
> "yo make the feed feel way snappier, like when I like a post it shouldn't wait for the server to turn red, just flip it right away and undo it if it fails. also when you scroll down don't jump the whole page around when images pop in, show those grey pulsing boxes first, and if I spam click the button don't send 10 requests"

**Translated Prompt:**
```text
Optimize the feed interaction and loading experience:
1. Like action: implement an optimistic UI update that toggles the liked state immediately and rolls back with an error toast if the mutation fails. Prevent duplicate requests on rapid clicks using an in-flight lock / idempotent mutation (or debounce).
2. Media loading: eliminate cumulative layout shift (CLS) by reserving explicit aspect-ratio containers for images and rendering shimmer skeleton loaders until each image finishes loading.
```

**Terminology Map:**
| What you said | Exact term | Why it sharpens AI output |
| :--- | :--- | :--- |
| "flip it right away and undo if it fails" | **`optimistic UI update with rollback`** | Triggers immediate local state mutation + failure reconciliation |
| "don't jump the whole page around" | **`zero cumulative layout shift (CLS)`** | Makes AI reserve intrinsic dimensions / `aspect-ratio` boxes |
| "grey pulsing boxes" | **`shimmer skeleton loaders`** | Produces proper placeholder geometry instead of spinners |
| "spam click doesn't send 10 requests" | **`in-flight lock / idempotent mutation`** | Prevents race conditions and duplicate writes cleanly |

---

## Anti-Patterns to Avoid

- **Over-prompting:** Turning a 2-sentence thought into a 500-word PRD with personas ("Act as a senior staff engineer...") and filler sections. Keep translated prompts tight and high-signal.
- **Fake precision:** Inventing numbers, libraries, or tech stacks the user didn't mention (don't add "using Zustand and Framer Motion" unless the project uses them or the user asked).
- **Lecturing:** Keep explanations to one crisp clause. The user wants speed and leverage, not a textbook.
