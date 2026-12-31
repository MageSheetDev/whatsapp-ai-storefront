---
title: "Magento Bulk API Returned 202 Accepted, but No Price Has Changed Yet"
seoTitle: "Magento Bulk API: 202 Accepted Is Not Updated"
seoDescription: "Magento answers 202 before any price changes. Store the bulk_uuid, read detailed-status, and write the real result per SKU back to Google Sheets."
datePublished: 2026-12-31T18:09:56.396Z
cuid: cmybvpivd000102qca412fwtr
slug: magento-async-bulk-202-accepted-not-updated
canonical: https://magesheet.com/blog/trigger-magento-api-from-sheets
cover: https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/c899f203-e0f8-4007-9187-5aab4fbc249f.jpg
ogImage: https://cdn.hashnode.com/uploads/og-images/69f77ba076c1469ba4cc3db6/56a1471b-d5f5-45ce-af12-7b918ea9eee7.jpg
tags: ecommerce, google-sheets, magento, google-apps-script, magesheet

---

You send six price changes from a Google Sheet to Magento's bulk API. The answer is HTTP 202, every item says `accepted`, and the obvious next line of code writes "Done" into the sheet. At that moment not one price in the store has changed.

![](https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/fa9e2123-98bd-4177-91a4-f50094f48ef8.gif align="center")

`accepted` describes the queue and not the product. Adobe's [bulk endpoints page](https://developer.adobe.com/commerce/webapi/rest/use-rest/bulk-endpoints/) says the response "indicates whether the call successfully added each request to the message queue". Its own example sends the same new customer twice, gets `accepted` for both, and notes that the duplicate "will fail". On the [asynchronous endpoints page](https://developer.adobe.com/commerce/webapi/rest/use-rest/asynchronous-web-endpoints/) the `status` field is "Reserved for future use. Currently, the value is always accepted."

The useful part of the reply is `bulk_uuid`. It is the receipt you use to ask, later, what happened to each product.

## Send the batch and keep the receipt

The tab is called `Price updates` and has six columns: SKU, New price, State, Bulk UUID, Sent at, Message. You fill in the first two and type `Pending` in the third.

```javascript
// Columns: SKU, New price, State, Bulk UUID, Sent at, Message
const TAB = 'Price updates';

function magento_(method, path, body) {
  const props = PropertiesService.getScriptProperties();
  const options = {
    method: method,
    headers: {
      Authorization: 'Bearer ' + props.getProperty('MAGENTO_TOKEN'),
    },
    muteHttpExceptions: true,
  };
  if (body) {
    options.contentType = 'application/json';
    options.payload = JSON.stringify(body);
  }
  const url = props.getProperty('MAGENTO_URL') + '/rest/all/' + path;
  const res = UrlFetchApp.fetch(url, options);
  const code = res.getResponseCode();
  if (code < 200 || code > 299) {
    throw new Error('Magento answered ' + code + ': ' +
      res.getContentText().slice(0, 200));
  }
  return JSON.parse(res.getContentText());
}

function sendPrices() {
  const sheet = SpreadsheetApp.getActive().getSheetByName(TAB);
  const rows = sheet.getDataRange().getValues();
  const seen = {};
  const picked = [];
  const body = [];
  rows.forEach((r, i) => {
    const sku = String(r[0]).trim();
    if (i === 0 || r[2] !== 'Pending') return;
    const ok = sku && !seen[sku] &&
      typeof r[1] === 'number' && r[1] >= 0;
    if (!ok) {
      sheet.getRange(i + 1, 3).setValue('Check row');
      return;
    }
    seen[sku] = true;
    picked.push(i + 1);
    body.push({ product: { sku: sku, price: r[1] } });
  });
  if (!body.length) return;
  const reply = magento_('put', 'async/bulk/V1/products/bySku', body);
  const now = new Date();
  picked.forEach(row => {
    sheet.getRange(row, 3, 1, 4)
      .setValues([['Queued', reply.bulk_uuid, now, '']]);
  });
}
```

A sent row becomes `Queued`, never "Done". A blank price, a price typed as text, or a SKU that appears twice in the batch gets `Check row` and stays out of the request. If Magento refuses the whole call, the script throws and the rows are still `Pending`.

Set `MAGENTO_URL` and `MAGENTO_TOKEN` in Script Properties. A 401 on a recent version may be a store setting: Adobe's [token page](https://developer.adobe.com/commerce/webapi/get-started/authentication/gs-authentication-token) says an integration token used alone as a Bearer token is disabled by default.

## Ask what happened, and match by SKU

