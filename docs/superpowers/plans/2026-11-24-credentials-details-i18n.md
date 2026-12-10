# Credentials Details Modal i18n Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Eliminate all untranslated Chinese text in the Credentials details modal and its sub-modals when English language is active.

**Architecture:** Extend the frontend `backendMessageMap` dictionary in `web/src/i18n.tsx` to recognize dynamic backend strings (travel locations, quota packages, growth tasks, and restrictions). Wrap dynamic string rendering in `TravelSummary`, `GrowthTasks`, `Trial`, `Buddy`, and `DataValue` through `localizeMessage`. Add active cooldowns display in the Cooldowns tab and verify with comprehensive Vitest tests.

**Tech Stack:** TypeScript, React, Vite+ (`vp`), Vitest, `@testing-library/react`

**Spec:** `docs/superpowers/specs/2026-11-24-credentials-details-i18n-design.md`

## Global Constraints

- Must pass `vp check` (lint and TypeScript type checking) with zero warnings or errors.
- Must pass `vp test run` (vitest unit test suite).
- In `web/src/i18n.tsx`, `zh` defines the key set and `en` is typed against it.
- Backend Python API contracts remain unchanged; translation is performed client-side.

## Review Focus

1. `location_name` when traveling in `TravelSummary`: Must display translated English location name (e.g. "Traveling to Hangzhou West Lake" instead of "Traveling to 杭州西湖").
2. Quota package name in `CreditsPanel`: Must display English names (e.g. "Personal Basic Pack", "Operations Growth Pack") instead of raw Chinese package codes or names.
3. Growth task title in `GrowthTasks`: Checkbox label and ARIA attributes must render translated titles (e.g. "Complete 5 Conversations", "Daily Login").
4. Raw Diagnostics in `DataValue`: String values for messages (`checkin.message`, `daily_chat.message`, `travel.message`, `trial.message`), `error`, `sync_error`, `source` must be localized when English is active.
5. Sub-modals (`Trial`, `Buddy`): Status messages and notice texts must not display untranslated backend Chinese strings.

---

### Task 1: Dictionary Expansion in `web/src/i18n.tsx`

**Files:**
- Modify: `web/src/i18n.tsx:3503-3670`
- Test: `web/src/i18n.test.tsx`

**Interfaces:**
- Consumes: `backendMessageMap` in `web/src/i18n.tsx`
- Produces: Expanded `backendMessageMap` with location names, package names, growth tasks, and sync restriction phrases.

- [ ] **Step 1: Write tests for newly mapped messages in `web/src/i18n.test.tsx`**

Add tests ensuring `localizeMessage` translates locations, quota packages, growth tasks, and restrictions:

```typescript
it("localizes dynamic travel locations, packages, growth tasks and restrictions", () => {
  act(() => chooseLanguage("en"));
  expect(localizeMessage("杭州西湖")).toBe("Hangzhou West Lake");
  expect(localizeMessage("北京")).toBe("Beijing");
  expect(localizeMessage("个人版基础包")).toBe("Personal Basic Pack");
  expect(localizeMessage("运营裂变包")).toBe("Operations Growth Pack");
  expect(localizeMessage("完成 5 次对话")).toBe("Complete 5 Conversations");
  expect(localizeMessage("每日登录")).toBe("Daily Login");
  expect(localizeMessage("上游限制 11140")).toBe("Upstream restriction 11140");
  act(() => chooseLanguage("system"));
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd web && ./node_modules/.bin/vp test run src/i18n.test.tsx`
Expected: FAIL with unmapped strings returning Chinese originals.

- [ ] **Step 3: Expand `backendMessageMap` in `web/src/i18n.tsx`**

Add the following mappings to `backendMessageMap`:
- **Locations**:
  - `"杭州西湖": "Hangzhou West Lake"`
  - `"厦门鼓浪屿": "Xiamen Gulangyu Island"`
  - `"大理洱海": "Dali Erhai Lake"`
  - `"成都宽窄巷子": "Chengdu Kuanzhai Alley"`
  - `"青岛栈桥": "Qingdao Zhanqiao Pier"`
  - `"北京": "Beijing"`
  - `"深圳": "Shenzhen"`
  - `"上海": "Shanghai"`
  - `"广州": "Guangzhou"`
