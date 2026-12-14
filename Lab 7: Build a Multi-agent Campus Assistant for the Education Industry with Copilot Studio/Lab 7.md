# Lab 7: Build a Multi-agent Campus Assistant for the Education Industry with Copilot Studio

**Duration:** 40 minutes

## Lab overview

Caldova University, home to about 18,000 students, sees the same requests flood in every semester: fee balance checks, exam timetable questions, admissions queries and certificate requests. An audit found that roughly 70% of the 6,400 helpdesk tickets last semester were repetitive, two-minute questions stuck behind a multi-day queue.

Priya Nair, Director of IT Services at Caldova University, has approved a pilot: one AI assistant that gives students instant, accurate answers without them needing to know which department holds the data. The hard rule is **no guessing**. Fee, grade and exam data must come from the official student record files, and general answers must come from official university documents.

In this lab, you will build the whole solution in Copilot Studio. You will create **Atlas**, the orchestrator agent, and a **Campus Services Agent** that answers student-specific questions from uploaded student record files. You will add an agent flow that submits bonafide certificate requests after the student confirms, then test the complete student experience, including what happens when the answer isn’t in the data.

## Lab objectives

By the end of this lab, you will be able to:

- Build an orchestrator agent in Copilot Studio that grounds its answers in uploaded knowledge.

- Build a specialist agent that answers fee, grade and exam questions only from uploaded student record files, and says so when it can’t find an answer.

- Connect the specialist agent to the orchestrator as a connected agent.

- Create an agent flow that processes bonafide certificate requests only after the student confirms.

- Test the end-to-end student experience and trace each answer through the activity map and flow run history.

## Lab prerequisites

- Access to Microsoft Copilot Studio at <https://copilotstudio.microsoft.com> with the lab credentials provided.

- These files in **C:\Labfiles\CampusFiles**: Campus_faq.pdf, Student_handbook.pdf, Exam_regulation.pdf, Admission_faq.pdf, Student_Records.csv, Grade_Cards.csv and Exam_Timetable.csv.

- The three CSV files hold the sample student data (IDs such as STU002, STU003 and STU007) that the Campus Services Agent answers from. Student_Records.csv also holds each student’s email address, which the certificate flow uses.

- Basic familiarity with the Copilot Studio authoring canvas.

> **Tip:** Keep Student_Records.csv, Grade_Cards.csv and Exam_Timetable.csv open in Notepad during the lab. You will compare the agent’s answers with these files to prove it isn’t guessing.

## Exercise 1: Build Atlas, the orchestrator agent

Atlas is the single front door for every student interaction. You will create it, give it routing instructions, and ground it in general university documents.

### Task 1: Create and configure Atlas

1.  Go to <https://copilotstudio.microsoft.com/> and sign in with your lab credentials.

2.  From the Copilot Studio home page, select **Agents** in the left navigation menu, and then select **New agent**.

    ![Lab 7 screenshot 1](media/image-01.png)

3.  In the **Name** field, enter +++Atlas+++

4.  In the **Instructions** field, enter the following:

```text
You are Atlas, the University’s intelligent student support assistant.
Responsibilities:
- Welcome students and answer general university questions using your own knowledge sources.
- Route any request about fees, certificates, enrolment, grades, GPA, exam timetables, exam rules and regulations, admissions, or eligibility to the Campus Services Agent.
- When a request has both a general part and a specialist part, answer the general part yourself, delegate the specialist part, and combine both into one clear reply.
Guidelines:
- Be friendly, concise and professional.
- Do not answer on behalf of the Campus Services Agent when the request should be delegated.
- Do not make up information. Use the connected agent and your knowledge sources only.
- If you cannot find enough information, say so politely and recommend contacting the university helpdesk.
```

> ![Lab 7 screenshot 2](media/image-02.png)

5.  Select **Create**.

### Task 2: Ground Atlas in general university knowledge

1.  On the Atlas **Overview** page, scroll to the **Knowledge** section.

    ![Lab 7 screenshot 3](media/image-03.png)

2.  Turn off **Search all websites** so Atlas answers only from trusted sources.

    ![Lab 7 screenshot 4](media/image-04.png)

3.  Select **Add knowledge**, then select **Files**.

