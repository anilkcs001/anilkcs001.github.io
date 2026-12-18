---
title: "E-invoice in Business Central: how I finally understood it, from the basics to the code"
date: 2026-12-16
type: functional
tags: E-Invoice, GST, India, Business Central, Functional, Finance Basics
summary: The first time I heard "e-invoice", I thought it means emailing the invoice PDF. This is how I learned what it really is, step by step: the stamp, IRN and QR, the JSON, how Business Central does it, the two codeunits behind it, and how the e-way bill fits in.
---

The first time someone told me "we have to do e-invoicing for this client", I thought: OK, easy. We email the invoice PDF to the customer.

I was completely wrong.

On that project the client used **ClearTax** for e-invoicing, and I had to handle it in Business Central. In every call people were saying IRN, IRP, Ack No., GSP, signed QR... and I was just nodding. Honestly, I didn't understand half of it.

So one weekend I sat and learned it from zero, like a layman. This post is that, in the same order I understood it.

---

## Lesson 1: It started making sense when I thought of a stamp

I started with the most basic question: **why** does the government even need this?

When a business sells to another business, it gives a bill, an **invoice**. Earlier, every company made invoices in its own software, and the government saw them only later, in the GST returns.

So some people made **fake invoices**. No goods moved, no service was given, but a bill was created, and the buyer claimed GST credit on it. The government couldn't easily tell which bills were real.

So the rule became: **before you give a B2B invoice to your customer, show it to the government first.** The government checks it and puts its own **stamp** on it. Only a stamped invoice is valid.

What made it click for me was a **train ticket**. I can write "Chennai to Delhi" on a paper. That's not a ticket. It becomes a ticket only when the railway system issues it with a **PNR number**.

An e-invoice is the same. My invoice becomes valid only when the government gives it a number.

![The same invoice before and after: without IRN and QR it is not valid; after the IRP stamps it with IRN, Ack No., Ack Date and a QR code, it is a valid e-invoice](images/e-invoice/2-stamp.svg)

Once I had this picture, I stopped thinking "e-invoice is a file" and started thinking "**e-invoice is a stamp on my invoice**".

---

## Lesson 2: Then all those words became easy

After the stamp idea, the words people kept saying in calls suddenly made sense:

| Word | How I understand it |
|---|---|
| **IRP** (Invoice Registration Portal) | The government website that checks and stamps the invoice |
| **IRN** (Invoice Reference Number) | The 64-character number the IRP gives. The invoice's **ID card**, like a PNR |
| **Ack No. and Ack Date** | Proof that the IRP received it, and when |
| **Signed QR code** | The square barcode printed on the invoice. Anyone can scan it and check it's real |
| **GSP** (GST Suvidha Provider) | A licensed middleman, like ClearTax. Our software talks to the GSP, the GSP talks to the IRP |
| **GSTIN** | The 15-character GST number. Both seller's and buyer's go into the e-invoice |

The GSTIN also confused me at first, until someone showed me how it's built. Take `27AAPFU0939F1ZV`:

| Part | Meaning |
|---|---|
| `27` | State code (27 = Maharashtra, 33 = Tamil Nadu, 29 = Karnataka) |
| `AAPFU0939F` | The business's PAN |
| `1` | Registration number for that PAN in that state |
| `Z` | Default letter |
| `V` | Check digit, to catch typing mistakes |

So the PAN sits inside the GSTIN. That's why one company can have many GSTINs, one per state.

And who must do e-invoicing? Businesses above the turnover limit the government sets, for **B2B invoices, credit notes, debit notes and exports**. The limit keeps coming down, so I always check the current figure on the e-invoice portal instead of remembering a number.

---

## Lesson 3: I opened the JSON, and it was just my invoice

The next word I kept hearing was "**payload**". The JSON that goes to the IRP.

I expected something complicated. When I finally opened one, I laughed. It's just my invoice, written in a fixed format. Here is a simplified one: a sale from Maharashtra to Karnataka.