- **Quota Packages**:
  - `"个人版基础包": "Personal Basic Pack"`
  - `"免费体验额度": "Free Trial Quota"`
  - `"个人版拉新权益包": "Personal Referral Pack"`
  - `"个人版国内运营裂变包": "Personal Growth Pack"`
  - `"运营裂变包": "Operations Growth Pack"`
  - `"体验版": "Trial Edition"`
  - `"个人体验版": "Personal Trial Edition"`
  - `"活动奖励": "Event Reward"`
  - `"企业配额": "Enterprise Quota"`
  - `"拉新权益": "Referral Benefits"`
- **Growth Tasks**:
  - `"完成 5 次对话": "Complete 5 Conversations"`
  - `"在 Buddy 应用中聊一次": "Chat Once in Buddy App"`
  - `"创建 1 个自动化任务": "Create 1 Automation Task"`
  - `"使用 5 次模板": "Use Templates 5 Times"`
  - `"使用 1 次技能": "Use Skills Once"`
  - `"完成 1 次小程序对话": "Complete 1 Mini-Program Chat"`
  - `"领取首只 Buddy": "Claim First Buddy"`
  - `"每日登录": "Daily Login"`
- **Restrictions & Transport**:
  - `"上游限制": "Upstream restriction"`
  - `"官方拒绝派遣：该地点暂时不可用": "Official dispatch rejected: Location temporarily unavailable"`
  - `"写超时重放": "Write timeout replay"`
  - `"建连失败": "Connection failed"`
  - `"网络错误": "Network error"`

- [ ] **Step 4: Run test to verify it passes**

