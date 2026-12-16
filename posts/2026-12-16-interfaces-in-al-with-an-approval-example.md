---
title: Interfaces in AL, explained simply: what I found inside Purchase posting
date: 2026-12-16
type: concept
tags: AL, Interface, Enum, Extensibility, Purchase, Business Central
summary: I pressed F12 on something in Purchase posting and landed on an "interface" with only procedure names and no code. This is how I understood what an interface is, why Microsoft uses it, and how I used it to build one approval workflow engine for tables that standard Business Central doesn't support.
---

## How I learned this

One day I was reading the purchase posting code. The **Purch.-Post** codeunit. I wanted to see how invoice lines become G/L entries.

Inside it, I found a variable like this:

```al
var
    InvoicePostingInterface: Interface "Invoice Posting";
```

Interface? I never used one before. So I pressed **F12** to see the code behind it.

And I was confused. The object had only procedure **names**. No `begin`, no `end`. No code at all. Just a list.

Then where is the real code? Who is actually doing the work?

I went back to Purch.-Post and searched. I found something like this (simplified):

```al
PurchSetup.Get();
InvoicePostingInterface := PurchSetup."Invoice Posting Setup";
```

A **setup field** is assigned to the interface. I opened Purchases & Payables Setup table. **Invoice Posting Setup** is an **enum** field. And that enum value says which **codeunit** should do the work. By default it is **Purch. Post Invoice**.

That time it clicked for me.

Purch.-Post doesn't know which codeunit is doing the invoice posting. It doesn't even care. It knows only the **list of procedures** it can call. Whoever is plugged in, that codeunit does the work.

Microsoft says the same thing in their documentation: the Invoice Posting interface lets an extension **replace** the invoice posting implementation, by adding its own value to the enum.

So the posting codeunit is fixed. But the worker behind it can be changed.

Let me explain this the way I understand it now.

---

## The simple picture: a charging port

Think about the **USB-C port** in your phone.

- The port has a fixed shape. That shape is the **standard**.
- Your charger, your power bank, your laptop cable, all are made by different companies. Inside, all are different. But all of them fit the same port.
- Your phone doesn't ask "who made you?" It only knows: whatever is plugged in, I can charge from it.

An interface is exactly this.

| Phone | AL |
|---|---|
| USB-C shape | **Interface**: only the list of procedures, no code |
| Charger, power bank, laptop cable | **Codeunits**: each one has its own code, but all have the same procedures |
| Which one you plug in | An **enum** value: it decides which codeunit to use |
| The phone | Your main code. It only talks to the interface |

If you remember this picture, you understood interfaces.

---

## The three pieces, one by one

### 1. The interface: only the "what"

An interface only says **what** must be done. Not **how**.

```al
interface "AK Discount Rule"
{
    procedure GetDiscountPct(CustomerNo: Code[20]): Decimal;
}
```

That's all. One procedure name, its parameter and its return type. No code. Like a job description: "whoever takes this job must be able to give me a discount %."

### 2. The codeunit: the "how"

A codeunit says "I can do this job" with the word `implements`. Then it must have **every** procedure of the interface, with the **same** parameters.

```al
codeunit 50120 "AK Festival Discount" implements "AK Discount Rule"
{
    procedure GetDiscountPct(CustomerNo: Code[20]): Decimal
    begin
        exit(10);
    end;
}
```

You can have many codeunits like this. One gives 10% in festival season, another gives discount based on the customer group, another gives zero. Each one is small, and each one thinks only about its own logic.

### 3. The enum: "which one should I use?"

The enum connects each **choice** with its **codeunit**. Each value says "for this choice, use that codeunit."

So in setup the user just picks from a dropdown: "Festival", "Customer Group", "No Discount". Same as how **Invoice Posting Setup** picks the posting codeunit.

And the main code does only this:

```al
DiscountRule := SalesSetup."AK Discount Rule";   // plug in the chosen one
DiscountPct := DiscountRule.GetDiscountPct(CustomerNo);
```

The first line is the important moment. We put an enum value into an interface variable. BC sees the value, finds which codeunit belongs to it, and from then the call goes to **that** codeunit.

No `case`. No `if`. The main code doesn't know whether there are 3 rules or 30.

---

## Why not just write a case statement?

This was my first question also. Before, I used to write like this:

```al
case Setup."Discount Rule" of
    Setup."Discount Rule"::Festival:
        // logic
    Setup."Discount Rule"::"Customer Group":
        // logic
end;
```

It works. But see the problems:

