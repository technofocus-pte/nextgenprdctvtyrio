# Lab 6- The Controlled Copilot Cowork Pilot – Estimating Usage, Managing Spend

**Estimated duration:** 40 minutes

## Lab Overview

Caldova Pharma is piloting Microsoft Copilot Cowork with a small group before a wider rollout. Cowork is billed by usage in **Copilot Credits** (pay-as-you-go is \$0.01 per credit), and each task consumes credits based on model use, context retrieval, tool calls and runtime. Cowork stays off until an admin creates a **spending policy** that includes the user and selects Cowork.

The finance team wants the pilot run as a FinOps exercise: know what it will cost before it starts, cap what it can cost while it runs, and review what it did cost afterwards. This lab follows that cycle:

- **Inform:** estimate credits and budget with the Cowork estimator, and measure real task cost with /cost.

- **Optimize:** set a spending policy with a policy limit, a per-user limit and a billing method.

- **Operate:** set alerts, handle credit requests, and review consumption against the estimate.

**By the end of this lab, you will be able to:**

- Turn on usage-based billing for Copilot Credits in Cost management

- Estimate monthly Cowork credits and budget with the Cowork estimator

- Measure the credits a real Cowork task uses with /cost

- Create a Cowork spending policy with a policy limit and a per-user limit

- Configure threshold notifications and review credit requests

- Review credit consumption and limit utilization, and compare actual spend with the estimate

## Lab Prerequisites

- A tenant where Microsoft Copilot Cowork is available and the pilot users hold Microsoft Copilot licenses (Cowork requires the license)

- An admin account that can turn on usage-based billing and manage **Cost management** in the Microsoft 365 admin center (confirm the required role in Microsoft Learn)

- At least five test users, for example <pilot.user01@caldovapharma.com> through <pilot.user05@caldovapharma.com>

- A modern browser (Microsoft Edge or Chrome)

- Lab files: **Caldova_Pilot_Users.csv**, **Caldova_Cowork_Baseline_Usage.csv**, **Caldova_Cowork_Spend_Estimator.xlsx**

## Exercise 1: Turn On Usage-Based Billing

### Task 1: Open Cost management

1.  Sign in to the **Microsoft 365 admin center** at admin.microsoft.com.

    ![Lab 6 screenshot 1](media/image-01.png)

2.  In the left navigation, select **Copilot**, then **Cost management**.

    ![Lab 6 screenshot 2](media/image-02.png)

### Task 2: Activate usage-based billing

1.  If usage-based billing is not yet on, click **Get Started**. A panel titled **Activate the default spending policy for your organization** opens.

    ![Lab 6 screenshot 3](media/image-03.png)

2.  Review the default policy before you activate it, and confirm it does not give Cowork to more people than the pilot. Cancel if the defaults are broader than you want.

    ![Lab 6 screenshot 4](media/image-04.png)

![Lab 6 screenshot 5](media/image-05.png)

**Note:** Cowork is off until a spending policy includes the user and selects Cowork. A user outside every Cowork policy cannot run Cowork.

## Exercise 2: Estimate Cowork Credits and Budget (Inform)

Microsoft publishes no fixed price per task, so you combine the Cowork estimator with a measured baseline.

### Task 1: Model usage in the Cowork estimator

1.  Open the **Customer Cowork Estimator:** <https://coworkestimator.com/>

2.  Enter **40-** Corporate Knowledge Workers.

    ![Lab 6 screenshot 6](media/image-06.png)

3.  Assign the users to light, medium and heavy usage profiles. For the lab, use 20 light, 15 medium and 5 heavy.  
    Note: Keep other numbers as is.

    ![Lab 6 screenshot 7](media/image-07.png)

4.  Review the summary: **Estimated monthly Copilot Credits**, **Estimated monthly Cowork budget** and **Average price per user per month**.

> ![Lab 6 screenshot 8](media/image-08.png)

5.  Record the three figures. Treat them as a starting point, not a quote.

### Task 2: Measure real task cost with /cost

1.  Login to <https://copilot.cloud.microsoft/>

2.  Switch to the Cowork tab.

![Lab 6 screenshot 9](media/image-09.png)

3.  **Use the following prompt as Light task and record the number of credits used:**

*Draft a polite email to the Clinical Operations team reminding them that site activation checklists for Study CAL-204 are due this Friday. Keep it under 120 words.*

![Lab 6 screenshot 10](media/image-10.png)

![Lab 6 screenshot 11](media/image-11.png)

![Lab 6 screenshot 12](media/image-12.png)

4.  **Use the following prompt as Medium tasks and record the number of credits used:**

Create a one-page SOP draft titled "Reviewing Clinical Study Reports for Consistency" with purpose, scope, roles, step-by-step procedure, and a short revision history table.

