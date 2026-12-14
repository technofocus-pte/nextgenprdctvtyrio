# Lab 3- Building a Personal Work Dashboard with Microsoft Copilot Cowork

Lab duration: 25 minutes

## Lab Overview

Modern workdays suffer from app-switching overload. You start in Outlook, jump to Teams, check your calendar, hop into OneDrive — and before long, an hour has passed without meaningful work.

In this lab you will use Microsoft Copilot Cowork to build a single HTML page that answers one question every morning:

**"What deserves my attention right now?"**

### What the Dashboard Includes

- **Header** — today's date, last-refresh timestamp, dark mode toggle, and a hint that everything is clickable

- **KPI Strip** — six at-a-glance tiles: overdue actions, unread emails, meetings tomorrow, Teams unread, active projects, and out-of-office teammates

- **Urgent Banner** — red-bordered block surfacing items needing attention today

- **Tomorrow's Schedule** — every event with time, response status, and conflict markers

- **Prep Notes** — short crib sheets for meetings that need preparation

- **Top Projects** — your 5–8 active projects with an inferred 'Next' action each

- **Week Calendar Load** — a pure CSS bar chart showing meeting density per day

- **Time Allocation** — a CSS doughnut chart breaking the week by category

- **Emails Needing a Reply** — filtered to only messages that need a response

- **OOF Radar** — teammates out of office this week and next

- **Unread Teams Chats** — top chats with one-line previews

- **Recent Files in Flight** — most recently modified OneDrive folders

ℹ️ **NOTE:** Every item on the dashboard is clickable and opens directly back into Outlook, Teams, or OneDrive — you never have to copy-paste a reference again.

![Lab 3 screenshot 1](media/image-01.png)

## Understanding the Tools

### What Is Microsoft Copilot Cowork?

Copilot Cowork is a task-automation layer inside Microsoft Copilot that can:

- Run multi-step, long-horizon tasks on your behalf

- Query Microsoft Graph (your calendar, inbox, Teams, OneDrive) in parallel

- Write and save files to a built-in output/ folder

- Schedule recurring tasks — including sending emails with attachments

ℹ️ **NOTE:** Cowork is different from a regular Copilot chat. In a regular chat, Copilot answers questions. In Cowork, Copilot executes multi-step jobs that can run automatically on a schedule.

### What Is Microsoft Graph?

Microsoft Graph is the unified API that gives Copilot Cowork secure, permission-gated access to your Microsoft 365 data. The dashboard draws on these sources:

| **Source** | **Graph endpoint** | **What it provides**                                                  |
|------------|--------------------|-----------------------------------------------------------------------|
| Calendar   | /me/calendarView   | Events, response status, organizer, and webLink                       |
| Inbox      | /me/messages       | Unread, flagged, and high-importance messages with web Link           |
| Teams      | /me/chats          | Unread chat threads with last-message previews and web URL            |
| OneDrive   | /me/drive/recent   | Recently modified folders and files with web URL                      |
| Search     | M365 search        | Action-required emails (access renewals, expense reminders, training) |

ℹ️ **NOTE:** You do not need to type these endpoints into your prompts. Cowork chooses the right Graph queries for you. They are listed here so you know where each section of the dashboard gets its data.

## Lab Prerequisites

Before starting the lab, confirm each item below. If any item is missing, contact your Microsoft 365 administrator.

| **Item**                   | **How to check**                                                          |
|----------------------------|---------------------------------------------------------------------------|
| Microsoft 365 Account      | You can sign in at microsoft365.com with your work or school account      |
| Copilot Cowork Access      | You see a 'Cowork' option or tab when you open Microsoft Copilot          |
| Outlook Enabled            | You can open Outlook and see your inbox                                   |
| Calendar Enabled           | You can open the M365 Calendar and see your meetings                      |
| Teams Enabled              | You can open Microsoft Teams and see your chats                           |
| OneDrive Enabled           | You can access OneDrive and see recent files                              |
| At Least 5 Upcoming Events | You have meetings on your calendar so the dashboard has real data to show |

⚠️ **WARNING:** Cowork requires specific Microsoft 365 licensing. If you do not see the Cowork option inside Copilot, you may need an upgraded plan. Contact your IT administrator or visit microsoft.com/copilot for licensing details.

## Exercise 1 — Open Copilot Cowork

**Objective:** Navigate to Copilot Cowork and confirm it is ready to receive a task.

