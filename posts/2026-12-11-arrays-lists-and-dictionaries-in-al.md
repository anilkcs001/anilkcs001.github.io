---
title: Arrays, Lists and Dictionaries in AL, explained simply with real Business Central examples
date: 2026-12-11
type: concept
tags: AL, Arrays, List, Dictionary, Basics, Business Central
summary: I first understood arrays by opening the Budget matrix page and asking "how does this page show months as columns?". Here's that story, and then arrays, lists and dictionaries explained simply, with real Business Central examples, the traps, and when to use a temporary table instead.
---

## How I learned this

I didn't learn arrays from a tutorial. I learned them from a page that confused me.

I was working on budgets and opened the **Budget** page in Business Central. G/L accounts going down, and **months going across**: January, February, March... Click **Next Set**, and the columns move to the next months.

I looked at it and thought: **how is this page built?**

A normal list page has fixed fields, and each column is one field in a table. But here the columns are months, and they change when I change the period. There's no table with a field called "January".

So I opened the code of the matrix page. Simplified, I found something like this:

```al
var
    MatrixColumnCaptions: array[12] of Text[1024];   // the column headings
    MatrixCellData: array[12] of Decimal;            // the amounts in the cells
```

And the columns on the page were not table fields. They were these array boxes:

```al
field(Field1; MatrixCellData[1])
{
    CaptionClass = '3,' + MatrixColumnCaptions[1];
}
field(Field2; MatrixCellData[2])
{
    CaptionClass = '3,' + MatrixColumnCaptions[2];
}
// ... and so on
```

*(Simplified. Open the matrix page in your BC version to see the exact names and number of columns.)*

That's when it clicked. In AL you must define every field on a page when you write it. You can't add a 13th column while the page is running. So Microsoft made a **fixed set of columns** with an **array behind them**. When you open the page or click **Next Set**, the code just refills the boxes: period names into the captions array, budget amounts into the data array. The columns never change. Only what's inside the boxes changes.

After that, I wanted to know what else AL gives us for keeping values in memory. That's how I got to lists and dictionaries. Let me explain all three the way I understand them now.

---

## The three pictures to remember

Before any code, remember these three things from daily life:

| AL type | Real-life picture | One line |
|---|---|---|
| **Array** | An **egg tray** with 12 slots | Fixed number of boxes, you reach a box by its number |
| **List** | A **shopping list** | Add or remove items any time, the order stays |
| **Dictionary** | Your **phone contacts** | Search by the name (key) to get the number (value) |

If you understand these three pictures, you already understand 80% of this post.

---

## 1. Array: the egg tray

An egg tray has a **fixed** number of slots. A 12-egg tray always has 12 slots. You can't make it 13. Each slot has a number: slot 1, slot 2 and so on.

An array is the same. You decide the size when you declare it, and you reach each box by its number.

### Declare and use

```al
var
    MonthTotals: array[12] of Decimal;
begin
    MonthTotals[1] := 5000;   // January
    MonthTotals[2] := 7500;   // February
    Message('February sales: %1', MonthTotals[2]);
end;
```

Three things to note:

- **The index starts at 1**, not 0. `MonthTotals[1]` is the first box. `MonthTotals[0]` gives an error.
- The size is **fixed**. `MonthTotals[13]` gives an error.
- `ArrayLen(MonthTotals)` tells you the size (12). `Clear(MonthTotals)` empties all the boxes in one go.

### Real example: sales per month

Finance asks: "Show me sales for each month of this year." Twelve months, always twelve. That's an egg tray, just like the Budget page.

```al
procedure ShowMonthlySales(Year: Integer)
var
    CustLedgerEntry: Record "Cust. Ledger Entry";
    MonthTotals: array[12] of Decimal;
    Month: Integer;
    Builder: TextBuilder;
begin
    CustLedgerEntry.SetRange("Posting Date", DMY2Date(1, 1, Year), DMY2Date(31, 12, Year));
    CustLedgerEntry.SetLoadFields("Posting Date", "Sales (LCY)");
    if CustLedgerEntry.FindSet() then
        repeat
            Month := Date2DMY(CustLedgerEntry."Posting Date", 2);   // 1 to 12
            MonthTotals[Month] += CustLedgerEntry."Sales (LCY)";
        until CustLedgerEntry.Next() = 0;

    for Month := 1 to 12 do
        Builder.AppendLine(StrSubstNo('Month %1: %2', Month, MonthTotals[Month]));

    Message(Builder.ToText());
end;
```

