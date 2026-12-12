# Web Data Extraction & Google Sheets Automation

## Problem
Collecting structured data from many public web pages by hand is slow, and re-checking what is already collected wastes even more time.

## Solution
A resumable n8n workflow that visits list pages on up to 4 configured sites, extracts detail-page fields with CSS selectors, de-duplicates against Google Sheets, appends only new rows, logs failures separately, and resumes from recorded progress on the next run.

## Tools
n8n (HTTP, HTML Extract, Code, IF, Merge, Split In Batches), Google Sheets. No paid scraping API.

## How it works
Site Config → read progress + existing URLs → build page queue → fetch list pages → extract detail links → polite-delay detail fetching in batches → extract fields → dedup → append new rows / log errors → update progress → run summary.

## Setup
Import `workflow.json`, create the Data/Progress/Errors sheet tabs, replace the sheet ID placeholder, connect Sheets credentials, and replace the EXAMPLE sites with real URLs and per-site selectors. Check each site's robots.txt and keep request rates polite. Public pages only — no login walls, CAPTCHAs or JavaScript-rendered pages.

## Test status
Built; an execution-success screenshot was captured during development, but the EXAMPLE sites extract nothing until real sites/selectors are configured. Small resumable runs by design — very large volumes take weeks at polite rates. No results claimed.


## Contact
Faizan Ahsan — Full Stack Developer, AI Automation and Web Developer
- Portfolio: https://faizanahsan.is-a.dev/
- LinkedIn: https://www.linkedin.com/in/faizan-ahsan-461680359/
- Email: ahsanfaizan170@gmail.com
