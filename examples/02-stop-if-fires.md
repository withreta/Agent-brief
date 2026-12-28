# FICTIONAL example — when the stop condition fires

*The brief:*

OBJECTIVE
Add a "Download day sheet" button to the sample booking page that saves one day's bookings as a one-page PDF.

DONE-WHEN
The button renders at 390px wide; the saved PDF has one row per booking for the chosen day, in start-time order; the page's automated checks exit 0.

EVIDENCE
Quote the last five lines of the check run and attach the first page of one generated PDF.

OUT OF SCOPE
No change to how bookings are stored, no time-zone work, nothing outside the sample booking page and its tests.

STOP IF
The sample booking data has no date or no start time: stop, list the fields that exist, and ask. Do not add fields to the data or invent times.

---

*What happened (fictional):* the agent read the sample data and found bookings carry `day` (a weekday) and `slot` ("morning" or "afternoon") — no clock time, no date. It stopped before writing anything and reported:

> No start-time field exists. Fields present: day (weekday), slot (morning/afternoon). Sorting by start time is not possible from this data. Options: sort by day then slot; or add a time field to the sample data.

The brief was changed; the data was not.

The useful part is the shape of the stop line: it names an absence the agent can check for — a missing field — instead of a vague "if unsure, ask". One read of the data ended the attempt, before a sort built on invented times could exist.
