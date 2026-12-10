---
title: "Google Sheets Stock Ledger: Five Typos, and the Low-Stock Email Stayed Silent"
seoTitle: "Google Sheets Inventory Tracker: 5 Typos SUMIFS Never Flags"
seoDescription: "A stock ledger in Google Sheets kept a confident balance through five entry mistakes. A tested Apps Script check lists every row it skips."
datePublished: 2026-12-10T20:00:42.258Z
cuid: cmxhzf2w1000002ri8x3vavg6
slug: google-sheets-inventory-ledger-silent-typos
canonical: https://magesheet.com/blog/google-sheets-inventory-tracker-stock-in-out
cover: https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/bbcd1595-0e21-4018-8588-c9faf65719b0.jpg
ogImage: https://cdn.hashnode.com/uploads/og-images/69f77ba076c1469ba4cc3db6/99b2607b-43ba-4353-a8aa-d59932b80701.jpg
tags: automation, google-sheets, inventory-management, google-apps-script, magesheet

---

The stock ledger in our [Google Sheets inventory tracker guide](https://magesheet.com/blog/google-sheets-inventory-tracker-stock-in-out?utm_source=hashnode&utm_medium=social&utm_campaign=google-sheets-inventory-tracker-stock-in-out) is the right design: one row per movement, and the balance is a SUMIFS formula instead of a number someone types over. I wanted to know how it behaves after a month of ordinary use, so I ran it on an invented shop: six packing supplies, fifteen clean movements, then five rows with the kind of mistakes people make at a packing table.

The balance formula returned a number for every item. Nothing turned red, and the morning low-stock email from the guide sent nothing at all. On the shelf, five of the six items were at or below their reorder level.

![](https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/71a9f410-8ab3-42a8-9858-670f5707fe36.gif align="center")

All of it is invented data run against mocked Apps Script in Node, not a live spreadsheet. The section near the end lists what that does and does not prove.

## Why the formula stays quiet

The balance for one SKU in the guide is three SUMIFS: everything typed `In`, plus `Adjust`, minus `Out`. Google's SUMIF reference describes the matching in one sentence: "Each cell in range is then checked against criterion for equality (or match, if wildcards are used)."

Equality is the whole problem. A row whose Type is `Out` with a trailing space is not equal to `Out`, so no SUMIFS picks it up. The row is still in the tab, it just never reaches the balance. There is no error, because from the formula's side nothing went wrong.

Here is what each mistake did to the invented month. "Shelf" is what a person counting would find.

| Mistake (one row each, invented) | What the balance did | Sheet / shelf / reorder at |
| --- | --- | --- |
| Type `Out` with a trailing space, 12 boxes (`BX-100`) | Row skipped: not equal to `Out` | 45 / 33 / 40 |
| Qty `8 pcs` on an Out row (`TP-220`) | Row skipped: text, not a number (modelled) | 28 / 20 / 25 |
| Out typed as `-10` (`LB-310`) | Minus an Out: added 10 instead of taking 10 | 45 / 25 / 30 |
| SKU typed `BW400`, no dash | Counted for no item | 14 / 9 / 10 |
| Delivery of 80 entered twice (`MB-500`) | Both rows counted | 125 / 45 / 50 |

The guide does recommend dropdowns for Type and SKU, and they would have stopped the first and the fourth row if someone typed them into the sheet. But there is no rule for Qty, so the minus sign and `8 pcs` go straight in. And a validation rule protects a cell while someone types; it does not report rows that are already in the tab, rows that arrived through a Form response tab, or a delivery entered twice with two correct-looking rows.

The sixth item, `GL-600`, has a different problem. It comes from the stock count, and I cover it in its own section below.

## The check: list what the balance cannot see

The fix I settled on does not try to make SUMIFS smarter. The balance formula stays exactly as the guide writes it. A script reads the Movements tab every morning and lists every row that the formula will skip or misread, with its row number, so a person can open that row and correct it.

Block 1 is plain JavaScript with no Google services, so it runs in Node and in Apps Script the same way. `ledgerProblems_` checks each row against the rules the formulas silently assume. `countAdjustments_` is used by the stock count in Block 3.

```javascript
// ---- Block 1: pure checks (no Google services, testable anywhere)

const TYPES = ['In', 'Out', 'Adjust'];

function show_(v) {
  return JSON.stringify(v === undefined ? null : v);
}

function dayKey_(d) {             // calendar day in the script's zone
  if (!(d instanceof Date)) return String(d);
  return [d.getFullYear(), d.getMonth() + 1, d.getDate()].join('-');
}

// rows: Movements values without the header:
// [date, sku, type, qty, note]
// skus: the SKU column of Items. Returns one entry per problem found.
function ledgerProblems_(rows, skus) {
  const known = new Set(skus.map(String));
  const seen = {};
  const problems = [];
  rows.forEach((r, i) => {
    const [date, sku, type, qty, note] = r;
    if (r.every(v => v === '' || v === null)) return;  // empty row
    const at = i + 2;                                  // sheet row
    const add = what => problems.push({ row: at, sku, what });
    if (!(date instanceof Date) || isNaN(date.getTime())) {
      add('date ' + show_(date) + ' is not a date');
    }
    if (!known.has(String(sku))) add('unknown SKU ' + show_(sku));
    if (TYPES.indexOf(type) < 0) {
      add('type ' + show_(type) + ' is not In, Out or Adjust');
    }
    if (typeof qty !== 'number' || !isFinite(qty)) {
      add('qty ' + show_(qty) + ' is not a number');
    } else if (qty === 0) {
      add('qty is 0');
    } else if (type !== 'Adjust' && qty < 0) {
      add(type + ' qty is negative: ' + qty);
    }
    const key = [dayKey_(date), sku, type, qty, note].join('|');
    if (seen[key]) add('same as row ' + seen[key] + ' (double entry?)');
    else seen[key] = at;
  });
  return problems;
}

// Count tab rows: [sku, systemAtStart, counted]. The adjustment is
// counted minus the balance frozen when the count started.
function countAdjustments_(rows) {
  rows.forEach((r, i) => {
    if (r[2] !== '' && typeof r[2] !== 'number') {
      throw new Error('Count row ' + (i + 2) + ': counted value ' +
        show_(r[2]) + ' is not a number');
    }
  });
  return rows
    .filter(r => r[0] !== '' && typeof r[2] === 'number')
    .map(r => ({ sku: r[0], qty: r[2] - r[1] }))
    .filter(a => a.qty !== 0);
}
```

Some choices in there, and why:

- **The message quotes the value with** `JSON.stringify`**.** `type "Out " is not In, Out or Adjust` shows the trailing space. Without the quotes, the message would read `type Out is not In, Out or Adjust` and look like a bug in the check.
- **Lower-case** `in` **is flagged too.** I did not test whether Sheets' criteria matching ignores case. The check wants the exact dropdown values, so it does not matter.
- **A double entry is a warning, not a deletion.** Same day, same SKU, Type, Qty and note. Two real deliveries of 80 mailer bags on one day with the same note would also match, so the script names both rows and a person decides.
- **SKU comparison goes through** `String()`**.** A SKU typed as `1001` in Items is a number in `getValues()`, and the same code picked from a dropdown can arrive as text.
- **Days are compared in the script's time zone.** A Form timestamp at 01:00 in Istanbul is the previous day in UTC. The tests run in three time zones for that reason.

Block 2 replaces the guide's `emailLowStock`. It keeps the low-stock lines and adds four kinds of line the original could not produce.

```javascript
// ---- Block 2: the daily check and the low-stock email

function readLedger_() {
  const ss = SpreadsheetApp.getActive();
  const items = ss.getSheetByName('Items')
    .getDataRange().getValues().slice(1)
    .filter(r => r[0] !== '');
  const moves = ss.getSheetByName('Movements')
    .getDataRange().getValues().slice(1);
  const problems = ledgerProblems_(moves, items.map(r => r[0]));
  return { items: items, problems: problems };
}

function emailLowStock() {
  const { items, problems } = readLedger_();
  const lines = [];
  items.forEach(([sku, name, reorderAt, inStock]) => {
    if (typeof inStock !== 'number') {
      lines.push(`${name} (${sku}): balance cell is ${show_(inStock)}`);
    } else if (inStock < 0) {
      lines.push(`${name} (${sku}): ${inStock}, sold more than logged`);
    } else if (typeof reorderAt !== 'number') {
      lines.push(`${name} (${sku}): no reorder level set`);
    } else if (inStock <= reorderAt) {
      lines.push(`${name} (${sku}): ${inStock} left, ` +
        `reorder at ${reorderAt}`);
    }
  });
  if (problems.length) {
    lines.push('', `${problems.length} Movements row problem(s). ` +
      'The balances above do not include these rows correctly:');
    problems.slice(0, 20).forEach(p =>
      lines.push(`row ${p.row}: ${p.what}`));
  }
  if (!lines.length) return;
  MailApp.sendEmail(
    Session.getEffectiveUser().getEmail(),
    `Stock check: ${lines.length} line(s)`,
    lines.join('\n')
  );
}
```

The original filters on `inStock <= reorderAt`. That comparison is fine for two numbers and quietly wrong for anything else. A balance cell showing `#REF!` gives `false`, so the item disappears from the email. An item added to Items without the balance formula has an empty cell, and the original prints `Packing foam (PF-700): left, reorder at 10`. Both are now named for what they are. A negative balance gets its own line, because it means more went out than was logged, which is a different job from reordering.

On the invented month, the new email lists the five rows by number. It does not guess the true balance. The rows are wrong in five different ways, and only the person who packed the boxes knows whether `8 pcs` meant 8.

![](https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/26b0517d-fdf2-429d-99e4-76bcfe731393.png align="center")

## The count that adjusted in the wrong direction

The guide's Count tab pulls the system balance with a live formula, you type what you counted next to it, and each non-zero variance is posted as an Adjust row. The steps are correct. The timing is not, if the shop keeps working while the count happens.

In the test, `GL-600` showed 20 boxes of gloves when the count started at 09:00. The person counting found 18. At 11:00 someone packed an order and logged 5 out. At 16:00 the variance was posted. By then the live system figure was 15, so the variance read 18 minus 15, which is +3. The ledger moved from 15 to 18. The shelf held 13.

The correct adjustment is the count minus the system figure at the moment of the count: 18 minus 20, so -2. Block 3 freezes that moment. `startCount` copies each balance into the Count tab as a plain value and stamps the time in the header. `postCount` posts counted minus frozen, then marks the header so the same count cannot be posted twice.

```javascript
// ---- Block 3: guards, count snapshot, trigger

function installGuards() {
  const ss = SpreadsheetApp.getActive();
  const moves = ss.getSheetByName('Movements');
  const items = ss.getSheetByName('Items');
  const rule = () => SpreadsheetApp.newDataValidation()
    .setAllowInvalid(false);
  moves.getRange('B2:B').setDataValidation(rule()
    .requireValueInRange(items.getRange('A2:A'), true).build());
  moves.getRange('C2:C').setDataValidation(rule()
    .requireValueInList(TYPES, true).build());
  moves.getRange('D2:D').setDataValidation(rule()
    .requireFormulaSatisfied(
      '=AND(ISNUMBER(D2),IF(C2="Adjust",D2<>0,D2>0))')
    .build());
  ScriptApp.getProjectTriggers()
    .filter(t => t.getHandlerFunction() === 'emailLowStock')
    .forEach(t => ScriptApp.deleteTrigger(t));
  ScriptApp.newTrigger('emailLowStock')
    .timeBased().everyDays(1).atHour(7).create();
}

// Run just before counting: freezes each balance as a plain value.
function startCount() {
  const ss = SpreadsheetApp.getActive();
  const items = ss.getSheetByName('Items')
    .getDataRange().getValues().slice(1)
    .filter(r => r[0] !== '');
  const count = ss.getSheetByName('Count');
  count.clearContents();
  count.getRange(1, 1, 1, 4).setValues(
    [['SKU', 'System at start', 'Counted', 'Started ' +
      new Date().toISOString()]]);
  if (!items.length) return;
  count.getRange(2, 1, items.length, 2)
    .setValues(items.map(r => [r[0], r[3]]));
}

function postCount() {
  const ss = SpreadsheetApp.getActive();
  const count = ss.getSheetByName('Count');
  const head = String(count.getRange(1, 4).getValue());
  if (head.indexOf('Started ') !== 0) {
    throw new Error('Run startCount first, or this count was posted.');
  }
  const rows = count.getDataRange().getValues().slice(1);
  const now = new Date();
  const adds = countAdjustments_(rows).map(a =>
    [now, a.sku, 'Adjust', a.qty, 'cycle count ' + head.slice(8, 18)]);
  if (adds.length) {
    const moves = ss.getSheetByName('Movements');
    moves.getRange(moves.getLastRow() + 1, 1, adds.length, 5)
      .setValues(adds);
  }
  count.getRange(1, 4).setValue('Posted ' + now.toISOString());
}
```

`installGuards` adds the three rules the guide describes, plus the missing one for Qty: a number, above zero for In and Out, anything but zero for Adjust. It calls `setAllowInvalid(false)` on purpose. Google's reference for `setAllowInvalid` says "The default for new data validation rules is true", which means a rule created from a script only shows a warning unless you say otherwise.

It also replaces any earlier `emailLowStock` trigger instead of adding a second one. Running the setup function twice would otherwise send two emails every morning.

## How it drifts after a few months

- **The Form's SKU list stays as it was on launch day.** The Form's dropdown options live inside the Form. A SKU added to Items does not appear there, so staff pick the closest code or type it into the note. The check catches the unknown SKU; it cannot catch a wrong but valid one.
- **The email belongs to whoever created the trigger.** Google's trigger guide says "Installable triggers always run under the account of the person who created them." If that person leaves and their account is removed, the morning email stops and nobody receives a message saying so. Run `installGuards` from an account the business keeps.
- **Reorder levels freeze at their first value.** A level set in a quiet month is too low by the busy one. The email cannot tell you that; a quarterly look at the Last movement column next to the levels can.
- **The same item says Reorder every morning until the delivery arrives.** There is no "on order" state in this ledger. After a week of the same line, people stop reading the email, including the problem rows under it. If that happens, an On order column that the email skips is the next thing to add.

## What I tested, and what I did not

Measured, in Node 24 with a mocked SpreadsheetApp, MailApp, Session and ScriptApp:

- `node test.js`: 50 of 50 tests pass in `TZ=UTC`, `Europe/Istanbul` and `America/Los_Angeles`. Nine of them pin the guide's original behaviour, including the silent email and the +3 adjustment.
- 48 deliberate breakages of the three blocks (a removed check, a flipped comparison, a wrong column), and every one of the 48 made at least one test fail.
- The code blocks in this article were extracted back out of the text and run through the same tests.

Not measured:

- **A live Google Sheet.** The mock recomputes the balance the way the guide describes SUMIFS: exact match on SKU and Type, numbers only in Qty. I modelled that text such as `8 pcs` is left out of the sum. I did not open Sheets and check it.
- **Whether Sheets compares case-sensitively** in SUMIFS criteria. No mistake in the test depends on it.
- **How data validation treats pasted values and Form responses.** The check does not rely on validation, which is why it exists.
- **The Form itself.** No Form was created; Form rows were modelled as plain rows with timestamps.

## The takeaway

A ledger with a SUMIFS balance never crashes on a bad row. It leaves the row out and shows a confident number, and every alert built on that number inherits the mistake. Keep the formula, and add a check that lists every row it cannot read. The guide with the full ledger layout, the Count tab and the Form setup is [on the MageSheet blog](https://magesheet.com/blog/google-sheets-inventory-tracker-stock-in-out?utm_source=hashnode&utm_medium=social&utm_campaign=google-sheets-inventory-tracker-stock-in-out). The kit version of the same problem, where two bundles count one shared part twice, is in [Two Kits, One Shared Part](https://dev.to/hayrullahkar/two-kits-one-shared-part-the-stock-your-sheet-counts-twice-1e9a), and supplier lead times and safety stock for the alert are in [preventing stockouts with automated alerts](https://magesheet.com/blog/preventing-stockouts-automated-alerts?utm_source=hashnode&utm_medium=social&utm_campaign=google-sheets-inventory-tracker-stock-in-out).

---

*Drafted with AI help; the code was run and tested, and every number comes from those tests.*