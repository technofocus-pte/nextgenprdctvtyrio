# Lab 5 - Extend Microsoft Copilot chat with HR agent built using Microsoft Copilot studio

## **Scenario**

Caldova Pharma is a global pharmaceutical company with research, manufacturing and regulatory teams spread across several countries. Employees often ask HR about policies, career growth and learning pathways, and recruiters need quick answers from the hiring pipeline for specialist roles such as quality, regulatory, clinical and drug safety positions.

Caldova’s HR and IT teams decide to build a dedicated **Agentic HR** agent with Microsoft Copilot Studio. The agent is declaratively defined, hosted inside Microsoft 365 Copilot Chat, and grounded in HR content stored on a SharePoint site, so employees and recruiters get conversational answers without leaving Copilot Chat.

**Note:** All data in this lab is fictional. Candidate names and details are made up and contain no real personal information.

## **Objectives**

By completing this lab you will:

- Create a SharePoint communication site and upload HR content to it.

- Build a declarative agent in Copilot Studio for Microsoft 365 Copilot Chat.

- Define the agent’s purpose, tone and behaviour with natural language instructions.

- Add SharePoint files as knowledge sources.

- Publish the agent and test it in Copilot Chat against structured recruitment data.

## **Time plan**

| **Exercise** | **Focus**                                   | **Time**   |
|--------------|---------------------------------------------|------------|
| 1            | Create the SharePoint site and upload files | 8 min      |
| 2            | Create the declarative agent                | 7 min      |
| 3            | Add knowledge, publish and test             | 12 min     |
| Buffer       | Sign-in prompts and consent screens         | 3 min      |
| **Total**    |                                             | **30 min** |

## **Lab files**

The lab files are in **C:\LabFiles\Labfiles**:

| **File**                       | **Purpose**                                                 |
|--------------------------------|-------------------------------------------------------------|
| Sample-list-of-candidates.xlsx | Required. Recruitment tracker with 20 fictional candidates. |
| Caldova-HR-Policy-Summary.docx | Optional stretch. Leave, learning and GxP training policy.  |
| Caldova-Learning-Pathways.docx | Optional stretch. Role-based learning pathways.             |

## **Exercise 1: Create the SharePoint site (8 min)**

You will create a SharePoint communication site and upload the sample documents.

1.  In a new browser window, go to +++https://m365.cloud.microsoft/chat/+++ and sign in.

    1.  Username: <+++@lab.CloudPortalCredential(User1).Username>+++

    2.  Temporary Access Password: <+++@lab.CloudPortalCredential(User1).TAP>+++

2.  Select **Apps** in the left pane, then **SharePoint** once the apps have loaded.  
    ![Screenshot](images/image-01.png)

3.  Select **Build**\> S**ite**.  
    ![Screenshot](images/image-02.png)

4.  Select **Communication site\>Standard communication.**  
    ![Screenshot](images/image-03.png)

5.  Select **Use template**.  
    ![Screenshot](images/image-04.png)

6.  Enter +++Caldova HR+++ as the site name and select **Next**, then **Create site**.  
    ![Screenshot](images/image-05.png)

7.  Note down the URL of the new site.

8.  Select **Documents** in the menu bar, then **+ Create or upload** \> **Files upload**.  
    ![Screenshot](images/image-06.png)

9.  From **C:\LabFiles\Labfiles**, select all three files and upload them.  
    ![Screenshot](images/image-07.png)

10. Select the three dots next to **Sample-list-of-candidates.xlsx**, choose **Share** \> **Copy link**, and paste the link into Notepad. Do the same for the two Word files if you plan to do the optional stretch.  
    ![Screenshot](images/image-08.png)

**Note:** The agent can only answer from content that exists on the site and that your account is allowed to see.

## **Exercise 2: Create the declarative agent**

You will create a declarative agent in Copilot Studio and host it in Microsoft 365 Copilot Chat.

1.  Go to +++https://copilotstudio.microsoft.com+++ and sign in with the same credentials.  
    ![Screenshot](images/image-09.png)

