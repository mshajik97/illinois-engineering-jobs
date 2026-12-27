# Illinois Engineering Jobs

A hand-kept job board for Illinois engineers, built and maintained by Mohammed Shajiuddin Khan in Chicago.

Live site: https://mshajik97.github.io/illinois-engineering-jobs/
Repository: https://github.com/mshajik97/illinois-engineering-jobs

Tagline: A hand-kept job board for Illinois

## What this is

- Current open roles at companies with real projects and work across Illinois engineering, public and private. Civil, mechanical, electrical, industrial, architecture, manufacturing, and more.
- 1,823 open jobs and 662 companies, data updated Dec 21, 2026.
- Each listing shows firm, job title, location, engineering branch, industry, work type, work setting, experience needed, license where the posting states it, pay when posted, date posted, and a direct apply link.
- Every job on the board has an official firm link, or a labelled Indeed or LinkedIn fallback. Jobs with no link are not shown.
- The board is view only. Please share the link, not copies, so people always see the current version.

## How the data stays current

- Firms are checked in rotation slices every three days, links re-verified on official careers boards, new roles added, closed roles removed, duplicates merged.
- After every worksheet run: rebuild the shared spreadsheet copy, regenerate data.json, refresh the web app, and publish to GitHub Pages, gh-pages first, then main.
- New companies are added when there is evidence of real work, a public award, a large project, a plant expansion, or a well known engineering presence in Illinois.
- Link rule: every Apply link must be the exact posting link for that job, never a general careers page, board home, or search page.

## Site structure

- Home: landing view, welcome and tagline, live counts, entry tiles. Clicking the site name goes Home from anywhere.
- Jobs: compact sticky search, fluid filters with engineering branch first, industry and work type dropdowns, experience, pay, and company size range sliders inside dropdown rows, cities plus Chicagoland location, sort, saved jobs, saved searches, job cards.
- Companies: one row per firm, size, projects and work, and open roles now.
- How It Works: plain visitor guide, why this exists, and LinkedIn and WhatsApp contact for broken links.
- About: Mohammed's portfolio, timeline, selected projects, credentials, and resume downloads.

## Change log

### Sorting arrows update, Dec 20, 2026, live

- Small single arrow sort toggles inside filter dropdowns, Name and Count, tap flips ascending and descending.
- Same single arrow sorting on Companies page, Name, Open roles, and Projects and work, and in Jobs sort.
- Board opens on Home normally. 1,788 jobs and 660 companies, data updated Dec 20, 2026.

### Expansion update, Dec 20, 2026, live

- Two more companies rounds added after Mohammed chose more companies first, then approved pushing live. Board now 1,788 jobs, 660 companies, all linked, data updated Dec 20, 2026.

### Expansion update, Dec 19, 2026, live

- More companies added with clear fit Illinois engineering roles and exact links, including Boeing, Johnson Controls, Hatch, OSF HealthCare, CBRE, JLL, Tyson Foods, Procter and Gamble, US Foods, and Grainger. PSB winner firms swept again for new roles.
- 58 roles added. Board now 1,696 jobs, 576 companies, all linked, data updated Dec 19, 2026.

### Bulletin update, Dec 19, 2026, live

- Illinois Tollway PSB 26-3 selection results (Dec 4, 2026) and PSB 26-4 selection results (Dec 15, 2026, Items 1 to 14) added. Prime and proposed subconsultant firms tracked, Projects Won updated, 10 new firms added to rotation.
- 17 roles added or restored with exact links at Innleadair, AtkinsRealis USA, and EXP. Board now 1,638 jobs, 558 companies, all linked, data updated Dec 19, 2026.
- IDOT PTB 222 selections pending Jan 13, 2027. Tollway PSB 26-5 look-ahead late Dec 2026 publication, selections Mar 2027.


All dates are Nov 11, 2026 unless noted. Live means pushed to GitHub Pages (gh-pages, then main). Pending means built locally and not pushed until Mohammed approves it.

### Launch and hosting, live

- Built the board, 800 jobs and 195 companies, light theme: warm paper background, dark ink text, deep green accent, thin bordered cards.
- Renamed the app from Illinois Transportation Engineering Jobs to Illinois Engineering Jobs, because the board covers more than transportation.
- Chose GitHub Pages over Netlify. Repository created by Mohammed (public, mshajik97/illinois-engineering-jobs). Pages publishes from the gh-pages branch.
- First push: index.html, data.json, and assets/data.json to main, then gh-pages created from the same commit.
- Page loads data from a sibling data.json first, then assets/data.json as fallback, so a data refresh does not need a full rebuild.

### PWA and install, live

- Added manifest.webmanifest, service worker, theme color, and apple touch icon so the site can be installed.
- Install icons are Mohammed's own Edifi.ce mark, trimmed and centered, icon-192.png and icon-512.png, uploaded to both branches.
- Fixed a stale page problem: cache renamed to iej-shell-v2, page and data requests are network first with cache fallback only when offline.

### Branding and logo, live

- First attempt pasted the logo image into the page. Mohammed rejected it: integrate it, recolor it to the site theme, do not just paste the supplied image.
- Three logo drafts were made and shown first. Mohammed chose Draft 2, with conditions: not a baked logo image, build it from native website elements that move and resize with the page, keep the tagline he liked, and make "Illinois Engineering Jobs" one uniform color and treatment.
- Draft 2 native lockup shipped live: transparent green mark in the top bar and in the Home lockup, name in Poppins 800 in one uniform dark ink, tagline directly under it, stacks on narrow screens. Approved by Mohammed before pushing.

### Pages and content, live

- Home became the landing view. Menu order: Home, How It Works, Jobs, Companies, About.
- How It Works rebuilt as a visitor guide only. Internal process wording was removed.
- About keeps the full portfolio. LinkedIn photo is used for professional pages, not the older Instagram photo.
- Resume downloads fixed: the About buttons are plain links to the real files in the repository root, Mohammed_Khan_Resume.pdf and Mohammed_Khan_Resume_Locked.docx, instead of inlined downloads that phone browsers blocked. The Word file opens read only.
- Privacy rules kept: no home address, no email, no salary, no visa details, and no application details anywhere in the app. Contact is LinkedIn and WhatsApp only.
- Footer: Made by Mohammed Shajiuddin Khan in Chicago, data updated date, sources, and copyright asking people to share the link, not copies.

