# Use Case 1: PWID Requesting Help When Unsure About Online Activities

**Primary Actor:** Alex (PWID User)

**Secondary Actor:** Sarah (Trusted Supporter)

**Goal:** Allow Alex to easily ask for help when he encounters suspicious or confusing online messages, links or requests. He can explain what he is unsure about, send the request to someone he trusts with his permission, and keep track of the response.

## Preconditions:

- Alex is authenticated and logged into his PWID account.
- Alex has at least one trusted supporter linked to his account.
- The Help Request feature is available.
- The system has access to the trusted supporter's contact information.

## Main User Journey Flow:

**Access Help Request (Retrieve):** From the Home Dashboard, Alex taps the Ask for Help option. The system retrieves and displays his previous help requests, including their current status, and provides an option to create a new request.

**Create a New Help Request (Create):** Alex taps New Help Request. The system displays a simple form with clear options to help him explain his situation. He selects the reason for needing help, such as:
- Suspicious link or website
- Unfamiliar online message
- Someone asking for personal information
- Unusual payment or money request
- Something else he does not understand

**Provide Details:** Alex selects Suspicious Link and adds a short explanation about the message he received. He can also include the message or link as supporting information. The system checks that the required information has been filled in before allowing him to continue.

**Review & Give Consent:** The system displays a summary of Alex's help request and identifies which trusted supporter will receive it. Alex reviews the information and chooses whether he wants to notify Sarah. The system asks for his permission before sharing the request.

**Submit Help Request (Create):** Alex taps Submit Request. The system saves the request in the database and sends a notification to Sarah if Alex has given consent. The request status is set to Pending.

**Track Request Status (Retrieve):** Alex returns to the Help Requests page to check whether Sarah has responded. The system displays the request status, such as Pending, In Progress or Answered.

**Receive Supporter's Response:** Sarah opens the notification, reviews Alex's request and provides a simple explanation or advice. The system saves her response and makes it available for Alex to view.

**Update Existing Request (Update):** If Alex notices that some information is missing or incorrect, he can open his pending request and edit the details. The system validates the changes and updates the saved request.

**Delete or Cancel Request (Delete):** If Alex no longer needs help, he can select Cancel Request. The system asks him to confirm before changing the request status to Cancelled.

## Alternate & Exception Flows:

**Alternate Flow:**
- If Alex does not want to notify Sarah, the system allows him to save the request privately without sending a notification.
- If Alex selects the wrong category, he can return to the form and choose another option before submitting.
- If Alex has no trusted supporter linked to his account, the system informs him and allows him to save the request without sending it.
- If Sarah has not responded, the request remains Pending and Alex can check its status later.
- If Alex tries to edit or cancel a request that has already been answered, the system informs him that the request can no longer be changed.

**Exception Flow:**
- If Alex leaves required fields empty, the system highlights the missing information and asks him to complete it.
- If the system fails to save the request due to a connection or server issue, it displays an error message and allows Alex to try again.
- If Sarah's notification cannot be delivered, the request is still saved and the system informs Alex that the notification was unsuccessful.
- If Alex's session expires or he is not logged in, the system redirects him to the Login page.

## Postconditions:

- Alex's help request and its details are saved in the database.
- Alex can view and track the status of his submitted requests.
- Sarah only receives Alex's request when he has given permission.
- Sarah's response is saved and can be viewed by Alex.
- Updated or cancelled requests are reflected in the database.

**Expected Outcome:**

Alex has a simple and comfortable way to ask for help whenever he is unsure about something online. He can receive guidance from someone he trusts while still having control over his personal information and what gets shared.
