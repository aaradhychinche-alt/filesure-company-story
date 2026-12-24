# Tarangini Packaging — a company story from its filings

A single page that turns one company's MCA filings into something a business owner can read in a minute.

Built as a take-home project for FileSure. The company and every figure in the sample data are invented.

**Live:** https://aaradhychinche-alt.github.io/filesure-company-story/

## What it does

- Reads a `filings` JSON file (the shape FileSure supplied) and tells the story: incorporation, share allotment,
  a bank loan and its repayment, director changes, and the accounts year by year.
- Draws revenue and profit as charts, with every figure normalised to ₹ lakh first.
- Finds the problems in the data and says what it did about each one, instead of quietly fixing them.
- Handles an empty file, invalid JSON, a wrong shape, and a file with thousands of filings.
- Works on a phone as well as a laptop.

## The problems it finds in the sample data

1. **Three units in one file.** Rupees, lakhs and crores, with the unit carried as a field per filing.
   Everything is converted to lakhs before it is drawn.
2. **The same filing twice.** `S1081` appears twice with identical figures, once as `29/10/2019` and once as
   `2019-10-29`. Counted once.
3. **Two date formats.** Day/month/year in one row, year-month-day everywhere else. Both parsed into real dates.
4. **One year filed twice, once revised.** FY2021-22 has ₹402.9 L and then ₹412.9 L marked Revised.
   The revised filing replaces the original; adding them would double the year.
5. **A missing year.** No accounts for FY2020-21. Shown as a gap, not interpolated.
6. **A year that cannot be right in its unit.** FY2023-24 shows ₹8.91 L between ₹638 L and ₹1,124.6 L.
   Left as filed, outlined and flagged, with the alternative reading (₹891 L if it was meant as crores) stated
   as a question rather than applied.
7. **A loan repaid before it was registered.** Repaid 30 Jun 2019, registered 20 Jan 2020.
   Both entries kept and the contradiction shown.
8. **A director change.** Arvind Rao left and Farah Khan joined on the same day, 2 Dec 2020.

## How it is built

One static `index.html`. No framework, no build step, no network calls. The analysis lives in `analyse()`,
which takes the raw JSON and returns the years, the events, the problems and the headline numbers; the render
functions only draw what it returns. Charts are hand-written SVG so they scale with the viewport and stay
readable at 360 px wide.

## Running it

Open `index.html` in a browser. To serve it locally: `python3 -m http.server` and open `http://localhost:8000`.
