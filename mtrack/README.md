# MTrack — Expense Tracking and Alerts

n8n workflow that parses bank SMS notifications, stores transactions in PostgreSQL, categorizes merchants and sends acknowledgements, alerts and reports through Telegram.

## Main flows

### Transaction ingestion

`POST /webhook/mtrack` receives an SMS and its date. The workflow:

- extracts amount, merchant, card digits and available limit using rules optimized for the configured Emirates NBD SMS format;
- predicts primary and secondary categories from previous transactions for the same merchant;
- falls back to the `Other` category when no prediction is available;
- stores the transaction and sends a Telegram acknowledgement;
- compares the new available limit with the expected value and sends an alert when it detects a discrepancy.

Example payload:

```json
{
  "sms": "Purchase of AED 150.00 with Card ending 1234 at SUPERMARKET. Available Limit is AED 8850.00.",
  "date": "30 gen 2026, 14:25"
}
```

The parser is format-specific. Adapt the extraction rules in the workflow before using a different SMS layout.

### Card-payment reconciliation

`POST /webhook/mtrack/final` starts a separate reconciliation flow against the previous billing cycle. Its date parser is narrower than the main ingestion parser; check the node configuration before calling it with a different date format.

### Scheduled reports

The export includes:

- a daily report at **22:00**;
- a weekly report at **22:00**;
- a monthly report on **day 2 at 22:00**.

Reports use billing cycles beginning on the third of the month. No workflow-specific timezone is set, so all schedules use the n8n instance default timezone.

### Statement analysis

A one-minute `CUSTOM.telegramPollTrigger` flow accepts a Telegram reply containing a statement document. It downloads the PDF, extracts transactions and compares them with PostgreSQL to report missing transactions and amount mismatches.

This flow requires:

- the custom `CUSTOM.telegramPollTrigger` node;
- Telegram file access through the configured bot;
- **native Python** support for the Code nodes;
- `pdfplumber` installed in the Python runtime used by n8n.

## Requirements and setup

1. Import `workflow.json` and attach the PostgreSQL and Telegram API credentials.
2. Review the hard-coded Telegram destination chat ID and replace it if necessary.
3. Protect the two HTTP webhooks externally if authentication is required; the export does not configure webhook authentication.
4. Provision the database schema and reference data before enabling the workflow.
5. Install the custom Telegram trigger and Python dependencies if statement analysis is enabled.
6. Test with synthetic SMS and statement data before activating.

## Database notes

Runtime queries expect more than a single `transactions` table. They use categories, category mappings, merchant extraction and category-prediction functions, including foreign keys such as `primary_category_id` and `secondary_category_id`. An `Other` category must exist for the fallback path.

The exported `create` node is **disabled and disconnected from an active trigger**. It is not a reliable one-step initializer: parts of its DDL use `primary_category`/`secondary_category`, while runtime nodes expect `primary_category_id`/`secondary_category_id`. Use the schema maintained with the MTrack application or reconcile that DDL manually before using it.

The workflow also requires PostgreSQL compatibility with the included SQL functions and UUID generation.
