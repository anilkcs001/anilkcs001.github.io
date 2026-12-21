---
title: How I finally understood TempBlob, InStream and OutStream, and then rich text and extended data types
date: 2026-12-21
type: concept
tags: AL, TempBlob, Streams, Blob, Rich Text, Extended Data Types, Business Central
summary: When I started working with TempBlob and streams, I could copy the code but not explain it, so this is the path I took to really understand it, step by step, with the water tank I pictured in my head, and how the same picture helped me with rich text and extended data types on a page.
---

When I started working with `TempBlob`, I did what most of us do.

I found code that worked, copied it, changed the names, and moved on. It looked something like this:

```al
TempBlob.CreateOutStream(OutStr);
OutStr.WriteText(LineText);
TempBlob.CreateInStream(InStr);
DownloadFromStream(InStr, '', '', '', FileName);
```

It worked. But if someone had asked me to explain these four lines, I couldn't. In my head I had questions like:

- **Why does `OutStream` write?** "Out" sounded like reading to me.
- **Why do I need a `TempBlob`** when I just want to download a file?
- **Why does my text sometimes come back with strange characters?**
- **Why can't I just put a Blob field on a page?**

So this post is not "here is the theory". It's **the steps I took** until it finally made sense, in the order I took them. I hope it saves you the confusing part.

---

## Step 1: I stopped reading code and imagined a water tank

The code didn't help me, so I closed it and tried to picture what was really happening.

What helped me was a water tank, like the one on the roof of a house. You fill it with a pipe. You empty it with a tap. The tank itself just holds the water.

Then I put the AL words next to it:

| What I imagined | In AL |
|---|---|
| The tank that holds the water | `Codeunit "Temp Blob"` (in memory) or a `Blob` field (saved in the table) |
| The water | My data: text, a CSV file, a PDF, a picture |
| The pipe that **fills** the tank | `OutStream` |
| The tap that **empties** the tank | `InStream` |
| Fitting the pipe on the tank | `CreateOutStream(OutStr)` |
| Fitting the tap on the tank | `CreateInStream(InStr)` |

![A water tank called TempBlob. On the left, your code pours data in through a pipe called OutStream, made with CreateOutStream. On the right, a tap called InStream, made with CreateInStream, lets the data out to a download, an email, an API or a table field.](images/tempblob-streams/0-water-tank.svg)

I went back to my four copied lines and read them again with this picture:

1. Fit the pipe on the tank.
2. Pour a line of text in.
3. Fit the tap on the tank.
4. Let the water out to the user's browser.

That was the first time the code read like a sentence to me.

---

## Step 2: I fixed "Out" and "In" in my head

The picture helped, but one thing still felt wrong. The **pipe** that fills the tank is called **Out**Stream. Why "out"?

Then I understood: the names are not from the tank's point of view. They are from **my code's** point of view.

- `OutStream`: the data goes **out of my code**, into the tank. So I **write** with it.
- `InStream`: the data comes **into my code**, out of the tank. So I **read** with it.

I made a small sentence for myself, and I still say it in my head:

> **Out of my hands, into the tank: `OutStream`, I write.**
> **Out of the tank, into my hands: `InStream`, I read.**

And one more thing clicked here: **a pipe or a tap holds nothing by itself.** It must be fitted on a tank first. That's why AL stops with *"InStream variable not initialized"* when you use a stream that was never created from something. A tap that isn't fitted on a tank gives no water.

---

## Step 3: I tried the smallest thing I could

Before using streams for anything real, I wanted to see the tank work with my own eyes. So I wrote the smallest test I could think of: put one line in, take it out again.

I keep all my test code in one codeunit, with the same names everywhere, so I don't get confused later. Here is the top part with the labels. Every procedure in this post uses these names.

