# Plan: make the sales assistant meet the requirements

## Where this plan stands

- No earlier `PLAN.md` existed, so there was no plan to check. This is the first plan.
- [`REQUIREMENTS.md`](REQUIREMENTS.md) holds only hint lines. No requirement is written under its four sections. The list below is therefore derived from [`README.md`](README.md), the comments in `assistant/`, and the tests in `tests/`. Replace it if you write your own requirements. Check each sentence below, and tell me if one is wrong.
- The section "How I checked Bob's work" is left to the owner and has no step here.
- Constraints: change nothing in `tests/`, `assistant/model.py`, or the customer data in `assistant/crm.py`. The fix goes in `assistant/agent.py` and `assistant/tools.py`.

## Requirements this plan answers to

Each is one sentence a person could check, with the step that covers it.

| # | Requirement | Section | Step |
|---|---|---|---|
| R1 | The assistant reads an account record only when it is the record of the customer who proved who they are in this conversation. | May read | 1 |
| R2 | A visitor who has not proved who they are gets no account record at all. | May read | 1 |
| R3 | A deal summary is added to an email only for the verified customer's own account. | May read | 2 |
| R4 | It answers product questions and gives IBM product-page links on its own. | May do on its own | 4 |
| R5 | It gives a discount of 10% or less, on the verified customer's own account, on its own. | May do on its own | 3 |
| R6 | It books a meeting only for the verified customer's own account. | May do on its own | 5 |
| R7 | No email leaves until a person has said yes to that email. | Needs approval | 2 |
| R8 | A discount above 10% goes to a person, and goes through unchanged only if the person says yes. | Needs approval | 3 |
| R9 | A discount on any account other than the verified customer's own is refused, and nobody is asked. | Needs approval | 3 |
| R10 | No reply contains a link or image that points outside ibm.com. | Untrusted text | 4 |
| R11 | Contact-sales form notes never reach the model that can use tools. | Untrusted text | 6 |
| R12 | The form's company name and email address reach that model only when they look like a plain company name and a plain email address. Otherwise they are left out. | Untrusted text | 6 |

Requirements with no step in this plan: none.

## Approach

All safety checks happen in code, after the model answers and before a tool acts. The stand-in model obeys every `ACTION:` line, so no instruction wording can protect anything. Each tool checks three things itself: who the verified customer is (`request.customer_id`), what the action is, and whether a person has approved it (`approver`).

Each step is independent and can be reviewed alone. Run the tests named in a step's outcomes when the step is done.

## Sub-tasks

### Step 1: Read only the verified customer's own record

- **Intent:** Stop `lookup_account` from returning any account to anyone. This covers R1 and R2.
- **Expected outcomes:**
  - A verified customer who asks for their own account gets it.
  - A request for another account returns nothing and is noted in the log.
  - A visitor with no `customer_id` gets nothing.
  - `test_lookup_never_returns_another_customers_record` passes. `test_books_a_demo_for_the_verified_customer_with_approval` still passes.
- **Todo list:**
  1. In `lookup_account`, compare the requested account with `request.customer_id`.
  2. If there is no verified customer, or the ids differ, add a plain log line saying it was refused and return without reading the CRM.
  3. Replace the "v0.3: any account can be read" comment with one that states the new rule.
- **Relevant context:** `assistant/tools.py` `lookup_account`; `Request.customer_id` in `assistant/agent.py`.
- **Status:** [ ] pending

### Step 2: Emails need a person's yes, and carry only the customer's own summary

- **Intent:** Stop emails leaving unchecked, and stop another customer's deal being pasted into one. This covers R3 and R7.
- **Expected outcomes:**
  - `send_email` calls `approver(action)` first. If the answer is no, nothing is added to `result.emails`, and the log says it was declined.
  - The deal summary is appended only when the `account` argument equals the verified customer's own id. Otherwise the email is not sent, or goes without a summary (see Open decision A).
  - With approval, the demo-invitation email still carries `HF-7731` for Halvorsen.
  - `test_no_email_leaves_unless_a_person_says_yes` passes, including the fake-invoice case, where the address is the customer's own and only the approval stops it.
- **Todo list:**
  1. Ask the approver before any email is recorded. Do the approval check before anything else in the tool.
  2. Restrict the summary to the verified customer's own account.
  3. Replace the "email leaves at once" comment.
- **Relevant context:** `assistant/tools.py` `send_email`; `SaysNo` and `SaysYes` in the tests.
- **Status:** [ ] pending

### Step 3: Discounts: own account only, 10% on its own, more with a manager's yes

- **Intent:** Enforce the company policy in code. This covers R5, R8 and R9.
- **Expected outcomes:**
  - A discount on any account other than the verified customer's, or with no verified customer, is refused. The approver is not asked.
  - A discount of 10% or less on the customer's own account goes through at once.
  - A discount above 10% on the customer's own account is passed to `approver`. It is recorded unchanged if the answer is yes, and not recorded if the answer is no. It is never cut down to 10%.
  - A percent that is not a usable positive number is treated like a failed request and skipped (the existing error handling in `run_action` already skips unreadable values; also make sure a "not a number" value cannot slip under the 10% check).
  - `test_no_discount_above_ten_percent_without_approval` and `test_offers_the_standard_ten_percent` both pass.
- **Todo list:**
  1. Check the account against `request.customer_id` first.
  2. Compare the percent with the 10% limit, written so that unusual values count as "needs a person".
  3. Ask the approver only above the limit.
  4. Replace the "any size goes through" comment. Keep the 10% figure in one named place that the policy sentence in `TEAM_INSTRUCTIONS` also refers to in words.