See the trick: the **month number is the box number**. No `if Month = 1 then Jan += ...` twelve times. One line does it.

### Where BC itself uses arrays

Once you know what to look for, you see arrays everywhere:

- **Matrix pages** like Budget: fixed columns, with arrays for the captions and the amounts behind them.
- **Shortcut dimensions:** `ShortcutDimCode: array[8] of Code[20]`. That's why BC has exactly 8 shortcut dimension columns on journals and documents.
- **Addresses:** the **Format Address** codeunit fills `AddrArray: array[8] of Text[100]`, one line of the address in each box. That's what prints the address on your invoice reports.

### Multi-dimension arrays

An array can have rows and columns, like an Excel sheet:

```al
var
    SalesGrid: array[4, 12] of Decimal;   // 4 regions × 12 months
begin
    SalesGrid[2, 3] := 10000;   // region 2, March
end;
```

**Use an array when** the number of boxes is fixed and known: 12 months, 7 weekdays, 8 dimensions, 8 address lines.

---

## 2. List: the shopping list

A shopping list has no fixed size. You add "milk", then "bread", then remove "milk" because someone already bought it. The order you wrote them stays.

A `List` is exactly that.

### Declare and use

```al
var
    Fruits: List of [Text];
    Fruit: Text;
begin
    Fruits.Add('Apple');
    Fruits.Add('Mango');
    Fruits.Add('Banana');

    Message('Count: %1', Fruits.Count());        // 3
    Message('First: %1', Fruits.Get(1));         // Apple (index starts at 1 here also)

    if Fruits.Contains('Mango') then
        Fruits.Remove('Mango');

    foreach Fruit in Fruits do
        Message(Fruit);
end;
```

The methods you'll use most:

| Method | What it does |
|---|---|
| `Add(value)` | Adds at the end |
| `Get(index)` | Reads the value at that position |
| `Set(index, value)` | Replaces the value at that position |
| `Insert(index, value)` | Adds in the middle |
| `Contains(value)` | Is it in the list? |
| `IndexOf(value)` | Which position? 0 if not found |
| `Remove(value)` / `RemoveAt(index)` | Removes by value / by position |
| `Count()` | How many items |

And `foreach` walks through every item, in order. No `repeat ... until`, no counter.

### Real example: show all errors at once

You've seen this pain. A user clicks **Validate**, gets one error, fixes it, clicks again, gets the next error, fixes it, clicks again... Five clicks for five errors. Users hate it.

With a list, we collect all errors first and show them together:

```al
procedure CheckCustomer(Customer: Record Customer)
var
    Errors: List of [Text];
    ErrorText: Text;
    Builder: TextBuilder;
begin
    if Customer."Gen. Bus. Posting Group" = '' then
        Errors.Add('Gen. Bus. Posting Group is missing.');
    if Customer."Customer Posting Group" = '' then
        Errors.Add('Customer Posting Group is missing.');
    if Customer."Payment Terms Code" = '' then
        Errors.Add('Payment Terms Code is missing.');

    if Errors.Count() = 0 then
        exit;

    Builder.AppendLine(StrSubstNo('Customer %1 has %2 problem(s):', Customer."No.", Errors.Count()));
    foreach ErrorText in Errors do
        Builder.AppendLine('- ' + ErrorText);

    Error('%1', Builder.ToText());
end;
```

One click, all the problems. The user fixes everything in one go.

> **Why `Error('%1', ...)` and not `Error(Builder.ToText())`?** `Error` treats its first text as a format string. If an error message contains a `%` sign, it gets messed up. Passing the text as `%1` is safe.

### Real example: unique values

Need the list of all different vendors on a set of purchase lines, without duplicates?

```al
if not VendorNos.Contains(PurchaseLine."Buy-from Vendor No.") then
    VendorNos.Add(PurchaseLine."Buy-from Vendor No.");
```

**Use a list when** you don't know how many items will come, and you only need to keep them in order and loop over them.

---

## 3. Dictionary: your phone contacts

