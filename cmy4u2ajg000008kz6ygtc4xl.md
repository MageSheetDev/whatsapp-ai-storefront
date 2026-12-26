---
title: "Google Sheets to Magento: Pushing Every Row vs Only Changed Rows, Counted in API Calls"
seoTitle: "Sync Google Sheets to Magento: Every Row vs Changed Rows"
seoDescription: "Two Apps Script buttons push a product sheet to Magento. Over three pushes of 40 rows: 120 API calls vs 46, and opposite results for an admin edit."
datePublished: 2026-12-26T19:49:29.634Z
cuid: cmy4u2ajg000008kz6ygtc4xl
slug: google-sheets-to-magento-pushing-every-row-vs-only-changed-rows-counted-in-api-calls
canonical: https://magesheet.com/blog/syncing-google-sheets-magento
cover: https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/030acf29-37d8-46fc-9cec-dbbdaf24200b.jpg
ogImage: https://cdn.hashnode.com/uploads/og-images/69f77ba076c1469ba4cc3db6/b280588a-890b-42cb-82df-dfb636fa158d.jpg
tags: ecommerce, google-sheets, magento, google-apps-script, magesheet

---

120 API calls or 46. That is the difference between two buttons on the same Google Sheet of 40 products, over three pushes to Magento. One button sends every row each time. The other sends only the rows whose SKU, name, price or quantity differ from what the store last accepted. Both ended with the same 40 products and the same prices in the store.

![](https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/04da5e98-4907-4219-bd0c-a50e593bb5ad.gif align="center")

The catalog is invented and the store is a mock, so read the numbers as a count of requests and not as a benchmark of Magento. The count is still the part that decides whether a sheet of a few thousand products fits inside one Apps Script run, and it comes with a trade that is easy to miss: the two buttons treat an edit made in the Magento admin in opposite ways.

