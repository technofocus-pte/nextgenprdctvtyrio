# Lab 1- Getting Started with Microsoft Copilot Chat and Work IQ

Lab Duration: 20 minutes

## About this lab

**Description:** In this beginner lab you will learn how to use Microsoft Copilot Chat to get answers you can trust and check. You will start by asking Copilot questions answered from the public web, then switch on Work IQ so Copilot can use your organization’s own files. Along the way you will choose a response mode and an AI model, apply a company policy to a real business decision, pull figures from a report without typing its file name, and turn the result into a shareable one-page briefing. Two optional extra-credit exercises introduce Copilot’s built-in Researcher and Analyst agents.

No coding, setup or prior Copilot experience is needed. Every Task tells you exactly what to click, what to paste, and what you should see.

### What you will learn

By the end of this lab you will be able to:

- Open Microsoft Copilot and start a chat.

- Turn Work IQ on and off to control where Copilot gets its information.

- Choose a response mode (Auto, Quick response or Think deeper) and an AI model.

- Check Copilot’s answers by opening the sources it cites.

- Ask Copilot to find a company file for you and apply its rules to a real decision.

- Turn a chat answer into a shareable Copilot Page and a Word document.

- (Optional) Use the Researcher and Analyst agents for deeper analysis.

### Before you begin

**Checklist**

☐ You can sign in to <https://copilot.cloud.microsoft/> with your lab account.

☐ At a proctor-led event: your account is already set up. You’re ready to start.

☐ Using your own tenant: upload the two Caldova DIY files (the Markdown and Clearance Policy and the Q2 2026 Store Performance Report) to SharePoint before Exercise 2.

☐ The sample PDF for the extra credit is downloaded later, in Extra Credit 1. You don’t need it yet.

> **Good to know:** The app used to be called the Microsoft 365 Copilot app. If you have a bookmark to the old m365.cloud.microsoft address, it still works and redirects you to the new site.

### Key terms in plain language

| Term                 | What it means                                                                                                                      |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------|
| Microsoft Copilot    | An AI assistant that searches, summarizes and reasons over web and work information for you.                                       |
| Work IQ              | The switch that lets Copilot use your work files, mail, meetings and chats. It only sees what you already have permission to open. |
| Grounding            | Where Copilot gets its facts from: the public web, your organization’s content, or both.                                           |
| Response mode        | How long Copilot thinks before answering: Auto, Quick response or Think deeper.                                                    |
| Citation / reference | A link showing where a fact came from. Click it to check the answer.                                                               |
| Copilot Page         | An editable, shareable page created from a Copilot answer.                                                                         |
| Researcher agent     | A built-in agent for deep, multi-Task research and summarizing long documents.                                                     |
| Analyst agent        | A built-in agent for number-crunching, such as financial calculations and charts.                                                  |

### The lab scenario

You have just joined Caldova DIY, a home improvement retailer with seven stores across Washington State plus an online store (Caldova Retail Online). You are the new retail operations analyst, and the quarterly business review is in two days. You need three things:

2.  The market context: how is the home improvement industry doing?

3.  Caldova DIY’s own numbers for the quarter.

4.  The company rules (the markdown and clearance policy) that govern pricing decisions.

Exercise 1 covers the market. Exercise 2 covers the company’s files and the final briefing.

## Exercise 1: Get to know Microsoft Copilot

**Goal:** Learn what Copilot can do using only the public web, and how your choice of response mode and AI model changes the answer.

**Scenario:** Before you look at any Caldova DIY numbers, you need the market context. For example: is 7.5% growth in a quarter good or bad for this industry?

### Task 1: Open Copilot and switch Work IQ off

1.  Open your web browser and go to <https://copilot.cloud.microsoft/>. Sign in if asked.

    ![Lab 1 screenshot 1](media/image-01.png)

2.  In the prompt box, select **Chat**. (The app opens in Cowork by default. This lab uses regular Chat.)

    ![Lab 1 screenshot 2](media/image-02.png)

3.  Look at the top left of the prompt area for the **Work IQ** button, next to the **Auto** selector.

4.  Select **Work IQ** to switch it off. The button now appears crossed out.

    ![Lab 1 screenshot 3](media/image-03.png)

> **Why turn it off?** Market data lives on the public web, not in your company’s files. With Work IQ off, Copilot can’t see your files, mail, meetings or chats, so every fact must come from a public source that you can click and check.
>
> ✅ **Checkpoint:** Chat is selected and Work IQ is crossed out.

### Task 2: Ask a broad market question

2.  Copy the prompt below, paste it into the prompt box, and select **Send**.

