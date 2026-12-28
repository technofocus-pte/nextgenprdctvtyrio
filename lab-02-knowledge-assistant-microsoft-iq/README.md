# Lab 2 – Build a Knowledge Assistant with Microsoft IQ

**Scenario:** Caldova Pharma \| **Estimated duration:** 30 minutes (maximum)

## **Lab objectives**

In this lab you will build a SharePoint-grounded Copilot Agent that gives Caldova Pharma teams fast, trusted answers from approved documents. You will then tighten its behavior in Copilot Studio with custom instructions and a topic and connect it to a second specialized agent using multi-agent orchestration.

## **Scenario**

Quality, manufacturing, and regulatory colleagues at Caldova Pharma lose valuable time searching through SOPs, batch-release updates, product specifications, and shift handover notes. In a regulated (GxP) environment, an answer is only useful if it comes from the current, approved document. The **Caldova Knowledge Assistant** gives staff instant, cited answers drawn only from verified SharePoint content, and hands off regulatory and drug-safety questions to a specialist agent.

**Note:** All lab content is fictional training data. Do not upload real patient, clinical or confidential company information.

## **Exercise 1: Create and configure your Copilot Agent** 

Microsoft IQ is a unified intelligence layer that brings contextual, work-aware AI into your apps and agents. Here you ground an agent in verified, organization-specific content, so its answers are both intelligent and trustworthy.

### **Task 1: Create the Caldova site and upload content**

1.  Go to +++https://m365.cloud.microsoft/+++ and sign in with your Microsoft 365 Copilot account.

    1.  Username: <+++@lab.CloudPortalCredential(User1).Username>+++

    2.  TAP Token: <+++@lab.CloudPortalCredential(User1).AccessToken>+++

2.  From the left navigation, select **App Launcher**, then **SharePoint**.

3.  Select **Build** .  
    ![Screenshot](images/image-01.png)

4.  **Select Site.**  
    ![Screenshot](images/image-02.png)

5.  Select **Standard Team** \> **Use template**.  
    ![Screenshot](images/image-03.png)

![Screenshot](images/image-04.png)

6.  Enter the site name +++CaldovaSite+++ and select **Create site**.  
    ![Screenshot](images/image-05.png)

**Note:** If the site address is already taken, add a 3-digit number to the end of the name (for example, CaldovaSite417).

7.  Select **Go to site**.  
    ![Screenshot](images/image-06.png)

8.  Under **Documents**, select +**Create or Upload** \> **Folder upload**.  
    ![Screenshot](images/image-07.png)

9.  Browse to C:\Labfiles\Lab6-Lab files, select the **Caldova Case Study** folder, then **Open** \> **Upload**.  
    ![Screenshot](images/image-08.png)

10. Check for **Product Specs**, **Batch Release Updates**, **Shift Handover Notes** and **Regulatory Documents**.  
    ![Screenshot](images/image-09.png)

**Note:** The agent can only answer from content that exists in the site and is accessible through its knowledge sources. Confirm all five folders are uploaded before testing.

### **Task 2: Create the agent**

1.  Return to the M365 Copilot window.  
    ![Screenshot](images/image-10.png)

2.  Select Agent\> **New Agent.**  
    ![Screenshot](images/image-11.png)

3.  Select Skip.  
    ![Screenshot](images/image-12.png)

4.  Enter the following:

    1.  **Name:** +++Caldova Knowledge Assistant+++

    2.  **Description:** +++Helps Caldova Pharma staff find SOPs, specifications and project updates+++

    3.  **Instructions:** +++Provide concise answers using only verified information from the included SharePoint sources+++  
        ![Screenshot](images/image-13.png)

5.  In SharePoint, copy the URL of the **Caldova Case study documents**. Back in M365 Copilot, open the **Knowledge** tab, paste the URL and press **Enter**.  
    ![Screenshot](images/image-14.png)

