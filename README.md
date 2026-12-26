# Did a CSV import merge two SKUs?

You export six products and get six rows back. One SKU has changed from `00123` to `123`. A second product already uses `123`. A price update by SKU could now affect the wrong product.

[Download the LibreOffice Calc template](https://github.com/asmisha/csv-import-checks/releases/download/v1.0.0/sku-roundtrip.ots) · [Original CSV](before.csv) · [Returned CSV](after.csv)

![Calc flags both copies of 123. R-01 changed from 00123 and R-02 kept 123.](example.png)

## Try the example

Open `sku-roundtrip.ots` in Calc. Both CSV files are already represented in the blue cells. The data is synthetic and illustrates several possible mistakes in one round trip.

- **Read both results.** R-01 lost two zeros. R-02 still says `123`, so its row shows `SAME`. Both show `REPEATED` because the returned list contains two copies of `123`. **Also at** points from row 8 to row 9 and back.
- R-03 lost the last two significant digits of a long code. R-04 lost the literal SKU `NA`. R-05 kept `Bolt-B`. R-06 changed from `0000` to `0`.
- In **D8**, type `00123` as text. Both `REPEATED` flags should disappear, and R-01 should switch to `SAME`.

Recover lost codes from the untouched source. Padding every SKU to five digits would change the legitimate `123` as well.

## Check your own round trip

1. Keep the original export. You need a unique, stable row ID independent of the SKU on both sides, such as a product variant ID. Verify that both exports contain the expected records in the same order. Use at most **200 rows**.
2. Open each CSV in Calc. In [Text Import](https://help.libreoffice.org/latest/en-US/text/shared/00/00000208.html), check the delimiter, select both ID and SKU in the preview and set **Column type → Text**. Keep formula evaluation off. Compare a few values to the raw CSV, including a leading zero and the longest identifier.
3. Open a fresh template. Clear the **contents** of `A8:D207` while keeping the formatting. Copy the two imported columns without headers. Use **Paste Special** with text, numbers and dates enabled, formulas and formats disabled. Start the original pair at A8 and the returned pair at C8. Verify the pasted row counts and a few codes. Calc’s “Paste Only Text” can silently skip cells that were imported as numbers. Leave E:G intact. Keep automatic calculation enabled.
4. Review the results below before updating prices or inventory. Save a working copy as `.ods` to keep formulas and text formatting.

| Result | What to do |
| --- | --- |
| CHECK IDs | Correct missing, repeated or misaligned row IDs. The sheet compares corresponding rows. |
| USE TEXT | A value arrived as a number or other non-text type. Reopen the original files and import again as text. |
| MISSING SKU | Check the source and returned value for an empty cell. |
| CHANGED | Inspect the difference, including case and spaces. |
| SAME | The two SKU strings agree for this row. Also check the returned list. |
| REPEATED | The same returned SKU appears in multiple rows. Column G shows the first other matching sheet row. With three or more copies, check every flagged row, including pre-existing repeats. |

**Limits.** Fix input problems first and recheck. A blank result in F is not an all-clear. Matches use exact, case-sensitive text within `D8:D207`; codes in separate batches, case-insensitive matches in the target system and differences hidden by earlier conversions can escape detection. Rows omitted from both files are invisible. The sheet does not reconstruct missing values, join reordered data, or validate the source. It runs locally without macros or external data connections.

## What if one SKU has several lots?

A repeated SKU can be correct in a warehouse report. For example, two rows for product `00010` may describe lots `00001` and `00002`. Keep both rows and compare quantities by product and lot. Our [worked example in Excel for Odoo exports](https://github.com/asmisha/odoo-lot-examples#1-inventory-at-date-by-lot) shows how a total of 10 can hide two errors.

## Report a problem

[Open an issue](https://github.com/asmisha/csv-import-checks/issues) with a made-up example, your Calc version and the result you expected. Issues are public. Keep customer data, real exports and screenshots of your own records private.

Tested in LibreOffice Calc 26.8.4.1 on macOS (Apple silicon). Created by asmisha with AI assistance. The template, sample CSVs, preview and guide are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit asmisha, link the license and indicate any changes when sharing.