```json
{
  "Version": "1.1",
  "TranDtls": {
    "TaxSch": "GST",
    "SupTyp": "B2B",
    "RegRev": "N"
  },
  "DocDtls": {
    "Typ": "INV",
    "No": "SI-1001",
    "Dt": "17/12/2026"
  },
  "SellerDtls": {
    "Gstin": "27AAPFU0939F1ZV",
    "LglNm": "ABC Pvt Ltd",
    "Addr1": "12 MG Road",
    "Loc": "Mumbai",
    "Pin": 400001,
    "Stcd": "27"
  },
  "BuyerDtls": {
    "Gstin": "29AABCT1332L1ZT",
    "LglNm": "XYZ Traders",
    "Pos": "29",
    "Addr1": "45 Brigade Road",
    "Loc": "Bengaluru",
    "Pin": 560001,
    "Stcd": "29"
  },
  "ItemList": [
    {
      "SlNo": "1",
      "PrdDesc": "Steel Pipe",
      "IsServc": "N",
      "HsnCd": "73063090",
      "Qty": 10,
      "Unit": "NOS",
      "UnitPrice": 1000,
      "TotAmt": 10000,
      "AssAmt": 10000,
      "GstRt": 18,
      "IgstAmt": 1800,
      "CgstAmt": 0,
      "SgstAmt": 0,
      "TotItemVal": 11800
    }
  ],
  "ValDtls": {
    "AssVal": 10000,
    "IgstVal": 1800,
    "CgstVal": 0,
    "SgstVal": 0,
    "TotInvVal": 11800
  }
}
```

The field names look scary. But I started reading it like a bill, block by block:

![The e-invoice JSON blocks mapped to parts of an invoice: TranDtls type of sale, DocDtls header, SellerDtls our company, BuyerDtls the customer, ItemList the lines, ValDtls the totals, EwbDtls optional truck details](images/e-invoice/3-payload-anatomy.svg)

| Block | What it is |
|---|---|
| **TranDtls** | What kind of sale: B2B, export, reverse charge or not |
| **DocDtls** | Invoice type (INV, CRN for credit note, DBN for debit note), number and date |
| **SellerDtls** | Our company: GSTIN, name, address, state |
| **BuyerDtls** | The customer, plus **Pos**: place of supply |
| **ItemList** | Each line: item, **HSN code**, qty, price, GST rate and tax |
| **ValDtls** | The totals |

One small thing I noticed: the seller is in state 27 and the buyer in 29. Different states, so the tax is **IGST**. In the same state, it would be **CGST + SGST**. Same GST rule we already know, just written in JSON.

And this is what comes back from the IRP. The stamp:

```json
{
  "AckNo": 112010012345678,
  "AckDt": "2026-12-17 22:50:00",
  "Irn": "a5c12dca80e743321740b0...(64 characters)",
  "SignedInvoice": "eyJhbGciOiJSUzI1NiIs...",
  "SignedQRCode": "eyJhbGciOiJSUzI1NiIs...",
  "Status": "ACT"
}
```

**Irn**, **AckNo**, **AckDt** and **SignedQRCode**. That's all we need to save on our invoice.

---

## Lesson 4: How Business Central does it

Then I went into Business Central to see how it actually happens. The India localization already has e-invoicing built in. This is the whole flow in one picture:

![E-invoice flow: Business Central posts the invoice and generates JSON, the GSP sends it to the IRP, the IRP checks it and returns IRN, Ack No., Ack Date and signed QR, Business Central imports the response and prints the QR. If rejected, fix master data and generate again](images/e-invoice/1-flow.svg)

Step by step:

1. **Post the sales invoice**, as usual.
2. **Generate E-Invoice.** On the Posted Sales Invoice, run **Generate E-Invoice**. BC writes the invoice as JSON.
   - If you want it automatic, turn on **Generate E-Inv. on Sales Post** in **General Ledger Setup**, on the Tax Information tab.
