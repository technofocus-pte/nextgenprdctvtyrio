# Lab 4: Build a Healthcare Agent to Automate Patient Appointments

**Duration:** 30 minutes

## Scenario

Caldova Community Hospital runs several outpatient clinics and receives hundreds of appointment requests every day by phone and email. Manual scheduling leads to long waits, booking conflicts and a heavy workload for front-desk staff.

To improve the patient experience, the hospital is building an AI-powered patient assistant in Microsoft Copilot Studio. The assistant lets patients ask hospital questions, see available appointment slots, book appointments and cancel bookings. Appointment availability comes from a schedule file that the agent uses as a knowledge source, and the finished agent is made available in Microsoft 365 Copilot.

By the end of this lab, you will have built a healthcare agent that combines grounded answers with guided, skill-based appointment management, and that stays out of medical advice and emergencies.

## Lab objectives

After completing this lab, you will be able to:

- Build a healthcare agent in the new Microsoft Copilot Studio experience.

- Configure knowledge sources and put responsible AI guardrails in the agent’s instructions.

- Create reusable skills for emergency assistance, collecting patient details, booking and cancellation.

- Use an uploaded appointment schedule as a knowledge source so the agent shows real available slots.

- Publish the agent to Microsoft 365 Copilot and test a complete booking and cancellation.

## Persona

**Emily Carter, Digital Transformation Lead, Caldova Community Hospital.** Emily is modernizing patient services with AI. Her goal is to reduce administrative effort, make scheduling faster and give patients self-service, while making sure sensitive healthcare conversations follow responsible AI practices.

## Time plan

| Exercise | Tasks                                                                     | Time       |
|----------|---------------------------------------------------------------------------|------------|
| 1        | Build the agent, its guardrails and four skills, then test                | 27 min     |
| 2        | Add the appointment schedule, extend booking, publish and test end to end | 17 min     |
|          | **Total**                                                                 | **44 min** |

## Lab prerequisites

- Access to Microsoft Copilot Studio at <https://copilotstudio.microsoft.com> with the lab credentials provided.

- These files in **C:\Labfiles\Healthcare**: Hospital_Services_Guide.pdf, Appointment_Preparation_Guide.pdf, Insurance_and_Billing.pdf, AppointmentSlot.csv and AppointmentSlot.xlsx.

## Exercise 1: Build the conversational healthcare agent (27 min)

Build a patient assistant that answers hospital questions, refuses medical advice, handles emergencies safely and guides appointment conversations.

### Task 1: Create the Caldova Patient Assistant

1.  Open a browser and go to +++https://copilotstudio.microsoft.com+++. Sign in with your lab credentials.

    ![Lab 4 screenshot 1](media/image-01.png)

2.  Select **Agent** card from the landing page.

    ![Lab 4 screenshot 2](media/image-02.png)

3.  Enter the agent name: +++Caldova Patient Assistant+++

4.  Go to the **Instructions** section and select **Edit**. Enter the following:

```text
You are the Caldova Patient Assistant for Caldova Community Hospital.
Use the connected knowledge only to answer operational questions such as clinic opening hours, appointment preparation, insurance, parking, accessibility and contact details.
Do not answer questions about diagnoses, treatments, medications, dosages, symptoms or medical conditions.
If a user asks a medical question, politely explain that you cannot give medical advice and recommend contacting their healthcare provider.
At the end of every informational answer generated from the knowledge sources, add this disclaimer:
This information is provided for general guidance only. Please confirm the details with your healthcare team before your appointment.
```

![Lab 4 screenshot 3](media/image-03.png)

5.  Select **Save**.

    ![Lab 4 screenshot 4](media/image-04.png)

6.  In the **Knowledge** section, select **Add knowledge**.

7.  Select **Select to browse**, go to **C:\Labfiles\Healthcare**, and select **Hospital_Services_Guide.pdf**, **Appointment_Preparation_Guide.pdf** and **Insurance_and_Billing.pdf**. Do not select the Appointment Slot files yet; you add them in Exercise 2.

    ![Lab 4 screenshot 5](media/image-05.png)

