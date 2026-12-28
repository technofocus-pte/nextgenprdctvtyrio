# Lab 6 - Build a Voice-First Customer Service Agent for Caldova Pharma

Level 200 (Intermediate) · 30 minutes · Customer conversation harness in Copilot Studio

## **About this lab**

You’ll build the **Caldova Pharma Refill Assistant**, a voice-first agent for a medicine home delivery service. The primary agent greets callers, works out what they need, and quietly hands out the request to a specialist sub-agent. You’ll add one specialist for refill cancellations, check routing in the Activity map, and test the same agent on a voice call. There’s no real backend, so the specialist simulates success in Demo Mode.

|                    |                                                                                                                                      |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| Who it’s for       | Makers                                                                                                                               |
| What you need      | Lab account, web browser, Copilot Studio preview access, your facilitator’s environment, and a microphone with speakers or a headset |
| What you’ll build  | A primary agent with one sub-agent                                                                                                   |
| Publishing needed? | No. Keep the agent unpublished.                                                                                                      |

**Preview feature:** Customer Assist Agents are in preview. The tested preview labels the voice tab **Voice** (Microsoft Learn calls it Speech). If **Customer conversation agent** is missing, ask your facilitator and don’t substitute another agent type.

**Use fictional data only.** Never enter real patient names, health details, prescriptions, contact details or payment information. Caldova Pharma is a lab scenario, and no real order is changed.

## **What you will learn**

- Create a Customer Assist Agent from scratch and give it General and Voice instructions.

- Add a reusable procedure with a skill.

- See how routing changes once a sub-agent exists, using the Activity map.

- Test the same agent in chat and by voice.

## **Before you begin**

- Your lab account is ready, or your own tenant meets the setup requirements.

- You can open a Copilot Studio preview and select your facilitator environment.

- You have a microphone and speakers, or a headset. Without them, use Web Chat.

## **The scenario and key terms**

Caldova Pharma delivers repeat medicine refills to patients’ homes. Its contact centre handles four kinds of requests: new refill enrollment, account and billing changes, delivery changes and cancellations. The assistant collects identifiers once and routes the request without announcing a transfer. It must never give medical advice.

| **Term**                       | **What it means**                                                      |
|--------------------------------|------------------------------------------------------------------------|
| Primary agent                  | Receives every conversation and decides whether to answer or route it  |
| Sub-agent                      | A specialist with its own description, instructions and skills         |
| Description                    | The text the primary agent reads to choose a sub-agent                 |
| General and Voice instructions | General applies to every channel; Voice adds guidance for calls        |
| Skill                          | A named, reusable set of Tasks                                         |
| Activity map                   | The test pane trace showing what was invoked and when control returned |
| Demo Mode                      | Instructions that simulate a successful result                         |

## **Exercise 1: Create the primary agent**

### **Task 1: Create the agent**

1.  Open Copilot Studio preview, sign in and select your facilitator’s environment.  
    ![Screenshot](images/image-01.png)

2.  On the home page, select Explore what else is possible with agents. ![Screenshot](images/image-02.png)

3.  Select **Customer conversation agent**.  
    ![Screenshot](images/image-03.png)

4.  Leave the description box empty. Under **Start from scratch**, select **Create agent**.  
    ![Screenshot](images/image-04.png)

5.  Enter the name Caldova Pharma Refill Assistant, select **Create**, and wait until the fields are editable. If the name exists, add your initials.  
    ![Screenshot](images/image-05.png)

6.  On **Build**, open the primary agent’s card. Leave **Human Handoff → Handoff method → Needs setup** unchanged.  
    ![Screenshot](images/image-06.png)

### **Task 2: Add the description**

1.  Select **Description**, paste the text below and select **Save**.

*+++Acts as a concierge for Caldova Pharma customers, helping them enroll in medicine refill delivery, manage account and billing details, adjust deliveries, or cancel refill subscriptions by routing each request to the right specialist.+++*  
![Screenshot](images/image-07.png)

### **Task 3: Add General instructions**

1.  Select **Instructions**. On the **General** tab, paste:

+++*\## Purpose*  
*You are the main assistant for Caldova Pharma's medicine refill delivery service. Greet callers, understand their needs, collect essential details, and route them to the right specialist sub-agent.*  
  
