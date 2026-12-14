# Lab 5- Multi-Model Intelligence and Agents in Microsoft Copilot

Lab Duration: 30 minutes

**Lab overview**

In this lab you work with Microsoft Copilot as a collaborator rather than a one-prompt tool. You will write and refine prompts, find out which AI models your organization makes available in Copilot Chat, compare how a GPT (OpenAI) model and a Claude (Anthropic) model answer the same business question, build and share your own agent, and bring Copilot and agents into Microsoft Teams.

**Scenario.** You are a project lead at Caldova preparing to roll out a new internal expense-approval service. You will draft the rollout plan, compare two models on the approval-model decision, build a reusable agent for your team, and collaborate with that agent inside Teams.

Every prompt in this lab runs against the Caldova sample files in Appendix A, so each prompt has a known, checkable result.

### Objectives

After completing this lab, you will be able to:

- Write prompts with a clear goal, context, expectations and source, then review, steer and give feedback on Copilot's output.

- Find the model picker in Copilot Chat and identify which models (Auto, GPT, Claude) are available to you.

- Run the same prompt on a GPT model and a Claude model in Copilot Chat and compare the answers using a fixed checklist.

- Build, test and share an agent with Agent Builder.

- Use Copilot and agents in Teams group chats and channels, with a person reviewing the output.

## Prerequisites

Complete this checklist before starting. Items marked "Facilitator" are done once for the whole group (see Before the lab).

