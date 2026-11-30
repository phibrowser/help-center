# i18n run 2026-11-30-ai-usage-limits

Says that the AI Phi provides is free to use within certain usage limits, in
English and all eight locales.

## What changed

English commit `f0adf48` on branch `docs/ai-usage-limits`:

- `memory`: a new paragraph at the end of "How it learns". The AI is free to
  use within certain usage limits, new content can take a while to appear, and
  not everything is added to Memory. What is already saved is not reduced.
- `faq`, "Is Phi free?": adds "within certain usage limits".
- `ai`, "Usage limits": "Memory, widgets, and tasks that run through Private AI
  are not affected" becomes "Chat and Web tasks that you have switched to
  another AI source are not affected". The old sentence no longer holds for
  Memory, and nothing confirmed the part about widgets.

The same three changes were made in de, es, fr, ja, ko, nl, zh-Hans, and
zh-Hant.

## Decisions

- The owner approved the Simplified Chinese wording of all three changes on
  2026-11-30, before the English was written. The message is deliberately
  short: no amounts, rules, or version numbers.
- Keep "not everything is added to your Memory". Without it, the paragraph
  would imply that everything delayed appears later.
- Do not say that switching Memory to another AI source avoids the limits.

## How it was translated

Three sentences per locale, so one agent translated all eight locales and no
per-locale translator agents were used. No web research was done. The key
terms come from each locale's published pages: "AI source" and the Chat and
Web tasks labels from `private-ai`, and "usage limits" from the "Usage limits"
heading on the `ai` page.

Each locale's `memory` draft under `localization/<locale>/content/` was updated
where it matched the published page before this run (all locales except
zh-Hans). The other drafts were already out of date and were left alone.

## Verification and review state

- `pnpm test:i18n`: passed, 9 locales and 279 Markdown files.
- `pnpm build`, with the built i18n and llms.txt checks: passed.
- Writing checker: English passed. In the locales, its only failures are the
  known false positive on the French word "utilise", in existing text.
- Banned dashes and formal address were checked in every added line: none.

The three touched pages are `translation: complete` / `contentReview: todo` in
every locale. This reopens the `memory` review in the seven locales where it
was approved (all except zh-Hans). `sourceRevision` moved to `f0adf48`.

These checks are self-review, not an independent native-language review.
