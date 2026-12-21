# Baker Law Storm Monitor Watch List

Last updated: 2026-12-21 (about 13:50 UTC)

Items below are leads to re-verify, not verified facts. Source pages open when fetched with curl from the shell and a browser user agent. "First added" is the date the item entered this file. The 2026-12-21 digest window ended 2026-12-21; that run finished before any Dec. 21 or Dec. 22 storm reports, so the next run should start its storm report query at 2026-12-21.

1. **FEMA DR-4935-TX filing date: Dec. 29, 2026 or Jan. 28, 2027?** (first added 2026-11-17; changed 2026-12-21)
   - Status: on 2026-12-21 FEMA's declarations data showed lastIAFilingDate 2027-01-28 on all 26 county records (refresh stamp 2026-12-18). Through 2026-12-16 the field read 2026-12-29. No FEMA, Governor or news announcement of an extension was found. The SBA Federal Register notice still reads "Physical Loan Application Deadline Date: December 29, 2026."; economic injury July 30, 2027. Disaster includes Bexar County.
   - Look for: a FEMA or Governor's release announcing the extension; an SBA amendment in the Federal Register moving its date; the API field changing again.
   - Post trigger: a deadline reminder, if Brandon asks for one. Eight digests have raised the date; none has been drafted. Quote dates from sources, never calculate them.
   - Last sources: https://www.fema.gov/api/open/v2/DisasterDeclarationsSummaries?$filter=disasterNumber%20eq%204935 , https://www.govinfo.gov/content/pkg/FR-2026-11-12/html/2026-23016.htm , https://www.federalregister.gov/api/v1/documents.json?per_page=20&order=newest&conditions%5Bterm%5D=%22FEMA-4935-DR%22
   - Drop after 2027-01-28 unless extended again.

2. **Severe storm forecast for Tuesday, Dec. 22, 2026, and a Christmas cold front** (first added 2026-12-21)
   - Status: forecast only. SPC Day 2 outlook issued Dec. 21: slight risk from the central and southern Plains to the central Gulf Coast, large hail, damaging winds, a few tornadoes. Houston, East Texas and DFW stations were forecasting storms Tuesday; the Express-News had a "Christmas freeze for South Texas?" story.
   - Look for: storm reports dated Dec. 21 through 25, NWS damage surveys (PNSHGX, PNSSHV, PNSFWD, PNSLCH, PNSEWX), news of damaged structures; freeze damage (burst pipes) reports.
   - Post trigger: the usual criteria.
   - Last source: https://mesonet.agron.iastate.edu/cgi-bin/afos/retrieve.py?pil=SWODY2&limit=1&fmt=text
   - Drop after the next run reports the outcome.

3. **Dec. 13, 2026 hail and wind: Trinity, and Tomball / Katy / Fulshear** (first added 2026-12-14)
   - Status: hail estimated at 3 to 4 inches at Trinity, 1.5 to 1.75 inch around Katy, Fulshear and Tomball, 1 to 1.25 inch in Brazoria County; confirmed damage is only poles, lines, festival tents and trees. Rechecked 2026-12-21: still no report of damaged roofs, homes or vehicles. easttexasnews.com (Trinity County) returned 403 on 12-21.
   - Look for: news, county or NWS reports of roof or vehicle damage; an insured-loss estimate; Insurance Council of Texas hail claims counts.
   - Post trigger: many damaged structures (criterion d), any confirmed structural damage in Brazoria County (criterion c), or a figure of $1 million or more.
   - Last source: https://mesonet.agron.iastate.edu/geojson/lsr.geojson?states=TX&sts=202612130000&ets=202612162359
   - Drop if no damage report by 2026-12-28.

4. **Burkburnett tornado, Dec. 5, 2026 (Wichita County)** (first added 2026-12-07, updated 2026-12-21)
   - Status: NWS Norman Update #3 (Dec. 18): EF2, 115 to 120 mph, path now 13 miles (was 12), start 6 N Iowa Park. EF2 damage was debarked trees and a destroyed outbuilding; Thrift homes "high end EF1". The EF2 draft is in the 2026-12-14 digest and says "12 mile path"; the 12-21 digest flags that correction.
   - Look for: a damage figure, a count of destroyed homes, any state or federal declaration.
   - Post trigger: redraft only for a declaration or a damage figure of $1 million or more.
   - Last source: https://mesonet.agron.iastate.edu/cgi-bin/afos/retrieve.py?pil=PNSOUN&limit=4&fmt=text
   - Drop if no change by 2027-01-08.

