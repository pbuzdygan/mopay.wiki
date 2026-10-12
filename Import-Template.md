# Importing data from the XLSX template

Mopay can import incomes, expenses, groups, month tags and savings goals from an Excel workbook. This page explains what the template looks like, which parts the import needs, how to fill it in, and what happens when a year already exists in Mopay.

Applies to Mopay **v2.0.2** and later.

## 1. Get the template

**Settings → Import & export → Download template** (or **Import… → Download template**). You get `mopay_import_template.xlsx` with one sheet named `YYYY`.

You can rename the file. Mopay accepts any `.xlsx` file, for example `mopay_import_template (1).xlsx` after a second download. Save it as an Excel workbook (`.xlsx`), not `.xls`, `.ods` or `.csv`.

## 2. What the template looks like

Column A holds the labels. Months are in columns B–M and the comment is in column N.

| Row | A | B … M | N |
| --- | --- | --- | --- |
| 1 | **Mopay Import Template** | | |
| 3 | **Incomes** | | |
| 4 | Name | Jan … Dec | Comment |
| 5 | Group: Example name | | |
| 6 | Example Income | 0 … 0 | |
| 7 | Group: Ungrouped | | |
| 8 | Example Ungrouped Income | 0 … 0 | |
| 9 | **End of Incomes** | | |
| 11 | **Expenses** | | |
| 12–16 | *(same layout as Incomes)* | | |
| 17 | **End of Expenses** | | |
| 19 | **Savings** | | |
| 21 | Example name *(goal title)* | | |
| 22 | Target | 0 | |
| 23 | Name | Value | |
| 24 | Example | 0 | |
| 25 | **End of Savings** | | |

The rows named *Example …* only show how to fill the template. **None of them are required.**

## 3. What must stay in the file

These elements are checked. If one is wrong, the import dialog says which sheet and cell to fix.

| Element | Rule |
| --- | --- |
| Sheet name | Rename `YYYY` to the year it contains, for example `2026`. One sheet per year. Delete any other sheets (notes, calculations). |
| Cell A1 | Must say `Mopay Import Template`. Do not delete or edit the title row. |
| Section labels | `Incomes`, `Expenses` and `Savings` in column A, in this order. Delete a whole section only if you have no data for it. |
| Amounts | A number, an empty cell (imported as 0) or `-` (no value for that month). |
| Entry names | Every row that has amounts needs a name in column A. |

Elements that are optional:

- `Group: Example name`, `Example Income`, `Example Expense`, `Example Ungrouped …` and the example savings goal;
- the `Name, Jan … Dec, Comment` header row;
- `Group: Ungrouped`. Rows without any group header are ungrouped;
- the `End of Incomes`, `End of Expenses` and `End of Savings` rows. They are recommended, but a section also ends at the next section label;
- blank rows between entries.

> Any template example row that is left in the file is imported as real data. The dialog warns about it before you confirm the import.

## 4. How to fill it in

### Quickest way: everything ungrouped

1. Rename the sheet to the year, for example `2026`.
2. Delete the rows `Group: Example name` and `Example Income` (and the same rows under Expenses).
3. Write your incomes over `Example Ungrouped Income` and insert more rows below it. Do the same for expenses.
4. Leave `End of Incomes` / `End of Expenses` below your last row.

```
Incomes
Name            Jan    Feb    Mar   …  Comment
Group: Ungrouped
Salary          5000   5000   5100  …  net
Bonus           -      -      1200
End of Incomes
```

### With groups

Each `Group: <name>` row starts a group (up to 40 characters). Every row below it belongs to that group until the next `Group:` row. Write `Group: Ungrouped` to return to entries without a group. Groups are created per section, so an income group and an expense group can have the same name.

```
Expenses
Name            Jan    Feb   …
Group: Home
Rent            1500   1500
Electricity     210,40 198
Group: Car
Fuel            320    -
Group: Ungrouped
Gifts           -      150
End of Expenses
```

A `Group:` row with no entries below it still creates an empty group.

### Amounts