- **Every new rule, I have to open this codeunit again** and add one more branch.
- **Another extension cannot add a rule.** It can't edit my `case`.
- One big codeunit knows **everything**, so one small mistake can break all the rules.

With an interface:

- New rule means **one new codeunit and one new enum value**. The main code is not touched.
- **Another extension can add its own rule**, if the enum is `Extensible = true`. It just extends the enum and writes its own codeunit. In setup, the new option simply appears in the dropdown.
- Each rule lives in its own small codeunit, so it's easy to read and easy to test.

This is exactly why Microsoft did it in purchase posting. A partner can bring their own invoice posting codeunit, add it to the enum, and select it in setup. Purch.-Post doesn't change at all.

---

## How I used it: approval workflow for tables that don't have one

After I understood this, I got a chance to use it in a real project.

The client wanted an **approval workflow on Production BOM**. A BOM should be approved before it can be certified. But standard Business Central gives approval workflows only for some tables, like purchase and sales documents, customers, vendors and items. **Production BOM is not one of them.** So I had to build it.

My first version was only for BOM. One codeunit, everything inside it: register the workflow events, set the status, check the lines, certify on final approval.

Then the client said: "Later we want the same for other tables also."

That's when I remembered Purch.-Post. If I write a separate codeunit for every table, I'll copy the same workflow logic again and again. And every copy is one more place to fix bugs.

So I split it into two parts:

**1. The common part, written only once.** I called it the approval engine. It does everything that is the same for every table: registering the Send and Cancel events in the workflow library, setting Pending Approval, handling approve, reject and cancel. It doesn't know anything about BOM.

**2. The table part, one small codeunit per table.** Only the things that are different for each table.

And between the two, an interface. Simplified, it looked like this:

```al
interface "AK IApproval Document"
{
    procedure GetTableNo(): Integer;
    procedure GetDocumentNo(var RecRef: RecordRef): Code[20];
    procedure SetApprovalStatus(var RecRef: RecordRef; NewStatus: Enum "AK Approval Status");
    procedure CheckBeforeSend(var RecRef: RecordRef);
    procedure HandleFinalApproval(var RecRef: RecordRef);
}
```

Read it as questions the engine asks each table:

- Which table are you?
- What is your document number?
- Set your approval status for me.
- Before sending, is everything OK? (For BOM: does it have lines?)
- It's fully approved. What should happen now? (For BOM: certify it.)

The engine asks. The table codeunit answers. The engine never needs to know **how**.

Then an extensible enum works like a **register of approvable tables**. Each value points to that table's codeunit. The first value was **Production BOM**.

Here is the part I liked most. The engine **loops through all the values of this enum** and registers the workflow events for each one. So when I add a new value, its events automatically appear on the **Workflows** page. And when an approval comes back, the engine looks at the **table number** of the record, finds the matching codeunit, and calls it through the interface.

A few days later, the client asked for **Item Requisition** approval. What did I add?

- One new codeunit for Item Requisition, implementing the same interface
- One new value in the enum
- The status field and the page actions on Item Requisition

The engine? **I didn't touch it at all.** Not one line. BOM approval kept working as it is.

That's when I really understood why Microsoft built invoice posting this way. It's not about clever code. It's about **adding new things without breaking old things**.

The full code for this is at the end of the post, so you can build it yourself.

---

## Interface or event?

People mix these two, so let me say it simply:

- **Event**: you want to **add a little extra** to existing code. "When the order is released, also send an email."
- **Interface**: you want to **replace the whole behaviour**. "Use my way of deciding approval, not yours."

Events are like adding a sticker on the charger. Interface is plugging a completely different charger.

---

## Small rules to remember

- An interface has **no code and no variables**. Only procedure names, parameters and return types.
- A codeunit that implements it must have **all** its procedures, with the **same** signature. Otherwise it won't compile.
- One codeunit can implement **more than one** interface.
- `Extensible = true` on the enum is what allows other extensions to plug in their own codeunit.
- The moment you assign the enum to the interface variable, BC picks the codeunit.

---

## Full example: an approval workflow for Production BOM

Now let's build it. The goal: a Production BOM must be **approved** before it can be **certified**. And the design must allow adding more tables later.

We'll write these objects:

| ID | Type | Name | Written |
|---|---|---|---|
| 50130 | Enum | AK Approval Status | Once |
| — | Interface | AK IApproval Document | Once |
| 50131 | Enum | AK Approval Document | Once (one value added per table) |
| 50130 | Codeunit | AK Approval Mgt. (the engine) | Once |
| 50131 | Codeunit | AK Prod. BOM Approval | Per table |
| 50130 | Table Extension | AK Prod. BOM Header | Per table |
| 50130 | Page Extension | AK Production BOM | Per table |
| 50132 | Codeunit | AK Approval Install | Once |
| 50130 | Permission Set | AK APPROVAL | Once (one line added per table) |