Adobe documents five [operation statuses](https://developer.adobe.com/commerce/webapi/rest/use-rest/operation-status-endpoints/). This is how the sheet names them:

| Status | Adobe's meaning | State in the sheet |
| --- | --- | --- |
| 1 | Complete | Updated |
| 2 | Failed, but you can try again | Can retry |
| 3 | Failed, change something before retrying | Failed |
| 4 | Open | Queued |
| 5 | Rejected | Rejected |

```javascript
const STATES = {
  1: 'Updated', 2: 'Can retry', 3: 'Failed',
  4: 'Queued', 5: 'Rejected',
};
const LATE_MINUTES = 60;

// The request body comes back as JSON inside JSON.
function skuOf_(operation) {
  const outer = JSON.parse(operation.serialized_data);
  return JSON.parse(outer.meta_information).product.sku;
}

function checkPrices() {
  const sheet = SpreadsheetApp.getActive().getSheetByName(TAB);
  const rows = sheet.getDataRange().getValues();
  const waiting = {};
  rows.forEach((r, i) => {
    if (r[2] !== 'Queued') return;
    (waiting[r[3]] = waiting[r[3]] || []).push(i);
  });
  Object.keys(waiting).forEach(uuid => {
    const reply = magento_('get',
      'V1/bulk/' + uuid + '/detailed-status');
    const bySku = {};
    reply.operations_list.forEach(op => {
      bySku[skuOf_(op)] = op;
    });
    waiting[uuid].forEach(i => {
      const op = bySku[String(rows[i][0]).trim()];
      let state = 'Check row';
      let note = 'SKU is not in this batch';
      if (op) {
        state = STATES[op.status] || 'Status ' + op.status;
        note = op.result_message || '';
      }
      const minutes = (new Date() - rows[i][4]) / 60000;
      if (state === 'Queued' && minutes > LATE_MINUTES) {
        note = 'Open for ' + Math.round(minutes) +
          ' min. Is the queue consumer running?';
      }
      sheet.getRange(i + 1, 3).setValue(state);
      sheet.getRange(i + 1, 6).setValue(note);
    });
  });
}
```

The join is the place to be careful. In Adobe's `detailed-status` example, a batch of four has operation IDs 4 to 7, so an ID is not a position in your request. `skuOf_` reads the SKU out of the request body that Magento stored with each operation. That also survives someone sorting the sheet between sending and checking.

Run `sendPrices` from a button and `checkPrices` from a time-driven trigger, every 10 minutes for example. The check makes one call per open batch and none when nothing is `Queued`.

## When a row stays Queued

Accepted messages wait until Magento's `async.operations.all` consumer picks them up, normally started by cron. If cron is down, the API keeps answering 202 and nothing changes in the catalog. That is why the sheet stores Sent at: after 60 minutes the Message column asks whether the consumer is running. The 60 is my choice, so set it to suit your store.

Three more things to know after the first few weeks:

- `Can retry` and `Failed` are not resent automatically. Fix the row if it needs it, then type `Pending` again.
- A price edited while its row is `Queued` was not in that batch. The row will say `Updated` about the older number.
- If Magento answers with an error for one batch, the check stops there and later batches are not read. Clear the State cell of that batch's rows to move on.

## What stands behind this, and what does not

The animation is real output of these two blocks, run in Node against a mocked sheet and a mocked queue. The six products and both error messages are invented. 35 tests pass in three time zones, and 63 deliberate breakages of the code, one at a time, were all caught.

I have not run it against a live Magento store or in a live Google account. The mock follows the response shapes on Adobe's pages, read on 31 December 2026. Adobe's example of the stored request body is for customers, so check one `detailed-status` reply from your own store before trusting `skuOf_` with products. The routes are for on-premises and Adobe Commerce on Cloud; Adobe Commerce as a Cloud Service puts `/async/bulk` after `/V1`.

Record `Queued` when Magento says 202, and record `Updated` only when the operation itself reports status 1. For where this fits in a price workflow run by a catalog team, see [updating Magento products from Google Sheets](https://magesheet.com/blog/trigger-magento-api-from-sheets?utm_source=hashnode&utm_medium=social&utm_campaign=trigger-magento-api-from-sheets) on the MageSheet blog. For small edits where one call per product is enough, see [syncing Google Sheets and Magento](https://magesheet.com/blog/syncing-google-sheets-magento?utm_source=hashnode&utm_medium=social&utm_campaign=trigger-magento-api-from-sheets).

---

*Drafted with AI help; the code was run and tested, and every number comes from those tests.*