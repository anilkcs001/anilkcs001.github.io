---
title: "Show all errors at once: how I found ErrorBehavior::Collect while fixing an Excel import"
date: 2026-12-25
type: concept
tags: AL, Error Handling, ErrorInfo, ErrorBehavior, Excel Import, Business Central
summary: My Excel import stopped at the first bad row. Users fixed it, uploaded again, and got the next error. Then I found that AL can collect all the errors and show them together. This is how I used it, the four pieces you need, and the traps I learned on the way.
---

## How I learned this

On one of my projects, I built an **Item Requisition** module. Users could request new items one by one, or upload many at once from an **Excel** file. Each row became one requisition.

Before creating a row, I checked two things:

- Is this item **already in the Item Master**?
- Was it **already requested** in an earlier requisition?

If yes, it's a duplicate, so I threw an error.

Testing with 5 rows, everything looked fine. Then a real user uploaded **60 rows**.

Row 7 was a duplicate. Error. Import stopped. The user removed row 7 and uploaded again. Row 15, error. Removed it, uploaded again. Row 23...

The user called me: *"Why can't it tell me all the duplicates in one go?"*

Fair question. My first idea was what I wrote about in my [arrays and lists post](#/post/2026-12-11-arrays-lists-and-dictionaries-in-al): collect the messages in a `List of [Text]` myself, and show them at the end.

But while searching, I found that **AL already has this built in**. It's called **collectible errors**, and it's controlled by one attribute: `ErrorBehavior::Collect`.

---

## Lesson 1: Normally, an error stops everything

This is the behaviour we all know. When `Error()` runs, the code stops right there. Nothing after it runs, and the transaction rolls back.

For a single document, that's fine. For a file with 60 rows, it's painful, because the user only ever sees **one problem at a time**.

![Same Excel file of 6 rows with duplicates in rows 2 and 5. With a normal Error the check stops at row 2 and rows 3 to 6 are never checked. With ErrorBehavior Collect both bad rows are noted and checking continues, so the user sees both errors in one list.](images/collect-errors/1-normal-vs-collect.svg)

With `ErrorBehavior::Collect`, BC **notes the error and keeps going**. At the end, you get the whole list.

---

## Lesson 2: You only need four pieces

When I read the documentation, I expected something complicated. It's actually just four things:

![The four pieces of collectible errors: the ErrorBehavior Collect attribute, Error with a collectible ErrorInfo, GetCollectedErrors to loop through them, and ClearCollectedErrors after handling them.](images/collect-errors/2-four-pieces.svg)

### Piece 1: tell the procedure to collect

```al
[ErrorBehavior(ErrorBehavior::Collect)]
procedure ImportExcelDataWithErrors()
```

This attribute means: *inside this procedure, if a collectible error happens, don't stop. Remember it.*

### Piece 2: raise the error as collectible

This was the line in my import loop:

```al
if Item.FindFirst() then begin
    Error(ErrorInfo.Create(StrSubstNo(DuplicateInItemMasterErr, RowNo, Description), true));
    Found := true;
end;
```

The second parameter, `true`, makes the error **collectible**.

And here is what really surprised me: the line **after** `Error()` runs. `Found := true` gets executed. In normal AL, nothing after `Error()` ever runs. In collect mode, the code just continues.

So I used `Found` to skip creating that row, and moved to the next one:

```al
if Found then
    continue;
```

### Piece 3: read the collected errors

After the loop, in a second procedure that also has `[ErrorBehavior(ErrorBehavior::Collect)]`, I read them all:

```al
if HasCollectedErrors() then
    foreach ErrInfo in GetCollectedErrors() do begin
        TempErrorMessage.ID += 1;
        TempErrorMessage.Message := ErrInfo.Message;
        TempErrorMessage.Insert();
    end;
```

`GetCollectedErrors()` gives a **List of [ErrorInfo]**. So I loop through it, the same way I'd loop through any list.

### Piece 4: clear them, then show them nicely

```al
ClearCollectedErrors();

if not TempErrorMessage.IsEmpty() then
    Page.RunModal(Page::"Error Messages", TempErrorMessage);
```

I put them into a temporary **Error Message** record and opened the standard **Error Messages** page. The user saw all the duplicates in one clean list: *row 7, row 15, row 23...*

One upload, one list, fix everything once. The user was happy.

---

## Lesson 3: Why you must clear them

My first version didn't call `ClearCollectedErrors()`. The import ran, I showed my nice page, and then BC **also** showed a big ugly error dialog with all the messages joined together.

That's how collect mode works: if there are still collected errors when the procedure ends, BC raises them all as one error. Microsoft says this in its documentation too, and recommends that you always handle the collected errors yourself.

So the rule is:

> Read them, show them your way, then `ClearCollectedErrors()`.

---

## Lesson 4: Only collectible errors are collected

This one confused me for a while. In the same loop, I also had checks like this:

```al
ItemRequisition.TestField(Description);
```

When a row had an empty description, the import **stopped immediately**, collect mode or not.

Why? Because `TestField` and a plain `Error('some text')` are **not collectible**. Collect mode only collects errors raised with an `ErrorInfo` where `Collectible` is `true`. Everything else still stops at once.

So if you want a check to be collected, write it as a collectible error:

```al
if ItemRequisition.Description = '' then
    Error(ErrorInfo.Create(StrSubstNo(DescriptionMissingErr, RowNo), true));
```

---

## Lesson 5: Clearing doesn't undo database changes

This is the one to be careful about.

When you clear the collected errors, there's **no error left**. So nothing rolls back. Whatever your code inserted or modified **stays** in the database.

In my import, that was what I wanted: the good rows were created, the duplicate rows were skipped and listed. The user fixed only the bad rows and uploaded them again.

But in some cases you want **all or nothing**: if any row is wrong, nothing should be saved. Then you shouldn't insert while collecting. Validate everything first, and insert only if there are no collected errors. Microsoft's own example runs the work with `if Codeunit.Run() then` for exactly this reason.

So before you use it, decide: **partial save or all-or-nothing?**

---

## A second example: checking a purchase order before release

Once I understood it, I saw many places where it fits. Here's another one, so you can see the pattern again.

Before releasing a purchase order, finance wants every line checked: quantity, HSN/SAC code, GST Group Code. Normally the user gets one error, fixes it, releases again, and gets the next.

With collect mode, the check looks like this:

```al
[ErrorBehavior(ErrorBehavior::Collect)]
local procedure CheckLines(PurchaseHeader: Record "Purchase Header")
var
    PurchaseLine: Record "Purchase Line";
begin
    PurchaseLine.SetRange("Document Type", PurchaseHeader."Document Type");
    PurchaseLine.SetRange("Document No.", PurchaseHeader."No.");
    PurchaseLine.SetFilter(Type, '<>%1', PurchaseLine.Type::" ");
    if PurchaseLine.FindSet() then
        repeat
            if PurchaseLine.Quantity = 0 then
                Error(ErrorInfo.Create(StrSubstNo(QtyZeroErr, PurchaseLine."Line No."), true,
                    PurchaseLine, PurchaseLine.FieldNo(Quantity)));

            if PurchaseLine."HSN/SAC Code" = '' then
                Error(ErrorInfo.Create(StrSubstNo(HSNMissingErr, PurchaseLine."Line No."), true,
                    PurchaseLine, PurchaseLine.FieldNo("HSN/SAC Code")));
        until PurchaseLine.Next() = 0;
end;
```

Two things are better than in my first version:

- I pass the **record** and the **field number** to `ErrorInfo.Create`. So every collected error knows exactly which line and which field it's about.
- Nothing is inserted or modified here. It's a **pure check**, so there's no partial-save problem.

Then, in the caller, the same pattern as before:

```al
foreach ErrInfo in GetCollectedErrors() do begin
    TempErrorMessage.ID += 1;
    TempErrorMessage.Message := ErrInfo.Message;
    TempErrorMessage.Validate("Record ID", ErrInfo.RecordId);
    TempErrorMessage."Field Number" := ErrInfo.FieldNo;
    TempErrorMessage.Insert();
end;
ClearCollectedErrors();
```

Because the **Record ID** and **Field Number** are filled, the Error Messages page knows which line each error belongs to. The user sees all the problems on the order at once, line by line.

---

## Where else it fits

Any place where the user should **fix a list of things**, not one thing at a time:

- Excel or CSV imports (my item requisitions)
- Checking a document before release or posting
- Validating master data: a customer or vendor card with many required fields
- Checking a setup before go-live

And where it doesn't fit: when one error means nothing else makes sense. If the posting date is outside the allowed period, there's no point checking the 50 lines. Just stop.

---

## What I want you to remember

- Normally, `Error()` **stops at the first problem**. Collect mode **notes it and keeps going**.
- You need four pieces: `[ErrorBehavior(ErrorBehavior::Collect)]`, `Error(ErrorInfo.Create(Msg, true))`, `GetCollectedErrors()`, and `ClearCollectedErrors()`.
- In collect mode, **code after `Error()` keeps running**. Use a flag to skip the bad row.
- Only **collectible** `ErrorInfo` errors are collected. `TestField` and plain `Error('text')` still stop at once.
- Always **clear** the errors after you show them, or BC shows one big joined error at the end.
- Clearing means **no rollback**. Decide first: partial save, or all-or-nothing.
- Pass the **record and field number** to `ErrorInfo.Create`, so each error points to the right line.

I first planned to build this myself with a List. Then I found AL already does it, with better handling. That's why I always search before I build.

---

### Sources

- [Collecting errors, Microsoft Learn](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-error-collection)
- [Collectible errors API, Microsoft Learn](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-error-collection-api)
- [ErrorBehavior attribute, Microsoft Learn](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/attributes/devenv-errorbehavior-attribute)
- [ErrorInfo.Create method, Microsoft Learn](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/methods-auto/errorinfo/errorinfo-create-method)
