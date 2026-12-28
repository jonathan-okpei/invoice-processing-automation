# Setup guide

This takes you from nothing to a working system. No coding is needed, apart from one optional copy-and-paste edit.

## What you need

- **n8n**, in a version that has Data Tables. This was tested on 2.50.20.
- **A public `https://` address for n8n**, so Google Drive can send it messages. Without one, the 5-minute check still works.
- **A Google account**, with the Drive, Sheets and Gmail APIs enabled in Google Cloud.
- **A Gemini API key** from [Google AI Studio](https://aistudio.google.com/apikey).

> **Keep your keys private.** Enter them only in n8n's credential screens. Never put them in a file you share.

## 1. Prepare Google Drive and Google Sheets

1. Create a folder in Google Drive for invoices.
2. Create a Google Sheet **outside** that folder.
3. Paste this into cell A1, then choose **Data → Split text to columns**:

```
Processed At,Supplier,Invoice Number,Invoice Date,Due Date,Currency,Subtotal,Tax,Total,Line Items,Needs Review,Review Reason,File Name,File Link,File Fingerprint
```

You should have 15 headings. Don't rename them.

## 2. Import the workflows

1. In n8n, create an empty workflow and import `workflows/invoice-error-handler-workflow.json`.
2. Create a second one and import `workflows/invoice-processing-workflow.json`.

## 3. Connect your accounts

In the main workflow:

| Node | What to set |
|---|---|
| **List Invoice Folder** | Google Drive credential, and your invoice folder |
| **Download Invoice**, **Get Drive Position**, **Ask Drive to Notify n8n**, **Stop Old Connection** | The same Google Drive credential |
| **Google Gemini Chat Model** | Your Gemini credential |
| **Get Saved Invoices**, **Save to Google Sheet** | Google Sheets credential, and the same spreadsheet and tab in both |
| **Email Billing Team**, **Email Duplicate Skipped** | Gmail credential, and the billing team's email address |

In the error workflow, set the Gmail credential and your own email address in **Email Error Alert**.

## 4. Check two nodes

Choosing a folder or sheet can reset other settings, so check these.

**List Invoice Folder**

- Resource: **File/Folder**
- Operation: **Search**
- Search Method: **Advanced Search**, with an empty query
- Return All: **on**
- Filter: **your folder**, and What to Search: **Files**
- Options → Fields: `*`

> If the folder is missing, the system will search your whole Drive.

**Save to Google Sheet**

- Operation: **Append or Update Row**
- Mapping Column Mode: **Map Automatically**
- Column to match on: **File Link**
- Options → Use Append: **on**

## 5. Link the error workflow

1. Publish the error workflow.
2. In the main workflow, open **Settings** and choose it as the **Error workflow**.

## 6. Tell the system its web address

If you've set `WEBHOOK_URL` for n8n, skip this step.

Otherwise, open **Needs Connecting?** and replace the line that starts with `const base =` with this, using your own address:

```js
const base = 'https://your-n8n-address.com';
```

## 7. Start it

1. Make sure the invoice folder is empty. Everything in it is processed once you publish.
2. Publish the main workflow.
3. Run **Start Here (Connect Drive)** once. It worked if **Save Connection** turns green.

## 8. Test it

Unzip `sample-data/sample-invoices.zip`. Upload the PDFs themselves, not the folders they're in.

| Batch | Upload | Rows you should have |
|---|---|---|
| 1 | 1 invoice | 1 |
| 2 | 10 more | 10 (one is a duplicate) |
| 3 | 89 more | 95 (four are duplicates) |

Compare the results with `sample-data/sample-invoices-answer-key.csv`. The free Gemini plan has a daily limit, so you may need to spread the third batch over more than one day.

## Common problems

| Problem | What to do |
|---|---|
| "Expects the node's input data to contain a binary file" in **List Invoice Folder** | It's set to upload. Use the settings in step 4 |
| "The 'Column to Match On' parameter is required" | Choose **File Link** in **Save to Google Sheet** |
| "API has not been used" or "is disabled" | Enable that API in Google Cloud and wait a few minutes |
| Google accounts disconnect after about a week | Your Google Cloud app is probably in "Testing". Switch it to "In production" |
| Invoices only arrive every 5 minutes | Drive messages aren't getting through. Check your web address and run **Start Here (Connect Drive)** again |

## Privacy

Invoice text is sent to Google Gemini. Google may use data from the free plan to improve its products, so use sample invoices there and a paid plan for real ones.