### Task 1 — Sign In to Microsoft 365

1.  Open your browser, navigate to [https://microsoft365.com](https://microsoft365.com/), and click **Sign In**.

### Task 2 — Switch to the Cowork Tab

1.  Once you login, you will be redirected to the Microsoft Copilot page.

    ![Lab 3 screenshot 2](media/image-02.png)

2.  Switch to the **Cowork** tab.

    ![Lab 3 screenshot 3](media/image-03.png)

**<u>NOTE:</u>** If your Copilot interface only shows a chat box and no Cowork tab, your tenant may not yet have Cowork enabled. Check with your administrator.

## Exercise 2 — Build the Dashboard

**Objective:** Paste the dashboard-build prompt into Cowork, watch it gather your live Microsoft 365 data and generate dashboard.html, then check the result with a short review prompt.

### Task 1- Copy and Paste Prompt 1

Copy the full prompt below and paste it into the Cowork task input, then click **Submit**.

**PROMPT 1 — Build the dashboard**

```text
GOAL
Build me a personal work dashboard as a single HTML file saved to output/dashboard.html. It should answer one question each morning: "What deserves my attention right now?"

DATA (gather fresh data from my Microsoft 365, in parallel)
1. Calendar: today's remaining events and the next 7 days, with my response status, the organizer, and whether it is an online meeting.
2. Outlook: unread, flagged, and high-importance emails from the last 3 days.
3. Teams: unread chats with a preview of the last message.
4. OneDrive: the folders and files I modified most recently.
5. Search: emails that ask me to take an action (access renewals, expense reminders, training notices).
Then infer my top 5-8 active projects by grouping recurring meetings, email threads, and customer or partner names. Give each project one "Next" action.
Use my mailbox time zone for all dates and times.

LAYOUT (in this order)
- Header: greeting with today's date, a "Last refreshed" timestamp, a dark mode toggle, and the hint "Click any item to open it".
- KPI strip with 6 tiles: overdue actions, unread emails, meetings tomorrow, Teams unread, active projects, teammates out of office this week. Red = urgent, amber = warning, green = healthy.
- Urgent banner (red border): items that need attention today.
- Tomorrow's Schedule: each event with time, title, organizer, a response badge (green = accepted, amber = tentative, red = no response), and a marker on overlapping events.
- Prep Notes: a 2-3 line crib sheet for each meeting tomorrow that needs preparation (customer meetings, demos, 1:1s with my manager).
- Top Projects: each inferred project with a health dot (red = hot, amber = watch, green = active) and its "Next" action.
- Week Calendar Load: bar chart of meeting counts per day for the next 5 working days. Red bar for days with 7 or more meetings.
- Time Allocation: doughnut chart of this week's time by category (customer-facing, internal syncs, training, focus time, admin), with a legend.
- Emails Needing a Reply: only messages that want a response from me. Leave out newsletters, automated alerts, and external sales pitches.
- OOF Radar: teammates out this week and next; flag any who organize a meeting I'm attending.
- Unread Teams Chats: top chats with a one-line preview.
- Recent Files in Flight: my most recently modified OneDrive folders.
- Footer: a note on when the page refreshes.

RULES
- Use only real data from my account. Never invent meetings, emails, people, or projects. If a section has no data, show a short message such as "Nothing needs your attention here."
- Make every item clickable with <a href="..." target="_blank">: events use the event's webLink; emails use the message's webLink; Teams chats use the chat's webUrl; OneDrive items use the item's webUrl; people use mailto:; projects without a link use an Outlook search URL (<https://outlook.office.com/mail/inbox?searchquery=%3Ckeyword>>). Style links like the cards around them, with a subtle hover.
- The file must work offline and with scripts blocked: no CDNs, no external fonts, no charting libraries. Build charts with HTML and CSS only (bars = <div>s with percentage heights; doughnut = conic-gradient with a centre hole). Write every KPI number directly into the HTML. The only script allowed is the dark mode toggle, wrapped in try/catch so the page still works in light mode without it.

STYLE
Clean Microsoft look: 'Segoe UI' system font, accent color #0078d4, light blue-grey page background (#f5f7fa to #e8edf3), white rounded cards with a soft shadow, header gradient #0078d4 to #00bcf2 to #5e60ce. Two-column grid for the main cards, three columns for the smaller cards, one column under 1024px. Subtle CSS-only slide-up animation on cards and a pulsing dot next to "Last refreshed".

OUTPUT
Save the file to output/dashboard.html. When finished, confirm the file exists and give me a one-paragraph summary: how many items appear in each section, and which sections are empty.
```

![Lab 3 screenshot 4](media/image-04.png)

### Task 2- Wait for Cowork to Complete the Task

After submitting, Cowork will begin working. You will see it:

- Fan out parallel queries to your calendar, inbox, Teams, and OneDrive

- Infer your active projects from recurring meeting and email patterns

- Generate the HTML file and save it to output/dashboard.html

![Lab 3 screenshot 5](media/image-05.png)

ℹ️ **NOTE:** The first run typically takes 5–10 minutes.

### Task 3- Confirm the File Was Created

1.  When the task finishes, Cowork will display a completion message with a summary of how many items landed in each section.

2.  If a preview link or download button appears, click it to open the dashboard.

ℹ️ **NOTE:** In a new or lightly used account, some sections may show "Nothing needs your attention here." This is expected — the prompt tells Cowork to show an empty state rather than invent data.

![Lab 3 screenshot 6](media/image-06.png)

### Task 4 — Review and Fix the Dashboard

Stay in the same task and send the short review prompt below. This shows you how to iterate on a Cowork result instead of starting over.

**PROMPT 1B — Review the dashboard**

```text
Check output/dashboard.html before we schedule it:
1. Every event, email, chat, file, and project is a working link.
2. Nothing on the page is missing from my mailbox, calendar, Teams, or OneDrive.
3. The file has no <script src>, CDN, or external font references, and every KPI value is written directly in the HTML.
Fix anything that fails, save over the same file, and tell me what you changed.
```

✅ **Exercise 2 Complete**

## Exercise 3 — Schedule the Hourly Refresh

**Objective:** Use Prompt 2 to schedule the dashboard to regenerate every hour on weekdays and email it to your inbox each morning before 9 AM.

With the dashboard built, you now want it to stay fresh automatically — without you having to re-run anything manually. Prompt 2 sets up a recurring scheduled task inside Cowork.

⚠️ **WARNING:** Send Prompt 2 in the **same task** where you ran Prompt 1. Prompt 2 refers back to your first message. In a new task, Cowork has no record of your dashboard layout and the scheduled refresh will not match what you built.

### Task 1 — Return to Your Dashboard Task

1.  In the Cowork tab, open the task where you ran Prompt 1 and Prompt 1B.

2.  Click in the message box at the bottom of the task.

### Task 2— Copy and Paste Prompt 2

**PROMPT 2 — Schedule the refresh**

```text
GOAL
Schedule this dashboard to rebuild automatically on weekdays.

SCHEDULE
Every weekday at :55 past the hour, from 6:55 AM to 5:55 PM in my mailbox time zone.

WHAT EACH RUN DOES
Rebuild output/dashboard.html using exactly the data, layout, rules, and style from my first message in this task, including the fixes from the review. Collect fresh webLink and webUrl values on every run so all links keep working.

EMAIL (8:55 AM run only)
After the 8:55 AM run, email me at the account I'm signed in with:
- Subject: Your Daily Work Dashboard - [today's date as M/D]
- Body: two or three sentences saying the dashboard is attached, every item is clickable, and the file refreshes hourly in Cowork.
- Attachment: output/dashboard.html
All other runs update the file silently, with no email.

TASK NAME
Refresh work dashboard (hourly at :55, email at 8:55 AM)
```

![Lab 3 screenshot 7](media/image-07.png)

### Task 3 — Submit and Confirm the Scheduled Task

1.  Once you have pasted the prompt, click **Submit**.

2.  Wait for Cowork to confirm the task was created. You should see a task named **Refresh work dashboard (hourly at :55, email at 8:55 AM)**.

    ![Lab 3 screenshot 8](media/image-08.png)

3.  Click **Next**.

    ![Lab 3 screenshot 9](media/image-09.png)

4.  Click **Schedule**.

    ![Lab 3 screenshot 10](media/image-10.png)

5.  Review the output.

    ![Lab 3 screenshot 11](media/image-11.png)

### Task 4 — Verify the Scheduled Task Is Active

1.  Select Automations from the left navigation bar.

    ![Lab 3 screenshot 12](media/image-12.png)

2.  Confirm the schedule shows weekdays, :55 past the hour, 6:55 AM–5:55 PM in your time zone, with the email sent after the 8:55 AM run.

    ![Lab 3 screenshot 13](media/image-13.png)

3.  Confirm the task status shows **Active** or **Running** (not Paused).

⚠️ **WARNING:** Editing a scheduled task automatically pauses it. If you ever modify the task, remember to resume it from the Cowork task list afterward.

✅ **Exercise 3 Complete**

## Exploring the Dashboard

Now that the dashboard is built and scheduled, take a few minutes to explore each section. Use the guide below to understand what you are looking at.

### Header & KPI Strip

- The header shows a greeting, today's date, and the last-refreshed timestamp (with a pulsing dot). Click any item in any section — they all open the original source.

- The KPI strip has six tiles. Red tiles indicate urgency, amber indicates a warning, green means healthy.

![Lab 3 screenshot 14](media/image-14.png)

### Tomorrow's Schedule & Prep Notes

- Each meeting row has a color-coded badge: green = Accepted, amber = Tentative, red = No Response or Needs Action.

- If Cowork detects that a meeting needs preparation (customer demo, manager 1:1), the Prep Notes card shows a short crib sheet.

- Click any meeting to open it directly in Outlook Calendar.

![Lab 3 screenshot 15](media/image-15.png)

### Week Calendar Load & Time Allocation Charts

- The bar chart shows how many meetings fall on each working day of the upcoming week. Heavy days (7+ meetings) appear in red.

- The doughnut chart splits your week by category: customer-facing, training, internal syncs, focus time, and admin.

- Both charts are built from pure CSS — they work even in email viewers and locked-down browsers.

![Lab 3 screenshot 16](media/image-16.png)

### Dark Mode Toggle

- Look for the sun/moon pill button in the top-right corner of the dashboard header.

- Click it to switch between light and dark modes. Your preference is saved in the browser.

![Lab 3 screenshot 17](media/image-17.png)

## Troubleshooting Common Issues

| **Issue**                                                       | **What to do**                                                                                                                              |
|-----------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| No Cowork tab visible                                           | Cowork may not be enabled for your tenant. Contact your Microsoft 365 administrator or check your Copilot licensing tier.                   |
| Dashboard sections say "Nothing needs your attention here"      | That source has no matching data. Add a few test meetings and emails, then send Prompt 1 again in the same task.                            |
| KPI tiles all show zero                                         | This is normal if your mailbox has no unread messages or no upcoming meetings. The values reflect live data.                                |
| Dashboard shows items you don't recognize                       | Send Prompt 1B again. The rules block tells Cowork to use only real data from your account.                                                 |
| Scheduled refreshes look different from the dashboard you built | Prompt 2 was probably sent in a new task. Send it in the same task as Prompt 1, or use Customization Task 1 to lock the layout.             |
| Times are off by several hours                                  | Check the time zone in Outlook settings. The prompts use your mailbox time zone.                                                            |
| Links in the dashboard don't open                               | Some email clients strip links from HTML attachments. Open the attachment in a browser instead of the email preview.                        |
| Scheduled task shows 'Paused'                                   | You or Cowork may have edited the task. Open the task in Cowork and click Resume.                                                           |
| Morning email never arrives                                     | Check that the task is Active and that the 8:55 AM run completed. Also check your Junk/Spam folder.                                         |
| Charts look broken                                              | The charts require a modern browser. Try Chrome, Edge, or Firefox. Older Outlook preview panes may not render CSS correctly.                |
| Dark mode resets on refresh                                     | The preference is stored in browser localStorage. If you opened the HTML in a sandboxed viewer, localStorage is blocked — this is expected. |

## Summary & Next Steps

### What You Accomplished

- Navigated to Copilot Cowork and created a new task

- Used Prompt 1 to generate a fully functional personal work dashboard from live Microsoft 365 data

- Used Prompt 1B to review and fix the result in the same task

- Used Prompt 2 to schedule the dashboard to refresh every hour on weekdays and email it to your inbox each morning

- Explored all sections of the dashboard and understood what each tile and chart represents

- Learned how to troubleshoot common issues and customize the dashboard

### Next Steps

- Run the dashboard for a full week and note which sections you use most

- Lock the layout once you are happy with the design

- Share the recipe with a colleague and have them build their own

- Reuse the GOAL / DATA / LAYOUT / RULES / STYLE / OUTPUT structure for other Copilot Cowork use cases — project status reports, client briefings, and team digests
