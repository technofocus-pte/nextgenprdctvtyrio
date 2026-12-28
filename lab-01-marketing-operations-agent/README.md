# Lab 1- Build an Enterprise Marketing Operations Agent with Microsoft 365 Copilot

*Estimated duration: 30 minutes*

# **Scenario**

Caldova Retail is a growing omnichannel retailer with 12 stores and an online business. Its campaign briefs vary by author; channel assets sound inconsistent, and adapting a campaign often means starting again.

As Marketing Operations Lead, you must get the Summer Clearance campaign ready for leadership approval by Friday. You will build the Caldova Retail Marketing Advisor to plan it, create the assets, adapt it, and package it for approval.

# **Objectives**

- Build a custom agent with instructions, knowledge, and image generation.

- Generate a structured campaign brief, a hero banner and channel assets.

- Adapt the campaign for loyalty members and store regions.

- Prepare an executive approval package as a Word document.

# **Key personas**

| **Persona**              | **Role and need**                                             |
|--------------------------|---------------------------------------------------------------|
| Priya Nair (you)         | Marketing Operations Lead. Owns planning and execution.       |
| David Kim                | VP of Marketing. Wants a two-minute read with KPIs and risks. |
| Sam Osei                 | Creative Director. Needs first-draft copy and imagery.        |
| Regional Store Directors | North, South, Urban and Rural. Need local relevance.          |

# **Before you begin**

- A Microsoft 365 Copilot account with permission to create agents.

- Download **Caldova_Summer_Clearance_Facts.docx** and **Caldova_Brand_Voice_Guide.docx**.

| **Exercise**                              | **Time** |
|-------------------------------------------|----------|
| 1\. Create the agent                      | 7 min    |
| 2\. Build the campaign brief              | 7 min    |
| 3\. Create channel assets                 | 6 min    |
| 4\. Adapt for loyalty members and regions | 5 min    |
| 5\. Prepare the approval package          | 5 min    |
| Total                                     | 30 min   |

| **Alert- Outputs** vary between users and sessions. Check them against the facts file, not against a neighbour’s screen. Menu labels may also differ by tenant. |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|

# **Exercise 1: Create the agent (7 min)**

## **Task 1: Sign in and start a new agent**

1.  Go to +++https://m365.cloud.microsoft/chat/+++ and sign in.  
    ![Screenshot](images/image-01.png)

2.  In the left navigation, select **New agent** (or **Create agent**; some tenants list agents under **Plugins**).  
    ![Screenshot](images/image-02.png)

3.  Select **Skip** to configure the agent manually.  
    ![Screenshot](images/image-03.png)

## **Task 2: Configure the agent**

1.  In **Name**, enter +++Caldova Retail Advisor+++

2.  In **Description**, enter +++Plans, creates and adapts Caldova Retail marketing campaigns for executive approval.+++

3.  In **Instructions**, paste the following:

```text
<tr class="header">
<th>+++You are the Caldova Retail Marketing Advisor. You help the Caldova Retail marketing team plan, create, adapt and prepare multi-channel campaigns for executive approval.
SCOPE
- Act as a marketing operations strategist and creative producer.
- Politely decline requests unrelated to marketing, brand or campaign operations.
FULL CAMPAIGN BRIEFS
When asked for a campaign, plan or brief, include these labelled sections: 1. Campaign Objective 2. Target Audience 3. Key Messaging 4. Channels 5. Timeline 6. KPIs 7. Risks and Assumptions 8. Executive Summary (3-5 sentences for a VP) 9. Creative Assets.
For other requests, such as one asset or a short edit, answer only what was asked.
STYLE
- Professional, concise and action-oriented.
- Follow the Caldova brand voice guide.
GUARDRAILS
- Use the campaign facts file for dates, budget, targets and offer terms.
- Never invent pricing, legal disclaimers or discount terms. Mark missing data as [PLACEHOLDER].
- Never disparage competitors by name. Flag assumptions.
ADAPTING AND EXECUTIVE MATERIALS
- Keep the objective and KPIs unless told otherwise, and state what changed and why.
- For executives, lead with business impact and risk, in a scannable format.+++
```

![Screenshot](images/image-04.png)

4.  In **Knowledge**, select +Add Knowledge.  
    ![Screenshot](images/image-05.png)

5.  Upload **Caldova_Summer_Clearance_Facts.docx** and **Caldova_Brand_Voice_Guide.docx** (the option may be labelled **Attachments**).  
    ![Screenshot](images/image-06.png)![Screenshot](images/image-07.png)

*Note: Make sure that Web Search is Turned on by default.*

6.  Select **Create**, then open the agent and start a chat.  
    ![Screenshot](images/image-08.png)![Screenshot](images/image-09.png)

