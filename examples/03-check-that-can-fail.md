# 03 — Rewrite a done-when that can't fail

Weak:

DONE-WHEN
The booking page looks cleaner and the export works.

Nothing in that line can be run by someone else, and nothing in it can fail — so it cannot confirm anything. "Works" is a verdict, not a check.

Rewritten:

DONE-WHEN
At 1280px and 390px the page has no horizontal scroll; the export saves a PDF whose row count equals the number of bookings in the sample data for that day; the page's automated checks exit 0.

Now each piece has an observation and a way to fail: a viewport width where scrolling would show, a count that can mismatch the source, an exit code that can be non-zero. Three checks, three possible reds.

The move is the same every time: name the thing to look at, then the result that would make it fail.