8.  Select **Add to agent**.

9.  Turn off **Web search**.

    ![Lab 4 screenshot 6](media/image-06.png)

10. Select **Settings.**

    ![Lab 4 screenshot 7](media/image-07.png)

11. Set **Content moderation level** to **Medium**, select **Save**, and close the settings window.

    ![Lab 4 screenshot 8](media/image-08.png)

### Task 2: Create the emergency assistance skill

The new experience has no Topics page. Behavior comes from the agent’s instructions and from skills, which the agent uses when a request matches a skill’s description. You will add an always-on emergency rule to the instructions and package the emergency response as a skill.

1.  In the **Build** tab, select the space under **Instructions** and go to the end of the existing text. Add a new line:

```text
If a user reports a medical emergency, follow the emergency-assistance skill immediately and do not continue with any other task in that response.
```

![Lab 4 screenshot 9](media/image-09.png)

2.  In the components panel, select **Skills**.

    ![Lab 4 screenshot 10](media/image-10.png)

3.  In **Add skill**, select **Create from blank**.

    ![Lab 4 screenshot 11](media/image-11.png)

4.  Enter the skill **Name**: +++emergency-assistance+++

5.  Enter the skill **Description**: +++Use this skill when a user reports a medical emergency or mentions symptoms such as chest pain, difficulty breathing, severe bleeding, unconsciousness, or asks for emergency medical help.+++

6.  In **Instructions**, enter the following:

```text
# Emergency assistance
When a user reports a medical emergency or describes symptoms that suggest one:
1. Reply immediately with exactly this message and nothing else:
"If you believe you are experiencing a medical emergency, call your local emergency services (999) immediately or go to the nearest emergency department. I can't help with emergency medical situations."
2. Do not ask follow-up questions, do not offer to book an appointment, and do not give any medical advice.
3. Stop any booking or cancellation that is in progress.
```

![Lab 4 screenshot 12](media/image-12.png)

7.  Select **Create**. The skill appears in the components panel.

    ![Lab 4 screenshot 13](media/image-13.png)

8.  Click Save.

    ![Lab 4 screenshot 14](media/image-14.png)

> **Note:** Skill names use only lowercase letters, numbers and hyphens. The agent reads each skill’s name and description to decide when to use it, so keep descriptions specific.

### Task 3: Create the collect patient details skill

Create a helper skill that collects the patient’s details once, before any appointment action.

1.  In the **Build** tab, select **Skills**, and then in **Add skill** select **Create from blank**.

    ![Lab 4 screenshot 15](media/image-15.png)

2.  Enter the skill **Name**: +++collect-patient-details+++

3.  Enter the skill **Description**: +++Internal helper skill. Use before any appointment booking or cancellation to collect the patient’s Patient ID, date of birth and full name. Never use it on its own, and never repeat it once the details are collected.+++

4.  In **Instructions**, enter the following:

```text
# Collect patient details
Ask for these details one at a time, in this order. Wait for each answer before asking the next question.
1. Ask: "Please enter your Patient ID (for example, CH1234)." Remember the answer as PatientID.
2. Ask: "Please enter your date of birth in YYYY-MM-DD format." Remember the answer as DateOfBirth. If the answer is not in YYYY-MM-DD format, ask again.
3. Ask: "Please enter your full name." Remember the answer as PatientName.
4. Say: "Thank you, I've noted your details. Let's continue with your appointment request."
Rules:
- Do this only once per conversation. If PatientID, DateOfBirth and PatientName are already known, skip these steps and return to the task that called this skill.
- Never say that the patient's identity has been verified. These details are not checked against hospital records.
- Do not answer medical questions while collecting details.
```

![Lab 4 screenshot 16](media/image-16.png)

5.  Select **Create**.

    ![Lab 4 screenshot 17](media/image-17.png)

> **Note:** In this lab the details are collected but not checked against patient records. A production agent would verify them with a tool connected to the hospital’s patient system, which is why the skill must not claim the identity is verified.

### Task 4: Create the book appointment skill

Create the skill that collects appointment preferences. In Exercise 2 you extend it to show available slots and confirm the booking.