*Change the IDs to your range. I wrote this based on the standard workflow events in BC 25. If any event signature is different in your version, press F12 on the publisher and match it. Test it in a sandbox first.*

### 1. The approval status enum

```al
enum 50130 "AK Approval Status"
{
    Caption = 'AK Approval Status';
    Extensible = false;

    value(0; Open) { Caption = 'Open'; }
    value(1; "Pending Approval") { Caption = 'Pending Approval'; }
    value(2; Approved) { Caption = 'Approved'; }
    value(3; Rejected) { Caption = 'Rejected'; }
}
```

### 2. The interface: the questions the engine asks every table

```al
interface "AK IApproval Document"
{
    procedure GetTableNo(): Integer;
    procedure GetSendEventDescription(): Text[250];
    procedure GetCancelEventDescription(): Text[250];
    procedure GetDocumentNo(var RecRef: RecordRef): Code[20];
    procedure GetApprovalStatus(var RecRef: RecordRef): Enum "AK Approval Status";
    procedure SetApprovalStatus(var RecRef: RecordRef; NewStatus: Enum "AK Approval Status");
    procedure CheckBeforeSend(var RecRef: RecordRef);
    procedure HandleFinalApproval(var RecRef: RecordRef);
}
```

### 3. The enum: the register of approvable tables

```al
enum 50131 "AK Approval Document" implements "AK IApproval Document"
{
    Caption = 'AK Approval Document';
    Extensible = true;

    value(0; "Production BOM")
    {
        Caption = 'Production BOM';
        Implementation = "AK IApproval Document" = "AK Prod. BOM Approval";
    }
}
```

### 4. The engine (written once, never touched again)

This is the common part. Read the comments, it's not as scary as it looks. Every subscriber does the same two things: **find the right table codeunit** through the interface, then **let it do its part**.

