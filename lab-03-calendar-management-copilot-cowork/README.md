# Lab 3- Streamline Caldova Retail Calendar Management with Microsoft 365 Copilot Cowork

Estimated duration: 30 minutes

# **Scenario**

Caldova Retail is preparing to open two new stores. As Alex Morgan, Expansion Program Lead, you face overlapping requests, no preparation time and meetings without agendas. You will use Copilot Cowork to fix your calendar, schedule a sync from email context and protect focus time, approving every change.

# **Objectives**

- Find and resolve calendar conflicts.

- Schedule a meeting using email context and constraints.

- Protect focus time and check short-notice requests.

# **Before you begin**

- A Microsoft 365 Copilot licence and Copilot Credits for Cowork. If you see a request-access message, ask your admin.

- Use a lab account. The **example.com** addresses are fictional.

| **Exercise**                     | **Time** |
|----------------------------------|----------|
| 1\. Open Cowork and add meetings | 7 min    |
| 2\. Resolve conflicts            | 9 min    |
| 3\. Schedule from email context  | 7 min    |
| 4\. Protect focus time           | 7 min    |
| Total                            | 30 min   |

# **Exercise 1: Open Cowork and add meetings**

1.  Go to +++https://m365.cloud.microsoft/chat/+++ and sign in.  
    ![Screenshot](images/image-01.png)

2.  In **New chat**, switch to **Cowork** tab.  
    ![Screenshot](images/image-02.png)

3.  Send this prompt and approve each event after checking it:

```text
<tr class="header">
<th>+++I am Alex Morgan, Expansion Program Lead at Caldova Retail. We are opening two new stores next quarter.
Create these meetings on my calendar for next week, in my time zone, with no attendees:
1. Monday 10:00-11:00, Operations Review (requested by Tom Bradley). Agenda: store readiness.
2. Monday 10:30-11:30, IT Infrastructure Briefing. Agenda: network and tills.
3. Tuesday 09:00-10:00, Supplier Onboarding Planning (Lisa Chen). Agenda: supplier checklist.
4. Tuesday 10:00-11:00, Inventory and Delivery Review (Lisa Chen). Agenda: opening stock.
5. Tuesday 11:00-12:00, Grand Opening Campaign Kickoff. Agenda: launch plan.
6. Friday 11:00-12:00, Leadership Update (Rachel Singh). Leave the body empty.+++
```

![Screenshot](images/image-03.png)

![Screenshot](images/image-04.png)

4.  Open **Teams** \> **Calendar** and confirm all six meetings.

![Screenshot](images/image-05.png)![Screenshot](images/image-06.png)

# **Exercise 2: Resolve conflicts** 

1.  Start a new task and send:

```text
<tr class="header">
<th>+++I am Alex Morgan, Expansion Program Lead at Caldova Retail. We are opening two new stores next quarter.
Review my calendar for next week. Show a table of overlaps, runs of three or more back-to-back meetings and meetings without an agenda.
For each, recommend one fix and explain the trade-off.
Lisa Chen has confirmed both her Tuesday times, so do not move them.
Do not change anything yet.+++
```

![Screenshot](images/image-07.png)

2.  Wait for Cowork to return the response:  
    ![Screenshot](images/image-08.png)

3.  Apply the fixes:

```text
<tr class="header">
<th>+++Move the IT Infrastructure Briefing to the first free morning slot after Monday’s Operations Review.
Move the Campaign Kickoff to 11:15 so I get a short break.
Add a three-point draft agenda to the Leadership Update.
Show me each change before applying it.+++
```

![Screenshot](images/image-09.png)

3.  Select **Update** to update the calendar  
    Note: Select “Skip” for the inputs Cowork asks you before giving the response  
    ![Screenshot](images/image-10.png)![Screenshot](images/image-11.png)

4.  Check the response:  
    ![Screenshot](images/image-12.png)

5.  Draft the communication:

| +++Create an Outlook draft to the IT and Marketing teams explaining the new times and why. Keep it under 100 words, friendly and direct. Do not send it.+++ |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------|

![Screenshot](images/image-13.png)

6.  Review the output:  
    ![Screenshot](images/image-14.png)

Check your result: there is no Monday overlap, Lisa’s meetings are unchanged and the draft is unsent.

# **Exercise 3: Schedule from email context**

1.  In Outlook, send this email to your own lab account with the subject +++Supplier onboarding: open items+++

| +++Alex, before we onboard the new suppliers we still need to: 1) confirm contracts for the two packaging vendors, 2) agree delivery windows for City Store 1, and 3) name an owner for quality checks. Can we review weekly?+++ |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

![Screenshot](images/image-15.png)Note: Provide additional input if Cowork asks you to.

2.  Click **Send**.  
    ![Screenshot](images/image-16.png)

3.  Review the output:  
    ![Screenshot](images/image-17.png)

4.  In Cowork, start a new task and send:

```text
<tr class="header">
<th>+++Using the email “Supplier onboarding: open items”, schedule a 30-minute Weekly Project Sync next week with lisa.chen@example.com.
Avoid Monday, keep 30 minutes clear either side of my meetings and prefer mornings.
Add a Teams link and a three-point agenda with an owner for each point.
Tell me what you could not verify, including Lisa’s availability, before sending.+++
```

![Screenshot](images/image-18.png)Note: Select Skip to skip the additional input responses.

![Screenshot](images/image-19.png)  
![F,{0952e4b4-fcb5-4d1d-9efd-ae671c1a4be8}{14},13,12](images/image-20.png)

3.  Review the time and agenda, approve the invite and confirm it in Teams.  
    ![Screenshot](images/image-21.png)![Screenshot](images/image-22.png)![Screenshot](images/image-23.png)

# **Exercise 4: Protect focus time**

1.  Start a new task and send:

| +++Block 90 minutes of focus time each morning next week for the Master Expansion Plan, without overlapping existing meetings. If a morning has no room, tell me. Show the blocks before creating them.+++ |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

![Screenshot](images/image-24.png)

2.  Select Save.  
    ![Screenshot](images/image-25.png)![Screenshot](images/image-26.png)

3.  Approve the blocks, then test a short-notice request:

```text
<tr class="header">
<th>+++For the rest of this task, ask me before booking anything with less than 48 hours’ notice or over a focus block.
Tom Bradley (tom.bradley@example.com) wants a 30-minute call tomorrow morning about staffing at City Store 1, with no agenda.
Recommend whether to accept, offer two times and draft a reply asking for an agenda. Do not send or book anything.+++
```

![Screenshot](images/image-27.png)![Screenshot](images/image-28.png)

3.  Ask for the final briefing:

| +++Give me a five-line summary for Rachel Singh: meeting hours next week, focus time protected, open agenda gaps, remaining risks and one decision I need from her.+++ |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

![Screenshot](images/image-29.png)

Check your result: Cowork flags the short notice and the summary matches your calendar.  
![Screenshot](images/image-30.png)

# **Summary**

You used Cowork to resolve conflicts, schedule a sync from email context and protect focus time, reviewing each change before it was applied.