### Filters, scroll, and navigation, live

- Dropdown repair: at phone widths filter panels opened far below the button. Panel positioning fixed, mobile panel height capped, aria labels added. Mohammed confirmed it working.
- Scroll preservation: any click that re-renders Jobs or Saved (filters, sort, search, chips, clear, saving a job) keeps the scroll position instead of jumping to the top. Saved opens at the list, not the big masthead.
- Back navigation, draft filters, and jump buttons: in-app history stack with a visible Back button, browser back support, and a left edge swipe to go back. Every filter panel is draft then Apply: Apply commits, closes the panel, and records a back step. Tapping outside or Escape closes the panel and keeps the draft, with a pending badge on the filter button. Only Cancel discards the draft. Floating Top and Bottom pill in Jobs and Saved.
- Back navigation, draft filters, and jump buttons in this set shipped live first. The Location filter was later replaced by the single district tree described in the next section, which is now live.

### Location tree, transitions, and cleanup, live Nov 11, 2026

- Location consolidation v1, built, superseded: Area, District, and City replaced by one Location tree (Chicagoland and Rest of Illinois on top, districts indented under them, cities under districts), the two experience filters merged into one Experience filter, and the separate Firm dropdown removed. Mohammed did not approve this version.
- Panel repair plus flat city list, built, superseded: fixed opening a panel jumping to the jobs (focus scrolling), ticking rebuilding the whole list, and Apply not closing and landing on results. Location was replaced with a flat A to Z city list. Mohammed rejected the flat list.
- District tree Location, live Nov 11, 2026: one Location panel with districts in number order, cities indented under their district, A to Z, with counts. Ticking a district selects its whole subtree, partial picks show a dash. Draft then Apply, pending badge, chips, and Back history are unchanged.
- Location indexing correction, live Nov 11, 2026: a listing that names several places is split into separate individual entries, never one combined leaf, and the job is indexed under each place it mentions, so selecting Peoria (or any single city in a multi-location listing) returns that job. Places that belong to an IDOT district appear only under that district, even when the job's district field is blank. Chicagoland region phrases (Chicagoland, Greater Chicagoland, Chicagoland and surrounding regions) belong under District 1. The No district listed branch keeps only places that cannot be assigned to any Illinois district, such as out-of-state places and non-city descriptors, each separated out as its own individual entry. These location rules are written into the scheduled worksheet update job so future data refreshes preserve them and never regress to combined location strings or single place indexing.
- Chicagoland region fix, live Nov 11, 2026: the three Chicagoland wordings were still landing under No district listed as descriptor leaves. They are now region leaves under District 1 in their exact wording (Chicagoland 3 jobs, Greater Chicagoland 3, Chicagoland and surrounding regions 2), sorted in with District 1's cities A to Z. Ticking District 1 returns 666 jobs and includes all 8 jobs carrying a Chicagoland phrase (5 of them newly covered by District 1; the other 3 were already covered through Chicago or Lombard). Ticking any one region leaf returns exactly its jobs. Verified with the page's own location code against the real data: zero Chicagoland leaves remain under No district listed (now 45 jobs, 33 leaves, all out-of-state places or phrases belonging to no single district), Peoria still returns 33, no combined leaves, and zero jobs unreachable. Any future wording containing Chicagoland is routed to District 1 by rule, so refreshes cannot regress this. Other region phrases in the data were audited and none clearly belongs to one district, so none was moved: Northern Illinois and Northern Illinois - IDOT client site span Districts 1 to 3, Southern IL spans Districts 8 and 9, and Illinois and IDOT Service Areas throughout Illinois are statewide. One job (Greater Chicagoland / IDOT Service Areas throughout Illinois) correctly appears under both District 1 and No district listed, because it names one place in each.
- Smooth transitions, built then revised at Mohammed's feedback, live Nov 11, 2026: the first pass covered only a few things and felt too fast (view switching about 220 ms, panels about 180 ms). The revision is slower and universal: view changes 420 ms, filter panels and menu 360 ms open and 280 ms close, and every button, link, chip, tab, select, search field, filter row, and card eases over 300 ms with a soft press. Nothing blocks taps or breaks Back scroll restoration, and prefers-reduced-motion turns the animations off.
- Name cleanup, live Nov 11, 2026 with the same build: any tool or platform name was removed from the site files headed for this repository, including one code comment near the data loading code, and a case-insensitive search confirms zero mentions remain in index.html, sw.js, and manifest.webmanifest.
- Panel repair, live Nov 11, 2026 with the same build: opening a filter panel no longer scrolls the page to the jobs, ticking a choice changes only the draft, and Apply closes the panel and lands on the updated results.
- Pushed live on Nov 11, 2026 after Mohammed approved the preview build: district tree Location, split multi-location indexing, Chicagoland phrases under District 1, panel repair, slower universal transitions, and the name cleanup, all in one index.html push (gh-pages first, then main), with this README published in the same run.

### About text corrections, live Nov 11, 2026

- Removed an entry from the Credentials list on the About page that said Mohammed is a mentor in a mentorship program he only applied to. He is not a mentor in that program, so the entry came out completely and nothing replaced it. The program name now appears nowhere on the page.
- Rewrote the Why I built this board section on the About page in Mohammed's own approved words. The new text says the openings are spread across 195 company websites, that he put them together in one place and keeps the board updated, and that the board is for students, recent grads, and anyone searching for a role in Illinois civil engineering. The earlier wording that presented him as an experienced insider and gave advice as a mentor was removed at his instruction.

### Back end wording cleanup, live Nov 11, 2026