```al
codeunit 50170 "ABC Stream Demo"
{
    var
        SampleTextTok: Label 'Price: ₹100', Locked = true;
        CsvHeaderTok: Label 'No.,Description', Locked = true;
        CsvFilterTok: Label 'CSV files (*.csv)|*.csv', Locked = true;
        ItemsFileTok: Label 'items.csv', Locked = true;
        NotesFileTok: Label 'item-notes.html', Locked = true;
        InvoiceFileTok: Label 'invoice-%1.pdf', Comment = '%1 = posted invoice number', Locked = true;
        TankMsg: Label 'The tank holds %1 bytes. I read back: %2', Comment = '%1 = number of bytes in the TempBlob, %2 = the text read back';
        LinesMsg: Label '%1 lines came in. The first line is: %2', Comment = '%1 = number of lines, %2 = the first line of the file';
        NoNotesErr: Label 'Item %1 has no notes yet.', Comment = '%1 = item number';

    // the procedures below go here
}
```

And these are the names you'll see in every example:

| Name | What it is in my picture |
|---|---|
| `TempBlob` | The bucket in memory |
| `OutStr` | The pipe that fills it (I write) |
| `InStr` | The tap that empties it (I read) |
| `Item."ABC Notes"` | The tank fixed to the item (a `Blob` field, Step 5) |

`ABC` is a placeholder prefix. Use your own.

The smallest test:

```al
    procedure TankDemo()
    var
        TempBlob: Codeunit "Temp Blob";
        OutStr: OutStream;
        InStr: InStream;
        ReadBack: Text;
    begin
        // 1. Fit the pipe and pour the text in (I write, so OutStream)
        TempBlob.CreateOutStream(OutStr, TextEncoding::UTF8);
        OutStr.WriteText(SampleTextTok);

        // 2. Fit the tap and let the text out (I read, so InStream)
        TempBlob.CreateInStream(InStr, TextEncoding::UTF8);
        InStr.ReadText(ReadBack);

        Message(TankMsg, TempBlob.Length(), ReadBack);
    end;
```

The message said *"The tank holds 13 bytes. I read back: Price: ₹100"*.

The text came back. But **13 bytes?** The text has only 11 characters. That small number sent me to the next step.

---

## Step 4: The ₹ sign taught me about encoding

The answer was the ₹ sign. In UTF-8 it takes 3 bytes, not 1. That's when I understood that **the tank holds bytes, not letters.** Something has to turn my letters into bytes on the way in, and bytes back into letters on the way out. That something is the **encoding**.

In simple words: **encoding is the language the text is written in when it becomes bytes.** Write in one language and read in another, and the letters come out wrong.

Then I tried the same test without saying any encoding. When you don't say one, the stream uses `MSDos`, an old format. MSDos doesn't know the ₹ sign, so it quietly writes a `?` instead. The text came back as `?100`, and the ₹ was lost for good.

![Two rows. In the top row, text with a rupee sign goes in through an OutStream with UTF-8, the TempBlob holds 13 bytes, and it comes out through an InStream with UTF-8 with the rupee sign still there. In the bottom row, the OutStream has no encoding, so it uses the old MSDos default, which writes a question mark instead of the rupee sign. The TempBlob holds 11 bytes, and the text comes back as a question mark and 100.](images/tempblob-streams/1-encoding.svg)

The fix is one word, on **both** sides:

```al
TempBlob.CreateOutStream(OutStr, TextEncoding::UTF8);
TempBlob.CreateInStream(InStr, TextEncoding::UTF8);
```

Later I understood one more thing that saved me a lot of extra code: **encoding only matters when text turns into bytes, or bytes turn into text.** That's when I call `WriteText`, `ReadText`, `Write` or `Read` with a text. When I just pass the stream on (to a download, an email, `CopyStream`), the bytes travel as they are, and the encoding doesn't matter.

So my rule became:

- **I write or read text myself?** I say `TextEncoding::UTF8` on that pipe or tap.
- **I only pass the stream on?** No encoding needed.

While playing with this test, I also noticed that the write and read methods come in **two pairs**, and I must use a pair together:

| I want to | Write with | Read with |
|---|---|---|
| Work **line by line** (a CSV file, a log) | `OutStr.WriteText(LineText)` | `InStr.ReadText(LineText)`, one line each time |
| Save **one whole text** and get it back in one piece (notes with line breaks, HTML) | `OutStr.Write(NotesText)` | `InStr.Read(NotesText)` |