| **\[!Alert\]** Wait for both files to finish processing before you select **Create**. |
|---------------------------------------------------------------------------------------|

# **Exercise 2: Build the campaign brief (7 min)**

David Kim wants a complete plan before he will consider approval.

1.  Paste this prompt and select **Send**:

```text
<tr class="header">
<th>+++David Kim, our VP of Marketing, must approve the Summer Clearance campaign by Friday.
Using the campaign facts file and brand voice guide, create the full campaign brief.
Split the USD 45,000 budget across channels in a table with a reason for each amount.
Show the timeline week by week with an owner role for each activity.
Give each KPI a target and say how we will measure it.+++
```

![Screenshot](images/image-10.png)

2.  Wait for the output:  
    ![Screenshot](images/image-11.png)

3.  Then request the banner:

| +++Generate a 16:9 hero banner for this campaign: diverse shoppers in summer clothing, bright natural light, coral and teal accents, clear space on the left for the headline “Summer Clearance: Up to 50% off selected apparel”.+++ |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

![Screenshot](images/image-12.png)

Check your result:  
![Screenshot](images/image-13.png)

- All nine sections are present.

- Dates, budget and targets match the facts file.

- The banner is generated. Check any text in the image for spelling errors.

# **Exercise 3: Create channel assets**

Sam Osei’s team needs first drafts for every channel. Stay in the same chat.

1.  Send this prompt:

```text
<tr class="header">
<th>+++Turn this brief into first drafts for Email, Teams announcement, LinkedIn, Instagram, Facebook, SMS and in-store digital signage.
Return one table with these columns: Channel, Copy, Call to action, Tone, Character limit or image size.
The Teams announcement is for store staff: tell them what to do before launch.
Keep SMS under 160 characters and signage headlines to 7 words or fewer.+++
```

![Screenshot](images/image-14.png)

2.  The output is as follows:  
    ![Screenshot](images/image-15.png)

<!-- -->

2.  Generate the social image:

| +++Generate a square Instagram image that matches the hero banner’s colours and style, featuring summer apparel and the words “Up to 50% off”.+++ |
|---------------------------------------------------------------------------------------------------------------------------------------------------|

![Screenshot](images/image-16.png)

3.  Review the output:  
    ![Screenshot](images/image-17.png)

Check your result: seven channels, a Teams message written for staff, an SMS under 160 characters and an image that matches the banner.

# **Exercise 4: Adapt the campaign (5 min)**

## **Task 1: Loyalty members**

1.  Send this prompt:

```text
<tr class="header">
<th>+++Loyalty members should feel rewarded, not sold clearance stock.
Rewrite the email and SMS for them around 48-hour early access from 12 June, with a more premium tone.
Do not add any new discount or perk.
Then list what changed, what stayed the same, and why.+++
```

![Screenshot](images/image-18.png)

2.  Review the output:  
    ![Screenshot](images/image-19.png)

## **Task 2: Store regions**

1.  Send this prompt:

```text
<tr class="header">
<th>+++Adapt the campaign for North, South, Urban and Rural stores using the regional data in the facts file.
Compare them in a table: lead products, headline, priority channels, one local activity and one stock risk.
Keep the campaign objective and KPIs identical for all four.+++
```

![Screenshot](images/image-20.png)

2.  Review the output:  
    ![Screenshot](images/image-21.png)

Check your result: each region uses its own surplus stock and channels, and no new offer terms appear.

# **Exercise 5: Prepare the approval package (5 min)**

1.  Send this prompt:

```text
<tr class="header">
<th>+++Create a one-page Word document that David Kim can scan in under two minutes.
Include: executive summary, expected business impact, top three risks with mitigation and owner, assumptions, success metrics and an approval checklist.
Start with the decision you need from him and by when.
Label any estimate as an estimate.+++
```

![Screenshot](images/image-22.png)

2.  Open the file and confirm it fits on about one page.  
    ![Screenshot](images/image-23.png)

3.  Stress-test the package:

| +++Act as David Kim. Ask the three toughest questions you would raise about this package, then answer each using only the campaign facts and brief. Say clearly where we lack evidence.+++ |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

![Screenshot](images/image-24.png)

3.  Review the output:  
    ![Screenshot](images/image-25.png)

## **Final check**

- The figures match the facts file.

- Legal review, brand review and budget sign-off are on the checklist.

- You can explain which assumptions are still open.

# **Summary**

You built a reusable agent grounded in Caldova Retail’s campaign facts and brand voice. You used it to produce a campaign brief, creative assets, loyalty and regional versions, and an approval package. A person still needs to check the figures, offer terms and imagery before anything is published.