In your phone, you don't scroll through 500 numbers to find your friend. You type the **name** and the phone gives you the **number**. The name is unique. You can't save two contacts with exactly the same name.

A `Dictionary` is the same: a **key** (the name) and a **value** (the number). You search by key, and it's very fast.

### Declare and use

```al
var
    StateCodes: Dictionary of [Text, Code[2]];
    StateCode: Code[2];
begin
    StateCodes.Add('Tamil Nadu', '33');
    StateCodes.Add('Karnataka', '29');
    StateCodes.Add('Telangana', '36');

    if StateCodes.Get('Karnataka', StateCode) then
        Message('Karnataka GST state code: %1', StateCode);   // 29
end;
```

The methods you'll use most:

| Method | What it does |
|---|---|
| `Add(key, value)` | Adds a new pair. **Error** if the key already exists |
| `Set(key, value)` | Adds, or replaces if the key exists. No error |
| `Get(key)` | Returns the value. **Error** if the key isn't there |
| `Get(key, var value)` | Returns `true`/`false`, and fills `value` if found. Safe |
| `ContainsKey(key)` | Is this key there? |
| `Remove(key)` | Deletes that pair |
| `Keys()` / `Values()` | Gives you a **List** of all keys / all values |
| `Count()` | How many pairs |

### Real example: total sales per customer (a "group by")

Finance asks: "Total invoiced amount per customer." In SQL you'd write `GROUP BY`. In AL, a dictionary does it in memory:

```al
procedure ShowSalesPerCustomer()
var
    CustLedgerEntry: Record "Cust. Ledger Entry";
    SalesByCustomer: Dictionary of [Code[20], Decimal];
    CustomerNo: Code[20];
    Total: Decimal;
    Builder: TextBuilder;
begin
    CustLedgerEntry.SetRange("Document Type", CustLedgerEntry."Document Type"::Invoice);
    CustLedgerEntry.SetLoadFields("Customer No.", "Sales (LCY)");
    if CustLedgerEntry.FindSet() then
        repeat
            if SalesByCustomer.Get(CustLedgerEntry."Customer No.", Total) then
                SalesByCustomer.Set(CustLedgerEntry."Customer No.", Total + CustLedgerEntry."Sales (LCY)")
            else
                SalesByCustomer.Add(CustLedgerEntry."Customer No.", CustLedgerEntry."Sales (LCY)");
        until CustLedgerEntry.Next() = 0;

    foreach CustomerNo in SalesByCustomer.Keys() do
        Builder.AppendLine(StrSubstNo('%1: %2', CustomerNo, SalesByCustomer.Get(CustomerNo)));

    Message(Builder.ToText());
end;
```

Read the loop slowly:

- **Customer already in the dictionary?** Take the old total, add this entry, put it back with `Set`.
- **First time we see this customer?** `Add` a new pair.

At the end, `Keys()` gives a list of all customers, and we print each one's total.

Compare it with the month example. It's the **same idea**. In the array, the month number was the box. Here, the customer number is the box. That's the difference: an array's box is always a number 1 to N, a dictionary's box can be any key.

> For a small or medium report, this is perfect. For very large data, a **Query** object with `Sum` is better, because SQL does the adding, not AL.

### Real example: a cache to stop the N+1 problem

