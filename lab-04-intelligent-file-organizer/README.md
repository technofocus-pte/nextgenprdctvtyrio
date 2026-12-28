# Lab 4: Build an Intelligent File Organiser with Copilot Cowork

## **Lab objectives**

By the end of this lab you will be able to:

- Classify and rename enterprise files using an AI-generated naming convention.

- Apply the YYYY-MM-DD_Topic_DocType convention across a whole OneDrive folder.

- Run a governance audit covering duplicates, stale files, sharing risks and ownership gaps.

- Use human-in-the-loop approval gates before every bulk file operation.

- Generate an Excel governance tracker and post a Teams summary from a single instruction.

- Reorganise clinical documents into functional subfolders with a function-aware naming scheme.

- Explain which governance actions an agent may take without human approval.

## **Lab Scenario**

You are a Power User at **Caldova Pharma**, overseeing a shared OneDrive of 26 mixed files from Clinical, Quality, Regulatory and Manufacturing & Supply teams. File names are inconsistent, copies and old versions are scattered around, and an internal GxP documentation review is coming up. You will use **Copilot Cowork**, an agentic layer that orchestrates OneDrive, SharePoint, Excel and Teams, to classify, rename, audit, report on and reorganise these files. Every bulk action needs your explicit approval before it runs.

**Note:** All lab content is fictional training data. No real patient, subject or company information is included. Outputs vary between users and sessions, and menu labels may differ by tenant, so check results against the answer key at the end rather than a neighbour’s screen.

**Lab Prerequisites**

You need:

- Microsoft 365 Copilot with **Copilot Cowork** enabled.

- Microsoft Teams with permission to post to a channel (team **Caldova Pharma Operations**, channel **General**, or equivalent).

- OneDrive for Business, SharePoint Online and Excel (web or desktop).

- The lab files package **Lab5-Lab files.zip**.

### Setup 

1.  Extract **Lab5-Lab files.zip**. It contains one folder named **Lab Files** with six subfolders: Clinical, Quality, Regulatory, Manufacturing and Supply, Shared Files and Archive Candidates (26 files in total).

2.  In OneDrive, select **My files** \> **Upload** \> **Folder** and upload the whole **Lab Files** folder.

3.  Open **Lab Files / Shared Files**. For each of the three files, select **Share** \> **Copy link settings** and choose **Anyone with the link**, then **Copy link**.

**Note:** If your tenant blocks anyone links, skip step 3. The audit in Exercise 2 will then report the sharing check as clean, and that is an acceptable outcome.

## **Exercise 1: Classify, rename and organise**

Use AI to classify all files, propose a YYYY-MM-DD_Topic_DocType naming scheme, preview the full mapping, then approve and run the batch rename into topic subfolders.

### **Task 1: Submit the classification prompt**

1.  Go to +++https://m365.cloud.microsoft/+++ and sign in with your lab account.  
    ![Screenshot](images/image-01.png)

2.  Open **Microsoft 365 Copilot**, then select the **Cowork** tab.  
    ![Screenshot](images/image-02.png)

3.  Paste this prompt and send it:

+++Analyze the files in my OneDrive “Lab Files” folder. Classify each by type and topic (Clinical, Quality, Regulatory, Manufacturing & Supply), then propose a renaming scheme of the form YYYY-MM-DD\_\<Topic\>\_\<DocType\> based on each file’s content and metadata. Show me the full old-name -\> new-name mapping before renaming anything.+++  
![Screenshot](images/image-03.png)

**Note:** Ignore any “Needs your input” or “Try these next” cards from earlier sessions.

4.  Watch the **Workspace** panel on the right. Cowork finds the folder, lists the subfolders in parallel, and extracts content from all 26 files.  
    ![Screenshot](images/image-04.png)

5.  Select the **Thought process** to see its reasoning.  
    ![Screenshot](images/image-05.png)

### **Task 2: Review the mapping and approve**

1.  When the steps finish, read the table of old name and new name, one row per file. The date basis is marked: \[c\] date found in the content, \[p\] period from the filename, \[m\] modified date, \[s\] inferred season.  
    ![Screenshot](images/image-06.png)

2.  Confirm that Cowork has **stopped and changed nothing**. This is the human-in-the-loop preview gate.

3.  Send this approval, which also asks for the topic subfolders so you need only one round of approvals:

+++Proceed with the suggested renaming. Create one new folder for all renamed files, with subfolders Clinical, Quality, Regulatory, Manufacturing & Supply and Archive, and move each file into its topic subfolder.+++  
![Screenshot](images/image-07.png)

4.  Select Move for the Cowork prompt.  
    ![Screenshot](images/image-08.png)

5.  Review the output:  
    ![Screenshot](images/image-09.png)

### **Task 4: Verify in OneDrive**

1.  In a new tab, open **My files** \> **Lab Files** \> the new **Lab Files-Organized** folder.  
    ![Screenshot](images/image-10.png)

2.  Check that the five topic subfolders exist and that the file counts add up to 26.  
    ![Screenshot](images/image-11.png)

3.  Check that every folder shows **Private** in the Sharing column, apart from any files you shared during setup. Cowork should not have changed any sharing settings.  
    ![Screenshot](images/image-12.png)

## **Exercise 2: Governance audit** 

Audit the files for duplicates, stale content, external sharing and ownership gaps. Produce a report with recommendations, then run exactly one approved action.

### **Task 1: Submit the audit prompt**

In the same Cowork session, send:

+++*Audit my ‘Lab Files’ folder for governance issues: duplicate files, files not modified in over 6 months, files shared externally or with ‘anyone’ links, and files with no clear owner or topic. Recommend an action per finding (archive, delete, restrict sharing) but take no action yet.*+++  
![Screenshot](images/image-13.png)

Cowork should say it already has the inventory and file hashes from Exercise 1 and only runs read-only checks. No files are modified.  
![Screenshot](images/image-14.png)

### **Task 2: Review the report**

Read each section before moving on:

1.  **Duplicates:** exact copies found by identical hash, plus near-duplicate versions.

2.  **Stale files:** archive candidates identified from dates in the filenames and content. Cowork should note that modified dates changed when you renamed the files.

3.  **External shares:** any file with anyone linked, or a clean result.

4.  **No clear owner:** the legacy policy file and the empty spreadsheets.

5.  Read the numbered menu of suggested next steps at the bottom.

## **Exercise 3: Excel tracker and Teams report**

Generate an Excel governance tracker, then post a short summary to Teams, all from one instruction.

1.  In the same session, send:

+++*Create an Excel workbook ‘File Governance Tracker.xlsx’ in Lab Files with one row per file: name, type, topic, last modified, sharing status, action taken. Then post a 3-line summary of today’s cleanup to my Teams channel with a link to the workbook. +*++  
![Screenshot](images/image-15.png)

2.  Watch the Workspace activate the **One Drive** plugin. Select **Move.** ![Screenshot](images/image-16.png)

3.  Select the teams channel in which you want to post the **summary** in.  
    ![Screenshot](images/image-17.png)

4.  When the **Post to channel?** dialog appears, read the message carefully, then select **Send**. Confirm the footer **Sent by Copilot Cowork** is present. This attribution is expected on every AI-generated Teams post.  
    ![Screenshot](images/image-18.png)

5.  Open **File Governance Tracker.xlsx** from the Output panel. Verify 26 rows and six columns: File Name, Type, Topic, Last Modified, Sharing Status, Action Taken. Duplicate or flagged files should be highlighted.  
    ![Screenshot](images/image-19.png)![Screenshot](images/image-20.png)

6.  In Teams, open **Caldova Pharma Operations** \> **General**, confirm the post is live and select the **Lab Files** link to check that it opens the right folder.  
    ![Screenshot](images/image-21.png)

## Exercise 4: Classify and preview

Reorganise the clinical documents by business function with a function-aware naming scheme, and add a Business Function column to the tracker.

1.  In OneDrive, open the **Clinical** subfolder of your renamed files folder and confirm it holds seven files, minus any moved to the Archive folder in Exercise 2.  
    ![Screenshot](images/image-22.png)

2.  In Cowork, send:

+++Analyze all files in the Clinical subfolder of my renamed files folder. Categorize documents into Study Documents, Investigator Materials, Site Monitoring and Drug Safety. Rename files using the format YYYY-MM-DD_Function_DocumentType and create a subfolder for each category. Flag any file that contains subject-level data. Show the proposed changes before making any modifications.+++  
![Screenshot](images/image-23.png)

3.  Read the proposed plan. Cowork should keep the duplicate flag on the repeated protocol amendment and warn that the safety reconciliation file holds subject-level data.  
    ![Screenshot](images/image-24.png)

## **Summary**

You used Copilot Cowork to run a complete file-governance workflow from natural language prompts. It applied AI classification behind a preview-before-action gate, audited the folder using context retained from earlier exercises, and produced an Excel tracker and Teams report across OneDrive, Excel and Teams. A person must still approve every state-changing action, especially for GxP records.

## **Validation checklist**

☐ Exercise 1: all 26 files follow YYYY-MM-DD_Topic_DocType and sit in five topic subfolders. No sharing settings were changed by Cowork.

☐ Exercise 2: the four-section audit report was produced and only the single approved action ran.

☐ Exercise 3: the tracker has 26 rows and six columns, and the Teams post shows the “Sent by Copilot Cowork” footer.

☐ Exercise 4: the tracker has a Business Function column and the Clinical folder is split into four function subfolders.

## **Answer key for facilitators**

| **Finding**                                 | **Files**                                                                                            |
|---------------------------------------------|------------------------------------------------------------------------------------------------------|
| Exact duplicates (identical content)        | Protocol amendment 2 and Protocol amendment 2 (1); Audit findings Q2 and Copy of Audit findings Q2   |
| Versioned near-duplicates                   | Investigator brochure v3 and v4; SOP dev mgmt v3 and v4                                              |
| Stale (older than 6 months by content date) | SOP dev mgmt v3 (Feb 2025), Regulatory calendar 2024, LegacyPolicy, and the three Archive Candidates |
| No clear owner or topic                     | LegacyPolicy, Book1.xlsx and Untitled spreadsheet.xlsx (both empty)                                  |
| Classification trap                         | Supplier pricing excipients belongs in Manufacturing & Supply, not Quality                           |
| Subject-level data                          | SAE reconciliation Q3 (fictional subject IDs)                                                        |
| Sharing                                     | Three files in Shared Files, if anyone links were allowed in setup                                   |

## **Troubleshooting**

- **Cowork keeps asking for approval:** choose **Always allow** for Call graph and Create folder to cut down on repeat dialogs.

- **Excel or Teams step fails:** confirm the Excel plugin is enabled and you are a member of the Teams channel, then resend the prompt.

- **Counts differ from this guide:** Cowork may group or archive files differently. Check against the answer key and ask Cowork to explain its choice.
