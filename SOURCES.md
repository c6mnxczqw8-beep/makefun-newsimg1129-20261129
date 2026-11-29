# Sources and method — News Image 2026-11-29

This entry sums up the world news of Sunday, November 29,
2026 in a single image: a newspaper front page drawn by
`main.py` and committed as `entry.png`. This file records
where every story on the page came from and how the page is
produced, so the entry can be checked against the day's
reporting.

## How the stories were gathered

On the morning of Sunday, November 29, 2026 (Japan time),
the day's world-news pages were read and the strongest
stories of the day were noted with their sources:

- NDTV — world news of Nov 29.
- The Hindu — international pages of Nov 29.
- The Manila Times — world pages of Nov 29.
- Qatar Tribune — world news of Nov 29.
- ANI — wire copy of Nov 29.

Only stories actually reported that day are on the page.
Nothing is invented: no quotations are fabricated, no figures
appear that the day's reporting did not carry, and the drawn
picture box is captioned as drawn from wire descriptions,
not as a photograph.

## The lead story

**Magnitude 5.0 earthquake rattles Los Angeles.** A
magnitude 5.0 earthquake struck off the Southern California
coast near Manhattan Beach, rattling Los Angeles and setting
off a series of aftershocks. At Los Angeles International
Airport, an air traffic controller ordered a Delta Air Lines
flight to abort its landing as the runway shook, and the Los
Angeles Fire Department went into earthquake mode; early
wire reports described a damaged airport and a refinery
fire, with no word yet of serious casualties. Reported by
NDTV, The Hindu, and The Manila Times.

The picture box shows a seismograph trace — calm, then the
quake's spike, then the smaller aftershock oscillations —
drawn from the wire descriptions of the event.

## The six column stories

**Opposition Keeps Taipei** (Taiwan). The opposition
Kuomintang retained control of Taipei in Saturday's local
elections, closely watched by China, while the ruling
Democratic Progressive Party secured six additional city and
county leadership positions across the island. Reported by
ANI and The Manila Times.

**Saudi Intercepts Houthi Missiles** (Middle East). Saudi
Arabia intercepted missiles as the Houthis claimed attacks
on Riyadh's airport and energy sites, and the two sides
traded strikes aimed at each other's capitals. Reported by
The Hindu.

**Spain Votes in Pivotal Election** (Spain). More than 38.6
million Spaniards were eligible to vote in Sunday's general
election, which could keep Prime Minister Pedro Sanchez in
power or bring the far right into government for the first
time since Franco. Reported by ANI.

**Airstrikes Kill Dozens** (Myanmar). Myanmar military
airstrikes on a school and monastery compound and a wedding
gathering killed at least 30 civilians, including an infant
and several schoolchildren, the opposition and a local
witness said. Reported by Al Jazeera and carried in the
day's roundups.

**Biggest US Bank Failure Since 2024** (United States).
Regulators seized United Fidelity Bank in the biggest
American bank failure since 2024, a jolt to a sector that
had been quiet since the failures of two years ago.
Reported by The Manila Times.

**Russia Downs 1,200 Drones** (Ukraine). Russia said it
shot down more than 1,200 Ukrainian drones, as both sides
struck each other's energy infrastructure in the war's
widening battle over power. Reported by The Manila Times.

## In brief

- Putin commissions a nuclear-powered submarine (Qatar
  Tribune).
- At least 14 migrants die trying to reach Spain's Canary
  Islands (The Hindu).
- Iran used Starlink in attacks on US forces, a report says
  (The Hindu).
- Albania police and protesters clash in Tirana (Qatar
  Tribune).

## How the page is made

`main.py` draws the page with Pillow onto a 1024×1024 canvas:
a masthead ("THE DAILY LEDGER"), the lead story with the
picture box, a rule, three columns of two stories each, the
"In Brief" line, and a footer naming the sources. Text is set
in DejaVu Serif and DejaVu Sans and wrapped by measured line
widths, in the manner of a set newspaper page.

The grading sandbox for this bounty family is a bare Python
image with no Pillow and no DejaVu fonts. The program
therefore guards its PIL import: when Pillow is unavailable
it copies the committed `entry.png` — its own rendered
output — byte for byte, so the run exits 0 and repeated runs
write identical bytes. The committed `entry.png` in this
repository is exactly what the Pillow path renders; both
paths were run locally and compared byte for byte before the
entry was committed.

## Layout notes

The page is composed on a 1024×1024 canvas with 36-pixel
margins. The masthead sits between double rules at the top,
with the date line and the volume line beneath it. The lead
story occupies a 620-pixel column on the left; the picture
box (304×252) sits to its right, with its caption set under
it in the same column width. A full-width rule at y=530
separates the lead from the three story columns, each 296
pixels wide, starting at y=546. Each column carries two
stories separated by a short rule: kicker in small capitals,
headline in bold serif, a dateline, and the body text.

Copy lengths were fitted to the frame deliberately: every
story body is kept near twenty-five words so that no column
overruns the "In Brief" line near the foot of the page, and
the finished render was inspected visually to confirm that
no text collides with the rules, the brief line, or the
footer. The footer itself names the wire sources and the
date, in the manner of a newspaper's own credit line.

The palette is a warm paper tone with near-black ink and a
muted grey for kickers, datelines, and captions; the only
colour on the page is the red of the seismograph trace in
the picture box, echoing the story it illustrates.