Why a team would manage a catalog from a sheet at all, and what the pattern looks like with validation and a retry menu around it, is in the MageSheet guide to [syncing Google Sheets and Magento without CSV imports](https://magesheet.com/blog/syncing-google-sheets-magento?utm_source=hashnode&utm_medium=social&utm_campaign=syncing-google-sheets-magento). This post takes one decision from that pattern and measures it.

## Seven columns, four of them yours

The tab is called `Products`. Columns A to D belong to the person editing: SKU, Name, Price, Qty. Columns E to G belong to the script: Sync status, Pushed print, Pushed at. The script never writes to A to D and never reads meaning into E.

The first block has no network call in it. It turns a row into the product payload, refuses rows that should not be sent, and computes the print.

```javascript
const TAB = 'Products';
const HEADERS = [
  'SKU', 'Name', 'Price', 'Qty',
  'Sync status', 'Pushed print', 'Pushed at',
];
const DATA_COLS = 4;

function num_(v) {
  if (typeof v === 'number') return v;
  const s = String(v).trim();
  return s === '' ? NaN : Number(s);
}

function toProduct_(row) {
  const sku = String(row[0]).trim();
  const name = String(row[1]).trim();
  const price = num_(row[2]);
  const qty = num_(row[3]);
  if (!sku) return { ok: false, reason: 'no SKU' };
  if (!name) return { ok: false, reason: 'no name' };
  if (!isFinite(price) || price < 0) {
    return { ok: false, reason: 'bad price' };
  }
  if (!Number.isInteger(qty) || qty < 0) {
    return { ok: false, reason: 'bad qty' };
  }
  return { ok: true, product: {
    sku: sku,
    name: name,
    price: Math.round(price * 100) / 100,
    extension_attributes: {
      stock_item: { qty: qty, is_in_stock: qty > 0 },
    },
  } };
}

function print_(product) {
  const text = [
    product.sku, product.name, product.price.toFixed(2),
    product.extension_attributes.stock_item.qty,
  ].join('\u0001');
  const bytes = Utilities.computeDigest(
    Utilities.DigestAlgorithm.SHA_256, text,
    Utilities.Charset.UTF_8);
  return bytes.slice(0, 8).map(function (b) {
    return ((b + 256) % 256).toString(16).padStart(2, '0');
  }).join('');
}

function planRows_(rows, mode) {
  const seen = {};
  return rows.map(function (row) {
    const blank = row.slice(0, DATA_COLS).every(function (v) {
      return String(v).trim() === '';
    });
    if (blank) return { action: 'blank' };
    const p = toProduct_(row);
    if (!p.ok) return { action: 'invalid', reason: p.reason };
    if (seen[p.product.sku]) {
      return { action: 'invalid', reason: 'duplicate SKU' };
    }
    seen[p.product.sku] = true;
    const print = print_(p.product);
    if (mode === 'changed' && String(row[5]) === print) {
      return { action: 'unchanged' };
    }
    return { action: 'push', product: p.product, print: print };
  });
}
```

A blank Price is refused and not sent as 0. `Number('')` is 0 in JavaScript, and a product priced at 0.00 in a live store is a worse outcome than a red row in a sheet. The `stock_item` part of the payload has the same shape as Adobe's own [create a simple product](https://developer.adobe.com/commerce/webapi/rest/tutorials/configurable-product/create-simple-products/) example.

The print is the first eight bytes of a SHA-256 over the four values, written as 16 hex characters. Three details keep it from firing when nothing changed:

- It is computed from the payload, not from the cells. `12.5` typed as a number and `12.50` pasted as text give the same print, and so does a name with a stray space at the end.
- The status, print and time columns are not part of it, so the script's own writes never count as an edit.
- The four values are joined with a control character, so SKU `A` with name `B C` and SKU `A B` with name `C` cannot produce the same text.

`planRows_` then gives each row one of four outcomes:

| The row | Outcome | What happens |
| --- | --- | --- |
| Columns A to D are all empty | `blank` | Nothing, the row is left alone |
| No SKU, no name, a bad price or quantity, or a SKU already used higher up | `invalid` | No call; the status says `INVALID:` and the reason |
| "Push changed rows" and the print equals the stored print | `unchanged` | No call; status, print and time stay as they are |
| Anything else | `push` | One PUT to Magento |

## The request, and which store view it writes to

The second block sends one product. Three lines in it come straight from Adobe's documentation, which I read on 22 December 2026.

```javascript
function config_() {
  const props = PropertiesService.getScriptProperties();
  const base = props.getProperty('MAGENTO_BASE_URL');
  const token = props.getProperty('MAGENTO_TOKEN');
  if (!base || !token) {
    throw new Error('Set MAGENTO_BASE_URL and MAGENTO_TOKEN');
  }
  return {
    base: base.replace(/\/+$/, ''),
    token: token,
    store: props.getProperty('MAGENTO_STORE_CODE') || 'all',
  };
}

function pushOne_(cfg, product) {
  const url = cfg.base + '/rest/' + cfg.store +
    '/V1/products/' + encodeURIComponent(product.sku);
  let res;
  try {
    res = UrlFetchApp.fetch(url, {
      method: 'put',
      contentType: 'application/json',
      headers: { Authorization: 'Bearer ' + cfg.token },
      payload: JSON.stringify({ product: product }),
      muteHttpExceptions: true,
    });
  } catch (err) {
    return { code: 0, note: String(err.message || err) };
  }
  const code = res.getResponseCode();
  if (code >= 200 && code < 300) return { code: code, note: '' };
  let note = res.getContentText();
  try {
    note = JSON.parse(note).message || note;
  } catch (err) {
    // Not JSON: keep the raw text.
  }
  return { code: code, note: String(note).slice(0, 200) };
}
```

**The verb and the path.** Adobe's [status codes page](https://developer.adobe.com/commerce/webapi/get-started/gs-web-api-response) uses `PUT V1/products/:sku` as its example of a 400, with an error body that carries a `message` field. `pushOne_` reads that field, so the sheet shows `FAILED 400: Invalid product data: %1` and not a wall of JSON.

**The store code.** The path starts with `/rest/all/` on purpose. Adobe's [request guide](https://developer.adobe.com/commerce/webapi/get-started/gs-web-api-request) says `default` is used when no store code is given and that `all` makes the call affect all of the merchant's stores, for CMS and Product endpoints only. The [bulk endpoints page](https://developer.adobe.com/commerce/webapi/rest/use-rest/bulk-endpoints/) spells out the consequence: "If you do not set the store code while updating a product, then by fallback, Commerce updates values for the default store only." That sentence reads like the cause of a Magento Stack Exchange question from December 2016, [Magento 2 Update a product name using Rest API](https://magento.stackexchange.com/questions/151929/magento-2-update-a-product-name-using-rest-api), viewed 6,047 times when I pulled it from the Stack Exchange API. The asker sent a PUT to `/rest/V1/products/24-MB04`, got the new name back in the response, and still saw the old name on the product's edit page. The question has no accepted answer; one reply points at the store code. If your shop has one store view per language and the sheet holds only one of them, set the `MAGENTO_STORE_CODE` script property to that view's code.

**The token.** The `Authorization: Bearer` header is how Adobe's request guide says to pass a token. On current versions an integration's access token used alone this way is switched off by default. Adobe's [token page](https://developer.adobe.com/commerce/webapi/get-started/authentication/gs-authentication-token) gives the reason as "the security implications of a never-expiring access token" and names the Admin setting that turns it back on while saying this is not recommended. A store with the setting off answers 401, which is why the next block treats 401 differently from every other failure.

`muteHttpExceptions: true` matters as well. Google's [UrlFetchApp reference](https://developers.google.com/apps-script/reference/url-fetch/url-fetch-app) says that with it "the fetch doesn't throw an exception if the response code indicates failure". Without it a single 400 would end the run and the rows after it would never be tried.

## One run, two buttons

The third block is the run itself. The two menu items call the same function with a different mode.

```javascript
const MAX_MS = 4.5 * 60 * 1000;

function syncProducts_(mode) {
  const started = Date.now();
  const out = {
    mode: mode, calls: 0, ok: 0, failed: 0, invalid: 0,
    unchanged: 0, notReached: 0, stopped: '',
  };
  const sheet = SpreadsheetApp.getActive().getSheetByName(TAB);
  const last = sheet.getLastRow();
  if (last < 2) return out;
  const cfg = config_();
  const rows = sheet
    .getRange(2, 1, last - 1, HEADERS.length)
    .getValues();
  const plan = planRows_(rows, mode);
  const result = rows.map(function (r) {
    return r.slice(DATA_COLS);
  });
  for (let i = 0; i < plan.length; i++) {
    const step = plan[i];
    if (step.action === 'blank') continue;
    if (step.action === 'unchanged') {
      out.unchanged++;
      continue;
    }
    if (step.action === 'invalid') {
      out.invalid++;
      result[i] = ['INVALID: ' + step.reason, '', result[i][2]];
      continue;
    }
    if (!out.stopped && Date.now() - started > MAX_MS) {
      out.stopped = 'time budget';
    }
    if (out.stopped) {
      out.notReached++;
      continue;
    }
    const r = pushOne_(cfg, step.product);
    out.calls++;
    if (r.code >= 200 && r.code < 300) {
      out.ok++;
      result[i] = ['OK ' + r.code, step.print, new Date()];
    } else {
      out.failed++;
      result[i] = [
        'FAILED ' + r.code + ': ' + r.note, '', result[i][2],
      ];
      if (r.code === 401) out.stopped = 'unauthorized';
    }
  }
  sheet
    .getRange(2, DATA_COLS + 1, result.length, 3)
    .setValues(result);
  return out;
}

function report_(out) {
  const text = out.calls + ' calls, ' + out.ok + ' ok, ' +
    out.failed + ' failed, ' + out.invalid + ' invalid, ' +
    out.unchanged + ' unchanged' +
    (out.stopped ? ', stopped: ' + out.stopped +
      ' (' + out.notReached + ' rows not reached)' : '');
  Logger.log(text);
  SpreadsheetApp.getActive().toast(text, 'Magento push');
  return text;
}

function pushChangedRows() {
  return report_(syncProducts_('changed'));
}

function pushAllRows() {
  return report_(syncProducts_('all'));
}

function onOpen() {
  SpreadsheetApp.getUi().createMenu('Magento')
    .addItem('Push changed rows', 'pushChangedRows')
    .addItem('Push every row', 'pushAllRows')
    .addToUi();
}
```

A row is marked `OK` and gets its print only after the store answered with a 2xx. A row the store refused gets `FAILED`, the code, Magento's message, and an empty print. The empty print is the whole retry mechanism: the next "Push changed rows" sees a row whose print does not match and sends it again, with no separate list of failures to maintain.

Three guards sit in the loop. A 401 stops the run after one call, because every later row would fail the same way and each attempt would spend another call. After four and a half minutes no new call is started, and the rows that were not reached keep whatever they had, so they are picked up by the next run. And the sheet is read once and written once, however many rows there are.

## Three pushes, counted

The example is 40 invented products and an invented week:

- **Push 1.** Every row is new. The mock store refuses one SKU with a 400.
- **Between pushes.** Someone renames one product in the Magento admin.
- **Push 2.** The sheet owner has fixed the refused row and changed five prices.
- **Push 3.** Nobody touched the sheet.

|  | Push every row | Push changed rows |
| --- | --- | --- |
| Push 1: 40 new rows, one refused by the store | 40 calls | 40 calls |
| Push 2: five prices edited, the refused row fixed | 40 calls | 6 calls |
| Push 3: nothing edited | 40 calls | 0 calls |
| **Total** | **120 calls** | **46 calls** |
| Rows marked OK at the end | 40 | 40 |
| The name changed in the Magento admin | overwritten at push 2 | still in the store after push 3 |

![](https://cdn.hashnode.com/uploads/covers/69f77ba076c1469ba4cc3db6/f42d6273-7db7-4a4d-90c7-f62060fc97ed.png align="center")

Push 1 costs the same either way. From then on the changed-rows button pays for edits and the other pays for rows. Six calls in push 2 are the five price edits plus the row that was refused in push 1, which came back by itself because it never got a print.

Google's [quota page](https://developers.google.com/apps-script/guides/services/quotas) lists URL Fetch calls at 20,000 a day for consumer accounts and 100,000 for Google Workspace accounts, and script runtime at 6 minutes per execution. A daily push of every row spends one call per product per day whether or not anyone edited anything. I did not time a real request, so I cannot say how many rows fit in the four and a half minutes.

## The same admin edit, kept by one button and undone by the other

The last line of that table is the reason this is a choice and not a default.

Between push 1 and push 2, someone renamed product `TEE-003` in the Magento admin. The sheet still held the old name. "Push every row" sent the sheet's name again at push 2 and the admin's edit was gone. "Push changed rows" never sent that row, because nothing in the sheet had changed, so the admin's name was still in the store after push 3, and the sheet and the store disagreed without either of them showing it.

Neither button detects the conflict. They fail in opposite directions:

- **Push every row** makes the sheet win, always, one push later. That is the right behavior if the rule in your team is "the sheet is the catalog and the admin is read-only for these four fields".
- **Push changed rows** makes the sheet win only for rows someone edited in the sheet. An admin edit survives until the day somebody changes that row's price, and then the whole row overwrites it, old name included.

What I do with that: "Push changed rows" is the daily button, and "Push every row" is run on purpose, after agreeing that the sheet is right. Real conflict detection would read each product's `updated_at` from Magento before writing and compare it with the Pushed at column. That costs one more call per row, which gives back the saving, and I have not built it here.

## 113 tests against a store that does not exist

The three blocks run in Node against a mocked spreadsheet and a mocked store: 113 tests, passing in three time zones. Then I broke the code on purpose in 110 places, one at a time, such as dropping the store code from the URL, storing the print on a refused row, or letting a 400 stop the run. All 110 were caught, by 59 different tests. The table above is the output of one of those tests, and the animation is the same script.

What that does not cover:

- **No live Magento store was called.** The mock answers 200, 400 and 401 the way Adobe's pages describe. How a real store handles this payload for a product that does not exist yet, for a configurable product, or with multi-source inventory switched on is not tested.
- **SKUs with a slash.** The code encodes the SKU with `encodeURIComponent`, and the test for `TEE/01 XL` passes against the mock. A Magento Stack Exchange question from 2023 reports trouble with encoded slashes in a SKU on another endpoint with OAuth 1.0 signing. I have not measured it with Bearer tokens.
- **No live Google account.** `Utilities.computeDigest` is mocked with Node's SHA-256 returning signed bytes. Google's reference says it returns `Byte[]` and does not say more, so the code handles both signed and unsigned values.
- **No timing.** The four and a half minute guard is tested with a fake clock. A single request that hangs for longer than the remaining 90 seconds would still run into the 6 minute limit.

## Half a year of pushes later

A few things move after the first week.

**The gap between sheet and store grows quietly.** Every admin edit that the changed-rows button leaves alone stays invisible. A scheduled "Push every row", weekly or monthly, puts a limit on how old that gap can get, at the price of one full run.

**Adding a column resets every print.** The day you add a fifth field to `toProduct_` and to `print_`, no stored print matches and the next run sends the whole catalog. That is correct, and it is better to know it before choosing the day.

**The token outlives the people.** An integration token does not expire by itself. When it is revoked, or when an upgrade turns the standalone Bearer setting back off, every run stops after one call with `FAILED 401` on the first row. The toast says `stopped: unauthorized`, which is the line to look for.

**A run that dies before the write repeats itself.** Prints are saved in one write at the end. If the run is killed before that, the store has the products and the sheet has no prints, so the next run sends them again. PUT with the same values is harmless, but the calls are spent twice.

For a sheet where people edit a handful of rows a day, sending only the rows whose print changed is the cheaper button and it retries refused rows without extra code, as long as someone owns the question of who is allowed to edit the same fields in the admin. The reasons to move a catalog off CSV imports in the first place, and the validation, retry menu and audit tab that surround this push in a full build, are on the [MageSheet blog](https://magesheet.com/blog/syncing-google-sheets-magento?utm_source=hashnode&utm_medium=social&utm_campaign=syncing-google-sheets-magento); the opposite direction, orders flowing from Magento into a sheet, is covered in [the order sync guide](https://magesheet.com/blog/magento-2-order-sync-google-sheets?utm_source=hashnode&utm_medium=social&utm_campaign=syncing-google-sheets-magento).

---

*Drafted with AI help; the code was run and tested, and every number comes from those tests.*