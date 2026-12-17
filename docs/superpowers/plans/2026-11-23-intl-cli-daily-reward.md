# Enable Daily 30-Credit Activity Reward for International CLI Accounts (`intl-cli`)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Enable automated daily active reward claiming (30 credits) for international CodeBuddy CLI accounts (`intl-cli`) in `codebuddy2api` by updating profile capability gating, integrating telemetry reporting, and adding test coverage.

**Architecture:** 
1. Expand `app.daily_chat.supported(profile)` and `app.model_policy.credential_auto_daily_chat(config, entry)` to include `intl-cli` alongside `intl-work`.
2. Enhance `daily_chat.perform` to report desktop telemetry (`chat_request_send`) via `growth_events.report_chat_activity` during conversation execution for international accounts.
3. Update unit and regression tests in `tests/test_daily_chat.py` and verify end-to-end integration with the existing Python virtual environment.

**Tech Stack:** Python 3.13+, FastAPI, httpx, SQLite, Pytest.

**Spec:** Allow accounts authenticated via CodeBuddy CLI (`domain: www.codebuddy.ai`, profile `intl-cli`) to participate in daily active conversation and telemetry reporting so Tencent awards the daily 30-credit bonus pack (`TCACA_code_007`), matching `intl-work` capabilities.

## Global Constraints

- Do not alter existing behavior or support for `intl-work`, `cn-work`, or `cn-cli`.
- Keep the once-per-day idempotency and durable reservation in `control_store`.
- Maintain credential privacy: do not leak tokens, uids, or raw upstream errors in audit logs or public API views.
- All backend tests in `tests/test_daily_chat.py` must pass with zero failures.

## Review Focus

1. **Profile Compatibility**: `daily_chat.supported("intl-cli")` must return `True`; domestic profiles (`cn-cli`, `cn-work`) must remain `False`.
2. **Policy Configuration**: `model_policy.credential_auto_daily_chat` must return `True` when enabled for `intl-cli` accounts.
3. **Telemetry & Conversation Execution**: `daily_chat.perform` must successfully invoke the conversation turn or report telemetry without raising unhandled exceptions when given an `intl-cli` credential.
4. **API and Management Guard**: `admin_set_auto_daily_chat` in `gateway_management.py` must permit toggling `auto_daily_chat` for `intl-cli` accounts without raising `ValueError`.
5. **No Regressions**: Existing 47 tests in `tests/test_daily_chat.py` must continue to pass.

---

### Task 1: Update Daily Chat Profile Gating and Messaging

**Files:**
- Modify: `app/daily_chat.py`
- Test: `tests/test_daily_chat.py`

- [ ] **Step 1: Write failing test in `tests/test_daily_chat.py`**
  Update `test_only_international_workbuddy_accounts_are_supported` to `test_international_accounts_are_supported` in `tests/test_daily_chat.py` to assert that both `intl-work` and `intl-cli` are supported, while `cn-cli` and `cn-work` remain unsupported:
  ```python
  def test_international_accounts_are_supported(self):
      self.assertTrue(daily_chat.supported("intl-work"))
      self.assertTrue(daily_chat.supported("intl-cli"))
      for profile in ("cn-cli", "cn-work"):
          self.assertFalse(daily_chat.supported(profile), profile)
      self.assertTrue(daily_chat.unavailable()["skipped"])
  ```

- [ ] **Step 2: Run test to confirm failure**
  Run: `/home/ubuntu/projects/codebuddy2api/.venv/bin/pytest tests/test_daily_chat.py -k "test_international_accounts_are_supported"`
  Expected: Fails because `daily_chat.supported("intl-cli")` is currently `False`.

- [ ] **Step 3: Update `app/daily_chat.py`**
  Modify `daily_chat.py`:
  - Update `supported(profile)`:
    ```python
    def supported(profile):
        return profile in ("intl-work", "intl-cli")
    ```
  - Update message in `_MESSAGES["unsupported"]`:
    `"活跃打卡仅适用于国际版账号（WorkBuddy / CodeBuddy），国内账号不适用"`

- [ ] **Step 4: Re-run test to confirm pass**
  Run: `/home/ubuntu/projects/codebuddy2api/.venv/bin/pytest tests/test_daily_chat.py -k "test_international_accounts_are_supported"`
  Expected: Pass.

- [ ] **Step 5: Commit changes**
  Run:
  ```bash
  git add app/daily_chat.py tests/test_daily_chat.py
  git commit -m "feat(daily-chat): support intl-cli profile for daily activity rewards"
  ```

---

### Task 2: Update Model Policy and Management Permission Checks

**Files:**
- Modify: `app/model_policy.py`
- Modify: `app/gateway_management.py`
- Test: `tests/test_daily_chat.py`

