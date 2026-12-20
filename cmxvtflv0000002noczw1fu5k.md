---
title: "Google Drive Client Folders in Apps Script: The Run That Created Acme Twice"
seoTitle: "Apps Script Drive Folders: The Run That Made Acme Twice"
seoDescription: "A client folder script said re-running changes nothing, then made duplicates after an error, a 6-minute stop and two overlapping runs. Tested fix."
datePublished: 2026-12-20T12:21:55.665Z
cuid: cmxvtflv0000002noczw1fu5k
slug: google-drive-client-folders-in-apps-script-the-run-that-created-acme-twice
canonical: https://magesheet.com/blog/google-drive-automation-apps-script
cover: https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/d08774e8-289e-4f97-a718-6d0650ce16a7.jpg
ogImage: https://cdn.hashnode.com/uploads/og-images/69f77ba076c1469ba4cc3db6/5ab0cca1-5eb5-4d04-87b5-ba1596c18fd2.jpg
tags: automation, google-apps-script, google-drive, google-workspace, magesheet

---

Our [Google Drive automation guide](https://magesheet.com/blog/google-drive-automation-apps-script?utm_source=hashnode&utm_medium=social&utm_campaign=google-drive-automation-apps-script) opens with a script that turns a new row in a Clients sheet into a folder tree: one client folder, five numbered subfolders, the folder ID written back to the sheet. It says why: "the folder ID is the source of truth", the script "skips rows it has already handled", and "re-running it changes nothing for existing clients".

Before pointing more people at it, I ran it unchanged against a mocked Drive and sheet. On a clean run all of that is true: 3 clients, 15 subfolders, and a second run adds nothing. Then I made it fail the way scripts really fail, and the promise broke three different ways. Two of them throw an error once, and the next run finishes without a word about the duplicate it just made. The third never shows an error at all:

- **A Drive call failed halfway through one client.** After one re-run there were two folders for the same client, one of them with 2 of 5 subfolders.
- **The 6-minute limit hit during a backfill of 100 clients.** One client ended up with an empty folder and a second, full folder next to it.
- **Two runs overlapped.** The guide suggests a 15-minute trigger or a form-submit trigger. With both, the same client got two folders.

![](https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/44b48290-693c-46e0-9a96-20c8978d3f59.gif align="center")

A fourth problem is smaller. The invoice file name helper can print yesterday's date. All of this is invented data against mocked Apps Script services in Node, not a live Drive. The rules the mock follows come from Google's reference pages, quoted below, and the last section lists what the tests do and do not prove.

## What the script gets right

The original code does one thing in a careful order: it reads the whole sheet, skips any row that already has an ID, and for every other row it creates the client folder, then the five subfolders, then writes the ID. In the mock, with three clients and no failures, it produced 3 client folders with 5 subfolders each, wrote 3 IDs, and a second run created nothing.

The order is the problem. The ID is written last, and the ID is the only thing that tells the script a row is done.

## A failure between the folder and its ID

`createFolder` can throw, and Apps Script stops a run after 6 minutes whether the script is finished or not. Google's quota table lists the limit as "6 min / execution". Either way, the run ends somewhere in the middle of a row.

In the mock, the second client, "Birch & Co", got its folder and 2 of its 5 subfolders. Then the third `createFolder` call threw. The script had not reached the line that writes the ID, so column C stayed empty for that row. The next run read an empty ID and did what the code says: it created "Birch & Co" again.

| Folder after the re-run | Subfolders | Referenced by the sheet |
| --- | --- | --- |
| `Acme Ltd` | 5 of 5 | yes |
| `Birch & Co` (first, half-built) | 2 of 5 | no |
| `Birch & Co` (second) | 5 of 5 | yes |

The first Birch folder is never visited again, because nothing points to it. The sheet points to the second one. Anyone who opens Drive and searches for the client finds two folders with the same name, which is exactly what the guide's "store the ID, not the name" advice was meant to prevent. The trouble is that the ID was stored too late.

### The same thing on a backfill

The guide itself says the 6-minute limit "bites, and only on backfills". I tested that case with 100 clients and an assumed 1 second per Drive call. That timing is invented: I did not measure how long a real `createFolder` takes. With it, the script creates 6 folders per client, so a run is killed after about 60 clients.

In the mock, 60 rows had IDs when the run was killed. The 61st client had its folder but no subfolders and no ID. The re-run completed everything and left 101 folders for 100 clients: "Client 60" twice, one of them empty.

## Two runs at once

Under "Two details make this safe to run over and over", the guide says to run the script "on a 15-minute trigger or from an on form submit trigger". People often set up both. Google's reference page for `Lock` describes the problem it solves: it lets scripts "make sure that only one instance of the script executes a given section of code at a time", and it calls out triggers as the place this matters.

Without a lock, two executions can both read the sheet before either has written an ID. To test this I started a second run from inside the first run's first `createFolder` call, once. Both runs saw an empty ID for "Acme Ltd". There were two "Acme Ltd" folders afterwards, and the sheet kept only one ID. This is a simulation of overlap, not a measurement of how often real triggers overlap.

## Smaller things in the same script

**Status typos.** The check is `status === 'Closed'`, an exact match. In the mock, `closed` and `Closed` with a trailing space both got folders. A dropdown on the status column prevents it, but the script should not depend on someone adding one.

**The file name date.** The `fileName` helper formats the date with `Session.getScriptTimeZone()`. The `Session` reference page says that "spreadsheets have a separate time zone" and that zones differing from the script's "are a frequent source of scripting bugs". A date typed into a cell is midnight in the spreadsheet's zone. In the mock, a sheet in Europe/Istanbul with an invoice dated 24 November 2026 and a script set to America/Los_Angeles produced `2026-11-23 - Acme Ltd - Invoice 0142`. With matching zones it printed `2026-11-24`.

## The fix: finish what is half done

I kept the shape of the script and changed three things. The ID is saved right after the client folder is created and before any subfolder. A new column D says whether a row is finished. And any row that has an ID but is not finished gets only its missing subfolders added, never a second client folder.

Block 1 is plain JavaScript with no Google services, so the same functions run in Node tests and in Apps Script.

```javascript
const ROOT_ID = 'PASTE_CLIENTS_ROOT_FOLDER_ID';
const SUBFOLDERS = ['01 Contracts', '02 Invoices', '03 Deliverables',
  '04 From client', '99 Internal'];
// Clients sheet: A name, B status, C folder ID, D state ("ready")

function cleanName_(name) {
  return String(name || '').replace(/\s+/g, ' ').trim();
}

function isClosed_(status) {
  return String(status || '').trim().toLowerCase() === 'closed';
}

// 'skip', 'create' (no ID yet) or 'finish' (ID saved, tree not ready)
function planRow_(row) {
  if (!cleanName_(row[0]) || isClosed_(row[1])) return 'skip';
  if (!String(row[2] || '').trim()) return 'create';
  return String(row[3]).trim() === 'ready' ? 'skip' : 'finish';
}

function missingNames_(wanted, existing) {
  const have = existing.map(n => String(n).trim());
  return wanted.filter(n => have.indexOf(n) === -1);
}
```

Some choices in there, and why:

- `planRow_` **returns one of three words.** `create` means no ID yet, `finish` means an ID with no `ready` in column D, `skip` means done, closed or nameless.
- `isClosed_` **ignores case and spaces,** so `closed` and `Closed` behave like `Closed`.
- `cleanName_` **collapses repeated spaces.** A cell with only spaces becomes an empty name and the row is skipped.

Block 2 replaces `createClientFolders`.

```javascript
const BUDGET_MS = 4.5 * 60 * 1000;

function createClientFolders() {
  const lock = LockService.getScriptLock();
  if (!lock.tryLock(10000)) return;       // another run is going
  const start = Date.now();
  try {
    const sheet = SpreadsheetApp.getActive().getSheetByName('Clients');
    const rows = sheet.getDataRange().getValues();
    const root = DriveApp.getFolderById(ROOT_ID);
    for (let i = 1; i < rows.length; i++) {
      if (Date.now() - start > BUDGET_MS) break;   // next run continues
      const plan = planRow_(rows[i]);
      if (plan === 'skip') continue;
      try {
        let client;
        if (plan === 'create') {
          client = root.createFolder(cleanName_(rows[i][0]));
          sheet.getRange(i + 1, 3).setValue(client.getId());
          SpreadsheetApp.flush();     // ID is saved before subfolders
        } else {
          const id = String(rows[i][2]).trim();
          client = DriveApp.getFolderById(id);
        }
        addMissingSubfolders_(client);
        sheet.getRange(i + 1, 4).setValue('ready');
      } catch (e) {
        sheet.getRange(i + 1, 4).setValue('Problem: ' + e.message);
      }
    }
  } finally {
    lock.releaseLock();
  }
}

function addMissingSubfolders_(client) {
  const names = [];
  const it = client.getFolders();
  while (it.hasNext()) names.push(it.next().getName());
  missingNames_(SUBFOLDERS, names).forEach(n => client.createFolder(n));
}
```

What changed and why:

- `LockService.getScriptLock()` makes a second run return at once if one is already going. The lock is released in `finally`, so an error cannot leave it held.
- **The run stops at 4.5 minutes,** between rows, and the next trigger continues. In the mock, a 100-client backfill took 3 runs: 276 seconds with 46 clients ready, 276 seconds with 92, then 48 seconds with all 100. There were 100 folders and 100 distinct names. The 276 comes from the invented 1 second per call: a row that starts before the 270-second mark is allowed to finish.
- **One failing row does not stop the others.** The error text goes into column D as `Problem: ...`, and the next run picks that row up as `finish`.
- `addMissingSubfolders_` **reads what exists first.** A folder with 2 of 5 subfolders gets the other 3, and one that already has all 5 is left alone.

Block 3 is the file name helper.

```javascript
function fileName(client, type, date) {
  const tz = SpreadsheetApp.getActive().getSpreadsheetTimeZone();
  const d = Utilities.formatDate(date, tz, 'yyyy-MM-dd');
  return [d, client, type].join(' - ');  // 2026-11-24 - Acme - Inv 7
}
```

![](https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/3fb69b62-eb20-4a32-9344-48a0c2539d83.png align="center")

## Moving from the guide's script

Paste the three blocks over the old script, add a header `State` in D1, and leave the rest of the sheet alone. Every existing client has an ID and an empty column D, so the first run treats each as `finish`, reads its subfolders once, and writes `ready`. In the mock, a client created by the old script was left exactly as it was: same ID, same folder count, `ready` in column D.

A row whose folder was deleted in Drive gets `Problem: ...` in column D instead of a new folder, because the stored ID is still the source of truth. The mock confirms that nothing is created in that case. Whether to recreate it is a decision for a person.

On a big sheet, that first run is a backfill, so expect it to take several 15-minute runs. See the [6-minute limit guide](https://magesheet.com/blog/apps-script-6-minute-limit?utm_source=hashnode&utm_medium=social&utm_campaign=google-drive-automation-apps-script) for how to size the batch.

## What I measured and what I did not

Measured, with mocked `SpreadsheetApp`, `DriveApp`, `LockService`, `Utilities` and `Session` in Node 24:

- 38 tests pass in three time zones (UTC, Europe/Istanbul, America/Los_Angeles). Nine of them pin the guide's behaviour: the clean run, the failed subfolder, the killed backfill, the overlap, the status typos and the date.
- I broke the fixed code on purpose in 33 places, one change at a time. The tests caught all 33.
- The three code blocks were copied back out of this article and run again: same 38 of 38.

Not measured:

- A live Drive. The mock follows the reference pages quoted above, but I did not watch a real `createFolder` fail or a real run reach the 6-minute limit.
- How long a real `createFolder` takes. The 1 second is an assumption, and the 3-run backfill depends on it.
- How often real triggers overlap. The overlap test is a second run started on purpose.
- A failure in the short gap between `createFolder` returning and the ID being written. The fix shrinks that gap to one call and does not remove it.
- What `createFolder` does with an empty or very long name, and the guide's sharing, expiry, shared-drive and audit code. None of it is in these tests.

## The takeaway

A script that says "re-running changes nothing" has to be safe to stop at any line, not only at the end. Write the ID first, record when a row is finished, and let the next run finish what the last one started. The [full Drive automation guide on the MageSheet blog](https://magesheet.com/blog/google-drive-automation-apps-script?utm_source=hashnode&utm_medium=social&utm_campaign=google-drive-automation-apps-script) covers the rest: sharing and expiring access, shared drives, quotas and the free sharing audit script.

---

*Drafted with AI help; the code was run and tested, and every number comes from those tests.*