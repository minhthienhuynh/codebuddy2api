# Credentials Details Modal i18n Design

## Intent & Why
The Credentials page in codebuddy2api contains a detail modal (Drawer) with 5 tabs (`overview`, `credits`, `tasks`, `cooldowns`, `raw`) and 2 sub-modals (`Trial`, `Buddy`). When the user switches the UI language to English (`en`), several sections and messages still display raw Chinese characters from upstream or backend payloads (e.g. travel location names, quota package names, growth task titles, raw diagnostic messages, sub-modal notices). This design specifies a comprehensive i18n fix across all affected frontend components.

## Goals, Non-Goals, Anti-Goals
- **Goals**:
  - Ensure zero hardcoded or untranslated Chinese text in the Credentials details drawer and related sub-modals when English language is active.
  - Localize dynamic backend strings: travel locations, quota package names, growth tasks, and sync restriction notices.
  - Automatically localize diagnostic string values (`message`, `sync_error`, `last_error`, `error`, `location_name`, `source`) in `DataValue` (`values.tsx`).
  - Provide complete test coverage in Vitest to prevent regressions.
- **Non-Goals**:
  - Translating arbitrary free-form error JSON or HTTP bodies in `LastErrorJson` (raw payload inspection).
  - Changing backend Python API response formats (backend continues returning canonical strings; frontend localizes).
- **Anti-Goals**:
  - Breaking existing Chinese translations or altering key names typed in `zh` / `en`.

## Approaches
1. **Approach 1: Comprehensive & Consistent Localization (Chosen)**:
   - Expand `backendMessageMap` in `web/src/i18n.tsx` for locations, package names, growth task titles, and restriction strings.
   - Update `DataValue` in `web/src/values.tsx` to automatically call `localizeMessage(value)` for message, error, location, and source strings when in English mode.
   - Update `Travel.tsx`, `GrowthTasks.tsx`, `Trial.tsx`, and `Buddy.tsx` to pass dynamic titles, locations, and messages through `localizeMessage`.
   - Update punctuation in `GrowthTasks.tsx` and `Buddy.tsx` according to active language.
   - Render active model cooldowns in Tab "Bindings & Cooldowns" so the tab reflects its title.
2. **Approach 2: Partial UI-Only Fix**:
   - Only patch `task.title` and `location_name` in the UI; leave `Raw Diagnostics` and sub-modals untouched.
   - *Rejected*: Leaves raw Chinese in diagnostic and action panels, failing the user's requirement.

## Constraints
- TypeScript and Vitest must pass (`vp check` and `vp test run`).
- In `i18n.tsx`, `zh` defines the key set and `en` is typed against it. Any key added to `zh` must be added to `en`.
- Technical terms in English, Chinese logs preserved in backend.