```al
codeunit 50130 "AK Approval Mgt."
{
    Access = Public;

    var
        WorkflowManagement: Codeunit "Workflow Management";
        WorkflowEventHandling: Codeunit "Workflow Event Handling";
        WorkflowResponseHandling: Codeunit "Workflow Response Handling";
        NoWorkflowErr: Label 'No approval workflow is enabled for this record. Set one up on the Workflows page.';
        NotSupportedErr: Label 'Table %1 is not set up for approval.', Comment = '%1 = table number';

    // ───────── Called from the page actions ─────────

    procedure SendForApproval(RecVariant: Variant)
    var
        RecRef: RecordRef;
        ApprovalDoc: Interface "AK IApproval Document";
    begin
        RecRef.GetTable(RecVariant);
        if not TryGetApprovalDoc(RecRef.Number, ApprovalDoc) then
            Error(NotSupportedErr, RecRef.Number);

        ApprovalDoc.CheckBeforeSend(RecRef);

        if not WorkflowManagement.CanExecuteWorkflow(RecVariant, SendEventCode(RecRef.Number)) then
            Error(NoWorkflowErr);

        WorkflowManagement.HandleEvent(SendEventCode(RecRef.Number), RecVariant);
    end;

    procedure CancelApproval(RecVariant: Variant)
    var
        RecRef: RecordRef;
    begin
        RecRef.GetTable(RecVariant);
        WorkflowManagement.HandleEvent(CancelEventCode(RecRef.Number), RecVariant);
    end;

    // ───────── Event codes, built from the table number ─────────
    // Don't change these after go-live: saved workflows use them.

    procedure SendEventCode(TableNo: Integer): Code[128]
    begin
        exit(CopyStr('AKSENDAPPROVAL' + Format(TableNo), 1, 128));
    end;

    procedure CancelEventCode(TableNo: Integer): Code[128]
    begin
        exit(CopyStr('AKCANCELAPPROVAL' + Format(TableNo), 1, 128));
    end;

    // ───────── Find the table's codeunit (this is where the interface works) ─────────

    procedure TryGetApprovalDoc(TableNo: Integer; var ApprovalDoc: Interface "AK IApproval Document"): Boolean
    var
        Ordinal: Integer;
    begin
        foreach Ordinal in Enum::"AK Approval Document".Ordinals() do begin
            ApprovalDoc := Enum::"AK Approval Document".FromInteger(Ordinal);
            if ApprovalDoc.GetTableNo() = TableNo then
                exit(true);
        end;
        exit(false);
    end;

    // ───────── Link each table to Approval Entry ─────────

    procedure EnsureAllTableRelations()
    var
        WorkflowTableRelation: Record "Workflow - Table Relation";
        ApprovalEntry: Record "Approval Entry";
        ApprovalDoc: Interface "AK IApproval Document";
        Ordinal: Integer;
    begin
        foreach Ordinal in Enum::"AK Approval Document".Ordinals() do begin
            ApprovalDoc := Enum::"AK Approval Document".FromInteger(Ordinal);
            WorkflowTableRelation.Init();
            WorkflowTableRelation."Table ID" := ApprovalDoc.GetTableNo();
            WorkflowTableRelation."Field ID" := 0;
            WorkflowTableRelation."Related Table ID" := Database::"Approval Entry";
            WorkflowTableRelation."Related Field ID" := ApprovalEntry.FieldNo("Record ID to Approve");
            if WorkflowTableRelation.Insert() then;
        end;
    end;

    // ───────── Register events for every table in the enum ─────────

    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Workflow Event Handling", 'OnAddWorkflowEventsToLibrary', '', false, false)]
    local procedure AddEventsToLibrary()
    var
        ApprovalDoc: Interface "AK IApproval Document";
        Ordinal: Integer;
    begin
        foreach Ordinal in Enum::"AK Approval Document".Ordinals() do begin
            ApprovalDoc := Enum::"AK Approval Document".FromInteger(Ordinal);
            WorkflowEventHandling.AddEventToLibrary(
                SendEventCode(ApprovalDoc.GetTableNo()), ApprovalDoc.GetTableNo(), ApprovalDoc.GetSendEventDescription(), 0, false);
            WorkflowEventHandling.AddEventToLibrary(
                CancelEventCode(ApprovalDoc.GetTableNo()), ApprovalDoc.GetTableNo(), ApprovalDoc.GetCancelEventDescription(), 0, false);
        end;
    end;

    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Workflow Event Handling", 'OnAddWorkflowEventPredecessorsToLibrary', '', false, false)]
    local procedure AddEventPredecessors(EventFunctionName: Code[128])
    var
        ApprovalDoc: Interface "AK IApproval Document";
        Ordinal: Integer;
    begin
        foreach Ordinal in Enum::"AK Approval Document".Ordinals() do begin
            ApprovalDoc := Enum::"AK Approval Document".FromInteger(Ordinal);
            case EventFunctionName of
                WorkflowEventHandling.RunWorkflowOnApproveApprovalRequestCode(),
                WorkflowEventHandling.RunWorkflowOnRejectApprovalRequestCode(),
                WorkflowEventHandling.RunWorkflowOnDelegateApprovalRequestCode():
                    WorkflowEventHandling.AddEventPredecessor(EventFunctionName, SendEventCode(ApprovalDoc.GetTableNo()));
            end;
        end;
    end;

    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Workflow Response Handling", 'OnAddWorkflowResponsePredecessorsToLibrary', '', false, false)]
    local procedure AddResponsePredecessors(ResponseFunctionName: Code[128])
    var
        ApprovalDoc: Interface "AK IApproval Document";
        Ordinal: Integer;
        TableNo: Integer;
    begin
        foreach Ordinal in Enum::"AK Approval Document".Ordinals() do begin
            ApprovalDoc := Enum::"AK Approval Document".FromInteger(Ordinal);
            TableNo := ApprovalDoc.GetTableNo();
            case ResponseFunctionName of
                WorkflowResponseHandling.SetStatusToPendingApprovalCode(),
                WorkflowResponseHandling.CreateApprovalRequestsCode(),
                WorkflowResponseHandling.SendApprovalRequestForApprovalCode():
                    WorkflowResponseHandling.AddResponsePredecessor(ResponseFunctionName, SendEventCode(TableNo));
                WorkflowResponseHandling.OpenDocumentCode(),
                WorkflowResponseHandling.CancelAllApprovalRequestsCode():
                    WorkflowResponseHandling.AddResponsePredecessor(ResponseFunctionName, CancelEventCode(TableNo));
            end;
        end;
    end;

    // ───────── Workflow responses, passed to the table's codeunit ─────────

    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Approvals Mgmt.", 'OnSetStatusToPendingApproval', '', false, false)]
    local procedure OnSetStatusToPendingApproval(RecRef: RecordRef; var Variant: Variant; var IsHandled: Boolean)
    var
        ApprovalDoc: Interface "AK IApproval Document";
    begin
        if not TryGetApprovalDoc(RecRef.Number, ApprovalDoc) then
            exit;
        ApprovalDoc.SetApprovalStatus(RecRef, Enum::"AK Approval Status"::"Pending Approval");
        Variant := RecRef;
        IsHandled := true;
    end;

    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Approvals Mgmt.", 'OnPopulateApprovalEntryArgument', '', false, false)]
    local procedure OnPopulateApprovalEntryArgument(var RecRef: RecordRef; var ApprovalEntryArgument: Record "Approval Entry"; WorkflowStepInstance: Record "Workflow Step Instance")
    var
        ApprovalDoc: Interface "AK IApproval Document";
    begin
        if not TryGetApprovalDoc(RecRef.Number, ApprovalDoc) then
            exit;
        ApprovalEntryArgument."Document No." := ApprovalDoc.GetDocumentNo(RecRef);
    end;

    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Workflow Response Handling", 'OnReleaseDocument', '', false, false)]
    local procedure OnReleaseDocument(RecRef: RecordRef; var Handled: Boolean)
    var
        ApprovalDoc: Interface "AK IApproval Document";
    begin
        if not TryGetApprovalDoc(RecRef.Number, ApprovalDoc) then
            exit;
        ApprovalDoc.HandleFinalApproval(RecRef);
        Handled := true;
    end;

    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Workflow Response Handling", 'OnOpenDocument', '', false, false)]
    local procedure OnOpenDocument(RecRef: RecordRef; var Handled: Boolean)
    var
        ApprovalDoc: Interface "AK IApproval Document";
    begin
        if not TryGetApprovalDoc(RecRef.Number, ApprovalDoc) then
            exit;
        // keep "Rejected" visible after a rejection, otherwise reopen
        if ApprovalDoc.GetApprovalStatus(RecRef) <> Enum::"AK Approval Status"::Rejected then
            ApprovalDoc.SetApprovalStatus(RecRef, Enum::"AK Approval Status"::Open);
        Handled := true;
    end;

    [EventSubscriber(ObjectType::Codeunit, Codeunit::"Approvals Mgmt.", 'OnRejectApprovalRequest', '', false, false)]
    local procedure OnRejectApprovalRequest(var ApprovalEntry: Record "Approval Entry")
    var
        RecRef: RecordRef;
        ApprovalDoc: Interface "AK IApproval Document";
    begin
        if not TryGetApprovalDoc(ApprovalEntry."Table ID", ApprovalDoc) then
            exit;
        if not RecRef.Get(ApprovalEntry."Record ID to Approve") then
            exit;
        ApprovalDoc.SetApprovalStatus(RecRef, Enum::"AK Approval Status"::Rejected);
    end;
}
```