- Removed every piece of internal back end explanation from the visitor pages at Mohammed's instruction. Out went the filter matching explanation at the top of the filter card, the Sort by note explaining pay conversion and band matching, the district tree and matching rules inside How It Works Step 1, the verified link and lead count breakdown, the lead process wording on cards, the rolling recheck cycle lines, the underlying list and refresh wording, and the research spreadsheet phrase in the footer.
- Kept, at his instruction, the sources line in the footer and the checked dates on job cards. The Lead label and the No official link found text stay as plain labels with no process explanation behind them. No data, counts, links, or filtering behavior changed in this pass.

### App icon set and unique visitor counter, live Nov 12, 2026

- Replaced the baked in white install icon with Mohammed's own Edifi.ce mark in a full icon set. The standard icons are transparent navy PNG files at 192 and 512. The maskable icons use the cream tile with the mark in deep green at the bigger safe size Mohammed picked, so the mark fills more of the tile and stays clear inside round masks. A monochrome silhouette is included for launchers that tint icons from the phone theme, and iPhones get an opaque cream apple touch icon at 180.
- Updated the manifest to carry all five icon entries and moved the service worker cache to iej-shell-v3 so installed users pick up the new icons.
- Replaced the old footer visit count with a shared unique visitor counter. Each browser counts once toward the total and once toward the Chicago calendar day, and refreshes only read the shared numbers. The old code that rose on every refresh is removed. If the counter service cannot be reached, the footer leaves the number out instead of showing a wrong count.

### Data refresh, live Nov 16, 2026

- Data-only refresh after the Group 1 worksheet cycle finished. The board now carries 810 open jobs across 196 firms (the dataset also lists the WITHDRAWN and DEFERRED bulletin status rows, which stay hidden as before, so the source count reads 198). New firm on the board: Tetra Tech. Data updated date now reads Nov 16, 2026. No design, filter, or behavior changes.
- Pushed data.json and assets/data.json only, gh-pages first (commit 7c8eb888d3e4b8c29b9118102c434c28df7c8282), then main (commit c8ead3415d4fed9f431cc44db408219835eb474f). Live site verified serving the Nov 16, 2026 dataset the same day.

### Data refresh, live Nov 17, 2026

- Data-only refresh after the Group 2 quarter 1 worksheet check finished. The board now carries 798 open jobs across 197 firms (the dataset also lists the WITHDRAWN and DEFERRED bulletin status rows, which stay hidden as before, so the source count reads 199). New firm on the board: Engineering Resource Associates, Inc. (ERA), Warrenville. Data updated date now reads Nov 17, 2026. No design, filter, or behavior changes.
- Pushed data.json and assets/data.json only, gh-pages first (commit 95a24b114283386076e5afb02281539618a7b2ab), then main (commit 1df840411f5f5c57c13a5c00db39ea52d78cd201). Live site verified serving the Nov 17, 2026 dataset the same day.

### Data refresh, live Nov 18, 2026

- Data-only refresh after the Group 2 quarter 2 worksheet check finished (CKL Engineers, 10-4 Engineering, Lochmueller Group, AAA Engineering, EFK Moen). The board now carries 804 open jobs across 198 firms (the dataset also lists the WITHDRAWN and DEFERRED bulletin status rows, which stay hidden as before, so the source count reads 200). New firm on the board: Thornton Tomasetti, Chicago. Data updated date now reads Nov 18, 2026. No design, filter, or behavior changes.
- Pushed data.json and assets/data.json only, gh-pages first (commit aa260a3e940b2fb6579727f8656589cf0f5f5fce), then main (commit 1df5a050f38cdbfee4ae70c0e1d2e86644c1b923). Live site verified serving the Nov 18, 2026 dataset the same day.

### Data refresh, live Nov 21, 2026

- Data-only refresh after the Group 2 quarter 3 worksheet check finished (Quandel Consultants, Chicago Testing Laboratory, Hutchison Engineering, OSEH, Inc., American Engineering Consultants). The board now carries 799 open jobs across 198 firms (the dataset also lists the WITHDRAWN and DEFERRED bulletin status rows, which stay hidden as before, so the source count reads 200). No new firm on the board this run: the expansion candidate, Christopher B. Burke Engineering, Ltd., turned out to already be on the board as a Group 4 bulletin firm, so its five verified roles were merged into the existing rows instead of added as duplicates, its two roles no longer on its board were marked closed, and three wrong-firm Apply links on its rows were corrected. New role on the board: Hutchison Engineering Resident Engineer / Technician, plus the CBBEL Internship 2027. Data updated date now reads Nov 21, 2026. No design, filter, or behavior changes. Location tree logic unchanged and re-verified against the new dataset.
- Pushed data.json and assets/data.json only, gh-pages first (commit 77d69c8c9ee224c5384e177fd3ec4a4094c9ddbe), then main (commit 7e5bd485b987b05b1995033e14c9760dfef597c2). Live site verified serving the Nov 21, 2026 dataset the same day.

### Data refresh, live Nov 24, 2026

- Data-only refresh after the Group 2 quarter 4 worksheet check finished (Bruner, Cooper & Zuck; ESCA Consultants; InNova Consulting; Renwick & Associates; The W-T Group). The board now carries 804 open jobs across 199 firms (the dataset also lists the WITHDRAWN and DEFERRED bulletin status rows, which stay hidden as before, so the source count reads 201). New firm on the board: Wiss, Janney, Elstner Associates, Inc. (WJE), Northbrook, with 5 roles (Entry-Level Civil/Structural Engineer - Concrete Materials, Entry-Level Associate general application, two Summer 2027 Internships, Bridge Field Technician). New role on the board: The W-T Group Project Manager, Hoffman Estates (5 years). Also new: Wight and Company BIM Coordinator and Electrical Engineer, Darien. Three Wight and Company roles no longer on its board were marked closed (Engineering Professional Site/Civil, Engineering Professional Structural, Structural Engineer), and the W-T Group working board was found at jobs.appone.com/wtgroupaec after the old appone address stopped resolving. The expansion candidate first proposed this run, Wight & Company, turned out to already be on the board as a Group 9 firm, so its board was re-verified instead and no duplicate firm was added. Data updated date now reads Nov 24, 2026. Location tree logic unchanged in behavior and re-verified against the new dataset.
- Pushed data.json and assets/data.json only, gh-pages first (commit 4a4374d8dceec39de2d68a1da7224e6e319c2225), then main (commit 89ae399a7422ee0a46db9189785739c7dc7fdf3f). Live site verified serving the Nov 24, 2026 dataset the same day.
- Location filter parser completions, live Nov 26, 2026. Two small completions made during this run's refresh (Portland, OR added to the out-of-state place list, and the city classifier now also recognizes a known city at the end of a phrase such as "Multiple locations incl. Northbrook") were approved by Mohammed on Nov 26, 2026 and pushed live. They change indexing for none of the previous 799 jobs and for exactly three intended new jobs. Pushed index.html only, gh-pages first (commit f1398450a5fc59a13e7d48800c93064763a57f62), then main (commit e5fe0151a709f6a96ab523d7d0e81cee7bd9b31b).