4.  Select **Select files to upload**, browse to **C:\Labfiles\CampusFiles**, and select **Campus_faq.pdf** and **Student_handbook.pdf**.

    ![Lab 7 screenshot 5](media/image-05.png)

5.  Select **Open**, then select **Add to agent**.

6.  Wait until both files show the status **Ready**.

    ![Lab 7 screenshot 6](media/image-06.png)

7.  Select Publish to publish the agent.

    ![Lab 7 screenshot 7](media/image-07.png)

8.  Select Publish agent.

    ![Lab 7 screenshot 8](media/image-08.png)

### Task 3: Test Atlas

1.  In the **Preview** pane, enter +++Hi Atlas! Can you introduce yourself and explain how you can help me?+++

    ![Lab 7 screenshot 9](media/image-09.png)

2.  Confirm that Atlas introduces itself and lists the kinds of help it gives: general questions, plus fees, grades, exams, admissions and certificates.

    ![Lab 7 screenshot 10](media/image-10.png)

> ✅ **Checkpoint:** Atlas answers in its own words and does not invent student data. It can’t give fee or grade answers yet, because the Campus Services Agent doesn’t exist.

## Exercise 2: Build the Campus Services Agent

Fee balances, grades and exam schedules are student-specific. In this exercise, you will build a specialist agent that answers them only from the uploaded student record files.

### Task 1: Create and configure the agent

1.  Select **Agents** in the left navigation menu, and then select **New agent**.

    ![Lab 7 screenshot 11](media/image-11.png)

2.  In the **Name** field, enter +++Campus Services Agent+++

3.  In the **Instructions** field, enter the following:

```text
You are the Campus Services Agent for Caldova University. You are a connected agent for Atlas. Atlas delegates to you when a student needs fee, certificate, enrolment, grade, GPA, exam timetable, exam rules, or admissions information.
Responsibilities:
- Fee balances and enrolment status: answer only from Student_Records.csv.
- Grades, GPA and academic performance: answer only from Grade_Cards.csv. Summarize GPA, semester, subject grades and overall standing. If no record exists, say that no academic record was found.
- Exam timetable, dates and venues: answer only from Exam_Timetable.csv.
- Exam rules and regulations: answer only from Exam_regulation.pdf.
- Admissions (eligibility, required documents, application process, deadlines): answer only from Admission_faq.pdf. If the answer is not there, recommend contacting the Admissions Office.
Guidelines:
- Ask for the Student ID before returning any student-specific information, if it has not been given.
- Check that the Student ID exists in Student_Records.csv before returning any fee, grade or exam data. If it does not exist, say that no record was found for that ID and do not return any data.
- Never guess or invent fees, grades, exam schedules or admissions policy. If you cannot find the information, say so clearly and recommend the relevant office.
- Return concise, structured responses that Atlas can present to students.
```

> ![Lab 7 screenshot 12](media/image-12.png)

4.  Select **Create**.

5.  On the agent **Overview** page, scroll to **Knowledge** and turn off both **Search all websites.**

    ![Lab 7 screenshot 13](media/image-13.png)

6.  Open the agent’s **Settings** and check that **Allow other agents to connect** is turned on. Atlas needs this in Exercise 3.

    ![Lab 7 screenshot 14](media/image-14.png)

![Lab 7 screenshot 15](media/image-15.png)

### Task 2: Add admissions knowledge and student records

1.  Under **Knowledge**, select **Add knowledge**, then select **Files**.

2.  Upload **Exam_regulation.pdf**, **Admission_faq.pdf**, **Student_Records.csv**, **Grade_Cards.csv** and  
    **Exam_Timetable.csv** from **C:\Labfiles\CampusFiles**.

    ![Lab 7 screenshot 16](media/image-16.png)

3.  Select **Add to agent** and wait until all five files show **Ready**.

### Task 3: Publish and test the agent

1.  Select **Publish** at the top right, then select **Publish** again to confirm.

    ![Lab 7 screenshot 17](media/image-17.png)![Lab 7 screenshot 18](media/image-18.png)

2.  In the **Test** pane, enter +++What is the fee balance for Student ID STU007?+++

    ![Lab 7 screenshot 19](media/image-19.png)

3.  Compare the answer with the STU007 row in **Student_Records.csv**. The balance must match exactly.

    ![Lab 7 screenshot 20](media/image-20.png)![Lab 7 screenshot 21](media/image-21.png)

