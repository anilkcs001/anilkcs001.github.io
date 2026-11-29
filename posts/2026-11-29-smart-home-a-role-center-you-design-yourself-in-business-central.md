---
title: Smart Home: a role center you design yourself in Business Central
date: 2026-11-29
type: solution
tags: Role Center, Control Add-in, AL, JavaScript, Notifications, Business Central
summary: I built Smart Home, a Business Central home page that every user can design without code, with one bell for all their alerts. Here's what it does, how easy it is to set up, and how it works inside.
---

## What is Smart Home?

Smart Home is a new role center for Business Central that every user can design by themselves, without any code. It also gives everyone one bell for all their alerts.

In standard Business Central, the role center is fixed. You cannot put your company logo, you cannot choose which numbers you want to see, and you cannot move parts around. Also, there is no single place for alerts: approvals, failed jobs and messages from the admin are on different pages, and people miss them.

So I built Smart Home to fix both problems. Users pick ready-made boxes (I call them widgets), drag them where they want, and save. And all their alerts come into one bell at the top.

I built it as a tool that any Business Central company can use, not for one client. After a few more tests, I will make it open source.

**Watch it in 2 minutes.** The video shows the whole tool: the headline banner, drag and drop, a new cue made without code, saving for a team, the bell and the phone view.

<video controls preload="metadata" playsinline poster="images/smart-home/walkthrough-poster.jpg" style="width:100%;border-radius:8px">
  <source src="images/smart-home/walkthrough.mp4" type="video/mp4">
  Your browser cannot play this video. <a href="images/smart-home/walkthrough.mp4">Download it here</a>.
</video>

*Smart Home walkthrough (sample CRONUS data).*

## How it looks in Business Central

When a user opens Business Central with the Smart Home role, the home page fills the full width of the screen, just under the normal Business Central top bar and menu. It looks like Business Central itself: white parts, the same cue tiles and the same teal colour.

![Smart Home in a Business Central sandbox for CRONUS India Ltd., with the top bar, Sandbox tag and menu](images/smart-home/bc-desktop.png)

*Smart Home in a CRONUS India sandbox (mock-up with sample data).*

At the top is the headline banner: company logo, "Good morning" with the user's name, and live headlines that change every few seconds, like "You have 3 unread alerts" or "Sales so far: ₹18.4 L". Click a headline and the right page opens.

![Smart Home on a phone in a CRONUS India sandbox](images/smart-home/bc-phone.png)

*On a phone everything comes in one column, with two cues in a row (mock-up with sample data).*

## All the features

Smart Home has 9 widget types. Users can add as many as they want, and each one is set up with simple settings, no code.

| Widget | What it shows |
|--------|---------------|
| Headline banner | Logo, greeting, company, date and live headlines |
| Cues | Count or total from any table; turns amber or red at your limits; click opens the filtered list |
| KPI | One big number compared with last month (or week, quarter, year), in ₹ L and Cr |
| Top list | Top 5 rows of any table, for example top customers by balance |
| Shortcuts | Buttons to open pages, run reports or open web links |
| Notifications | The latest alerts from the bell |
| Note | A coloured message for the team, like a tip of the day |
| Picture | A logo, poster or photo |
| Clock | Time and date, good for a shared screen |

**Design mode.** Click **Design**, then drag a widget by its top bar to move it, or pull its corner to resize it. Click **Add widget** to open the gallery. It has empty widgets plus ready-made ones for Sales, Purchase, Finance, Inventory, Approvals and Admin.

![Design mode with the Add a widget gallery open](images/smart-home/gallery.png)

*The gallery in design mode.*

**Make your own cue without code.** Open a widget's settings, pick a table, set filters in the normal Business Central filter page, and choose "number of records" or "total of a field". You can also add a period (today, this month, overdue and more) and "only my records". A live preview shows the result before you press Apply.

![Cue settings with table, filters, period and live preview](images/smart-home/cue-settings.png)

*Settings for one cue tile, with the live preview on the right.*

**Other things it does:**

- Saves the design for **one user**, a **whole team (role)** or the **whole company**. Users can always go back with **Reset to default**.
- Gives a different standard design for sales, purchase, finance and warehouse roles.
- Has two styles: **Business Central** (clean, like BC) and **Vivid** (colourful), plus accent colours and a dark option.
- Works on phones in one column.
- Shows "No access" on a tile if the user has no permission for that table, instead of an error.

## One bell for all alerts

The bell at the top right collects every alert for the user in one place. Four kinds come in:

- **Announcements**: the admin writes a message once and sends it to everyone, to one role or to one user. For example, "Month-end closing on 30th, post all invoices by 5 PM."
- **Approvals**: "Approval needed" goes to the approver, and "Approved" or "Rejected" goes back to the person who asked.
- **System alerts**: when a job queue entry fails, the user who scheduled it gets an alert.
- **Reminders**: users set their own, or click **Remind Me** on a customer, vendor, sales order or purchase order.

![Notification panel with approvals, a job error, an announcement and a reminder](images/smart-home/bell.png)

*The bell panel with filters, and read, snooze and dismiss on each alert.*

Click an alert and its record opens. You can mark it read, snooze it (1 hour, tomorrow 9 AM, next Monday) or dismiss it. When a new urgent alert comes, the bell rings and a small message pops up. Each user can switch off the alert types they don't want.

Approvals and job errors need no extra setup. They come automatically from standard Business Central, and nothing in the base app is changed.

## How easy it is to set up

Setup takes about 10 minutes, and there is nothing to configure before users see a useful page. Each role already gets a ready design.

1. **Install the extension.** Upload the app in Extension Management (or publish from VS Code). It creates its setup by itself.
2. **Give permissions.** Assign **AK SRC USER** to all users, and **AK SRC ADMIN** to the people who design team pages and send announcements.
3. **Choose the role.** Assign the **Smart Home** profile to users, or make it the default role. Users can also pick it in My Settings.
4. **Open the setup page** (search "Smart Role Center Setup"). Press **Send Me a Test Notification** to see the bell work, and **Schedule Clean-up Job** once to delete old alerts every night.
5. **Add your logo.** The banner uses the picture from Company Information automatically.
6. **Design for your team (optional).** Open Smart Home, click **Design**, arrange the widgets, then **Save → Save for my team** or **Save for the whole company**.

That's all. Approvals and job queue alerts start working at once, with no extra setup.

## How it works behind the screen

The screen is one control add-in written in plain JavaScript, and all the numbers come from AL. The add-in sits in a card part on the role center page.

![Request flow from the add-in to AL and back](images/smart-home/how-it-works.png)

In simple words:

1. The add-in asks AL for something, like "give me the numbers for these cues".
2. A bridge codeunit does the work. If anything fails, it sends back a message instead of an error, so the rest of the page keeps working.
3. AL sends the answer back, and the add-in draws it.

The cues work on **any table**. AL opens the table, applies the user's filters, period and "only mine", then counts the records or adds up the field. Every design is saved as a small text (JSON), so adding a new widget type later needs no change in the tables.

## Things I learned on the way

The code was ready quickly, but putting a control add-in inside a role center taught me four things. If you build one, this table may save you a day.

| What I saw | Why it happened | What fixed it |
|------------|-----------------|---------------|
| The part was blank; the console said `Cannot read properties of null (reading 'appendChild')` | BC loads add-in scripts before the page body exists | Start building on `DOMContentLoaded` |
| The part had no height | Stretch settings in a role center can give zero space | A fixed height, and scrolling inside |
| The part was narrow, then only half the page | A role center gives a normal part at most about half the width | The add-in widens its own part on big screens, with a switch in setup to turn it off |
| On the phone the page was too wide, with a gap at the bottom | The desktop widening also ran on the phone | Widen only on big screens, and fit the height to the phone screen |

Two tips: print your add-in version in the browser console at start, because browsers keep old scripts in cache. And keep a small test page that loads your scripts the same way BC does, so you can find these problems without deploying every time.

One honest note: widening the part changes Business Central's own page layout, which Microsoft does not support. That is why it has an off switch in setup.

## For developers

Any other extension can send an alert to a user's bell with one line, through a public codeunit. A key stops duplicates, and the same key removes the alert when the problem is solved:

```al
var
    Notify: Codeunit "AK SRC Notifications";

// Tell the order owner; one click opens the order
Notify.SendForRecord(SalesHeader."Assigned User ID", 'Credit limit exceeded',
    StrSubstNo('Order %1 is over the credit limit.', SalesHeader."No."),
    Enum::"AK SRC Severity"::Error, SalesHeader, 'CREDIT|' + SalesHeader."No.");

// When it is solved, remove it from every bell
Notify.Resolve('CREDIT|' + SalesHeader."No.");
```

## What is next

Next I want to add charts, "watch rules" (for example, "tell me when a customer crosses the credit limit") and a daily e-mail of unread alerts.

**Open source soon.** After a few more tests, I will share the full code on GitHub, so anyone can install it, use it and help improve it.

If you have built something similar, or faced the same role center problems, I would love to hear how you solved them.