```text
I've just joined a home improvement retailer as an operations analyst.
Give me the state of the US home improvement retail market right now:
demand, consumer behaviour, and the pressures on retail margin.
Under 150 words, with a link for anything you state as a fact.
```

![Lab 1 screenshot 4](media/image-04.png)

1.  Read the answer. Notice that you gave Copilot no file, website or link, yet it searched the web and returned references you can click.

    ![Lab 1 screenshot 5](media/image-05.png)

2.  Click one reference to open its source and check a fact.

    ![Lab 1 screenshot 6](media/image-06.png)

> **Remember:** An answer with no reference is an answer you can’t verify. Always check the sources.

### Task 3 : Ask for deeper reasoning

The selector to the right of Work IQ (it currently shows **Auto**) sets the response mode:

| Mode           | What it does                           | Best for                                                   |
|----------------|----------------------------------------|------------------------------------------------------------|
| Auto           | The copilot decides how long to think. | Everyday use. When in doubt, use this.                     |
| Quick response | Answers right away.                    | Short lookups, rewriting, formatting.                      |
| Think deeper   | Think longer for better answers.       | Multi-Task analysis, trade-offs, ranking, “why” questions. |

1.  Select **Auto**, then select **Think deeper**.

    ![Lab 1 screenshot 7](media/image-07.png)

2.  Copy and paste the prompt below, then select **Send**.

```text
I'm preparing a market briefing on the US home improvement retail sector for the quarter just ended.
Research and cite, with a source and date for each:
- Comparable-store sales at the large national home improvement retailers
- US housing starts and existing home sales
- The prevailing 30-year mortgage rate
- Producer prices for lumber and building materials
Prefer Washington State or Pacific Northwest figures where they exist, and say when you substituted national data.
Then answer, showing your working:
1. Is this market growing or shrinking in real terms once inflation is stripped out? Show the arithmetic and say which inflation figure you applied.
2. Which two indicators best predict next quarter's DIY demand, and what are they saying right now? Say how far ahead each one leads.
3. Where would you expect margin pressure to show up first, and why? Argue against your own answer before you commit to it.
Flag anything you could not source. Do not present an estimate as a fact.
```

2.  Wait for the answer. It takes longer than Task 2, usually under a minute.

3.  Scroll up to your Task 2 answer. Select **Reasoned for** above each answer to see how long Copilot thought and how it reasoned.

4.  Compare the two answers:

|             | Task 2 (Auto)       | Task 3 (Think deeper)                 |
|-------------|---------------------|---------------------------------------|
| References  | A few, lightly used | Many, tied to specific figures        |
| Numbers     | Described           | Found, then used in calculations      |
| Uncertainty | Smoothed over       | Named, with a “could not source” list |
| Conclusion  | A summary           | A position, argued against itself     |

> **Tip:** A simple question gets a fast answer whatever mode you pick, and a complex question gets deep thinking even on Auto. When in doubt, leave it on Auto.

### Task 4: Change the AI model

1.  Open the selector to the right of Work IQ again.

2.  Below the response modes, find the model providers: **Claude** (Anthropic) and **GPT** (OpenAI).

    ![Lab 1 screenshot 8](media/image-08.png)

3.  Point to **Claude** to open its submenu, then choose a model such as **Sonnet 5.5**. (Model names and availability depend on your organization’s settings.)

    ![Lab 1 screenshot 9](media/image-09.png)

4.  Check that the selector now shows the model you picked.

5.  Use the following prompt and compare the output with Exercise 1 Task 1 prompt:

```text
I've just joined a home improvement retailer as an operations analyst.
Give me the state of the US home improvement retail market right now:
demand, consumer behaviour, and the pressures on retail margin.
Under 150 words, with a link for anything you state as a fact.
```

1.  Review and compare the output.

### Exercise 1 recap

- Grounding is a choice you make before you prompt. Work IQ off (web only) gives different answers from Work IQ on.

- Answer depth depends on the question. When in doubt, use Auto.

- Copilot supports multiple AI models. Answers vary by model, so compare and pick what works for you.

## Exercise 2: Use Work IQ with your organization’s files

**Goal:** Let Copilot find and use your company’s files, apply a policy to a real decision, and produce a cited, review-ready briefing.

**Scenario:** You have the market context. Now you need Caldova DIY’s own quarterly numbers, the rules that govern pricing, and an answer good enough to show leadership in two days.

This exercise uses two Caldova DIY files that are already stored in your organization’s SharePoint:

- Caldova DIY Markdown and Clearance Policy

- Caldova DIY Q2 2026 Store Performance Report

### Task 1: Start a new chat with Work IQ on

1.  Select **New** in the left pane to start a new conversation.