4.  Enter +++What are my exam dates? My Student ID is STU003.+++

    ![Lab 7 screenshot 22](media/image-22.png)

5.  Compare the dates and venues with the STU003 rows in **Exam_Timetable.csv**.

    ![Lab 7 screenshot 23](media/image-23.png)

> ✅ **Checkpoint:** Correct answers for real IDs, and a clear “no record found” for an ID that doesn’t exist. That second answer is what makes the agent safe to put in front of students.

## Exercise 3: Connect the Campus Services Agent to Atlas

### Task 1: Connect the specialist agent

1.  Select **Agents** in the left navigation menu and open **Atlas**.

    ![Lab 7 screenshot 24](media/image-24.png)

2.  On the **Build** page, select **Connected Agents**.

    ![Lab 7 screenshot 25](media/image-25.png)

3.  Select **Connect to an existing agent**, and then select **Campus Services Agent**.

    ![Lab 7 screenshot 26](media/image-26.png)

4.  In the **Description** field, enter the following:

```text
Handles fee balances, certificate requests, enrolment verification, grades, GPA, exam timetables, exam rules and regulations, and admissions questions (eligibility, documents, application process, deadlines) for Caldova University. Answers only from student record files and official documents, on Atlas's behalf.
```

![Lab 7 screenshot 27](media/image-27.png)

5.  Select **Add and configure**, and confirm that **Campus Services Agent** now appears under **Connected Agents**.

    ![Lab 7 screenshot 28](media/image-28.png)

6.  Select **Publish**, then select **Publish** again to confirm.

    ![Lab 7 screenshot 29](media/image-29.png)

> **Why the description matters:** Atlas reads it to decide when to delegate. A vague description is the most common reason an orchestrator answers a question itself instead of handing it on.

### Task 2: Check that Atlas delegates

1.  In the Atlas **Test** pane, enter +++I want to check my fee balance. My Student ID is STU007.+++

    ![Lab 7 screenshot 30](media/image-30.png)

2.  Open the **activity map** and confirm that Atlas called the **Campus Services Agent**. The balance should match your Exercise 2 answer.

    ![Lab 7 screenshot 31](media/image-31.png)

3.  Enter +++Can you show me my grade card? Student ID STU003.+++

    ![Lab 7 screenshot 32](media/image-32.png)

4.  Confirm that the GPA and subject grades match the STU003 rows in **Grade_Cards.csv**.

    ![Lab 7 screenshot 33](media/image-33.png)

## Exercise 4: Create the certificate request flow

A certificate request should only be submitted once the student confirms it. You will build an agent flow that submits a bonafide certificate request and returns a reference number, then instruct the agent to get the student’s confirmation in chat first.

### Task 1: Create the agent flow

1.  Open the **Campus Services Agent.**

    ![Lab 7 screenshot 34](media/image-34.png)

2.  Select the **Tools** tab, and then select **Add tool**.

    ![Lab 7 screenshot 35](media/image-35.png)

3.  Select **+ Add \> Workflow**.

    ![Lab 7 screenshot 36](media/image-36.png)

4.  Select the **When an agent calls the flow** trigger. Select **Add an input**, choose **Text**, and name it +++StudentID+++

    ![Lab 7 screenshot 37](media/image-37.png)

![Lab 7 screenshot 38](media/image-38.png)

5.  Add two more **Text** inputs: +++StudentEmail+++ and +++RequestPurpose+++

    ![Lab 7 screenshot 39](media/image-39.png)

6.  Select the **+** icon below the trigger, search for +++Compose+++, and select **Compose** under **Data Operation**.

    ![Lab 7 screenshot 40](media/image-40.png)

![Lab 7 screenshot 41](media/image-41.png)

7.  In the **Inputs** field, select the **fx** icon, enter +++concat('BON-', formatDateTime(utcNow(), 'yyyyMMddHHmmss'))+++ and select **Generate**.

    ![Lab 7 screenshot 42](media/image-42.png)

![Lab 7 screenshot 43](media/image-43.png)

8.  Select the **+** icon below the Compose action and search for +++Respond to the agent+++

    ![Lab 7 screenshot 44](media/image-44.png)

9.  Select **Add an output**, choose **Text**, and enter +++Status+++ as the name and +++Sent+++ as the value.

    ![Lab 7 screenshot 45](media/image-45.png)