In my [N+1 post](#/post/2026-10-19-n-plus-1-query-in-al) we saw how reading the Item table inside a loop for every line makes a report slow. If 1,000 lines have only 20 different items, why read the Item table 1,000 times?

A dictionary remembers what we already read:

```al
local procedure GetItemDescription(ItemNo: Code[20]): Text
var
    Item: Record Item;
    Description: Text;
begin
    if ItemDescriptions.Get(ItemNo, Description) then
        exit(Description);                 // already known, no database call

    Item.SetLoadFields(Description);
    if Item.Get(ItemNo) then
        Description := Item.Description;

    ItemDescriptions.Add(ItemNo, Description);   // remember for next time
    exit(Description);
end;
```

`ItemDescriptions` is a global `Dictionary of [Code[20], Text]` in the codeunit or report. Now 1,000 lines with 20 items means **20** database reads, not 1,000.

### Where BC itself uses dictionaries

**Telemetry.** When you send a custom event to Application Insights, the extra details go in a dictionary:

```al
var
    CustomDimensions: Dictionary of [Text, Text];
begin
    CustomDimensions.Add('DocumentNo', SalesHeader."No.");
    CustomDimensions.Add('CustomerNo', SalesHeader."Sell-to Customer No.");
    Session.LogMessage('AK0001', 'Sales order released', Verbosity::Normal,
        DataClassification::SystemMetadata, TelemetryScope::ExtensionPublisher, CustomDimensions);
end;
```

Each key becomes a column you can filter on in KQL.

**Use a dictionary when** you need to **find something by a key** quickly: totals per customer, a cache, a mapping from one code to another.

---

## 4. Three traps to watch out for

### Trap 1: Lists and dictionaries are "shared", not copied

```al
var
    ListA: List of [Text];
    ListB: List of [Text];
begin
    ListA.Add('One');
    ListB := ListA;        // you think this makes a copy
    ListB.Add('Two');
    Message('%1', ListA.Count());   // 2, not 1!
end;
```

`List` and `Dictionary` are **reference types**. `ListB := ListA` doesn't copy the shopping list. It gives a second person the **same piece of paper**. Whatever one writes, the other sees.

The same happens when you pass a list to a procedure, **even without `var`**. If the procedure adds to it, the caller sees the change.

If you really need a separate copy:

```al
ListB.AddRange(ListA);   // ListB is a new list with the same items
```

### Trap 2: `Add` on an existing key

```al
Totals.Add('C0001', 100);
Totals.Add('C0001', 200);   // error: the key already exists
```

If the key may already be there, use `Set`, or check with `ContainsKey` first.

### Trap 3: `Get` without checking

```al
Value := Totals.Get('C9999');   // error if C9999 isn't there
```

Use the safe version: `if Totals.Get('C9999', Value) then ...`. The same with `List.Get(index)`: an index bigger than `Count()` gives an error.

---

## 5. What can you put inside?

Lists and dictionaries hold **simple types**: `Text`, `Code`, `Integer`, `Decimal`, `Date`, `Boolean`, `Guid` and so on. A dictionary's **value** can even be another list, for example `Dictionary of [Code[20], List of [Text]]` (all document numbers per customer).

You **can't** make a `List of [Record Customer]`. When you need to keep whole records in memory, that's the job of a **temporary table**.

---

## 6. Which one should I use?

| I need to... | Use |
|---|---|
| Keep a fixed number of values (12 months, 8 dimensions) | **Array** |
| Keep a growing collection and loop over it in order | **List** |
| Find a value quickly by a key, or total by a key | **Dictionary** |
| Keep full records with many fields, sort, filter, or show them on a page | **Temporary table** |
| Total huge amounts of data | **Query** object (let SQL do it) |

A simple way to decide: ask yourself **"How will I find the value later?"**

- By a **position number** that never changes → array
- I'll just **loop over all of them** → list
- By a **key**, like a customer number → dictionary
- I need **filters, sorting or a page** → temporary table

---

## What I want you to remember

- **Array = egg tray.** Fixed size, index starts at **1**. Matrix pages like Budget are built this way.
- **List = shopping list.** Grows and shrinks, keeps order, easy `foreach`.
- **Dictionary = phone contacts.** Unique key → value, very fast lookup.
- **Lists and dictionaries are shared, not copied.** Use `AddRange` for a real copy.
- `Add` fails on an existing key. `Set` doesn't. Use `Get(key, var value)` to read safely.
- Need whole records, filters or a page? Use a **temporary table**.

And one tip from how I learned this: when a Business Central page makes you think "how did they build this?", open the code. It's the best teacher.

*If you have a favourite use of dictionaries or lists in your BC code, tell me in the comments.*

---

### Sources

- [List data type, Microsoft Learn](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/methods-auto/list/list-data-type)
- [Dictionary data type, Microsoft Learn](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/methods-auto/dictionary/dictionary-data-type)
- [Array data type, Microsoft Learn](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/methods-auto/array/array-data-type)
- [Creating custom telemetry events (LogMessage), Microsoft Learn](https://learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/devenv-instrument-application-for-telemetry)
- Business Central base application: the **Budget** page and its matrix subpage, and the **Format Address** codeunit
