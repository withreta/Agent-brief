# FICTIONAL example — when the stop line fires

*The note:*

WHAT I WANT
The bookings page gets a "Download day sheet" button that saves one day's bookings as a one-page PDF.

HOW I'LL KNOW IT'S DONE
On a phone the button shows without scrolling sideways; the downloaded PDF opens and lists the same bookings as the day on the screen, in time order.

WHAT IT SHOWS ME
The last few lines the command printed, and the first page of the PDF.

WHAT IT MUST NOT TOUCH
How bookings are saved. The other pages.

WHEN TO STOP
If the booking data has no date or no time: stop, tell me which pieces of information it does have, and ask. Don't add anything to the data, and don't make up times.

---

*What happened (fictional):* the agent read the data and found each booking carries a weekday (`day`) and a half of the day (`slot`: morning or afternoon) — and nothing else. It stopped before writing any code, and said:

> There is no date and no start time in this data. What each booking has: day (a weekday), slot (morning or afternoon). I can't sort the day sheet by time from this. Two ways forward: sort by weekday then morning/afternoon, or add a time to the data first.

The note was changed; the data was not.

What made the stop line work: it named something the agent could check for — a missing piece of information — instead of "ask if unsure". One look at the data ended the attempt, before an invented time could end up in a PDF.