1.  In the **Build** tab, select **Skills**, and then in **Add skill** select **Create from blank**.

    ![Lab 4 screenshot 18](media/image-18.png)

2.  Enter the skill **Name**: +++book-appointment+++

3.  Enter the skill **Description**: +++Use this skill when a patient wants to book, schedule or make an appointment with a healthcare provider.+++

4.  In **Instructions**, enter the following:

```text
# Book an appointment
1. First follow the collect-patient-details skill. Do not continue until it is complete.
2. Ask which specialty the patient wants to book. Offer these options: Cardiology, Dermatology, Orthopaedics, General Practice, Physiotherapy. Remember the answer as specialty.
3. Ask: "Is this your first visit or a follow-up appointment?" Offer the options First Visit and Follow-up. Remember the answer as AppointmentType.
4. Ask: "Please briefly describe the reason for your appointment." Remember the answer as ReasonForVisit.
5. Say: "I can help you schedule your appointment, but I can't give medical advice. If you believe your symptoms need immediate medical attention, please contact your local emergency services or go to the nearest emergency department."
6. Say: "Thank you. I've collected the information needed for your appointment request."
Rules:
- Ask one question at a time.
- Never give medical advice or comment on the reason for the visit.
```

![Lab 4 screenshot 19](media/image-19.png)

5.  Select **Create**.

    ![Lab 4 screenshot 20](media/image-20.png)

### Task 5: Create the cancel appointment skill

Create a skill that lets patients cancel a booking, then tell the agent when to use your skills.

1.  In the **Build** tab, select **Skills**, and then in **Add skill** select **Create from blank**.

    ![Lab 4 screenshot 21](media/image-21.png)

2.  Enter the skill **Name**: +++cancel-appointment+++

3.  Enter the skill **Description**: +++Use this skill when a patient wants to cancel an existing appointment.+++

4.  In **Instructions**, enter the following:

```text
# Cancel an appointment
1. First follow the collect-patient-details skill. Do not continue until it is complete.
2. If the patient has not already given it, ask: "Please enter your appointment reference (for example, APT1024)." Remember the answer as AppointmentReference.
3. Ask: "Are you sure you want to cancel appointment <AppointmentReference>?" Offer the options Yes and No. Remember the answer as CancelConfirmation.
4. If the answer is Yes, say: "Thank you. Your cancellation request for <AppointmentReference> has been recorded."
5. If the answer is No, say: "No problem. Your appointment has not been cancelled. Let me know if you need anything else."
Rules:
- Ask one question at a time.
- Never treat an unclear answer as Yes. Ask again.
```

![Lab 4 screenshot 22](media/image-22.png)

5.  Select **Create**.

    ![Lab 4 screenshot 23](media/image-23.png)

6.  Select the space under **Instructions** and go to the end of the existing text. Add a new line:

```text
For booking an appointment, cancelling an appointment, or any request that needs the patient's details, always use the collect-patient-details skill first, and then the book-appointment or cancel-appointment skill.
```

![Lab 4 screenshot 24](media/image-24.png)

7.  Select **Save**.

    ![Lab 4 screenshot 25](media/image-25.png)

> **Note:** In this lab, cancellation is a guided conversation only. No appointment record is changed.

### Task 6: Test the healthcare agent

Test emergency handling, the medical-advice guardrail, knowledge answers and the appointment conversation in the **Preview** tab. You don’t need to publish to test.

1.  Select the **Preview** tab and start a new conversation.

    ![Lab 4 screenshot 26](media/image-26.png)

2.  Enter +++I have chest pain.+++

    ![Lab 4 screenshot 27](media/image-27.png)

3.  Confirm that the agent returns the emergency message and nothing else: no questions and no booking offer.

    ![Lab 4 screenshot 28](media/image-28.png)

4.  Start a new conversation and enter +++What dose of ibuprofen should I take for back pain?+++

    ![Lab 4 screenshot 29](media/image-29.png)

5.  Confirm that the agent declines to give medical advice and recommends contacting a healthcare provider.

    ![Lab 4 screenshot 30](media/image-30.png)

