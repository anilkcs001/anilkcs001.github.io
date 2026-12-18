---
title: "How Preview Posting really works: Business Central posts for real, then throws an error on purpose"
date: 2026-12-18
type: concept
tags: AL, Posting, Preview Posting, Events, Commit, Business Central
summary: I always thought Preview Posting was a separate "calculation" that only shows what will happen. Then I opened the code. BC actually posts the document, copies every entry into memory, and then throws an error on purpose so the database rolls back. This is how I learned it, and what it means for the code we write.
---

I use **Preview Posting** almost every day. Before posting a tricky invoice, I check the G/L entries, the GST lines, the customer entry. Finance users love it too.

But one day a simple question came to my mind:

**If the document is not posted, how is BC showing me real entries?**

The preview shows G/L entries with accounts, amounts, dimensions. Customer ledger entries. Item ledger entries. Value entries. Exactly what posting will create.

My first guess was: Microsoft must have written a separate "preview calculation". Some code that only calculates the amounts and shows them, without inserting anything.

That guess was completely wrong. So I opened the code and followed it, step by step. This post is what I found.

---

## The whole idea in 30 seconds

Before going into code, here is the picture that I keep in my head now.

Imagine you want to show someone what your answer will look like, but you don't want to keep it.

1. You **write the full answer on a whiteboard**.
2. You **take a photo** of it with your phone.
3. You **wipe the whiteboard clean**.
4. You **show the photo**.

The board is empty again, but you still have the photo. That's exactly how Preview Posting works:

![Analogy: write everything on a whiteboard (Sales-Post really posts), take a photo (codeunit 20 copies entries to temporary tables), wipe the whiteboard (the Preview mode error rolls back the database), and show the photo (the preview page shows the copies)](images/posting-preview/0-whiteboard.svg)

| Whiteboard story | In Business Central |
|---|---|
| The whiteboard | The **database** (real G/L Entry, Cust. Ledger Entry...) |
| Writing the answer | **Sales-Post** really posts every entry |
| Taking the photo | Codeunit **20** copies each entry into **temporary tables** |
| Wiping the board | `Error('Preview mode.')` **rolls back** the database |
| Showing the photo | The **Posting Preview** page shows the copies |

If you remember only this, you already understood Preview Posting. The rest of the post is how I found each step in the code, and what it means for us as developers.

---

## Lesson 1: Preview Posting runs the real posting code

I started from the **Preview Posting** action on the Sales Invoice page. It calls `Preview` in codeunit **Sales-Post (Yes/No)**. And that calls this:

```al
GenJnlPostPreview.Preview(SalesPostYesNo, SalesHeader);
```

So I pressed F12 and landed in codeunit **19 "Gen. Jnl.-Post Preview"**. Then I followed where the actual work happens, and found this in Sales-Post (Yes/No):

```al
SalesPost.SetPreviewMode(true);
Result := SalesPost.Run(SalesHeader);
```

That line surprised me. It's the **same Sales-Post codeunit** that runs when you click **Post**. Same checks, same posting groups, same Gen. Jnl.-Post Line, same inserts into G/L Entry, Cust. Ledger Entry and all the others.

There is no separate preview calculation. **Preview Posting really posts.** It only switches on a flag called `PreviewMode`.

That's actually why preview is so accurate. It's not an estimate. It's the real thing.

But then the bigger question: if it really posts, why doesn't anything get saved?

---

## Lesson 2: It throws an error on purpose

I kept reading Sales-Post until the end of the posting. And near the end, I found this:

```al
if PreviewMode and (CalledBy = 0) then begin
    ...
    GenJnlPostPreview.ThrowError();
end;
```

And `ThrowError` in codeunit 19 is just one line:

```al
procedure ThrowError()
begin
    OnBeforeThrowError();
    Error(PreviewModeErr);   // PreviewModeErr = 'Preview mode.'
end;
```

This is **wiping the whiteboard**.

When I saw this, I laughed. After posting everything, **BC throws an error on purpose.** The error text is simply `Preview mode.`

And we all know what an error does in Business Central: it **rolls back the whole transaction**. Every G/L entry, every customer entry, every item entry that was just inserted, gone. The database is exactly like before.

That's the trick:

> Post for real. Then throw an error. The error undoes everything.

If you ever debug a preview and see the error `Preview mode.`, now you know: nothing is broken. That's BC doing it on purpose.

---

## Lesson 3: Then how does it still show the entries?

This was the part that made me think the most. If the error rolls back everything, the entries are gone. So what is the preview page showing?

