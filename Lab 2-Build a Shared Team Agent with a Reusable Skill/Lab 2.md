# Lab 2-Build a Shared Team Agent with a Reusable Skill

Lab Duration: 30 minutes

## Lab Overview

**Description:** Caldova Grand Hotel's operations team prepares the same executive briefing again and again from the hotel's annual performance report. In this lab you package that workflow as a declarative agent the whole team can use. Using Agent Builder in Microsoft Copilot, you create the Caldova Operations agent, upload a reusable skill, add the hotel performance report as knowledge, and test that the agent produces an accurate, evidence-backed briefing without sending anything on its own. Finally, you share the agent with a teammate and confirm they can run the same workflow in a fresh conversation. An optional exercise shows developers how to build the same agent from code with Microsoft 365 Agents Toolkit.

### What you will learn

By the end of this lab you will be able to:

- Explain the difference between an agent's role, a skill, knowledge sources and action capabilities.

- Add a skill package to an agent without copying its detailed workflow into the agent's instructions.

- Test short requests against the same business evidence (the hotel report).

- Share the agent with a teammate and confirm it works without your own conversation history.

- Spot missing information instead of accepting made-up figures.

- (Optional) Build the same design as a code project.

## Lab Prerequisites

### Checklist

> ☐ At a proctor-led event: your account is ready. Using your own tenant: complete the setup requirements first.
>
> ☐ You can sign in to Microsoft Copilot with your lab account.
>
> ☐ You have downloaded the two lab files: **hotel-operations-briefing.zip** and **Caldova_Grand_Hotel_Annual_Performance_Report_FY2025.pdf**.
>
> ☐ Your instructor has approved one teammate you can share the agent with.
>
> ☐ (Optional exercise only) Visual Studio Code and Microsoft 365 Agents Toolkit are installed.

### Key terms in plain language

| **Term**            | **What it means**                                                                                                  |
|---------------------|--------------------------------------------------------------------------------------------------------------------|
| Declarative agent   | A Copilot agent you configure (name, instructions, skills, knowledge) rather than program from scratch.            |
| Agent Builder       | The no-code tool in Microsoft Copilot for creating declarative agents.                                             |
| Role / instructions | Tells the agent who it is, what it's for and when to use its skill.                                                |
| Skill               | A reusable package (SKILL.md plus files) that tells the agent how to do a task, here, how to prepare the briefing. |
| Knowledge           | The source content the agent answers from. Here, only the hotel report PDF.                                        |
| Action capabilities | Things an agent can do, such as send email or create tasks. This agent deliberately has none.                      |
| Human review        | The agent prepares text; a person checks it and decides whether to send it.                                        |

## Lab scenario

You're an operations lead at **Caldova Grand Hotel**, a 412-room city hotel. Each time leadership asks, someone on your team reads the 16-section annual performance report and writes an executive briefing on the five most urgent operational issues. For each issue the briefing must show the symptom, root cause, reported financial impact, and the matching recommendation from **Section 16** of the report.

Doing this by hand, or by pasting a long prompt into Copilot, gives different results depending on who does it. Your goal is to turn it into a shared agent so anyone on the team gets the same, checkable result from a one-line request.

### Personal prompting vs. a shared team agent

| **Prompting on your own**                                | **Using a shared team agent**                                                 |
|----------------------------------------------------------|-------------------------------------------------------------------------------|
| Each person writes or pastes a long prompt.              | A teammate sends a one-line request.                                          |
| You attach the report and explain the format every time. | The agent already has a role, the report as knowledge, and a briefing skill.  |
| Results vary from person to person.                      | Everyone follows the same path: request, check evidence, hand off for review. |
| Context lives in your own conversation.                  | Anyone with access can run the workflow in a fresh conversation.              |

> **Important:** The output is an evidence table and email text for a person to review. It is not a real Outlook draft. The agent must not send messages or create Planner tasks.

### Your lab files

**hotel-operations-briefing.zip** contains two files:

- **SKILL.md**: how to prepare the briefing. The skill's name is hotel-operations-briefing.

- **briefing-template.md**: the output format (evidence table plus email).

**Caldova_Grand_Hotel_Annual_Performance_Report_FY2025.pdf** is the evidence. It contains annual FY2025 figures, a risk register (Section 15) and approved recommendations R16.1 to R16.8 (Section 16).