| You type | Imported as |
| --- | --- |
| `1500`, `1500.5`, `-20` | the number |
| `1 500,50` (spaces, decimal comma) | 1500.5 |
| *(empty)* | 0 |
| `-` | no value for that month |
| `12 zł`, `1,234.56`, a date, `#DIV/0!` | **error**: shown with the cell address |

Formulas work if the spreadsheet app saved their calculated value, which Excel and LibreOffice do when you save the file.

### Comments and month tags

- **Comment**: column N of an entry row (up to 240 characters).
- **Month tag**: give a month cell a fill colour, a cell note/comment, or both. The fill colours are grey `#D9D9D9`, green `#92D050`, orange `#FFC000` and red `#FF0000`. Any other colour becomes grey. The note text becomes the tag text.

### Savings goals

Each goal is a small table: the title, then `Target` with the target amount next to it, then `Name | Value`, then one row per item. You can place up to four tables side by side (columns A, D, G, J) and stack more tables below each other. End the section with `End of Savings`.

```
Savings
Car            
Target         20000
Name           Value
January        1000
February       1500
End of Savings
```

### Several years in one file

Copy the sheet (right-click the tab → *Move or Copy* → *Create a copy*) and name each copy with its year: `2025`, `2026` … Each sheet is checked separately.

### Limits

Up to 6 MB per file, 20 sheets and 5,000 rows per sheet. Names are cut to 80 characters and group names to 40.

## 5. Importing

1. **Settings → Import & export → Import…**, then **Import** and choose the file.
2. Mopay checks the file without saving anything. You see one of these results:
   - **Template verified**: each year is shown with its number of incomes, expenses, groups and savings goals, plus any warnings;
   - **The file cannot be imported**: a list of problems with the sheet and cell of each. Fix them and choose the file again.
3. Review the years and press **Confirm import**.

## 6. When a year already exists in Mopay

Each year in the summary has a status:

| Status | Meaning | What happens on Confirm import |
| --- | --- | --- |
| Green: *Ready to import* | The year is not in Mopay yet. | The year is created with the data from the file. |
| Dashed: *Exists in DB* (default) | The year is already in Mopay. | **Skipped.** The existing data stays unchanged. |
| Orange: *Overwrite* (after clicking the year) | You chose to replace it. | You must also tick **Agree to overwrite: <years>**. All existing incomes, expenses, groups, month tags, comments, savings goals and savings items of that year are **deleted** and replaced by the file. |

Things to know before overwriting:

- Overwrite **replaces the whole year**. It does not merge or add rows. Anything that is in Mopay but not in the file for that year is lost.
- Other years are not affected.
- All chosen years are imported together. If anything fails, nothing is changed.
- If all years in the file exist and none is marked for overwrite, **Confirm import** stays disabled.
- **Export a backup first** (Settings → Import & export → Export…). An export file cannot be imported directly because it uses a different layout. Keep it as a record, or copy its rows into a template.

## 7. Troubleshooting

| Message | Fix |
| --- | --- |
| *Select an .xlsx file based on the Mopay import template* | Save the file as `.xlsx`. |
| *rename sheet "YYYY" to the year it contains* | Rename the sheet tab, for example to `2026`. |
| *sheet name "…" is not a year* | Delete extra sheets or rename them to a four-digit year. |
| *cell A1 must contain "Mopay Import Template"* | Restore the title in A1 or start from a fresh template. |
| *no Incomes, Expenses or Savings section label found* | Restore the section labels in column A. |
| *… amount "…" is not a number* | Type a plain number in that cell, leave it empty, or type `-`. |
| *formula without a calculated value* | Open the file in Excel or LibreOffice and save it again. |
| *row has amounts but no name in column A* | Add a name or clear the amounts. |
| *template example rows will be imported as real data* (warning) | Delete the example rows if you don't want them, or ignore the warning. |
| *The file could not be read as an XLSX workbook* | The file is damaged or not a real `.xlsx`. Save it again as an Excel workbook. |
| *The file exceeds import limits* | Split the years into several files or remove images and unused sheets. |
