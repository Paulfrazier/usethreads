# Contributing a scenario to Use threads.

Thanks for helping sharpen this quiz. Scenarios live in one place and the bar is low.

## TL;DR

1. Fork on GitHub and open `index.html`.
2. Find the `#site-config` JSON block near the top (`<script type="application/json" id="site-config">`).
3. Inside `"scenarios": [ … ]`, copy the template below and fill it in.
4. Open a PR. Keep it to one or a few scenarios.

## Scenario template

```json
{
  "q": "What someone is about to do, in one sentence.",
  "correct": "thread",
  "why": {
    "thread": "Why replying in the thread is right here.",
    "flat": "Name the failure mode — fragmented context, braided conversations, orphaned reply, channel noise.",
    "new": "Why a fresh top-level message is/isn't the move here."
  }
}
```

Where each `why` entry is what you'd say if the reader picked that choice.

## The choices for this site

- `thread` — Reply in the thread
- `flat` — Post a flat reply in the channel
- `new` — Start a new top-level message

`correct` must be exactly one of those keys, and `why` must have an entry for **every**
key (no more, no fewer). The site validates this — a mismatched scenario won't render.

## Style

- Bias the bank toward the pedagogical point — most answers should be **thread**.
- Keep `q` to one sentence. Quote-style ("you reply: …") works well.
- Keep each `why` punchy — one sentence, and **name the failure mode** for wrong answers.
- The quiz shuffles every session, so order doesn't matter.
- Copy is opinionated and concrete. No hedging, no filler.

More from [Fairpoint](https://fairpoint.website).
