# Murattab (مرتّب)

> Tidy messy Arabic Excel and CSV files in the browser, in English and Arabic.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Web Workers](https://img.shields.io/badge/Web%20Workers-555555?style=flat-square&logo=javascript&logoColor=white)

**Live:** https://murattab.abdulrahmanbh.com

## Overview

A web app that unifies names, dates, phone numbers and digits, finds repeated rows, and merges or compares files. The file is processed on your device and is never uploaded.

## Features

- Every change is shown and can be unticked before it is applied
- Repeated rows are removed only if you choose
- Merge files and compare two versions
- Download a clean copy and a change report, or copy the table straight into Excel or Google Sheets
- Merge different spellings of a value, with your approval and undo
- Your choices are remembered for a file with the same columns
- An xlsx file keeps its colours, number formats, formulas, merged cells and hidden sheets
- Old xls files open too (without their colours and fonts)
- Works on laptop and phone
- An About page with the idea and features
- Split a sheet into one file per branch, or make a phone contacts file from it
- Open a WhatsApp message with each person's name (you press send)
- Bring columns from another file by a shared column, and total by group
- Wrong IBANs are flagged
- Empty rows can be removed, and non-numbers in amount columns are flagged
- Works without a connection after the first visit
- A report button for visitors, with an optional note and photo

## How it works

```mermaid
flowchart LR
    A[Excel or CSV] --> B[Proposed changes]
    B --> C{You review}
    C -- accepted --> D[Clean copy]
    C -- rejected --> E[Value stays as it was]
    D --> F[Change report]
```

## Screenshots

<table>
<tr>
<td width="50%" align="center"><img src="images/murattab1.jpg" alt="Home"><br><sub>Home</sub></td>
<td width="50%" align="center"><img src="images/murattab2.jpg" alt="Choose what to fix"><br><sub>Choose what to fix</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/murattab3.jpg" alt="Review every change"><br><sub>Review every change</sub></td>
<td width="50%" align="center"><img src="images/murattab4.jpg" alt="Repeated rows"><br><sub>Repeated rows</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/murattab5.jpg" alt="Compare two files"><br><sub>Compare two files</sub></td>
<td width="50%" align="center"><img src="images/murattab6.jpg" alt="Arabic interface"><br><sub>Arabic interface</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/murattab7.jpg" alt="Download and more tools"><br><sub>Download and more tools</sub></td>
<td width="50%" align="center"><img src="images/murattab8.jpg" alt="WhatsApp messages"><br><sub>WhatsApp messages</sub></td>
</tr>
</table>

## Tech stack

- TypeScript
- Vite
- Web Workers
- read-excel-file and write-excel-file

> [!NOTE]
> All people and records shown are made up. 
