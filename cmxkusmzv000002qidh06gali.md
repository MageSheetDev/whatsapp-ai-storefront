---
title: "Google Sheets Nightly Backup: Promised 30 Copies, Kept 72 in 62 Folders"
seoTitle: "Apps Script Sheet Backup: 30 Copies Promised, 72 Kept"
seoDescription: "A nightly Google Sheets backup script stopped pruning after a rename and a second click. Tested Apps Script fix with one owner and ID markers."
datePublished: 2026-12-12T20:14:35.332Z
cuid: cmxkusmzv000002qidh06gali
slug: apps-script-nightly-backup-owner-check
canonical: https://magesheet.com/blog/apps-script-triggers-guide
cover: https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/d4187a68-392e-46ed-a80a-481ba6c461dd.jpg
ogImage: https://cdn.hashnode.com/uploads/og-images/69f77ba076c1469ba4cc3db6/b2b6f38f-a74e-4ff0-bf6c-e04263d710c3.jpg
tags: automation, google-sheets, google-apps-script, google-drive, magesheet

---

Our [guide to Apps Script triggers](https://magesheet.com/blog/apps-script-triggers-guide?utm_source=hashnode&utm_medium=social&utm_campaign=apps-script-triggers-guide) ends its time-driven section with a free script that most business sheets could use: every night between 2 and 3 a.m. it saves a dated copy of the spreadsheet in a Drive folder and "keeps the newest 30 copies". It is 50 lines, it adds a Backups menu, and running setup again is safe because it removes the old schedule before making a new one.

Before recommending it to more people, I ran it unchanged against a mocked Drive for 40 to 60 nights. With one person and a sheet whose name never changes, it does exactly what it says: 30 copies, one folder, no errors. Two ordinary things broke that promise, and neither produced an error message anywhere:

- **The sheet was renamed.** The old copies stopped being cleaned up. After 30 more nights there were 60 copies instead of 30.
- **A colleague clicked "Turn on nightly backup" in the menu.** Thirty nights later there were 62 folders called "Sheet backups", 72 copies split between two people's Drives, and nothing had been moved to the trash since that click.

![](https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/56dcf2bc-2b62-4df4-8966-3ad3ec4b266c.gif align="center")

All of this is invented data run against mocked Apps Script services in Node, not a live Drive. The rules the mock follows are quoted from Google's reference pages below, and the last section lists what the tests do and do not prove.

## Rename the sheet, and the old copies stay

The script finds its own copies by name. Each copy is called `<sheet name> backup <date>`, and `prune` trashes files in the folder whose name starts with `<sheet name> backup` . That keeps it from ever touching an unrelated file, which is a good instinct.

It also means the script forgets every copy made under the old name. A sheet called `Orders 2026` that becomes `Orders` in December starts a second set of copies with a different prefix. The new set is pruned to 30. The old set is never looked at again.

| Night | Sheet name | Copies with the old name | Copies with the new name | Copies in the folder | Storage at 5 MB each |
| --- | --- | --- | --- | --- | --- |
| 30 | `Orders 2026` | 30 | 0 | 30 | 150 MB |
| 31 | renamed to `Orders` | 30 | 1 | 31 | 155 MB |
| 60 | `Orders` | 30 | 30 | 60 | 300 MB |

Nothing breaks and nothing warns. The folder just keeps growing at the old rate on top of the new one, and the article's own storage note (a 5 MB sheet kept 30 times is 150 MB) quietly doubles.

## A second person turns on the backup

The menu the script adds has a "Turn on nightly backup" item, and anyone who can edit the sheet sees it. In the mock, the owner set up the backup on day one. On night 10 a colleague, Ana, opened the sheet, saw the menu and clicked it. Three documented rules then combine.

First, `setup` deletes old `backup` triggers before creating a new one, but `ScriptApp.getProjectTriggers()` returns, in Google's words, "the current user's triggers". Ana's run cannot see the owner's trigger, so it does not remove it. Now there are two, one per person, and each runs as the person who created it. The earlier [morning summary post](https://dev.to/hayrullahkar/apps-script-vs-office-scripts-the-morning-summary-that-emailed-twice-cjk) covers what two triggers do to an email; here they do something worse to the folder.

Second, the script stores the folder's ID in script properties, which Google describes as "shared by all users". Both people's runs read and write the same `folderId`.

Third, the folder lives in the owner's My Drive and was never shared with Ana. `DriveApp.getFolderById()` "throws a scripting exception if the folder does not exist or the user does not have permission to access it". The script's `catch` has the comment `folder deleted: make a new one`, and it treats both cases the same way. Ana's run creates a new "Sheet backups" folder in her own Drive and overwrites `folderId` with its ID.

The next night, the owner's trigger reads Ana's folder ID, cannot open it, creates a new folder and overwrites the ID. Ana's trigger then cannot open the owner's new folder, so it creates another one. Every night produces two new folders with one copy each. `prune` only ever looks at the current folder, finds one copy, and has nothing to trash.

| After 30 more nights (night 40) | Result in the mock |
| --- | --- |
| Triggers for `backup` | 2, one per person |
| Folders called "Sheet backups" | 62 |
| Copies kept (promised 30) | 72 |
| Copies in the owner's Drive / Ana's Drive | 41 / 31 |
| Copies in the original folder | 11, unchanged since night 10 |
| Files moved to the trash | 0 |
| Errors or failure emails | 0 |

From the owner's side, the original folder looks fine. It simply stops changing at 11 copies, and the newest copies end up in folders the owner has never opened. Ana's Drive fills with copies of a sheet she may not know she is backing up. No run fails, so no failure email is sent.

## The fix: one owner, and copies marked by ID

I kept the shape of the script and changed two ideas. A copy is recognised by a marker in its description that holds the sheet's ID, so renaming the sheet does not matter. And only one account runs the backups: `setup` records who that is, and everyone else is refused with a message that names them.

Block 1 is plain JavaScript with no Google services, so the same functions run in Node tests and in Apps Script.

```javascript
// Pure helpers: no Google services, so they run in Node tests too.
const MARK = 'sheet-backup-of:';  // goes in each copy's description

// Which copies to trash: only files marked as backups of this sheet,
// newest first, everything after the first `keep`.
function backupsToTrash_(files, sheetId, keep) {
  return files
    .filter(f => f.description === MARK + sheetId)
    .sort((a, b) => b.created - a.created)
    .slice(Math.max(keep, 1))
    .map(f => f.id);
}

// One person runs the backups. Returns '' when `me` may go ahead.
// `claiming` is true only for setup(), which records the owner.
function ownerProblem_(owner, me, claiming) {
  if (!me) return 'Cannot read your email address, so backups ' +
    'cannot tell who is running them. Nothing was copied.';
  if (!owner && !claiming) return 'Nobody owns the backups yet. ' +
    'Run setup once from the account that should own them.';
  if (owner && owner !== me) return 'Nightly backups already run ' +
    'as ' + owner + '. Ask them to run releaseBackups() first.';
  return '';
}

// Hours since the last backup, or null when there was never one.
function hoursSince_(iso, now) {
  if (!iso) return null;
  return Math.floor((now - new Date(iso)) / 3600e3);
}
```

Some choices in there, and why:

- **The marker uses the spreadsheet ID, not the name.** The ID does not change when the sheet is renamed or moved, and a file whose description does not match exactly is never trashed, even if its name looks like a backup.
- `keep` **never goes below 1.** The article's `Math.max(KEEP, 1)` is there for the same reason: a typo of `0` should not empty the folder.
- **A blank email address is treated as a problem.** Google's `User.getEmail()` page says the address "may return a blank string" in some contexts. Without it the script cannot tell who is running, so it copies nothing.

Block 2 replaces `setup`, `backup` and the folder lookup.

```javascript
const FOLDER_NAME = 'Sheet backups';
const KEEP = 30;
const HOUR = 2;

function setup() {
  const props = PropertiesService.getScriptProperties();
  const me = Session.getEffectiveUser().getEmail();
  const problem = ownerProblem_(props.getProperty('owner'), me, true);
  if (problem) throw new Error(problem);
  props.setProperty('owner', me);
  ScriptApp.getProjectTriggers()
    .filter(t => t.getHandlerFunction() === 'backup')
    .forEach(t => ScriptApp.deleteTrigger(t));
  ScriptApp.newTrigger('backup').timeBased()
    .everyDays(1).atHour(HOUR).create();
  backup();
}

function backup() {
  const props = PropertiesService.getScriptProperties();
  const me = Session.getEffectiveUser().getEmail();
  const problem = ownerProblem_(props.getProperty('owner'), me, false);
  if (problem) {
    console.warn(problem);  // someone else's old trigger stops here
    return false;
  }
  const ss = SpreadsheetApp.getActive();
  const stamp = Utilities.formatDate(new Date(),
    ss.getSpreadsheetTimeZone(), 'yyyy-MM-dd HH-mm');
  const folder = backupFolder_(props);
  DriveApp.getFileById(ss.getId())
    .makeCopy(ss.getName() + ' backup ' + stamp, folder)
    .setDescription(MARK + ss.getId());
  prune_(folder, ss.getId());
  props.setProperty('lastBackup', new Date().toISOString());
  return true;
}

// Only the owner gets here, and the owner created the folder, so a
// failed lookup means it was deleted, not that access is missing.
function backupFolder_(props) {
  const id = props.getProperty('folderId');
  if (id) {
    try {
      const f = DriveApp.getFolderById(id);
      if (!f.isTrashed()) return f;
    } catch (e) { /* deleted by hand: make a new one */ }
  }
  const folder = DriveApp.createFolder(FOLDER_NAME);
  props.setProperty('folderId', folder.getId());
  return folder;
}

function prune_(folder, sheetId) {
  const files = [];
  const byId = {};
  const it = folder.getFiles();
  while (it.hasNext()) {
    const f = it.next();
    byId[f.getId()] = f;
    files.push({ id: f.getId(), description: f.getDescription(),
      created: f.getDateCreated().getTime() });
  }
  backupsToTrash_(files, sheetId, KEEP)
    .forEach(id => byId[id].setTrashed(true));
}
```

`backup` returns quietly with a `console.warn` when the account running it is not the owner. That matters for a trigger that already exists: Ana's leftover trigger from the old version keeps firing every night, but now it copies nothing and creates no folder, and the warning appears in her Executions list. A thrown error would also work, but it would send her a failure email every morning for a trigger she may not remember making.

Block 3 is the menu. "Back up now" goes through `backupNow`, which throws the same message instead of staying quiet, so a person clicking it sees why nothing happened. "Backup status" shows anyone with the sheet open who runs the backups and how long ago the last one finished. `releaseBackups` is for handing over: the owner runs it, their trigger is removed, and the next person runs `setup`.

```javascript
function onOpen() {
  SpreadsheetApp.getUi().createMenu('Backups')
    .addItem('Back up now', 'backupNow')
    .addItem('Turn on nightly backup', 'setup')
    .addItem('Backup status', 'backupStatus')
    .addToUi();
}

// From the menu, say why nothing happened instead of staying quiet.
function backupNow() {
  const props = PropertiesService.getScriptProperties();
  const me = Session.getEffectiveUser().getEmail();
  const problem = ownerProblem_(props.getProperty('owner'), me, false);
  if (problem) throw new Error(problem);
  backup();
}

// Anyone with the sheet open can see who runs the backups and when
// the last one happened, without opening the script editor.
function backupStatus() {
  const props = PropertiesService.getScriptProperties();
  const owner = props.getProperty('owner') || 'nobody yet';
  const last0 = props.getProperty('lastBackup');
  const hours = hoursSince_(last0, new Date());
  const last = hours === null ? 'never'
    : hours < 1 ? 'less than an hour ago' : hours + ' hours ago';
  const late = hours === null || hours > 36;
  SpreadsheetApp.getUi().alert('Backups run as ' + owner +
    '.\nLast backup: ' + last + '.' +
    (late ? '\nThat is late: ask ' + owner + ' to check.' : ''));
}

// The current owner runs this before someone else takes over.
// Their trigger is removed; the copies and folder stay where they are.
function releaseBackups() {
  const props = PropertiesService.getScriptProperties();
  const me = Session.getEffectiveUser().getEmail();
  const problem = ownerProblem_(props.getProperty('owner'), me, false);
  if (problem) throw new Error(problem);
  ScriptApp.getProjectTriggers()
    .filter(t => t.getHandlerFunction() === 'backup')
    .forEach(t => ScriptApp.deleteTrigger(t));
  props.deleteProperty('owner');
  props.deleteProperty('folderId');
}
```

![](https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/5b052ef8-d025-4547-8285-9339f711cd2f.png align="center")

## Moving from the article's script

If the article's version is already running, paste the three blocks over it and run `setup` once from the account that should own the backups. Until someone does, every `backup` run copies nothing and logs "Nobody owns the backups yet", which the tests check.

A trigger someone else created stays in their Triggers panel, because nobody else can see it or delete it. With the new code it does nothing except log a warning, so it is safe to leave, but it is cleaner if that person removes it.

Copies made by the old version have no marker, so the new code never trashes them. That is deliberate: they may sit in other people's folders, and a script that guesses which old files to delete is the kind of script this post is about. Delete them by hand once you have checked the new folder.

## What I measured and what I did not

Measured, with mocked `DriveApp`, `ScriptApp`, `PropertiesService` and `Session` in Node 24:

- 36 tests pass in three time zones (UTC, Europe/Istanbul, America/Los_Angeles). Nine of them pin the article's behaviour: the 30-copy promise holding for one owner, the 60 copies after a rename, and the 62 folders and 72 copies with two people.
- I broke the fixed code on purpose in 30 places, one change at a time. The tests caught all 30.
- The three code blocks were copied back out of this article and run again: same 36 of 36.

Not measured:

- A live Drive. The mock follows the reference pages quoted above, but I did not watch a real `getFolderById` fail for a second account.
- Whether Drive copies a file's description on `makeCopy`. The code sets the marker after the copy either way.
- Whether `Folder.getFiles()` returns trashed files. The mock leaves them out.
- The article's note about a linked Google Form being copied along with the sheet. Nothing here changes that.

## The takeaway

A backup script can only keep its promise about "the newest 30 copies" if it knows which files are its copies and who is allowed to make them. Ask both questions before you trust the count. The [full trigger guide on the MageSheet blog](https://magesheet.com/blog/apps-script-triggers-guide?utm_source=hashnode&utm_medium=social&utm_campaign=apps-script-triggers-guide) covers the rest: simple versus installable triggers, the quotas, and the usual reasons a trigger does not fire.

---

*Drafted with AI help; the code was run and tested, and every number comes from those tests.*