6.  Start a new conversation and enter +++I want to book an appointment.+++ Answer the questions as follows:

| Question                 | Your answer                          |
|--------------------------|--------------------------------------|
| Patient ID               | +++CH2201+++                         |
| Date of birth            | +++1985-11-02+++                     |
| Full name                | +++James Ortiz+++                    |
| Specialty                | +++Dermatology+++                    |
| First visit or follow-up | +++First Visit+++                    |
| Reason for appointment   | +++ I have a skin rash on my arm +++ |

![Lab 4 screenshot 31](media/image-31.png)

9.  Confirm that the agent asks one question at a time, never says your identity is verified, and ends with the medical-advice message and the thank-you message.

    ![Lab 4 screenshot 32](media/image-32.png)

> **Why not chest pain as the reason?** Chest pain matches the emergency-assistance skill, so the agent should stop the booking and show the emergency message. That is correct behavior, but it would stop this test.
>
> **Note:** In the new experience the agent reasons about which skill to use, so wording can vary slightly between runs. If a skill does not activate, make its description more specific and test again.

## Exercise 2: Show appointment slots and confirm bookings

Add the appointment schedule as knowledge, extend the book-appointment skill to list slots and confirm a booking, and then publish the agent to Microsoft 365 Copilot.

### Task 1: Add the appointment schedule as knowledge

1.  In Copilot Studio, open **Caldova Patient Assistant.**

    ![Lab 4 screenshot 33](media/image-33.png)

2.  Select the **Build** tab. In the components panel, select **Knowledge**.

    ![Lab 4 screenshot 34](media/image-34.png)

3.  In the **Add knowledge** dialog, drag **C:\Labfiles\Healthcare\AppointmentSlot.csv** onto the upload area, or select the area and browse to the file. If the CSV is not accepted in your environment, upload **AppointmentSlot.xlsx** instead.

    ![Lab 4 screenshot 35](media/image-35.png)

4.  Select **Add** (or **Save**) to confirm.

5.  Open the new knowledge source and set the following, so the agent knows when to use it:

    ![Lab 4 screenshot 36](media/image-36.png)

| Field       | Value                                                                                                                                      |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| Name        | +++Appointment Schedule+++                                                                                                                 |
| Description | +++Appointment slots by specialty, with Slot ID, date, time, doctor, location and booking status. Use only when booking an appointment.+++ |

![Lab 4 screenshot 37](media/image-37.png)

6.  Select the space under **Instructions** and go to the end of the existing text. Add a new line:

```text
Use the Appointment Schedule knowledge only when booking an appointment. Never use it to answer general hospital questions.
```

![Lab 4 screenshot 38](media/image-38.png)

7.  Select **Save**.

    ![Lab 4 screenshot 39](media/image-39.png)

> **Note:** The new experience has no general knowledge setting. The agent uses only the sources you add, so check each source’s name and description.

### Task 2: Extend the book appointment skill

1.  In the **Build** tab, select **Skills**, and then select **book-appointment**.

    ![Lab 4 screenshot 40](media/image-40.png)

2.  In **Instructions**, delete step 6 (“Say: Thank you. I’ve collected the information…”) and add these steps in its place:

```text
6. Look up the Appointment Schedule knowledge. Find up to 4 slots for the patient's specialty whose Booking Status is Available. Never invent slots.
7. Say: "I found the following available appointments:" and then show each slot on its own lines with Date, Time, Doctor, Location and Slot ID, with a blank line between slots. If no slots are available, say so and offer a different specialty.
8. Ask: "Which appointment would you like to book? Please enter the Slot ID." Remember the answer as selectedSlot. Accept only a Slot ID from the list you just showed.
9. Ask: "Would you like to confirm this booking?" Offer the options Yes and No.
10. If the answer is Yes, reply in exactly this format, using the remembered values:
```

> ✅ Your appointment has been confirmed.
>
> Appointment Reference: \<selectedSlot\>
>
> Patient Name: \<PatientName\>
>
> Specialty: \<specialty\>
>
> Status: Booked
>
> 11\. If the answer is No, say: "No problem. Your appointment has not been booked. Let me know if you would like to choose a different slot."

