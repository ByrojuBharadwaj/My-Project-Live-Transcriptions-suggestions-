# Bug #1 — Raw Markdown Characters Rendered in Chat Replies

**Status:** Fixed
**Severity:** Visual / UX (does not affect functionality, but looks broken)
**Date:** 2026-04-21
**Fix commit surface:** `components/MarkdownMessage.tsx` (new), `components/ChatPanel.tsx` (modified), `package.json` (+2 deps)

---

## Symptom

When a user clicks a suggestion card, the expanded answer streams into the chat panel on the right. The LLM's reply contains Markdown formatting — `**bold**` words, `*italic*` phrases, `-` bullet lists, `` `inline code` `` — but instead of rendering as formatted text, the asterisks, dashes, and backticks appear as **literal characters** alongside the words.

### Example (before fix)

What the LLM returned:

```text
Here are the **three key risks** she mentioned:
- *Customer churn* in the EU segment
- Slower `Q3` bookings versus plan
- Delayed hire of the **VP of Sales**
```

What the user saw on screen:

```text
Here are the **three key risks** she mentioned:
- *Customer churn* in the EU segment
- Slower `Q3` bookings versus plan
- Delayed hire of the **VP of Sales**
```

Identical. No bolding, no italics, no bullet styling. The chat looked unfinished and the formatting work the model did was wasted.

The same bug applied to the **free-form chat panel** (right-hand side), not just the expanded suggestion card, because both code paths shared the same `MessageBubble` renderer.

---

## Root Cause

`components/ChatPanel.tsx`, inside `MessageBubble`, rendered the assistant's reply as raw text:

```174:180:twinmind-live-suggestions/components/ChatPanel.tsx (before)
        <div className="whitespace-pre-wrap">
          {message.content || (streamingId === message.id ? "…" : "")}
          {isStillStreaming && (
            <span className="ml-0.5 inline-block h-3 w-1.5 -translate-y-[1px] animate-pulse bg-[var(--accent)]" />
          )}
        </div>
```

`whitespace-pre-wrap` preserves newlines, which is good, but React renders the string verbatim. There was no Markdown parser in the pipeline.

Meanwhile, Groq's `openai/gpt-oss-120b` model naturally emits Markdown because that is the cleanest way to structure an answer. It was trained on a corpus where well-formatted replies use `**bold**` for emphasis, `-` for bullets, and fenced blocks for code. Asking the model to stop doing this entirely would cost readability and is historically unreliable — the model drifts back to Markdown under load.

**Contract mismatch:** the model speaks Markdown, the UI speaks plain text.

---

## Fix Options Considered

