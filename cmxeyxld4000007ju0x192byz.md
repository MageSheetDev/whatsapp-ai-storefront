---
title: "Google Docs Contracts From Sheets: The Placeholder Check That Missed a Digit"
seoTitle: "Auto-Generate Google Docs Contracts From a Sheet: 3 Fixes"
seoDescription: "An Apps Script contract generator left a placeholder in the contract and wrote $4,500 as 4500. Three tested blocks check first, then copy."
datePublished: 2026-12-08T17:23:47.913Z
cuid: cmxeyxld4000007ju0x192byz
slug: google-docs-contracts-from-sheets-the-placeholder-check-that-missed-a-digit
canonical: https://magesheet.com/blog/google-docs-contract-generation-esignature
cover: https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/bf7a0beb-9c04-466f-aad5-f22b32621f00.jpg
ogImage: https://cdn.hashnode.com/uploads/og-images/69f77ba076c1469ba4cc3db6/a7cda604-0a4a-4240-aa32-a903753e269e.jpg
tags: automation, google-sheets, google-apps-script, google-docs, magesheet

---

Our [guide to generating contracts from Google Sheets](https://magesheet.com/blog/google-docs-contract-generation-esignature?utm_source=hashnode&utm_medium=social&utm_campaign=google-docs-contract-generation-esignature) builds the whole thing on Apps Script: a `Deals` sheet with one column per placeholder, a lawyer-approved Google Docs template with `{{CLIENT_NAME}}`\-style placeholders and `[[TAG]]` optional clauses, and a `generateContract(rowNumber)` function that copies the template, fills it, and writes the link back to the row. Its most important line is the last check: never send a contract with a placeholder left in it.

Before recommending it to more clients, I ran that exact function, unchanged, against mocked `SpreadsheetApp`, `DocumentApp`, `DriveApp`, `PropertiesService` and `LockService`, with one invented deal: a dental practice, a $4,500 monthly fee, a $1,000 deposit, the NDA and late-fee boxes ticked. The template asked for `{{ADDRESS_LINE2}}`; the sheet column was called `ADDRESS_2`, the kind of mismatch that happens the week someone adds a field.

The run finished without an error and set the row to `Draft generated`. The contract it saved still said `{{ADDRESS_LINE2}}`, the fee read `4500` instead of `$4,500.00`, and the late-fee clause the sheet asked for was gone.

![](https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/e705b722-92fb-4d8e-b039-710ce8ba5f13.gif align="center")

| Invented input (mocked Apps Script) | Article's script | With the three blocks |
| --- | --- | --- |
| Template asks for `{{ADDRESS_LINE2}}`, sheet column is `ADDRESS_2` | Saved with `{{ADDRESS_LINE2}}` in the text, row set to `Draft generated` | Stops before copying: `No column for {{ADDRESS_LINE2}}` |
| `FEE` 4500, shown in the sheet as `$4,500.00` | `Monthly fee: 4500.` | `Monthly fee: $4,500.00.` |
| `LATE_FEE` box ticked, template has a `[[LATE_FEE]]` clause | Clause deleted (no rule for the tag) | Clause kept, `1.50%` filled in |
| `NDA` typed as `Yes` | NDA clause deleted | NDA clause kept |
| `FEE` cell empty | `Monthly fee: .`, row set to `Draft generated` | Stops before copying: `FEE is empty` |
| Template asks for `{{VAT_ID}}`, no such column, 3 tries | 3 half-filled copies in the folder, counter at 3 | Stops each time: no file, no number used |
| `[[NDA]]` clause is the last paragraph, NDA unticked (modelled) | Run fails, unfilled copy left in the folder | Paragraph emptied, contract generated |

None of this is exotic input. It is a renamed column, a formatted number, a checkbox and a template edit.

## Why the article's script lets these through

The guide gets the hard parts right, and I kept them: a template that is read-only for everyone but one owner, one row per contract, the contract number taken from a counter under `LockService`, and a leftover-placeholder check after filling. The problems are in what each step trusts.

1. **The leftover check only knows one spelling.** It searches for `\{\{[A-Z_]+\}\}`: capitals and underscores. `{{ADDRESS_LINE2}}` has a digit, so the check does not see it. Neither would `{{Client_Name}}` or `{{contract_no}}`. The placeholders that slip past are the ones somebody added later, which are also the ones most likely to have no matching column.
2. `getValues()` **returns the number, not what the sheet shows.** The fee cell holds `4500` formatted as currency, and the script writes `String(4500)`. A percentage cell holding `0.015` shown as `1.50%` would go out as `0.015`. Dates are handled with `Utilities.formatDate`, but every other format the sheet applies is lost.
3. **An empty cell is a valid value.** `String(value ?? '')` turns an empty `FEE` into an empty string, the placeholder is replaced with nothing, and the leftover check passes: "Monthly fee: ." with status `Draft generated`.
4. **Clause rules live in code, tags live in the template.** `include` knows `DEPOSIT` and `NDA`. Any other `[[TAG]]` the template owner adds is deleted on every contract, even when the sheet has a column saying yes. `NDA` must also be the boolean `true`, so a row where someone typed `Yes` loses its NDA.
5. **Failures happen after the copy and after the number.** The template is copied into the contracts folder and `nextContractId_()` runs before anything is checked. When the leftover check throws, the half-filled copy stays in the folder and the counter has moved. Three attempts at a row with a missing column left three files named `C-2026-0001` to `C-2026-0003` and an empty `CONTRACT_ID` cell; the first real contract would have been `C-2026-0004`. If your numbers have to be gapless, as our post on [allocating invoice numbers from a log](https://dev.to/hayrullahkar/two-invoices-one-number-allocate-invoice-numbers-from-the-log-not-a-cell-1o66) argues they often do, that is a real problem.

The guide also warns that removing the very last paragraph of a document body fails in Apps Script, and recommends keeping a signature block underneath. That advice holds; the fix below also handles it in code, because a template owner will eventually move the signature block.

## The new order of operations

Everything that can be checked is checked before a file exists or a number is taken.

![](https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/b85222cd-c5de-4170-831a-f1d72e40d3a2.png align="center")

The rule behind it: the sheet and the template are compared first, with the clause rules applied, so that only placeholders that will actually appear in this contract need a value. Only then does the script take a number, write it to the row, and copy the template. If filling the copy fails anyway, the copy goes to the trash and the number stays on the row for the next try.

## Block 1: compare the template with the row before touching Drive

`contractProblems_()` is a pure function: it takes the template text, the headers and the row, and returns every problem it finds, not just the first one. `CLAUSE_RULES` replaces the inline `include` object, so each optional clause has exactly one rule, next to the others.

```javascript
// [[TAG]] paragraphs stay only when their rule is true for the row.
// A tag in the template with no rule here stops the run.
const CLAUSE_RULES = {
  DEPOSIT: d => money_(d.DEPOSIT) > 0,
  NDA: d => yes_(d.NDA),
  LATE_FEE: d => yes_(d.LATE_FEE),
};
const SYSTEM_COLS = ['CONTRACT_ID', 'STATUS', 'DOC_URL', 'UPDATED_AT'];
const PLACEHOLDER = /\{\{([^{}]+)\}\}/g;
const TAG = /^\[\[([^\]]+)\]\]\s*/;

function yes_(v) {
  return /^(true|yes|y|x)$/i.test(String(v).trim());
}

function money_(v) {
  const n = Number(String(v).replace(/[^\d.-]/g, ''));
  return Number.isFinite(n) ? n : 0;
}

// Everything this template + row would get wrong, checked before
// any file is copied or any contract number is taken.
function contractProblems_(templateText, headers, deal) {
  const problems = SYSTEM_COLS
    .filter(c => headers.indexOf(c) < 0)
    .map(c => 'Missing column ' + c);
  const lines = templateText.split('\n');
  const kept = lines.filter(line => {
    const m = line.match(TAG);
    if (!m) return true;
    if (!CLAUSE_RULES[m[1]]) {
      problems.push('No rule for clause [[' + m[1] + ']]');
      return false;
    }
    return CLAUSE_RULES[m[1]](deal);
  });
  const names = [...kept.join('\n').matchAll(PLACEHOLDER)]
    .map(m => m[1]);
  new Set(names).forEach(n => {
    if (n === 'CONTRACT_ID') return;
    if (headers.indexOf(n) < 0) {
      problems.push('No column for {{' + n + '}}');
    } else if (String(deal[n]).trim() === '') {
      problems.push(n + ' is empty');
    } else if (String(deal[n]).indexOf('{{') >= 0) {
      problems.push(n + ' contains {{');
    }
  });
  return problems;
}
```

The placeholder pattern accepts anything between `{{` and `}}`, so lowercase names and digits are checked too. Placeholders inside a clause that will be removed are skipped: a contract without a late fee does not need `LATE_FEE_PCT`. A `[[TAG]]` with no rule is an error, not a silent delete. `yes_()` accepts a ticked checkbox (`TRUE`), `Yes`, `Y` or `x`, and `money_()` reads `$1,000.00` as 1000 and anything unreadable as 0, so an unreadable deposit removes the deposit clause rather than printing garbage. A value that itself contains `{{` is refused too; Block 2 replaces placeholders until none are left, and that check keeps it from looping on its own output.

## Block 2: display values, a number that survives retries, no orphan copies

`generateContract()` keeps the article's signature and its four row updates. The differences are the order and the source of the values.

```javascript
const TEMPLATE_ID = 'YOUR_TEMPLATE_DOC_ID';
const FOLDER_ID = 'YOUR_CONTRACTS_FOLDER_ID';

function generateContract(rowNumber) {
  const sheet = SpreadsheetApp.getActive().getSheetByName('Deals');
  const width = sheet.getLastColumn();
  const headers = sheet.getRange(1, 1, 1, width).getValues()[0]
    .map(h => String(h).trim());
  // Display values: "$4,500.00" and "15 January 2027", as shown
  const shown = sheet.getRange(rowNumber, 1, 1, width)
    .getDisplayValues()[0];
  const deal = Object.fromEntries(headers.map((h, i) => [h, shown[i]]));
  const col = h => headers.indexOf(h) + 1;
  if (deal.STATUS !== 'Ready') {
    throw new Error(`Row ${rowNumber} is not marked Ready`);
  }
  const text = DocumentApp.openById(TEMPLATE_ID).getBody().getText();
  const problems = contractProblems_(text, headers, deal);
  if (problems.length) {
    throw new Error(`Row ${rowNumber}: ` + problems.join('; '));
  }
  // Written to the row at once, so a retry reuses the same number
  const id = deal.CONTRACT_ID || nextContractId_();
  sheet.getRange(rowNumber, col('CONTRACT_ID')).setValue(id);

  const name = `${id} - ${deal.CLIENT_NAME} - Services Agreement`;
  const file = DriveApp.getFileById(TEMPLATE_ID)
    .makeCopy(name, DriveApp.getFolderById(FOLDER_ID));
  try {
    fillContract_(file.getId(), { ...deal, CONTRACT_ID: id });
  } catch (err) {
    file.setTrashed(true);        // no half-filled copy left behind
    throw err;
  }
  sheet.getRange(rowNumber, col('DOC_URL')).setValue(file.getUrl());
  sheet.getRange(rowNumber, col('STATUS')).setValue('Draft generated');
  sheet.getRange(rowNumber, col('UPDATED_AT')).setValue(new Date());
}

function fillContract_(docId, deal) {
  const doc = DocumentApp.openById(docId);
  const body = doc.getBody();
  const paras = body.getParagraphs();
  paras.forEach((p, i) => {
    const m = p.getText().match(TAG);
    if (!m) return;
    if (CLAUSE_RULES[m[1]](deal)) {
      p.editAsText().deleteText(0, m[0].length - 1);
    } else if (i === paras.length - 1) {
      p.setText('');              // a Docs body keeps a last paragraph
    } else {
      p.removeFromParent();
    }
  });
  Object.entries(deal).forEach(([key, value]) => {
    if (key) replaceLiteral_(body, key, String(value));
  });
  const left = body.findText('\\{\\{[^{}]+\\}\\}');
  if (left) {
    throw new Error('Unfilled placeholder: ' +
      left.getElement().asText().getText());
  }
  doc.saveAndClose();
}

// Delete + insert, so "$" in a value is never read as regex syntax
function replaceLiteral_(body, key, value) {
  const pat = '\\{\\{' + key.replace(/[\\^$.*+?()[\]{}|]/g, '\\$&') +
    '\\}\\}';
  for (let hit = body.findText(pat); hit; hit = body.findText(pat)) {
    const t = hit.getElement().asText();
    const start = hit.getStartOffset();
    t.deleteText(start, hit.getEndOffsetInclusive());
    t.insertText(start, value);
  }
}

function nextContractId_() {
  const lock = LockService.getScriptLock();
  lock.waitLock(10000);
  try {
    const props = PropertiesService.getScriptProperties();
    const n = Number(props.getProperty('LAST_CONTRACT') || 0) + 1;
    props.setProperty('LAST_CONTRACT', String(n));
    const yyyy = new Date().getFullYear();
    return `C-${yyyy}-${String(n).padStart(4, '0')}`;
  } finally {
    lock.releaseLock();
  }
}
```

Three details carry most of the weight:

- `getDisplayValues()` **instead of** `getValues()`**.** Google's reference describes it as returning displayed values that take "into account date, time and currency formatting, including formats applied automatically by the spreadsheet's locale setting". So the contract says `$4,500.00`, `1.50%` and `15 January 2027` because the sheet says so, and the person who formats the sheet controls how the contract reads. Headers are trimmed, so `" FEE "` still matches `{{FEE}}`.
- **The number is written to the row before the copy.** A retry finds it in `CONTRACT_ID` and reuses it. If filling throws, `file.setTrashed(true)` removes the half-filled copy from the folder and the error is thrown again for you to read.
- **Placeholders are replaced with** `deleteText` **and** `insertText`**, not** `replaceText`**.** The article passes each cell as the replacement string of `replaceText()`. Google's reference says the search pattern is an RE2 regular expression, but it says nothing about how `$` in the replacement string is handled, and display values like `$4,500.00` start with one. Deleting the match and inserting the text avoids the question: `insertText` takes the value literally. The key is still escaped, so a header like `FEE (USD)` matches `{{FEE (USD)}}` and nothing else.

The broad leftover check stays at the end as a second line of defence: if anything slipped past Block 1, the run still fails, and the copy still goes to the trash.

## Block 3: the menu and the report the guide describes

The guide recommends a custom menu and a daily email listing contracts that have sat in "Sent for signature" for more than five days. Here they are, with the trigger installer.

```javascript
function onOpen() {
  SpreadsheetApp.getUi().createMenu('Contracts')
    .addItem('Generate for selected row', 'generateSelected')
    .addToUi();
}

function generateSelected() {
  const range = SpreadsheetApp.getActive().getActiveRange();
  generateContract(range.getRow());
}

// "Sent for signature" rows older than `days` (or with no SENT_AT)
function staleContracts_(rows, headers, now, days) {
  const at = h => headers.indexOf(h);
  const limit = now.getTime() - days * 24 * 60 * 60 * 1000;
  return rows
    .filter(r => r[at('STATUS')] === 'Sent for signature')
    .filter(r => !(r[at('SENT_AT')] instanceof Date) ||
      r[at('SENT_AT')].getTime() <= limit)
    .map(r => {
      const sent = r[at('SENT_AT')];
      const when = sent instanceof Date ?
        Utilities.formatDate(sent, Session.getScriptTimeZone(),
          'yyyy-MM-dd') : 'no SENT_AT date';
      return [r[at('CONTRACT_ID')], r[at('CLIENT_NAME')], when]
        .join('  ');
    });
}

function dailySignatureCheck() {
  const sheet = SpreadsheetApp.getActive().getSheetByName('Deals');
  const all = sheet.getRange(1, 1, sheet.getLastRow(),
    sheet.getLastColumn()).getValues();
  const lines = staleContracts_(all.slice(1), all[0], new Date(), 5);
  if (!lines.length) return;
  MailApp.sendEmail(Session.getEffectiveUser().getEmail(),
    `${lines.length} contract(s) unsigned for 5+ days`,
    lines.join('\n'));
}

function install() {
  ScriptApp.getProjectTriggers()
    .filter(t => t.getHandlerFunction() === 'dailySignatureCheck')
    .forEach(t => ScriptApp.deleteTrigger(t));
  ScriptApp.newTrigger('dailySignatureCheck')
    .timeBased().everyDays(1).atHour(8).create();
}
```

`staleContracts_()` reads a `SENT_AT` column, which whoever sends the signature request fills in (or your provider's webhook does, in the guide's Route B). A row in "Sent for signature" with no date is reported too, because a missing date is exactly how a contract gets forgotten. `install()` deletes this project's existing `dailySignatureCheck` trigger before creating a new one, so running it twice does not send two emails.

## How this breaks a few months later

- **The template gets a new field.** This is the case the whole article is about, and Block 1 now stops the run with the placeholder's name. Someone still has to add the column; the difference is that they find out before a client does.
- **The sheet's locale changes.** Display values follow the spreadsheet's locale, so switching it from United States to a locale that writes `4.500,00` changes what the contract says, and `money_()` reads `4.500,00 $` as 4.5. Set the locale once, for the contract sheet, and leave it.
- **Someone copies the spreadsheet for a second entity.** The counter lives in the script's properties, and the copy gets its own bound script. Whether it starts from the old count or from zero (I have not checked which), the two sheets can hand out the same contract number. Give the second entity a different prefix in `nextContractId_()` on day one.
- **Signatures happen outside the sheet.** With the guide's Route A (Google's built-in eSignature), a person clicks "Request signature" and nothing tells the sheet. The `SENT_AT` report only works if that person also sets the status and the date. Make that part of the same 30-second step.

## What I tested, and what I did not

**Measured**, in Node 24 with mocked Apps Script services and invented data only:

- The article's code, unchanged, on the invented deal above and four variations (empty fee, `Yes` in the NDA column, a template asking for a column that does not exist, an optional clause in the last paragraph). The table above is that output.
- 42 tests for the three blocks and the original's behaviour, all passing under `TZ=UTC`, `TZ=Europe/Istanbul` and `TZ=America/Los_Angeles`.
- 47 deliberate breakages of the new code (for example, switching back to `getValues()`, narrowing the placeholder pattern to capitals, skipping the trash call, reading the selected row as row 2, or moving the report threshold from 5 days to 3). The tests caught all 47. A first run caught 43 of 48; one survivor was a guard that could never trigger, so I deleted that line, and I added tests for the other four.
- The code blocks were copied back out of this article and run against the same tests.

**Not measured:**

- I have not run these blocks in a live Apps Script project against a real Google Doc and a real sheet. In particular, the "last paragraph cannot be removed" failure comes from the guide and from my mock, which models it; I did not trigger it in Docs.
- I have not tested how `replaceText()` treats `$` in its replacement string. The code above avoids it rather than relying on either answer.
- I have not checked `getDisplayValues()` output for locales other than United States, or for custom number formats.
- Nothing here touches Google's eSignature itself. As the guide says, we found no documented API for sending a request, so these blocks stop at a ready-to-sign Doc.

## Wrapping up

A contract generator should fail before it creates anything, and it should fail loudly with the name of what is missing. Compare the template with the row first, take the number and the copy only after that, and fill the contract from what the sheet displays. The signature routes, the price comparison with DocuSign and PandaDoc, and the legal-validity notes are in the full guide on the [MageSheet blog](https://magesheet.com/blog/google-docs-contract-generation-esignature?utm_source=hashnode&utm_medium=social&utm_campaign=google-docs-contract-generation-esignature), and our [Apps Script webhooks guide](https://magesheet.com/blog/apps-script-webhooks-doget?utm_source=hashnode&utm_medium=social&utm_campaign=google-docs-contract-generation-esignature) covers the callback side if you send contracts through an eSignature provider's API.

---

*Drafted with AI help; the code was run and tested, and every number comes from those tests.*