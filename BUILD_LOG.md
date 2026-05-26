# Build Log — Use threads.

> Append an entry whenever you change this site. Newest first.

## 2026-05-25 — Initial build

**Prompt:** "put it in a thread. use slack threads." — a Fairpoint quiz evangelizing replying in threads vs flat in channel.

**Problem:** People who are continuing an existing conversation — replying to a message, answering a question, reacting to a post — fire a flat top-level message into the channel instead of replying in the thread. That fragments one conversation across the timeline, strips it of the context it answers, and braids it with everyone else's messages until the channel is unreadable. This site makes the case for the simple default: if you're continuing something, reply in its thread.

**Solution:** Scaffolded from `fairpoint-kit/template.html` (Playful Arcade design system)
with a site spec injected into `#site-config`. 40 scenarios across choices
thread / flat / new.

**Key decisions:**
- Subdomain: `usethreads.fairpoint.website`
- Three choices: `thread` (Reply in the thread — the correct default, accent `--lime`), `flat` (Post a flat reply in the channel — the tempting failure mode, accent `--coral`), `new` (Start a new top-level message — correct only for genuinely new topics, accent `--muted`).
- **Deliberate non-overlap with the sibling site `sendtochannelless`:** that site is about the "Also send to #channel" checkbox *inside* a thread. THIS site is about using the thread feature at all — thread your reply vs. posting flat top-level. No scenario here touches the also-send checkbox; the failure mode taught here is flat channel posting, not echoing a thread reply.
- Scenario distribution: 30 `thread`-correct (the heavy bias — continuations, answers, reactions, follow-ups, in-thread contributions), 7 `new`-correct (genuinely new/unrelated topics, announcements, fresh questions, intros, recurring-thread kickoffs), 3 `flat`-correct (narrow, genuinely defensible cases where a thread resolution must surface top-level because the whole channel is blocked/watching: incident all-clear, channel-wide decision, channel-blocking legal answer). Across the rest of the bank, `flat` is the tempting-but-wrong option, with each `why` naming the failure mode (channel fragmentation, lost context, braided conversations, orphaned replies, notification noise).

**Changed files:** `index.html`, `CONTRIBUTING.md`, `BUILD_LOG.md`