### Data refresh, live Nov 27, 2026

- Data-only refresh after the Group 2 quarter 5 worksheet check finished (Engineering Resource Associates; Thornton Tomasetti). The board now carries 824 open jobs across 200 firms (the dataset also lists the WITHDRAWN and DEFERRED bulletin status rows, which stay hidden as before, so the source count reads 202). New firm on the board: Woolpert, Inc., with 4 roles (Site Civil Engineer, Professional Land Surveyor, Engineering Technician Field/Civil Engineering in Fairview Heights, CAD Engineering Technician). Also new: 7 Engineering Resource Associates roles in Warrenville (Survey Crew Chief, Professional Land Surveyor, Survey CAD Technician, Site Development Project Engineer, Construction Engineer, Civil Design Engineer Entry Level, Civil Engineering Intern Summer 2027) and 9 Thornton Tomasetti roles in Chicago (BIM Modeler, three Structural Engineer requisitions, three Structural Engineer Intern requisitions, two Structural Project Engineer requisitions). No roles closed this run. Data updated date now reads Nov 27, 2026. Location tree logic unchanged in behavior and re-verified against the new dataset.
- Pushed data.json and assets/data.json only, gh-pages first (commit f9186ecae7b71e42961053befc14717d043cc2d6), then main (commit 9e4291925500a6a1d230bdace367852a02a26454). Live site verified serving the Nov 27, 2026 dataset the same day.
- Fairview Heights geography fix, live Nov 27, 2026. Woolpert brought the first Fairview Heights jobs, and the refreshed preview showed Fairview Heights under District 1 instead of District 8, with the Fairview Heights-only job card reading District 1. Fixed by pinning Fairview Heights to District 8 in the page's place geography, the same way Bloomington is fixed to District 5, approved by Mohammed on Nov 27, 2026 and pushed live. Pushed index.html only, gh-pages first (commit 2921ec543f08026043e212cb184cd6dc3eb6cbff), then main (commit 076bbca0cff2e5a0c77ae724082f0d4277c0daa8).

### Data refresh, live Nov 30, 2026

- Data-only refresh after the Group 2 quarter 6 worksheet check finished (Wiss, Janney, Elstner Associates, Inc. (WJE)). The board now carries 825 open jobs across 200 firms (the dataset also lists the WITHDRAWN and DEFERRED bulletin status rows, which stay hidden as before, so the source count reads 202). All 5 existing WJE roles were confirmed live on the official Workday board. New role on the board: WJE Not Seeing What You Are Looking For - Structural Engineers (PE, SE), Northbrook, 5+ years, PE/SE required, $101,550-$169,250. No roles closed this run. No new firm on the board this run: the expansion candidate, Eriksson Engineering Associates, Ltd., turned out to have no verifiable open roles, all three careers-page posting PDFs return 404 and Indeed and LinkedIn show no open jobs for the firm, so nothing was added for it. Data updated date now reads Nov 30, 2026. Location tree logic unchanged in behavior and re-verified against the new dataset.
- Pushed data.json and assets/data.json only, gh-pages first (commit ff11298fd3c4ff5503a73315bd4695cf9daf05e7), then main (commit f2ce0f01454d1a4eb0d220c26a4a43315a9622c9). Live site verified serving the Nov 30, 2026 dataset the same day, including the new WJE role with its description.
- Superseded before going live: the refresh also updated the three hardcoded "Data updated" date strings in index.html from Nov 27 to Nov 30, 2026, and fixed the Companies menu description from "The 197 firms tracked on this board" to "The 200 firms tracked on this board". The Dec 3, 2026 refresh moved both further (Dec 3 dates, 201 firms) before either version was pushed, and that later version went live on Dec 4, 2026 with the filter panel build below.

### Data refresh, live Dec 3, 2026

