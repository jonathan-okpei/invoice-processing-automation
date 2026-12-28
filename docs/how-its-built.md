# How it's built

This page explains each part of the system. For the short version, see the [README](../README.md).

The names in **bold** are the boxes ("nodes") you'll see when you open the workflows in n8n.

## The main workflow

File: `workflows/invoice-processing-workflow.json`

### Part 1: Noticing a new invoice

There are two ways a check can begin:

- **Drive Notification** receives a message from Google Drive when something changes. **Really From Google?** checks a secret code in the message, so nobody else can trigger the system.
- **Safety Check Every 5 Min** looks at the folder regularly, in case a message was missed.

Both lead to **List Invoice Folder**, which gets the list of files. **Anything New?** compares it with a log of files already handled. If there's nothing new, the run ends there.

### Part 2: Taking turns

If five invoices arrive together, Google may send several messages at once. Without care, two runs could save the same invoice twice.

**Take a Turn** and **Is It My Turn?** work like a queue at a bank counter: only one run is served at a time. When it finishes, **Check Folder Again** looks for anything that arrived in the meantime. Up to 20 files are handled in each run.

### Part 3: Reading the invoice

| Node | What it does |
|---|---|
| **Download Invoice** | Gets the PDF from Google Drive |
| **Read PDF Text** | Pulls the text out of it |
| **Invoice Extraction Agent** | Asks the AI to find the details |
| **Google Gemini Chat Model** | The AI model the agent uses |
| **Invoice Fields** | Makes sure the answer always has the same layout |
| **Format Row** | Arranges the details to match the spreadsheet columns |

If a file can't be read, it's marked "Needs Review" and the other files carry on.

### Part 4: Checking for duplicates

**Get Saved Invoices** reads the spreadsheet, and **Check for Duplicates** compares the new invoice with it.

Before comparing, it tidies up small differences. It ignores capital letters, punctuation and endings such as "Ltd" or "Limited". That's how "INV-0042" and "inv 0042" are recognised as the same number.

### Part 5: Saving and telling people

**Not a Duplicate?** sends each invoice one of two ways:

- **New:** **Save to Google Sheet** adds the row, then **Email Billing Team** sends the details.
- **Duplicate:** **Email Duplicate Skipped** explains why it wasn't added.

**Save to Google Sheet** uses the file's link to recognise it. If that file already has a row, the row is updated.

### Part 6: Staying connected to Google Drive

Google only sends messages for up to a week before the connection must be renewed. **Check Connection Every Hour** renews it when less than two days are left. **Start Here (Connect Drive)** makes the first connection.

## The error workflow

File: `workflows/invoice-error-handler-workflow.json`

n8n starts this workflow automatically when the main one fails.

| Node | What it does |
|---|---|
| **Workflow Failed** | Starts when there's an error |
| **Describe Error** | Finds out which step failed and why |
| **Release Files for Retry** | Lets the affected invoices be tried again |
| **Save Error** | Keeps a record |
| **Prepare Alert** | Writes an email in plain language |
| **Send Alert?** | Avoids repeating the same alert more than once every 6 hours |
| **Email Error Alert** | Sends the email |

A failed invoice is retried after about 5 minutes, 30 minutes, 2 hours and 12 hours. After that, the email says it needs attention.

## Why it's built this way

- **AI only where it's needed.** Reading differently designed invoices suits AI. Comparing numbers doesn't, so fixed rules do that.
- **A person makes the final call.** Unclear invoices are flagged rather than guessed.
- **Nothing disappears silently.** Skipped duplicates and failures both send an email.