2.  Select **Agents** in the left navigation, then select **Microsoft 365 Copilot** (listed as Copilot for Microsoft 365) from the list. In the page that opens, select **New Agent** to create a new agent for Microsoft 365 Copilot Chat.  
    ![Screenshot](images/image-10.png)

3.  Enter the following details and select **Create**:

    1.  **Name:** +++Agentic HR+++

    2.  **Instructions:** +++Emphasize everything that helps team building, inclusion and the growth mindset. Have a professional tone. Use only the information in the connected knowledge sources. Never reveal personal contact details, and say so politely if the information is not available.+++  
        ![Screenshot](images/image-11.png)

4.  Select **Save.**  
    ![Screenshot](images/image-12.png)

## **Exercise 3: Add knowledge, publish and test** 

### **Task 1: Add SharePoint knowledge**

1.  Under **Knowledge**, select **+ icon**.  
    ![Screenshot](images/image-13.png)

2.  Select **SharePoint.**  
    ![Screenshot](images/image-14.png)

3.  Paste the link of **Sample-list-of-candidates.xlsx** that you copied earlier, and select **Add**.  
    ![Screenshot](images/image-15.png)

4.  Select **Add to agent**.  
    ![Screenshot](images/image-16.png)

5.  Review the knowledge section:  
    ![Screenshot](images/image-17.png)

### **Task 2: Publish and add to Copilot Chat**

1.  Select **Publish**, then **Publish** again to confirm.  
    ![Screenshot](images/image-18.png)![Screenshot](images/image-19.png)

2.  Under **Share link**, select **Copy**, then **Done**.  
    ![Screenshot](images/image-20.png)

3.  You can add the name, group or email of the person you want to share the agent with.

### **Task 3: Test the agent**

1.  Navigate to the **Preview** tab. Send this message:

+++Show me a list of candidates for HR with role “HR Director” or “HR Manager”+++  
![Screenshot](images/image-21.png)

2.  If you are asked for approval, follow these steps. Otherwise go to step 3.

    1.  In the **Data to be shared with Agentic HR** message, select **Allow once**.

    2.  If asked to sign in, select **Sign in to Agentic HR**, then **Connect**, then **Submit** once connected.

    3.  Resend the message from step 1.

> ![Screenshot](images/image-22.png)

3.  Check the result. You should see four candidates, with their roles, locations and interview stages.

4.  Send a second, more specific question:

+++Which candidates in the Quality or Regulatory departments have GxP experience and are at the Interview stage?+++  
![Screenshot](images/image-23.png)

5.  Check the result against the answer key below. If the agent cannot answer something, it should say so instead of guessing.  
    ![Screenshot](images/image-24.png)

## **Answer key**

| **Prompt**                                             | **Expected result**                                                                                                                             |
|--------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| HR Director or HR Manager                              | Amara Okafor (HR Director, Basel), Daniel Weiss (HR Manager, Boston), Priya Raman (HR Manager, Hyderabad), Marta Kowalski (HR Director, Warsaw) |
| Quality or Regulatory, GxP experience, Interview stage | Lena Fischer (QA Manager), Ethan Clarke (Regulatory Affairs Specialist), Hannah Schmidt (Medical Writer)                                        |
| Annual leave carry-over (stretch)                      | Up to 5 unused days, to be used by 31 March of the next yea                                                                                     |

Outputs can vary between sessions and tenants. Judge the result by whether it matches the data in the file.

## **Troubleshooting**

- **Agent says it cannot find the data:** confirm the file link is correct and you have access to the site, then publish again.

- **No approval prompt appears:** this is normal if consent was already granted. Check the result directly.

- **Agent not listed in Copilot Chat:** use the share link from the publish step and select **Add**.

## **Summary**

You created a SharePoint communication site, built the **Agentic HR** declarative agent in Copilot Studio, grounded it in a SharePoint recruitment tracker, published it to Microsoft 365 Copilot Chat and tested it with natural language questions. This shows how Copilot Studio lets organisations build domain-specific agents that use enterprise knowledge securely inside the Microsoft 365 experience.
