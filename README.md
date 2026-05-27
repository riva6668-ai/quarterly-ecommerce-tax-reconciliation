# Quarterly Ecommerce Tax Reconciliation

This repository documents a reusable workflow for preparing quarterly ecommerce tax reconciliation workbooks. It is designed for Q2, Q3, and Q4 reuse after the Q1 processing pattern has been confirmed.

The workflow covers:

- Amazon settlement PDF extraction
- Walmart statement PDF extraction
- Quarterly exchange-rate lookup
- Workbook sheet creation and data backfill
- Formula/error validation before tax filing review

Do not commit raw platform PDFs, exported Excel workbooks, OCR images, or generated intermediate files to this repository.

## 1. Purpose

The quarterly tax reconciliation workbook aggregates store-level Amazon and Walmart platform data by company, country, month, currency, and platform report period.

The expected output is a completed Excel workbook where:

- Amazon rows are populated from monthly settlement PDFs.
- Walmart rows are populated from statement summary PDFs.
- Exchange-rate tables are completed.
- RMB formulas can calculate directly after sales data and rates are filled.
- Formula errors such as `#REF!`, `#VALUE!`, `#DIV/0!`, `#N/A`, and `未找到` are eliminated before review.

## 2. Recommended Folder Layout

Use one working folder per quarter.

```text
税务备查表/
  广州深圳店铺公司2026年Q2自查报告.xlsx
  2026年Q2/
    2026年Q2/
      广州优尚/
      广州倍蓝/
      广州品载/
      广州宋成/
      广州淘欧/
      杜瑞博/
      深圳博之睿/
      深圳永莱/
      深圳海缇/
```

Inside each company folder, keep platform PDFs grouped by company and country whenever possible.

Suggested examples:

```text
广州倍蓝/
  倍蓝日本汇总数据/
  倍蓝美国汇总数据/
  26年倍蓝沃尔玛4-6月/

深圳海缇/
  海缇墨西哥汇总数据/
  海缇英国汇总数据/
```

## 3. Workbook Structure

The workbook should contain:

- One sheet per company/store company.
- A quarterly first-working-day exchange-rate sheet.
- A daily RMB midpoint exchange-rate sheet.
- A monthly average RMB exchange-rate sheet if needed by the workbook.

For Q1, the store sheets followed this pattern:

- Amazon monthly data by platform country.
- Columns for original currency, exchange rate, RMB income, RMB expense, RMB transfer, and total settlement amount.
- A bottom Walmart section with report-period rows.
- A local embedded exchange-rate block titled `当月第1个工作日汇率`.

If a company does not have a matching sheet, create it by copying the closest existing company template, then adjust formulas and sheet references.

Example: if `杜瑞博` is missing, copy a structurally similar sheet such as `博之睿`.

## 4. Amazon Extraction Logic

Amazon source files are settlement/account-history PDFs exported from Seller Central.

The key totals are usually visible in the summary area:

- Income / `收入`
- Expenses / `支出`
- Taxes / `税金`
- Transfers / `振込み` or settlement transfer amount

For non-Japanese locales, the same concepts may appear as localized labels, for example:

- Spanish: `Ingresos`, `Gastos`
- English: `Income`, `Expenses`, `Transfers`

### Amazon Parsing Rules

For each Amazon PDF:

1. Identify the company from the folder path.
2. Identify the platform country from the folder path or PDF naming convention.
3. Identify the report month from the PDF date range.
4. Identify the original currency from the marketplace/country.
5. Extract summary totals:
   - Income
   - Expenses
   - Transfers
6. Keep negative values exactly as shown in the PDF.

Important: a negative income value can be valid. It usually means the report period had refunds, credit adjustments, or reversals greater than sales. Do not force it to positive unless the source PDF proves the sign was parsed incorrectly.

### Amazon Exchange-Rate Rule

Amazon uses the exchange rate from the first working day of each month.

Use Chinese statutory working days and the ChinaMoney/CFETS RMB central parity rate.

Examples from Q1 2026:

| Month | First working day used |
| --- | --- |
| 2026-01 | 2026-01-02 |
| 2026-02 | 2026-02-02 |
| 2026-03 | 2026-03-02 |

The workbook may keep a month key such as `2026-01-01` or Excel serial month-start value for lookup, but the displayed rate date should be the actual first working day.

## 5. Walmart Extraction Logic

Walmart source files are statement summary PDFs.

Some Walmart PDFs may be scanned/image-based instead of selectable text. If text extraction returns blank or incomplete data, use OCR and validate against the visible PDF summary page.

The required Walmart fields are:

- Report date range
- Sales total
- Refund total
- Net sales in original currency
- Exchange rate
- Net sales in RMB
- WFS service fee total
- Other activity fee total, usually Walmart product advertising
- Total fee in original currency
- Total fee in RMB
- Paid amount in original currency
- Paid amount in RMB

### Walmart Parsing Rules

