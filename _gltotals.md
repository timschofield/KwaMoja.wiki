# Synopsis
The aim of this functionality is to simplify and speed up the process of calculating and retrieving GL account balances and period totals. The intention is to completely remove the need for the includes/GLPostings.php script, and to replace the chartdetails table with something simpler. It will also remove the need for the Z_RePostGLFromPeriod.php script which frequently needs to be invoked to correct issues in the chartdetails table.

# Details
## Database changes
Once all changes are committed the chartdetails table can be removed.
A new table called gltotals will replace it. The SQL to create this table is:

`CREATE TABLE IF NOT EXISTS `gltotals` (`

  `account` varchar(20) NOT NULL DEFAULT '',

  `period` smallint(6) NOT NULL DEFAULT 0,

  `amount` double NOT NULL DEFAULT 0.0,

  `PRIMARY KEY  (`account`, `period`)

`);`

To calculate the balance brought forward into period 99 from account '12345' we use the SQL:

`SELECT SUM(amount) AS bfwd FROM gltotals WHERE account='12345' AND period<99;`

## Transactions
In the DB_query() function we are already intercepting INSERT queries, and posting the table name into the audittrail table. 
This new functionality extends this, and when the INSERT table is gltrans it extracts the account code, period, and amount and updates that entry in the gltotals table. Even on very large datasets this doesn't have any noticeable affect on performance when GL transactions are posted.

## Maintenance
Additional code has been added to the CreatePeriod() function to create new gltotals entries for the new period.
Additional code has been added to the GLAccounts.php script that create new gltotals entries when a new GL account is created.

## Reports
Reports and inquiries that currently get their balances from the chartdetails table need to have the SQL rewritten to instead get the totals from the gltotals table. These scripts are:

AnalysisHorizontalIncome.php

AnalysisHorizontalPosition.php

BankReconciliation.php

Currencies.php

Dashboard.php

GLAccountCSV.php

GLAccountGraph.php

GLAccountInquiry.php

GLAccountReport.php

GLAccounts.php

GLBalanceSheet.php

GLBudgets.php

GLCashFlowsIndirect.php

GLProfit_Loss.php

GLTrialBalance_csv.php

GLTrialBalance.php

Z_ChangeGLAccountCode.php

Z_CheckDebtorsControl.php

Z_CreateChartDetails.php

Z_ImportChartOfAccounts.php

Z_RePostGLFromPeriod.php

Z_UpdateChartDetailsBFwd.php

Some of these scripts just need small changes, others need more major changes, but all seem to have a performance improvement, though the difference is small.
The scripts that currently include the GLPostings.php script can have that include remove. This has a significant performance gain especially on large datasets. The scripts are:

AnalysisHorizontalIncome.php

AnalysisHorizontalPosition.php

BankReconciliation.php

COGSGLPostings.php

Dashboard.php

FixedAssetDepreciation.php

GLAccountCSV.php

GLAccountInquiry.php

GLAccountReport.php

GLBalanceSheet.php

GLBudgets.php

GLCashFlowsIndirect.php

GLJournal.php

GLProfit_Loss.php

GLTagProfit_Loss.php

GLTrialBalance_csv.php

GLTrialBalance.php

PcAuthorizeCash.php

PcAuthorizeExpenses.php

SalesGLPostings.php

SupplierCredit.php

SupplierInvoice.php

Z_ImportChartOfAccounts.php

Z_ImportGLTransactions.php

Z_RePostGLFromPeriod.php
