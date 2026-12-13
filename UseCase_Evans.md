## **Use Case 1: PWID Practicing & Building Scam-Spotting Confidence**
***
**Primary Actor:** Alex (PWID User)

**Goal:** Practice identifying fake delivery messages and understand scam red flags and earn a confidence badge.

### **Preconditions:**
***
* At least one active practice scenario exists in the Scam Practice Hub database.

### **Main User Journey Flow:**
***
1. **Enter Practice Hub:** From the Home Dashboard, Alex taps Scam Practice to open the Scam Practice Hub.
2. **Browse & Filter Missions (Retrieve):** The system retrieves and displays Alex's earned badges at the top, a Recommended Next Practice card based on his lowest category mastery score, and a filterable list of mission cards. Alex taps the Delivery category filter and selects Play on the Fake SingPost Parcel mission.
3. **Engage with Scenario:** The screen displays a short SMS example with large text and minimal clutter. Alex taps Listen Aloud to hear the message and then chooses between Looks Safe (Green) or It is a Scam! (Red). He selects It is a Scam!. Then he press the "Try Again" option and he selected the correct answer afterwards. Which display a message "That's right. It looks like a scam."
4. **Receive Feedback:** The system checks Alex's answer and displays supportive feedback with a simple explanation of why the message is a scam such as "Good catch! Real delivery companies never ask for credit card details through random text links."
5. **Update Progress & Unlock Badge (Update):** Alex taps Finish Mission. The system saves his progress, increases his Delivery Mastery Score, unlocks the Delivery Pro badge, and recommends the next practice mission.

### **Alternate & Exception Flows:**
***
* **Alternate Flow:** If Alex selects an incorrect answer, the system provides gentle feedback and allows him to try again. He may also reset a completed mission to replay it, while keeping earned badges. If no matching missions are found, the system displays a friendly message and suggests viewing all available missions.
* **Exception Flow:** If the Listen Aloud feature is unavailable, the system prompts Alex to read the message instead. If his session expires or he is not logged in, the system redirects him to the Login page.

### **Postconditions:**
***
* Alex's quiz attempt, updated mastery score, and unlocked Delivery Pro badge are saved in the database.
* Alex gains practical confidence in spotting delivery scams.

---

## **Use Case 2: Trusted Supporter / MINDS Staff Managing Custom Scam Scenarios**
***
**Primary Actors:** Sarah (Trusted Supporter), MINDS (staff)

**Goal:** Create tailored scam practice scenarios, bulk-upload training modules, and maintain an up-to-date scenario library.

### **Preconditions:**
***
* Sarah or a MINDS staff member is authenticated to edit with scenario management permissions.
* For bulk uploads, the user has a .xlsx or .csv file following the SHIELD Scenario Template format.

### **Main User Journey Flow:**
***
1. **Open & Search Scenario Library (Retrieve):** Sarah opens Manage Practice Scenarios. The system retrieves all accessible scenarios and allows filtering by category and visibility scope.
2. **Create a Custom Scenario (Create):** Sarah taps Add New Scenario and completes the form:
   * **Title:** Fake Bank Officer Call
   * **Category:** Banking
   * **Sample Script:** "Hello, this is DBS Fraud Department. Transfer your money to a safety account now."
   * **Correct Answer:** It is a Scam!
   * **Explanation:** "Real bank officers will never ask you to transfer money to another account."
   * **Scope:** Linked PWID or Global MINDS Library

   She taps Save Scenario, and the system validates and saves the record.
3. **Bulk Upload via Excel Template (Create):** A MINDS staff member selects Upload Excel Template and uploads a file containing new scam scenarios. The system validates the file, previews the results, and imports the records after confirmation.
4. **Edit an Existing Scenario (Update):** Sarah selects Edit, updates the scenario content, and saves the changes.
5. **Remove Outdated or Duplicate Scenarios (Delete):** Sarah selects Delete, confirms the action, and the system removes the scenario from the library.

### **Alternate & Exception Flow:**
***
* Before publishing, Sarah can preview the scenario from a PWID's perspective to ensure it is easy to understand. If the uploaded file contains errors, required fields are missing, or an unauthorized user attempts to access the page, the system displays an appropriate error message and prevents the action.

### **Postconditions:**
***
* New and updated scenarios are saved and available in the Scam Practice Hub.
* Deleted scenarios are removed, ensuring learners access only current and relevant scam examples.
