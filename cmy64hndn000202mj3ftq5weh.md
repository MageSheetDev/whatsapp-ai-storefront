---
title: "Can One Google Account Run All Your Apps Script Automations? Add Up the Quotas First"
seoTitle: "Apps Script Quotas: Will Your Automations Fit One Account?"
seoDescription: "Apps Script quotas are per account, not per script. A Google Sheet and two tested code blocks that add up your planned jobs before you build them."
datePublished: 2026-12-27T17:29:08.478Z
cuid: cmy64hndn000202mj3ftq5weh
slug: apps-script-quota-plan-before-you-build
canonical: https://magesheet.com/blog/google-apps-script-examples
cover: https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/20f322c5-6052-49ab-a5f6-ab6832644090.jpg
ogImage: https://cdn.hashnode.com/uploads/og-images/69f77ba076c1469ba4cc3db6/662a67d4-9020-4c6d-955c-6df514646fff.jpg
tags: automation, google-sheets, small-business, google-apps-script, magesheet

---

In February 2021 someone asked on Stack Overflow why a script that never ran longer than four minutes kept getting stopped. "My code runs in 1 to max. 4 minutes, once every 30 minutes," the question says. The error was `Service using too much computer time for one day`, and the last line asks: "what is the TOTAL DAILY limit for all executions combined?" The [question](https://stackoverflow.com/questions/66412498/what-is-the-total-daily-limit-for-google-apps-script) had 9,167 views when I pulled it from the Stack Exchange API on 22 December 2026.

The accepted answer is one row of Google's quota table: on a consumer account, triggers get 90 minutes of runtime a day. Once every 30 minutes is 48 runs. At one minute each that is 48 minutes, and at four minutes it is 192. The script goes over the line at 113 seconds per run, and no single run comes near the six-minute cap that everyone watches.

The same arithmetic settles a bigger decision. The MageSheet catalogue of [15 Apps Script jobs for a small business](https://magesheet.com/blog/google-apps-script-examples?utm_source=hashnode&utm_medium=social&utm_campaign=google-apps-script-examples) lists follow-up digests, order syncs, invoices and payment reminders, and each of them fits in a free Google account. Whether the ones you pick fit together, in the one account that will own them, can be answered in a sheet before any of them is built. This post is that sheet and the two blocks of Apps Script behind it.

## Four daily totals that belong to the account

Google's [quota page](https://developers.google.com/apps-script/guides/services/quotas) lists dozens of limits. I read it on 22 December 2026; it says it was last updated on 3 September 2026. Four of the daily quotas are the ones the 15 jobs draw on:

| Daily quota | Consumer account ([gmail.com](http://gmail.com)) | Google Workspace account |
| --- | --- | --- |
| Triggers total runtime | 90 min | 6 hr |
| Email recipients (for example, with MailApp) | 100 | 1,500 |
| Documents created | 250 | 1,500 |
| URL Fetch calls | 20,000 | 100,000 |

One sentence on that page matters more than any row: "Quotas are per user and reset 24 hours after the first request." Per user means the account that owns the triggers, across every project it owns. A reminder script in one spreadsheet and an invoice script in another send from the same 100 recipients.

One more limit is per run, not per day: 6 minutes per execution on both account types. A job that needs longer has to be split into batches that save their place, which the [guide to the 6-minute limit](https://magesheet.com/blog/apps-script-6-minute-limit?utm_source=hashnode&utm_medium=social&utm_campaign=google-apps-script-examples) walks through.

## One row for every job you are considering

Add a tab named `Jobs` with eight columns. Column B is a checkbox (Insert, then Checkbox). The nine rows below are my example. The volumes are invented for a ten-person business, and the number in brackets is the job's number in the catalogue.

| Job | Build | Runs on | Runs per day | Seconds per run | Recipients per day | Docs per day | Fetch calls per day |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Follow-up digest (1) | ticked | trigger | 1 | 20 | 3 | 0 | 0 |
| Booking web app (4) | ticked | web app | 12 | 3 | 12 | 0 | 0 |
| Low-stock alert (5) | ticked | trigger | 24 | 15 | 4 | 0 | 0 |
| Order sync (6) | ticked | trigger | 96 | 25 | 0 | 0 | 192 |
| Invoices (9) | ticked | trigger | 1 | 150 | 30 | 30 | 0 |
| Weekly report (11) | ticked | trigger | 1 | 40 | 5 | 0 | 0 |
| Payment reminders (12) | ticked | trigger | 1 | 90 | 60 | 0 | 0 |
| Contracts (13) | ticked | manual | 5 | 30 | 5 | 5 | 0 |
| AI email tagging (15) | ticked | trigger | 48 | 40 | 0 | 0 | 480 |

`Runs on` is `trigger`, `web app` or `manual`. Only trigger rows are added to the runtime line, because that quota is named "Triggers total runtime". Recipients, documents and fetch calls are counted whatever starts the run. `Seconds per run` is a guess until the job exists. Once it runs, replace the guess with the durations in the project's Executions list.

## Add up the ticked rows against both account types

The first block is plain JavaScript with no Google service in it, so it can be tested outside Google.

```javascript
// Google's published Apps Script quotas, read on 22 Dec 2026
// (the page says "Last updated 2026-09-03"). Google can change
// them without notice, so compare with the page before trusting
// a plan.
const QUOTAS = {
  consumer: {
    runtimeMin: 90, recipients: 100, docs: 250, fetches: 20000,
  },
  workspace: {
    runtimeMin: 360, recipients: 1500, docs: 1500, fetches: 100000,
  },
};
const RUN_LIMIT_SEC = 360;  // 6 min per execution, both accounts
const TIGHT = 0.7;          // my margin, not a Google number

function num_(v) {
  return typeof v === 'number' && isFinite(v) && v >= 0 ? v : NaN;
}

// One row of the Jobs tab -> what that job uses in a day.
// A:H = job, build, runs on, runs per day, seconds per run,
//       recipients per day, docs per day, fetch calls per day
function usage_(row) {
  const name = String(row[0]).trim();
  const n = row.slice(3, 8).map(num_);
  if (n.length < 5 || n.some(isNaN)) {
    return { name: name, error: 'D:H must be numbers, 0 or more' };
  }
  const kind = String(row[2]).trim().toLowerCase();
  return {
    name: name,
    secsPerRun: n[1],
    // only trigger runs draw on "Triggers total runtime"
    runtimeMin: kind === 'trigger' ? n[0] * n[1] / 60 : 0,
    recipients: n[2],
    docs: n[3],
    fetches: n[4],
  };
}

function plan_(rows, account) {
  const limits = QUOTAS[account];
  const picked = rows.filter(r => r[1] === true).map(usage_);
  const jobs = picked.filter(j => !j.error);
  const lines = Object.keys(limits).map(key => {
    const used = jobs.reduce((sum, j) => sum + j[key], 0);
    const top = jobs.slice().sort((a, b) => b[key] - a[key])[0];
    const share = used / limits[key];
    return {
      quota: key,
      used: used,
      limit: limits[key],
      share: share,
      status: share > 1 ? 'OVER' : share >= TIGHT ? 'TIGHT' : 'ok',
      biggest: used > 0 ? top.name : '',
    };
  });
  return {
    account: account,
    lines: lines,
    tooLong: jobs.filter(j => j.secsPerRun > RUN_LIMIT_SEC)
      .map(j => j.name),
    unread: picked.filter(j => j.error).map(j => j.name),
  };
}
```

Three choices in that block are deliberate. A blank cell is an error and not a zero: `usage_` refuses the row and the plan names it, because a half-filled row that counts as nothing makes every total look better than it is. A total that lands exactly on the limit is `TIGHT` and not `OVER`, since 100 recipients out of 100 is allowed. And `TIGHT` starts at 70%. That margin is mine, not Google's, and it is there because every input is an estimate.

The second block reads the `Jobs` tab and writes a `Plan` tab. It changes nothing else in the file.

```javascript
// Reads the Jobs tab, writes the Plan tab. Run it from the editor
// or a menu; it changes nothing except the Plan tab.
function planQuotas() {
  const ss = SpreadsheetApp.getActive();
  const rows = ss.getSheetByName('Jobs').getDataRange()
    .getValues().slice(1);
  const out = [['Account', 'Quota', 'Used per day', 'Limit',
    'Share %', 'Status', 'Biggest user']];
  let last;
  ['consumer', 'workspace'].forEach(account => {
    last = plan_(rows, account);
    last.lines.forEach(l => out.push([
      account, l.quota, Math.round(l.used * 10) / 10, l.limit,
      Math.round(l.share * 100), l.status, l.biggest,
    ]));
  });
  last.tooLong.forEach(name => out.push([
    'both', 'single run', name, RUN_LIMIT_SEC + ' s', '',
    'OVER', name,
  ]));
  last.unread.forEach(name => out.push([
    'both', 'row not counted', name, '', '', 'FIX ROW', name,
  ]));
  const tab = ss.getSheetByName('Plan') || ss.insertSheet('Plan');
  tab.clearContents();
  tab.getRange(1, 1, out.length, out[0].length).setValues(out);
}
```

## Nine jobs: each one fits alone, together one line is over

![](https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/2d588aa5-ff10-46c4-9a56-d3b7fcc84987.gif align="center")

Checked alone against the consumer limits, every one of the nine rows is `ok` on all four lines. Ticked together they use 83 of the 90 trigger minutes, which is 92% and `TIGHT`, and 119 of the 100 recipients, which is `OVER`. Documents and fetch calls are nowhere near: 35 of 250 and 672 of 20,000. The plan also names the biggest user of each line. For runtime it is the order sync, a 25-second job that takes 40 of the 83 minutes because it runs 96 times a day. For recipients it is the payment reminders, 60 of the 119.

Against Workspace limits the same nine rows sit at 23% of runtime and 8% of recipients.

So with these volumes the question is not whether Apps Script can do the nine jobs. It is which of three smaller changes to make, and the sheet prices each one before any code exists. I changed three rows: the order sync runs every 30 minutes instead of every 15, the AI tagging runs hourly instead of every 30 minutes, and the payment reminders go out through an email provider's API, which costs 60 fetch calls and no MailApp recipients. The consumer plan then reads 47 of 90 minutes and 59 of 100 recipients, with all four lines `ok`.

## When a line says OVER, in the order I try things

![](https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/39b4c997-45d0-4611-8445-1e931f761421.png align="center")

1. **Run it less often.** Halving how often a job runs halves its share of the runtime line. Ask whoever uses the result whether 30 minutes is different from 15 for them.
2. **Move the work off the line that is over.** Mail can go through a provider, and documents can be made when someone asks for one, not in a nightly batch for everyone.
3. **Move the owner.** If the triggers belong to a Workspace account, 90 minutes becomes 6 hours and 100 recipients become 1,500. Pick an account that does not leave when a person does.
4. **Leave the job out for now.** A plan with seven jobs that all run beats one with nine where the last trigger of the day fails.

Some jobs should not get a row at all. If the work has to react in real time at high volume, serve many outside users who each need a login and private data, run offline on phones, or run longer than six minutes in one piece that cannot be split, it needs a database-backed app. The [signs you have outgrown Google Sheets](https://magesheet.com/blog/outgrown-google-sheets-signs?utm_source=hashnode&utm_medium=social&utm_campaign=google-apps-script-examples) cover that side of the decision.

## How far to trust the Plan tab

I ran both blocks in Node against a mocked spreadsheet: 55 tests, all passing. Five of them read the limits out of a saved copy of Google's page and compare them with the constants in the code, so a mistyped limit fails a test. Then I broke the code on purpose in 52 places, one at a time, and the tests caught all 52.

None of it ran in a live Google account. The plan is a sum of estimates, and these are the parts I could not check:

- Google's page does not say whether web app or manual runs draw on a daily runtime total of their own. It only says triggers "have a lower daily limit than scripts executed manually". The plan leaves that runtime out, so it can understate.
- The recipient figures on the page carry an asterisk, and I could not find the footnote it points to. The page also says trial accounts have additional limits.
- The plan ignores the smaller limits on the same page, such as 20 triggers per user per script and 30 simultaneous executions per user.

A plan like this also drifts after the day it is made:

- Volumes grow. The order count behind a 25-second sync in spring is not the December one, so re-run the plan with real durations every month or so.
- Someone adds a tenth trigger under the same account and no row for it. The plan only knows its rows; a log of real runs is the measurement, and this sheet is the estimate.
- Google changes a number. The page says quotas are "subject to elimination, reduction, or change at any time, without notice", which is why the constants carry the date I read them.
- The window is 24 hours from the first request, not a calendar day, so a late burst and an early one the next morning can land in the same window.

Choose the jobs first, add them up for the account that will own them, and build after that. The catalogue itself, all 15 jobs with what each one typically replaces, is on the [MageSheet blog](https://magesheet.com/blog/google-apps-script-examples?utm_source=hashnode&utm_medium=social&utm_campaign=google-apps-script-examples).

---

*Drafted with AI help; the code was run and tested, and every number comes from those tests.*