- Data-only refresh after the Group 3 quarter 1 worksheet check finished (AECOM; GRAEF; Bloom Companies; TYLin; Horner & Shifrin). The board now carries 828 open jobs across 201 firms (the dataset also lists the WITHDRAWN and DEFERRED bulletin status rows, which stay hidden as before, so the source count reads 203). New firm on the board: Robinson Engineering, Ltd., Frankfort, with 9 roles (Geotechnical Project Engineer in Rockford, Internship Summer 2027, Land Surveyor, two Municipal Engineers, Resident Engineer in the Chicago suburbs, Survey Crew Chief, Survey Department Manager, Water / Wastewater Engineer). Also new: 11 TYLin roles in Chicago (Resident Engineer, Intern Engineering Designer Roads and Highways, Structural Engineer Entry-Level Buildings, Transportation/Traffic Engineering Intern, Intern Construction Management, Intern Engineering Designer Rail and Transit, two Intern Engineering Designer Water requisitions, two Engineering Intern Buildings requisitions, Intern Electrical Engineering Designer), 3 Horner & Shifrin Principal or Senior Principal Engineer (Transportation) roles in Chicago, Marion and O'Fallon, and 6 AECOM roles in Chicago (Technical Solutions Civil Manager, CADD Specialist - Water Main Replacement Design, Traffic / ITS Engineer, Documentation Engineer, Structural Engineer, Water / Wastewater Project Engineer). 22 roles no longer on their firms' boards were marked closed, including 10 GRAEF roles and 7 TYLin roles, and 13 lead rows were flagged as removed from the shared copy. Data updated date now reads Dec 3, 2026. Location tree logic unchanged in behavior and re-verified against the new dataset.
- Pushed data.json and assets/data.json only, gh-pages first (commit feb329504880c04203cea40266c4e37078461edb), then main (commit 9b954b184925fb6d115680e7453064b2f61060a0). Live site verified serving the Dec 3, 2026 dataset the same day, including all 9 Robinson roles with descriptions.
- Live Dec 4, 2026: the refresh also updated the three hardcoded "Data updated" date strings in index.html from Nov 30 to Dec 3, 2026, and fixed the Companies menu description from "The 200 firms tracked on this board" to "The 201 firms tracked on this board" so it matches the 201 firms the board displays. Both changes went live on Dec 4, 2026 as part of the filter panel push below.
- Filter and sort panel redesign, live Dec 4, 2026. At Mohammed's direction, the on-page filter card is gone from the Jobs view and the jobs list gets the whole page. A floating Filters pill with a sliders icon and a badge counting the applied filters stays fixed in the bottom-left corner of the Jobs view at any scroll depth. Tapping it slides a panel in from the right over a dimmed scrim (about 0.45s open). The panel opens with Sort by: six criteria rows (Date checked, Date posted, Pay, Experience needed, Firm name, Job title), each with an up arrow for increasing and a down arrow for decreasing, the active arrow filled accent green. Sorting is apply-now, not part of the draft then Apply flow; a sort tap applies immediately, pauses about 400 ms, then the panel slides away with a slower 0.8s ease so the user can follow where it went. All existing filters sit below the sort (Location district tree, Discipline, Experience, Setting, Phase, License, Pay, Company size, the toggle chips, and Clear all), still draft until the Apply filters button at the panel bottom commits them and closes the panel the same slow way. The X button, the scrim, and Escape close the panel without applying drafts. Location parsing and district indexing logic unchanged. Approved by Mohammed in the preview on Dec 4, 2026 and pushed index.html only, gh-pages first (commit 4373fd7f6d1f1adacd4e1d891dc45251845d04fd), then main (commit 5a6b52dfa186c2024883a438860dcea8bdff7069).

### Data refresh, live Dec 6, 2026

- Data-only refresh after the Group 3 quarter 2 worksheet check finished (Infrastructure Engineering, Inc.; Patrick Engineering; Donohue & Associates; Shawnee Survey & Consulting; George Butler Associates (GBA)). The board now carries 843 open jobs across 202 firms (the dataset also lists the WITHDRAWN and DEFERRED bulletin status rows, which stay hidden as before, so the source count reads 204). New firm on the board: Langan Engineering & Environmental Services, Inc., Chicago, with 14 roles (Staff Civil Engineer, two Senior Staff Civil Engineer requisitions, Entry-Level Civil Engineer, Civil Engineer, Entry-Level Environmental Engineer, Entry-Level Geotechnical Engineer, Civil CAD Designer, Civil CAD Technician, and five internships). Also new: 7 Patrick Engineering roles in Chicago and Lisle (Quality Assurance Engineer, Staff Highway Engineer, Staff Electrical Engineer, Electrical Engineer, two CAD Drafters, Staff Structural Engineer), Infrastructure Engineering Project Manager, Aviation and Transportation, Donohue Revit Technician, Water Infrastructure, and Shawnee Draftsperson in Vienna. 9 roles no longer on their firms' boards were marked closed, including 3 Infrastructure Engineering roles and the Shawnee Project Manager (Land Surveying), and 4 lead rows were flagged as removed from the shared copy. Data updated date now reads Dec 6, 2026. Location tree logic unchanged in behavior and re-verified against the new dataset.
- Pushed data.json and assets/data.json only, gh-pages first (commit 01abc09f3c6abc6ba2dc671ddb53ed97655e450a), then main (commit b59dff1a542d682363f357e41eebc8da2a14898d). Live site verified serving the Dec 6, 2026 dataset the same day, including all 14 Langan roles with descriptions. The main push was interrupted once by a service restart before it applied and was retried successfully.
- Live Dec 7, 2026: the refresh also updated the three hardcoded "Data updated" date strings in index.html from Dec 3 to Dec 6, 2026, and fixed the Companies menu description from "The 201 firms tracked on this board" to "The 202 firms tracked on this board" so it matches the 202 firms the board displays. Approved by Mohammed and pushed index.html only, gh-pages first (commit ad1ddb7d98a52e92b0b565ed996760813c8856ba), then main (commit 08e8cfa6349abf5a354fcd2aac5f74d1b243db69).

### Data refresh, live Dec 9, 2026

- Data-only refresh after the Group 3 quarter 3 worksheet check finished (Shannon and Wilson, Inc.; Civil Design, Inc.; INTERRA, Inc.; Oates Associates; Ames Engineering). The board now carries 849 open jobs across 203 firms (the dataset also lists the WITHDRAWN and DEFERRED bulletin status rows, which stay hidden as before, so the source count reads 205). New firm on the board: Arup, Chicago, with 5 roles (two Graduate Structural Engineer requisitions, two Structural Engineering Intern Summer 2027 requisitions, and BIM Designer). Also new: 4 Civil Design roles (Civil Engineer - Site Development in Collinsville, two Civil Engineer requisitions in Collinsville and Effingham, and a 2027 Summer Internship - Land Surveying lead in Effingham), Oates Associates CADD Technician - MicroStation / Open Roads in Collinsville, and the Shannon and Wilson Geotechnical Intern in Chicago under its corrected posting link. 4 roles no longer on their firms' boards were marked closed, including the Shannon and Wilson Geotechnical Engineer Entry-Level and the Civil Design Civil Engineering Intern, and 2 lead rows were flagged as removed from the shared copy. Data updated date now reads Dec 9, 2026. Location tree logic unchanged in behavior and re-verified against the new dataset.
- A pay display bug found during this refresh was fixed in the same run: 39 jobs with hourly pay were showing tiny annual figures (for example an Arup intern at $28 a year instead of $58,240 to $68,640), and some ranges were missing their top end. The fix went out as a second data-only push the same day, gh-pages first (commit 7d01103bed4866df6807a4044e92c910fbb9991c), then main (commit 07223f4e504c5a3e3810f8d2e26be62441d47530). The first data push went to gh-pages (commit 7e590c3528a22e1f79346924c242e4b4ae543717) and main (commit 4631796d598d13591c6b1ca308399aba27057d70). The main push was interrupted three times by service restarts before it applied and was retried successfully each time after checking the branch head. Live site verified serving the Dec 9, 2026 dataset with the corrected pay figures the same day, including the Patrick CAD Drafters at $64,480 to $93,600 a year.
- Follow-up, later Dec 9, 2026: Mohammed approved the count and date fix, and it went live. The Companies menu now reads 203 firms, and the three hardcoded "Data updated" date strings now read Dec 9, 2026. Commits: gh-pages 41c2886d17801f24f5275716411787318f56b513, main d020f27bb693150e4b32009f618c2d8480987ff7.