10. Select **Add an output**, choose **Text**, enter +++ReferenceID+++ as the name, then select the lightning icon and choose **Outputs** of the **Compose** action as the value.

    ![Lab 7 screenshot 46](media/image-46.png)

![Lab 7 screenshot 47](media/image-47.png)

11. Select **Add an output**, choose **Text**, and enter +++Message+++ as the name and +++Request submitted to Student Services+++ as the value.

    ![Lab 7 screenshot 48](media/image-48.png)

12. Select the flow name at the top left and rename it +++Certificate Request Notification+++

    ![Lab 7 screenshot 49](media/image-49.png)

13. Select **Save draft**, and then select **Publish**.

    ![Lab 7 screenshot 50](media/image-50.png)

> **Note:** In this lab, the flow generates a reference number and records the request in its run history. In production, you would add a step that emails the request to Student Services or saves it to a list.

### Task 2: Connect the flow to the agent

1.  Return to the **Campus Services Agent,** you will see a Certificate Request Notification workflow pop-up. Click **Save.**

    ![Lab 7 screenshot 51](media/image-51.png)

2.  Confirm that the flow now appears on the **Tools** tab.

    ![Lab 7 screenshot 52](media/image-52.png)

3.  Open the **Overview** page. In **Instructions**, add the following to the end of the **Responsibilities** section:

```text
- Certificate requests: collect the Student ID and the reason for the request. Check that the Student ID exists in Student_Records.csv and get the student's email from it. Show the student a summary (Student ID, request type: bonafide certificate, reason) and ask them to reply Yes or No to confirm.
- If the student replies Yes, call the Certificate Request Notification tool with StudentID, StudentEmail and RequestPurpose. When it returns Status = Sent, tell the student the request was submitted to Student Services and give them the ReferenceID. Do not claim that anyone has read or acted on it.
- If the student replies No, do not call the tool. Tell the student the request was not submitted and ask what they would like to change.
```

![Lab 7 screenshot 53](media/image-53.png)

5.  Select **Save**, then **Publish**.

    ![Lab 7 screenshot 54](media/image-54.png)

## Exercise 5: Test end to end

Now test as a student would, through Atlas only, and trace each request from chat to flow run.

### Task 1: Submit a certificate request

1.  Open **Atlas**. In the **Test** pane, enter +++I need a bonafide certificate for my visa application. My Student ID is STU002.+++

    ![Lab 7 screenshot 55](media/image-55.png)

2.  Check the summary you are shown: Student ID STU002, request type bonafide certificate, and reason visa application. Then reply +++Yes+++

    ![Lab 7 screenshot 56](media/image-56.png)

3.  Confirm that the reply says the request was submitted to Student Services and gives a reference number in the format **BON-** followed by a date and time, for example BON-20261210093015.

    ![Lab 7 screenshot 57](media/image-57.png)

4.  Open the **activity map** and confirm the path: Atlas called the Campus Services Agent, which called **Certificate Request Notification**.

    ![Lab 7 screenshot 58](media/image-58.png)

### Task 2: Decline a request

1.  In the Atlas **Test** pane, enter +++I need a bonafide certificate for a bank account. My Student ID is STU007.+++

    ![Lab 7 screenshot 59](media/image-59.png)

2.  When you are shown the summary, reply +++No+++

    ![Lab 7 screenshot 60](media/image-60.png)

3.  Confirm that Atlas says the request was not submitted and asks what you’d like to change.

    ![Lab 7 screenshot 61](media/image-61.png)

> ✅ **Checkpoint:** One confirmed request produced exactly one flow run, and the declined request produced none. Students stay in control of what gets submitted on their behalf.

## Summary

In this lab, you built a complete multi-agent student support solution for Caldova University in Copilot Studio. You built Atlas, an orchestrator grounded only in university documents, and a Campus Services Agent that answers fee, grade, exam and admissions questions from official files and says clearly when no record exists.

You connected the two agents and checked in the activity map that Atlas delegates rather than answering for the specialist. You then added an agent flow that submits bonafide certificate requests only after the student confirms, and traced a request from chat to flow run, and a declined request to no run at all.

Three design choices make this solution trustworthy: knowledge is restricted to official sources, the specialist agent refuses unknown IDs instead of guessing, and the flow runs only after the student confirms.