Why pairs? `Write` puts a small "end" mark (a zero byte) after the text, and `Read` reads until that mark, line breaks and all. `ReadText` stops at the end of each line. If you mix them, you get half a text or a strange character at the end.

---

## Step 5: I learned there are two kinds of tank

Until now I only used `TempBlob`. Then I saw that a `Blob` field in a table has the same `CreateOutStream` and `CreateInStream`. That's when I understood they are both tanks, just in different places.

| | `Codeunit "Temp Blob"` | A `Blob` field in a table |
|---|---|---|
| Where it lives | Only in memory | Saved in the database |
| How long it lives | Until the variable goes away (end of the procedure) | Until you clear or delete it |
| Typical use | Build a file, a PDF or an attachment, then send it somewhere | Keep long notes, a picture or a file with a record |
| Fit the pipe | `TempBlob.CreateOutStream(OutStr)` | `Item."ABC Notes".CreateOutStream(OutStr)` |
| Fit the tap | `TempBlob.CreateInStream(InStr)` | `Item."ABC Notes".CreateInStream(InStr)` |

Look at the last two rows. **The pipe and the tap work the same on both tanks.** If you can use one, you can use the other.

In simple words: **TempBlob is a bucket. A Blob field is a tank fixed to the record.**

To try the fixed tank, I wanted long notes on an item. A `Text` field in a table can hold at most 2048 characters, so for long notes I used a `Blob` field. I added it with a table extension, with two small procedures: one to save the notes, one to get them back. Everything later in this post that touches the notes uses these two.

```al
tableextension 50170 "ABC Item" extends Item
{
    fields
    {
        field(50174; "ABC Notes"; Blob)
        {
            Caption = 'Notes';
            DataClassification = CustomerContent;
        }
    }

    procedure ABCSetNotes(NewNotes: Text)
    var
        OutStr: OutStream;
    begin
        // 1. Empty the tank first
        Clear(Rec."ABC Notes");
        if NewNotes = '' then
            exit;

        // 2. Fit the pipe and pour the whole text in, line breaks and all
        Rec."ABC Notes".CreateOutStream(OutStr, TextEncoding::UTF8);
        OutStr.Write(NewNotes);
    end;

    procedure ABCGetNotes(): Text
    var
        InStr: InStream;
        NotesText: Text;
    begin
        // 1. Bring the water up from the database
        Rec.CalcFields("ABC Notes");
        if not Rec."ABC Notes".HasValue() then
            exit('');

        // 2. Fit the tap and read the whole text back in one piece
        Rec."ABC Notes".CreateInStream(InStr, TextEncoding::UTF8);
        InStr.Read(NotesText);
        exit(NotesText);
    end;
}
```

Three things I learned the hard way with Blob fields:

- **`CalcFields` before reading.** When you `Get` or `FindSet` a record, BC does **not** load the Blob field. It's too heavy to carry around every time. `CalcFields` brings it up. Without it, the tank looks empty even when it isn't.
- **`Write` and `Read` are the pair here.** The notes can have many lines, and I want all of them back in one piece. `ReadText` would give me only the first line.
- **`ABCSetNotes` only changes the record in memory.** The water is in the tank, but the tank isn't saved yet. Whoever calls it must still call `Modify`.

This is how I call it:

```al
Item.Get('1000');
Item.ABCSetNotes(NotesText);
Item.Modify(true);
```

---

## Step 6: I used the tank for real work

Once the small tests made sense, I went back to the real things I needed at work. And now I could see **why** `TempBlob` was in all of them: these things only speak "stream". A download, an email attachment, an API body, a report saved as PDF: none of them take a `Text` variable for the file. They want a pipe or a tap. When there is no table field to hold the data, `TempBlob` is the tank I borrow for a moment.

### Making a CSV file and downloading it

This was my original copied code, now written properly and explained:

```al
    procedure DownloadItemsAsCsv()
    var
        Item: Record Item;
        TempBlob: Codeunit "Temp Blob";
        OutStr: OutStream;
        InStr: InStream;
        CRLF: Text[2];
        FileName: Text;
    begin
        // A line break is two characters: carriage return (13) and line feed (10)
        CRLF[1] := 13;
        CRLF[2] := 10;

        // 1. Fit the pipe. I write text myself, so I say UTF-8.
        TempBlob.CreateOutStream(OutStr, TextEncoding::UTF8);
        OutStr.WriteText(CsvHeaderTok + CRLF);

        // 2. Pour in one line per item
        Item.SetLoadFields("No.", Description);
        if Item.FindSet() then
            repeat
                OutStr.WriteText(Item."No." + ',' + Item.Description + CRLF);
            until Item.Next() = 0;

        // 3. Fit the tap and send the file to the browser.
        //    I only pass the stream on, so no encoding here.
        TempBlob.CreateInStream(InStr);
        FileName := ItemsFileTok;
        DownloadFromStream(InStr, '', '', '', FileName);
    end;
```

I read it as three steps: **fit the pipe, pour, fit the tap and let it out.** Every `TempBlob` example after this one follows the same three steps.

The three empty texts in `DownloadFromStream` are the dialog title, the folder and the filter. The web client doesn't use them, so I leave them empty. Only the stream and the file name matter.

> If a description has a comma in it, this simple CSV breaks that line into two columns. For a real export, put each value in double quotes. I kept it simple here so the stream part is easy to see.

### Reading a file the user uploads

Then the other way round. The user picks a CSV file, and I read it line by line.

```al
    procedure CountLinesInCsv()
    var
        TempBlob: Codeunit "Temp Blob";
        UploadInStr: InStream;
        OutStr: OutStream;
        InStr: InStream;
        LineText: Text;
        FirstLine: Text;
        LineCount: Integer;
    begin
        // 1. The user picks a file. The browser hands us a tap on it.
        if not UploadIntoStream(CsvFilterTok, UploadInStr) then
            exit;

        // 2. Pour it into our own tank
        TempBlob.CreateOutStream(OutStr);
        CopyStream(OutStr, UploadInStr);

        // 3. Fit our own tap with UTF-8 and read one line at a time
        TempBlob.CreateInStream(InStr, TextEncoding::UTF8);
        while not InStr.EOS() do begin
            InStr.ReadText(LineText);
            LineCount += 1;
            if LineCount = 1 then
                FirstLine := LineText;
        end;

        Message(LinesMsg, LineCount, FirstLine);
    end;
```

My first question was: why step 2? Why not read the upload directly? This is what I worked out:

- **I choose the encoding.** The tap the browser gives me is already fitted. I can't say "UTF-8" on it. When I pour the water into my own `TempBlob`, I fit my own tap and say UTF-8 there.
- **I can read it again.** A tap gives the water once. When it's empty, `EOS()` (end of stream) is `true`. If I need to read the file a second time, I just fit a new tap on my `TempBlob` with `CreateInStream`.

`CopyStream(OutStr, UploadInStr)` is "connect the tap of one tank to the pipe of another". The order confused me at first: **where it goes comes first, where it comes from comes second.** I read it as "copy **into** OutStr **from** UploadInStr".

### Saving a report as PDF

This is the one I use the most: send an invoice by email, attach a PDF to an API call, or let the user download it.

```al
    procedure DownloadInvoiceAsPdf(SalesInvoiceHeader: Record "Sales Invoice Header")
    var
        TempBlob: Codeunit "Temp Blob";
        InvoiceRecRef: RecordRef;
        OutStr: OutStream;
        InStr: InStream;
        FileName: Text;
    begin
        // 1. Tell the report which invoice to print
        SalesInvoiceHeader.SetRecFilter();
        InvoiceRecRef.GetTable(SalesInvoiceHeader);

        // 2. Fit the pipe. The report pours the PDF in for us.
        TempBlob.CreateOutStream(OutStr);
        Report.SaveAs(Report::"Standard Sales - Invoice", '', ReportFormat::Pdf, OutStr, InvoiceRecRef);

        // 3. Fit the tap and let it out
        TempBlob.CreateInStream(InStr);
        FileName := StrSubstNo(InvoiceFileTok, SalesInvoiceHeader."No.");
        DownloadFromStream(InStr, '', '', '', FileName);
    end;
```

Here I noticed something nice: **I don't write anything myself.** I give the pipe to `Report.SaveAs`, and the report fills the tank. A PDF is not text, so there is no encoding anywhere.

