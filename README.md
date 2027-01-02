# NSF-ultimate-A-level-guide
A lightweight, static web app built to organize A-level practice papers by subject, school and year. It automatically tracks completion, total scores, percentages along with grades.
## Why I Built This
I personally had re-took my A-levels during National Service. I found that one of the biggest issue was the lack of structure. Because retaking is mostly unexpected, many candidates may have misplaced or thrown away their school materials. As such, I have decided to create a structured and concised webpage to tackle this issue, hoping to bridge the gap between an individual who desires to score better, and access to materials. 
## Key Features
-**Organized by Subject, Year & School: ** Dynamically reads papers from `papers-data.js` so new years (like 2027/2028) can be added easily without changing the core logic
-**Persistent Progress:** Uses `localStorage` to save checked papers, individual scores and per-school/year grades automatically in the browser.
-**Auto-Calculated Totals:** Groups completed papers by school and year using a `Map`, sums marks, calculates percentages, and excludes "Answer Key" documents from score totals.
## Tech Stack
-HTML, CSS (Flexbox), and vanilla JavaScript
-`localStorage` for client-side persistence
-Hosted on GitHub Pages

## How to Add New Papers
Open `papers-data.js` and add new entires under the mstching subject and year:
`"Year": {"School Name": { "Paper Label": "link-or-path" } }`