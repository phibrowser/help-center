# Content aware tab preview

This run adds a section to Bookmarks & Pinned Tabs in English and all eight registered translations. It covers hover cards, opening and creating items, activity indicators, and per-site controls. The feature uses the saved URL of a pinned tab or bookmark and the site's signed-in session in the current Profile.

## Sources and translation

The macOS source at `0d3e2682` supplies the settings and behavior. The relevant files are `AdvancedSettingsView.swift`, `TabPreviewController.swift`, `SitePreviewModels.swift`, `SitePreviewStore.swift`, `SitePreviewView.swift`, `SitePreviewCalendarView.swift`, `SitePreviewUnreadDot.swift`, and `BookmarkCellView.swift`. The corresponding English and translated control labels from `Resources/Localizable.xcstrings` are in `refs.json`.

`sections.json` records the English source and translated Markdown for this update. Review the four sites, the past-hour Gmail and next-hour Calendar indicators, and the separate controls for hover cards, site requests, and activity dots. All languages use the same section fragment, `content-aware-tab-preview`. The translations are complete and independent language review is pending.

## Verification

VitePress rendered the section in all nine languages. Each section has the expected heading fragment, four service rows, and the localized settings labels from the catalog. Built i18n validation passed for 279 pages and 40 search queries. The generated llms.txt and its 83 Help links passed validation.
