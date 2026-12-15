# Exinnov for Claude

Exia's skills and the Exinnov connector for Claude. With them, Claude
works on your company's Exinnov records with your own Exinnov sign-in. It sees
only the business units and screens that your roles in Exinnov open.

- **Reports and dashboards.** Profit and loss, balance sheet, cash flow,
  financial health, sales, POS, inventory and restocking, receivables and
  payables aging, BIR reports, and the Sales, IMS, Fixed Assets, Hotel,
  Automotive and School dashboards. Claude names the report and the period
  for every figure.
- **Checks and reconciliations.** Bank reconciliation against your statement
  file, books checks, receivables and payables against their control
  accounts, and supplier or customer statements.
- **Records as drafts.** Setup, chart of accounts, sales, inventory, fixed
  asset, hotel, automotive and school records, prepared from a list, file,
  photo or message. Nothing is saved until you check the rows.

## Before you start

1. Your company uses Exinnov on a PRO, PREMIUM or UNLIMITED plan.
2. A super admin has turned on the connector in Exinnov › Claude › Settings.
3. You hold the AI-CLAUDE-CONNECTOR role in Exinnov, or you are a super admin.

## Install

**Claude (web, desktop and Cowork).** Once Exinnov is listed in Claude's
directory, search for Exinnov under Connectors or Plugins. You can also go to
Customize › Plugins › Add › Add marketplace, enter `natsu3173/exia-claude-plugin`, and install
**exinnov**.

**Claude Code.**

```
/plugin marketplace add natsu3173/exia-claude-plugin
/plugin install exinnov@exinnov
```

The first time Claude uses Exinnov, it opens the Exinnov approval page. Sign
in with your company code and your own account, then approve. Claude now
works as you, in that company. To sign out or switch to another company or
person, ask Claude "sign me out of Exinnov" (skill `exia-switch-account`).

## Skills

- `exia-accounting`: Use for Exinnov Accounting and Accounting Setup work.
- `exia-approvals`: Use when the person asks about approvals waiting for them in Exinnov.
- `exia-automotive`: Use for Exinnov Automotive (garage) work.
- `exia-bank-recon`: Use when the person wants to reconcile a bank account in Exinnov against a bank statement they give (CSV, Excel, PDF, a photo or a pasted table).
- `exia-bir-reports`: Use when the person asks for BIR tax reports from Exinnov.
- `exia-books-check`: Use when the person wants the Exinnov books checked or receivables and payables reconciled.
- `exia-chart-of-accounts`: Use when the person wants to add or change accounts in the Exinnov chart of accounts.
- `exia-dashboard`: Use when the person wants Exinnov's Dashboard hub analysed or turned into a dashboard.
- `exia-documents`: Use when the person wants Exinnov figures as a file to keep, print, send or present.
- `exia-fixed-assets`: Use for Exinnov Fixed Assets work.
- `exia-hotel`: Use for Exinnov Hotel work.
- `exia-inventory`: Use for Exinnov inventory (IMS) work.
- `exia-investors`: Use for Exinnov Investors work.
- `exia-report-fixes`: Use when the person wants Exinnov's statements or reports made right, or modules reconciled with the books.
- `exia-reports`: Use when the person asks about figures in Exinnov.
- `exia-sales`: Use for Exinnov Sales work.
- `exia-school`: Use for Exinnov School work.
- `exia-settings`: Use when the person wants Exinnov's Settings checked, explained or changed.
- `exia-setup`: Use when the person wants to add or edit Exinnov setup records from a list, file, photo or message.
- `exia-switch-account`: Use when the person wants to sign out of Exinnov, or to work as another company or another person.

## What this plugin runs and sends

- The plugin is made of instructions (the `skills` folder) and the address of
  the Exinnov connector (`.mcp.json`): `https://lightemsupport.com/api/mcp-exinnov.php`. It runs no program on
  your computer and fetches nothing else.
- Everything goes through the Exinnov connector, with your sign-in. Each call
  is checked against your roles, your business units and your company's plan,
  and is written to your company's activity log in Exinnov › Claude ›
  Activity.
- Customer contact details are never returned, and cashiers are shown under
  pseudonyms.
- Records are prepared as drafts first. A draft is saved only when you
  confirm in Claude and your company allows saving from Claude, or when you
  press Save in Exinnov › Claude › Drafts. Posting, voiding and deleting
  stay on Exinnov's screens.

## Updates

New versions are listed in [CHANGELOG.md](https://github.com/natsu3173/exia-claude-plugin/blob/main/CHANGELOG.md).
Plugins from the Claude directory update on their own. In Claude Code, turn
on auto-update for the exinnov marketplace under `/plugin` ›
Marketplaces, or run `/plugin marketplace update exinnov`.

## Privacy

See the [privacy policy](https://github.com/natsu3173/exia-claude-plugin/blob/main/PRIVACY.md).

## Support

E-mail admin@exinnovph.com or visit https://exinnovph.app. How-to guides are in Exinnov's
tutorials: https://www.exinnovph.app/tutorials.

Exinov Corporation
