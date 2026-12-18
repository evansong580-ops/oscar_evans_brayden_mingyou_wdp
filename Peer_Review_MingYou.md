# **Peer Reviews**

## **1. Oscar**

**To:** Oscar (Managing Privacy Settings and Monitoring Rules)

### **What went well:**

- The user flow is organised in a logical order, from opening the privacy dashboard to changing settings and applying the updates.
- All four CRUD operations are covered: viewing settings, updating protection levels and rules, adding custom rules, and deleting unwanted rules.
- The three protection levels are described in simple language, helping Alex understand his choices.
- The use case considers privacy and consent by ensuring disabled activities are not monitored.
- Alternate and exception flows cover situations such as invalid rule names, cancelled forms, database errors and expired sessions.

### **What could be improved:**

- The behaviour of each protection level could be explained more clearly, especially what happens when a possible threat is detected.
- The flow could explain whether duplicate custom rules are allowed and how the system handles them.
- The active-check count is mentioned, but it is not clear exactly what is included in the count.
- The Flask API details in the final step could be separated from the user journey so the flow focuses more on Alex's actions and what he sees.

### **Suggestions:**

- Add a short confirmation screen showing the final protection level and enabled rules before applying the changes.
- Include validation to prevent duplicate or unclear custom rule names.
- Give a simple example of how Strict protection, Gentle nudge and Manual only respond to a suspicious activity.

### **Overall:**

Overall, Oscar's use case is clear and gives Alex good control over his privacy settings. It has strong CRUD coverage and useful error handling. With clearer explanations of protection-level behaviour and a little more detail on rule validation, the flow would be even stronger.

## **2. Evans**

**To:** Evans (Scam Practice Hub and Trusted Supporter / MINDS Staff Scenario Management)

### **What went well:**

- The Scam Practice Hub flow is easy to follow, from entering the hub to completing a mission and receiving feedback.
- Accessibility is considered through large text, minimal clutter and the Listen Aloud feature.
- The retry option and supportive feedback help Alex learn from incorrect answers without feeling discouraged.
- The progress system gives Alex a clear outcome through mastery scores, badges and recommended next missions.
- The scenario-management use case covers CRUD operations, including creating, viewing, editing and deleting scenarios.
- The bulk-upload process includes validation and a preview before importing scenarios.

### **What could be improved:**

- The way the Delivery Mastery Score is calculated and how the Delivery Pro badge is earned are not explained.
- The effect of choosing Try Again on the first attempt and the mastery score could be clearer.
- The flow does not explain what happens if the system fails to save Alex's progress after a mission.
- The bulk-upload flow could explain how the system handles a file where only some rows contain errors.
- The permissions for publishing a scenario to a linked PWID account or the Global MINDS Library could be clearer.

### **Suggestions:**

- State the requirements for earning a badge and explain how each correct or incorrect answer affects the mastery score.
- Add an error flow for failed progress saving, with a clear retry option.
- Explain whether staff can correct invalid rows and upload them again, or import only valid rows.
- Include a confirmation step before deleting a scenario and explain whether duplicate scenarios are detected.

### **Overall:**

Overall, Evans has developed detailed flows for both learners and staff. The use cases show good attention to accessibility, encouragement and content management. Clarifying the scoring system, upload errors and user permissions would make the flows more complete.

## **3. Brayden**

**To:** Brayden (PWID Requesting Help When Unsure About Online Activities)

### **What went well:**

- The flow follows a clear sequence, from creating a help request to receiving a response and checking its status.
- All four CRUD operations are represented through viewing, creating, updating and cancelling help requests.
- The consent step is a strong feature because Alex decides whether Sarah should receive his request.
- The category choices make it easier for Alex to explain what he needs help with.
- Alternate flows cover useful situations, such as saving a request privately, having no linked supporter or waiting for a response.
- Exception flows cover missing information, server problems, notification failure and expired sessions.

### **What could be improved:**

- The steps Sarah follows after receiving a request could be explained in more detail, especially how she marks it In Progress and submits her response.
- It is unclear whether Alex can choose between multiple trusted supporters.
- The behaviour of privately saved requests could be explained more clearly, including whether Alex can share them later.
- Cancelling a request changes its status to Cancelled rather than permanently deleting it, so describing this as Delete may be misleading.
- The flow does not explain whether Sarah is notified when Alex edits a pending request.

### **Suggestions:**

- Add the supporter's response steps, including how Sarah updates the request status and sends her advice.
- Explain how Alex selects a supporter if more than one is linked to his account.
- Clarify that cancellation changes the request status to Cancelled, and explain whether the record remains available in the history.
- Add a notification to Sarah when Alex changes the details of a request she has already opened.

### **Overall:**

Overall, Brayden's use case is detailed and gives Alex a useful way to seek help while maintaining control over his information. The consent and request-tracking features are particularly strong. More detail about the supporter's side and the handling of private, edited and cancelled requests would improve the completeness of the flow.