- [ ] **Step 1: Write test for policy and management auto-toggle with `intl-cli`**
  In `tests/test_daily_chat.py`, add a test asserting that an `intl-cli` credential can have `auto_daily_chat` enabled through policy:
  ```python
  def test_intl_cli_credential_auto_daily_chat_toggle(self):
      cli_entry = {"id": "/creds/cli.info", "account_key": "key-cli-1", "profile": "intl-cli"}
      config = {"policy": {"credentials": {"key-cli-1": {"auto_daily_chat": True}}}}
      self.assertTrue(converter.model_policy.credential_auto_daily_chat(config, cli_entry))
  ```

- [ ] **Step 2: Run test to confirm failure**
  Run: `/home/ubuntu/projects/codebuddy2api/.venv/bin/pytest tests/test_daily_chat.py -k "test_intl_cli_credential_auto_daily_chat_toggle"`
  Expected: Fails because `model_policy.credential_auto_daily_chat` hardcodes `entry.get("profile") == "intl-work"`.

- [ ] **Step 3: Update `app/model_policy.py`**
  In `app/model_policy.py:credential_auto_daily_chat`:
  Replace:
  ```python
  supported = entry.get("profile") == "intl-work"
  ```
  With:
  ```python
  from . import daily_chat
  supported = daily_chat.supported(entry.get("profile"))
  ```

- [ ] **Step 4: Update `app/gateway_management.py` error message**
  In `app/gateway_management.py:admin_set_auto_daily_chat`:
  Update validation error text:
  ```python
  if enabled and not daily_chat.supported(entry.get("profile")):
      raise ValueError("活跃打卡仅适用于国际版账号，国内账号不适用")
  ```

- [ ] **Step 5: Re-run test to confirm pass**
  Run: `/home/ubuntu/projects/codebuddy2api/.venv/bin/pytest tests/test_daily_chat.py -k "test_intl_cli_credential_auto_daily_chat_toggle"`
  Expected: Pass.

- [ ] **Step 6: Commit changes**
  Run:
  ```bash
  git add app/model_policy.py app/gateway_management.py tests/test_daily_chat.py
  git commit -m "feat(policy): allow intl-cli credentials to enable auto_daily_chat"
  ```

---

### Task 3: Attach Telemetry Reporting to Daily Activity Flow

**Files:**
- Modify: `app/daily_chat.py`
- Test: `tests/test_daily_chat.py`

- [ ] **Step 1: Write test verifying telemetry reporting during conversation turn**
  In `tests/test_daily_chat.py`, add a test verifying that `growth_events.report_chat_activity` is called (or safely attempted) during `perform`:
  ```python
  def test_daily_chat_reports_telemetry_activity(self):
      with patch("app.growth_events.report_chat_activity") as mock_report:
          self.turn(self.intl)
          mock_report.assert_called()
  ```

- [ ] **Step 2: Run test to confirm failure**
  Run: `/home/ubuntu/projects/codebuddy2api/.venv/bin/pytest tests/test_daily_chat.py -k "test_daily_chat_reports_telemetry_activity"`
  Expected: Fails because `daily_chat.perform` currently does not call `growth_events.report_chat_activity`.

- [ ] **Step 3: Implement telemetry trigger in `app/daily_chat.py`**
  In `app/daily_chat.py:perform`, after `create_conversation`:
  ```python
  from . import growth_events
  try:
      growth_events.report_chat_activity(HOST, token, uid, conversation_id, domain=domain or "www.workbuddy.ai")
  except Exception:
      pass  # Non-fatal telemetry failure
  ```

- [ ] **Step 4: Re-run test to confirm pass**
  Run: `/home/ubuntu/projects/codebuddy2api/.venv/bin/pytest tests/test_daily_chat.py -k "test_daily_chat_reports_telemetry_activity"`
  Expected: Pass.

- [ ] **Step 5: Commit changes**
  Run:
  ```bash
  git add app/daily_chat.py tests/test_daily_chat.py
  git commit -m "feat(daily-chat): report desktop chat telemetry during daily activity turn"
  ```

---

### Task 4: Full Regression Testing and Verification

**Files:**
- Test: `tests/test_daily_chat.py`
- Test: `tests/test_credential_actions.py`
- Test: `tests/test_credential_automation.py`

- [ ] **Step 1: Run full test suite for daily chat and credentials**
  Run:
  ```bash
  /home/ubuntu/projects/codebuddy2api/.venv/bin/pytest tests/test_daily_chat.py tests/test_credential_automation.py
  ```
  Expected: All tests pass with 0 failures.

- [ ] **Step 2: Verify git status and clean working tree**
  Run: `git status`
  Confirm all changes are committed on branch `dev`.
