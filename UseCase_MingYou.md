# Use Case 1: Scanning Websites and Detecting Threats

**Primary Actor:** Alex (PWID User)

**Goal:** To check if a website may be unsafe before using it and make better decisions with the help of simple warnings.

**Preconditions:**
- Alex is logged in to his PWID account.
- The Pause & Check browser extension is installed and turned on.

## Main User Journey Flow

**1. Browse a Website or Click a Link**

Alex browses the internet as usual and visits a website or clicks a link.

The Pause & Check browser extension detects the website URL and starts a security scan automatically.

**2. Scan Website (Create)**

The extension sends the URL to the Flask `/api/scan` endpoint.

The system checks the URL for possible security risks.

**3. Display Warning (Read)**

If a possible threat is found, the system displays a Pause & Check warning.

The warning explains the risk using simple and easy-to-understand language.

Example: "Pause! This website may be unsafe."

**4. Review Warning and Choose an Action**

Alex reads the warning and chooses one of the following actions:
- Go Back to Safety
- Scan Again
- Trust This Website

**5. Update Trusted Website List (Update)**

If Alex believes the warning is incorrect, he can select **Trust This Website**.

The system adds the website to the trusted website list so it will be recognised as trusted in future scans.

**6. Save Scan Record (Create)**

The system saves the scan result, including:
- Website URL
- Date and time
- Risk level
- Scan type

Alex can view this record later in his scan history.

## Alternate Flows

- If the website is safe, Alex can continue browsing without seeing a warning.
- If Alex selects **Scan Again**, the system scans the website again.
- If Alex selects **Go Back to Safety**, the system returns him to the previous safe page.
- If Alex does not choose to trust the website, its risk level stays the same.

## Exception Flows

- If the scanning API is unavailable, the system displays a message saying that the website could not be checked.
- If the URL cannot be scanned, the system informs Alex that the scan was unsuccessful.
- If Alex's session expires, the system redirects him to the Login page when login is needed.

## Postconditions

- The scan result is saved in the database.
- Alex receives a warning if a possible threat is found.
- Any website marked as trusted is added to the trusted website list.
- Alex can make a better decision about whether to visit the website.

---

# Use Case 2: Viewing Scan History and Managing Trusted Websites

**Primary Actor:** Alex (PWID User)

**Goal:** To view previous website scans, understand possible risks, manage trusted websites and delete unwanted scan records.

**Preconditions:**
- Alex is logged in to his PWID account.
- The Pause & Check browser extension is installed and turned on.
- Previous scan records are available in the database.

## Main User Journey Flow

**1. Open Pause & Check Dashboard (Read)**

Alex opens the Pause & Check dashboard.

The system displays his scan statistics, including:
- Total Scans
- High-Risk Threats Detected
- Safe Websites
- Trusted Websites

**2. View Recent Scan History (Read)**

Alex opens the scan history section.

The system displays previous scan records, including the website URL, date and time, risk level and scan type.

Alex can check which websites were marked as safe or potentially unsafe.

**3. View Scan Details (Read)**

Alex selects a scan record.

The system displays more details about the scan, including an explanation of the risk.

This helps Alex understand why the website was marked as potentially unsafe.

**4. Mark a Website as Trusted (Update)**

If Alex believes a website was marked as unsafe by mistake, he can choose to mark it as trusted.

The system updates the trusted website list.

**5. Delete Unwanted Scan Records (Delete)**

Alex selects a scan record that he wants to delete.

The system asks Alex to confirm before deleting the record.

**6. Confirm Changes**

Alex confirms the deletion.

The system deletes the selected scan record and refreshes the scan history.

## Alternate Flows

- Alex can filter scan records by risk level, date or scan type, if these features are available.
- Alex can cancel the deletion before confirming it.
- Alex can leave a website's current risk level unchanged.
- If there are no previous scan records, the system displays a friendly message saying that there is no scan history yet.

## Exception Flows

- If the database cannot load the scan records, the system displays an error message.
- If a scan record cannot be updated or deleted, the system informs Alex that the action was unsuccessful.
- If Alex's session expires, the system redirects him to the Login page.

## Postconditions

- Alex's scan history is updated.
- The trusted website list is updated when changes are made.
- Confirmed scan record deletions are completed.
- Alex can view and manage his previous scan records.