3. **Send it to the IRP**, on the portal or through the GSP.
4. **Import E-Invoice Response.** BC reads the response file and fills **IRN Hash, Acknowledgement No., Acknowledgement Date** and **QR Code** on the posted invoice. It accepts the file only if the IRN matches.
5. **Print** the invoice. The QR code now comes on it.

**Credit memos** work the same way, from Posted Sales Credit Memos.

Here is the part that surprised me: **standard BC doesn't talk to the IRP at all.** It only creates the file (step 2) and reads the response back (step 4). Somebody has to upload and download in between.

That's why companies use a **GSP connector**: an app, or a custom extension, that calls the GSP's API when the invoice is posted and saves the IRN and QR automatically. That's what ClearTax was doing on my project. Post the invoice, and the IRN and QR come back on their own.

---

## Lesson 5: I pressed F12 and found the two codeunits

As a developer, "BC writes the JSON" was not enough for me. **Who** writes it? Which code?

The India GST app is open source, so I went and read it. Two codeunits do the whole job:

![Inside Business Central: codeunit 18146 e-Invoice Management runs codeunit 18147 e-Invoice Json Handler, whose Read procedures each build one JSON block, then ExportAsJson downloads the file and GetEInvoiceResponse imports the IRN, Ack and QR](images/e-invoice/5-codeunits.svg)

### Codeunit 18146 "e-Invoice Management": the one who starts it

- It listens to **Sales-Post**, the `OnAfterPostSalesDoc` event.
- After an invoice or credit memo is posted, it checks two things: is **Generate E-Inv. on Sales Post** ticked, and is the customer **registered**? If yes, it runs the JSON handler.
- It has a procedure `GenerateIRN`, and this one really surprised me. It takes **our location's GSTIN + financial year + INV/CRN/DBN + document number**, and makes a **SHA-256 hash** of it. That's the **IRN Hash** on the posted invoice.

So the IRN is not some random number from the government. It's a hash of these values. The IRP makes it the same way, and that's how BC can check the IRN when we import the response.

### Codeunit 18147 "e-Invoice Json Handler": the one who writes it

Its `OnRun` builds the JSON **one block at a time**, exactly in the order I saw in Lesson 3:

| Procedure | Builds |
|---|---|
| `ReadTransactionDetails` | `TranDtls` |
| `ReadDocumentHeaderDetails` | `DocDtls` |
| `ReadDocumentSellerDetails` | `SellerDtls` |
| `ReadDocumentBuyerDetails` | `BuyerDtls` |
| `ReadDocumentShippingDetails` | `ShipDtls` (when there's a ship-to address) |
| `ReadDocumentItemList` | `ItemList` |
| `ReadDocumentTotalDetails` | `ValDtls` |
| `ReadEwbDtls` | `EwbDtls` |
| `ReadExportDetails` | `ExpDtls` (for exports) |

Then `ExportAsJson` puts it inside a JSON array and downloads it as `<Document No.>.json`.

And when we choose **Import E-Invoice Response**, `GetEInvoiceResponse` in the same codeunit reads **Irn, AckNo, AckDt** and **SignedQRCode**, saves them, and turns the QR text into a **QR image**.

For **Service** documents, the same job is done by **18161 "e-Invoice Management for Ser."** and **18160 "e-Invoice Json Handler for Ser"**.

### Where we can plug in

The JSON handler publishes events, so we don't have to copy anything:

- `OnBeforeExportAsJson`: we get the finished JSON. Set `IsHandled` and **send it to the GSP's API** instead of downloading a file. This is the natural place for a connector.
- `OnBeforeWriteItem` and `OnAfterWriteItem`: change or add fields on each item line.
- `OnBeforeReadEwbDtls` and `OnAfterGetLRNoAndLrDate`: fill e-way bill and transport details our own way.

Two things I noticed only because I read the code:

- The automatic generation runs only when `GuiAllowed` is true. So if invoices are posted from a **job queue** or an **API**, the JSON is **not** created on posting. Someone has to run Generate E-Invoice later, or the connector has to handle it.
- **Unregistered** customers are skipped, because e-invoice is only for B2B.

---

## Lesson 6: Cancelling is not like reopening a document

In my head, if something is wrong, I reopen it and fix it. E-invoice doesn't work like that.

You can cancel an IRN on the IRP, but only **within 24 hours**. In BC, I enter the **E-Inv. Cancelled Date** and **Cancel Reason**, then run **Cancel E-Invoice**.

After 24 hours, no cancel. You issue a **credit note**, and that credit note needs its own e-invoice.

---

## Lesson 7: E-invoice and e-way bill are not the same thing

For many days I was mixing these two. What finally separated them in my head:

- **E-invoice** is about the **bill**. It proves the sale is real.
- **E-way bill** is about the **truck**. It's a travel permit for goods on the road.

The e-invoice is the bill's **ID card**. The e-way bill is the truck's **travel pass**.

![E-invoice is the bill's ID card and e-way bill is the truck's travel pass, with the main differences and how EwbDtls connects them](images/e-invoice/4-einvoice-vs-ewaybill.svg)

| | E-Invoice | E-Way Bill |
|---|---|---|
| Purpose | Validates the invoice | Tracks goods moving by road |
| Services? | Yes | No, goods only |
| Needs vehicle details? | No | Yes: vehicle, transporter, distance |
| Without a sale? | No | Yes, for example stock transfer between our own branches |
| You get | IRN, Ack No., QR | E-Way Bill No. |

The nice part: we don't have to do them separately. We add an **EwbDtls** block in the same e-invoice JSON, and the e-way bill is created along with the IRN:

```json
"EwbDtls": {
  "TransId": "29AACCT1234F1Z5",
  "TransName": "Fast Movers Logistics",
  "TransMode": "1",
  "Distance": 980,
  "TransDocNo": "LR-5521",
  "TransDocDt": "17/12/2026",
  "VehNo": "MH12AB1234",
  "VehType": "R"
}
```

| Field | Meaning |
|---|---|
| **TransId / TransName** | Transporter's GSTIN or ID, and name |
| **TransMode** | 1 = road, 2 = rail, 3 = air, 4 = ship |
| **Distance** | Distance in km |
| **TransDocNo / TransDocDt** | Lorry receipt (LR) number and date |
| **VehNo** | Truck number |
| **VehType** | R = regular, O = over-dimensional cargo |

### The full combined payload

This is the complete JSON with both together. Same invoice as Lesson 3, only the **EwbDtls** block is added at the end:

```json
{
  "Version": "1.1",
  "TranDtls": {
    "TaxSch": "GST",
    "SupTyp": "B2B",
    "RegRev": "N"
  },
  "DocDtls": {
    "Typ": "INV",
    "No": "SI-1001",
    "Dt": "17/12/2026"
  },
  "SellerDtls": {
    "Gstin": "27AAPFU0939F1ZV",
    "LglNm": "ABC Pvt Ltd",
    "Addr1": "12 MG Road",
    "Loc": "Mumbai",
    "Pin": 400001,
    "Stcd": "27"
  },
  "BuyerDtls": {
    "Gstin": "29AABCT1332L1ZT",
    "LglNm": "XYZ Traders",
    "Pos": "29",
    "Addr1": "45 Brigade Road",
    "Loc": "Bengaluru",
    "Pin": 560001,
    "Stcd": "29"
  },
  "ItemList": [
    {
      "SlNo": "1",
      "PrdDesc": "Steel Pipe",
      "IsServc": "N",
      "HsnCd": "73063090",
      "Qty": 10,
      "Unit": "NOS",
      "UnitPrice": 1000,
      "TotAmt": 10000,
      "AssAmt": 10000,
      "GstRt": 18,
      "IgstAmt": 1800,
      "CgstAmt": 0,
      "SgstAmt": 0,
      "TotItemVal": 11800
    }
  ],
  "ValDtls": {
    "AssVal": 10000,
    "IgstVal": 1800,
    "CgstVal": 0,
    "SgstVal": 0,
    "TotInvVal": 11800
  },
  "EwbDtls": {
    "TransId": "29AACCT1234F1Z5",
    "TransName": "Fast Movers Logistics",
    "TransMode": "1",
    "Distance": 980,
    "TransDocNo": "LR-5521",
    "TransDocDt": "17/12/2026",
    "VehNo": "MH12AB1234",
    "VehType": "R"
  }
}
```

And the response now has the e-way bill details along with the IRN:

```json
{
  "AckNo": 112010012345678,
  "AckDt": "2026-12-17 22:50:00",
  "Irn": "a5c12dca80e743321740b0...(64 characters)",
  "SignedInvoice": "eyJhbGciOiJSUzI1NiIs...",
  "SignedQRCode": "eyJhbGciOiJSUzI1NiIs...",
  "Status": "ACT",
  "EwbNo": 331001234567,
  "EwbDt": "2026-12-17 22:50:00",
  "EwbValidTill": "2026-12-22 23:59:00"
}
```

The last three lines are new: the **e-way bill number**, its **date**, and **valid till**. The trip is 980 km, so it's valid for about 5 days (roughly 1 day for every 200 km).

And if only the **truck changes** on the way, we don't make a new e-way bill. We update its **Part-B** (vehicle details) on the e-way bill portal.

---

## Lesson 8: Most errors are not technical

When I looked at the kind of errors the IRP sends back, most of them were not code problems. They were **master data**:

- Wrong or blank **GSTIN** on the customer or the location
- **HSN code** too short or invalid on the item
- **PIN code or state code** that doesn't match
- **Totals don't match** the line amounts (rounding)
- **Duplicate IRN**: the same invoice number was already registered
- **Expired token** when calling a GSP API: log in again and retry
- In BC: JSON not generated because **GST Registration No.** is blank on the Location or Customer, or **IRN Hash mismatch** because the wrong response file was picked

The simple rule I follow now:

- **Master data wrong?** Fix the card (customer, item, location), then generate again.
- **Amounts or lines wrong?** A posted invoice can't be edited. Cancel within 24 hours, or issue a credit note, then post a new invoice.

---

## What I want you to remember

- E-invoice doesn't mean emailing a PDF. It means **getting the invoice stamped** by the government before it's valid.
- The stamp is the **IRN** (the ID card), the **Ack No. and date**, and the **signed QR code**.
- The JSON is **just your invoice**. Read it like a bill: seller, buyer, lines, totals.
- Business Central **generates the JSON** and **imports the response**. A **GSP connector** makes it automatic.
- Codeunit **18146 e-Invoice Management** starts it, and **18147 e-Invoice Json Handler** writes it. Use **OnBeforeExportAsJson** to send it to a GSP.
- The **IRN is a SHA-256 hash** of GSTIN, financial year, document type and number.
- Cancel only **within 24 hours**. After that, credit note.
- **E-invoice = the bill's ID card. E-way bill = the truck's travel pass.** One JSON can create both.
- Most errors are **master data**. Check the customer, item and location cards first.

My tip again: when you don't understand something in BC, don't stop at the page. Open the code. That's where e-invoice really made sense to me.

*GST rules and limits keep changing. Always check the current turnover limit, time windows and error codes on the official e-invoice portal, or with your CA.*

---

### Sources

- [GST e-invoice, Business Central India, Microsoft Learn](https://learn.microsoft.com/dynamics365/business-central/localfunctionality/india/gst-e-invoice)
- [Codeunit 18146 "e-Invoice Management", India GST source on GitHub](https://github.com/microsoft/ALAppExtensions/blob/main/Apps/IN/INGST/app/GSTSales/src/Codeunit/eInvoiceManagement.Codeunit.al)
- [Codeunit 18147 "e-Invoice Json Handler", India GST source on GitHub](https://github.com/microsoft/ALAppExtensions/blob/main/Apps/IN/INGST/app/GSTSales/src/Codeunit/eInvoiceJsonHandler.Codeunit.al)
- e-Invoice system portal (NIC): einvoice1.gst.gov.in
- e-Way Bill system portal: ewaybillgst.gov.in