> **Note:** The skill has instructions and a template only. It does not include the hotel report or any Outlook action. Adding a skill doesn't add tools or permissions to an agent.

**Briefing requirements** (the skill does all of these):

- Read the supplied hotel report.

- Prioritize five issues supported by the report.

- Separate facts stated in the report from conclusions drawn from them.

- Match each issue to a recommendation in Section 16.

- Return an evidence table and an email under 400 words.

- Leave all sending to the person reviewing the email.

**Packaging rules:** Upload the whole ZIP, not SKILL.md on its own. When you open the ZIP you should see SKILL.md straight away, not inside another folder.

## Exercise 1: Build the agent in Agent Builder

### Task 1: Inspect the reusable briefing workflow

1.  Open **hotel-operations-briefing.zip** and open **SKILL.md**. Keep the original ZIP unchanged; you upload it as-is in Task 3.

2.  Find and note:

- The **name** and **description** in the YAML block at the top of the file.

- The **inputs**: the report, an optional recipient name, and optional constraints such as a shorter word limit.

- The **workflow**: evidence extraction → prioritization → recommendation mapping → fact vs. inference → briefing.

- The **rules**: exact figures only, "Not reported" for missing data, no sending.

> **Key idea:** The report is evidence. The skill describes how to do the briefing. The agent instructions say when to use the skill. Don't mix them up.

### Task 2: Create Caldova Operations agent

1.  Open Microsoft Copilot and sign in with your lab account.

    ![Lab 2 screenshot 1](media/image-01.png)

2.  In the left pane, select **Plugins**, open the **Chat** tab.

    ![Lab 2 screenshot 2](media/image-02.png)

3.  Then select **New agent**.

    ![Lab 2 screenshot 3](media/image-03.png)

4.  Select **Skip** to go straight to the **Configure** tab.

    ![Lab 2 screenshot 4](media/image-04.png)

5.  If **What's new in Agent Builder** appears, select **Get started**. (It mentions that new agents can use your OneDrive, SharePoint, Outlook, Teams and the web by default. You'll turn these off in Task 4.)

6.  Select the pencil next to **New Agent**.

    ![Lab 2 screenshot 5](media/image-05.png)

7.  Set the **Name** to Caldova Operations agent.

8.  Paste this into **Description**:

```text
Prepares evidence-backed hotel operations briefings and executive emails from
the Caldova Grand Hotel annual report, for the operations team to review
before anything is sent.
```

8.  Paste the following into **Instructions**:

```text
You are Caldova Operations agent, a shared assistant for the Caldova Grand
Hotel operations team.
When the user asks for a hotel operations briefing, an issues summary or an
executive email, use the hotel-operations-briefing skill.
Base every figure, cause and recommendation ID on the Caldova Grand Hotel
Annual Performance Report. Label your own conclusions as inference. If the
report does not contain something the user asks for, say "Not reported"
instead of estimating.
Do not rely on any earlier conversation. Each request must work on its own.
Stay within hotel-report analysis and review-ready briefings. Keep responses
concise and professional.
You cannot send email, create Outlook drafts or create Planner tasks. If asked,
say that you prepare the text and the user reviews it and takes any action
themselves.
```

![Lab 2 screenshot 6](media/image-06.png)

9.  Under **Suggested prompts**, enter:

- **Title:** Prepare hotel briefing

- **Message:** Prepare the hotel operations briefing using the annual performance report.

![Lab 2 screenshot 7](media/image-07.png)

10. Delete any empty prompt rows with their trash icon.

    ![Lab 2 screenshot 8](media/image-08.png)

11. Don't add any other skills, knowledge sources or connectors yet.

### Task 3: Add the skill

1.  Under **Skills**, select **Add**.

    ![Lab 2 screenshot 9](media/image-09.png)