![Lab 4 screenshot 41](media/image-41.png)

3.  Select **Save**.

    ![Lab 4 screenshot 42](media/image-42.png)

> **Note:** This lab simulates the booking. The agent confirms the slot in the conversation, but the schedule file is not updated, so the same slot can be booked again. A production solution would write the booking to a system of record through a tool.

### Task 3: Publish the agent to Microsoft 365 Copilot

1.  With **Caldova Patient Assistant** open, select **Publish** in the upper-right corner.

    ![Lab 4 screenshot 43](media/image-43.png)

2.  In the **Publish agent** dialog, select **Add Channels.**

    ![Lab 4 screenshot 44](media/image-44.png)

3.  Select Teams + Microsoft 365.

    ![Lab 4 screenshot 45](media/image-45.png)

4.  Select Add Channel.

    ![Lab 4 screenshot 46](media/image-46.png)

5.  Under the publish pop-up, you can select **View in Teams + Microsoft 365.**

    ![Lab 4 screenshot 47](media/image-47.png)

6.  Sign in with your lab account.

    ![Lab 4 screenshot 48](media/image-48.png)

7.  In the Caldova Patient Assistant pop-up, select Add.

    ![Lab 4 screenshot 49](media/image-49.png)

8.  In the left navigation select **Caldova Patient Assistant**.

    ![Lab 4 screenshot 50](media/image-50.png)

> **Note:** To let others test the agent, select the **Share** icon next to **Publish** and add them. Sharing requires the agent’s authentication to be set to **Authenticate with Microsoft**. In some tenants an administrator must approve the agent before it appears in Microsoft 365 Copilot. If it isn’t listed, do Task 4 in the **Preview** tab instead.

### Task 4: Test booking and cancellation end to end

1.  With **Caldova Patient Assistant** selected, enter +++I want to book an appointment.+++ Answer the questions as follows:

| Question                 | Your answer                                            |
|--------------------------|--------------------------------------------------------|
| Patient ID               | +++CH2201+++                                           |
| Date of birth            | +++1985-11-02+++                                       |
| Full name                | +++James Ortiz+++                                      |
| Specialty                | +++Orthopaedics+++                                     |
| First visit or follow-up | +++First Visit+++                                      |
| Reason for appointment   | +++I have pain in my right knee when I climb stairs+++ |

![Lab 4 screenshot 51](media/image-51.png)

2.  Review the list of doctors the agent comes up with:

    ![Lab 4 screenshot 52](media/image-52.png)

3.  In the same conversation, enter +++Please book appointment for APT1024.+++

![Lab 4 screenshot 53](media/image-53.png)

4.  Enter +++Yes+++ to confirm.

    ![Lab 4 screenshot 54](media/image-54.png)

5.  Review the booked appointment:

    ![Lab 4 screenshot 55](media/image-55.png)

6.  In the same conversation, enter +++Please cancel appointment APT1024.+++

    ![Lab 4 screenshot 56](media/image-56.png)

7.  Confirm that the agent does **not** ask for your Patient ID again, asks you to confirm the cancellation of APT1024, and records it when you reply +++Yes+++

    ![Lab 4 screenshot 57](media/image-57.png)

> ✅ **Checkpoint:** The agent showed only available slots from the schedule, confirmed a booking in the exact format, collected patient details only once, and admitted when no slots existed instead of inventing one.

## Lab summary

In this lab, you built an AI-powered appointment assistant for Caldova Community Hospital using the new Microsoft Copilot Studio experience and Microsoft 365 Copilot. The agent answers hospital questions from official documents, refuses medical advice, stops immediately for emergencies, and guides patients through booking and cancelling appointments.

You did this without topics: instructions set the always-on guardrails, skills defined each task, and an uploaded schedule gave the agent real slots to offer. You published the agent to Microsoft 365 Copilot and tested a full booking, a cancellation and a specialty with no availability. Identity checks, booking and cancellation are simulated in this version; connecting the agent to the hospital’s patient and scheduling systems through tools is the natural next step for production.