For each Walmart PDF:

1. Identify the company from the folder path.
2. Read the report date range from the statement header.
3. Extract the section totals:
   - Sales total
   - Refund total
   - WFS total
   - Other activity total
   - Paid amount
4. Keep fee and refund signs as shown in the report.
5. Calculate:
   - Net sales original currency = sales total + refund total
   - Total fees original currency = WFS total + other activity total
   - RMB amounts = original currency amount × exchange rate

Do not rely on the Walmart filename date as the report period. The filename date is often the payment date, not the statement period. Use the period printed in the PDF.

### Walmart Exchange-Rate Rule

Walmart uses the exchange rate for the day after the PDF report period ends.

If that next day has no ChinaMoney/CFETS published RMB central parity rate because it is a weekend or Chinese holiday, use the next available published working day.

Example:

```text
Report period: 2026-03-21 to 2026-04-04
Requested rate date: 2026-04-05
No published midpoint due to Qingming holiday/weekend
Use next available published date: 2026-04-07
```

## 6. Exchange-Rate Source

Use ChinaMoney/CFETS RMB central parity data.

Official page:

```text
https://www.chinamoney.com.cn/english/bmkcpr/
```

Historical parity API pattern:

```text
https://www.chinamoney.com.cn/ags/ms/cm-u-bk-ccpr/CcprHisNew?lang=en&startDate=07%20Apr%202026&endDate=07%20Apr%202026&currency=USD/CNY&pageNum=1&pageSize=10
```

When filling rates:

- Amazon monthly rate block uses the first working day of the month.
- Walmart period rows use the period-end next day, or next available published date.
- `JPY/CNY` can be calculated from `100JPY/CNY / 100`.
- `MXN/CNY` can be calculated from `1 / CNY/MXN`.

If a workbook formula depends on cached values and Excel has not recalculated yet, open and save the workbook in Excel or hardcode simple derived helper rates only when necessary and clearly documented.

## 7. Workbook Backfill Rules

### Amazon Rows

For each company sheet:

1. Match company.
2. Match platform country.
3. Match month.
4. Fill original-currency income, expenses, and transfers.
5. Fill or link the exchange rate.
6. Keep RMB columns formula-driven where possible.

If a company-country-month PDF is missing, leave the row as zero only after confirming no source PDF exists.

### Walmart Rows

For each company sheet:

1. Locate the bottom section headed `沃尔玛PDF报告日期范围`.
2. Insert rows if the section has fewer rows than the quarter's PDFs.
3. Fill one row per Walmart statement period.
4. Fill all three exchange-rate columns with the same USD/CNY rate for that statement period.
5. Use formulas for:
   - Net sales original currency
   - Net sales RMB
   - Total fee original currency
   - Total fee RMB
   - Paid amount RMB
6. Update the total row formulas to include all inserted statement rows.

## 8. Validation Checklist

Before marking the quarter complete, run these checks:

- All expected Amazon PDFs were discovered.
- All expected Walmart PDFs were discovered.
- No duplicate PDF was counted twice unless it represents a distinct period/company.
- Company sheets exist for every company with data.
- New company sheets were copied from a structurally similar template.
- Amazon monthly first-working-day rate dates are correct.
- Walmart rate dates follow period-end next-day logic.
- Total rows include all inserted Walmart rows.
- There are no visible formula errors:
  - `#REF!`
  - `#VALUE!`
  - `#DIV/0!`
  - `#NAME?`
  - `#N/A`
  - `未找到`
- Negative source amounts are checked against the source PDF instead of manually corrected.
- The workbook opens cleanly in Excel.

## 9. Common Issues

### Scanned Walmart PDFs

If Walmart text extraction is blank, extract the page image and run OCR. Group OCR tokens by visual row, then identify section totals by headings rather than fixed coordinates.

Fixed coordinates are fragile because the same Walmart statement can shift vertically depending on content length.

### Same Walmart File Names

Different company folders may contain PDFs with identical names, such as:

```text
MP_02102026_statement_summary.pdf
```

Cache OCR output with a company/path-based prefix or hash so one company does not overwrite another company's OCR result.

### Negative Amazon Income

Negative Amazon income can be real. Check the source PDF summary row before changing it.

Example interpretation:

```text
Income = sales + credits + refunds
If refunds/credits exceed sales, income may be negative.
```

### Chinese Sheet References

When formulas reference Chinese sheet names, quote the sheet name:

```excel
='倍蓝'!C2
```

Unquoted Chinese sheet references may create `#REF!` after workbook edits.

## 10. Git Safety

Commit only reusable documentation, scripts, and templates.

Do not commit:

- Raw Amazon PDFs
- Raw Walmart PDFs
- Working Excel files with financial data
- OCR images
- Extracted JSON/TSV data containing company financial data
- Local backups
- Temporary inspection folders

Recommended commit message:

```text
Add quarterly ecommerce tax reconciliation workflow
```
