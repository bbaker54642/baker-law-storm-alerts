# Baker Law Storm Monitor Watch List

Last updated: 2026-12-02 (about 13:45 UTC)

Items below are leads to re-verify, not verified facts. Source pages open when fetched with curl from the shell (NWS, SPC, Iowa Mesonet, FEMA API, gov.texas.gov, TDEM, TWIA, TDI, NHC, govinfo.gov, legacy.sba.gov). "First added" is the date the item entered this file. The 2026-12-02 digest window ended 2026-12-02.

1. **El Paso County / Horizon City flood, Oct. 23 to 26** (first added 2026-11-17)
   - Status: verified draft is in the 2026-11-18 digest. No change found 2026-12-02: no FEMA major disaster declaration in FEMA data, no damage figure.
   - Look for: a FEMA major disaster declaration, a published damage or insured-loss figure, or a change in the county's count of damaged homes (more than 190 per the county on Nov. 6; an earlier article said as many as 60).
   - Post trigger: redraft only for a FEMA declaration or a damage figure. A deadline reminder is possible ahead of Jan. 12, 2027 (SBA physical damage applications); the outreach center at 15371 Kentwood Ave. closes permanently Dec. 8, 2026 at 5 p.m.
   - Last source: https://legacy.sba.gov/article/2026/11/17/sba-offers-relief-texas-businesses-private-nonprofits-residents-affected-adverse-weather (re-opened 2026-12-02; dates unchanged)
   - Drop if no change by 2026-12-18, except for the deadline reminder.

2. **Dec. 29, 2026 deadlines for the summer storms disaster, FEMA DR-4935-TX** (first added 2026-11-17)
   - Status: both dates re-read from official sources 2026-12-02, unchanged. FEMA's declarations data gives lastIAFilingDate 2026-12-29. The SBA correction notice gives the physical loan application deadline as December 29, 2026 and the economic injury deadline as July 30, 2027. Primary counties include Bexar, Kerr, Kendall, Comal, Bandera, Medina, Uvalde and others; no coastal county.
   - Look for: any extension of either date.
   - Post trigger: a deadline reminder in early to mid December. The 2026-11-25, 2026-11-30 and 2026-12-02 digests all told Brandon this is the time to ask for one; no reminder has been drafted. That would be a reminder post, not a storm post; quote the dates from the sources, do not calculate them.
   - Last sources: https://www.fema.gov/api/open/v2/DisasterDeclarationsSummaries?$filter=disasterNumber%20eq%204935 and https://www.govinfo.gov/content/pkg/FR-2026-11-12/html/2026-23016.htm

3. **State Farm Lloyds homeowners rate filing** (first added 2026-11-17, carried from older digests)
   - Look for: a TDI order or statement approving, changing or rejecting the filing.
   - Post trigger: none for a storm post; report under insurance news if TDI acts.
   - Last source: search snippets only; nothing on the tdi.texas.gov news page 2026-12-02 (latest release there is Nov. 30, on consumer complaint recoveries). Drop if nothing by 2026-12-17.

4. **TWIA interim board meeting on the 2027 probable maximum loss** (first added 2026-11-18)
   - Look for: a date and outcome for the interim meeting TWIA says will be scheduled before February 2027; the next listed regular meeting is Feb. 23, 2027 in Galveston.
   - Post trigger: none for a storm post; report under insurance news.
   - Last source: https://www.twia.org/ (opened 2026-12-02; no interim meeting posted). Drop if nothing by 2026-12-18.

5. **East and Southeast Texas fire weather proclamation, renewed Dec. 1, 2026** (first added 2026-12-02)
   - Status: the Governor renewed the fire weather disaster proclamation for 51 counties, including Chambers, Jefferson, Orange, Hardin, Liberty and Montgomery. It certifies a threat only. No wildfire with burned structures was found, but the Texas A&M Forest Service site (tfsweb.tamu.edu) returned 403, so wildfire activity was not checked at the source.
   - Look for: an actual wildfire in those counties with homes or businesses burned (news reports, county statements, or a FEMA fire management declaration in FEMA data).
   - Post trigger: structures burned in numbers (criterion d), or a damage figure of $1 million or more. The proclamation alone already exists, so any fire with observed structure loss in a listed county would also meet criterion b.
   - Last source: https://cdn.prod.website-files.com/5fcfde680bd548c23d797aef/6b0f789ed8be625ccb444ba2_DISASTER%20fire%20weather%20conditions%20IMAGE%2012-01-2026.pdf (a scanned image; county names were read from the image). Drop if no fire damage by 2027-01-01.

6. **Source access and GitHub writes** (first added 2026-11-17)
   - Status: on 2026-12-02, 11 hosts opened, 1 blocked (tfsweb.tamu.edu, 403). Read Federal Register notices on www.govinfo.gov. NWS public information statements and damage surveys were read from https://mesonet.agron.iastate.edu/cgi-bin/afos/retrieve.py?pil=PNS<office>&limit=4&fmt=text , which worked for all offices. TDEM proclamation PDFs are scanned images: pdftotext returns nothing, so render the pages with pdftoppm and read the images.
   - GitHub writes on 2026-12-02: the GitHub MCP tools (get_file_contents, create_or_update_file) were again not present in the session. A plain "git commit" followed by "git push origin HEAD:main" from the cloned repository worked for the heartbeat, the digest and this file. The clone starts on a detached HEAD; "git checkout -B main origin/main" first.
   - Look for: whether access holds on the next run, and which write path works.
   - Post trigger: none.

Removed 2026-12-02: nothing. The Nov. 28 to 29 Panhandle wind event gained one late report of roof tiles blown off a home near Bushland (Randall County); it needs no follow-up unless a later source shows damage to many structures.