2.  A new chat keeps your last setting, so Work IQ is still crossed out. Select **Work IQ** to switch it back on.

3.  From the model selector, select **Auto**. Sometimes selected by default only.

> ✅ **Checkpoint:** Work IQ is no longer crossed out. Copilot can now use your organization’s content.

### Task 2: Summarize the policy

2.  Copy and paste the prompt below, then select **Send**.

```text
Find the Caldova DIY Markdown and Clearance Policy document, then summarize the markdown clearance policy in five bullets for the Caldova DIY leadership team, who have 60 seconds before the quarterly business review starts.
After each bullet, cite the section it came from.
```

1.  Select a citation, for example the document name after **From**. The source opens in a read-only preview on the right, so you can check details without leaving the chat.

### Task 3: Apply the policy to a real decision

A summary is useful, but checking whether a specific plan follows the rules is far more valuable.

1.  Copy and paste the prompt below, then select **Send**.

```text
I'm the category manager for Garden & Outdoor.
I want to run a 17% markdown on patio furniture starting next Tuesday to clear inventory before the season closes.
Walk me through exactly what this policy requires:
- Who has to approve it
- How much lead time is required
- What I have to attach to the request
- Whether next Tuesday is achievable at all
Quote the governing section for each requirement, and tell me if any part of my plan isn't allowed.
```

3.  Watch how Copilot breaks your request into separate requirements, checks your plan against each one, and gives an overall conclusion.

4.  Check that each conclusion points back to a quoted policy section.

### Task 4: Let Copilot find the report by itself

Do not attach a file or paste a link. Let Work IQ search for the report.

1.  Copy and paste the prompt below, then select **Send**.

```text
Find the Caldova DIY Q2 2026 performance report and cross-reference it with the policy.
Build a table of all stores besides online with these columns:
- Store
- Gross Margin
- Year-over-year growth
- Store-level inventory
Use only figures actually printed in that report.
Where the report does not state a value, write "not stated."
Do not estimate, calculate, or infer anything.
```

2.  When the answer appears, check these three things:

- **Copilot found the file on its own.** You never named its location. Check the citations to confirm the Q2 2026 performance report was used.

- **The inventory column says “not stated.”** The report deliberately leaves out store-level inventory, and its methodology appendix says so. Telling Copilot not to invent values is how you get a grounded answer instead of a plausible-sounding one.

- **Permissions are respected.** Copilot only sees files you could already open yourself, so it never widens your access.

### Task 5: Turn the answer into a deliverable

1.  In the same chat, copy and paste the prompt below, then select **Send**.

```text
Turn this into a one-page pre-read for the Caldova DIY quarterly business review:
- Title
- Three findings with evidence
- Three recommended actions with owners left blank
- Open questions
```

2.  When the pre-read is complete, go to the bottom of the answer, select **More options (…)**, then select **Edit in Pages**.

    ![Lab 1 screenshot 10](media/image-10.png)

3.  After a few seconds the pre-read opens as a Copilot Page on the right, and the chat shows **Page created**.

4.  Review the page against the original sources and edit it directly to fix or add anything. Example: the report does describe Spokane’s competitive pressure and declining foot traffic, so don’t accept a claim that no cause is given.

    ![Lab 1 screenshot 11](media/image-11.png)

5.  Leave the action owners blank until they are agreed.

    ![Lab 1 screenshot 12](media/image-12.png)

6.  You can review recipients with the share icon at the top right, but in this lab share only if your facilitator tells you to.

> **Note:** Always build the pre-read in the chat first, then open it in Pages. If you ask the chat to rewrite a page that’s already open, it may say it succeeded without changing the page. To change a page later, ask in the chat and open the new answer in Pages again.

### Exercise 2 recap

- **Let Work IQ find the source.** Name what you need and let search locate it, then always check what it cited.

- **A summary is not an answer.** Applying a policy to a real decision, with the governing section quoted, is where the value is.

- **Work IQ respects permissions.** It only uses content you can already access.

- **Copilot Pages** turn chats into shareable reports you can keep editing and share with colleagues.

## Exercise 3: Deep analysis with the Researcher agent

**Goal:** Use the Researcher agent to analyze a long, complex report and connect information spread across many sections.

**Scenario:** You are a regional vice president reviewing the annual performance report for the fictional Caldova Grand Hotel & Resort. Instead of reading all 18 sections yourself, you’ll ask Researcher to find the most urgent problems and check whether the report’s recommendations cover all of them.

### Task 1: Download the sample report

1.  Download the **Caldova Grand Hotel Performance Report** PDF from the link provided in your lab materials.

### Task 2: Open the Researcher agent