See the pattern in every subscriber:

```al
if not TryGetApprovalDoc(RecRef.Number, ApprovalDoc) then
    exit;                          // not one of our tables, do nothing
ApprovalDoc.SomeProcedure(...);    // let the table's codeunit do its part
```

The engine never says "if BOM then...". It asks the interface.

### 5. The Production BOM codeunit (one per table)

This is the only place that knows about BOM.

```al
codeunit 50131 "AK Prod. BOM Approval" implements "AK IApproval Document"
{
    Access = Internal;

    var
        SendEventDescTxt: Label 'Approval of a production BOM is requested.';
        CancelEventDescTxt: Label 'An approval request for a production BOM is canceled.';
        StatusErr: Label 'Production BOM %1 must have status New or Under Development to be sent for approval.', Comment = '%1 = BOM No.';
        NoLinesErr: Label 'Production BOM %1 has no lines.', Comment = '%1 = BOM No.';
        AlreadySentErr: Label 'Production BOM %1 is already pending approval or approved.', Comment = '%1 = BOM No.';

    procedure GetTableNo(): Integer
    begin
        exit(Database::"Production BOM Header");
    end;

    procedure GetSendEventDescription(): Text[250]
    begin
        exit(SendEventDescTxt);
    end;

    procedure GetCancelEventDescription(): Text[250]
    begin
        exit(CancelEventDescTxt);
    end;

    procedure GetDocumentNo(var RecRef: RecordRef): Code[20]
    var
        ProdBOMHeader: Record "Production BOM Header";
    begin
        RecRef.SetTable(ProdBOMHeader);
        exit(ProdBOMHeader."No.");
    end;

    procedure GetApprovalStatus(var RecRef: RecordRef): Enum "AK Approval Status"
    var
        ProdBOMHeader: Record "Production BOM Header";
    begin
        RecRef.SetTable(ProdBOMHeader);
        exit(ProdBOMHeader."AK Approval Status");
    end;

    procedure SetApprovalStatus(var RecRef: RecordRef; NewStatus: Enum "AK Approval Status")
    var
        ProdBOMHeader: Record "Production BOM Header";
    begin
        RecRef.SetTable(ProdBOMHeader);
        ProdBOMHeader.Get(ProdBOMHeader."No.");   // read the latest version
        ProdBOMHeader."AK Approval Status" := NewStatus;
        ProdBOMHeader.Modify();
        RecRef.GetTable(ProdBOMHeader);
    end;

    procedure CheckBeforeSend(var RecRef: RecordRef)
    var
        ProdBOMHeader: Record "Production BOM Header";
        ProdBOMLine: Record "Production BOM Line";
    begin
        RecRef.SetTable(ProdBOMHeader);

        if not (ProdBOMHeader.Status in [ProdBOMHeader.Status::New, ProdBOMHeader.Status::"Under Development"]) then
            Error(StatusErr, ProdBOMHeader."No.");

        if ProdBOMHeader."AK Approval Status" in
           [ProdBOMHeader."AK Approval Status"::"Pending Approval", ProdBOMHeader."AK Approval Status"::Approved] then
            Error(AlreadySentErr, ProdBOMHeader."No.");

        ProdBOMLine.SetRange("Production BOM No.", ProdBOMHeader."No.");
        ProdBOMLine.SetRange("Version Code", '');
        if ProdBOMLine.IsEmpty() then
            Error(NoLinesErr, ProdBOMHeader."No.");
    end;

    procedure HandleFinalApproval(var RecRef: RecordRef)
    var
        ProdBOMHeader: Record "Production BOM Header";
    begin
        SetApprovalStatus(RecRef, Enum::"AK Approval Status"::Approved);
        RecRef.SetTable(ProdBOMHeader);
        ProdBOMHeader.Validate(Status, ProdBOMHeader.Status::Certified);   // standard certify checks run
        ProdBOMHeader.Modify(true);
    end;
}
```

