# HostToolShelf (hosttoolshelf.com)

A directory of software for short-term-rental hosts with 1 to 5 listings: pricing tools, cleaning and turnovers,
all-in-one tools, and guidebooks. 14 tools, listed A to Z, not ranked.

Files:
- index.html: the four shelves and what makes the site different
- pricing.html, cleaning.html, all-in-one.html, guidebooks.html: one shelf each, a row per tool
- how-we-pick.html: who makes it, how tools are chosen, the order, who pays us (nobody yet), how prices are checked
- site.css: the look; shelf.svg: the mark and favicon

Every price was read on the vendor's own pricing page on 6 and 7 Dec 2026 (each row shows its own day). Each tool row carries data-name, data-src (the
page read) and data-checked (the day; left out where the price couldn't be confirmed), so Blackwire's code can tell when a
row is due to be read again (every 60 days, blackwire#85). A small script on each page turns a date older than 60 days
amber; without scripts the date still shows. No link pays Blackwire yet, and every link says so. Nothing is loaded from
other sites.

## Round 2 (7 Dec 2026)
- Read again on 7 Dec on each vendor's own page: iGMS, Host Tools, Hospitable, Smoobu, Lodgify, Hostaway, Hostfully, Touch Stay. Those rows carry data-checked 2026-12-07; the rest keep 2026-12-06.
- iGMS: no free plan (checked); headline is now the yearly price, monthly in brackets; holiday offer noted with its dates.
- Smoobu: 2-unit prices from its own calculator. Touch Stay: Starter for 2 properties. Hostaway: smallest form choice is 2 to 14 listings, 1 listing goes to a waitlist. Hostfully: Pro still shows no price; the free plan shows sponsored tips.
- Lodgify stays "Price not confirmed": the monthly view showed discounted figures we couldn't match to a plan.
- All-in-one rows have an "Includes" line, from the same vendor pages.
- Home no longer claims a 2-listing cost for every tool. how-we-pick names the two tools left out and why.
- Corrections: a footer link and a line on how-we-pick. No contact address is decided yet; that's Bryan's call, so the line doesn't give one.
- Look: home shelves 2 by 2 on desktop, smaller desktop buttons, column labels kept for screen readers, print at 10pt with ink-coloured source links.