![Lab 6 screenshot 13](media/image-13.png)

![Lab 6 screenshot 14](media/image-14.png)

5.  **Use the following prompt as Heavy tasks and record the output:**

*Create a 6-slide PowerPoint for a leadership update on the CAL-204 study: status, enrollment, key risks, mitigation actions, timeline, and decisions needed. Use fictional figures, and add speaker notes.*

![Lab 6 screenshot 15](media/image-15.png)

![Lab 6 screenshot 16](media/image-16.png)

3.  Record the credits per task for each user.

| **User** | **Prompt** | **Task size** | **Credits used (from /cost)** |
|----------|------------|---------------|-------------------------------|
| Caledon  | \#1        | Easy          | 13                            |
| Caldeon  | \#2        | Medium        | 141                           |
| Caldeon  | \#3        | Heavy         | 301                           |

## Exercise 3: Create the Cowork Spending Policy

A spending policy decides who can use Cowork, how many credits they can consume per month, and which billing method pays. It is a limit, not a reservation: it does not allocate credits to users.

### Task 1: Add the policy

1.  In the Microsoft 365 admin center, go to **Copilot \> Cost management**.

    ![Lab 6 screenshot 17](media/image-17.png)

2.  Select the **Configuration** tab and click **+ Add spending policy**.

    ![Lab 6 screenshot 18](media/image-18.png)

3.  Enter the policy name **Caldova Cowork Pilot Policy**.

    ![Lab 6 screenshot 19](media/image-19.png)

4.  Set the policy scope to the 40 pilot users listed in **Caldova_Pilot_Users.csv**.

    ![Lab 6 screenshot 20](media/image-20.png)

### Task 2: Set the limits

1.  Set the **Monthly spending limit for policy** to **260,000** credits (about \$2,600). This sits just above the 252,000-credit planning budget.

    ![Lab 6 screenshot 21](media/image-21.png)

2.  Set the **monthly per-user limit** to **12,000** credits (about \$120). Microsoft requires at least 2,000 credits per user per month for Cowork.  
    

    ![Lab 6 screenshot 22](media/image-22.png)

**Note:** Confirm whether your tenant shows limits in credits or in dollars. Set the per-user limit as a guardrail for heavy users, not as an equal share: an equal share of the planning budget is 6,300 credits per user.

3.  Click **Next**, review the Billing method, summary, and click **Create policy**.

    ![Lab 6 screenshot 23](media/image-23.png)

**FinOps tip:** Pay-as-you-go is the recommended starting point while there is no usage baseline. Move to a Copilot Credit Pre-purchase plan (P3) or prepaid capacity once usage is predictable. Some partner guidance suggests covering about 70–75% of monthly usage with prepaid capacity, not 100%.

## Exercise 4: Configure Alerts and Credit Requests

### Task 1: Set threshold notifications

1.  On **Copilot \> Cost management \> Configuration.**

    ![Lab 6 screenshot 24](media/image-24.png)

2.  Select **Caldova Cowork Pilot Policy**.

    ![Lab 6 screenshot 25](media/image-25.png)

3.  Turn the Alerts Toggle on. Under the usage threshold for the policy, set alerts at **75% of the policy limit.**

    ![Lab 6 screenshot 26](media/image-26.png)

4.  Add the admin mailbox and the finance owner as recipients and click **Save**.

### Task 2: Let users see their own usage

1.  Ask a pilot user to enter **/cost** in Cowork.

2.  Confirm they can see the credits used this month and the credits remaining.

    ![Lab 6 screenshot 27](media/image-27.png)

**FinOps tip:** Users who can see their own usage change their behavior. Share the /cost habit during pilot onboarding.

## Exercise 5: Review Consumption Against the Estimate

1.  Open the **Consumption** tab.

    ![Lab 6 screenshot 28](media/image-28.png)

2.  Review credits by spending policy, user and service.

    ![Lab 6 screenshot 29](media/image-29.png)

3.  Compare the actual credits per task with the 80-credit assumption from Exercise 2.

## Lab Validation Checklist

- Usage-based billing is on and the default policy was reviewed

- Estimator summary and /cost baseline are recorded, and a planning budget in credits was calculated

- The Caldova Cowork Pilot Policy selects Cowork, has a policy limit, a per-user limit of at least 2,000 credits, and a billing method

- Threshold notifications are set at policy and user level

- A user outside the policy cannot use Cowork

- You reviewed Limit utilization and the Consumption tab and recorded the variance from the estimate

## Summary

You estimated Cowork credits and budget, measured real task cost, created a spending policy with limits and alerts, and reviewed consumption against the estimate. Caldova Pharma now has a controlled, repeatable FinOps cycle for the Cowork pilot.