### 6. Table extension: the status field and the certify check

```al
tableextension 50130 "AK Prod. BOM Header" extends "Production BOM Header"
{
    fields
    {
        field(50130; "AK Approval Status"; Enum "AK Approval Status")
        {
            Caption = 'Approval Status';
            DataClassification = CustomerContent;
            Editable = false;
        }
        modify(Status)
        {
            trigger OnBeforeValidate()
            var
                ApprovalRequiredErr: Label 'Production BOM %1 must be approved before it can be certified. Use Send Approval Request.', Comment = '%1 = BOM No.';
            begin
                if (Rec.Status = Rec.Status::Certified) and
                   (Rec."AK Approval Status" <> Rec."AK Approval Status"::Approved) then
                    Error(ApprovalRequiredErr, Rec."No.");
            end;

            trigger OnAfterValidate()
            begin
                // reopened after certification: it must be approved again
                if (xRec.Status = xRec.Status::Certified) and (Rec.Status <> Rec.Status::Certified) then
                    Rec."AK Approval Status" := Rec."AK Approval Status"::Open;
            end;
        }
    }
}
```

### 7. Page extension: the field and the approval actions

The approve, reject and delegate actions use the **standard** Approvals Mgmt. procedures. We don't write approval logic again.

```al
pageextension 50130 "AK Production BOM" extends "Production BOM"
{
    layout
    {
        addafter(Status)
        {
            field("AK Approval Status"; Rec."AK Approval Status")
            {
                ApplicationArea = Manufacturing;
                ToolTip = 'Specifies the approval status of the production BOM.';
            }
        }
    }

    actions
    {
        addlast(processing)
        {
            group(AKApproval)
            {
                Caption = 'Approval';

                action(AKSendApproval)
                {
                    ApplicationArea = Manufacturing;
                    Caption = 'Send Approval Request';
                    Image = SendApprovalRequest;
                    ToolTip = 'Send the production BOM for approval.';
                    Enabled = not OpenApprovalEntriesExist;

                    trigger OnAction()
                    begin
                        AKApprovalMgt.SendForApproval(Rec);
                    end;
                }
                action(AKCancelApproval)
                {
                    ApplicationArea = Manufacturing;
                    Caption = 'Cancel Approval Request';
                    Image = CancelApprovalRequest;
                    ToolTip = 'Cancel the approval request.';
                    Enabled = CanCancelApproval;

                    trigger OnAction()
                    begin
                        AKApprovalMgt.CancelApproval(Rec);
                    end;
                }
                action(AKApprove)
                {
                    ApplicationArea = Manufacturing;
                    Caption = 'Approve';
                    Image = Approve;
                    ToolTip = 'Approve the request.';
                    Visible = OpenApprovalEntriesForCurrUser;

                    trigger OnAction()
                    begin
                        ApprovalsMgmt.ApproveRecordApprovalRequest(Rec.RecordId);
                    end;
                }
                action(AKReject)
                {
                    ApplicationArea = Manufacturing;
                    Caption = 'Reject';
                    Image = Reject;
                    ToolTip = 'Reject the request.';
                    Visible = OpenApprovalEntriesForCurrUser;

                    trigger OnAction()
                    begin
                        ApprovalsMgmt.RejectRecordApprovalRequest(Rec.RecordId);
                    end;
                }
                action(AKDelegate)
                {
                    ApplicationArea = Manufacturing;
                    Caption = 'Delegate';
                    Image = Delegate;
                    ToolTip = 'Delegate the request to a substitute approver.';
                    Visible = OpenApprovalEntriesForCurrUser;

                    trigger OnAction()
                    begin
                        ApprovalsMgmt.DelegateRecordApprovalRequest(Rec.RecordId);
                    end;
                }
                action(AKApprovals)
                {
                    ApplicationArea = Manufacturing;
                    Caption = 'Approvals';
                    Image = Approvals;
                    ToolTip = 'View the approval requests for this production BOM.';

                    trigger OnAction()
                    begin
                        ApprovalsMgmt.OpenApprovalEntriesPage(Rec.RecordId);
                    end;
                }
            }
        }
    }

    trigger OnAfterGetCurrRecord()
    begin
        OpenApprovalEntriesExist := ApprovalsMgmt.HasOpenApprovalEntries(Rec.RecordId);
        OpenApprovalEntriesForCurrUser := ApprovalsMgmt.HasOpenApprovalEntriesForCurrentUser(Rec.RecordId);
        CanCancelApproval := ApprovalsMgmt.CanCancelApprovalForRecord(Rec.RecordId);
    end;

    var
        ApprovalsMgmt: Codeunit "Approvals Mgmt.";
        AKApprovalMgt: Codeunit "AK Approval Mgt.";
        OpenApprovalEntriesExist: Boolean;
        OpenApprovalEntriesForCurrUser: Boolean;
        CanCancelApproval: Boolean;
}
```