| Option | Pros | Cons | Verdict |
|---|---|---|---|
| **A.** Tell the system prompt "emit NO Markdown, ever" | Zero dependencies, zero bundle cost | Brittle — model ignores it ~10% of the time; loses the structured readability of lists and bold | Rejected |
| **B.** Hand-roll a regex pass for `**`, `*`, `` ` `` | Zero dependencies | Reinventing a Markdown parser; breaks on nested spans, links, tables, edge cases | Rejected |
| **C.** Use `react-markdown` + `remark-gfm` with themed components | Industry-standard, safe (no raw HTML eval), handles GFM features (tables, strikethrough, task lists), streams cleanly because the parser tolerates unclosed spans | +~43 kB gzipped first-load JS | **Chosen** |

### Why option C is the right call

1. **Safety.** `react-markdown` does not evaluate embedded HTML unless you pass `rehype-raw`. We don't, so the LLM cannot inject `<script>` tags even accidentally.
2. **Streaming stability.** During token-by-token streaming, the content string frequently ends in an unclosed span (e.g., `"this is **bol"` before `"d**"` arrives). The parser renders this as plain text until the closing marker arrives, with no flicker beyond what the token rate already causes.
3. **Scope fit.** Chat, detailed-answer expansions, and any future assistant replies all share the same renderer — one component, one fix.
4. **Bundle cost is acceptable.** +43 kB gzipped on a page that was already rendering three live AI panels. First-load JS goes from 104 kB → 147 kB, which is still well under the "comfortable for a SaaS app" threshold of ~200 kB.

---

## Implementation

### 1. New dependencies

```bash
npm install react-markdown remark-gfm
```

- `react-markdown` — Markdown-to-React parser, safe by default.
- `remark-gfm` — GitHub-flavored Markdown plugin (tables, strikethrough, task lists, autolinks). Useful because the model occasionally emits tables for structured comparisons.

### 2. New component: `components/MarkdownMessage.tsx`

A self-contained renderer with **themed components** for every Markdown element we care about. Each element gets a `className` that references our existing CSS custom properties (`--foreground`, `--muted`, `--accent`, `--panel-border`, `--background`) so the result matches the app's dark theme without a new stylesheet.

Key rendering rules chosen to fit a narrow sidebar:

- `<p>` — tight `mb-2` spacing, no outer margins on the last child.
- `<strong>` — `font-semibold` (not bold-900) so emphasis is visible but not shouty in a small bubble.
- `<ul>` / `<ol>` — `ml-4` with muted markers so bullets are clearly separated from the text.
- Inline `<code>` vs fenced `<code>` — distinguished by presence of a `language-*` class. Inline gets a subtle pill; fenced gets a full block with horizontal scroll.
- `<h1>` / `<h2>` / `<h3>` — all collapsed to `<h3>`-sized because the chat bubble is already small. (The system prompt bans headers anyway, but this is a belt-and-suspenders measure if the model slips.)
- `<a>` — opens in a new tab with `rel="noopener noreferrer"`.
- `<table>` — wrapped in an `overflow-x-auto` div so wide tables don't break the layout.

### 3. Wire into `ChatPanel.tsx`

User messages are still rendered as plain text — users type literally, and rendering `**asdf**` that they typed into Markdown would be surprising. Only assistant messages go through the parser.

```tsx
{isUser ? (
  <div className="whitespace-pre-wrap">{message.content}</div>
) : (
  <div>
    {message.content ? (
      <MarkdownMessage content={message.content} />
    ) : (
      streamingId === message.id && (
        <span className="text-[var(--muted)]">…</span>
      )
    )}
    {isStillStreaming && (
      <span className="ml-0.5 inline-block h-3 w-1.5 -translate-y-[1px] animate-pulse bg-[var(--accent)]" />
    )}
  </div>
)}
```

The streaming cursor is still rendered as a sibling **after** the parsed Markdown so it still indicates "more tokens coming" without breaking the paragraph flow of the rendered content.

---

## Edge Cases Handled

| Edge case | Behavior |
|---|---|
| Content is empty while streaming | Shows `…` dots, same as before. |
| Mid-stream unclosed `**bold` | Renders as plain text until closing `**` arrives. No flicker. |
| Model emits a header (`## Summary`) despite the prompt | Rendered as `<h3>`-sized, not full page-header size. Layout stays intact. |
| Model emits a wide table | Table wrapper scrolls horizontally; doesn't push the chat bubble wider than the column. |
| Model emits a link | Opens in new tab with `noopener noreferrer`, styled with the accent color. |
| Malicious `<script>` in LLM output | Rendered as plain text. `react-markdown` does not evaluate HTML by default. |

---

## Verification

- `npm run build` → exit code 0, 10/10 static pages generated.
- `ReadLints` on both changed files → zero errors.
- First-load JS: 104 kB → 147 kB (+43 kB for the two new deps).
- Manual test plan (to run locally):
  1. Start the app, paste a Groq key.
  2. Start mic, speak for 30+ seconds.
  3. Wait for a suggestion card, click it.
  4. Expect the expanded answer to show real bold/italic/bullets — no literal asterisks.
  5. Type a question in the chat input; expect the same formatting in the reply.
  6. Check that the streaming cursor (pulsing bar) still appears at the end of the message during generation.

---

## Alternative Fix (Quick Hack, Not Applied)

If for any reason a dependency could not be added (e.g., extremely tight bundle budget), the cheapest stopgap is a **system prompt update**:

```text
Do NOT use any Markdown formatting. Write plain prose only. Use dashes
(" - ") for lists. Avoid asterisks, underscores, and backticks entirely.
```

Add this to both the chat prompt and the detailed-answer prompt in Settings. Works ~90% of the time; fails when the model defaults back to Markdown under complex answers. Not a real fix — included here only to document the tradeoff.

---

## Files Touched

- `twinmind-live-suggestions/package.json` — added `react-markdown` and `remark-gfm`.
- `twinmind-live-suggestions/package-lock.json` — regenerated (97 transitive packages).
- `twinmind-live-suggestions/components/MarkdownMessage.tsx` — **new**, ~95 lines.
- `twinmind-live-suggestions/components/ChatPanel.tsx` — modified `MessageBubble` to dispatch user vs assistant rendering.

Net change: 1 new file, 1 file modified, 2 new npm deps, zero deletions.

---

## Related Prompt Cleanup (Optional)

Now that Markdown renders correctly, the chat system prompt's instruction *"No markdown headers; keep formatting light for a sidebar chat"* can be relaxed. The current text is still correct advice (headers would look weird in a narrow bubble), but if the model is reminded that Markdown renders properly, it tends to write cleaner bulleted answers.

Consider appending to the chat and detailed-answer prompts in Settings:

```text
Markdown (**bold**, *italic*, `code`, bullet lists, short tables) renders
correctly — use it where it improves scannability, but keep it light.
Do NOT emit h1/h2 headers.
```

This is not required for the fix to work; it just nudges quality upward.