5. **Nacogdoches County tornado, Dec. 5, 2026** (first added 2026-12-07)
   - Status: not drafted. EF2, 125 mph, 4.24 miles; three residences. No change on 12-16 or 12-21 (the newest NWS Shreveport statement covers a Dec. 3 Louisiana tornado).
   - Look for: a county count above a handful of structures, a damage figure, a declaration, or Brandon asking for a draft anyway (if so, use the EF2 structural-assessment block).
   - Post trigger: many structures damaged (criterion d), a figure of $1 million or more, or a declaration.
   - Last sources: https://mesonet.agron.iastate.edu/cgi-bin/afos/retrieve.py?pil=PNSSHV&limit=4&fmt=text and https://www.ktre.com/2026/12/09/ef-2-tornado-damages-3-homes-nacogdoches-county/
   - Drop if no change by 2027-01-08.

6. **El Paso County storms SBA deadline, Jan. 12, 2027** (first added 2026-11-17)
   - Status: re-read 2026-12-21: physical damage applications Jan. 12, 2027; economic injury Aug. 13, 2027. No FEMA declaration.
   - Look for: an extension; a FEMA declaration for El Paso County.
   - Post trigger: a reminder only if Brandon asks.
   - Last source: https://legacy.sba.gov/article/2026/11/17/sba-offers-relief-texas-businesses-private-nonprofits-residents-affected-adverse-weather
   - Drop after 2027-01-12 unless extended.

7. **TWIA 2027 catastrophe funding** (first added 2026-12-16)
   - Status: board chose its funding method Dec. 15. Per TWIA, the Insurance Commissioner may approve it or adopt a different method by February 1, 2027; the board meets February 23, 2027 in Galveston. No change on 12-21.
   - Look for: the Commissioner's decision; the funding level and reinsurance purchase; any rate action.
   - Post trigger: none for a storm post; report under insurance news.
   - Last source: https://www.twia.org/twia-board-establishes-method-for-determining-2027-catastrophe-funding/ . Drop after the Feb. 23, 2027 outcome is reported.

8. **Fire weather: East and Southeast Texas proclamation (renewed Dec. 1, 2026) and Panhandle wind** (first added 2026-12-02)
   - Status: no wildfire with burned structures found. tfsweb.tamu.edu showed Preparedness Level 2 on 2026-12-21 (Level 1 on 12-16). Panhandle gusts to 68 mph on Dec. 16 with no damage reported; a Hemphill County grass fire Dec. 17 was mopped up with no structures mentioned.
   - Look for: a wildfire with homes or businesses burned, or a FEMA fire management declaration.
   - Post trigger: structures burned in numbers, or a figure of $1 million or more.
   - Last source: https://tfsweb.tamu.edu/?p=8493 . Drop if no fire damage by 2027-01-01.

9. **Source access and GitHub writes** (first added 2026-11-17)
   - Status 2026-12-21: 32 hosts opened, 4 blocked (easttexasnews.com 403, amarillo.com 402, caller.com 402, tpr.org no answer). fema.gov: the open data API opens with curl; HTML pages (disaster page, press releases) return 403 to curl, though the disaster page opened through the web fetch tool. Blocked on earlier runs and not retried: khou.com article pages, ketk.com, cbs19.tv article pages, texomashomepage.com, kxan.com, apnews.com, timesrecordnews.com, kfdx.com, muensterenterprise.com. Useful: NWS statements at https://mesonet.agron.iastate.edu/cgi-bin/afos/retrieve.py?pil=PNS<office>&limit=4&fmt=text (LSR<office> and SWODY2 work the same way); Federal Register search API at federalregister.gov/api/v1/documents.json. Web search lags by days. State proclamations on the TDEM list are scanned images: render with pdftoppm and read the image.
   - GitHub writes 2026-12-21: GitHub MCP file tools not present; "gh api" writes are refused by the proxy (403, says to use git push). What worked: "git checkout -B main origin/main", commit, "git push -u origin main".
   - Storm report feed tip: reports are filed late. The 12-16 run missed 36 Panhandle wind reports dated Dec. 16; overlap the query by a day.
   - Post trigger: none.

Removed 2026-12-21: Muenster hail, Dec. 5 (no damage report in five runs; reached its drop date).
