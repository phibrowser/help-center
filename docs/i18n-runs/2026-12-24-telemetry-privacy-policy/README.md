# i18n run 2026-12-24-telemetry-privacy-policy

Makes the telemetry wording on the privacy and FAQ pages match the
[Privacy Policy](https://phibrowser.com/privacy/), in English and all eight
locales.

## What changed

English commit `a4c6d36` on branch `docs/telemetry-match-privacy-policy`:

- `privacy` and `faq` described the switch **Help improve Phi's features and
  performance** as off by default in some places and on in others, and gave two
  answers on which identifier reports carry. Each now gives one answer.
- The eight locales had never received the English change from `9d4e983`
  (PR #20), although `sourceRevision` moved past it on 2026-09-29. This run
  replaces those paragraphs, so that gap is closed.
- German (`privacy`) and French (`faq`) quoted the switch with a different name
  from the shipped one. The changed lines now use the shipped name.

## Decisions

- Alpha, who owns the Privacy Policy, decided on 2026-12-24 that Help must match
  the policy.
- The policy does not state the default. The regional default comes from
  `NextStepConsentState` in `phibrowser-mac` v2.22.1: checked, except in Europe
  or when the region is unknown.

## How it was translated

A few sentences per locale, so one agent translated all eight and no per-locale
translator agents were used. The switch name comes from the shipped Chromium
strings; other terms come from each locale's published pages.

## Not changed

- The pages say a new choice takes effect after a relaunch, while the policy says
  sending stops "from that moment". The settings page was not checked for this run.
- The drafts under `localization/<locale>/content/` were already out of date and
  were left alone.

## Review state

Both pages are `translation: complete` / `contentReview: todo` in every locale,
and the privacy/legal gate stays open. `sourceRevision` moved to `a4c6d36`. The
translations had self-review only, not an independent native-language review.
