# Split View and automatic archiving

This source sync covers seven existing Help pages in de, es, fr, ja, ko, nl, zh-Hans, and zh-Hant. The layouts, tab management, and Kiosk pages contain the main instructions. Bookmarks, FAQ, import/export, and shortcuts contain shorter descriptions of the same behavior.

## Translation brief

Translate the changed passages from the English source and preserve unrelated copy. Describe two to four panes arranged in a row or a column. Distinguish the per-Profile tab setting from the Kiosk setting shared by all Profiles. Include the idle-time options, protected activity, and the steps for restoring a page. A restored Kiosk page opens as a regular tab in a Space.

Use each locale's existing page for context and the macOS release catalog for quoted controls. The catalog at revision `b02fd3d7` supplies the settings, duration choices, Split View commands, and History labels. For example, the Archived tab is **已归档** in Simplified Chinese and **已封存** in Traditional Chinese. The Korean layouts heading uses the glossary term **분할 보기** and keeps its existing fragment.

## Source and review

- `slice.json` records the English passages. Keys identify the page and its line in the English baseline at `afb7314`.
- `source-hashes.json` records SHA-256 hashes of the seven updated English files. All eight locale status files reference the English source commit `99f4925`.
- `refs.json` records the shipped UI strings used for this sync. The files under `seeds/` contain the translated passages for each locale.
- Updated all registered pages and applied the same changes to existing draft copies. The localized links to Split View keep the published heading fragments.
- The seven affected pages in each locale have translation marked complete and independent content review pending.

## Validation

Source i18n validation and the production build passed for nine locales and 279 pages. Built-output checks passed for 40 search queries and 83 links in llms.txt. All 32 cross-page links in the translated passages resolve to headings on the rendered pages. Prettier passed.

The seven English files in `99f4925` match the hashes in this run. The English writing checker flags the French verb `utilise` in 14 places, including once in the new Kiosk section.
