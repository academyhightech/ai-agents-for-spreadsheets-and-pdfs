# Find the missing evidence

**Optional technical lab · Project 06 · Windows with Docker Desktop**

A supplier billed four cable kits. Your order lists three. A delivery charge appears on the same invoice. Which documents would help, and which decisions must stay open?

Complete Project 06 in the book first. The spreadsheet gives you the amounts. This lab demonstrates a separate decision about evidence. It never pays, sends messages or changes a source file.

## Before you start

Use an instructor-prepared computer with Docker Desktop running Linux containers and Ollama serving qwen3.5:9b on the host. The first download needs internet access and several gigabytes of disk space. On the test computer the loaded model occupied about 5.6 GB. Check whether your organization needs a paid Docker Desktop subscription. The model runs locally with no metered AI API. The editor may ask you to create a local owner account. No hosted n8n account is needed.

Use only the supplied fictional documents. After extracting the ZIP, open the folder that contains this guide and compose.yaml. All paths below start here. Use the Practice folder beside this guide for the lab. Keep it separate from the book’s main Practice folder and from Evidence shelf. The Practice folder is mounted read-only inside the editor. The instructor starts the local editor as described in Setup.md.

## Follow the decision

1. Open the local editor at http://localhost:5698. Open the workflow your instructor imported from Evidence104.json. If it is missing, import it from that file. Leave it inactive and run it manually. Do not connect accounts, activate triggers or add payment actions.
2. Open the output of **Check the source rows**. Expect KNOWN, Cable kit, 3 ordered and 4 billed. Check Order.xlsx, Records row 3, against Invoice.pdf, page 1, line 2. The association between this workbook and PO-104 is given in the exercise. The workbook itself has no order number.
3. Inspect **Ask local model**. It sees the item, quantities, delivery line and order reference. The only accepted pair is RECEIPT for the goods and AMENDMENT for the fee. If the response is absent or inconsistent, the workflow should stop for a person. Treat any execution error as a stop.
4. Inspect **Keep the decision open**. With an empty Archive, expect HOLD GOODS and HOLD FEE. A hold can also mean the file is unreadable, inconsistent or ambiguous. Check the source folder before saying a document is missing.
5. Copy Amendment.pdf from Evidence shelf into Practice/Archive. Run the workflow again. Expect HOLD GOODS and CHECK SIGNATURE. Read Amendment.pdf, page 1. The fee is the only item covered. A name in the signature field does not prove the signature is genuine.
6. Copy Receipt.pdf into the same Archive folder. Run again. Expect CHECK RECEIPT and CHECK SIGNATURE. Compare the receipt with the actual order. Even if all four kits arrived, someone must explain why the order lists three.
7. Keep both documents in place. Open the workflow imported from Evidence205.json and run it manually. If it is missing, import it first. The inputs now come from Order-new.pdf, page 1, line 1, and Invoice-new.pdf, page 1, lines 2 and 3. Neither PO-104 document covers PO-205. Expect both holds.

If a run ends with STOP, do not bypass the check. Record the node, file and question for a person. A successful execution alone tells you nothing about whether the invoice is correct.

## Boundaries

This is a fixed teaching case. The model recommends evidence types from a short list. A separate rule checks those choices before the workflow searches the Archive for Receipt*.pdf and Amendment*.pdf. The search handles supplied English text PDFs only. It assumes three invoice lines in the supplied layout, two unique order items, and one delivery charge. It does not support OCR, multiple currencies, other suppliers or arbitrary document layouts. Use a fresh copy of the ZIP to repeat the exercise.