### 8. Install codeunit and permission set

```al
codeunit 50132 "AK Approval Install"
{
    Subtype = Install;
    Access = Internal;

    trigger OnInstallAppPerCompany()
    var
        AKApprovalMgt: Codeunit "AK Approval Mgt.";
    begin
        AKApprovalMgt.EnsureAllTableRelations();
    end;
}

permissionset 50130 "AK APPROVAL"
{
    Caption = 'AK Approval Workflow';
    Assignable = true;
    Permissions =
        codeunit "AK Approval Mgt." = X,
        codeunit "AK Prod. BOM Approval" = X,
        codeunit "AK Approval Install" = X,
        tabledata "Workflow - Table Relation" = RI;
}
```

*Users still need the standard workflow and approval permission sets too.*

### 9. Create the workflow (no code)

1. Set up **Approval User Setup**: approvers, substitutes.
2. Open **Workflows** and choose **New**.
3. Build these steps:
   - **When** *Approval of a production BOM is requested* → Set document status to Pending Approval → Create approval request → Send approval request.
   - **When** *An approval request is approved* (Pending Approvals = 0) → Release the document. This calls `HandleFinalApproval`, which certifies the BOM.
   - **When** *An approval request is rejected* → Reject approval request → Open the document.
   - **When** *An approval request is delegated* → Send approval request.
   - **When** *An approval request for a production BOM is canceled* → Cancel approval requests → Open the document.
4. Enable the workflow.

---

## In future: adding a new table (for example, Routing)

Now the client says: "Routing also needs approval." Here is the full list of what you do. The engine, the interface and the status enum are **not touched**.

### Step 1: Add one value to the enum

```al
value(1; Routing)
{
    Caption = 'Routing';
    Implementation = "AK IApproval Document" = "AK Routing Approval";
}
```

*If the new table is in another extension, use an `enumextension` on "AK Approval Document" instead. That's the power of `Extensible = true`.*

### Step 2: Copy the BOM codeunit and change only the table parts

