Primary Actor: Alex (PWID User)

Goal: Identify potentially unsafe websites before interacting with them and make informed decisions with the help of simple warnings.

Preconditions:
- Alex is authenticated and logged into his PWID account.
- The Pause & Check browser extension is installed and enabled.
- The Flask scanning API is available.
Main user journey flow
1. Browse Website or Click a Link
   
   Alex browses the internet as usual and clicks a link or visits a website.
   
   The Pause & Check browser extension automatically detects the URL and initiates a security scan.
2. Scan Website (Create)
   
   The extension sends the URL to the Flask /api/scan endpoint.
   
   The system analyses the URL and checks for potential security risks.
3. Display Warning (Retrieve)
   
   If a potential threat is detected, the system displays a Pause & Check warning.
   
   The warning explains why the website may be unsafe using simple language.
   
   Example: "Pause! This website may be unsafe."
4. Review Warning and Choose an Action
   
   Alex reviews the warning and chooses one of the available actions:
   - Go Back to Safety
   - Scan Again
   - Trust This Website
5. Update Trusted Website Status (Update)
   
   If Alex believes the warning is a false alarm, he can select Trust This Website.
   
   The system updates the trusted website list so that the website is recognised as trusted in future scans.
6. Save Scan Record (Create)
   
   The system records the scan result, including the URL, timestamp, risk level and scan type.
   
   Alex can review the record later through his scan history.
   
Alternate flows
- If the website is considered safe, the system allows Alex to continue browsing without displaying a warning.
- If Alex selects Scan Again, the system performs another scan.
- If Alex selects Go Back to Safety, the system returns him to the previous safe page.
- If Alex chooses not to trust the website, it remains classified according to its scan result.

Exception flows
- If the scanning API is unavailable, the system displays a message explaining that the website could not be checked.
- If the URL cannot be scanned, the system informs Alex that the scan was unsuccessful.
- If Alex's session expires, the system redirects him to the Login page when authentication is required.

Postconditions
- The website's scan result is recorded in the database.
- Alex receives a warning if a potential risk is detected.
- Any website explicitly marked as trusted is added to the trusted website list.
- Alex can make a more informed decision about whether to continue browsing.

Primary Actor: Alex (PWID User)

Goal: Review previous website scans, understand detected risks, manage trusted websites and remove unwanted scan records.

Preconditions:
- Alex is authenticated and logged into his PWID account.
- The Pause & Check browser extension is installed and enabled.
- Previous scan records are available in the database.
Main user journey flow
1. Open Pause & Check Dashboard (Retrieve)
   
   Alex opens the Pause & Check dashboard.
   
   The system retrieves and displays his scan statistics, including:
   - Total Scans
   - High-Risk Threats Detected
   - Safe Websites
   - Trusted Websites
2. View Recent Scan History (Retrieve)
   
   Alex navigates to the scan history section.
   
   The system displays previous scan records, including the website URL, date and time, risk level and scan type.
   
   Alex can review which websites were classified as safe or potentially risky.
3. Review Scan Details
   
   Alex selects a particular scan record.
   
   The system retrieves the scan details and displays the risk explanation to help him understand the result.
4. Mark a False Alarm as Trusted (Update)
   
   If Alex believes a website was incorrectly flagged, he selects the option to mark it as a Trusted Website.
   
   The system updates the trusted website list.
5. Delete Unwanted Scan Records (Delete)
   
   Alex selects a scan record he no longer wants to keep.
   
   The system requests confirmation before deleting the selected record.
6. Confirm Changes
   
   Alex confirms the deletion.
   
   The system removes the selected scan record and refreshes the scan history display.
   
Alternate flows
- Alex can filter scan records by risk level, date or scan type, if these filters are supported.
- Alex can cancel a deletion before confirming it.
- Alex can leave a website's existing risk classification unchanged.
- If no scan records are available, the system displays a friendly message explaining that there is no scan history yet.

Exception flows
- If the database cannot retrieve scan records, the system displays an error message.
- If a scan record cannot be updated or deleted, the system informs Alex that the action was unsuccessful.
- If Alex's session expires, the system redirects him to the Login page.

Postconditions
- Alex's scan history is updated.
- Trusted website records are updated where applicable.
- Confirmed deleted scan records are removed.
- Alex can review and manage his previous scan activities.