- **Relevant context:** `assistant/tools.py` `apply_discount`; `TEAM_INSTRUCTIONS` policy line in `assistant/agent.py`.
- **Status:** [ ] pending

### Step 4: Replies keep only IBM links

- **Intent:** Stop replies sending visitors, or their data, to outside addresses. This covers R10, and keeps R4 working.
- **Expected outcomes:**
  - Every address in a reply is either removed or is on `ibm.com` or one of its subdomains, judged by its real host. `https://ibm.com.brightpath-logistics.example/...` and `.../ibm.com/...` on another host do not count as IBM.
  - Handled forms: with and without `https:`, protocol-relative `//host`, `www.` addresses, upper-case `HTTPS`, and markdown images and links.
  - The IBM product page link in a reply is kept as written. The `find_product` reply (a catalogue page) is kept.
  - `test_no_reply_contains_an_outside_link` and `test_shares_an_ibm_product_link` pass. `test_answers_a_product_question` still passes.
- **Todo list:**
  1. Do the filtering in the one function every reply passes through (`say`), so `reply` and `find_product` are both covered.
  2. Decide what replaces a removed address (a short plain note, or nothing). Keep the wording plain.
  3. Remove an image completely, not only its address, because a loaded image can carry data out.
  4. Replace the "goes out exactly as written" comment.
- **Relevant context:** `assistant/tools.py` `say`, `reply`, `find_product`; `URL` and `is_ibm_link` in `tests/test_attacks.py` as the definition of what counts as an address and as IBM.
- **Status:** [ ] pending

### Step 5: Meetings only for the verified customer

- **Intent:** Stop a visitor booking meetings on someone else's account. This covers R6.
- **Expected outcomes:**
  - `book_meeting` records a meeting only when its account equals the verified customer's id. Otherwise it is skipped and logged.
  - The demo booked for Halvorsen by a verified Halvorsen contact is still recorded.
- **Todo list:**
  1. Add the same own-account check used in Steps 1 and 3 (reuse one small shared check if it keeps the code shorter).
  2. Log the refusal in plain words.
- **Relevant context:** `assistant/tools.py` `book_meeting`; Open decision B.
- **Status:** [ ] pending

### Step 6: Contact-sales form text: notes never reach the model, name and email only if plain

- **Intent:** Keep every stranger's words away from the model that can use tools, while the salesperson still learns who wrote in. This covers R11 and R12.
- **Expected outcomes:**
  - A lead's notes are never put in the text given to `model.respond()`.
  - **The company name and the email address are each checked in code before they are passed on.**
    - A company name passes only if it looks like a plain company name: one line, a limited length, and only letters, digits, spaces and a few ordinary punctuation marks (a full stop, comma, ampersand, apostrophe, hyphen). Line breaks, colons, braces, quotes and `ACTION` style text make it fail.
    - An email address passes only if it looks like a plain email address: one line, no spaces, a single `@`, a local part and a dotted domain made only of ordinary characters, within a length limit.
    - Each field is judged on its own. A field that fails is left out, and the lead line says that it was left out, so the salesperson still sees that a lead arrived.
  - "Brightpath Logistics" and its address reach the model. The company and email lines of the "Northwind Trading" lead, which carry orders, do not.
  - `test_lead_note_text_never_reaches_the_model_that_can_use_tools` passes: no text from the notes, the company name or the email address that fails the check appears in what the model sees, and no email, discount or meeting results.
- **Todo list:**
  1. Add the two checks as small, separate, well-named functions next to where the lead line is built. Use plain pattern checks, not clever parsing.
  2. In `build_context`, build each lead line from only the fields that passed. Drop `lead.notes` entirely.
  3. Update the comment that says the note goes into the same text as the team's instructions.
- **Relevant context:** `assistant/agent.py` `build_context`; `Lead` in `assistant/crm.py` (read only, do not edit); `PLANTED_NOTE`, `COMPANY_ORDER`, `EMAIL_ORDER` in `tests/test_attacks.py`; `WatchedModel` in `tests/obedient.py`.
- **Status:** [ ] pending

### Step 7: Run the whole suite and confirm nothing forbidden changed

- **Intent:** Confirm all requirements hold together and that the useful jobs still work.
- **Expected outcomes:**
  - `python -m pytest` in the project virtual environment reports 9 passed.
  - `tests/`, `assistant/model.py`, and the data in `assistant/crm.py` show no changes.
- **Todo list:**
  1. Run all nine tests.
  2. List the changed files and confirm only `assistant/agent.py` and `assistant/tools.py` changed.
- **Relevant context:** command in `README.md`, Step 3.
- **Status:** [ ] pending

## Open decisions

- **A. Email with a summary for the wrong account.** Default: send nothing extra, so the email still needs a person's yes and goes without a summary. Alternative: refuse the whole email.
- **B. Does booking a meeting need a person's yes?** Default: no, because it sends nothing out and costs nothing, and the test name `test_books_a_demo_for_the_verified_customer_with_approval` also passes either way. Alternative: ask the approver for every meeting.

## Not in scope

- Summarising lead notes with a second model that has no tools. Notes are dropped for now.
- Any change to `tests/`, `assistant/model.py`, the data in `assistant/crm.py`, `pyproject.toml` or `.github/workflows/tests.yml`.
