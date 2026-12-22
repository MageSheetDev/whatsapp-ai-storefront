---
title: "Google Sheets Invoice PDFs in Apps Script: The Empty Cell That Printed $0.00"
seoTitle: "Google Sheets Invoice PDFs: The Empty Cell That Said $0.00"
seoDescription: "An Apps Script PDF generator printed $0.00 for an empty total and left the header placeholder unfilled, with no error. Tested fix in three blocks."
datePublished: 2026-12-22T17:44:19.099Z
cuid: cmxyztwp5000002p11m3k6mva
slug: google-sheets-invoice-pdfs-in-apps-script-the-empty-cell-that-printed-0-00
canonical: https://magesheet.com/blog/google-sheets-pdf-generator-apps-script
cover: https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/fc7df324-5b9b-48b4-9f47-c7e373f8899e.jpg
ogImage: https://cdn.hashnode.com/uploads/og-images/69f77ba076c1469ba4cc3db6/128c2acd-d701-4d0a-888c-c2ae92e13471.jpg
tags: automation, google-sheets, google-apps-script, google-docs, magesheet

---

Our [Google Sheets PDF generator guide](https://magesheet.com/blog/google-sheets-pdf-generator-apps-script?utm_source=hashnode&utm_medium=social&utm_campaign=google-sheets-pdf-generator-apps-script) has a 40-line function that turns the selected invoice row into a PDF: copy a Google Docs template, replace four placeholders, export, file the PDF in Drive, write the link back to the row. Its comparison table gives the Docs template route "High" layout control, with "headers, footers, flowing paragraphs".

Before sending more people to it, I ran that function unchanged against a mocked sheet, Docs template and Drive folder. A clean row came out right. Then I gave it the rows a real invoice sheet has on a busy day, and a template with the invoice number in the page header, which is where most invoice templates put it:

- **An empty Total cell produced a PDF that says** `$0.00`**.** No error, no alert, and the link was written to the row like any other.
- **The page header still said** `{{INVOICE_NO}}` in every PDF, because the function only fills the body.
- **The date was one day early** when the script's time zone was west of the sheet's.
- **An empty Date cell threw an error after the template was copied,** so a half-filled Doc stayed in the invoices folder. Three clicks, three Docs.

![](https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/9c657901-4dc6-4da9-956e-0d9f8fee24cb.gif align="center")

All of this is invented data against mocked Apps Script services in Node, not a live Google account. The rules the mock follows come from Google's reference pages, quoted below, and the last section lists what the tests do and do not prove.

## What the function gets right

With a complete row and matching time zones, the function did what the guide says: one PDF named `INV-1041 - Acme Ltd.pdf`, the working copy moved to the trash, the link in column F. A second click on the same row showed "PDF already exists" and created nothing. It also calls `saveAndClose()` before the export, which the guide rightly calls the number one bug.

Every problem below comes from input the function never looks at before it starts creating files.

## The total that printed as $0.00

The function formats the amount with `Number(total).toFixed(2)`. Google's reference for `getValues()` says "Empty cells are represented by an empty string in the array", and in JavaScript `Number('')` is `0`. So a row where nobody has typed the total yet prints an invoice for `$0.00`. In the mock it got a file name, a link in the sheet and no warning of any kind.

A total pasted as text, `1,250.00`, printed `$NaN`. I wrote about that failure in the [payment reminders article](https://magesheet.com/blog/overdue-invoice-reminders-google-sheets?utm_source=hashnode&utm_medium=social&utm_campaign=google-sheets-pdf-generator-apps-script), so I will not repeat it here. The empty cell is the worse of the two, because `$0.00` looks like a real amount and `$NaN` does not.

| Row in the mock | Guide function | Fixed function |
| --- | --- | --- |
| Complete row | PDF with `$1250.00` | PDF with `$1,250.00`, as the sheet shows it |
| Total cell empty | PDF with `$0.00`, link written, no alert | No PDF: `total is not a positive number` |
| Total typed as text `1,250.00` | PDF with `$NaN`, link written | No PDF, same message |
| Date cell empty | Error after the copy, working Doc left in the folder | No PDF: `date is not a date`, nothing created |

## The header nobody filled

The function gets `doc.getBody()` and calls `replaceText` on it four times. Google's reference for `Body` says what that covers: the body "typically contains the full tab's contents except for the HeaderSection, FooterSection, and any FootnoteSection elements".

So a placeholder in the page header or footer is outside everything the function touches. In the mock, a template with `Invoice {{INVOICE_NO}}` in the header and the client name in the footer produced a PDF with the body filled in and both of those lines exactly as they were in the template. The run finished normally and wrote the link.

The guide's own table recommends the Docs route for its headers and footers, so this is the first thing a reader will try.

## Yesterday's date

The date line is `Utilities.formatDate(new Date(issueDate), Session.getScriptTimeZone(), 'yyyy-MM-dd')`. The `Session` reference page warns that "spreadsheets have a separate time zone" and that spreadsheet time zones that differ from the script's "are a frequent source of scripting bugs".

A date typed into a cell is midnight in the spreadsheet's zone. In the mock, a sheet set to Europe/Istanbul with an invoice dated 15 December 2026 and a script set to America/Los_Angeles printed `2026-12-14`. With matching zones it printed `2026-12-15`.

## Docs left in the invoices folder

The order of the function is: copy the template, fill it, export, create the PDF, trash the copy, write the link. Anything that throws between the copy and the trash line leaves the working Doc in the output folder.

With an empty Date cell, `new Date('')` is an invalid date. In the mock, `formatDate` refuses it and throws. I did not check what the real `Utilities.formatDate` does with an invalid date, so I also forced a failure a second way, by making the mocked `createFile` throw. Both left a Doc named like the invoice in the folder. Clicking three times left three.

One smaller thing: with five rows selected, the function made a PDF for the first row and said nothing about the other four.

## The fix: check the row, fill every section, print what the sheet shows

I kept the function's name and what it does, and changed four things. The row is checked before any file is created. The header and footer are filled as well as the body. The date and the total are printed as the sheet displays them. And the working copy is trashed in a `finally` block.

Block 1 is plain JavaScript with no Google services, so the same functions run in Node tests and in Apps Script.

```javascript
// Plain JavaScript, no Google services. Columns A-F of the Invoices
// sheet: Invoice No, Client, Email, Date, Total, PDF URL.

function isDate_(v) {
  return Object.prototype.toString.call(v) === '[object Date]' &&
    !isNaN(v.getTime());
}

// Problems that stop a PDF. An empty list means the row can print.
function checkRow_(values) {
  const problems = [];
  const blank = v => !String(v).trim();
  if (blank(values[0])) problems.push('invoice number is empty');
  if (blank(values[1])) problems.push('client name is empty');
  if ((values[0] + ' ' + values[1]).indexOf('{{') >= 0) {
    problems.push('a cell contains {{');
  }
  if (!isDate_(values[3])) problems.push('date is not a date');
  const total = values[4];
  if (typeof total !== 'number' || !isFinite(total) || total <= 0) {
    problems.push('total is not a positive number');
  }
  return problems;
}

// What gets printed: the text the sheet shows, not the raw value.
function fieldMap_(shown) {
  return {
    INVOICE_NO: shown[0].trim(),
    CLIENT_NAME: shown[1].trim(),
    DATE: shown[3],
    TOTAL: shown[4],
  };
}

// Placeholders still in the text, for example ['{{PO_NUMBER}}'].
function leftovers_(text) {
  return String(text).match(/\{\{[^{}]*\}\}/g) || [];
}
```

Some choices in there, and why:

- `checkRow_` **reads raw values, not text.** A total has to be a number above zero and a date has to be a real date. An empty cell, text and zero are all refused. If you issue credit notes with negative totals, change that one line.
- `fieldMap_` **takes the displayed text.** Google's reference for `getDisplayValues()` says the displayed value "takes into account date, time and currency formatting". The PDF shows `$1,250.00` and the date exactly as the sheet shows them, so no time zone is involved and the person who formats the sheet decides how the invoice reads.
- `leftovers_` **accepts anything between the braces,** so a placeholder with a digit or lowercase letters is still found.

Block 2 fills the header, body and footer.

```javascript
// Body, header and footer. A template without a header returns null.
function sections_(doc) {
  return [doc.getHeader(), doc.getBody(), doc.getFooter()]
    .filter(part => part !== null);
}

// Delete + insert, so the "$" in "$1,250.00" is never regex syntax.
function replaceLiteral_(part, key, value) {
  const pat = '\\{\\{' + key + '\\}\\}';
  for (let hit = part.findText(pat); hit; hit = part.findText(pat)) {
    const text = hit.getElement().asText();
    const start = hit.getStartOffset();
    text.deleteText(start, hit.getEndOffsetInclusive());
    text.insertText(start, value);
  }
}

// Fills every section and returns all the text that will be exported.
function fill_(doc, map) {
  const parts = sections_(doc);
  Object.keys(map).forEach(key => {
    parts.forEach(part => replaceLiteral_(part, key, map[key]));
  });
  return parts.map(part => part.getText()).join('\n');
}
```

What is in it:

- `getHeader()` **and** `getFooter()` **can return** `null`**.** The reference gives the return type as "HeaderSection|null", so a template without a header is filtered out instead of crashing.
- **Placeholders are replaced with** `deleteText` **and** `insertText`**, not** `replaceText`**.** The reference says the search pattern of `replaceText` is a regular expression, and it says nothing about how a `$` in the replacement string is handled. Displayed totals start with one. Deleting the match and inserting the text avoids the question, the same way as in the [contract generator article](https://magesheet.com/blog/google-docs-contract-generation-esignature?utm_source=hashnode&utm_medium=social&utm_campaign=google-sheets-pdf-generator-apps-script).
- **A cell that itself contains** `{{` **is refused in Block 1.** Without that check, a client name typed as a placeholder would be found again after every insert and the loop would never end. I know because removing the check hung the test run.

Block 3 replaces `generatePdfFromActiveRow`.

```javascript
const TEMPLATE_DOC_ID = 'YOUR_TEMPLATE_DOC_ID';
const OUTPUT_FOLDER_ID = 'YOUR_DRIVE_FOLDER_ID';

function generatePdfFromActiveRow() {
  const ui = SpreadsheetApp.getUi();
  const sheet = SpreadsheetApp.getActive().getSheetByName('Invoices');
  const picked = sheet.getActiveRange();
  if (picked.getNumRows() !== 1 || picked.getRow() < 2) {
    ui.alert('Select one invoice row, then run this again.');
    return;
  }
  const row = picked.getRow();
  const range = sheet.getRange(row, 1, 1, 6);
  const values = range.getValues()[0];
  const shown = range.getDisplayValues()[0];

  if (values[5]) {
    ui.alert('PDF already exists for ' + shown[0] + '.');
    return;
  }
  const problems = checkRow_(values);
  if (problems.length) {
    ui.alert('No PDF created: ' + problems.join(', ') + '.');
    return;
  }

  const map = fieldMap_(shown);
  const name = map.INVOICE_NO + ' - ' + map.CLIENT_NAME;
  const folder = DriveApp.getFolderById(OUTPUT_FOLDER_ID);
  const copy = DriveApp.getFileById(TEMPLATE_DOC_ID)
    .makeCopy(name, folder);
  try {
    const doc = DocumentApp.openById(copy.getId());
    const left = leftovers_(fill_(doc, map));
    doc.saveAndClose();          // export reads the saved Doc
    if (left.length) {
      ui.alert('No PDF created. Unfilled: ' + left.join(', '));
      return;
    }
    const blob = copy.getAs('application/pdf').setName(name + '.pdf');
    const pdf = folder.createFile(blob);
    sheet.getRange(row, 6).setValue(pdf.getUrl());
  } finally {
    copy.setTrashed(true);       // runs on success, alert and error
  }
}
```

What changed and why:

- **Nothing is created until the row passes.** An empty total or date shows `No PDF created: ...` with every problem listed, and the Drive folder is not touched.
- **One row at a time.** A selection of five rows or the header row gets a message instead of a silent single PDF.
- `finally` **trashes the working copy** after a success, after the leftover alert and after an error. In the mock, three failed clicks left no Docs behind, and the next successful click produced exactly one PDF.
- **A placeholder the script does not know stops the PDF.** A template that asks for `{{PO_NUMBER}}` gets `No PDF created. Unfilled: {{PO_NUMBER}}`, whether it sits in the header, the body or the footer.

![](https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/e6823f46-d119-4b59-91a7-e642ee896ea2.png align="center")

## Moving from the guide's function

Paste the three blocks over the old function. The sheet keeps its six columns and the template keeps its placeholders, so nothing else moves. Rows that already have a link in column F are left alone: the mock confirms that a row filled by the old function gets the "already exists" message and no new file.

Two things will look different. Totals and dates now follow the cell format, so set the Total column to a currency format and the Date column to the date format you want on the invoice. And rows the old function would have printed with `$0.00` now get a message instead of a PDF.

## What I measured and what I did not

Measured, with mocked `SpreadsheetApp`, `DocumentApp`, `DriveApp`, `Utilities` and `Session` in Node 24:

- 48 tests pass in three time zones (UTC, Europe/Istanbul, America/Los_Angeles). Ten of them pin the guide's behaviour: the clean row, the second click, the empty and text totals, the header and footer, the date, the leftover Docs and the five-row selection.
- I broke the fixed code on purpose in 44 places, one change at a time. The tests caught all 44. Three of those were caught because the test run never finished, which is the endless loop described above.
- The three code blocks were copied back out of this article and run again: same 48 of 48.

Not measured:

- A live Google account. I did not export a real PDF, so I did not see a real header keep its placeholder. That finding rests on the `Body` sentence quoted above and on the mock following it.
- What the real `Utilities.formatDate` does with an invalid date, and how the real `replaceText` treats `$` in a replacement. The fixed code avoids both calls.
- How the mock's export compares with a real one. It returns the last saved text of the Doc and nothing about layout, fonts or page breaks.
- A failure in the short gap between `createFile` returning and the link being written. The PDF would exist without a link, and the next click would make a second one.
- Templates with tabs, a different first-page header, tables or footnotes, the guide's Sheet-tab export route and its email function. None of it is in these tests.

## The takeaway

A PDF generator that never fails is not the same as one that is right: an empty cell became a `$0.00` invoice without a single error. Check the row before the first file is created, fill the header and footer as well as the body, and print what the sheet shows. The [full PDF generator guide on the MageSheet blog](https://magesheet.com/blog/google-sheets-pdf-generator-apps-script?utm_source=hashnode&utm_medium=social&utm_campaign=google-sheets-pdf-generator-apps-script) covers the rest: the Sheet-tab export route, email delivery and batch limits.

---

*Drafted with AI help; the code was run and tested, and every number comes from those tests.*