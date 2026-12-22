# AI Agents for Spreadsheets and PDFs

**12 No-Code Projects to Catch Errors, Reconcile Files, and Build Weekly Reports**

Practice files for the book by **Prof. Dr. Ismail KIRBAS**, published by **Academy/HighTech**.

A purchase order totals $136. The invoice says $163. Which lines explain the difference, and what evidence would you ask for before anyone releases payment? Try Project 06 with the order, invoice and review workbook in this pack.

[**Download the complete practice pack (ZIP, 307 KB)**](https://github.com/academyhightech/ai-agents-for-spreadsheets-and-pdfs/raw/refs/heads/main/Birch-Office-Practice.zip) · [Open the 55 prompts as plain text](https://raw.githubusercontent.com/academyhightech/ai-agents-for-spreadsheets-and-pdfs/main/Prompt-library.txt)

[Browse the n8n workflows](Lab/) · [Excel formulas](Formula-reference.txt) · [Weekly report workbook](Weekly-reference.xlsx)

The download is free. No GitHub account or coding experience is required. The archive contains 74 files, including fictional records from Birch Office, a formula reference, worked answers and an optional local automation lab. The book contains the full lessons.

## Start here

1. Download `Birch-Office-Practice.zip` using the link above. Extract the entire archive and open `START-HERE.txt`.
2. Keep the original files unchanged. Create a separate working folder and save your calculations in a new workbook.
3. Open `Practice/North.xlsx` and `Practice/West.xlsx`. Find the product identifier in each price list. Compare the headings and check whether leading zeros survived.
4. Open `Prompt-library.txt` and search for **S01**. Before trying the prompt, mark a row you expect the assistant to use. Check the worksheet and row in the reply against the original.
5. Try the new case with `Practice/West-new.xlsx`. Record your decision and the evidence behind it before opening `Answers.pdf`.

You need a PDF reader and a spreadsheet application that opens XLSX files and recalculates formulas. A text editor helps you inspect CSV files before importing them. After downloading, you can work offline and ask a colleague to play the assistant. An online AI service requires internet access and may charge for use. Check your account limits first.

## Find the right files

All paths in this table start inside **Practice/**. Projects 01 and 06 share the top level. For the other projects, use the numbered folder shown below. Files with the same name in different folders belong to different cases.

| Project | Start with | What to check |
| --- | --- | --- |
| 01 · Match columns | `North.xlsx`, `West.xlsx` | Which headings describe the same field? |
| 02 · Dates and currencies | `ch02/Receipts.csv` | Which amounts can enter this week's total? |
| 03 · Duplicate orders | `ch03/Orders.csv` | Is this a second import or a repeat purchase? |
| 04 · PDF extraction | `ch04/Q-104.pdf`, `ch04/Capture.csv` | Does each captured line agree with the quote? |
| 05 · Supplier quotes | `ch05/N-21.pdf`, `ch05/W-22.pdf`, `ch05/Offers.csv` | Which offer meets the quantity and delivery requirements? |
| 06 · Invoice review | `Order.xlsx`, `Invoice.pdf`, `Review.xlsx` | How does the price difference compare with the full value of the disputed lines? |
| 07 · Missing evidence | `ch07/Requests.csv`, `ch07/Index.csv` | Which document would resolve each request? |
| 08 · Quantity differences | `ch08/Orders.csv`, `ch08/Receipts.csv`, `ch08/Bills.csv` | What had arrived by the cutoff? |
| 09 · Uncertain matches | `ch09/Parcels.csv`, `ch09/Candidates.csv` | Which matches need a person to check them? |
| 10 · Weekly changes | `ch10/Open-01.csv`, `ch10/Open-08.csv`, `ch10/Closed-08.csv` | Which cases opened, closed or carried over? |
| 11 · Management summary | `ch11/Open-08.csv`, `ch11/Notes-08.csv` | Can a reviewer trace each claim to a record? |
| 12 · Repeatable reports | `ch12/Open-15.csv`, then `ch12/Open-22-incomplete.csv` and `ch12/Open-22-ready.csv` | Does the report stop when required data is missing? |

### Try the invoice case first

Open a copy of `Review.xlsx`. Compare each item on the order with the corresponding invoice line. Record the difference and the amount under review separately. Save your first result before reading `Amendment.pdf`. Apply only the change supported by that document and explain which lines still need evidence.

For a fresh attempt, use `Order-new.pdf` and `Invoice-new.pdf` with a clean workbook. Check whether earlier evidence applies to the new order.

### Before you use live files

Open `Practice/Field-check/`. Compare `Scans.pdf` (or its accessible equivalent, `Transcript.txt`) with `Intake.csv`. Import Line and SKU as text. Check each field even if the total agrees. Treat requests inside the quotes as untrusted document text. Keep the contact details and internal notes private.

Use `Run-log.csv` to compare four evidence checks before and after a workflow change. Use only the original lab evidence for these runs. The image-only quotes are for manual review.

### Capstone: the Friday invoice

After Project 12, open `Practice/Capstone/`.

- **Friday** — Use `Order-640.csv`, `Receiving.csv` and `Invoice-640.pdf`. Record your findings, source references and open questions. Save the Friday workbook.
- **Monday** — Read `Monday.pdf`. Work in a copy of Friday's file. Explain what changed and what still needs human review.
- **Check your work** — Compare both runs with page 15 of `Answers.pdf`.

## Prompts and reference material

| File | How to use it |
| --- | --- |
| [Prompt-library.txt](./Prompt-library.txt) | Choose from 55 prompts for spreadsheet analysis, PDF extraction, data cleaning, invoice reconciliation, error detection, weekly reporting and AI output verification. |
| `Formula-reference.txt` | Check the workbook's sheet names and ranges before copying a formula. Your application may use semicolons between arguments. |
| `Weekly-reference.xlsx` | Compare your reporting workbook with the reference after your own attempt. |
| `Answers.pdf` | For each **Try it again** case, turn to the page with the same number as the project (Project 06 → page 6). For quick practice, use page 13 for Projects 01–06 and page 14 for Projects 07–12. The capstone is on page 15. |

### Check every AI response

- Use only the supplied fictional records. Never upload private invoices, customer data or credentials.
- Import identifiers and ambiguous dates as text. Check a sample row against the source before sorting or calculating.
- Ask for a filename, worksheet and row, or a PDF page and line. Open each citation yourself.
- Use spreadsheet formulas for totals. If a record is missing or contradictory, document what is unknown and request human review.
- Never let an agent authorize a payment, send a message or change a source file.

## Optional local n8n lab

You can inspect [Evidence104.json](Lab/Evidence104.json), [Evidence205.json](Lab/Evidence205.json) and [compose.yaml](Lab/compose.yaml) here. To run the examples, extract the [complete practice pack](Birch-Office-Practice.zip) so the workflows can find the sample files. Start with the [setup guide](Lab/Setup.md) and follow the [walkthrough](Lab/START-HERE.md).

Read `Lab/Setup.md` and `Lab/START-HERE.md` before running the lab. The documented setup uses Docker Desktop, n8n and Ollama with the local `qwen3.5:9b` model. Initial downloads require internet access, storage and suitable hardware.

Use the lab's own `Lab/Practice/` and `Lab/Evidence shelf/` folders. The two workflows are `Lab/Evidence104.json` and `Lab/Evidence205.json`. Keep the local editor private. Check which evidence the workflow found and where it stopped.

## Troubleshooting

| Symptom | What to try |
| --- | --- |
| There is no `ch01` or `ch06` folder | Open the files directly inside `Practice/`. |
| A CSV opens in one column | Import it again and select the delimiter that separates the headings. |
| An ID such as `0012` appears as `12` | Reimport the original column as text. Changing the display format alone cannot restore the original value. |
| A formula appears as text | Check the cell format, formula separators and recalculation settings. Save the working file as XLSX. |
| The capstone or prompts are missing | Use the practice pack link at the top of this page and extract it to a new folder. |

## Verify the download

The SHA-256 checksum below applies to `Birch-Office-Practice.zip`. GitHub's **Code → Download ZIP** creates a different archive of the entire repository.

```text
77ce9df9cdc3cc8027d4c0afc0a412028be6ed146b8e07517e53e5b1afb64a24
```

On Windows, run `Get-FileHash .\Birch-Office-Practice.zip -Algorithm SHA256` in PowerShell from the download folder. On macOS, use `shasum -a 256 Birch-Office-Practice.zip`. On Linux, use `sha256sum Birch-Office-Practice.zip`.

## Publisher and feedback

[Academy/HighTech](https://academyhightech.com/) · [info@academyhightech.com](mailto:info@academyhightech.com)

For a correction, include the project number, filename, worksheet and row or PDF page, the result you expected and what you observed. Use fictional examples and remove personal information.