1.  Go to <https://copilot.cloud.microsoft/>.

    ![Lab 1 screenshot 13](media/image-13.png)

2.  Select **Plugins** in the left pane, then select **Researcher** under **Added**.

    ![Lab 1 screenshot 14](media/image-14.png)

3.  The agent opens with the prompt **What do you want to research today?**

    ![Lab 1 screenshot 15](media/image-15.png)

### Task 3: Upload the report

1.  Select **+** in the prompt box, then select **Upload images and files**.

    ![Lab 1 screenshot 16](media/image-16.png)

2.  Choose **Caldova_Grand_Hotel_Performance_Report.pdf**.

    ![Lab 1 screenshot 17](media/image-17.png)

3.  Wait until the file appears in the prompt box before you send anything.

### Task 4: Ask for an executive briefing

1.  Copy and paste the prompt below, then select **Send**.

```text
Create an executive briefing for the GM that summarizes:
- The five most urgent operational issues
- Their root causes
- Their financial impact
- Recommended fixes
Source every finding from this report.
```

![Lab 1 screenshot 18](media/image-18.png)

2.  If Researcher asks a clarifying question (for example, how long the briefing should be), reply **go ahead**.

3.  Researcher works for a few minutes. While it works, notice that it:

- Creates a **Research Plan** and shows its **Thought process**.

- Finds issues across many sections (housekeeping, WiFi, HVAC, food and beverage margins, elevator maintenance).

- Traces each issue to a root cause and adds up the financial impact from different tables.

- Links each issue to a recommendation in Section 16.

![Lab 1 screenshot 19](media/image-19.png)

### Task 5: Ask for a gap analysis

1.  Stay in the same conversation. Make sure the prompt box still shows **Research** or **Researcher**. If it shows **Message Copilot** instead, type **@Researcher** and select it again.

2.  Copy and paste the prompt below, then select **Send**.

```text
Identify every metric in this report that is trending in the wrong direction or below target.
For each one, trace the root cause and map it to a specific recommendation.
Are there any gaps where a problem exists but no recommendation addresses it?
```

![Lab 1 screenshot 20](media/image-20.png)

3.  The answer usually arrives in a couple of minutes. Look for:

- **Metrics below target,** such as housekeeping SLA compliance at 77% vs. a 90% target, or WiFi satisfaction at 3.60 vs. a 4.0 benchmark.

- **Metrics getting worse,** such as food and beverage margins, linen costs and parking revenue.

- **Each problem mapped** to a recommendation (R1 to R10).

- **Gaps:** problems with no matching recommendation (for example linen costs, parking revenue or valet retrieval time).

  ![Lab 1 screenshot 21](media/image-21.png)

![Lab 1 screenshot 22](media/image-22.png)

> **Try this:** Ask a follow-up such as **What’s the strongest counterargument to your top recommendation?** to see how researchers handle critical thinking.
>
> **Key takeaways:** Researcher excels at connecting information across a long document. Asking for root causes and gaps makes it reason deeply instead of just summarizing. Follow-up prompts in the same chat build on earlier answers.

## Lab summary

Congratulations, you have finished the lab. You used Microsoft Copilot Chat to get answers you can check, first from the public web and then from your organization’s own files through Work IQ, and you turned the results into a briefing ready for review.

In Exercise 1, you switched Work IQ off so that every fact came from a public source you could click and verify. You compared the Auto and Think deeper response modes and tried different AI models. You saw that grounding is a choice you make before you prompt, that answer depth depends on the question, and that answers vary by model. In Exercise 2, you switched Work IQ on and let Copilot find the Caldova DIY Markdown and Clearance Policy by name. You summarized it with citations and applied it to a real decision, a 17% patio furniture markdown. You then pulled store figures from the Q2 2026 performance report without naming the file, and turned the result into a one-page pre-read in Copilot Pages. In the optional Exercise 3, you used the Researcher agent on the Caldova Grand Hotel Performance Report to build an executive briefing on the five most urgent issues. A gap analysis then showed which problems had no matching recommendation.

Three habits matter most. Always open the citations, because an answer with no source can’t be verified. Tell Copilot not to guess, for example by asking it to write “not stated” when a value is missing, so that you get a grounded answer instead of a plausible-sounding one. Remember that Work IQ only uses content you already have permission to open, so it never widens your access. The real value of Copilot is not in summarizing a document but in applying a policy or a report to a real decision, with the governing section quoted so that you can check it.

Before you share anything, review it against the original sources, edit it directly, and leave decisions such as action owners blank until they are agreed. To keep going, try these prompts with your own company’s policies and reports, experiment with response modes and models on the questions you ask most often, and explore other Copilot agents such as Analyst for calculations and charts.