6.  Review the documentation:  
    ![Screenshot](images/image-15.png)

7.  Select **Create**, then **Go to agent**.  
    ![Screenshot](images/image-16.png)  
    ![Screenshot](images/image-17.png)

### **Task 3: Test your agent**

Testing validates both grounding and answer quality, which reflects the **Trust** dimension of Microsoft IQ: agents should surface only verified, relevant information.

1.  In your agent chat, paste and send: +++Summarize the latest batch release project update+++  
    ![Screenshot](images/image-18.png)

2.  Review the output. Does it come from your uploaded documents, and does it avoid inventing details?

![Screenshot](images/image-19.png)

![Screenshot](images/image-20.png)

## **Exercise 2: Advanced instructions in Copilot Studio** 

Copilot Studio offers a richer editing surface than the SharePoint creator, including detailed instructions, fallback handling and topic-based routing.

### **Task 1: Move the agent to Copilot Studio**

1.  Select Agents from the left navigation bar and select Caldova Knowledge Assistant. Select the ellipsis (...) next to your agent.  
    ![Screenshot](images/image-21.png)

2.  Choose **Edit**.  
    ![Screenshot](images/image-22.png)

3.  Select the ellipsis in the upper left and choose **Copy to Copilot Studio** \> **Get Started**.  
    ![Screenshot](images/image-23.png)

4.  Select **Get Started.**  
    ![Screenshot](images/image-24.png)

5.  Select your default environment and **Continue**.  
    ![Screenshot](images/image-25.png)

6.  In Copilot Studio, remove “copy” from the agent name, then replace the instructions with:

+++You are the Caldova Knowledge Assistant for Caldova Pharma quality, manufacturing and regulatory teams. Only answer questions using content from the connected SharePoint sources. Always cite the document name and section. If a question falls outside your knowledge sources, respond: “I don’t have that information. Please check with your QA lead or visit the Caldova intranet.” Keep responses to 3-5 bullet points. Do not speculate, and do not provide medical advice or information that is not present in a source.+++  
![Screenshot](images/image-26.png)

5.  Select **Create**. When the status shows **Ready**, select **Publish** (twice, to confirm).

![Screenshot](images/image-27.png)

![Screenshot](images/image-28.png)![Screenshot](images/image-29.png)

### **Task 2: Add an out-of-scope topic**

Topics are rule-based conversation flows that fire when specific phrases are detected.

1.  Go to **Topics** \> **+ Add a topic** \> **From blank**.  
    ![Screenshot](images/image-30.png)

2.  Name it +++Out-of-Scope Redirect+++.

3.  Under **Trigger**, add these phrases, one per line:

    1.  I need help with something else

    2.  This is not related to my work

    3.  I have a different question

    4.  Can you give me medical advice?

![Screenshot](images/image-31.png)

4.  Select **+** below the trigger \> **Send a message.**  
    ![Screenshot](images/image-32.png)

5.  Paste the following message:  
      
    +++I specialize in Caldova Pharma SOPs, product specifications and project updates. For other topics, please contact your QA lead or visit the Caldova intranet. Is there anything else I can help you with in my area?+++  
    ![Screenshot](images/image-33.png)

<!-- -->

5.  Select **Save**, then **Publish** (twice).  
    ![Screenshot](images/image-34.png)![Screenshot](images/image-35.png)![Screenshot](images/image-36.png)

### **Task 3: Test the agent**

1.  Select **Test** in the upper menu.  
    ![Screenshot](images/image-37.png)

2.  Send: +++I have a different question+++  
    ![Screenshot](images/image-38.png)

3.  Review the output. The agent should return your redirect message.  
    ![Screenshot](images/image-39.png)

## **Exercise 3: Multi-agent orchestration** 

Real enterprise workflows often need several specialized agents. Here, your primary agent hands regulatory and drug-safety questions to a second agent.

### **Task 1: Create the handoff topic**