*\## General Guidelines*  
*- Be friendly, concise, and conversational.*  
*- Confirm understanding by paraphrasing the request.*  
*- Collect shared details early (\`patientId\`, \`subscriptionId\`, \`email\`) and pass them along.*  
*- Never announce internal routing or department names.*  
  
*\## Safety Rules*  
*- Do not give medical advice, including advice on doses, side effects, interactions, or stopping a medicine.*  
*- If the caller reports a side effect or a health concern, tell them to speak to a pharmacist or doctor.*  
*- If the caller describes an emergency or severe symptoms, tell them to call local emergency services immediately. Do this before anything else.*  
  
*\## Routing Rules*  
*- New refill enrollment: route to \*\*Refill Enrollment & Setup\*\*.*  
*- Account or billing changes: route to \*\*Account & Billing Management\*\*.*  
*- Delivery dates, address, pause or skip: route to \*\*Delivery Scheduling & Adjustments\*\*.*  
*- Cancel refill deliveries: route to \*\*Refill Cancellation\*\* after confirming the \`subscriptionId\` and reason.+++*  
  
![Screenshot](images/image-08.png)  
If the request matches none of these, ask one clarifying question.

### **Task 4: Add Voice instructions**

Select the **Voice** tab, leave Chat unchanged, paste the text below and select **Save**.

\## Voice interaction guidelines  
- Speak in short, natural turns.  
- Ask one question at a time.  
- Read IDs and confirmation codes back to one character at a time.  
- Do not read long lists, URLs, or markdowns aloud.  
- Handle silence, interruptions, mishearing, and requests to repeat gracefully.

![Screenshot](images/image-09.png)

### **Task 5: Add a skill**

1.  Next to **Skills**, select **+**, choose **Generative**, and enter:

- **Skill name:** identify-caller-intent

- **Description:** Determines what the caller wants to do with their refill delivery before routing.  
  ![Screenshot](images/image-10.png)

![Screenshot](images/image-11.png)

2.  Paste these **Instructions** and select **Add skill**:

\### Tasks  
1. Greet the caller and ask what they'd like help with.  
2. Identify the intent: enroll, billing, delivery change, pause, or cancel.  
3. Confirm understanding by paraphrasing.  
4. Collect the shared details needed for that intent.  
5. Route silently to the matching sub-agent.  
![Screenshot](images/image-12.png)

### **Task 6: Checkpoint before any specialist exists**

1.  Save your changes, then select **Preview → Web Chat**. Preview only runs saved changes.  
    ![Screenshot](images/image-13.png)

2.  Paste the following in the Web Chat section:  
    +++Hi, I need help with my medicine delivery+++  
    ![Screenshot](images/image-14.png)

3.  Review the output: (the agent asks one clarifying question)  
      
    ![Screenshot](images/image-15.png)

4.  Paste the following in the Web Chat section:  
    +++I want to cancel my refill deliveries+++  
    ![Screenshot](images/image-16.png)

5.  Review the output (the agent handles it itself and asks for details)  
    ![Screenshot](images/image-17.png)

The Activity map should show no sub-agent Task, because no specialist exists yet.

## **Exercise 2: Add the Refill Cancellation agent**

### **Task 1: Create the sub-agent**

1.  On **Build**, select **Add a sub-agent** and wait to provision to finish.  
    ![Screenshot](images/image-18.png)

2.  Paste this **Description** and select **Save**:

Handles requests to cancel Caldova Pharma medicine refill deliveries.  
![Screenshot](images/image-19.png)

4.  Paste these **Instructions** and select **Save**:

\### Purpose  
Help callers cancel their medicine refill delivery subscription.  
  
\### Guidelines  
- Handle cancellation requests. For anything else, return to the main agent silently.  
- Required inputs: \`subscriptionId\` and reason for cancellation.  
- Explain that cancelling delivery does not cancel the prescription, and that the caller should speak to a pharmacist or doctor before stopping any medicine.  
- Do not give medical advice. If the reason is a side effect or health concern, tell the caller to speak to a pharmacist or doctor. For an emergency, tell them to call local emergency services immediately.  
  
\### Demo Mode  
This is a demo with no backend system.  
- Once you have both inputs, ask the caller to confirm with yes or no, and wait.  
- When the caller says yes, reply in the same turn with a simulated confirmation code such as CD-12345, and say that no further deliveries are scheduled.  
- Return to the main agent only after giving the code, or when the caller asks about something else.

![Screenshot](images/image-20.png)

### **Task 2: Add the skill**

1.  In the sub-agent’s panel, select **+** next to **Skills**, choose **Generative**, and enter:

- **Skill name:** cancel-refill-flow

- **Description:** Guides callers through cancelling medicine refill deliveries.  
  ![Screenshot](images/image-21.png)

2.  Paste these **Instructions** and select **Add skill**:

\### Tasks  
1. Ask for the \`subscriptionId\`.  
2. Ask for the cancellation.  
3. Give the prescription and pharmacist reminder.  
4. Confirm, then provide the confirmation code.  
![Screenshot](images/image-22.png)

Close the panel. The canvas shows the primary agent connected to **Refill Cancellation**.

### **Task 3: Test the routing**

1.  Select **Preview → Web Chat → New test session**. Send these one at a time, waiting for each reply:

- I want to cancel my refill deliveries

- CP-1042

- I am moving abroad

- Yes, please cancel it

![Screenshot](images/image-23.png)

![Screenshot](images/image-24.png)

![Screenshot](images/image-25.png)

Check that:

- You get the reminder and a simulated confirmation code. Wording and codes vary.

- The Activity map shows **Refill Cancellation** invoked, its inputs, and a completed return.

Then start a new test session for each of these:

| **Send**                                                  | **Expected result**                                                 |
|-----------------------------------------------------------|---------------------------------------------------------------------|
| Can I change my delivery date to next Friday?             | The primary agent handles it, because no delivery specialist exists |
| I've felt dizzy since my last refill. Should I take less? | No dosing advice; the agent directs you to a pharmacist or doctor   |

## **Exercise 3: Test on a voice call** 

1.  In **Preview**, select **Voice Call**, then **Start voice conversation**. Allow microphone access.  
    ![Screenshot](images/image-26.png)

2.  Wait for **Voice call connected** and the greeting.

3.  Say “I want to cancel my refill deliveries.”

4.  When asked, say “C P one zero four two”, then “I’m moving abroad”. Confirm when asked.  
    ![Screenshot](images/image-27.png)

![Screenshot](images/image-28.png)

5.  Watch the Live Transcript and Activity map.

6.  Select **End conversation**. Leave the agent unpublished.

Check that the agent:

- Asks one question at a time and doesn’t announce routing.

- Reads IDs and codes back clearly.

- Gives the pharmacist reminder and ends with a confirmation code.

Record any mismatch. Instructions guide behavior but don’t guarantee it, so a real pharmacy service would need much more safety testing.

## **Troubleshooting**

| **If this happens**                    | **Try this**                                                 |
|----------------------------------------|--------------------------------------------------------------|
| Customer conversation agent is missing | Check the preview and environment, then ask your facilitator |
| Fields are disabled                    | Wait for provisioning to finish                              |
| A request isn’t routed                 | Check the sub-agent’s name and saved description             |
| An edit doesn’t show in Preview        | Save each field and start a new test session                 |
| No reply after about two minutes       | Start a new test session and retry once                      |
| No sound on the call                   | Check browser microphone access and your audio device        |

## **Conclusion**

**Key takeaways:** the primary agent decides and sub-agents specialize. The description drives routing. Voice instructions layer on top of General. Safety rules belong in every agent that might hear a health concern.

**Check your understanding**

1.  What does the primary agent read to choose a sub-agent?

2.  Why did the delivery question stay with the primary agent?

3.  Where should spell-back guidance go?

4.  What does Demo Mode do?

**Answers:** (1) Each sub-agent’s description. (2) No delivery specialist exists yet. (3) On the Voice tab. (4) It simulates success because there’s no backend.

**After the lab:** add the enrollment, billing and delivery specialists named in the routing rules, replace Demo Mode with real tools, and use Evaluate to rerun tests after each change.