### Data refresh, live Dec 12, 2026

- Data-only refresh after the Group 3 quarter 4 worksheet check finished (CERA Solutions; Engineering Services Group; Jorgensen & Associates; Rubinos & Mesia Engineers; UES Professional Solutions 25; Robinson Engineering, Ltd.; Langan Engineering & Environmental Services, Inc.; Arup). The board now carries 864 open jobs across 204 firms (the dataset also lists the WITHDRAWN and DEFERRED bulletin status rows, which stay hidden as before, so the source count reads 206). New firm on the board: Walter P Moore, Chicago, with 6 roles (Graduate Engineer - Structural, Graduate Engineer - Construction Engineering, Graduate Engineer - Diagnostics, Structural Intern, Diagnostics Intern, Engineer - Diagnostics). Also new: 3 Engineering Services Group roles in Aurora (Resident Engineer, Senior Construction Engineer, Junior Construction Inspector, listed without a direct posting link), Robinson Engineering CAD Tech - MicroStation in Frankfort, and 5 Langan roles in Chicago (Staff Civil Engineer - Hydraulics and Hydrology, Senior Staff Civil Engineer- Hydraulics and Hydrology, Project Engineer/Manager - Water and Wastewater, and two Environmental Permitting & Compliance roles). No roles closed this run. Data updated date now reads Dec 12, 2026. Location tree logic unchanged in behavior and re-verified against the new dataset.
- Pushed data.json and assets/data.json only, gh-pages first (commit 92c0a0d0f5f59401de1d34a09df4b74e2de4b37b), then main (commit c3a1b1e1ad3a1449878dd7cf527f5b4e95358554). Each push was interrupted once by a service restart before it applied and was retried successfully after checking the branch head. Live site verified serving the Dec 12, 2026 dataset the same day, including all 6 Walter P Moore roles with descriptions.
- Pending approval: the refresh also updated the three hardcoded "Data updated" date strings in index.html from Dec 9 to Dec 12, 2026, and the Companies menu description from "The 203 firms tracked on this board" to "The 204 firms tracked on this board" in the preview. That index.html version is not pushed live yet and awaits Mohammed's approval of that exact version.

### District, counter, footer, and description fixes, live Nov 19, 2026

- Fixed the Location filter district for Bloomington. Bloomington (McLean County) is IDOT District 5 and now carries a fixed geography assignment, so all 8 jobs whose listings name Bloomington file under District 5. Jobs whose listings also name a District 1 place (the three Black and Veatch Chicago postings and one Farnsworth posting listing Lisle and Tinley Park) file under both District 1 and District 5, and job cards and detail pages now name every district a job is filed under.
- Fixed the footer visitor counter loading. The counter line now stays visible while it loads, each count waits up to 7 seconds and retries twice, and a retry reads the shared count rather than counting again, so a slow counter service no longer leaves the footer blank.
- Removed the footer line asking readers to share the link instead of copies, at Mohammed's instruction. The footer keeps the copyright line, the WhatsApp broken link contact, and the visitor counts.
- Fixed job description formatting on job detail pages. Descriptions are stored as flat text, so the page now rebuilds the structure at display time. Section headings, bullet and numbered lists, and short paragraphs render properly, with every word of the stored text preserved in order.
- Status. Live. Pushed index.html only to gh-pages first (commit c134a6551b53fb2b80d2aade7e5ed1912e32c547), then main (commit 54855e7cdd6a8255785b2d8e8c0be77cef29983b), after Mohammed approved the preview. Live site verified serving the new index.html the same day.

## Rules for future changes

- Show Mohammed a first draft or preview first. Do not publish, upload, or push anything live until he approves that exact version.
- When approved, push index.html changes to gh-pages first, then main. Data-only refreshes push data.json and assets/data.json only, in that same branch order, and never push index.html in a data refresh.
- Keep this README updated in the same run as any approved change: add a dated entry under Change log, move pending items to live once pushed, and note the commit hashes when they are known.
- Never add personal notes, salary, application status, or private instructions to the public site, the shared spreadsheet, or this README.
- No tool or platform names in the repository or on the public site, in visible text, code comments, or metadata. The board is presented as Mohammed's own work.

## 2026-11-17, Phase filter, clickable companies and roles, job detail pages, live Nov 17, 2026