1.  In **Topics**, select **+ Add a topic** \> **From blank**.  
    ![Screenshot](images/image-40.png)

2.  Name the topic as+++Handoff to Regulatory Agent+++.  
    ![Screenshot](images/image-41.png)

3.  Trigger phrases: “regulatory submission”, “adverse event”, “labeling change”, “variation filing”, “safety report”.  
    ![Screenshot](images/image-42.png)

4.  Add a **Send a message** node with:

+++That question is outside my area. I’m connecting you to the Regulatory & Safety Assistant who can help with that. One moment please.+++  
![Screenshot](images/image-43.png)

![Screenshot](images/image-44.png)

5.  Select **Save** and **Publish**.  
    ![Screenshot](images/image-45.png)![Screenshot](images/image-46.png)

### **Task 2: Create the secondary agent**

1.  In Copilot Studio, select **Agents** \> **+ Create blank agent**.  
    ![Screenshot](images/image-47.png)

2.  Name it +++Regulatory & Safety Assistant+++ and select **Create**.  
    ![Screenshot](images/image-48.png)

3.  Next to **Instructions**, select **Edit** and paste:

+++You are the Regulatory & Safety Assistant for Caldova Pharma. You handle queries about regulatory submissions, labeling changes, variation filings and adverse event reporting procedures. Use only verified content from your connected sources and always cite the source and section. If a query falls outside your scope, say: “That’s outside my remit. Please contact the appropriate team.+++  
![Screenshot](images/image-49.png)

4.  In **Knowledge**, select **+ Add knowledge.**  
    ![Screenshot](images/image-50.png)

5.  Select **SharePoint.**  
    ![Screenshot](images/image-51.png)

6.  Selec t **Browse items** \> **More places** \> **CaldovaSite**, choose **Regulatory Documents**, then **Confirm selection.** ![Screenshot](images/image-52.png)

7.  Select **Add to agent.**  
    ![Screenshot](images/image-53.png)

8.  Select **Publish**.  
    ![Screenshot](images/image-54.png)

### **Task 3: Connect it to the primary agent**

1.  Open the **Caldova Knowledge Assistant** from the **Agents** menu.  
    ![Screenshot](images/image-55.png)

2.  In the **Agents** section, select **+ Add.**  
    ![Screenshot](images/image-56.png)

3.  Choose **Regulatory & Safety Assistant**.  
    ![Screenshot](images/image-57.png)

4.  Paste this description and select **Add and configure.**

+++Use this agent when users ask about regulatory submissions, labeling changes, variation filings, adverse event reporting, safety reports or health authority queries. Routes regulatory and drug-safety questions to the Regulatory & Safety Assistant for accurate resolution.+++  
![Screenshot](images/image-58.png)

4.  Under the completion step, expand **After running** and select **Send specific response.**  
    ![Screenshot](images/image-59.png)

5.  Paste the following message:

+++Your request relates to regulatory and drug-safety support. Transferring you now to the Regulatory & Safety Assistant for accurate assistance.+++  
![Screenshot](images/image-60.png)

5.  Select **Publish** (twice).  
    ![Screenshot](images/image-61.png)  
    ![Screenshot](images/image-62.png)

### **Task 4: Test the end-to-end flow**

1.  In the test chat, send: +++What is the process for reporting an adverse event?+++  
    ![Screenshot](images/image-63.png)

2.  Review the output. The primary agent should show the handoff message, and the answer should cite a document from the Regulatory Documents folder.  
    ![Screenshot](images/image-64.png)

## **Summary**

In this lab you created a SharePoint-grounded Caldova Knowledge Assistant that answers only from verified content, refined its behavior in Copilot Studio with cited, concise instructions and an out-of-scope redirect topic, and built a multi-agent handoff to a Regulatory & Safety Assistant. Together these show how Microsoft IQ combines trusted knowledge boundaries with specialized agents to support compliant work in a pharmaceutical setting.