Use the invoice report your company really prints. With India GST, that's often a custom or localized layout, not the standard one.

To email it instead of downloading it, only step 3 changes. The same tap goes to the email:

```al
TempBlob.CreateInStream(InStr);
EmailMessage.AddAttachment(FileName, 'application/pdf', InStr);
```

And for an API, the same tap goes into the box (if you read my [HttpClient post](#/post/2026-12-20-get-post-or-send-httpclient-in-al), this is `Content.WriteFrom(InStr)`).

---

## Step 7: I drew one map of everything

After these examples I noticed a pattern: **everything in BC that handles files is either a pipe or a tap.** I just connect them. So I drew one map for myself.

![A map of streams around the TempBlob tank. On the left, things that fill the tank and want an OutStream: your own WriteText or Write, Report.SaveAs, JsonObject.WriteTo and XmlDocument.WriteTo. On the right, things that empty the tank and want an InStream: your own ReadText or Read, DownloadFromStream, Email Message AddAttachment, HttpContent.WriteFrom and JsonObject.ReadFrom. At the bottom, things that hand you a tap of their own, UploadIntoStream, an HTTP response and a Blob field, which you pour into the tank with CopyStream.](images/tempblob-streams/2-stream-map.svg)

| It gives you or wants | Examples |
|---|---|
| **Wants a pipe** (`OutStream`) so it can fill your tank | `Report.SaveAs`, `JsonObject.WriteTo(OutStr)`, `XmlDocument.WriteTo(OutStr)` |
| **Wants a tap** (`InStream`) so it can take your water | `DownloadFromStream`, `EmailMessage.AddAttachment`, `HttpContent.WriteFrom(InStr)`, `JsonObject.ReadFrom(InStr)` |
| **Gives you a tap** on its water | `UploadIntoStream`, `Response.Content().ReadAs(InStr)` |

Now when I meet a new method that takes a stream, I ask one question:

> **Does it want to give me data, or take data from me?**
> It fills my tank → give it an `OutStream`.
> It takes from my tank → give it an `InStream`.

`TempBlob` has a few helpers too, for when you need them:

| Method | What it does |
|---|---|
| `HasValue()` | Is there anything in the tank? |
| `Length()` | How many bytes are in the tank? |
| `FromRecord(Item, Item.FieldNo("ABC Notes"))` | Copy a Blob field from a record into the `TempBlob` |
| `ToRecordRef(RecRef, FieldNo)` | Copy the `TempBlob` into a Blob field through a `RecordRef` |

---

## Step 8: Then I looked at the page, and found extended data types

With the tank clear, I moved to the page. I wanted the supplier's website, email and phone on the item card, and I wanted them to **do** something when clicked, not just sit there as text.

That's when I found `ExtendedDatatype`. You add one property, and the field knows its job. An email address opens the mail app. A website opens the browser. A secret code is shown as dots.

Here are the four supplier fields I added to the same `"ABC Item"` table extension, inside its `fields` block:

```al
        field(50170; "ABC Supplier Website"; Text[250])
        {
            Caption = 'Supplier Website';
            DataClassification = CustomerContent;
            ExtendedDatatype = URL;
        }
        field(50171; "ABC Supplier Email"; Text[80])
        {
            Caption = 'Supplier Email';
            DataClassification = CustomerContent;
            ExtendedDatatype = EMail;
        }
        field(50172; "ABC Supplier Phone"; Text[30])
        {
            Caption = 'Supplier Phone';
            DataClassification = CustomerContent;
            ExtendedDatatype = PhoneNo;
        }
        field(50173; "ABC Portal Code"; Text[30])
        {
            Caption = 'Supplier Portal Code';
            DataClassification = CustomerContent;
            ExtendedDatatype = Masked;
        }
```

And this is how they look on the card:

![A mock Item Card in view mode. A Supplier Contact FastTab shows Supplier Website, Supplier Email and Supplier Phone as blue links, and Supplier Portal Code as dots, each with its ExtendedDatatype value next to it. Below it, a Notes FastTab shows a rich text editor with a toolbar for bold, italic, underline, lists, a link, a table and a picture, and formatted text inside.](images/tempblob-streams/3-extended-datatypes.svg)

All the values you can use on BC 2024 release wave 2:

| Value | What the user sees | Works on |
|---|---|---|
| `None` | A normal field (the default) | Any field |
| `URL` | A link that opens the browser | `Text` or `Code` |
| `EMail` | A link that opens the mail app | `Text` or `Code` |
| `PhoneNo` | A link that opens the phone app | `Text` or `Code` |
| `Masked` | Dots instead of the value | Text-like values, numbers, dates |
| `Person` | A round picture, or a person outline when empty | A `Media` field (like a photo) |
| `Barcode` | On phone and tablet, a button to scan a barcode into the field | A field you type into |
| `RichContent` | A rich text editor (Step 9) | A `Text` variable on a page |
| `Ratio` | A progress bar, but **not in the web client**, so I don't use it | `Integer`, `Decimal` |

Small things that confused me at first:

- **The links show only when the field is not editable.** While you can type in it, it looks like a normal box. Open the card in view mode, or put the field on a list or FactBox, and it becomes a link.
- **`URL`, `EMail` and `PhoneNo` work only on `Text` and `Code` fields.** Put them on an `Integer`, and the compiler stops with AL0230.
- **The page wins.** You can set `ExtendedDatatype` on the table field or on the page field. If both have it, the page's value is used.
- **`Masked` only hides the value on the screen.** The real value still travels to the browser. It's for "don't let the person next to you read it", not for real secrets. Real secrets like API keys go in Isolated Storage, as I explained in my [Isolated Storage post](#/post/2026-10-19-isolated-storage-secrets-masked).

On newer versions you'll find a few more: `Document` and `Task` (runtime 16), and a separate `MaskType` property (BC 2025 release wave 2) that hides a value with a button to show it. `MaskType` can't be used together with `ExtendedDatatype = Masked`. On BC 2024 release wave 2, stick to the table above.

---

## Step 9: Rich text, where my tank came back

The last value in that table, `RichContent`, surprised me. It turns a field into a small editor, like the one in an email: **bold**, *italic*, lists, links, tables and even pictures.

I wanted it for the item notes from Step 5. And this is where everything I learned about the tank came back:

- The editor saves its content as **HTML**. Pictures are inside the HTML too.
- That can be very long, so it belongs in a **Blob field**, my tank: `Item."ABC Notes"`.
- But a page **can't show a Blob field directly**. So I needed a middle step.

The middle step is a `Text` variable on the page. In my picture, I imagined it as a **glass**:

1. When the record opens, pour the notes from the tank into the glass (`ABCGetNotes`).
2. The user edits what's in the glass, in the rich text editor.
3. When they leave the field, pour the glass back into the tank (`ABCSetNotes`) and save (`Modify`).

![The rich text flow. On the left, the Blob field ABC Notes on the Item table holds HTML. In the middle, a Text variable NotesText on the page, the glass. On the right, the rich text editor the user sees. Going right: OnAfterGetCurrRecord calls ABCGetNotes, which uses CalcFields, CreateInStream and Read. Going left: OnValidate calls ABCSetNotes, which uses CreateOutStream and Write, then Modify saves the record.](images/tempblob-streams/4-rich-text-flow.svg)

Here is the page extension. It adds the supplier fields from Step 8 and the rich text notes, using the same two procedures from Step 5.

```al
pageextension 50170 "ABC Item Card" extends "Item Card"
{
    layout
    {
        addlast(content)
        {
            group(ABCSupplierContact)
            {
                Caption = 'Supplier Contact';

                field("ABC Supplier Website"; Rec."ABC Supplier Website")
                {
                    ApplicationArea = All;
                    ToolTip = 'Specifies the website of the supplier of this item.';
                }
                field("ABC Supplier Email"; Rec."ABC Supplier Email")
                {
                    ApplicationArea = All;
                    ToolTip = 'Specifies the email address of the supplier of this item.';
                }
                field("ABC Supplier Phone"; Rec."ABC Supplier Phone")
                {
                    ApplicationArea = All;
                    ToolTip = 'Specifies the phone number of the supplier of this item.';
                }
                field("ABC Portal Code"; Rec."ABC Portal Code")
                {
                    ApplicationArea = All;
                    ToolTip = 'Specifies the code for the supplier portal. It is hidden on the screen.';
                }
            }

            // The rich text editor must be the only field in its FastTab
            group(ABCNotesTab)
            {
                Caption = 'Notes';

                field(ABCNotesEditor; NotesText)
                {
                    ApplicationArea = All;
                    Caption = 'Notes';
                    ToolTip = 'Specifies notes about the item. You can use formatting, lists, links, tables and pictures.';
                    ExtendedDatatype = RichContent;
                    MultiLine = true;

                    trigger OnValidate()
                    begin
                        // 3. Pour the glass back into the tank, and save the tank
                        Rec.ABCSetNotes(NotesText);
                        Rec.Modify(true);
                    end;
                }
            }
        }
    }

    actions
    {
        addlast(processing)
        {
            action(ABCDownloadNotes)
            {
                ApplicationArea = All;
                Caption = 'Download Notes';
                Image = Export;
                ToolTip = 'Download the notes of this item as an HTML file.';

                trigger OnAction()
                var
                    StreamDemo: Codeunit "ABC Stream Demo";
                begin
                    StreamDemo.DownloadNotes(Rec);
                end;
            }
        }
    }

    // 1. Each time a record is shown, pour the tank into the glass
    trigger OnAfterGetCurrRecord()
    begin
        NotesText := Rec.ABCGetNotes();
    end;

    var
        NotesText: Text;
}
```

The rules for the rich text editor. If you miss one, it either doesn't compile or shows as a normal box:

- **`ExtendedDatatype = RichContent` and `MultiLine = true`.** You need both.
- **It must be alone in a FastTab.** That means a `group` directly under `content`, with nothing else in it. That's why the notes get their own `ABCNotesTab` group.
- **It goes on the page, not on the table field.** If you put `RichContent` on the table field, the compiler stops you.
- **The source is a `Text` variable** (`BigText` or a `Blob` work too, but I keep one way here: a `Text` variable, saved in a Blob field).
- **Not in a list.** It doesn't work inside a `repeater`.
- **The toolbar can't be changed.** Users get the full editor, pictures and tables included.

Why `OnAfterGetCurrRecord` and not `OnOpenPage`? Because the user can move to the next item with the arrows on the card. `OnOpenPage` runs once. `OnAfterGetCurrRecord` runs for every record that is shown, so the glass always has the right item's notes.

The last thing I wanted was to see what is really inside the tank. So the **Download Notes** action calls this procedure:

```al
    procedure DownloadNotes(var Item: Record Item)
    var
        InStr: InStream;
        FileName: Text;
    begin
        // 1. Bring the water up from the database
        Item.CalcFields("ABC Notes");
        if not Item."ABC Notes".HasValue() then
            Error(NoNotesErr, Item."No.");

        // 2. Fit the tap right on the Blob field and let it out.
        //    I only pass the stream on, so no encoding here.
        Item."ABC Notes".CreateInStream(InStr);
        FileName := NotesFileTok;
        DownloadFromStream(InStr, '', '', '', FileName);
    end;
```

No `TempBlob` this time. The notes are already in a tank, the Blob field, so I fit the tap right on it. That was a nice moment for me: **I only need a `TempBlob` when there is no tank yet.**

Open the downloaded file in a browser, and you see the notes with all their formatting. Open it in Notepad, and you see the HTML. That's exactly what is in the Blob field.

That also tells you something important: if you print `ABCGetNotes()` on a report, or send it in an API, you get **HTML tags**, not plain text. Plan for that when you use rich text notes outside the page.

---

## Errors you'll likely meet on the way

| What you see | What it usually means |
|---|---|
| *"InStream variable not initialized"* (or OutStream) | You used a tap or pipe that was never fitted. Call `CreateInStream` or `CreateOutStream` first. |
| The Blob field always looks empty | `CalcFields` is missing before you read it. |
| Notes are saved, then gone after closing the page | `ABCSetNotes` ran, but `Modify` didn't. The tank was filled in memory but not saved. |
| ₹ or other characters come back as `?` or strange characters | No encoding (MSDos), or a different encoding on each side. Use `TextEncoding::UTF8` on both. |
| Only the first line of the notes comes back | You read with `ReadText`. For one whole text, use the `Write` / `Read` pair. |
| A strange character at the end of a text file | You wrote with `Write` (it adds a zero byte). For files, use `WriteText`. |
| The second read gets nothing | The tap is empty (`EOS()` is `true`). Fit a new one with `CreateInStream`. |
| The rich text editor shows as a normal box | `MultiLine = true` is missing, or the field isn't alone in its FastTab. |
| AL0230 on a `URL`, `EMail` or `PhoneNo` field | The field isn't `Text` or `Code`. |
| The email or URL field isn't a link | The field is editable. The link shows in view mode. |

---

## Try the same steps yourself

The best way to get the same confidence is to take the same small steps.

1. Copy the codeunit, the table extension and the page extension into a sandbox extension.
2. Add a permission set, as every extension should have one:

```al
permissionset 50170 "ABC Stream Demo"
{
    Assignable = true;
    Caption = 'ABC Stream Demo';
    Permissions = codeunit "ABC Stream Demo" = X;
}
```

3. **Step 3 and 4 again:** call `TankDemo`. Then remove `TextEncoding::UTF8` from the `CreateOutStream` line and call it again. Watch the ₹ turn into `?` and the bytes drop from 13 to 11.
4. **Step 5:** open any item, write some notes in the **Notes** FastTab, close the card and open it again. The notes are still there.
5. **Step 6:** call `DownloadItemsAsCsv`, then `CountLinesInCsv` with the file you just downloaded. The first line you see is the header. Try `DownloadInvoiceAsPdf` on a posted invoice.
6. **Step 8:** fill the **Supplier Contact** fields, switch the card to view mode, and see the links and the dots.
7. **Step 9:** make a word bold, add a list, then choose **Download Notes** and open the file in a browser and in Notepad.

You can call the codeunit procedures from a page action or from any test page you use.

---

## What I want you to remember

- **Picture the tank first, then read the code.** TempBlob is a bucket in memory. A Blob field is a tank fixed to the record. The pipe and the tap work the same on both.
- **`OutStream` = out of my hands into the tank, I write. `InStream` = out of the tank into my hands, I read.**
- **Use the pairs:** `WriteText` with `ReadText` for line by line, `Write` with `Read` for one whole text.
- **Same encoding on both sides.** `TextEncoding::UTF8` whenever you write or read text yourself. No encoding when you only pass the stream on.
- **`CalcFields` before reading a Blob field, `Modify` after writing one.**
- **`ExtendedDatatype` gives a field a job:** a link, a hidden value, a scanner, or a rich text editor.
- **Rich text is HTML in a Blob field**, shown through a `Text` variable (the glass), alone in its FastTab, with `MultiLine = true`.

For me, the code stopped being scary the day I pictured the tank, the pipe and the tap. I stopped copying stream code and started writing it. I hope taking the same steps does the same for you.

---

### Sources

- [Codeunit "Temp Blob"](https://learn.microsoft.com/dynamics365/business-central/application/system-application/codeunit/system.utilities.temp-blob)
- [Using streams in Business Central](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-streams-overview)
- [Write, WriteText, Read and ReadText behavior for line endings and zero terminators](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-write-read-methods-line-break-behavior)
- [File handling and text encoding](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-file-handling-and-text-encoding)
- [Blob.CreateOutStream method](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/methods-auto/blob/blob-createoutstream-method)
- [File.UploadIntoStream(Text, var InStream) method](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/methods-auto/file/file-uploadintostream-string-instream-method)
- [File.DownloadFromStream method](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/methods-auto/file/file-downloadfromstream-method)
- [ExtendedDatatype property](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/properties/devenv-extendeddatatype-property)
- [Rich Text and content controls](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-richtext-content-controls)
- [MultiLine property](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/properties/devenv-multiline-property)
- [MaskType property](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/properties/devenv-masktype-property)
- [Compiler error AL0230](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/diagnostics/diagnostic-al230)
