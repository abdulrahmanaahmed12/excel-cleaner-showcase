# Murattab (مرتّب): Arabic Excel and CSV cleaner

A web tool that tidies messy Arabic spreadsheets. Everything runs in the browser, so the file is never uploaded.

- One spelling per name, one date format, one phone format, Arabic digits to 0-9
- Every change is shown and can be unticked before it is applied
- Repeated rows are shown to you and removed only if you choose
- Merge files, compare two versions, download a clean copy and a change report
- English and Arabic, laptop and phone

Built with TypeScript and Vite. The source code is private; this repository shows the product.
All screenshots use made-up sample data.

**Limits:** the clean copy holds values only (no colours, number formats, formulas or merged cells), hidden sheets become visible (the tool warns you), and old .xls files need saving as .xlsx first.

![Home](screenshots/home.png)
![Choose fixes](screenshots/choose-fixes.png)
![Review every change](screenshots/review.png)
![Repeated rows](screenshots/duplicates.png)
![Compare two files](screenshots/compare.png)
![Arabic](screenshots/home-arabic.png)
