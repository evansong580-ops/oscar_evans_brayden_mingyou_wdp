# Use Case 1: Managing Privacy Settings and Monitoring Rules

**Primary Actor:** Alex (PWID User)

**Supporting Actor:** SafeMate browser extension / active helper

**Goal:** To control what SafeMate monitors and how it responds to possible online threats, while maintaining privacy and independence.

**Preconditions:**

- Alex is logged in to his PWID account in the proposed system.
- Default monitoring rules are available.
- The helper is connected to SafeMate for automatic monitoring to take effect.

## Main User Journey Flow

**1. Open Circle & Privacy Dashboard (Retrieve)**

Alex selects Circle & Privacy from the navigation menu. The system displays his current protection level, monitoring rules, number of active checks and trusted supporters. Alex can understand what his helper watches without needing technical knowledge.

**2. Choose a Protection Level (Update)**

Alex selects one of the following options under “How should my helper respond?”:

- Strict protection – Pause anything that looks risky.
- Gentle nudge – Give a calm reminder first.
- Manual only – Check only when Alex asks.

Alex selects Gentle nudge. The system updates his preference and displays a confirmation message.

**3. Manage Monitoring Rules (Update)**

Alex reviews the available monitoring rules:

- Suspicious links
- Payment pages
- Copied phone numbers

Alex turns off the Payment pages rule because he does not want the helper to monitor that activity. The system updates the rule and the active-check count.

**4. Add a Custom Monitoring Rule (Create)**

Alex selects “Add a rule” and enters “Unexpected pop-ups” in the monitoring rule form. He selects “Add rule”. The system validates the input, creates the new rule, enables it by default and displays “New monitoring rule added.”

**5. Delete an Unwanted Rule (Delete)**

Alex decides he no longer needs the custom rule. He selects the delete icon beside it. The system removes the custom rule, refreshes the list and displays “Custom rule deleted.” Default rules can be turned off instead of deleted.

**6. Apply Updated Privacy Preferences**

In the proposed Flask implementation, the helper retrieves Alex's current consent rules through `/api/consent-rules/<user_id>` after authenticated, authorised access. Automatic checks respect the enabled rules and selected protection level. The helper does not automatically monitor disabled activities or share information without the relevant consent.

## Alternate Flows

- Alex can select Strict protection if he needs more support, or Manual only if he prefers to request checks himself.
- Alex can turn an existing rule back on at any time.
- Alex can cancel the Add a monitoring rule form without creating a rule.
- If all rules are disabled, automatic monitoring remains inactive and the dashboard shows zero active checks.

## Exception Flows

- If the rule name is empty or contains only spaces, the system prevents the rule from being added.
- If the proposed database cannot save a change, the system informs Alex that it was not saved and allows him to retry.
- If the helper cannot retrieve valid consent settings, it suspends automatic monitoring and escalation until the settings can be verified.
- If Alex's session expires, the proposed system redirects him to Login when authentication is required.

## Postconditions

- Alex's selected protection level and monitoring rules are updated.
- In the final implementation, confirmed changes are stored in the database and applied by the connected helper.
- Deleted custom rules are removed from the monitoring list.
- Alex retains control over how much automatic protection he receives.