Run: `cd web && ./node_modules/.bin/vp test run src/i18n.test.tsx`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add web/src/i18n.tsx web/src/i18n.test.tsx
git commit -m "feat(i18n): expand backendMessageMap with locations, packages, tasks and restrictions"
```

---

### Task 2: Dynamic Value Localization in `web/src/values.tsx`

**Files:**
- Modify: `web/src/values.tsx:507-527`
- Test: `web/src/fields.test.tsx`

**Interfaces:**
- Consumes: `localizeMessage` from `./i18n`
- Produces: Localized string values in `DataValue`

- [ ] **Step 1: Write test for string value localization in `web/src/fields.test.tsx`**

```typescript
it("localizes message, error, source, and location strings in English mode", () => {
  chooseLanguage("en");
  const { container } = render(<DataValue name="message" value="今日已签到" />);
  expect(container.textContent).toBe("Already checked in today");
  const pkg = render(<DataValue name="source" value="个人版订阅套餐" />);
  expect(pkg.container.textContent).toBe("Personal Subscription Plan");
  chooseLanguage("system");
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `cd web && ./node_modules/.bin/vp test run src/fields.test.tsx`
Expected: FAIL (renders raw Chinese strings).

- [ ] **Step 3: Update `DataValue` in `web/src/values.tsx`**

Import `localizeMessage` from `./i18n`. In the `typeof value === "string"` branch of `DataValue`:
If `label` is not resolved by existing profile/status/phase/state maps:
Check if `currentLanguage() === "en"`:
Return `<span className={s.valueText}>{label ?? (localizeMessage(value) || value || "—")}</span>`.

- [ ] **Step 4: Run test to verify it passes**

Run: `cd web && ./node_modules/.bin/vp test run src/fields.test.tsx`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add web/src/values.tsx web/src/fields.test.tsx
git commit -m "feat(values): localize diagnostic string values in DataValue"
```

---

### Task 3: Travel Location Localization in `web/src/Travel.tsx`

**Files:**
- Modify: `web/src/Travel.tsx:1-22`
- Test: `web/src/automation.test.tsx`

**Interfaces:**
- Consumes: `localizeMessage` from `./i18n`
- Produces: Localized location name in `TravelSummary`

- [ ] **Step 1: Write test for travel location localization in `web/src/automation.test.tsx`**

Test that `TravelSummary` with `location_name: "杭州西湖"` displays `"Traveling to Hangzhou West Lake"` when language is `"en"`.

- [ ] **Step 2: Run test to verify it fails**

Run: `cd web && ./node_modules/.bin/vp test run src/automation.test.tsx`
Expected: FAIL (renders `"Traveling to 杭州西湖"`).

- [ ] **Step 3: Implement localization in `web/src/Travel.tsx`**

Import `localizeMessage` from `./i18n`.
In `TravelSummary`:
```typescript
{typeof trip.location_name === "string" && trip.location_name && (
  <small>{translate("tasks.travel.location", { name: localizeMessage(trip.location_name) })}</small>
)}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `cd web && ./node_modules/.bin/vp test run src/automation.test.tsx`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add web/src/Travel.tsx web/src/automation.test.tsx
git commit -m "feat(travel): localize travel location names in TravelSummary"
```

---

### Task 4: Growth Tasks Localization & Formatting in `web/src/GrowthTasks.tsx`

**Files:**
- Modify: `web/src/GrowthTasks.tsx:1-85, 235-285`
- Test: `web/src/growth.test.tsx`

**Interfaces:**
- Consumes: `localizeMessage`, `currentLanguage` from `./i18n`
- Produces: Localized growth task titles and proper English punctuation in `GrowthTasks`

- [ ] **Step 1: Write test for growth task title localization in `web/src/growth.test.tsx`**

Test that rendered growth task checkbox label displays `"Complete 5 Conversations"` instead of `"完成 5 次对话"` when language is `"en"`.

- [ ] **Step 2: Run test to verify it fails**

Run: `cd web && ./node_modules/.bin/vp test run src/growth.test.tsx`
Expected: FAIL.

- [ ] **Step 3: Implement changes in `web/src/GrowthTasks.tsx`**

1. Import `currentLanguage`, `localizeMessage` from `./i18n`.
2. In `describeGrowth`:
   ```typescript
   export function describeGrowth(item: RecordValue): string {
     const title = text(localizeMessage(item.title) || item.title ?? item.task_code);
     return translate("tasks.growth.execute", { title });
   }
   ```
3. In `summary(job)`:
   - Wrap `results[0].message` with `localizeMessage`.
   - In `failed.map(...)`: wrap `row.message` with `localizeMessage`.
   - Replace hardcoded Chinese parentheses and commas with language-aware separators:
     ```typescript
     const lParen = currentLanguage() === "en" ? " (" : "（";
     const rParen = currentLanguage() === "en" ? ")" : "）";
     const sep = currentLanguage() === "en" ? ", " : "，";
     ```
4. In JSX render:
   - Checkbox label: `{localizeMessage(task.title)}`.
   - ARIA labels (`tasks.growth.autoTaskAria`, `tasks.growth.oneClickAria`): pass `localizeMessage(task.title)`.

- [ ] **Step 4: Run test to verify it passes**

Run: `cd web && ./node_modules/.bin/vp test run src/growth.test.tsx`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add web/src/GrowthTasks.tsx web/src/growth.test.tsx
git commit -m "feat(growth): localize task titles and punctuation in GrowthTasks"
```

---

### Task 5: Sub-modals Localization in `web/src/Trial.tsx` & `web/src/Buddy.tsx`

**Files:**
- Modify: `web/src/Trial.tsx:1-135`, `web/src/Buddy.tsx:1-100`
- Test: `web/src/trial.test.tsx`, `web/src/buddy.test.tsx`

**Interfaces:**
- Consumes: `localizeMessage`, `currentLanguage` from `./i18n`
- Produces: Localized messages in Trial and Buddy drawers

- [ ] **Step 1: Write tests for Trial and Buddy drawers message localization**

Add test assertions in `web/src/trial.test.tsx` and `web/src/buddy.test.tsx` verifying that messages like `"体验积分已领取"` or `"Buddy 空闲"` display localized English text.

- [ ] **Step 2: Run tests to verify failure**

Run: `cd web && ./node_modules/.bin/vp test run src/trial.test.tsx src/buddy.test.tsx`
Expected: FAIL.

- [ ] **Step 3: Update `Trial.tsx` and `Buddy.tsx`**

1. In `Trial.tsx`:
   - Import `localizeMessage` from `./i18n`.
   - Line 121: `{!failed && <p>{localizeMessage(status.message)}</p>}`.
   - Line 130: `<ErrorNotice message={error ?? (failed ? localizeMessage(status.message) : null)} />`.
2. In `Buddy.tsx`:
   - Import `localizeMessage`, `currentLanguage` from `./i18n`.
   - Line 85: Use `currentLanguage() === "en" ? "; " : "；"`.
   - Line 96: `<p role="status">{localizeMessage(text(status.message))}</p>`.

- [ ] **Step 4: Run tests to verify they pass**

Run: `cd web && ./node_modules/.bin/vp test run src/trial.test.tsx src/buddy.test.tsx`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add web/src/Trial.tsx web/src/Buddy.tsx web/src/trial.test.tsx web/src/buddy.test.tsx
git commit -m "feat(drawers): localize status messages in Trial and Buddy drawers"
```

---

### Task 6: Cooldowns Tab Enhancements in `web/src/pages/Credentials.tsx`

**Files:**
- Modify: `web/src/pages/Credentials.tsx:1812-1834`
- Test: `web/src/enhancements.test.tsx`

**Interfaces:**
- Consumes: `liveDetail.cooldowns` in `Credentials.tsx`
- Produces: Active cooldowns list rendered in the "Bindings & Cooldowns" tab

- [ ] **Step 1: Write test for Cooldowns tab content**

In `web/src/enhancements.test.tsx`, add a test opening Tab "Bindings & Cooldowns" for a credential with active cooldowns and verifying that both bindings and the model cooldown countdown are visible.

- [ ] **Step 2: Run test to verify failure**

Run: `cd web && ./node_modules/.bin/vp test run src/enhancements.test.tsx`
Expected: FAIL (cooldowns not rendered in Tab cooldowns).

- [ ] **Step 3: Implement active cooldowns in `detail.tab === "cooldowns"`**

In `detail.tab === "cooldowns"` of `web/src/pages/Credentials.tsx`:
Add a section displaying active model cooldowns from `liveDetail.cooldowns` (with model name, remaining seconds / expiry) if present, or `credentials.card.noCooldown` if empty.

- [ ] **Step 4: Run test to verify it passes**

Run: `cd web && ./node_modules/.bin/vp test run src/enhancements.test.tsx`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add web/src/pages/Credentials.tsx web/src/enhancements.test.tsx
git commit -m "feat(credentials): render active model cooldowns in Bindings & Cooldowns tab"
```

---

### Task 7: Full Details Modal i18n Verification Suite

**Files:**
- Create: `web/src/credentialsDetails.i18n.test.tsx`

**Interfaces:**
- Consumes: `Credentials` component, `chooseLanguage("en")`
- Produces: Regression test verifying 0 Chinese characters across all 5 detail tabs and drawers.

- [ ] **Step 1: Write the full i18n verification test**

Create `web/src/credentialsDetails.i18n.test.tsx`:
- Render `<Credentials />` with language set to `"en"`.
- Mock a credential with rich data (all features: checkin, travel, daily chat, trial, growth tasks, usage stats, credits packages, bindings, cooldowns).
- Click Details drawer.
- Navigate sequentially through all 5 tabs:
  - `Overview & Requests`
  - `Official Quota`
  - `Automation`
  - `Bindings & Cooldowns`
  - `Raw Diagnostics`
- For each tab, assert that regex `/[\u4e00-\u9fff]/` matches zero characters in `screen.getByRole("dialog").textContent`.

- [ ] **Step 2: Run verification test**

Run: `cd web && ./node_modules/.bin/vp test run src/credentialsDetails.i18n.test.tsx`
Expected: PASS.

- [ ] **Step 3: Run full web test suite and type check**

Run:
```bash
cd web
./node_modules/.bin/vp check
./node_modules/.bin/vp test run
```
Expected: PASS with 0 errors across all test files.

- [ ] **Step 4: Commit**

```bash
git add web/src/credentialsDetails.i18n.test.tsx
git commit -m "test(credentials): add comprehensive i18n test for credentials details modal"
```