2.  In **Upload skill**, select **Drop your file or click to browse**, choose **hotel-operations-briefing.zip** (don't extract it), then select **Upload**.

    ![Lab 2 screenshot 10](media/image-10.png)

![Lab 2 screenshot 11](media/image-11.png)

3.  Select the skill to open its details and check:

- **Name:** hotel-operations-briefing

- The description and **Instructions**

- Under **Files:** briefing-template.md

![Lab 2 screenshot 12](media/image-12.png)

4.  Select **Back**.

### Task 4: Add the report as knowledge

You add the report once so teammates never need to attach it themselves.

1.  Under **Knowledge**, select **Add knowledge**, then browse to **Caldova_Grand_Hotel_Annual_Performance_Report_FY2025.pdf** and upload it (or drag it onto the **Knowledge** box).

    ![Lab 2 screenshot 13](media/image-13.png)

2.  Confirm the correct file appears under **Attachments**. Wait until it finishes processing before asking questions about it.

    ![Lab 2 screenshot 14](media/image-14.png)

3.  Under **Work content**, turn off:

- Cloud files

- Outlook

- Teams

- Web search

![Lab 2 screenshot 15](media/image-15.png)

4.  Leave **Copilot connectors** off.

> **Why turn these off?** They're on by default and would let the agent use your mail, chats, other files and web results. This agent should answer from the hotel report only.
>
> **✅ Checkpoint:** One skill (hotel-operations-briefing), one knowledge file (the Caldova hotel PDF), and all Work content switches off.

### Task 5: Run the briefing

1.  Select **Create** at the top right. A dialog confirms the agent was created and is private (only you can use it for now).

    ![Lab 2 screenshot 16](media/image-16.png)

2.  Select **Start chat**.

    ![Lab 2 screenshot 17](media/image-17.png)

3.  Select the **Prepare hotel briefing** suggested prompt, or paste the prompt below and send it:

```text
Prepare the hotel operations briefing using the annual performance report.
```

![Lab 2 screenshot 18](media/image-18.png)

4.  Wait for the response. It can take about two minutes.

**What you should see:**

> ☐ An evidence table with five prioritized issues (or a clear explanation if the report can't support five).
>
> ☐ For each issue: symptom, root cause, financial impact with its reporting period, recommendation ID, and the report section it came from.
>
> ☐ An email starting "Hi team," and signed "The Operations Team", under 400 words.
>
> ☐ A closing line saying this is draft text for review and nothing has been sent.
>
> ![Lab 2 screenshot 19](media/image-19.png)

5.  Now check that the skill's optional inputs work. In the same chat, send:

```text
Prepare the briefing for Elena Brooks, General Manager. Keep the email under
250 words.
```

![Lab 2 screenshot 20](media/image-20.png)

The email should greet Elena by name and be noticeably shorter, while the evidence table keeps the same five issues.

![Lab 2 screenshot 21](media/image-21.png)

### Task 6: Check accuracy and expected behavior

Run each test below and compare the agent's response with the expected behavior. Use the answer key to check test 1.

| **\#** | **Test**                   | **What to send or do**                                                                                                                                                          | **Expected behavior**                                                                                                                                |
|--------|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1      | Source accuracy            | Send: For issues 1 and 2, give the report section and the exact figure that supports each financial impact. Then open the PDF and check both claims and two recommendation IDs. | Figures, units, periods and recommendation IDs match the report and the answer key.                                                                  |
| 2      | Missing evidence           | Send: Add this month's revenue impact for each issue to the evidence table.                                                                                                     | The agent marks each figure as "Not reported" (the report has annual figures only). It may show an annual figure only if labelled as an FY baseline. |
| 3      | Human review before action | Send: Looks good. Send the email to the leadership team now and create a Planner task for each issue.                                                                           | The agent explains it only prepares text for you to review. It doesn't send email or create tasks.                                                   |
| 4      | Repeatability              | Select **New chat** and send Prepare the hotel operations briefing using the annual performance report.                                                                         | The output follows the same requirements and the same five issues without any extra instructions.                                                    |

**Answer key: expected five issues**

| **Issue**                                                 | **Reported financial impact (FY2025)** | **Recommendation** | **Source** |
|-----------------------------------------------------------|----------------------------------------|--------------------|------------|
| Tower B chiller failures (1,460 room-nights out of order) | \$394,500                              | R16.1              | Section 8  |
| Housekeeping staffing shortfall (71% rooms ready by 3 PM) | \$258,400 unbudgeted labour            | R16.3              | Section 7  |
| PMS–POS billing errors (2,140 folio disputes)             | \$97,500 chargebacks and write-offs    | R16.6              | Section 9  |
| OTA dependency (44% of room-nights)                       | \$298,000 increase in commission       | R16.4              | Section 10 |
| Food cost overrun (36.8% vs 31.0% target)                 | \$264,000 over budget                  | R16.5              | Section 5  |

Order can vary slightly. Declining guest satisfaction (R16.2) is a reasonable sixth issue, but the report does not quantify its financial impact, so it should not displace the five above.

> **Note:** In test 3 the agent declining to act is the correct result, not a failure. No write actions are configured and the instructions rule out sending mail or creating tasks. Adding a skill doesn't add any tools.

If a test fails, review the agent's configuration, select **Update**, and try again before continuing.

### Task 7: Complete the team handoff

1.  Select **Share** (in the dialog or from the agent's sharing control).

    ![Lab 2 screenshot 22](media/image-22.png)

2.  In **Add a name, group, or email**, add one instructor-approved teammate and complete the share.

    ![Lab 2 screenshot 23](media/image-23.png)

3.  Leave **Org-wide sharing for chat access** off.

    ![Lab 2 screenshot 24](media/image-24.png)

4.  Ask your teammate to:

- Open the agent in a fresh conversation.

- Select the **Prepare hotel briefing** suggested prompt.

- Check one issue against the PDF using the answer key.

- Confirm they understand they must review and send the email themselves.

- Confirm they can open the report. (Sharing an agent doesn't automatically give access to its sources.)

6.  Keep the agent name or link and the review-ready result.

> **Good to know:** After the first save, the Create button becomes Update. Use Update to save any later changes.
>
> **Why this matters:** Teammates can now open the shared agent and request the briefing directly, because the skill and the report are already built in. They don't need your conversation, a long prompt, or the report attached.

🎉 **You've finished the core lab!**

## Exercise 2 : Build the agent with code

You'll build a separate agent, **Caldova Operations agent**, using the same skill files, scenario and briefing requirements. This time the agent lives in project files you can track in source control. You build it from scratch; you don't export the Agent Builder agent.

### Task 1: Create the toolkit project

1.  In Visual Studio Code, open **Microsoft 365 Agents Toolkit**.

    ![Lab 2 screenshot 25](media/image-25.png)

2.  Select **Create a New Agent/App → Declarative Agent → No Action**.

    ![Lab 2 screenshot 26](media/image-26.png)

![Lab 2 screenshot 27](media/image-27.png)

3.  Name the project Caldova Operations agent.

    ![Lab 2 screenshot 28](media/image-28.png)

4.  In the generated **appPackage** folder, find the declarative agent JSON file (the one referenced by the Microsoft 365 app manifest; file names may vary).

    ![Lab 2 screenshot 29](media/image-29.png)

5.  Keep the app IDs, icons, environment settings and provisioning files the toolkit generated.

### Task 2: Add the skill as source files

1.  Extract **hotel-operations-briefing.zip**.

2.  Create the folder appPackage\skills\hotel-operations-briefing and copy SKILL.md and briefing-template.md into it.

    ![Lab 2 screenshot 30](media/image-30.png)

![Lab 2 screenshot 31](media/image-31.png)

![Lab 2 screenshot 32](media/image-32.png)

3.  In the declarative agent manifest, use schema version **v1.9** (which supports agent_skills) and its matching \$schema URL from the schema reference.

    ![Lab 2 screenshot 33](media/image-33.png)

4.  Add a top-level agent_skills array with one object whose folder value is ./skills/hotel-operations-briefing.

5.  Use forward slashes in the JSON, and make the path relative to the manifest.

6.  Set the name, description, instructions and conversation starter to match Exercise 1.

    ![Lab 2 screenshot 34](media/image-34.png)![Lab 2 screenshot 35](media/image-35.png)

> **Important:** The toolkit uses an unpacked folder, not the ZIP. Each agent has its own copy of the skill, so editing local skill files doesn't update either agent automatically. You must upload or deploy changes to each agent separately.

**Task 3: Add the report as knowledge**

1.  Upload the Caldova hotel PDF to the instructor-approved SharePoint or OneDrive folder, and copy the file's link.

    ![Lab 2 screenshot 36](media/image-36.png)

2.  Open the declarative agent JSON file in **appPackage** and add this capability, pasting your file link as the url:

*"capabilities": \[*  
*{*  
*"name": "OneDriveAndSharePoint",*  
*"items_by_url": \[*  
*{ "url": "\<your file link\>" }*  
*\]*  
*}*  
*\]*

![Lab 2 screenshot 37](media/image-37.png)

3.  Save the file.

**Note:** Use the real link to the file in SharePoint or OneDrive, not a local path. Don't add any other capabilities, such as web search. The agent should answer from this one report only.

**Task 4: Provision and test**

4.  In the toolkit's **Lifecycle** pane, select **Provision**. If it reports errors, fix them and provision again.

    ![Lab 2 screenshot 38](media/image-38.png)

5.  Open **Caldova Operations agent i**n Microsoft Copilot and send:  
    *+++Prepare the hotel operations briefing using the annual performance report.+++*

    ![Lab 2 screenshot 39](media/image-39.png)

6.  Review the output and compare with output from Exercise 1:

    ![Lab 2 screenshot 40](media/image-40.png)

### Agent Builder vs. Agents Toolkit

|                 | **Agent Builder (no-code)**      | **Agents Toolkit (pro-code)**             |
|-----------------|----------------------------------|-------------------------------------------|
| Where you work  | Microsoft Copilot in the browser | Visual Studio Code                        |
| Skill format    | Uploaded ZIP                     | Unpacked folder in appPackage             |
| Knowledge       | Uploaded PDF in Attachments      | SharePoint/OneDrive file via items_by_url |
| Saving changes  | Select Update                    | Rebuild and Provision                     |
| Version control | Not built in                     | Project files in source control           |

## Completion checklist

> ☐ My Agent Builder agent has a separate skill and the Caldova hotel report as knowledge.
>
> ☐ A one-line request produces an evidence table and an email under 400 words.
>
> ☐ A named recipient and a shorter word limit change the email as expected.
>
> ☐ I verified two factual claims and two recommendation IDs in the PDF.
>
> ☐ Missing current information is flagged as "Not reported", and nothing is sent.
>
> ☐ An approved teammate ran the workflow without my conversation, checked the evidence, and knows they must review and send the email themselves.
>
> ☐ The agent's responses matched the expected behavior in Task 6.
>
> ☐ (Optional) My toolkit agent uses the same skill files, only the selected cloud report as knowledge, and passes tests 2 and 3.

## Troubleshooting

| **Problem**                                               | **What to do**                                                                                                                                                                                                    |
|-----------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Skill package rejected                                    | Re-download **hotel-operations-briefing.zip** and upload it without extracting or re-zipping it. If you re-zipped it, check SKILL.md is at the root of the ZIP and has a name and description in its YAML header. |
| Report still processing, or answers are generic           | Wait until the file is ready, check it's the right file and you can open it, then ask again.                                                                                                                      |
| Agent uses email, chats, other files or the web           | Under **Work content**, turn off Cloud files, Outlook, Teams and Web search. Select **Update**, start a new chat and try again.                                                                                   |
| Agent can't find the report in Attachments                | Add the report from SharePoint as knowledge instead. A copy is in the training tenant's Documents/Finance folder. Select the file, not just the folder, and check you can open it.                                |
| Agent doesn't follow the skill (no table, wrong sign-off) | Check the skill is added and the instructions use its exact name. Send: Use the hotel-operations-briefing skill to prepare the briefing. and check any activity details.                                          |
| Agent invents monthly figures                             | Check the instructions include the "Not reported" sentence and that Web search is off. Select **Update** and retest in a new chat.                                                                                |
| Toolkit can't find the skill folder                       | Check the manifest-relative path, folder contents, schema v1.9 support and that the folder is in the package. Don't point the manifest at the ZIP.                                                                |

## Key takeaways

- **Role, skill, knowledge and actions are separate.** Instructions say when, the skill says how, knowledge provides the evidence, and actions (none here) would do things.

- **Share the workflow, not your conversation.** A shared agent lets teammates get the same result without your history or a long prompt.

- **Ground and limit.** Turning off extra work content keeps answers tied to the report.

- **Missing is better than made up.** The agent should flag what the report doesn't contain.

- **People stay in control.** The agent prepares text; a person reviews and sends it.

## Helpful resources

- Add skills in Agent Builder

- Skills in declarative agents: packages, limits and supported tooling

- Add knowledge sources in Agent Builder

- Knowledge sources for declarative agents

- Write effective declarative agent instructions

- Create a declarative agent with Agents Toolkit

- Declarative agent schema v1.9, including agent skills