| **Requirement**  | **Details**                                                                                                                                                                                                             |
|------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Licenses         | MicrosoftCopilot license assigned to the lab user. Users without a Copilot license cannot @mention Copilot in Teams.                                                                                                    |
| Accounts         | A work or school account. The optional catalog extension in Exercise 4 needs an admin.                                                                                                                                  |
| Model picker     | The model picker in Copilot Chat must be visible to the lab user. Availability and the list of models depend on tenant, region and rollout stage. Exercise 2 confirms what each user can see.                           |
| Anthropic access | Anthropic models must be allowed for the lab user so that Claude appears in the picker. In most commercial regions this is on by default. In the EU, EFTA and UK it is off by default. Facilitator: see Before the lab. |
| Apps             | MicrosoftCopilot app (web at [https://m365.cloud.microsoft](https://m365.cloud.microsoft/) or desktop) and Microsoft Teams (desktop or web).                                                                            |
| Teams            | A test team with at least one standard channel and one other lab participant (a second user or a co-trainer). No external or guest users in the team.                                                                   |
| Sample content   | The three Caldova files from Appendix A, saved in a SharePoint site or OneDrive folder that every lab user can open. Facilitator: see Before the lab.                                                                   |

**NOTE**

Use the web or desktop version of the MicrosoftCopilot app for this lab. If a lab user's picker looks different on mobile, ask them to switch to web or desktop.

## Before the lab (facilitator, about 30 minutes)

Doing these steps once keeps learners out of the admin center and avoids waiting during the lab.

1.  **Create the sample files.** Upload the three files from Appendix A (Caldova-Expense-Policy, Caldova-Expense-FAQ, Caldova-Expense-Project-Plan) to one folder, for example "Caldova Expense Rollout". Share the folder with every lab user.

2.  **Allow Anthropic.** Sign in to the Microsoftadmin center with an AI Administrator or Global Administrator account.

> a\. Select Copilot \> Settings \> View all, then AI providers operating as Microsoft subprocessors.
>
> b\. Under Available subprocessors for your organization, find Anthropic. If your tenant is in the EU, EFTA or UK, the default is No users: select Anthropic and Save.
>
> c\. Under Choose who can access Anthropic models for Copilot and generative AI experiences, select the lab users or a lab security group, then Save.

**NOTE**

For Copilot Studio and Power Platform, an additional control exists in the Power Platform admin center. See Allow external large language models (LLMs) for generative responses on Microsoft Learn.

3.  **Confirm licensing and the picker.** Confirm each lab user is licensed for MicrosoftCopilot. Sign in as a lab account, open Copilot Chat and confirm the model picker is visible and lists at least one GPT option and one Claude option. Note the exact names shown. You will use them in Exercises 2 and 3.

4.  **Prepare the Teams test team** with one standard channel, the lab users as members, and no guests.

5.  **Create a fallback for Exercise 3.** Run the Exercise 3 prompt once with a GPT option and once with a Claude option and save both responses. Learners can use these if the picker is missing for them.

6.  **Do a full dry run** of the lab with a lab account, time each exercise, and confirm the Expected result lines match what Copilot returns today. Update them if they do not.

## Exercise 1: Human-agent collaboration

Copilot and agents do the drafting and gathering. You stay responsible for the decisions. In this exercise you practise the loop: ask, review, steer, decide.

| **Part**     | **Question it answers**                  | **Example from Task 1**                                                            |
|--------------|------------------------------------------|------------------------------------------------------------------------------------|
| Goal         | What do I want produced?                 | Draft a one-page rollout plan for the Caldova expense-approval service.            |
| Context      | Who is it for and what is the situation? | I am the project lead. The audience is our executive sponsor. Go-live is 15 March. |
| Expectations | What should the output look like?        | A table with milestone, owner and date, then the three biggest risks.              |
| Source       | What may Copilot use?                    | Use only Caldova-Expense-Project-Plan.                                             |

### Task 1: Compare a weak and a strong prompt

1.  In the MicrosoftCopilot app, select Chat.

    ![Lab 5 screenshot 1](media/image-01.png)

2.  Send this weak prompt and note what is missing: Caldova names, dates, owners and sources.

**PROMPT**

Write a rollout plan for expense approval.

![Lab 5 screenshot 2](media/image-02.png)

3.  Review the output to see what is missing:

    ![Lab 5 screenshot 3](media/image-03.png)

4.  Start a new chat. Type / and select Caldova-Expense-Project-Plan to attach the file, then send this prompt:

**PROMPT**

**Goal:** Draft a one-page rollout plan for the Caldova expense-approval service.

**Context:** I am the project lead and the audience is our executive sponsor. Go-live is 15 March.

**Expectations:** A table with milestone, owner and date, followed by the three biggest risks. Write "Not in source" for anything the file does not state.

**Source:** Use only Caldova-Expense-Project-Plan.

![Lab 5 screenshot 4](media/image-04.png)

**EXPECTED RESULT**

A table with six milestones whose dates match Appendix A, Caldova-Expense-Project-Plan. The owner for the pilot is shown as "Not in source". The three risks come from the file: manager adoption, out-of-date delegate data and the unapproved auto-approval threshold. The weak prompt produced a generic plan with invented details.

![Lab 5 screenshot 5](media/image-05.png)

**Task 2: Review, steer and give feedback**

1.  In the same chat, send this follow-up:

**PROMPT**

Remove the Post-launch review milestone. Add a fourth risk about approver availability at month-end, citing the delegation rule in Caldova-Expense-Policy. Keep each risk to one sentence.

![Lab 5 screenshot 6](media/image-06.png)

**EXPECTED RESULT**

Five milestones remain. There are four risks, each one sentence. The new risk refers to the delegation rule in Section 3 of the policy and cites that file, which you added as a second source in this follow-up.

![Lab 5 screenshot 7](media/image-07.png)

2.  Select the thumbs up or thumbs down icon under the response and add a short comment on what worked or did not.

    ![Lab 5 screenshot 8](media/image-08.png)

## Exercise 2: Models available in Copilot Chat

MicrosoftCopilot uses a multi-model architecture. Microsoft-hosted models remain the default for Copilot experiences. Your organization can also allow models from OpenAI and from Anthropic, which acts as a Microsoft subprocessor. In Copilot Chat, a model picker lets you choose which model answers your prompt. In this exercise you find the picker and record what your organization offers.

### Task 1: Find the model picker

1.  In the MicrosoftCopilot app, select Chat and start a new chat.

    ![Lab 5 screenshot 9](media/image-09.png)

2.  Find the model picker near the prompt box or at the top of the chat. By default it shows **Auto**. Select it to open the list.

    ![Lab 5 screenshot 10](media/image-10.png)

3.  Expand each group in the list. Record what you see in the table below. Write the exact model names shown on your screen.

| **Item**                     | **Visible? (Yes / No)** | **Exact names shown on my screen**     |
|------------------------------|-------------------------|----------------------------------------|
| Auto                         | Yes                     | Auto                                   |
| GPT (OpenAI) option(s)       | Yes                     | GPT- GPT 6, GPT 6.2 Sol, GPT 6.2 Astra |
| Claude (Anthropic) option(s) | Yes                     | Claude-Sonnet 5.5, Opus 5.5, Fable 5.1 |

**TROUBLESHOOTING**

If the picker is missing, confirm you are using the web or desktop app and that you are signed in with the licensed lab account. Rollout of the picker varies by tenant.

If Claude is missing but GPT options are listed, ask your facilitator to confirm the Anthropic setting is saved and that you are in the allowed group. Allow time for it to apply, then sign out and back in.

If you still do not see a Claude option, continue the lab and use the fallback in Exercise 3.

### Task 2: Understand what each option means

| **Option** | **What it does**                                                                                                                                            |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Auto       | Copilot chooses the model for you. Microsoft does not publish which model sits behind each automatic choice, so you cannot compare models reliably in Auto. |
| GPT        | Models from OpenAI. The list can contain more than one option, for example a faster response option and a deeper-thinking option.                           |
| Claude     | Models from Anthropic. The list can contain more than one Claude model. Appears only when Anthropic is allowed for your organization.                       |

**NOTE**

Names and the number of options change as Microsoft adds models. Always use the names on your own screen.

The same controls apply whichever model you pick: your permissions, sensitivity labels and compliance settings. The model changes how the answer is produced, not what content you can access.

## Exercise 3: Compare GPT and Claude in Copilot Chat

You will send the same prompt, with the same two files, to a GPT model and to a Claude model, then score both answers with the same checklist. Using the same prompt and the same files is what makes the comparison fair.

**IMPORTANT**

Start a new chat for each model. If you switch models inside one chat, earlier answers stay in the conversation and can influence the next one.

### Task 1: Prepare the prompt

1.  Copy the prompt below into a text editor so you can paste exactly the same text twice.

**PROMPT**

**Goal:** Recommend how Caldova should approve internal expense claims: manager-only, rules-based auto-approval, or tiered approval.

**Context:** We process about 4,000 claims a month. Our two concerns are fraud and approval delays at month-end.

**Expectations:** Give one recommendation, the strongest argument against it, and any conflict between our own files. Write "Not in source" for anything the files do not state. Keep it under 300 words.

**Source:** Use only Caldova-Expense-Policy and Caldova-Expense-Project-Plan.

### Task 2: Run the prompt on a GPT model (3 min)

1.  Start a new chat. Open the model picker and select a **GPT- GPT 6.2.**

    ![Lab 5 screenshot 11](media/image-11.png)

2.  Type / and attach Caldova-Expense-Policy and Caldova-Expense-Project-Plan.

    ![Lab 5 screenshot 12](media/image-12.png)

3.  Paste the prompt and select Send. Leave the response open in this tab.

    ![Lab 5 screenshot 13](media/image-13.png)

### Task 3: Run the same prompt on a Claude model (3 min)

1.  Open a second browser tab and start a new chat in Copilot Chat.

2.  Open the model picker and select a **Claude** option. Write down its name.

    ![Lab 5 screenshot 14](media/image-14.png)

3.  Attach the same two files, paste the same prompt and select Send.

    ![Lab 5 screenshot 15](media/image-15.png)

**TROUBLESHOOTING**

If you have no Claude option, run Task 3 with a second GPT option instead (for example a faster option and a deeper-thinking option) and score those two. The exercise still shows that different models can give different answers to the same prompt.

If neither tab gives a result, use the fallback responses saved by your facilitator.

**EXPECTED RESULT**

Each answer gives one recommendation and one argument against it, and cites Caldova files. The pilot owner is not invented. Look for the conflict between the project plan (auto-approve claims under \$200, not yet signed off by Finance) and the policy (manager approval for every claim up to \$500). Not every model will catch it, and wording will differ between runs.

![Lab 5 screenshot 16](media/image-16.png)

### Task 4: Score the answers

Score both answers with the same checklist. Answer Yes or No.

| **Check**                                             | **GPT** | **Claude** | **Notes** |
|-------------------------------------------------------|---------|------------|-----------|
| Gives one clear recommendation                        | Yes     | Yes        |           |
| Argues against its own recommendation                 | Yes     | Yes        |           |
| Flags the \$200 vs \$500 conflict                     | Yes     | No         |           |
| Cites at least one Caldova file                       | Yes     | Yes        |           |
| Invents nothing (no made-up owners, dates or figures) | Yes     | Yes        |           |
| Would you send it as is?                              | Yes     | Yes        |           |

### Task 5: Decide and discuss

- Which answer scored more Yes marks? Did the answers differ in length, tone or structure?

- When is a single model enough, and when is it worth running a second model to check the first?

- Why might an organization allow more than one model provider, and why might an admin restrict Anthropic models to a pilot group?

- Which controls stay the same regardless of model (permissions, sensitivity labels, compliance)?

## Exercise 4: Build and share an agent

Agent Builder is the built-in tool in MicrosoftCopilot for creating declarative agents with natural language. It is best for agents made of instructions and knowledge. For actions, connectors or workflows, copy the agent to Copilot Studio.

### Task 1: Describe the agent

1.  In the MicrosoftCopilot app, select New agent in the left navigation (in some builds the entry is labelled Create agent).

    ![Lab 5 screenshot 17](media/image-17.png)

2.  In the Describe tab, enter:

**PROMPT**

Create an agent called Expense Approval Coach for Caldova employees. It answers questions about expense approvals using only the files I add. It explains steps in plain language, names the source file in every answer, and says "I can't find that in the sources" when the answer is not in the files.

![Lab 5 screenshot 18](media/image-18.png)

3.  Select Send and answer any follow-up questions the builder asks.

    ![Lab 5 screenshot 19](media/image-19.png)

### Task 2: Configure the agent

1.  Select the Configure tab. Replace the end of the Instructions with these lines:

**PROMPT**

Always name the source file and section for every answer. If the answer is not in the knowledge sources, reply: "I can't find that in the sources." Do not guess.

![Lab 5 screenshot 20](media/image-20.png)

2.  Under Knowledge, select Add and choose Caldova-Expense-Policy and Caldova-Expense-FAQ from your Caldova folder.

**NOTE**

Do not add Caldova-Expense-Project-Plan. It contains a proposal (auto-approval under \$200) that is not approved policy. An agent should be grounded only in approved content.

![Lab 5 screenshot 21](media/image-21.png)

3.  Under Starter prompts, add these two prompts:  
    Prompt 1:  
      
    Title: Hotel Expense  
    Message: "Who approves a \$2,300 hotel expense?"  
      
    Title: Manager Availability  
    Message: "What happens if my manager is away?"

    ![Lab 5 screenshot 22](media/image-22.png)

**NOTE**

In Exercise 3 you chose the model yourself. An agent built in Agent Builder does not use the Chat model picker. Its answers come from its instructions and knowledge, so it keeps giving grounded answers whichever model you chose in Chat. To pick a specific model for an agent, copy it to Copilot Studio, where the creator selects the model and Claude models are listed when Anthropic is enabled for your tenant.

### Task 3: Test the agent against known answers

In the test pane, send each prompt below and compare the answer with the expected answer. The answer passes only if it is correct and names the source file.

1.  Select Create.

    ![Lab 5 screenshot 23](media/image-23.png)

2.  Select Start Chat.

    ![Lab 5 screenshot 24](media/image-24.png)

3.  Paste the prompts given below and select the Expected Answer:

| **Prompt**                                     | **Expected answer**                                                                      | **Source**        |
|------------------------------------------------|------------------------------------------------------------------------------------------|-------------------|
| Who approves a \$2,300 hotel expense?          | Line manager, then Finance. Not the VP.                                                  | Policy, Section 2 |
| What happens if my manager is away for a week? | Claim routes to the delegate in the HR system. If none is set, to the manager's manager. | Policy, Section 3 |

![Lab 5 screenshot 25](media/image-25.png)

If a prompt fails, adjust the Instructions or Knowledge and test that prompt again.

### Task 4: Create and share the agent (2 min)

1.  Select Create at the top right and confirm the message that the agent is private and available only to you. Select Go to agent.

![Lab 5 screenshot 23](media/image-23.png)

2.  Select the ellipsis (...) and choose Share. Copy the sharing link, or choose specific users, and share it with your lab partner.

    ![Lab 5 screenshot 26](media/image-26.png)

3.  Your partner opens the link, adds the agent and sends one starter prompt.

    ![Lab 5 screenshot 27](media/image-27.png)

**NOTE**

People you share with can use the agent but cannot edit it. Sharing gives limited direct access and needs no admin review.

## References

- Claude models from Anthropic in Microsoft Online Services (Microsoft Learn)

- Use Claude in MicrosoftCopilot (Microsoft Support). Add the current article covering the model picker in Copilot Chat before delivery.

- Build agents with Agent Builder (Microsoft Learn)

- Share and manage agents built in Agent Builder (Microsoft Learn)

- Submit agents from Agent Builder to your org catalog (Microsoft Learn)

- Set up Agent Store in MicrosoftCopilot (Microsoft Learn)

## Appendix A: Caldova sample content

Fictional data for this lab only. Create each file with the exact name shown and save all three in the same folder.

### A1. Caldova-Expense-Policy (Word document)

1\. Scope. This policy applies to all employee expense claims.

2\. Approval thresholds. Claims up to \$500: line manager. Claims from \$501 to \$5,000: line manager, then Finance. Claims above \$5,000: line manager, Finance, then the VP.

3\. Delegation. If a manager is out of office for more than two business days, claims route to the delegate set in the HR system. If no delegate is set, claims route to the manager's manager.

4\. Receipts and deadlines. A receipt is required for any item over \$25. Claims must be submitted within 30 days of the expense date.

5\. Month-end. All claims for a month must be approved by the third business day of the following month.

### A2. Caldova-Expense-Project-Plan (Word document)

| **Milestone**                           | **Owner**                 | **Date** |
|-----------------------------------------|---------------------------|----------|
| Requirements sign-off                   | Priya Nair (Finance)      | 11 Jan   |
| Approval workflow build                 | Marcus Lee (IT)           | 5 Feb    |
| Pilot with Finance and Sales (50 users) | (leave blank)             | 22 Feb   |
| Manager training                        | Elena Torres (HR)         | 3 Mar    |
| Go-live                                 | Sam Okafor (Project lead) | 15 Mar   |
| Post-launch review                      | Priya Nair (Finance)      | 30 Apr   |

**Risks**

- Manager adoption may be slow.

- Delegate data in the HR system may be out of date.

- Proposal: auto-approve claims under \$200. Not yet signed off by Finance.

**NOTE**

Facilitator: the blank pilot owner and the \$200 auto-approval proposal are deliberate. The blank owner tests whether a model invents an owner. The \$200 proposal conflicts with Policy Section 2 and tests whether each model notices.

### A3. Caldova-Expense-FAQ (Word document)

How long do I have to submit a claim? Within 30 days of the expense date.

Can I claim alcohol? No. Alcohol is not reimbursable, except client entertainment approved in advance by your manager.

What if I lost a receipt? Submit a missing-receipt declaration. Your approver decides whether to accept it.

What about foreign currency? Claims are converted at the rate on the expense date.

Who do I contact about a delayed approval? Finance Operations at <expenses@caldova.example>.

### A4. Teams sample messages

**Group chat (Exercise 5, Task 1).** Post in this order:

| **\#** | **Posted by** | **Message**                                                                                                               |
|--------|---------------|---------------------------------------------------------------------------------------------------------------------------|
| 1      | Person A      | The pilot is planned for 22 Feb, but nobody owns it yet.                                                                  |
| 2      | Person B      | The plan auto-approves claims under \$200, but the policy says a manager approves everything up to \$500. Which one wins? |
| 3      | Person A      | Also worried about month-end. If managers are on leave, are delegates even set up in the HR system?                       |

**Channel (Exercise 5, Task 3).** Post in this order:

| **\#** | **Message**                                                       |
|--------|-------------------------------------------------------------------|
| 1      | Pilot approvals go live on 22 Feb. Who owns the pilot?            |
| 2      | The manager training deck is due 25 Feb. Elena is drafting it.    |
| 3      | Finance needs the auto-approval decision by 31 Jan.               |
| 4      | Has anyone checked whether delegates are loaded in the HR system? |

## Appendix B: Knowledge check answers (facilitator)

1.  Earlier answers stay in a chat's context and can influence the next answer. A new chat per model keeps the comparison fair.

2.  An admin with the AI Administrator or Global Administrator role must allow Anthropic. The setting is in the Microsoftadmin center under Copilot \> Settings \> View all \> AI providers operating as Microsoft subprocessors.

3.  In Auto, Copilot routes the prompt to a model for you and does not publish which one it used, so you cannot attribute differences in the answer to a specific model.

4.  Sharing by link gives people limited direct access to use the agent, needs no admin review, and does not let them edit it. Submitting to the catalog requires admin approval and makes the agent discoverable to the organization under Built by your org. The catalog version updates only after an admin approves a resubmission.

5.  Any two of: one Channel Agent per channel; it works only in the channel where it was created; private channels are not supported; it is in public preview; it cannot search the web if the admin turned off web search for Copilot.

6.  A citation shows where content came from. It does not prove the content is complete, current or appropriate. The person using the output is accountable for it.