- Added a Phase filter to the Jobs filters with Phase I, Phase II, and Phase III options, driven by a new phaseNorm field on every job in the dataset, classified from each posting title and discipline. The daily worksheet job now recomputes phaseNorm on every refresh, so future jobs are classified the same way.
- Jobs with no clear phase from title and discipline carry a best guess phase, marked phaseGuessed in the data, and the job detail page notes when the phase is a best estimate. Final counts of 798. Phase I 59, Phase II 569, Phase III 170. No Not stated group remains in the Phase filter.
- The company name on each job card is now clickable and opens the Companies view at that company. The company view carries more information, firm size, districts, projects won, open roles count, and a clickable list of its open roles.
- The role title on each job card is now clickable and opens a job detail page inside the app with everything held for the job, plus the captured job description when one exists and a button to the official posting.
- Job descriptions are now captured by the daily worksheet run for each slice it verifies, saved in the goal hidden files and merged into the dataset, so descriptions fill in across the cycle. Jobs without a captured description yet show their stored details and the posting button only.
- Status. Live. Pushed index.html, data.json, and assets/data.json to gh-pages first (commit 3b297f0f30d51ea225440bfeb7bc9eebfb4dc0ee), then main (commit 095d5db0ce2f27fc5969b7fa48bdad664e09371b), after Mohammed approved the preview. Remote files verified carrying phaseNorm on all 798 jobs the same day.

## Known open items

- Manhard Consulting Dayforce board was down during the Nov 11 check and still offline at the Nov 17 recheck, so its 8 roles were flagged as leads removed from the shared copy pending a retry in a later cycle.
- Ciorba Group board is broken and its careers page points to LinkedIn, so its 11 roles stay leads pending a LinkedIn fallback check.
- Spreadsheet category cleanup (same standardized categories inside the spreadsheet itself) is deferred to the week of Nov 16, 2026, at Mohammed's instruction.

## 2026-12-15, data refresh (Group 4 quarter 1), data live, header pending approval

- Dataset updated to Dec 15, 2026: 855 jobs, 205 firms shown. Pushed data.json and assets/data.json only to gh-pages (commit 6214e6bbbf3abe1102ae9401dbe16c08d4cb8c49), then main (commit fbff8876bd40c17aa9a5609e2e41be6e326f91ec). Live data.json verified Dec 15, 2026.
- Pending approval: index.html hardcoded Data updated date and firm count in the hosted preview read Dec 15, 2026 and 205 firms; pushing index.html live needs Mohammed's approval of that exact version. Until then the live Pages header still reads Dec 9, 2026 and 203 firms.

## 2026-12-18, data refresh (Group 4 quarter 2), live Dec 18, 2026

- Dataset updated to Dec 18, 2026: 880 jobs, 206 firms shown. Slice checked: Mackie Consultants; Program Management & Control Services (PMCS); Fehr Graham; T2 UES, Inc.; Hurst-Rosche. New firm on the board: Sargent & Lundy, Chicago and Warrenville, with 8 roles. 33 new roles added in total, including 21 Fehr Graham roles across Illinois offices, 3 Mackie surveying roles, and a PMCS Resident Engineer role. 3 roles marked closed and 6 lead rows flagged as removed from the shared copy. Data updated date and Companies firm count strings in index.html updated to Dec 18, 2026 and 206 firms in the same regular publication push. Location tree logic unchanged.
- Commits: gh-pages data/index 548d41a8357d35b5adc55a882d938f488e7b0631 and README 0a618d5ecda2482c9469d5cd25479988d5fd4ed5; main data/index bd143581ba276a357dbf59e3d7cb8a2627798acc and README bc36e86d59f0c1d2d6f60e28d065654bd6a37b2a.

## 2026-12-19, expanded board launch, live Dec 19, 2026

- Board expanded beyond transportation to all non-IT, non-computer-science, non-tech engineering in Illinois. Civil, mechanical, electrical, industrial, architecture, environmental, chemical and process, manufacturing, surveying, and other engineering, at companies with real projects and work, public and private, including big construction, design firms, plants, hospitals, universities, utilities, and developers. Famous companies may be added for being famous. Engineering management included. No experience cap, all levels. Estimator and similar roles at all levels. License recorded only where the posting states it.
- Launch totals, data updated Dec 18, 2026: 1,621 jobs, 556 companies shown, every job linked, 1,171 official firm links, 8 Indeed, 442 LinkedIn. No-link lead jobs removed from the board.
- Filters rebuilt simple and fluid. Engineering branch first, industry and work type dropdowns, counts reshape with each pick, pay and experience dual range sliders with jobs where pay or years are not stated always included, license filter removed, location cities plus Chicagoland with districts discarded, saved searches, compact sticky search, small info windows instead of long notes.
- About wording updated to the wider scope. Title Civil Engineering Professional. SDI role Sep 2026 to Dec 2026. Visitor counter counts each browser once ever, total only, no daily entry.
- Shared spreadsheet rebuilt with Engineering Branch, Industry, and Work Type columns, no district columns, replaced in Drive keeping the same file and link.
- Commits: gh-pages index bcae33b5a1dbe87897a204220c7dcde4887620aa, data ed354e0b4bb7bef73663d2bb99d338586d71b737, assets data d1c3235b9594681cbe670a041f20b254c57b296d; main index aa5fc09f7f2d0385823d9475231c1872f2f5b464, data fa2c20d796ea62a9245fb823d77d119118a26c7c, assets data ca04dab6207ebd6f297147a158b43e9d52b28f96. Files pushed separately because the combined snapshot exceeded the request size limit.
- README commits: gh-pages 11bbc86af5dc34bf7acde5a28e6ce5e08b7278df; main a7595a7df42d2f4f3ae66e8d80e4b1faf4ef92de.

## 2026-12-19, dropdown sliders and visitor count reset, live Dec 19, 2026

- Company size became a dual range slider like pay, scale 1 to 10,000+ employees, size-not-stated companies always included.
- Experience, pay, and company size sliders moved inside dropdown rows matching industry and work type, collapsed showing Any or the selected range, tap to open the slider. Panel reads cleaner. Fluid counts, saved searches, badge, and Clear all unchanged.
- Visitor count reset to zero on Dec 19, 2026 with a fresh counter key, each browser counted once ever from the reset, footer shows total only, no daily entry.
- Board opens on Home normally. Counts unchanged, 1,621 jobs and 556 companies, data updated Dec 18, 2026.
- Commits: gh-pages index 9794e871199bcd8b1350f5fbc0c403fd9cfd3134, README d7abd10163d3e2d01547e9477b8bb729fe6da47c; main index 33d82628853f671f9cb5f611fb1a1b0da9f03324, README 20256c31f4efd77a99a7d271b14fad19d7291dd1.