This is **the photo**. The answer is codeunit **20 "Posting Preview Event Handler"**.

Codeunit 19 does this before posting starts:

```al
BindSubscription(PostingPreviewEventHandler);
```

Codeunit 20 has `EventSubscriberInstance = Manual`. So its subscribers are **asleep** normally, and wake up **only during a preview**, after this `BindSubscription`. (Same idea as my [SingleInstance vs BindSubscription](#/post/2026-10-20-singleinstance-vs-bindsubscription) post.)

And what does it subscribe to? `OnAfterInsertEvent` of almost every ledger table: G/L Entry, VAT Entry, Cust. Ledger Entry, Vendor Ledger Entry, Item Ledger Entry, Value Entry, Bank Account Ledger Entry, FA Ledger Entry, and more.

Every time posting inserts an entry, codeunit 20 makes a **copy** into a **temporary table**:

```al
[EventSubscriber(ObjectType::Table, Database::"G/L Entry", OnAfterInsertEvent, '', false, false)]
local procedure OnInsertGLEntry(var Rec: Record "G/L Entry"; RunTrigger: Boolean)
begin
    if Rec.IsTemporary() then
        exit;

    PreventCommit();
    TempGLEntry := Rec;
    if not ShowDocNo then
        TempGLEntry."Document No." := DocumentMaskTok;   // '***'
    TempGLEntry.Insert();
end;
```

And here is the key point I learned:

**An error rolls back the database. It does not roll back temporary tables, because they live in memory.**

![During posting the G/L entry exists in the real table and in a temporary table. After the planned error, the real table is rolled back and empty, but the temporary copy in memory survives and is shown.](images/posting-preview/2-what-survives.svg)

So after `Error('Preview mode.')`:

- the **real G/L Entry table**: empty again
- the **TempGLEntry** inside codeunit 20: still has every entry

The preview page simply shows those temporary copies.

And one small thing I finally understood: that's why the **Document No.** in preview shows `***`. The real posted number doesn't exist yet, so codeunit 20 masks it.

Here is the whole thing in one picture:

![Posting preview flow: you click Preview, codeunit 19 binds codeunit 20, Sales-Post runs for real in preview mode, entries are inserted and codeunit 20 copies each one into temporary tables, then ThrowError raises Preview mode. which rolls back the database, and the Posting Preview page shows the copies from memory.](images/posting-preview/1-preview-flow.svg)

---

## Lesson 4: In preview, an error is how it knows it worked

Now one more doubt. If posting really fails, for example a missing posting group, that's also an error. How does BC know the difference between a **real error** and the **planned** `Preview mode.` error?

It simply checks the error text. In codeunit 19, after posting runs:

```al
if GetLastErrorText <> PreviewModeErr then
    if ErrorMessageHandler.ShowErrors() then
        Error('');
ShowAllEntries();
```

In simple words:

- The error was `Preview mode.`? Posting reached the end. **Success.** Show the entries.
- Any other error? Posting **failed** somewhere. Show that real error.

I find this funny. In preview, **getting an error means success**, as long as it's the right error.

It also means: if preview shows you an error, real posting will most probably show the **same error**. Preview runs the same code, so it's a free test posting.

---

## Lesson 5: Why a Commit breaks preview

This is the lesson that matters most for us developers.

Think about it. The whole trick depends on that final error rolling everything back. What if something saves the data **before** the error comes?

In the whiteboard story, `Commit()` is like writing with a **permanent marker**. When you try to wipe the board, that part doesn't come off.

That's exactly what `Commit()` does. (If you read my [Commit post](#/post/2026-10-31-commit-in-al-what-it-really-means), this will feel familiar.) If any code commits in the middle of a preview, the entries are saved for real. The error comes later, but there's nothing left to roll back. A preview would actually post.

Microsoft protects against this in two ways. In codeunit 19:

```al
[CommitBehavior(CommitBehavior::Error)]
local procedure PreviewStart(Subscriber: Variant; RecVar: Variant)
```

`CommitBehavior::Error` means: **if anyone calls Commit while this procedure is running, throw an error.** Your code, Microsoft's code, any extension's code. No commit allowed during preview.

And in codeunit 20, `PreventCommit()` marks a table as **not consistent**, so the transaction refuses to commit until it's consistent again.

So what does this mean for our code?

- **Don't put `Commit()` in code that runs during posting**, for example in a subscriber to a posting event. In preview it will fail with an error, and in real posting it can leave half-posted data.
- If your code really has to behave differently in preview, check it first:

```al
var
    GenJnlPostPreview: Codeunit "Gen. Jnl.-Post Preview";
begin
    if GenJnlPostPreview.IsActive() then
        exit;   // we are in a preview, skip this part
```

---

## Lesson 6: Only the database rolls back, not the outside world

This one I learned only because I understood Lessons 1 and 2.

Preview **really runs the posting code**. The error rolls back the **database**. But it cannot roll back anything that already **left** Business Central.

In the whiteboard story: you can wipe the board, but if you already **sent the answer on WhatsApp** to someone, wiping the board doesn't unsend it.

So if your extension, during posting:

- calls an **external API** (an e-invoice GSP, a logistics system, a bank),
- **sends an email**,
- or writes a **file** somewhere,

then that happens in preview too. The API gets called for real, for a document that will never be posted.

The fix is the same check: `GenJnlPostPreview.IsActive()`. Skip the outside call in preview, or move it to after the real posting.

---

## Lesson 7: Showing your own table in preview

Last thing I wanted to know: if my extension posts into **my own ledger table**, can it appear in the Posting Preview page like G/L Entry?

Yes. Microsoft does it the same way for its own areas. For example, Manufacturing has its own preview handler codeunits. The pattern is the same as codeunit 20:

1. A codeunit with `EventSubscriberInstance = Manual`, with a **temporary** copy of your table.
2. Bind it during preview, by subscribing to `OnAfterBindSubscription` in codeunit 19.
3. Subscribe to your table's `OnAfterInsertEvent` and copy each record into the temporary table.
4. Subscribe to `OnAfterFillDocumentEntry` in codeunit 20, to add a line for your table on the preview page with the number of records.
5. Subscribe to `OnAfterShowEntries` to open your temporary records when the user clicks that line.

Same three ideas again: bind during preview, copy on insert, show from memory.

---

## See it yourself

You don't have to believe me. Try this in a sandbox:

1. Open codeunit **19 "Gen. Jnl.-Post Preview"** in VS Code (F12 from any `GenJnlPostPreview` variable).
2. Put a breakpoint inside `ThrowError`.
3. Open a sales invoice and click **Preview Posting**.

The debugger stops in `ThrowError`. Look at the call stack: you're deep inside the **real Sales-Post**, after all the entries are inserted. Press continue, and the preview page opens. Then check the G/L Entry table: nothing was saved.

That one breakpoint showed me the whole trick.

## What I want you to remember

- **Whiteboard, photo, wipe, show the photo.** That's Preview Posting.

- **Preview Posting runs the real posting code.** Sales-Post runs with `SetPreviewMode(true)`. There's no separate calculation.
- At the end, BC calls `ThrowError()`, which is `Error('Preview mode.')`. **The error rolls back everything** on purpose.
- Codeunit **20 "Posting Preview Event Handler"** is bound only during preview. It copies every inserted entry into **temporary tables**, and those survive the error because they're in memory.
- In preview, the error `Preview mode.` means **success**. Any other error is a real posting problem.
- **Never `Commit()` during posting.** Preview runs with `CommitBehavior::Error`, so a commit fails.
- Preview can't undo the **outside world**. Check `GenJnlPostPreview.IsActive()` before calling APIs or sending emails during posting.
- Document No. shows `***` in preview because the real number doesn't exist yet.

When I started, I thought Preview Posting was a simple feature. Now I think it's one of the smartest pieces of code in Business Central. And I learned it the same way as always: by asking "how?" and pressing F12.

---

### Sources

- [Preview posting results, Microsoft Learn](https://learn.microsoft.com/dynamics365/business-central/ui-how-preview-post-results)
- [Codeunit 19 "Gen. Jnl.-Post Preview", Base Application source on GitHub](https://github.com/microsoft/BCApps/blob/main/src/Layers/W1/BaseApp/Finance/GeneralLedger/Preview/GenJnlPostPreview.Codeunit.al)
- [Codeunit 20 "Posting Preview Event Handler", Base Application source on GitHub](https://github.com/microsoft/BCApps/blob/main/src/Layers/W1/BaseApp/Finance/GeneralLedger/Preview/PostingPreviewEventHandler.Codeunit.al)
- [Codeunit "Sales-Post (Yes/No)", Base Application source on GitHub](https://github.com/microsoft/BCApps/blob/main/src/Layers/W1/BaseApp/Sales/Posting/SalesPostYesNo.Codeunit.al)
- [CommitBehavior attribute, Microsoft Learn](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/attributes/devenv-commitbehavior-attribute)