```al
codeunit 50133 "AK Routing Approval" implements "AK IApproval Document"
{
    Access = Internal;

    var
        SendEventDescTxt: Label 'Approval of a routing is requested.';
        CancelEventDescTxt: Label 'An approval request for a routing is canceled.';
        NoLinesErr: Label 'Routing %1 has no lines.', Comment = '%1 = Routing No.';

    procedure GetTableNo(): Integer
    begin
        exit(Database::"Routing Header");   // changed
    end;

    procedure GetSendEventDescription(): Text[250]
    begin
        exit(SendEventDescTxt);
    end;

    procedure GetCancelEventDescription(): Text[250]
    begin
        exit(CancelEventDescTxt);
    end;

    procedure GetDocumentNo(var RecRef: RecordRef): Code[20]
    var
        RoutingHeader: Record "Routing Header";
    begin
        RecRef.SetTable(RoutingHeader);
        exit(RoutingHeader."No.");
    end;

    procedure GetApprovalStatus(var RecRef: RecordRef): Enum "AK Approval Status"
    var
        RoutingHeader: Record "Routing Header";
    begin
        RecRef.SetTable(RoutingHeader);
        exit(RoutingHeader."AK Approval Status");
    end;

    procedure SetApprovalStatus(var RecRef: RecordRef; NewStatus: Enum "AK Approval Status")
    var
        RoutingHeader: Record "Routing Header";
    begin
        RecRef.SetTable(RoutingHeader);
        RoutingHeader.Get(RoutingHeader."No.");
        RoutingHeader."AK Approval Status" := NewStatus;
        RoutingHeader.Modify();
        RecRef.GetTable(RoutingHeader);
    end;

    procedure CheckBeforeSend(var RecRef: RecordRef)
    var
        RoutingHeader: Record "Routing Header";
        RoutingLine: Record "Routing Line";
    begin
        RecRef.SetTable(RoutingHeader);
        RoutingLine.SetRange("Routing No.", RoutingHeader."No.");
        RoutingLine.SetRange("Version Code", '');
        if RoutingLine.IsEmpty() then
            Error(NoLinesErr, RoutingHeader."No.");   // changed: Routing's own rule
    end;

    procedure HandleFinalApproval(var RecRef: RecordRef)
    var
        RoutingHeader: Record "Routing Header";
    begin
        SetApprovalStatus(RecRef, Enum::"AK Approval Status"::Approved);
        RecRef.SetTable(RoutingHeader);
        RoutingHeader.Validate(Status, RoutingHeader.Status::Certified);
        RoutingHeader.Modify(true);
    end;
}
```

What changed from the BOM codeunit? Only the **table**, the **labels** and the **rules** in `CheckBeforeSend`. The shape is the same, because the interface forces it.

### Step 3: Copy the table extension

Same as BOM: an `"AK Approval Status"` field on **Routing Header**, and the same certify check on `Status`.

### Step 4: Copy the page extension

Same actions on the **Routing** page. Only the page name and `ApplicationArea` change. The actions still call `AKApprovalMgt.SendForApproval(Rec)` and the standard Approvals Mgmt. procedures.

### Step 5: Permission set and workflow

- Add `codeunit "AK Routing Approval" = X` to the permission set.
- Publish. The install codeunit (or run `EnsureAllTableRelations` from an upgrade codeunit, if the app is already installed) links Routing to Approval Entry.
- Open **Workflows**. *Approval of a routing is requested* is already in the list, because the engine loops through the enum. Build the workflow and enable it.

That's it. The **checklist for every new table**:

| What | Copy from BOM? |
|---|---|
| One enum value | New line |
| One implementing codeunit | Copy, change table, labels and rules |
| Table extension with the status field | Copy, change table |
| Page extension with the actions | Copy, change page |
| One line in the permission set | New line |
| The engine | **Don't touch** |

---

## What I want you to remember

- **Interface = the charging port.** Only says what must be possible.
- **Codeunit = the charger.** Each has its own code, but fits the same port.
- **Enum = which charger you plug in.** The user can choose it in setup.
- Your main code **only talks to the interface**. It never needs to know who is doing the work.
- Microsoft uses this in purchase posting with the **Invoice Posting** interface, so invoice posting can be replaced without editing Purch.-Post.
- I used it to build one approval engine for tables that standard BC doesn't support. A new table needs one codeunit and one enum value, and the engine is never touched.

And one tip from how I learned this: when you see something in standard code you don't understand, press **F12** and keep following. That's how I found interfaces.

---

### Sources

- [Extending G/L entry aggregations when posting invoices (Invoice Posting interface), Microsoft Learn](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-invoice-posting-example)
- [Interfaces in AL, Microsoft Learn](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-interfaces-in-al)
- [Extensible enums, Microsoft Learn](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-extensible-enums)
- Business Central base application: codeunit **Purch.-Post**, the **Invoice Posting** interface and the **Purchase Invoice Posting** enum