## 2026-12-20, more companies expansion, live Dec 20, 2026

- Mohammed asked for more companies first, and asked to be asked before pushing live if he needs more. After two further rounds he approved pushing this version live on Dec 20, 2026.
- Added 45 roles at 44 companies newly shown on the board, including Walmart, Cargill, General Mills, Syensqo, Nutrien, Oracle, Allstate, City of Champaign, City of Decatur, DuPage County, Clark Pacific, ATMI Precast, ENERCON, EFI Global, RINA, and Surveying And Mapping. One doubtful-location role held out.
- Ready totals, data updated Dec 20, 2026: 1,788 jobs, 660 companies shown, every job linked, 1,244 official firm links, 10 Indeed, 534 LinkedIn, no no-link jobs.
- Branch ready totals: Civil 960, Mechanical 225, Electrical 198, Manufacturing 95, Architecture 84, Environmental 54, Other Engineering 49, Chemical and Process 48, Industrial 42, Surveying 33.
- Industry ready totals: Transportation 661, Buildings 447, Manufacturing Plants 312, Energy and Utilities 148, Water and Wastewater 90, Land Development 70, Public Works 60.
- Status: live Dec 20, 2026. Shared copy rebuilt, LibreOffice round-tripped, replaced in Drive keeping the same file and link. Site data and count strings pushed to gh-pages, then main.

## 2026-12-20, job level filter and description formatting, live Dec 20, 2026

- Added a Job level filter dropdown, multi-select with fluid counts like Industry and Work Type. Levels: Intern 147, Entry level 450 (0 to 2 years), Mid level 492 (3 to 5 years), Senior 649 (6 plus years or senior, lead, principal, or manager title), Executive 50 (director, VP, or chief title). Every one of the 1,788 jobs has a level figured from title, experience, responsibilities, license, and pay. No level-not-stated group and no always-included behavior, narrowing shows only the levels picked.
- Job descriptions now render with proper paragraphs, section headings, and clean bullet or numbered lists for responsibilities and qualifications, wording preserved.
- Fixed annual pay parsing where posting text mixed hourly, monthly, and annual figures. Seven jobs corrected, including City of Bloomington, Illinois Department of Natural Resources, two IDOT monthly ranges, two ERM roles, and one IMEG role.
- Board opens on Home normally. Counts unchanged, 1,788 jobs and 660 companies, data updated Dec 20, 2026.
- Status: live Dec 20, 2026. Site files pushed to gh-pages, then main.

## 2026-12-20, company filter, live Dec 20, 2026

- Added a Company filter dropdown in the Filters panel, after Job level and before Industry. Multi-select with a Search companies box at the top, all 660 companies alphabetical A to Z with fluid job counts, All companies row, clear-search control, and a no-results message. Selected companies show on the button, with active chips, badge, saved searches, and Clear all.
- Board opens on Home normally. Counts unchanged, 1,788 jobs and 660 companies, data updated Dec 20, 2026.
- Status: live Dec 20, 2026. Site files pushed to gh-pages, then main.

## 2026-12-21, regular slice update, live Dec 21, 2026

- Group 4 quarter 3 checked: STV, Colliers Engineering & Design, Juneau Associates, SE3, and Artisan Consulting Engineers, plus expansion firm Trotter and Associates, Inc.
- STV now 17 Illinois roles, Colliers 5, Juneau 10, Trotter 6. SE3 and Artisan have no linked roles on the board. Colliers official careers board was down on Dec 21, 2026, its two newest roles carry LinkedIn links until the board recovers.
- Totals, data updated Dec 21, 2026: 1,823 jobs, 662 companies shown, every job linked, 1,276 official firm links, 10 Indeed, 537 LinkedIn, no no-link jobs.
- Shared spreadsheet rebuilt and replaced in Drive keeping the same file and link. Site data, firm count, and date strings pushed to gh-pages, then main.

## 2026-12-24, regular slice update, live Dec 24, 2026

- Group 4 quarter 4 checked: Chamlin & Associates, Fuhrmann Engineering, Lakeshore Engineering, SDI Engineering Corp., WHKS & Co., Dewberry, Sargent & Lundy, and Trotter and Associates, Inc., plus expansion firm Nicor Gas.
- WHKS & Co. now 6 Springfield roles from its official careers page, Dewberry 7 Peoria and Elmhurst roles (official board down Dec 24, 2026, LinkedIn links until it recovers), Sargent & Lundy 39 Chicago and Warrenville roles on its new Workday board, Trotter 7, Nicor Gas 4 Naperville and Glen Ellyn roles. Chamlin, Fuhrmann, Lakeshore, and SDI have no current Illinois postings. One Sargent & Lundy role closed.
- Totals, data updated Dec 24, 2026: 1,871 jobs, 664 companies shown, every job linked, 1,311 official firm links, 11 Indeed, 549 LinkedIn, no no-link jobs.
- Shared spreadsheet rebuilt and replaced in Drive keeping the same file and link. Site data, firm count, and date strings pushed to gh-pages, then main.

## 2026-12-27, regular slice update, live Dec 27, 2026

- Group 5 quarter 1 checked: Farnsworth Group, Ciorba Group, Parsons, DB Sterlin Consultants, and EXP, plus expansion firm Nelson\Nygaard Consulting Associates.
- Farnsworth now 27 Illinois roles, Ciorba 6, Parsons 6, DB Sterlin 8, EXP 21, Nelson\Nygaard 3 Chicago roles. Two Parsons roles closed. Banned aggregator links in this slice were replaced with exact official or LinkedIn postings or the rows were held off the board as leads until an exact link is captured.
- Totals, data updated Dec 27, 2026: 1,890 jobs, 665 companies shown, every job linked, 1,301 official firm links, 11 Indeed, 578 LinkedIn, no no-link jobs.
- Shared spreadsheet rebuilt and replaced in Drive keeping the same file and link. Site data, firm count, and date strings pushed to gh-pages, then main.
