# Changelog

All notable changes to [ren.ph](https://ren.ph) are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- **Listing pages now show price per sqm in whole pesos,** and the BIR Department Order number reads correctly.

## [4.1.4] - 2026-12-08

### Fixed
- **Uploading a PRC ID, profile photo, listing photo or realty logo no longer fails for some brokers.** Our security filter was blocking some uploads by mistake.
- **A failed photo upload now says what went wrong.** It no longer asks you to check your connection when the connection was fine.

## [4.1.3] - 2026-12-03

### Fixed
- **Large phone photos of a PRC ID now upload when claiming a profile or applying to post listings.** A file that cannot be used now shows a clear message.

## [4.1.2] - 2026-12-03

### Fixed
- **Answers to the questions on broker profiles are now part of the page itself,** so search engines and screen readers get them without a click.

## [4.1.1] - 2026-12-03

### Fixed
- **Zonal value pages for cities with very long street lists now always count every street.**

## [4.1.0] - 2026-12-02

### Added
- **Signed-in brokers who have not claimed a profile now land on a claim page** that shows their next step: find and claim their profile, wait for the PRC ID review, or re-upload after a rejected claim.

## [4.0.0] - 2026-11-29

### Added
- **Brokers can now post property listings on REN.PH.** Each listing gets its own page with photos, key facts, the asking price next to the area's BIR zonal value, estimated closing costs, and the project's LTS record where there is one.
- **Posting starts with a one-time PRC ID review.** Once REN.PH has reviewed a broker's PRC ID, a listing they mark ready goes live straight away, up to 10 live listings at a time.
- **Duplicate listings are blocked before they go live.**
- **Broker profiles can now list languages, specialties and the cities the broker serves,** with a completeness meter that shows what is left to fill in.
- **A new page, Listing on REN.PH, explains who can post,** what a listing page shows and what stays private.
- **Broker profiles now show the broker's property listings,** filterable by property type and city, plus the homes they have sold on REN.PH. Sold listings never show a price.
- **Broker profiles now have About and Areas served sections.** Each area served links to that city's BIR zonal values page.
- **Brokers can show Viber and WhatsApp on their profile,** and their PRC license number once REN.PH has reviewed their PRC ID.
- **Brokers can mark a live listing reserved, available again, sold or withdrawn** from their dashboard. Selling or withdrawing a listing frees its slot for the next listing waiting to go live.
- **Listings now expire after 90 days,** and the next listing waiting to go live takes the freed slot within the hour.
- **Live listings now have their own sitemap,** so search engines find new listings without crawling broker pages first.

### Changed
- **The Terms and Privacy pages now cover listings,** including what a PRC ID review stores and how to withdraw consent.
- **Edits to a live listing, and new photos on it, are checked against the broker's other listings,** so a live listing cannot be edited into a copy of another one.
- **Listing photos no longer carry the broker's account id in their web address,** and the photo store can no longer be browsed as a list.

## [3.2.4] - 2026-11-05

### Fixed
- **Sold prices on upcoming listings are stored only when the broker chooses to show them.** A price the broker keeps private is never saved where the public can read it.

## [3.2.3] - 2026-11-05

### Fixed
- **A broker's hidden phone number and email now stay hidden everywhere.** Before, details a broker chose not to show were left off their page but could still be read from REN.PH's public data. The PRC license number typed when claiming a profile is now private too.

## [3.2.2] - 2026-11-05

### Changed
- **Broker profiles now say "Board exam passer" instead of "PRC Licensed".** REN.PH's broker records come from published PRC board exam results, which show who passed an exam, not who holds a current license. Profile titles, badges, search pages and the data read by search engines and AI assistants now say what the records show.
- **Broker counts in copy now come from the live directory,** shown rounded down, such as "27,000+".

### Removed
- **The "PRC Verified" label on realty pages,** which nothing on REN.PH reviewed.

## [3.2.1] - 2026-11-05

### Fixed
- **Realty principals can now remove a member from their team.** Before, removing a member showed no error but left them on the team.
- **Tightened what a signed-in account can change on broker and realty profiles.** Verification status, tiers and team counts are now set only by REN.PH.

## [3.2.0] - 2026-11-04

### Fixed
- **Links shared to X now show a large preview card with the page's own image.** Before, most pages sent X the site-wide image and the title "REN.PH".
- **Academy, cohort, location and broker pages now show a preview image when shared.** Before, they showed none, or a broker's raw photo with no card.
- **Search results can show large image previews for every page,** including pages that are not indexed.

## [3.1.0] - 2026-11-01

### Changed
- **Brokers now claim their profile by uploading a photo of their PRC ID.** They cover their birthdate, signature and most of the license number before uploading, and a person reviews each one. The image is deleted within 7 days. This replaces the claim quiz.

## [3.0.0] - 2026-10-14

### Changed
- **The site has a new look.** One typeface, one colour scale and one set of page headers, breadcrumbs and FAQ blocks now run across every page, along with a redesigned header and footer.
- **Broker and License to Sell lookups have new pages.** Search sits in a dark header with the coverage figures beside it, and results and FAQs follow below.
- **Every calculator shares one layout.** Transfer tax, capital gains tax, estate tax, Pag-IBIG housing loan and monthly amortization calculators show inputs on one side and a results card that updates as you type. The tools index lists them as cards.
- **Every guide has a new layout.** Guides open with a summary header and key figures, keep a table of contents beside the text on wide screens, and end with links to related tools. Cost tables fit on phone screens.
- **Academy courses and lessons have a new layout,** and so does the About page.
- **Province zonal value pages and the zonal value hub match the city and barangay pages.**

### Fixed
- **Guides and articles with photos no longer reload part of the page after opening.**

## [2.75.3] - 2026-10-14

### Changed
- **Pages load faster, especially on phones.** The homepage, the transfer tax calculator, zonal value pages and Academy pages now arrive complete instead of showing a placeholder first, and the homepage and transfer tax calculator no longer wait on the database for every visit.
- **The footer says who built the site, in easier-to-read text.** It now reads "Built by a PRC-licensed real estate broker, using public records from PRC, DHSUD, and BIR." The old line implied that every listed broker is licensed, which board exam records cannot show.
- **llms.txt now links to every tool, record lookup, guide and Academy course.**

## [2.75.2] - 2026-10-14

### Fixed
- **Brokers can upload a profile photo straight from their phone.** Photos over 1 MB used to fail with a technical error. Photos are now resized before upload, and unsupported files get a plain message.
- **Listing photos and realty logos upload from a phone too.** They had the same 1 MB failure as profile photos. Logos keep their transparent background.

## [2.75.1] - 2026-10-09

### Fixed
- **Signed-out visitors opening a dashboard page are sent to the login page.** Pages like your profile and new listing used to load a broken page with an error. They now redirect to sign in.

## [2.75.0] - 2026-09-29

### Added
- **The April 2026 board exam batch.** All 1,863 people who passed the April 2026 Real Estate Brokers Licensure Examination now have profiles and a batch page at /cohorts/april-2026. PRC reported 1,863 passers out of 2,296 examinees (81.14%), the highest of any regular batch on the site.
- **Every batch page shows PRC's figures for its exam.** Exam and release dates, passers out of examinees, exam centers, the board where PRC named it, and links to the sources. Batch pages also carry Dataset structured data.

### Changed
- **Profiles and batch pages say when someone passed the board exam, not how long they've been licensed.** Exam records show who passed. They can't show registration, the oath or renewal, so the badge now reads "Passed in 2011" instead of "Licensed since 2011".
- **Site-wide broker totals now read 27,127.**

## [2.74.0] - 2026-09-28

### Changed
- **Every city and barangay zonal value page has a new layout.** City pages show each barangay's lowest and highest value on one shared chart, with a search box at the top, and a tax estimator that lets you pick the city median, the top barangay or the low end. Barangay pages plot every street's residential value so the spread is visible at a glance, and the estimator lets you pick a specific street. The full street schedule and barangay list are unchanged and can now be filtered and sorted.
- **The homepage has a new layout.** One search box now covers brokers, License to Sell records and zonal values, and the tools, guides and professional sections are regrouped so the most used tools come first.

### Fixed
- **City page summaries now show the BIR's exact figures instead of whole pesos.** Many schedules publish values like PHP 5.50 or 287.50 per square metre. The opening paragraph rounded these to 6 and 288, so it disagreed with the figures shown beside it, and at the low end it overstated the value by up to 9%.

## [2.73.1] - 2026-09-13

### Added
- **The Data Updates page now covers July to September 2026.** Eight new entries: Aurora province, town-centre schedules reaching every poblacion barangay, Bonifacio Global City's two barangays, interior-lot and bracketed-street figures, Pangil's Mabato-Azufre, where the "licensed" description on broker listings comes from, and live homepage coverage figures.

## [2.73.0] - 2026-09-11

### Fixed
- **Interior-lot valuations were showing the figure for land along the road, which is always the dearer of the two.** The BIR writes a street once and then lists its interior lots underneath, and where the sheet leaves the second column blank on the street's own line, the tool was carrying the previous street's label onto it. The street then had two rows claiming to be its interior lots, the tool kept the higher, and the genuine interior figure was lost. Pangil's Isla St. in Laguna showed PHP 1,100 per square metre where the 2020 BIR order says 760, a 45% overstatement of that tax base, and it has been live for as long as the page has existed. The tool now removes a carried-over label only where the street writes that same label itself further down, which is the sheet's own proof that the carried copy is a duplicate. About a hundred figures across Bulacan, Laguna, Pampanga, Cavite and Bukidnon are corrected, in both directions: where the displaced row was the cheaper interior the figure comes down, and where it was the dearer roadside one it goes up.
- **Streets written in brackets are no longer absorbed into the street above them.** The BIR sometimes wraps a long building name across two rows and sometimes brackets a genuine entry that carries its own schedule, and the two look identical. Reading every bracketed line as a continuation put Quezon City's alleys 14, 15, 17, 18 and 19 in Bagong Pag-asa onto All Other Streets, deleting their residential 35,000 and commercial 81,000 and publishing their institutional 93,000 as All Other Streets' own, on a catch-all row covering most of the barangay and for a category the sheet gives it no figure for at all. Cebu's Guadalupe lost a 17,400 residential figure the same way. The tool now decides by looking at the rows rather than the brackets: an entry that repeats a category the street above already has is its own entry, not a continuation of it.
- **Condominium valuations no longer collect on a single nameless street.** Where the BIR continues a building's entry on a second row, marked only "(New)" or "(Formerly ...)", those rows were read as a street with no name, so several buildings in the same barangay ended up sharing one unaddressed row. Around 1,500 figures now sit on the building or road they belong to.
- **Pangil's Mabato-Azufre shows its current figures instead of "Zonal value not available".** The BIR heads that barangay's schedule "ASUFRE" while the government's official list records it as "Mabato-Azufre", so the site carried both: a page at an address the official list does not have, serving the 2020 figures, and the real barangay's page, serving a 1996 order too old to display. The two are now recognised as one place.

## [2.72.1] - 2026-09-10

### Fixed
- **Bonifacio Global City's valuations were filed under Pitogo, a different barangay two kilometres away, and Taguig's two Post Proper barangays had no pages at all.** The BIR publishes BGC as two barangays, Post Proper Northside and Post Proper Southside, and both are real entries on the government's official list of places. The tool that reads the spreadsheets held a list of phrases that mark a heading as a note rather than a barangay, and "POST PROPER" was on it. That rejected both of them, 108 headings across two revenue district offices. A rejected heading does not merely lose its own page: the rows underneath it fall to whichever barangay was named last, so the entire BGC schedule ended up on Pitogo. Taguig now lists 38 barangays instead of 36, Post Proper Northside shows its own 178 streets and Southside its 384, and Pitogo drops from 550 streets to the 36 that are actually in it.
- **The BIR writes one of those names with a space that the official list does not.** The spreadsheets say "POST PROPER NORTH SIDE" while the government's list says "Post Proper Northside", so even with the phrase removed from the reject list the two would not have matched. The tool now treats that one spacing difference as the same name. It is deliberately narrow rather than a general rule that ignores spaces, because elsewhere spacing is what separates two genuinely different barangays.
- **A new check now refuses to let this class of mistake ship again.** Every phrase on the reject list is tested against all 1,656 cities and municipalities on the government's official list, and every phrase that can apply to a barangay heading is tested against all 42,011 barangays, before any deploy can proceed. Any phrase that would reject a real place stops the deploy. The list had always claimed to have been checked this way; nothing had ever verified it.

## [2.72.0] - 2026-09-09

### Fixed
- **Town centres that the government splits into several barangays now show their figures on every one of those barangays, instead of on whichever one happened to match first.** The BIR writes a town centre as a single heading that names its parts in brackets, such as "POBLACION (I, II, III, IV & V)" for Baler in Aurora, or "POBLACION (Zones I & II)" for Dinalungan. The tool that reads the spreadsheets removed anything in brackets before looking for a list, which is correct for a heading like "SANTO NINO (NACOCO/LUMANGBAYAN)" where the bracket is just a note. Applied to a town centre it left the word "Poblacion" on its own, so the whole schedule landed on one barangay and the rest of the town centre got nothing. About 17 towns across the country were affected. Baler now shows all 13 of its barangays instead of 9, Casiguran 24 instead of 17, and San Luis 18 instead of 15, each matching the government's official list exactly. Aurora as a whole goes from 132 barangays to 151, and nationwide the correction adds 48 barangays and 2,100 streets.
- **Baler's town centre no longer redirects to an unrelated barangay.** Because the town centre had been left as a name the tool could not place, a later step matched it by spelling to "Obligacion", which is a real and entirely different barangay in the same town, and set up a redirect from one to the other. Baler's town centre is in fact Barangay I to V, and Obligacion is somewhere else. The redirect is gone and both now show their own figures.
- **Six pages that had no official identity behind them are gone**, in Dilasag, General Tinio, Talavera, Paluan, Liliw and San Carlos City. Each was a town centre the tool could not match to the government's list, published anyway under a generic name. Their figures now sit on the real barangays they belong to. No new pages of that kind were created anywhere in the country.
- **Dipaculao's South Poblacion was showing 1997 figures while North Poblacion showed 2023 ones.** Both halves are named in the same BIR heading and both now show the current 2023 schedule.
- **Liliw's and San Carlos City's town centre pages will not fall back to 2002 figures.** Moving a town centre's current figures onto the real barangays leaves the old generic page behind, and on those two it was still carrying a BIR order from 2002. Left alone, a page that shows today's figures would have started showing figures 18 and 21 years old, and several streets would have appeared twice on the site with two different official valuations. Those old rows now move to the same barangays, where the current schedule replaces them, and the generic page goes away. No barangay's figures changed.

## [2.71.0] - 2026-09-01

### Fixed
- **Aurora province was missing from the zonal value pages, and the cause has been fixed.** Aurora is the only province on the site with no zonal valuation data at all: its page has never had figures behind it. The reason was not the data. The BIR publishes valuations for all 122 revenue district offices, and this site holds all 122 source spreadsheets, but two of them (Baler in Aurora, and Bacolod City) were filed in the wrong folder when the set was first unpacked, so the tool that reads them never saw those two. It reported that it had skipped them and carried on, and because every existing data check compares each new run against the previous one, the gap was treated as normal from then on. Both files are now where they belong, and the tool refuses to run at all if any of the 122 are missing rather than quietly leaving out whatever it cannot find. Aurora's figures, and Bacolod City's, appear on the site with the next BIR data refresh.
- **Don Salvador Benedicto's page will show its current valuations rather than its 1998 ones.** Bacolod City's spreadsheet, one of the two that had never been read, covers this Negros Occidental municipality under its full legal name, while the government's official list of places records it under a shorter one. The two did not match, so the town would have ended up on the site twice: the page at its real address carrying figures from a 1998 BIR order, and a second page at an address nothing links to carrying the current 2023 ones. Both halves are now recognised as the same town, the 2023 figures replace the 1998 ones as they should, and one of its barangays that had been filed under neighbouring Silay City is back where it belongs.


## [2.70.1] - 2026-08-22

### Fixed
- **Takedown requests handled by an administrator now go through.** A broker who asks for their profile page to be removed can do it themselves from their own dashboard, and that has always worked. The other route, an administrator applying the change on their behalf after a request by email or on legal grounds, has been failing since 21 June: the administrator got an error page, and the request errored before it reached the database, so nothing was recorded and nothing changed. Both routes now work, and the audit trail behind them is unchanged.

## [2.70.0] - 2026-08-18

### Changed
- **The REN.PH map pin now fills its icon, edge to edge.** The last release trimmed the transparent margin above and below the mark and got it to 94% of the height, but the sides would not budge: the old pin was a narrow teardrop, taller than it was wide, so a square icon around it had leftover width no amount of trimming could reach. The pin has been redrawn as a rounder, shorter-tailed shape instead. It now spans 92% of the icon's width rather than 75%, which is what actually decides how big the icon looks in a Google result, and the tip is very slightly blunted so it stays a point rather than blurring to grey at browser-tab size. The R inside it is not redrawn: it is the same letterform at the same proportions relative to the pin, enlarged to match. The green is unchanged.
- **The logo in the site header, the footer and the dashboard now shows the same pin as the browser tab.** The header logo is drawn separately from the icon files, because it has to change colour between light and dark mode and an image file cannot do that. It was still carrying the old, narrower pin, so for a short time the site would have shown one shape in the tab and a different one at the top of the page. Both now come from the same artwork, and the logo is the same size on screen as before.

## [2.69.0] - 2026-08-16

### Added
- **Icons for the surfaces that previously had none.** A `favicon.ico`, which is the first file Google looks for and which was returning "not found" until now, along with properly sized versions for Android home screens, Chrome, and Safari's pinned tabs. The iPhone home screen icon also had the same margin problem and has been enlarged to match.

### Changed
- **The REN.PH logo is now much bigger in the browser tab and in Google search results.** The mark is unchanged, and so is its green: the artwork simply had a wide transparent margin built into the file, and it filled barely two-thirds of its own square. Google draws every site's icon inside a circle and shrinks the file to fit, so that built-in margin was being added to Google's own, and the logo appeared smaller than it needed to be everywhere it was shown small. Trimming the margin makes the mark fill 96% of the space instead of 69%, which also makes the R noticeably clearer at the 16-pixel size a browser tab uses.
- **The icons are now cached by the browser instead of being re-checked on every page you open.** They were being served with instructions to treat them as out of date immediately, so each new page meant another round trip to ask whether an icon that had not changed in months had changed. They are now kept for a week, and the small file that describes the icon set to Android is kept for a day. Every icon address carries a version, so a future change still reaches everyone straight away.

## [2.68.2] - 2026-08-15

### Fixed
- **Zonal value pages are served from the cache again, so they load faster and cost less to run.** Every zonal page said it should be built once and kept, but one shared caching setting quietly overrode that and gave all 788 of them a 24-hour expiry. Once a page passed that expiry it was served as out-of-date content, which browsers and the delivery network are not allowed to keep, so every single visit went all the way back to the server and rebuilt the page. The pages were correct, just needlessly slow and expensive. They now behave as intended: built once per release, served from the edge, and refreshed when new BIR data ships.
- **A brief database problem can no longer make a zonal value page vanish until the next release.** The page code could not tell a failed database query apart from a place that genuinely does not exist, so a few seconds of trouble could publish a "not found" page for a real barangay, city or province, and with the caching fix above that wrong page would have stayed until the next release rather than fixing itself within a day. Failed queries are now recognised as failures: nothing is stored, and the next visit tries again.
- **The "Popular Locations" list on the zonal value tool can no longer be published empty.** It is built from a heavier database query than everything else on that page, so it is the part most likely to fail while the rest succeeds, which would have left a blank section on the page for the rest of the release. Same fix: the failure is now treated as a failure instead of an empty list.
- **Province pages no longer show a stale year.** A heading on each of the 82 province pages printed the current year at the moment the site was built, so a release made in December would have every province page claiming the wrong year from 1 January onward. The year has been removed rather than guessed: a province page covers cities whose BIR valuations carry different dates, and the dates that mean something are already shown per city and per barangay.

## [2.68.1] - 2026-08-15

### Changed
- **Old cached copies of pages are now cleared out automatically after 60 days**, which keeps hosting costs in check. Every deploy confirms that rule is still in place before it goes ahead.

## [2.68.0] - 2026-08-02

### Added
- **REN.PH now records how a visitor first arrived, not just where they happened to be when they filled in a form.** Previously an enquiry stored the referrer at the moment of submission, so anyone who browsed a second page before getting in touch was recorded as having come from REN.PH itself, and the site the visitor actually arrived from was lost. It also stored the page the form was on rather than the page they landed on, which threw away the tracking information that AI assistants and other sites attach to their outbound links. Both are now captured on the first page of a visit and kept separately from the submit-time referrer, so a visitor who arrives from one place, returns later from another and then enquires is recorded accurately as both.
- **An optional "How did you find us?" question at the end of the enquiry form.** It never blocks sending the form and can be skipped. It exists because roughly 15% of enquiries arrive carrying no source information at all, which is what happens when someone follows a link from inside a mobile app, and a visitor's own answer is the only way to recover that.
- **A new internal report showing which pages AI assistants fetch.** When someone asks ChatGPT, Perplexity or Claude a question and the assistant reads a REN.PH page to answer it, that visit is now recorded, separately from the automated crawling that AI companies do to build their training sets. The two are counted apart because they mean completely different things. Most people who see a REN.PH page quoted in an AI answer never click through, so this measures reach that enquiry numbers alone cannot see.

### Changed
- **The consent line on enquiry forms now says that how you found the site is part of what is recorded.** Under the Data Privacy Act that information becomes personal once it is attached to a name and a contact number, so it belongs in what is being agreed to rather than being collected quietly alongside it. Enquiries submitted before this change keep the exact wording that was shown to those visitors at the time.

### Fixed
- **Source figures are now presented as a minimum rather than a total, everywhere they appear.** Attribution on the web is unavoidably incomplete: AI assistant mobile apps remove the source information, and Google's AI Overviews and AI Mode are indistinguishable from an ordinary Google search. Visits with no source are kept in their own category and are never quietly folded into "direct" or "search", which would have hidden exactly the traffic being measured. The reasons the real number is higher are stated permanently on the report itself, not left to be remembered.

## [2.67.0] - 2026-07-25

### Changed
- **One green across the whole site.** Pages had drifted into using two different greens plus blue, purple, teal, emerald and orange for things that carried no particular meaning, so nothing stood out because everything did. Buttons, links, badges and highlights now all use the single brand green, greys carry the rest, and around 940 stray colour choices were replaced with shared design tokens. Nothing moved on any page; only the colours changed.
- **Amber is now reserved for genuine legal and deadline warnings.** It had spread onto routine disclaimers, tips and section icons, which made real warnings easy to miss. It is now used in six places only, including the estate tax amnesty status, an expired or expiring License to Sell, and the point in the condo turnover guide where signing acceptance documents becomes binding. Everywhere else those panels are now plain and readable.
- **Page titles across the site now use the same serif face as the homepage headline**, so every page opens the same way. Body text stays as it was and figures stay in the monospaced face.
- **Status badges now read as a scale rather than a set of unrelated colours.** Broker profile tiers, project build stages and listing states progress from a plain outline through to a solid green fill, so it is clearer at a glance which state ranks above which.
- **The brand green was matched exactly to the approved design.** It is now slightly lighter and less saturated, and the mint tint behind the homepage hero was matched the same way.

### Fixed
- **Text on red buttons and the "Erased" status badge had no colour of its own.** A missing value in the design system meant the text colour was silently ignored, so these controls fell back to whatever colour they happened to inherit and could be hard to read. Affects the delete buttons on accreditations, listings, and realty membership.
- **The two lightest bars on zonal value charts were effectively invisible.** Agricultural and General Purpose bars were too pale to see against their background, so the bar stopped conveying anything. The whole chart colour scale was rebuilt so every step is clearly visible in both light and dark mode.
- **Chart keys now match the bars they describe.** On the amortisation charts the interest key was grey while the interest bar was green, so the key could not be matched to the bar.
- **An expired License to Sell no longer looks the same as one that was never checked.** On project pages both states were shown identically in grey. An expired licence, and a count of licences expiring within 30 days, are now shown as warnings.
- **Several small pieces of text failed contrast guidelines in dark mode**, including the "PRC Licensed" badge and the project build-stage labels, and a badge outline rendered a white ring on dark backgrounds.

## [2.66.0] - 2026-07-25

### Changed
- **Refreshed the site's visual theme and logo.** Colours moved to a deeper, calmer forest-green palette with genuinely neutral greys, and the REN.PH mark is now an R inside a location pin that adapts to light and dark. The browser tab icon and Apple touch icon were updated to match.
- **Redesigned the homepage hero.** The top of the homepage is now a two-column layout built around a search box as the primary action, with a live sample BIR zonal-value record shown as proof that the platform is a real, working index rather than a brochure. It shows honest counts of board-exam passers, License to Sell records, and BIR zonal values, each pulled from live data, and a clear, upfront note that REN.PH lists PRC board-exam records and not current license status, so you should always ask to see the physical PRC ID. The old headline that only repeated the site's own name has been replaced with one that speaks to what visitors come to do.
- **Directory and location pages now say where the "licensed" claim comes from.** Headings and page descriptions across broker search, the locations index, and every province and city page still describe the people listed as licensed real estate professionals, but they now add that the listings come from PRC board exam records. One sentence on the locations index previously claimed that *all* brokers listed are PRC-licensed, which the site cannot know for any individual, since passing the board is followed by separate registration and a professional ID that has to be renewed. It now says every listing is built from published PRC board exam results. This matches what the disclaimer page has always said: REN.PH does not track whether a licence is currently active, so always verify with the PRC.
- **The "Verified" badge on broker profiles is now labelled "Claimed".** The badge only ever meant that a broker had claimed their own profile, not that anyone had checked their licence against an official record, so the old wording promised more than it delivered. "Claimed" is what it actually tells you, and it is still useful: a claimed profile means the broker is reachable and keeps the page current. The matching "Verified Only" filter in the broker search and location page dropdowns is now "Claimed Only". The separate "Verified Broker" badge, which is earned by submitting an ID for review, is unchanged, because that one reflects a real check.
- **Broker profile structured data no longer asserts current licence status to search engines.** Each of the roughly 25,000 profile pages sent search engines and AI assistants a machine-readable description reading "PRC-licensed Real Estate Broker", stated as present fact with none of the surrounding page context. It now reads as a licensed real estate broker from PRC board exam records, so what gets quoted in an AI answer or a rich result matches what the page itself says. The same correction was applied to the location, cohort, homepage and Academy structured data, which each carried their own copy of the claim.
- **Homepage coverage figures on the zonal-value tool are now live rather than fixed text.** The tool card and the homepage question-and-answer data both said "33,633+ barangays in 17 regions". The real figures are closer to 38,272 barangays across 16 regions, so the region count was simply wrong in the data search engines read. Both now come from the live database, so they cannot drift again.

### Fixed
- **The broker filter on province and city pages no longer contradicts itself.** Filtering by claimed profiles showed a results heading describing "claimed only" brokers underneath a filter button still labelled "Verified Only". The button now uses the same label as the heading.
- **A brief database outage can no longer blank the homepage figures for a day.** The homepage caches its broker, License to Sell and zonal-value counts, and the sample zonal record, for 24 hours. If a count query failed, the code treated the failure as a genuine zero and cached it, so the entire statistics row and the sample record would silently disappear and stay missing until the cache expired, even after the database recovered. Failed queries are now detected and nothing is cached, so the next visit retries and the figures come back immediately.

## [2.65.11] - 2026-07-24

### Changed
- **Simplified the main navigation by removing the "Insights" link from the top menu.** Insights (Reports and Blog) is still reachable from the site footer, so nothing was taken away, the top bar is just less crowded.

## [2.65.10] - 2026-07-24

### Fixed
- **City zonal-value pages no longer cite decades-old Department Orders that don't apply.** A city's "Department Order" line is built from the source records of every barangay under it. Some cities were dragging in a 1990s DO from a leftover, unverified location record that isn't a real barangay (for example, General Santos showed "DO 44-98" from 1998 next to a 2023 effective date). Those non-official location records are now excluded from the city's DO line, so a city shows the Department Orders that actually govern its verified barangays. This corrected the DO line on roughly 208 city pages.
- **Some barangay pages showed zonal values from an old Department Order even though a newer one already covers that barangay.** When a barangay's name was written differently across Department Orders, the newer schedule sometimes failed to attach to it, so the page kept serving an older, lower value. Fixed cases: barangays listed under a combined name such as "Aquino / Imelda" (the newer 2024 value now applies to Bulan's Benigno S. Aquino, which had been showing 1997 values); numbered town-center barangays written inline as "Barangay 1 (Poblacion)" (Lucena City's eleven Poblacion barangays now show 2020 values instead of 2010); and barangays whose Department Order writes the header as a plain "Barangay Aguitap" instead of "Barangay: Aguitap" (Solsona's Aguitap and Bagbag now show their 2023 values instead of 2003, along with others in the same format). These corrections take effect on the next zonal data refresh.
- **Barangays that were renamed now show their current values instead of a decades-old schedule.** When a town renames a barangay, the Department Order lists the new name with the old one in brackets, such as "San Lorenzo (formerly Bocboc)". Because the official national list often still carries the old name for years afterward, the newer schedule failed to attach to the barangay's page and the page kept serving its old values, while the new values sat on a duplicate page that was not reachable. Renamed barangays are now matched by their former name, so Lopez's Bocboc, Castilla's Bonga, San Vicente's Poblacion District I, San Nicolas's Baluk-Baluk and Baguio's Phil-Am all move to their newer Department Orders. Five duplicate pages were also merged into the real barangay they belong to, keeping all their street entries, and Legazpi's 2024 values for Barangay 18 (Cabagñan West) now appear on that barangay's own page instead of an unrecognised one. These corrections take effect on the next zonal data refresh.

## [2.65.9] - 2026-07-22

### Fixed
- **Blog share links and canonical tags no longer point at localhost.** On the Insights blog, pages that re-render in the background could ship `http://localhost:3000` into the canonical tag, the social-share preview URL, and every share button when a configuration value was missing at runtime. A missing value now degrades to the live ren.ph domain instead of localhost, so links stay correct, and a build that would ship localhost is now caught and blocked before it goes out.
- **Broker profiles no longer read as if the exam passing rate was the individual's own result.** The auto-generated "About" summary on unclaimed broker profiles described the batch's passing rate ("passing the exam with a 75.01% passing rate") in a way that could be read as that one broker's personal score. The passing rate is a statistic for the whole exam sitting (everyone who passed out of everyone who took it), never an individual figure. The summary now attributes it to the batch ("The April 2025 batch had an overall passing rate of 75.01%"), matching how the rest of the profile already frames it.
- **Academy lesson text reads correctly again.** A past cleanup that removed em dashes had accidentally split sentences mid-thought across the free training courses, leaving lines like "It is a FINAL tax. not creditable against income tax." Every affected sentence across all nine courses (and one guide) has been repaired with the right punctuation. No tax rate, peso amount, deadline, or law reference was changed in the process, only the punctuation.
- **The transfer-tax lesson no longer quotes unsourced LRA registration fees.** Specific peso estimates for the Land Registration Authority registration fee were removed, since we cannot cite an official figure for them. The lesson keeps the explanation of how the fee is structured and now points clearly to the LRA's official ERCF computation tool as the place to get the current amount before quoting a client.

## [2.65.8] - 2026-07-22

### Fixed
- **The property-value guide no longer lists divorce as a reason to get an appraisal.** The Philippines has no divorce law, so the "when you need a professional appraisal" list now names the actual legal proceedings that call for one: estate settlement, judicial partition among heirs, expropriation, annulment or declaration of nullity, and dissolution of the conjugal or absolute community property regime.
- **The property-value guide is clearer about who pays which tax and adds a common CGT exemption.** It now spells out that the seller customarily shoulders capital gains tax while the buyer shoulders documentary stamp, transfer, and registration costs (all negotiable), notes that the worked example excludes LGU transfer tax and Registry of Deeds fees, and links the transfer tax calculator. It also explains the principal-residence capital gains tax exemption under Section 24(D)(2) and warns plainly that under-declaring a sale price is tax evasion that raises the buyer's future tax.
- **The property-value guide's worked comparables now explain their own math.** The corner-lot example clarifies that adjustments are judgment calls, not stacked percentages, and the corner-lot premium is stated consistently as 10-15% throughout the guide. The author's PRC license is now machine-readable in the page's structured data.

## [2.65.7] - 2026-07-20

### Fixed
- **The Insights hub lists published reports again.** The main Insights page had stopped showing the reports it links to, displaying "No reports published yet" even though the Reports section still listed them. The hub now reads its report list from a build-time source that stays available when the page refreshes in the background, so reports show consistently on both pages.

## [2.65.6] - 2026-07-20

### Removed
- **The Resources menu is gone from the top navigation.** The Legal Templates link it held is still available in the site footer, so nothing becomes unreachable. This trims the header to the sections readers actually use while the templates are still in preparation.

## [2.65.5] - 2026-07-19

### Fixed
- **Near-empty brokerage pages and duplicate city pages are no longer offered to search engines as-is.** A brokerage profile with no description, no team, and no accreditations is now kept out of search results until it has real content, and every brokerage and city page now points search engines at a single clean address for itself. City pages still share their province's broker list for now, so this keeps sibling cities from being read as copies of each other while true city-by-city listings are built.

## [2.65.4] - 2026-07-19

### Fixed
- **The broker directory result count is now exact, and every licensed broker is listed.** The directory's total counted every professional on record, but the listing itself was quietly leaving some out, so the final page of results could come up short. The listing now matches the count exactly. Brokers whose individual profile has been removed still appear by name, since a name is public licensing record, but with no link to a profile page that no longer exists.

## [2.65.3] - 2026-07-19

### Changed
- **The Tools, Guides, Resources, and Insights hub pages now describe their contents to search engines.** Each of these index pages lists real content but previously handed search engines no machine-readable map of what it links to. They now carry structured data listing every item on the page, so the hubs are eligible to show as list-style results and their contents are easier to discover and quote.

### Fixed
- **Thin and duplicate pages are no longer offered to search engines.** The broker search page (which can generate endless filtered and paginated variants of the same list), the legal-templates page (whose templates are still in preparation), and the blog index while it has no posts yet are now kept out of search results, so search engines spend their attention on the real broker, location, and guide pages instead. The board-passer pages for each exam batch now also point search engines at a single clean address, so filtered and paginated views are not treated as separate pages.

## [2.65.2] - 2026-07-19

### Changed
- **The transfer tax calculator now says what it actually does, and search engines can read its answers.** The tool estimates the full cost of transferring a property title, not just the transfer tax line, so the page title and description now say "total cost to transfer land title" and spell out the pieces it adds up (capital gains tax, documentary stamp tax, the local transfer tax, registration, and notarial fees). The page also now ships the same structured data its sibling calculators carry, so the calculator and its FAQ answers are eligible to appear as rich results and be quoted by AI search.

## [2.65.1] - 2026-07-19

### Fixed
- **A newly published blog post now appears within about a minute instead of up to half an hour.** On the first publish of a post, the edge held onto the "not found" response longer than expected because of how the hosting layer caches pages between regions. Blog pages now refresh that cached copy on a short cycle, so a published post shows up at its URL, on the blog index, and on the Insights page within roughly a minute, on any hosting plan. The rest of the site is unaffected.

## [2.65.0] - 2026-07-18

### Added
- **The blog at `/insights/blog` is now backed by a content database.** Posts used to be files committed into the codebase, so publishing one meant a full site rebuild and redeploy. A post now goes live by saving it to the database and refreshing only the blog's own cache, in seconds, without rebuilding the roughly 60,000 property, location, and broker pages or touching how they are served. The two are kept completely separate: publishing a post can only ever refresh the blog index and that post's page, never anything else on the site.

## [2.64.1] - 2026-07-18

### Fixed
- **Page titles no longer show "REN.PH" twice.** Across the site, the browser tab and the search-result title read like "About REN.PH | REN.PH": each page added the site name, and the site-wide template added it again. Google drops a title it sees as doubled and falls back to the page's first heading instead, so the title nobody wrote was the one that showed. The brand is now added in exactly one place, and the title on social share cards matches the one in the tab.

## [2.64.0] - 2026-07-17

### Changed
- **Every step-by-step guide now lives in one place, at `/guides`.** The due diligence checklist, HOA rights guide, foreclosure guide, and condo turnover guide used to sit under `/resources`, alongside the document templates, which meant the site had two competing places to look for a walkthrough and neither held all of them. All four have moved to `/guides`, joining the title transfer and property valuation guides, and each now has a URL that says what it covers: the HOA guide is at `/guides/homeowners-association-rights-philippines` rather than `/resources/hoa-guide`. The old links still work and redirect to the new ones. `/resources` remains, now as what it always was underneath: the place to download templates.
- **Guides have their own menu.** The header, the footer, and the homepage now list guides separately from calculators, so a walkthrough is no longer filed under Tools. The four moved guides also read as one hub rather than four separately styled pages: each opens with a short answer to the question in its title, and carries the author's PRC license, its sources, and the date it was last checked.
- **The four moved guides are now in the sitemap.** They were previously absent, so search engines had to find them by following links. `/resources` and the legal templates page were missing too, and are listed as well.

### Fixed
- **The foreclosure guide no longer promises a clean title.** It said liens are cleared once the buyer consolidates ownership. Consolidation cancels the foreclosed mortgage, but real property tax liens run with the land and some annotations survive it, so the guide now says to verify the title rather than assume it is clear. Its redemption step also gave a flat 1 year, which is right for individual borrowers but not for corporations, which get a shorter window under the General Banking Law (RA 8791).
- **The HOA guide credits the right agency.** It named the HLURB as the implementer of RA 9904. DHSUD absorbed the HLURB, adjudication now sits with the Human Settlements Adjudication Commission, and the governing rules are the 2024 Revised IRR. This matters for anyone using the guide to work out where to bring a complaint.
- **The foreclosure guide describes judicial foreclosure correctly.** Its comparison card said a court foreclosure lets the borrower buy the property back even after the sale. That is backwards: a judicial foreclosure gives only an equity of redemption, exercisable before the court confirms the sale, with no right to redeem afterward unless the lender is a bank (RA 8791, Section 47). Extrajudicial foreclosure is the one that carries the year-long right to redeem after the sale, and the card beside it already said so. The two no longer contradict each other.
- **Each moved guide shows the same name in the browser tab, the page heading, and search results.** The page title and the structured data had been updated to the descriptive name, but the heading a reader saw still read the old short label, for example "Foreclosure Guide" instead of "How to Buy Foreclosed Property in the Philippines". The page now agrees with the link that sent the reader to it.
- **The main menu no longer crowds or clips at smaller laptop widths.** Adding guides as their own menu pushed the top navigation to eight items, enough to shove the Sign In button off the right edge between roughly 768 and 1280 pixels wide. Below 1280 pixels the menu now collapses into the same button used on phones, which already lists every destination.

## [2.63.0] - 2026-07-14

### Added
- **A monthly amortization calculator for Philippine home loans.** Bank calculators tell you the monthly payment and stop there. This one shows you where that payment actually goes: on a PHP 3 million loan at 7.5% over 20 years, the first payment of PHP 24,168 is PHP 18,750 of interest and only PHP 5,418 of principal, and it takes until month 130 before more of your payment goes to the loan than to the bank. You can enter either the loan amount or the property price and down payment, and the full year-by-year schedule is on the page and downloadable as a spreadsheet.
- **See what paying extra actually saves you.** The calculator prices each strategy against your own loan rather than offering generic advice: an extra PHP 5,000 a month, or one extra amortization every December out of your 13th-month pay. Each suggestion shows the exact interest saved and years cut, and applying it re-runs the entire page. The 13th-month figure is computed as the December lump it really is, not smoothed into a monthly average, because the timing changes the answer.
- **Simulate a rate repricing before your bank does one to you.** A Philippine bank housing loan locks your rate for a fixing period you choose, and when it ends the loan reprices to prevailing rates. The calculator shows what that does to your payment, and surfaces something no other calculator does: because the new payment is computed on the balance you still owe, paying extra BEFORE the fixed period ends lowers the repriced payment. On the example loan, a rate moving from 7.5% to 9.5% after five years lifts the payment from PHP 24,168 to PHP 27,224. Paying PHP 5,000 extra a month through those first five years brings the repriced payment down to PHP 23,437 instead, which is lower than the original payment, at exactly the same new rate.
- **Talk to a broker about the loan you just priced, including refinancing one you already have.** If the numbers raise a question, a PRC-licensed broker can call you within 24 hours, and the conversation starts from the exact scenario on your screen: the loan, the rate, the term, and the payment. The page asks what you are actually doing rather than assuming, because the three reasons to be here are different: financing a purchase, wanting a broker to look at the figures, or already holding the loan and facing a repricing. Existing borrowers are asked when their fixed rate ends, not when they intend to buy, and are never asked for a purchase budget they do not have.

## [2.62.2] - 2026-07-13

### Fixed
- **Saving a lead's status in the admin tool no longer makes you wait.** The Save button used to stay disabled until the whole page had been re-rendered on the server, so a one-field change felt slow. The save now confirms as soon as the change is written, and the page refreshes behind you. Two redundant cache writes per save were removed along the way.

## [2.62.1] - 2026-07-12

### Fixed
- **The Real Estate Math course now teaches the current Pag-IBIG rates.** The lesson comparing bank, Pag-IBIG, and in-house financing still described Pag-IBIG as "3 to 5.375% interest, maximum PHP 6 million loan". Both figures were superseded by the June 2026 rate cut: the ceiling is now PHP 10 million, and the rate is 3% under the socialized 4PH program or a promo 4.5% to 5.75% fixed for three years, for applications received until December 31, 2026. The lesson's worked example has been repriced, which reverses its own conclusion: at the old rate Pag-IBIG was the cheapest per month but the most expensive overall, while under the promo it is now the cheapest on both counts. The lesson explains why that is unusual, and adds the point the old copy was missing: the promo rate is only fixed for three years, so a thirty-year total computed at that rate is not a rate anyone is guaranteed.

## [2.62.0] - 2026-07-12

### Fixed
- **The Pag-IBIG calculator now uses the June 2026 promo rates and the PHP 10 million ceiling.** Pag-IBIG cut its three-year fixed rate from 6.25% to 4.5% for loans above the socialized housing ceiling up to PHP 4.9 million, and to 5.75% for loans from PHP 4.9 million up to a new PHP 10 million maximum, for applications received until December 31, 2026. The calculator was still working off the older schedule, so it quoted rates as high as 9.75% and capped loans at PHP 6 million. It now prices every loan at the rate that actually applies, raises the ceiling to PHP 10 million, and automatically picks the promo rate for borrowers who do not qualify for 4PH, who were previously shown the far more expensive standard rate. The promo is only offered on three-year fixing, so if you choose a longer fixed period the calculator now shows you exactly what that certainty is costing you: either a higher monthly payment, or, if you are working out how much you can borrow, a smaller loan. The amortization table, worked examples, and FAQ have all been repriced, and the figures are checked against Pag-IBIG's own published examples.
- **"How much can I borrow?" no longer overstates what you can afford.** Because the interest rate itself depends on how much you borrow, and the new promo rate steps up sharply at PHP 4.9 million, the calculator could settle on a loan priced at one rate but sized at another. Borrowers earning roughly PHP 71,000 to PHP 82,000 were shown a loan several hundred thousand pesos larger than they could carry, at a monthly payment worth about 40% of their income, on a page that states Pag-IBIG caps this at 35%. The calculator now always returns the largest loan you can genuinely afford at the rate that loan is actually priced at, and never quotes a payment above the 35% rule.

## [2.61.1] - 2026-07-11

### Changed
- **Admin and dashboard saves are faster across the board.** Publishing projects, reviewing verifications, editing your realty, listings, and profile, and managing accreditations no longer perform redundant cache-revalidation work on each action, and admin project/LTS tools now verify permissions locally instead of over the network. Saves complete and confirm noticeably quicker.

### Fixed
- **Withdrawing consent for a verified PRC ID now tells you if the badge could not be removed.** If the request to remove the "Verified Broker" badge failed, the withdrawal was still reported as successful, so you could be told your consent was withdrawn while the badge stayed live on your public profile. The withdrawal now confirms the badge was actually removed and asks you to retry if it was not.

## [2.61.0] - 2026-07-11

### Added
- **The tax calculators can now put you in touch with us.** The Capital Gains Tax, Estate Tax, Transfer Cost, and Pag-IBIG Housing Loan calculators previously had no way to get help beyond a link to the broker directory. Each now offers the options that make sense for why you are there: the Transfer Cost calculator offers help with the title transfer itself, the Estate Tax calculator offers help settling the estate and moving the title to the heirs, the Capital Gains Tax calculator offers to sell the property or handle the transfer, and the Pag-IBIG calculator offers help finding a property to buy. On the calculators that produce a figure, the offer appears directly under your result and carries that figure with it, so the conversation starts from the number you were actually looking at.
- **Help with transferring a title, as a distinct service.** People arrive at these pages years after a purchase that was never registered, or after inheriting property, and what they need is not a broker but someone to handle the BIR, the Treasurer's Office, and the Registry of Deeds. That is now something you can ask for directly, and it asks the questions that matter: what kind of transfer it is, what year the transaction happened, and where the property is. Choosing inheritance explains up front that the estate has to be settled before the title can move.
- **Selling is now a first-class option on zonal value pages.** Most people looking up what a property is worth are the owner, not a buyer. The barangay zonal pages now ask what brings you there and lead with selling, collecting the property type, area, street, asking price, and title status, with the street list drawn from that barangay's own zonal data. Buying remains available alongside it.

### Changed
- **Every enquiry now asks for your consent before we contact you.** All lead forms carry a required consent checkbox linking to the Privacy Policy, and we record the exact wording you agreed to and when, in line with the Data Privacy Act.

### Fixed
- **Enquiries about selling or transferring a title are no longer at risk of going unanswered.** Notifications were previously sent only for enquiries that scored highly enough on a model built around buyers, which measured budget and purchase timeline. A title-transfer enquiry has neither, so it could score as low-priority and be recorded without anyone being alerted. Enquiries about selling and about title transfers now always notify us, regardless of score.

## [2.60.0] - 2026-07-08

### Added
- **New Capital Gains Tax Calculator.** A calculator at `/tools/capital-gains-tax-calculator` computes Philippine capital gains tax for both real property and shares of stock. For real property it applies the flat 6% to the highest of the selling price, BIR zonal value, or tax-declaration FMV (and shows which of the three set the base), models the documentary stamp tax, local transfer tax, registration fee, and commission, and produces a seller net-proceeds ledger and a buyer total-cash-out ledger with standard, seller-pays-all, and buyer-pays-all presets. It includes a principal residence exemption wizard that computes the partial-utilization split, a classification gate that stops and explains when the property is an ordinary asset, and a late-payment penalty engine (25% surcharge plus split-rate interest from the 30-day deadline). A shares tab computes 15% on the net gain for unlisted shares and the CMEPA stock transaction tax for PSE-listed shares (0.1% for trades from July 1, 2025, 0.6% before). Real-property sales can look up the BIR zonal value per square meter from the barangay picker. The page includes two worked examples, a who-pays table, and a ten-question FAQ with structured data so search engines and AI assistants can cite it.

## [2.59.1] - 2026-07-08

### Fixed
- **The Estate Tax Calculator is now discoverable from the site navigation.** It now appears in the Tools dropdown in the header, the Tools column in the footer, and the homepage tools grid, alongside the other calculators. The Pag-IBIG Housing Loan Calculator, which had been missing from the footer, was added there too.

## [2.59.0] - 2026-07-07

### Added
- **New Estate Tax Calculator.** A calculator at `/tools/estate-tax-calculator` computes Philippine estate tax from the date of death: the flat 6% TRAIN rate for deaths on or after January 1, 2018, or the old graduated 5% to 20% rates for deaths from 1998 to 2017, each with the correct deductions for its era. It handles conjugal property (the surviving spouse's half share and a half-value family home), applies the 25% late surcharge and split-rate interest (20% per year up to 2017, then 12% from 2018), and shows a dated estate tax amnesty status with an eligible-or-excluded estimate under the pending HB 6614 extension. Real-property rows can look up the current BIR zonal value per square meter and link through to the zonal value page. The page includes two worked examples, a deductions-by-era table, an eight-question FAQ, and structured data so search engines and AI assistants can cite it.

## [2.58.0] - 2026-07-03

### Added
- **Frequently Asked Questions on the License to Sell checker.** The License to Sell verification page now includes an eight-question FAQ covering what a License to Sell is and who issues it, how to read the Active and Expired labels, how REN.PH's checker compares to verifying directly with DHSUD, which laws (PD 957 and BP 220) require an LTS, what to do when a project isn't found, and what to do if a developer cannot show a valid license. The FAQ is marked up so search engines and AI assistants can cite it.
- **A "data current through" note on the License to Sell checker.** The page now shows the issue date of the most recent License to Sell in the database, so visitors can see at a glance how current the DHSUD data is. It updates automatically whenever the data is refreshed.

### Changed
- **The License to Sell database statistics are clearer.** The "Linked to Projects" figure, which was always zero, has been replaced with a count of distinct developers, which better reflects the breadth of the database.

## [2.57.0] - 2026-06-30

### Added
- **New Privacy Notice for Profile Verification.** A dedicated page at `/privacy/verification` explains, in plain language, how a broker's PRC ID is handled when they verify their identity to claim a profile: that the ID photo is self-redacted before upload, stored privately, reviewed by a person, and permanently deleted within 7 days; that the full license number is never stored (only a one-way hash and the last 4 digits are kept); the lawful basis; and the broker's rights under RA 10173. The notice is linked from the verification consent step and from the main Privacy Policy.
- **Clear, single-purpose consent for ID verification.** The ID-upload step now asks for one dedicated consent, separate from the Terms of Service, with a short "what we do with it / how long we keep it / your rights" notice shown right where you upload. REN.PH records which version of the notice you agreed to and when, as proof of consent, and keeps that record even after your ID image is deleted.
- **Withdraw your verification consent anytime.** A verified broker can withdraw consent from their dashboard. This deletes any ID image still on file, removes the Verified Broker badge, and is logged. You keep your profile; only the verified status is removed.

### Changed
- **ID images from abandoned verifications are cleaned up on a schedule.** Submissions that are uploaded but never reviewed are now automatically expired and their images cleared, in addition to the existing guarantee that every uploaded ID is deleted within 7 days.

## [2.56.0] - 2026-06-28

### Changed
- **Broker profiles no longer show the full PRC license number.** A broker's PRC registration number is no longer published on the profile page or in the page's underlying data. Licensure is still clearly shown through the "PRC Licensed" badge and the link to the official PRC board-exam results, so visitors can still confirm a broker is licensed without the full number being exposed.
- **Phone and email are now private by default on broker profiles.** Contact details are hidden unless the broker chooses to show them. Each broker can turn their phone and email on individually from their profile editor, next to a clear note that the field will be visible to anyone who views the profile. Existing profiles start hidden until the broker opts in.

## [2.55.0] - 2026-06-28

### Added
- **Unclaimed broker profiles now have a clear "why claim this profile?" panel.** It sits high on the page, under the broker's name, and lays out what claiming unlocks: becoming owner-verified, controlling the bio and contact details, receiving buyer inquiries, and early access to free property listings. Claiming is free and only confirms the broker's PRC license number.

### Changed
- **Broker profile pages now lead with the verified facts.** The page is ordered so the licensure verification, summary, and board-exam details come first, with the claim prompt presented as a clearly secondary panel. This keeps the factual part of the page clean for search engines and AI assistants that cite it, while the claim prompt still appears prominently for the broker.
- **The broker profile look is calmer and more consistent.** Highlight and seniority labels that used to be yellow, blue, or purple are now neutral grey, leaving green as the single accent color reserved for verified-source and licensed signals.
- **Unclaimed profiles no longer show a view count.** A low "views" number was unhelpful on pages the broker hasn't claimed yet; claimed brokers still see their view count.

## [2.54.0] - 2026-06-27

### Changed
- **Zonal value location pages are now backed by a precomputed stats cache.** The per-city and per-province summary figures (averages, medians, min/max) used to be recalculated from the full zonal dataset on every page load and every build. They are now computed once per data refresh and stored, so the pages serve the same numbers with far less database work. No change to the values shown.

## [2.53.2] - 2026-06-27

### Fixed
- **The broker directory no longer gets stuck showing "No brokers found" after a database hiccup.** A brief database outage could cause the main directory listing to cache an empty result and keep serving an empty directory for up to a day, even after the database had fully recovered. The listing now refuses to cache an empty or failed result, so it returns to normal as soon as the database is back.

## [2.53.1] - 2026-06-24

### Changed
- **The privacy policy is clearer about what an erasure removes.** The Erasure (RA 10173 deletion) description now spells out what gets deleted: your profile page and any account details, contact information, or computed fields we hold. It also states plainly that erasure is not reversible, and adds a summary noting that neither a takedown nor an erasure can remove your name from the official PRC passer roster.

## [2.53.0] - 2026-06-22

### Added
- **Claimed brokers can now remove their own public profile page.** A new Privacy & Visibility control on the dashboard lets a broker who has claimed their profile take down their public page themselves, without contacting support. Removing the page redirects visitors to the broker's licensure exam cohort roster; the broker's name stays on that published PRC passer roster, which is an official public record. The action is reversible, so a broker can restore their page anytime.
- **The privacy policy now spells out exactly how to remove a profile.** The "Your Rights" section distinguishes a takedown (profile page removed, name retained on the official roster) from an erasure (full deletion under RA 10173), and gives a direct path for each: claimed brokers can take their page down themselves from the dashboard, and anyone else can request removal by email.
- **Unclaimed broker profiles now show why claiming is worth it.** The "Claim This Profile" prompt notes that claiming unlocks early access to property listings, launching soon.

## [2.52.0] - 2026-06-18

### Fixed
- **About 113 barangays that were stuck on a "valuation being updated" notice now show their real current values.** When BIR spelled a barangay slightly differently from its official name (Genitligan vs Ginitligan, Dumuclay vs Domoclay, Quinyangan Tunga vs Quinayangan Tonga), the page failed to match the official register and was left as an empty placeholder with no values, even when BIR had a current 2022-2024 schedule for it. These barangays are now matched to their official record by a spelling-and-sound comparison and show their real schedule. The match is tightly guarded: it only fires when exactly one official barangay of that same town is a clear spelling match, never for numbered barangays or for north/south-type pairs, and never for lines that list several barangays together, so a barangay is never attached to the wrong record.
- **The "valuation being updated" notice no longer makes a promise the BIR may not keep.** The notice on suppressed pages claimed "The BIR has issued a more recent Department Order … this page will show the current values once the latest schedule is published." That was misleading: some of these places are no longer official barangays at all, and under RA 12001 (the Real Property Valuation and Assessment Reform Act of 2024) the BIR is phasing out zonal values entirely, so a newer schedule may never come. The notice now honestly states that the only valuation on file is too old to rely on and points people to the BIR Revenue District Office or their local assessor instead.

## [2.51.0] - 2026-06-18

### Fixed
- **Hundreds of barangays grouped onto one shared BIR line now each get their own current valuation page.** BIR often values several barangays of a town on a single line, listing them together separated by commas, slashes, or the word "and" ("Cabaritan Sur, Cabaritan Norte, Dal-Lipaoen"; "Centro Norte, Centro Poblacion and Centro Sur"). Previously only the first name on the line received the schedule and the rest were left on an old page or had no page at all. Each grouped line is now split so every named barangay gets the shared schedule, as long as each name matches a distinct real barangay of that same town, which both retires the leftover grouped placeholder pages and moves the stranded barangays onto their current values. This adds about 740 barangay pages across the country (for example all 20 barangays in Labason's poblacion schedule, and the Centro barangays of Culasi). Each split is checked so a line is only shared across barangays that genuinely belong to the same town, and no page is moved to an older valuation than it already shows.

## [2.50.0] - 2026-06-17

### Fixed
- **Three abolished City of Manila barangays no longer have live zonal value pages.** The City of Manila dissolved several numbered barangays into roads and flyovers (BIR footnotes them "Abolished barangay per Manila Barangay Bureau certification"), but BIR's files kept printing their old data, so they stayed online: barangay 40 in Zone 3 (which sits between the still-existing 39 and 41) was serving a 2011 schedule with Marcos Road at ₱26,250/sqm, alongside the abolished 113 (Zone 9) and 854 (Zone 93). Because the official PSGC register lists every real Manila barangay, any Manila barangay that does not match it is one the city abolished, so these pages are now retired. Real barangays are unaffected, and a page is only retired when its number is confirmed absent from the official Manila roster.
- **Barangay pages whose effectivity date was written as a plain number-dash date (for example "9-29-98") no longer serve a decades-old valuation.** The site hides any value older than 2005 behind a "valuation being updated" notice, but the date reader did not recognise the all-numeric month-day-year format some older orders use, so those pages slipped through and published a 1990s figure as if current (general-santos/uhaw was serving 1998 values). The reader now understands that format, so these pages are correctly suppressed until a newer schedule is found.

## [2.49.1] - 2026-06-16

### Fixed
- **Changing whether a broker profile is listed, from the admin console, saves faster.**

## [2.49.0] - 2026-06-09

### Fixed
- **Eighteen barangays move to their current valuation after a spelling, abbreviation, or numbering drifted between Department Orders.** When a newer BIR order listed a barangay under a slightly different label from its official name, the new figures attached to that variant while the page kept serving an older order, sometimes from the early 2000s or 1990s. Each variant is now folded back onto the official barangay so the newer values win, with the old label redirecting to the correct page: the five Calauag, Quezon poblacion barangays where the order used Spanish numbers ("Uno"…"Cingco" → Barangay I…V, 2019); Baguio's "P. Burgos" → Padre Burgos (2023); Ramon, Isabela's "Gen. Aguinaldo" → General Aguinaldo and Iba, Zambales' "Zone III" → Zone 3 (Poblacion); and spelling variants in Lupi ("Bangangan" → Bagangan Sr., 2024), Cauayan City ("Bacolod" → Baculod), Delfin Albano ("Caloocan" → Calaocan), Besao ("Soquib" → Suquib), Bocaue ("Biang 2nd" → Biñang 2nd), Lopez Jaena ("Malatuhan Bajo" → Molatuhan Bajo), Malabang ("Tubuk" → Tuboc), Ipil ("Labe" → Labi), and Polanco ("Lapyanbaja" → Lapayanbaja). Each fold is confirmed one-to-one against the official PSGC register, with no same-town barangay of the variant name, before merging, so nothing is lost.

## [2.48.0] - 2026-06-09

### Fixed
- **Seventeen towns no longer show a stale 1990s-2000s "All barangays of …" page next to their current barangay-by-barangay values.** BIR's oldest Department Orders valued a whole town on a single blanket line ("All barangays of Balbalan", 1994), and later comprehensive Orders (Kalinga and Apayao's 2020 schedule, Malaybalay's 2022) replaced it with one page per barangay. The old blanket line had been kept as its own page, attached to the town itself, serving 1990s values beside the current ones. These blanket pages are now retired, but only where the town's individual barangays are at least 90% covered by a newer schedule, so nothing is lost: 13 Kalinga/Apayao towns (Balbalan, Tabuk City, Conner, Flora, Kabugao, Lubuagan, Pasil, Pinukpuk, Pudtol, Rizal, Santa Marcela, Tanudan, Tinglayan plus Calanasan), Malaybalay City, Surigao City and Pura, Tarlac. Towns whose newer schedule is still incomplete (Gattaran and Gonzaga in Cagayan) keep their blanket page for now rather than risk dropping coverage.

## [2.47.0] - 2026-06-09

### Fixed
- **Four barangays no longer show a duplicate 1990s-2000s zonal value page beside their current one.** When an old BIR Department Order printed a barangay with a local number in front of its name (for example "017: BEPZ" in Mariveles, Bataan), that numbered label became its own page that never got retired, so it sat next to the clean, up-to-date page for the same barangay. The stale numbered pages are now retired and redirected to the current page: Mariveles "017: BEPZ" (1996) to BEPZ (2014), Vintar "17, P.F. Alviar" and "30, Sto. Tomas" (2017) to their 2023 pages, and San Fabian "011 - Gomot" (2006) to Gomot (2023). A page is only retired when the number-stripped name exactly matches a same-town page with a strictly newer schedule, so nothing is lost.

## [2.46.0] - 2026-06-08

### Fixed
- **San Fernando, Mexico and Masantol in Pampanga no longer show duplicate or 1990-era zonal value pages.** The City of San Fernando BIR file still contains a 1990 schedule (Department Order 61-90) alongside its 2017 and 2024 updates, and the parser had kept the 1990 entries as their own pages ("Poblacion 001", "Pulungbulo 021") next to the current ones. Three more pages were near-duplicates from alternate or older spellings: Mexico's "Cauyan" (a 2002 misspelling of Cawayan), Masantol's "Niqui" (the historical spelling of Nigui), and a second "Pulongbulo" spelling in San Fernando. Each stale or duplicate page is now retired and redirected to the correct current barangay, and where the newer data sat on the alternate spelling (Nigui and Pulung Bulu) the current page is upgraded from 2017 to the 2024 schedule.

## [2.45.0] - 2026-06-08

### Fixed
- **Davao City and ~40 other places no longer show outdated zonal values next to the current ones.** When BIR lists several barangays together on one line (for example "Alambre, Atan-awe, Tungkalan, Tiboloy, Tagluno, Camansi and Kilate"), that line becomes a single combined page. Over the years BIR reprints the same group with small wording changes (extra barangays added, "&" written as "and", spacing), so each Department Order produced a slightly different page and the older ones never got retired. Davao City was showing three such stale pages (from 2002 and 2017) alongside the current 2021 schedule, with values as low as 100 pesos per square metre next to the real 800. The current page is now kept and the older duplicates are retired and redirected to it, but only when the newer page provably lists every barangay the old one did (so nothing is lost). Eleven such duplicate pages are removed across the country; partial-overlap cases are left in place for manual review rather than guessed at.

## [2.44.0] - 2026-06-08

### Added
- **A public Data Updates page now records how REN.PH keeps its zonal value and directory data current.** Available at /changelog (also reachable as /data-updates), it is a plain-language, newest-first log of data corrections, regroundings against the official PSGC register, new coverage, freshness updates, and methodology changes, grouped by category. Routine engineering work is deliberately left out so the page reflects changes to the data itself. City and barangay zonal value pages now also carry a "Data last verified" line linking to it, and the page cross-links with the data integrity and provenance protocol.

## [2.43.0] - 2026-06-08

### Changed
- **The "Popular Locations" list on the zonal value page now shows the cities people actually look up, with accurate values.** It previously claimed to rank cities by residential value but quietly only counted barangays that BIR publishes as a single blanket figure. Big cities like Makati, Taguig and Cebu publish street-by-street schedules instead, so they were left out entirely and the list filled up with small towns topping out around 10,000 pesos per square metre. It is now a curated set of 16 high-demand cities (eight Metro Manila business districts plus one major city per region: Cebu, Davao, Iloilo, Angeles, Santa Rosa, Legazpi, General Santos and Baguio), each showing a real average that blends the barangay figure with its street values.

## [2.42.0] - 2026-06-08

### Added
- **City zonal value pages now explain which BIR Revenue District Office covers each area, in plain text.** Cities split across several district offices (Quezon City spans four, Manila six, Makati four) previously showed that split only as section headings above the barangay list, which search engines and AI assistants could not read as a fact. Each multi-office city now carries a short "Which RDO covers your property?" passage naming every district office, how many barangays it covers, and a few example barangays; single-office cities get a one-line version. The wording is based on the Department Order that set each barangay's values, not a claim about where you legally file a transaction.
- **Each barangay page now states its BIR district office as a plain sentence.** The office was previously shown only in the page heading; it now also appears in the barangay summary text (for example, "These zonal values are published by BIR RDO 28 (Novaliches), based on the BIR Department Order covering Kaligayahan."). Barangays with no district office in the data omit the sentence rather than guessing one.

### Fixed
- **The page no longer says BIR zonal values expire on July 5, 2026.** Under RA 12001 (RPVARA) zonal values stay in force until each LGU's new Schedule of Market Values is approved (Sec. 31); where none exists yet, the BIR keeps using the existing zonal value or the transaction price, whichever is higher (Sec. 29). The only thing that ends on July 5, 2026 is the real property tax amnesty on penalties, surcharges, and interest (Sec. 30). The footer now states this and links to the full text of the law.
- **The "highest residential" figure no longer calls a condominium a street.** When the top residential value in a city belongs to a condominium (a value per square metre of unit floor area, not land), the page used to label it the "highest-valued residential street", comparing it like a land value. It now reads "highest residential zonal value ... (condominium)" and marks the condominium on the stat card, so a building is no longer presented as a street.
- **Social share previews on zonal value pages now use the page's own title, description, and image.** City and province zonal pages were falling back to the generic site-wide preview text and card on Twitter/X, and were dropping the preview image entirely. Each page now carries its own matching Open Graph and Twitter preview.

## [2.41.0] - 2026-06-08

### Fixed
- **Several real towns that showed a "City not found" page now resolve, and dead road-label pages are removed.** Some Department Orders file a town under the province it belonged to before a provincial split, or under its older name, so the matcher could not place it and the page showed "City not found" even though it held real valuations. Ten such towns are now recognised and show their data on the correct page: Laak (filed as "San Vicente" under Davao del Norte, 42 barangays), Maitum (under South Cotabato, now Sarangani, 22), Talitay (Maguindanao del Norte, 9), Sagay in Camiguin (filed under Misamis Oriental, 9), Sorsogon City, San Carlos City, Enrique Villanueva in Siquijor, San Lorenzo in Guimaras, Datu Odin Sinsuat (formerly Dinaig) and Cotabato City. Separately, 18 pages whose "name" was actually a fragment of order text rather than a place ("Hi-Way Toledo", "Both sides of the national...", "...Municipalities, Surigao", and similar) are removed so they no longer appear as empty city pages or in the sitemap.

## [2.40.0] - 2026-06-07

### Fixed
- **Two Isabela barangays now show their 2023 valuation instead of a 2002 one.** A 2023 Department Order for the Isabela district typed a semicolon instead of a colon after the "Barangay" label on two headings ("Barangay; San Patricio" in Delfin Albano and "Barangay; Sinamar Sur" in San Mateo). The parser only recognised the colon form, so it skipped both headings and those barangays kept serving their 2002 values. The header reader now accepts a semicolon too, and both barangays move to their 2023 schedule.
- **Eight barangays move to their current valuation after a spelling drifted between orders.** When a newer Department Order spelled a barangay slightly differently from its official name (for example "Barongobong" for Barangobong in Luna, or "Barera Jr." for Barrera Jr. in Lupi), the new figures attached to the variant spelling while the page kept serving an older order. Eight such barangays are now folded back onto their official name so the newer values win, with the variant spelling redirecting to the correct page: Luna/Barangobong (2019), Lupi/Barrera Jr. (2024), Milaor/Borongborongan (2024), Nabas/Tagororoc (2021), Salug/Tambalang (2019), Ipil/Domandan (2019), Roseller Lim/Silingan (2019), and Pagalungan/Linandangan (2022). A safety check confirms each is a genuine spelling of the same barangay, not two distinct places, before merging.

## [2.39.1] - 2026-06-07

### Fixed
- **Saving changes to an enquiry in the admin console is faster.**

## [2.39.0] - 2026-06-07

### Fixed
- **Barangays that BIR numbers in its own local sequence now show their current valuation.** A few cities number their outer barangays in an internal BIR sequence that is not the usual "Barangay 1, 2, 3" numbering, and only spell out the name in newer orders (for example "54 - Consolacion" in Cagayan de Oro). Older orders wrote just the number ("54"), which matched no barangay and left a stale 1997 page sitting alongside Consolacion's own current 2023 page. When a newer order in the same city spells out what a number means, the bare-number page is now folded into the named barangay so the current values win. In Cagayan de Oro this retires six stale 1997/2005 pages (numbers 54 to 59) into Consolacion, Puntod, Macabalan, Bonbon, Bayabas and Kauswagan. A safety check refuses to fold when a number is ambiguous or is actually a real numbered barangay, so nothing is merged onto the wrong place.

## [2.38.0] - 2026-06-07

### Fixed
- **Broker search now finds people whose stored name includes a middle name or initial.** Searching "Gentry Viray" used to miss a broker saved as "Gentry D Viray" because the search looked for the whole phrase as one continuous run of text, and the middle initial broke it. Each word you type is now matched on its own, so every word just has to appear somewhere in the name or headline. This also tolerates extra middle names and first/last names typed in a different order. A search made up only of punctuation or wildcard characters now returns no results instead of the entire directory.

## [2.37.0] - 2026-06-06

### Fixed
- **Numbered barangays written with leading zeros now show their current valuation.** Some cities number their barangays (Barangay 1, Barangay 2, and so on) and older Department Orders write them zero-padded ("001", "026", or "Barangay 018-A"). The matcher kept the leading zeros, so "001" never lined up with "Barangay 1" and those barangays stayed on pages that could not be found or grounded. Worse, in Gingoog City the newer 2020 order also used the padded form, so the city was stuck serving 2002 values while the 2020 schedule sat unmatched. Leading zeros are now ignored when matching, so both the old and new padded forms resolve to the right barangay and the newest order wins. Gingoog's 26 numbered barangays move from 2002 to 2020, and the duplicate stale pages they had are removed. A safety check still requires the barangay to actually exist, so a number with no matching barangay is left alone rather than forced onto the wrong page.

## [2.36.0] - 2026-06-06

### Fixed
- **Barangays that shared one valuation line with their neighbours now all show the current figures.** Some Department Orders list several barangays together on a single heading separated by slashes (for example "Aguioas / Bimmotobot / Mamat-ing / San Antonio" in Naguilian, La Union, from a 2019 order) because the same schedule applies to all of them. The parser only read the first name, so just one barangay got the new values while the rest kept serving a decades-old order or had no page at all. The schedule is now applied to every barangay on the line, but only when each name is confirmed to be a distinct real barangay in that town, so this rescues genuine shared lists without splitting a single barangay that happens to be spelled two ways. In Naguilian this moves most of the municipality from a 2002 order to the 2019 one.

## [2.35.0] - 2026-06-06

### Fixed
- **Manila barangays that showed decades-old valuations now show the current ones.** Older Department Orders wrote a Manila barangay heading as two separate cells (for example "Barangay: 838" next to "Zone: 91"), and the parser only read the number, which it could not match to a real barangay. So the barangay's own newer revision (2017 or 2019) lived on a separate page while the old page kept serving 2004 or even 1993 prices. Sixteen Manila barangays (including 307, 308, 838, 873 and others) now merge onto a single current page. The old numbered URLs that duplicated them are retired.
- **Barili, Cebu now shows its 2020 valuation instead of 1997.** Barili's barangays were written with a "FOR ZONE/BARANGAY:" heading the parser did not recognise, so its entire December 2020 schedule was dropped and all 43 barangays kept serving a 1997 Department Order, 23 years stale. The heading is now read correctly and every Barili barangay shows the December 3, 2020 values.
- **Placeholder pages named after a property type, not a place, are removed.** A few pages were named things like "Condominium/Townhouse" (Manila, 1993) or "Subdivisions" (Binangonan, 2004): these are not real barangays but leftover section headings a Department Order used to group a city-wide list, which the pipeline had minted as standalone pages serving decades-old prices. Such a page is now removed when its name is built only from generic property words and it is materially out of date. Real barangays, recent listings, catch-all "all other barangays" entries, and any subdivision with a genuine place name are kept untouched.

## [2.34.0] - 2026-06-05

### Fixed
- **Old "subdivision" pages that duplicated condo listings already shown under real barangays are now removed.** Some older Department Orders grouped a block of properties under a heading that is not an actual barangay (for example Mandaluyong's "Wack-Wack Subdivision", a 2014 master-list of 93 condominiums and townhouses). Newer orders moved each of those properties to its real barangay (Barangka Drive, Wack-Wack–Greenhills East, and others), leaving the old heading as a stale duplicate page showing years-old prices. The pipeline now detects such a page when the overwhelming majority of its streets are already served, more recently, under real grounded barangays, and removes the duplicate so searches land on the current per-barangay valuation. A safety check only removes a page when its distinctive streets are provably served fresher elsewhere; numbered barangays, pages with their own unique data, and generic "all lots" listings are kept untouched.

## [2.33.0] - 2026-06-05

### Fixed
- **Barangay pages now describe their headline residential figure as an average across streets, not as an official per-barangay BIR value.** BIR publishes zonal values per street, never per barangay. For most barangays the summary number is the average across that barangay's classified streets, which can sit well above the typical street (a few high-value streets pull the average up). The page now reads "The average residential zonal value across classified streets is ₱X/sqm (median ₱Y/sqm)," labels the value tiles "Avg.," and adds a short note, so the figure is not mistaken for a single official BIR barangay rate. The rare barangays where BIR does publish a barangay-wide rate keep the exact "BIR barangay-wide" wording. No valuations changed.
- **Street names now extract cleanly for AI assistants and crawlers.** A street's name sat directly beside its "New" badge and footnote markers with only a visual gap, so text-only readers saw run-together strings like "Bayani RoadNew\*\*\*\*\*". The name is now separated from the decorative markers, so a street reads as "Bayani Road" with its badges as distinct text.
- **Barangay pages carry fuller structured data and social-share tags.** The PSGC code, BIR Department Order, issuing Revenue District Office, and page-verification date are now included in the page's machine-readable structured data (previously visible on-page only), and Twitter/X share cards use each page's own title and description instead of a generic sitewide one. Vicinity cards now say "no residential value" instead of a bare dash where a street has no residential classification.

## [2.32.0] - 2026-06-05

### Fixed
- **Old "combined" zonal pages that lumped several barangays onto one line are now removed when each barangay already has its own up-to-date page.** Some older Department Orders listed a group of barangays together on a single price line (for example "San Roque / Lower Mainit / Tamban / Upper Biangan"). Newer orders split those into separate per-barangay schedules that the site already shows, leaving the old combined entry as a stale duplicate. The pipeline now detects a combined page whose every named barangay already exists as its own newer page and drops the duplicate, so searches land on the current per-barangay valuation instead of a decades-old combined one. A safety gate only removes a combined page when every part of it is provably served fresher elsewhere; combined pages with any part not yet covered are kept untouched.

## [2.31.2] - 2026-06-05

### Fixed
- **Multi-barangay "Barangays:" list headings no longer knock town-center pages back to an old valuation.** The v2.31.0 plural-heading fix also matched BIR's other use of the plural word "Barangays:", which heads a shared list of many barangays at once (for example "Barangays: Alameda, Amorogtong, Anilawan, ..." or "Barangays: 1 to 6 (Poblacion)"). The parser was folding the whole list into one combined entry that absorbed the section's current values, leaving the real barangay (such as the Igbaras, Panay, Gandara and Villareal town centers) showing an older Department Order. Plural headings that name a single barangay still read the current order (the San Isidro, Isabela case from v2.31.0 is unchanged); list and number-range headings now correctly leave each named barangay on its own current schedule. The valuations themselves are unchanged.

## [2.31.1] - 2026-06-04

### Fixed
- **Barangay zonal value pages no longer signal to search engines and AI that they are years out of date.** Each page's "last modified" date in the sitemap, plus a visible "Effective:" line, were both set to the BIR Department Order date, which is several years old for most barangays (81% predate 2024). Crawlers and AI assistants read those as the page's own age, so a current 2026 page could be shown as a 2022 (or older) document. The sitemap now reports the actual page refresh date, the page adds a clear "Data verified as of" line, and the BIR order date is relabeled "BIR schedule effectivity" so it is not mistaken for the page date. The underlying valuations are unchanged.

## [2.31.0] - 2026-06-04

### Fixed
- **Barangays listed under a plural "Barangays:" heading now show their current valuation.** Some BIR tax schedules label a single barangay with the plural word "Barangays:" instead of "Barangay:" (for example Gud, Nagbukel, Patanad and Rizal West in San Isidro, Isabela). The parser recognized only the singular form, so those barangays kept falling back to an older Department Order. They now read the current order. About 1,175 barangay headers across roughly 50 tax districts use this plural form.
- **The Cebu City "Kamputhan" page now redirects to "Camputhaw".** Kamputhan is BIR's older spelling of the barangay the PSGC lists as Camputhaw, whose current 2023 valuation already has its own page. The old-spelling page, which carried a stale valuation, now permanently redirects to the current one.

## [2.30.2] - 2026-06-04

### Changed
- **Outdated (pre-2005) barangay valuations are no longer shown.** An audit found that every barangay still showing a pre-2005 BIR Department Order (294 pages) actually has a newer 2018-2024 order on file that our parser had failed to read, so the old figure was wrong, not a genuine current value. These pages (and the few whole-city pages in the same state, including Baguio City) now show a short "valuation being updated" notice instead of the stale numbers, and are removed from search indexing. They will automatically display the current values as the newer orders are parsed in. Serving a 20-year-old number as a tax reference is worse than serving none.

## [2.30.1] - 2026-06-04

### Fixed
- **Cebu City barangay pages now show every zone instead of just one.** On the 2023 tax schedule, hillside and coastal barangays like Agsungot and Malubog list the same area (for example "All Areas" or a named street) at several locations: along the barangay road, interior, and watershed, each with its own price. The page was collapsing those into a single row and showing only the first price, so the interior and watershed values disappeared. They are now all shown. This affected barangays across about 48 cities whose newest tax order uses this newer sheet layout.
- **Footnote markers are back on those pages.** The same Cebu-style sheets mark new entries with a small asterisk and a "New" note at the bottom. The short "New" note was being skipped, so the asterisks had nothing to explain them. The markers and their legend now render again.
- **Two Cebu City barangays show the correct, newer effective date.** Babag and Suba (Poblacion) are covered by both the Cebu City North and South tax orders in the same year; the page was occasionally labeling them with the older order's date. They now show the later 2024 effective date.

## [2.30.0] - 2026-06-04

### Fixed
- **Renamed and merged barangays no longer leave a stale duplicate page.** When BIR renames a barangay, or merges one into another, it prints the current name first and parenthesizes the old one in the header (for example "Marangas (Formerly Poblacion)" in Bataraza, "Salvacion (Including Poblacion)" in Busuanga). The old name's page was surviving as a separate listing carrying a 1990s valuation while the real barangay was served on its current tax order. These old-name pages now fold into the current barangay and permanently redirect to it. 40 such renames nationwide, from Bataraza and Busuanga in Palawan to a large cluster of Iloilo City barangays.
- **Old town-center "Poblacion" pages removed where the poblacion was split into numbered barangays.** In towns that long ago split their single Poblacion into Barangay 1, 2, 3 and so on (for example Calamba, Santa Rosa, Pila, Tanza), an old standalone "Poblacion" page lingered with a 1990s-2000s valuation while the numbered barangays are served on a current tax order. 73 of these superseded aggregate pages were removed; the current numbered-barangay pages are unaffected.

## [2.29.0] - 2026-06-04

### Fixed
- **Renamed barangays now show their current tax order instead of an old one.** When BIR renames a barangay it prints the new name first and brackets the old one in the header (for example "Magsaysay [Formerly Magsaysay (Iloilo City)]", "Quezon [Formerly Quezon (Arevalo)]"). The bracketed form was not being recognized, so the new tax order's values landed on a hidden duplicate while the real barangay page kept showing a decades-old order. These now resolve to the real barangay on its latest tax order. Affects nine barangays, mostly in Iloilo City (Magsaysay, Quezon, Lopez Jaena Norte and Sur, and others), which jumped from 1998 values to 2021.
- **Duplicate "ghost city" pages are gone.** A city whose tax order header was just the bare province-style name (for example "BATANGAS") sometimes produced a second, stale copy of the whole city alongside the real one, serving 1990s values under a duplicate URL. Three of these (Batangas, Cavite, and Cebu cities) are now collapsed into the real city page, and the old duplicate URL permanently redirects there.
- **More misspelled-twin barangays merged.** Extends the v2.28.0 spelling-twin fix to sound-alike spellings that differ by more than a couple of letters (for example Pakil "Casimsim" to Casinsin, Liliw "Bungkal" to Bongkol, Santa Rosa "Pook" to Pooc). 46 additional misspelled barangays nationwide now merge into the correctly-spelled page and redirect instead of serving a separate stale price.
- **Stale "various barangays" pages removed.** Some municipalities had an old catch-all "Various" page carrying a single 1990s blanket valuation while every real barangay in that town is now served on a current tax order. 29 of these non-specific aggregate pages (mostly 1995-era, across Cagayan province) were removed; the real barangay pages are unaffected.

## [2.28.0] - 2026-06-03

### Fixed
- **Misspelled duplicate barangays no longer serve stale prices alongside the real page.** When a BIR tax order printed a barangay's name with a slightly different spelling than the official PSGC name (Santa Cruz "Cogong" vs Oogong, Magdalena "Bukal" vs Bucal), the misspelled version became its own page carrying an old tax order while the correctly-spelled barangay was served fresh. These spelling twins are now merged into the real grounded barangay on its current tax order, and the old misspelled URL permanently redirects to the correct page instead of disappearing. About 206 such twins nationwide were folded; 91 of them were previously being deleted outright and are now preserved under the correct barangay instead.

## [2.27.0] - 2026-06-03

### Fixed
- **Barangays that BIR has declared "no zonal value" no longer show stale prices.** When the latest BIR tax order footnotes out an entire barangay because the land is government-owned, inside a forest or watershed reserve, or covered by an ancestral-domain title, the page now says "No zonal value" and explains why, instead of falling back to an old tax order's per-square-meter prices. (Example: Bagong Silang in Los Baños, Laguna, which sits within the Makiling Forest Reserve, previously showed 2002 values although the 2017 tax order excluded it.)

## [2.26.0] - 2026-06-02

### Changed
- **Zonal value footnotes now use a BIR-style legend.** Footnote markers (the asterisks BIR puts beside a street or vicinity) stay inline as small superscripts, and each footnote is explained once in a "Footnotes" section below the barangay's table, instead of repeating the full note on every row. This also surfaces footnotes that sit on the vicinity text (e.g. San Juan streets that previously showed bare unexplained asterisks). The "New / APD / Verified" badges are unchanged.

## [2.25.1] - 2026-06-02

### Fixed
- **Pasay Barangay 111 no longer serves stale 1996 values.** A parser bug treated the barangay number "111" (three identical digits) as decorative dot-leader padding and dropped it, so the 2023 tax order data was misfiled under an unnamed zone and Barangay 111 fell back to its 1996 values. It now resolves to the current 2023 tax order like its neighbours. (Same "Barangay N Zone Z" family as the v2.24.3 single-digit fix, which only covered numbers 1 through 9.)
- **San Juan "Once" no longer serves a stale 2004 duplicate.** The barangay was being listed twice: a fresh 2023 page under its Filipino spelling "Onse" and a stale 2004 page under the older Spanish spelling "Once". The two are now merged into the single grounded "Onse" page on the current 2023 tax order.

## [2.25.0] - 2026-06-02

### Added
- **Zonal value pages now show the Bureau of Internal Revenue footnote behind each street.** Streets carry small provenance badges: "New" (newly identified in this tax order), "APD" (Area for Priority Development), "Verified" (identified during the BIR ocular inspection), plus the footnote text itself. Previously these annotations were read by the parser and then thrown away, so a value appeared with no explanation. Roughly 26,800 streets nationwide now carry a footnote, about 21,000 of them flagged as newly identified.

### Fixed
- **Streets the BIR marked as deleted or no longer existing are now handled correctly.** Whole streets/roads marked "for deletion" or "no longer existing" are dropped (they were being shown with stale values), while agricultural class delistings ("A7 no longer exists in this barangay") keep the street and flag it, so no street data is lost.
- **Single-digit barangays now resolve to their real pages nationwide, not just Pasay.** The same "Barangay N Zone Z" parser fix that corrected Pasay (v2.24.3) re-homes single-digit barangays in Lucban, San Pablo, Sta. Magdalena, Paoay and others to their correct barangay pages with current values.
- **Lucban Poblacion no longer serves stale 2002 values.** Its streets are now served under the correct numbered barangays (Barangay 1 through 9) on the 2023 tax order; the leftover 2002 duplicate page was removed.
- **Value cells with a trailing footnote marker are no longer dropped.** A value written as "2500*" in the source now reads as 2500 instead of being discarded.

### Changed
- **About 97 stale duplicate barangay pages were removed.** These were ungrounded catch-all labels (aggregate "all interior barangay" rows and superseded Poblacion/Centro entries) whose streets are already served fresher under the correct grounded barangays. No live street values were lost.

### Internal notes
- **Footnote resolver rewrite.** The old resolver was effectively inert (94 of 955,341 footnotes resolved nationwide): it matched footnote definitions single-pass forward-only, but the BIR commonly lists them below the data they annotate, and the city-scope footnote table was never populated. The rewrite is two-pass (collect all definitions per barangay/city section first), resolves city-scope and street-name markers, and classifies each footnote into the transparency flags. Flags flow through a new migration (00048, dual-applied to the staging schema), the importer, and the app loader.
- **New C41 pre-import gate.** `zonal:check:regression` diffs the new grounded output against current live production and fails on any barangay whose tax order moves backward in time (a stale value resurfacing). It caught and prevented exactly that during this release (a single barangay), and caught a same-named-city key collision in its own first version. The C36 through C40 file gates plus C41 now form a defense-in-depth check before any import.

## [2.24.3] - 2026-06-02

### Fixed
- **Pasay City barangays 1–9 will show their current (2023) zonal values instead of 1996 values.** These low-numbered barangays appear in the Bureau of Internal Revenue file under a "Barangay: N Zone Z" heading, and a parser bug dropped the single-digit barangay number, so their 2023 values were filed under a nameless "zone" entry and the barangay pages fell back to a 1996 tax order. The number is now preserved (e.g. Barangay 1's Roxas Boulevard is ₱325,000/sqm in the 2023 order, not the old value). Affects Pasay only. Takes effect on the next data refresh.

### Internal notes
- **Root cause + fix.** A v2.24.0 change (`_strip_value_leaders`, added for "junk-leader" corruption like stray dots / bled letters) stripped any leading single-character token, which also ate a single-digit barangay number: `BARANGAY : 1 ZONE 1` → `ZONE 1` (an ungrounded `zone-1` node holding the whole zone's streets). Single-digit barangays 1–9 in the `<N> ZONE <Z>` format lost their newest-DO data and fell back to an older DO; two-digit barangays were unaffected. Fix: `_strip_value_leaders` keeps a leading lone digit (`len==1 and not isdigit()`); letter/punctuation leaders still strip. C37 missed it because the misfiled-to-`zone-1` data hid the newer DO from the coverage audit, parking the barangays in the `genuine_old` baseline bucket — a reground + C37 coverage-audit rebaseline at deploy time clears that. Blast radius: Pasay only.

## [2.24.2] - 2026-06-02

### Fixed
- **A street that was mislabeled as a barangay no longer has its own page.** In Los Baños, Laguna, "Lopez Avenue" appeared as a barangay serving values from a 2002 tax order, when it is actually a street in Barangay Batong Malake (where it is correctly listed under the current 2023 order). The page was built from an old Bureau of Internal Revenue file that printed the street under a "Barangay:" heading. It is now removed, and the street's current values remain available under Batong Malake. Takes effect on the next data refresh.

### Internal notes
- **Root cause.** The abolished-barangay prune (C38) protects any ungrounded name containing a road word (ROAD/AVENUE/HIGHWAY/BLVD) because bare aggregate rows like "National Road" and "Along Provincial Road" carry real street data. "Lopez Avenue" was swept into that protection. Fix: a `is_named_street_phantom` branch in `prune_abolished_superseded_barangay` drops a name only when it is a proper noun + road suffix (`_is_named_road` distinguishes "Lopez Avenue" from bare "National Road"), it appears verbatim as a street/vicinity under a grounded barangay in the same city (so the data has a real home — zero loss), it is absent from PSGC, and it is superseded by ≥5 years. Nationwide this drops exactly `los-banos/lopez-avenue`; the other 13 road-named ungrounded pages have no grounded twin and are correctly kept. Lands on the next reground; `lopez-avenue` is the one expected new C38 drop to approve at rebaseline.

## [2.24.1] - 2026-06-02

### Fixed
- **Removed "ghost city" pages built from legal text in the tax-schedule files.** After the previous update, some Metro Manila and provincial pages appeared with garbled names taken straight from a Bureau of Internal Revenue order's intro paragraph, for example "Makati as shown in Annex A hereof", "Valenzuela under Revenue District Office No. 24", and "Parañaque under Revenue". Each duplicated a real city and served decades-old values. The parser now recognises this boilerplate and discards it, so only the real city pages remain (with current values). Takes effect on the next data refresh.

### Internal notes
- **Root cause.** v2.24.0 widened the header scan to read every row above the data region; that region holds each order's legal preamble, whose sentences embed the city name mid-clause. All three city-promotion branches accepted them because the shared annotation guard had no preamble vocabulary. Fix: a city-only `ANNOTATION_CITY_HEADER_PATTERNS` set (UNDER/REVENUE/JURISDICTION/AS SHOWN/ANNEX/HEREOF/PURSUANT/REVISION/SCHEDULE/PROVINCIAL/NCR) wired into `_is_annotation_city_header`, plus the `MUNICIPALITY OF` capture tightened to stop at the first comma (so "Municipality of San Fernando, Province of La Union" grounds as San Fernando). Verified nationwide: 13 ghost cities removed, 0 residual across 120 RDOs, real cities intact, all data gates green with no rebaselining.
- **New guardrail C40** (`check_new_cities.py`, `npm run zonal:check:cities` + deploy gate, override `ZONAL_NEWCITY_OVERRIDE=1`). Check 1: hard-fail any city node whose name is preamble/annotation prose (baseline-free). Check 2: city-roster baseline-diff on province-qualified keys, fail on any new city node. Scoped to cities; barangays remain covered by the existing extraction + dedup annotation guards.

## [2.24.0] - 2026-06-01

### Fixed
- **Whole municipalities in shared tax districts now show their own zonal values instead of a neighbour's.** In Bureau of Internal Revenue files where one district office covers several towns (for example "Batangas City, West Batangas" or "Tandag City, Surigao del Sur"), an entire town's barangays could be filed under the lead city or an adjacent town. Navotas barangays appeared under Malabon, Balayan under Batangas City, Tandag's 19 surrounding municipalities collapsed under Tandag City, and Tangub City's barangays were absorbed into Sinacaban. All now resolve to the correct town. Takes effect on the next data refresh.
- **Davao de Oro towns were serving each other's values.** A lookup table mapped Monkayo, Montevista, Nabunturan, New Bataan, Pantukan, Maco and Maragusan to the wrong official codes (shifted by one, with two swapped), so each town's pages showed a neighbouring town's data. Corrected against the official PSGC list; every Davao de Oro town now serves its own values.
- **A few barangays with generic numbered names no longer borrow a different town's data.** Names like "Barangay III" or "Poblacion III" that did not match within their own town were being attached to a same-named barangay in another town (and in one case another province). They now stay with their own town.

### Internal notes
- **Per-section header robustness (extractor).** Two root causes behind compound/multi-municipality RDO city-misfiling. (A) Label vocabulary: `agents/extractor.py` now classifies a city/municipality section label by its FIRST place-word part (`Municipality / District`, `Municipality / Province`, `City/Municipality of`, misspellings `Muncipality`/`Miunicipality`, and junk-leader corruption like `CITY , , , :. TANGUB CITY` / `MUNICIPALITY iiiii: SAGUIARAN`), replacing a hand-enumerated set; still rejects `CITY/PLAZA TOWER`/`INTERCITY`/`ELECTRICITY`. The province branch is gated off city-kind labels so `Municipality / Province` is no longer hijacked as a province. (B) Scan coverage: the pre-header location scan now reads every row above `data_start`, not a fixed 30-row look-back, so a well-formed `CITY/MUNICIPALITY` header stranded in the legend-to-data dead zone is read (230 sheets nationwide).
- **C39 cross-city guardrail.** New `check_cross_city.py` asserts every grounded barangay lives under the city its PSGC code says it belongs to (modal-city-code per node, code comparison so ñ-twins do not false-fire). Wired as `npm run zonal:check:crosscity` + a `build-with-prod-env.sh` deploy gate (`ZONAL_CROSSCITY_OVERRIDE=1`), with `cross_city_baseline.json` holding 7 reviewed-genuine PSGC/BIR boundary disagreements (5 BARMM/Lanao municipality splits BIR files under the old parent + 2 neighbour mis-files). C39 went 246 to 0 new across the reground.
- **Grounding fixes surfaced by C39.** Corrected the shifted Davao de Oro codes in `_CITY_MANUAL_OVERRIDES` (verified against `flat-index.json`). Added two conservatism gates to `_cross_city_lookup`: never cross-ground a generic numbered descriptor (`Barangay III`/`Poblacion 3`/bare `III`/`3`; `normalize()` strips the prefix so the gate reads the raw name) and never cross-ground a bare name whose home city carries a qualified variant (`Dulian` when the city has `Dulian (Upper Pasonanca)`). Side effect: ~600 numbered-descriptor barangays that previously cross-grounded now stay ungrounded in their home city.
- Reground also cleared 3 C37 known stale-DO bugs (11 to 8). C35/C36/C37/C38/C39 all pass on the regrounded output (1,644 cities / 39,646 barangays / 295k values). 38 parser test files green (5 new files: `test_section_header_robustness.py`, `test_davao_de_oro_overrides.py`, `test_cross_city_lookup_gates.py`, `test_city_marker_compound_rdo.py`, `test_check_cross_city.py`). Premerge: SAFE TO MERGE. Takes effect on the next reground + import.

## [2.23.9] - 2026-06-01

### Fixed

- Zonal values: nationwide reground correcting stale BIR Department Order assignments. San Jose City (Nueva Ecija) barangays now serve current 2023 zonal values instead of 2017 figures (28 of 37 barangays lifted onto the newer DO), with stale DO assignments corrected across roughly 37 cities.
- Zonal values: preserved two San Jose City barangays (Ferdinand E. Marcos, Raymundo Eugenio) whose pages were at risk of removal because BIR abbreviates their names ("F. E. Marcos", "R. Eugenio") and the grounder did not match them to the full PSGC names.

## [2.23.8] - 2026-06-01

### Fixed
- **Manila Barangay 236 (Tondo) now shows its 2019 values instead of a 2011 schedule.** The page read Department Order 14-11 (2011) at ₱4,781 residential / ₱18,830 commercial, even though the current order, DO 027-2019 for RDO 29 Tondo-San Nicolas, covers the barangay at roughly ₱30,000–₱35,000 residential and ₱40,000–₱70,000 commercial. In the source schedule that barangay's header block is shifted up one row, so its "236/22" barangay code landed on the City row and the line the parser reads was blank. The parser skipped the barangay in the 2019 schedule and fell back to the older one. It now recovers a barangay code stranded on the City row when the barangay line beneath it is empty. This pattern occurs once nationwide, so only Barangay 236 is affected.

### Internal notes
- `agents/extractor.py`: `extract_location` gains a shifted-header recovery ahead of the city-label loop. When a `City/Municipality` row carries a `\d+/\d+` token AND the following `Barangay/Zone` row's value is empty, the token is set as the barangay (inheriting the current city) and returns a `barangay` change instead of being discarded by the existing fake-city guard (which still rejects any other stray `\d+/\d+`). Root cause: RDO 29 DO 27-19's barangay-236 block is shifted up one row — `236/22` sits on the `City/Municipality` row, the `Barangay/Zone` row and the `D.O. NO.`/`Effectivity Date` cells are blank — so the extractor never registered the barangay in the 2019 sheet and it fell back to DO 14-11 (2011). Validated against the real RDO 029 file: barangay 236 now extracts the DO 27-19 rows (eff 09-May-19); control barangays 1/235/237 confirm the dual-DO survival (`N/Z` 2019 token + older `N` token) is the normal Manila pattern that grounding + `dedup_streets.py` coverage supersession collapses at barangay grain. New test `test_shifted_barangay_header.py` (5 cases); full parser suite green (29/29 files). Parser-only; takes effect on the next reground + import.

## [2.23.7] - 2026-06-01

### Fixed
- **Zonal-value pages for barangays that no longer exist under that name are removed.** Some pages stood for barangays that had been renamed or abolished, showing decades-old values for a place that is now served, fresher, under its current name: Juban, Sorsogon had `goroyan` (renamed to Guruyan) and `talinga` (abolished, merged into Cogon) both showing 1997 figures while Guruyan and Cogon carry 2024 values. These pages were never matched to an official barangay code yet were still published. The parser now removes such a page only when its name is absent from the official PSGC barangay list for that town and the town is already covered by a newer schedule, so a real barangay that simply was not matched is kept rather than deleted. It also keeps numbered ranges that stand for several barangays at once (for example "Panapaan I to VIII"), barangays written in Roman numerals (which appear as plain numbers in the official list), and bare road labels. 380 stale pages removed nationwide; takes effect on the next data refresh.

### Internal notes
- **C38 ungrounded-orphan prune + drop gate.** New `dedup_streets.py` Pass 4.9 `prune_abolished_superseded_barangay` drops an ungrounded plain single-entity proper-name barangay only when its name is absent from PSGC for the city (incl. old_names) AND a grounded sibling on a DO ≥5y newer supersedes it. The importer keeps plain-named ungrounded barangays (`import-zonal-to-supabase.ts` ~L347), so these were served as live pages with stale pre-merge values while the real place was grounded fresher under its current name. Deliberately conservative: names that ARE in PSGC (grounding misses), comma/&/and multi-entity rows, numbered ranges (`I TO VIII`, `1-8`), roman-numeral barangays (PSGC stores them arabic), descriptor/road aggregates (`Poblacion`/`All …`/`National Road`), and a reviewed `_ABOLISHED_KEEP` allow-list are all kept. 380 drops / 801 streets nationwide; the entire ≥10-street tier was hand-checked against PSGC (none had a high-confidence grounded twin → keep-listed). Baseline-diff gate `check_ungrounded_drops.py` diffs the prune drop log against `ungrounded_orphan_baseline.json` and fails on any NEW drop; wired as `npm run zonal:check:orphans` + a `build-with-prod-env.sh` deploy gate (`ZONAL_ORPHAN_OVERRIDE=1`). Two premerge rounds (SAFE TO MERGE): R1 added range/roman/road filters + keep-listed the ≥10-street tier; R2 keep-listed `rosario/candumanian` (~PSGC Cadumanian typo, a real ungrounded barangay) + Bataan `mariveles/bepz`. `test_check_ungrounded_drops.py` (13 cases). Parser/guardrail only; takes effect on the next reground + import.

## [2.23.6] - 2026-06-01

### Fixed
- **Several towns' barangays will show their latest values instead of a decades-old schedule.** Two parser bugs left some barangays pinned to an older Department Order even though a newer one covers them. (1) In Quirino province (Aglipay and Maddela, ~34 barangays) a spreadsheet tab labelled "DO 19-22" actually contained the 2014 order DO 019-2014, so the parser mistook it for a 2022 order and served the older 2014 values. (2) Cities whose source schedules write the heading "CITY:" with no space (San Jose City in Nueva Ecija and a few others) were not recognised as a city at all, so San Jose City stayed on its 1998 schedule though a 2017 order covers it. Both are fixed and take effect on the next data refresh. A coverage audit across all flagged barangays found 48 genuinely affected — down from an earlier estimate of 76 after correcting confusion between same-named barangays in different towns — and these two fixes resolve about 40, leaving 8 scattered cases.

### Internal notes
- `tools/excel_reader.py`: `get_data_sheets` now reads the sheet's own "DEPARTMENT ORDER NO. NNN-YYYY" header (a full 4-digit year, authoritative) via `_extract_do_year_from_content` and trusts it over the 2-digit tab-name year when they disagree by >= 2 years. RDO 016's ` Sheet 3 (DO 19-22)` contains DO 019-2014; the tab parse mistagged it 2022, tying with the genuine DO 030-2022 sheet and serving 2014 values + date to ~34 Aglipay/Maddela barangays. The >= 2y gate ignores ~65 benign off-by-one cases (DO issued one year, effective the prior) and fires for exactly ONE sheet nationwide. `test_do_year_content_override.py` (6 cases).
- `agents/extractor.py`: city-label recognition adds an anchored `^CITY\s*:\s*(.+)` branch so "CITY:" (no space before the colon) headers are recognised, not just "CITY :" / "MUNICIPALITY" / "CITY/MUNICIPALITY". 124 such headers across 4 RDOs (23A/23B/Naga-65/Pasay-51: San Jose City, Palayan, Cabanatuan, Naga). Anchored at the cell start so ELECTRICITY:/CAPACITY:/VICINITY: never qualify; the combined "CITY/MUNICIPALITY" form is left to the existing loop. `test_city_colon_header.py` (6 cases).
- `audit_stale_coverage.py`: the C37 coverage audit is now city-aware — it tracks the current city header while scanning a newer sheet and accepts a barangay match only when that city matches the grounded barangay's city (token-subset, so "MUNOZ" matches `science-city-of-munoz` but "CABANATUAN CITY" does not). It previously matched barangay names anywhere in the RDO file, false-positiving on common names (Science City of Muñoz's "Bagong Sikat" matched one under Cabanatuan City). Re-run: 76 -> 48 real bugs; 28 reclassified genuine-old. `stale_do_baseline.json` regenerated (genuine_old 305 / known_bugs 48 / unverified 5); C37 + C36 gates green. Parser/tooling only; all effects land on the next reground + import, after which the baseline should be regenerated (the 40 fixed barangays drop out of `known_bugs`). Premerged SAFE TO MERGE.

## [2.23.5] - 2026-06-01

### Fixed
- **A city's value range on the province page now matches the range on the city's own page.** The province listing and its "most expensive / most affordable / highest commercial" city highlights read each city's range from a per-barangay rollup, while the city page reads it from individual streets. So the same city could show two different figures: City of Makati read ₱79,412 to ₱333,931 residential and ₱940,000 commercial on its own page but ₱333,931 / ₱436,385 on the Metro Manila province page, and Quezon City showed ₱350,000 commercial on its page but ₱209,733 on the province page. The province page now reads the same street-level figures the city pages use, so the two always agree (Makati province entry now ₱40,000 to ₱550,000 residential, ₱940,000 commercial; Quezon City ₱350,000 commercial). Averages, medians and barangay counts are unchanged. The "most affordable city" can now reflect a city's single cheapest listing rather than its cheapest barangay average.

### Internal notes
- `supabase/migrations/00047_province_city_stats_raw_extremes.sql` + `domains/zonal-values/lib/supabase-loader.ts`: follow-up so the province page's per-city range and its most-expensive / most-affordable / highest-commercial city highlights match the city pages. `get_province_city_stats` redefined so `min/max_residential` and `min/max_commercial` come from a raw `MIN/MAX(COALESCE(base, condo)) FILTER (... > 0)` over every non-deleted `zonal_values` row (the population `computeMarketSnapshot` scans), via a new `per_city_raw` CTE; `avg`, `median`, counts and `total_barangays` stay on the existing per-barangay rollup. `computeStatsFromBarangays` (the JS mirror used for cities with known fakes, today only Makati, on the province path) updated identically: `min/max` now from raw-row pools collected alongside the per-barangay rollup, `avg`/`median` unchanged. Both province consumers shift in lockstep: the per-city list (`computeProvinceHighlights`) and the province-header aggregate (`getProvinceAggregateStats`). Verified read-only on prod across all 17 NCR cities (QC commercial 209,733 -> 350,000 matching its city page; Makati 333,931/436,385 -> 550,000/940,000); the full redefined RPC body executed clean and assembled correct JSON for QC. Pure function redefinition, no table DDL, so the dual-apply contract does not apply (`check-zonal-dual-apply.sh` green). `computeStatsFromBarangays` exported; 5 new loader tests (raw residential/commercial extremes vs rollup, condo coalescing, avg/median unchanged, zero/null skipping). Migration 00047 must be applied to prod + a cache-flush deploy to go live.

## [2.23.4] - 2026-06-01

### Fixed
- **A city's residential value range now matches its own highlight cards.** On the City of Makati page the summary said residential values ran from ₱79,412 to ₱333,931 with a median of ₱119,351, while the "Highest Residential" card showed ₱550,000 (Park Central, Urdaneta) and the "Most Affordable" card showed ₱40,000 (Bormaheco, Santa Cruz). Both cards fell outside the stated range. The range and median were computed from a per-barangay rollup that averages a barangay's street values, while the cards read individual street rows, so the two could never line up. The page now reads the residential range and median from the same street-level scan the cards use (Makati now shows ₱40,000 to ₱550,000, median ₱120,000), so the range always contains the cards. This mirrors the commercial fix in v2.23.1 and corrects the same pattern on roughly 96% of city pages. Commercial figures and barangay counts are unchanged.
- **The "single highest-valued street" line on a city page now says "residential street."** The sentence reports the top residential street, but its old wording claimed to be the single highest street of any kind, which was wrong wherever a commercial street outvalued it (on the Makati page, Ayala Avenue at ₱940,000 beat the ₱550,000 residential top). The line is now scoped to residential so it matches the value it shows.

### Internal notes
- `domains/zonal-values/queries/city.ts`: residential range + median unified onto `computeMarketSnapshot` (the raw street/barangay row scan that already feeds the cards), matching the commercial fix from v2.23.1. `computeMarketSnapshot` now also returns `residentialMedian` (median of every non-deleted residential row with a coalesced `residential ?? residential_condo` value > 0, the same population as the min/max highlights) and skips `deleted` rows so the scan matches the RPC's `NOT deleted` filter. `_getCityPageData` overrides `stats.minResidential` / `maxResidential` / `medianResidential` from the snapshot after it is computed, so every consumer (summary prose, SEO description, Quick Stats card, tax example) reads one source; `avg`/counts and all commercial stats stay on `get_city_stats`. Root cause was a grain mismatch: the RPC collapses each barangay to one value (barangay-level value, or the AVERAGE of its streets), so its MIN/MAX/MEDIAN sat on a different grain than the cards' raw rows, and raw extremes are mathematically guaranteed to fall outside an aggregate range (verified on prod: 1,572 / 1,636 cities affected). H4: the highest-street sentence in `buildCitySummary` relabeled "single highest-valued residential street" (it reads `highestResidential`). `computeMarketSnapshot` exported for testing; new `computeMarketSnapshot` test block (median odd/even, deleted-row exclusion, range-contains-cards invariant, zero/null skipping, empty-list null) plus an H4 wording assertion. App-layer only, no DB or parser change; live on next deploy (cache flush). Findings: `docs/zonal-value-discrepancy-findings.md`.

## [2.23.3] - 2026-05-31

### Internal notes
- **C37 stale-DO guardrail made correct (no user-facing change).** `scripts/agentic-parser/check_stale_dos.py` flags grounded barangays far older than their city's newest DO — the uniformly-old class C36's mixed-ratio sentinel is blind to (the Manila RDO-034 regression). Its date parser only accepted ISO `YYYY-MM-DD`, but the grounded output stores raw source dates and only ~31% are ISO, so C37 silently dropped 68% of barangays — including the very stale ones it targets. Fixed: new shared `effectivity_dates.py` (13-format parser, 100% coverage), C37 now reasons over `grounded=True` barangays only (2,001 of 2,366 raw flags were ungrounded phantoms). Flagged set 499 -> 358. New `audit_stale_coverage.py` raw-scans newer DO sheets per RDO to classify each: 277 genuinely old, **76 real stale-DO grounding bugs** (a newer DO covers the barangay but the pipeline served an older sheet; clustered RDO 016 = 36, RDO 023A/B = 12, RDO 102/107 = 12; spans 32 cities / 17 RDOs), 5 unverified. `stale_do_baseline.json` restructured into three buckets (genuine_old / known_bugs / unverified); the gate fails only on a flagged key in none of them, and prints the tracked known-bugs every run. The 76 are logged for a follow-up fix in `docs/plans/2026-05-31-c37-stale-do-coverage-bugs.md`, not fixed here (barangay-236 is the 1 already fixed on its own branch). Wired as a deploy gate in `build-with-prod-env.sh` (override `ZONAL_STALE_OVERRIDE=1`) + standalone `npm run zonal:check:stale`; `test_check_stale_dos.py` (9 cases); CLAUDE.md C37 section + Pre-Push step 10. Also rebases the `validate-zonal-staging.ts` values-count range 220K-260K -> 230K-300K so the next import (~273K rows from already-merged single-digit + RDO-034 fixes) does not false-fail the ceiling. Tooling/guardrail only, no `src`/runtime/data change.

## [2.23.2] - 2026-05-31

### Fixed
- **The broker sitemap now builds reliably again.** Production builds were failing while generating `/sitemap/brokers.xml` because the underlying query sorted every page of ~35,000 broker profiles by tier and last-updated date, a combination with no database index to back it. On deep pages the repeated full sort exceeded the database's statement timeout and aborted the build. The sitemap now lists brokers in slug order, which the database can serve directly from an existing index without sorting. The set of brokers in the sitemap is unchanged; only the internal ordering differs, which has no effect on search engines.

### Internal notes
- `domains/directory/queries/sitemap.ts`: `getSitemapBrokers` orders by `slug ASC` (backed by `idx_profiles_slug`) instead of `tier DESC, updated_at DESC`. No covering index exists for the old sort, and the `visibility_status = 'active'` filter cannot use the partial `idx_profiles_visibility_status` (it indexes only non-active rows), so each `.range()` page ran a full scan + sort and deep offsets tripped Postgres `statement_timeout` (57014) at `/sitemap/brokers.xml`. Slug is `UNIQUE NOT NULL` with a dedicated btree index, giving an index-ordered scan with no sort node and stable pagination. Sitemap row order does not affect SEO (priority/changefreq derive from `tier` per row). eslint clean; production build skips type validation.

## [2.23.1] - 2026-05-31

### Fixed
- **The commercial value range in a city's summary now matches the "Highest Commercial" tile on the same page.** On the Quezon City page the summary read "Commercial values range from ₱26,774 to ₱209,733/sqm" while the Highest Commercial tile (and the Apolonio Samson barangay page) correctly showed ₱350,000 for the EDSA / Oliveros Drive frontage. The summary was reading a per-barangay rollup that averages a barangay's street commercial values when it has no single barangay-level figure, which clipped the true citywide maximum; it now reads the same live street-level figure the tile uses, so the two can no longer disagree. The minimum (₱26,774 for Quezon City) was already correct and is unchanged, and cities whose ranges were already right (Makati and Manila at ₱200,000) are unaffected.

### Added
- **Barangay cards on a city page now show a commercial range, not just residential.** Each card adds a "Commercial" line beneath the residential one, formatted identically: a single value when only one commercial figure exists, a low to high range otherwise, and nothing at all when the barangay has no commercial data (no empty line, no ₱0).

### Changed
- **The city page now uses one summary card instead of a floating paragraph plus a separate "Quick Summary" line.** The narrative description moves inside the "Zonal Value Highlights (2026)" card and the duplicate "Quick Summary:" line is gone, matching the single-card layout already used on barangay pages. The highlight and stat tiles are unchanged.

### Internal notes
- `queries/city.ts`: `computeMarketSnapshot` gains `lowestCommercial`; `buildCitySummary` sources the commercial min/max from `marketSnapshot` (the live `ZoneRow` scan that feeds the tile) instead of `stats.maxCommercial`/`minCommercial` (the `get_city_stats` RPC rollup). Residential range stays sourced from stats by design; the visibly-wrong case was commercial only. `getBarangayListForCity` computes `minStreetCommercial`/`maxStreetCommercial` in the same pass as the residential street range (no extra query); both fields added to `BarangayListItem`. The `BarangayFilter` card renders the commercial line mirroring the residential treatment. `MarketSnapshot` drops the `rdoCode`/`rdoName`/`minResidential`/`maxResidential` props in favor of a precomputed `summary` string; `page.tsx` no longer renders a separate floating summary paragraph. Verified live against prod: Quezon City summary max 209,733 to 350,000; Makati and Manila unchanged. Changed files clean under tsc; lint clean; 58 zonal-values tests pass. Premerged SAFE TO MERGE.

## [2.23.0] - 2026-05-31

### Fixed
- **Single-digit barangays (1 through 9) nationwide now show their newest values instead of an older schedule.** Modern BIR schedules list these barangays with a two-cell "Zone/Barangay | N" header that puts just the digit in the value cell. The parser dropped lone-digit header values as noise, so barangays 1 through 9 were never recognized and fell back to an older Department Order, often serving values two to six times too low. For example Caloocan Barangay 9 (A. Mabini East) showed ₱14,670 commercial against ₱42,300 in the current 2023 order. Affected cities include Caloocan, Manila, Pasay and others that use single-digit barangay numbers. A companion fix recognizes the misspelled "Effictivity" date label on one Caloocan sheet that had left those barangays undated.

### Internal notes
- `agents/extractor.py`: `_extract_header_value` and `extract_location` now allow a lone digit through the barangay-header guards, gated to barangay-bearing labels (`ZONE/BARANGAY`, `BARANGAY`, `BRGY`); the bare `ZONE` label keeps the strict length rule so a `ZONE | N` row at sheet start cannot mint a false barangay. Effectivity-typo handling consolidated to one regex `EFF\w*(?:TIV|CIV)`. Validated with a nationwide before/after extract diff: net −302 raw values across 12 RDOs, every changed RDO gains on its newest Department Order sheet and sheds superseded older-DO rows, zero newest-DO rows lost (the −302 is stale-DO leakage removed at source). New test `test_single_digit_barangay_header.py` (9 cases). Full parser suite green. Parser-only; takes effect on the reground + import shipped with this version. Premerged SAFE TO MERGE.

## [2.22.1] - 2026-05-31

### Fixed
- **About 60 Manila barangays that showed 2004 values now resolve to the 2019 schedule.** In the RDO-034 district (the Paco, Pandacan, Sta. Ana, San Andres compound), the 2019 schedule files barangays under a run-together "zone and barangay" code, for example "80739" meaning Zone 80, Barangay 739. The matcher welded that code to the wrong barangay by name similarity, so the whole Zone 80 block (barangays 734 to 742 and neighbors) kept its 2004 values: Barangay 739, for instance, showed about ₱3,290 against roughly ₱53,000 in the 2019 order. The parser now decodes these run-together codes to the real barangay number across all 14 Manila districts before any fuzzy match, and a code that does not decode to a real barangay stays unresolved rather than matching the wrong one.

### Internal notes
- `agents/grounding.py::_match_barangay_multi_district`: decompose bare 4 to 6 digit Manila tokens via PSGC membership before the per-district fuzzy loop, plus a fall-through guard so an undecodable code (e.g. 80999) stays unresolved instead of fuzzy-welding. RDO-034 is the only Metro Manila RDO with these concatenated tokens (1653 versus 0 elsewhere). The RDO-033 and RDO-032 stale singletons are tracked for follow-up, not in scope here. New test `test_grounding_manila_concat_zone_brgy.py` (5 cases); W1/W2 suites unchanged. Parser-only; takes effect on the reground + import shipped with this version. Premerged SAFE TO MERGE.

## [2.22.0] - 2026-05-30

### Added
- **Manila zonal pages now resolve the modern (2019) values for ~70 barangays that were stranded under raw numeric codes.** The 2019 Manila schedule (BIR Department Order 78-19) listed many barangays under a bare run-together "zone+barangay" code (e.g. "73671" meaning barangay 671) that the matcher could not read, so those barangays kept showing their 2004 values, often ₱3,000–5,000/sqm. The parser now decodes these to the real barangay number and matches it across all 14 Manila districts, so roughly 70 stranded records fold into their barangay and about 121 pages lift to current values. Gated on the official geographic code, so a number that is not a real barangay never grounds.

### Fixed
- **A phantom Manila "114 115" page showing 1990 values now returns "not found".** The 1990 schedule grouped two barangays, 114 and 115, into a single "114 115" entry, but neither exists in the current Philippine Standard Geographic Code (both were abolished or merged out since), so the entry can never resolve to a real place. Rather than publish a page with 35-year-old values, the address now returns "not found". Scoped to City of Manila and to pre-2005 data so no current values are ever hidden, and the withheld entry is recorded internally for follow-up.

### Internal notes
- W1: `agents/grounding.py::_extract_metro_manila_brgy_number(name, manila=True)` decomposes a bare 4–6 digit Manila code to its last-3-digit barangay; the existing all-districts PSGC-membership match is the safety gate. W2: `is_unresolvable_manila_brgy_range` + a staleness- and City-of-Manila-scoped filter in `generate_output.py::process_rdo` withholds the phantom and logs it to `output/investigate-dropped-mm-phantoms.csv`. 15 new parser tests (W1 9, W2 6). Parser-only; takes effect on the next reground + import. Premerged MERGE WITH FIXES (both findings resolved).

## [2.21.0] - 2026-05-30

### Added
- **City zonal-value pages now show the BIR Department Order reference.** A city page header previously showed only "Effective: 4/9/2021" while its barangay pages showed the issuing order, e.g. "DO 004-2021 · Effective: 4/9/2021". City pages now show the DO too. A city that draws from several Department Orders (most large cities span multiple BIR district offices) lists the distinct orders, capped to keep the line tidy. Cities with no order recorded in the source still show none, nothing is invented.

### Changed
- **The city "Zonal Value Highlights" card now matches the cleaner barangay summary card.** Both cards share one design: a heading, a short summary, then a clean row of stat tiles (icon, label, large value, "/sqm"). The city card keeps its own content, a residential value range plus the named superlatives (highest commercial, highest residential, most affordable entry point) each with its location, so a city's wide value spread is never flattened into a single misleading number.

### Fixed
- **City page subtitles stop repeating the location for Metro Manila and other independent cities.** A Las Piñas city page read "Metro Manila, Metro Manila · RDO 053A" because the province and region are the same place for NCR cities. It now reads "Metro Manila · RDO 053A". The fix is general (any city whose province and region resolve to the same name), not a per-city patch.
- **Barangay pages drop the redundant "City PSGC" code.** The header showed both the barangay PSGC and the parent city PSGC, but the city code is just the barangay code with its last three digits zeroed, so it added nothing. Only the barangay PSGC now shows. The parent-city relationship remains intact in the page's structured data.

### Internal notes
- New shared presentational layer `src/domains/zonal-values/components/ZonalSummaryCard.tsx` (`ZonalSummaryCard`, `StatTileGrid`, `StatTile`); `BarangaySnapshot` and `MarketSnapshot` both refactored onto it (barangay output is pixel-identical, no consumer prop changes). The city/barangay zonal pages are separate route templates with separate query files, so the change is scoped to the two `tools/zonal-value` pages; the `locations/[province]/[city]` page imports a different `market-snapshot` and is unaffected.
- City DO derivation: `extractCityDoNumber` in `queries/city.ts` prefers the city-row `source_sheet`, which is NULL for multi-RDO cities (verified: City of Makati spans RDO 047/048/049/050), then falls back to aggregating the distinct DOs across the city's barangays (the same per-barangay `source_sheet` the barangay pages already read), deduped, sorted, capped at 3 with "+N more". Subtitle dedupe collapses `[provinceName, regionName]` by first-occurrence. `cityPsgcCode` removed from the barangay query (no longer rendered). Changed files clean under `tsc`; lint clean; 58 zonal-values tests pass. Premerged SAFE TO MERGE.

## [2.20.6] - 2026-05-30

### Fixed
- **Nationwide stale zonal values from a reground that skipped the dedup pass.** The v2.20.2 reground imported the raw grounder output without running the dedup step, so roughly 15,600 superseded older-schedule street rows and a batch of duplicate short-form barangays went live across the country. Visible symptoms: Makati's Pinagkaisahan floored at ₱3,750 (an EDSA row from a 1991 schedule) against the real ₱123,000, Forbes Park at ₱13,000 against ₱338,000, and Parañaque served duplicate `MARCELO` and `SAN M DE PORES` pages alongside the real Marcelo Green Village and San Martin De Porres. A re-dedup (251,247 → 235,588 street rows) plus truncate-import corrects every affected page. Inert against cached pages until the bundled cache-flush deploy.

### Internal notes
- Root cause: the reground ran `generate_output.py` but not `dedup_streets.py`, silently reverting every coverage-supersession and orphan-prune pass plus the final field strip. Caught because the grounded output still carried the internal `do_year` / `source_rdo_*` / `source_sheet` / `effectivity_date` scaffolding that `strip_internal_fields` removes as its last step.
- New guardrail (C36) at three layers so it cannot recur: a standalone check (`npm run zonal:check` → `scripts/agentic-parser/check_dedup_ran.py`), a structural import gate (`assertDedupRan()` in `import-zonal-to-supabase.ts` throws before any DB write if scaffolding fields survive — you physically cannot import un-dedup'd data), and a pre-build deploy gate in `build-with-prod-env.sh` (`ZONAL_DEDUP_OVERRIDE=1` escape). Two checks: deterministic scaffold-field presence, and a stale-signature sentinel (clean baseline 69 barangays, budget 150). 7 unit tests in `test_check_dedup_ran.py`; CLAUDE.md documents the non-negotiable two-step reground order. Premerged SAFE TO MERGE.

## [2.20.5] - 2026-05-30

### Fixed
- **Seven phantom barangay pages will stop resolving once the next reground lands.** Each served a stale page under an address that does not exist in the Philippine Standard Geographic Code, while the real place lives on at its proper page: `Napico` in Pasig (a sitio inside Barangay Manggahan/Rosario), the two `INT'L VILLAGE` entries in Las Piñas (old printings of B. F. International Village), `Indl Valley` in Marikina (a 1991 abbreviation of Industrial Valley, which already has its own up-to-date page), `Barangay 176` in Caloocan (Bagong Silang, which the geographic code recoded to "Barangay 176-A" and whose current values already appear there), `Beverly` in Marikina (the Beverly Hills subdivision, whose real barangay is in Antipolo), and `New Subdivisions` in Manila (a 1993 catch-all bucket of homeowner-association entries, not a barangay). Examples of the gap removed: Napico showed ₱3,000 against the real ₱20,000; Marikina's Indl Valley showed ₱2,250 against Industrial Valley's ₱46,000. All seven now return "not found."

### Internal notes
- Parser-only change in `scripts/agentic-parser/dedup_streets.py`: seven `(city_slug, barangay_slug)` tuples added to the curated `KNOWN_BIR_NOT_A_BARANGAY` set (`city-of-pasig/napico`, `city-of-las-pinas/int-l-village`, `city-of-las-pinas/intl-village`, `city-of-marikina/indl-valley`, `city-of-caloocan/barangay-176`, `city-of-marikina/beverly`, `city-of-manila/new-subdivisions`), which Pass 4.6 drops for any ungrounded barangay. They slip past both dedup prune passes (Pass 4.5 matches only on sibling *names*; the supersession proof lives in street/vicinity fields, or for Caloocan in the PSGC `old_names` rename; the Las Piñas twins have blank effectivity dates; `indl-valley` scores jaccard 0.33 vs `industrial-valley`, below the 0.5 threshold). Inert against the live database until the next reground + truncate-import + cache-flush deploy. Seven regression tests added to `test_stale_sibling_orphan_fix.py` (suite now 25 pass), including a guard that keeps real-data records OUT of the blocklist. A Metro Manila low-value sweep verified each candidate and reclassified three as grounder work, not drops: `manila/114-115` (the only data source for Tondo barangays 114 and 115), `manila/condominium-townhouse`, and `mandaluyong/condominiums-townhouses` (modern 2019 condo data). Those, the larger "Manila Zone+Barangay" grounding gap (70 stranded modern 2019 records vs 121 grounded barangays still on stale 2004 values), and Malabon grounding gaps are deferred to a separate grounder PR. Findings: `docs/plans/2026-05-30-pasig-napico-phantom-barangay-findings.md`.

## [2.20.4] - 2026-05-30

### Changed
- **Street, barangay, and subdivision names now read in normal title case across zonal pages.** The BIR source schedule stores street names (and about a tenth of barangay names) in ALL CAPS, so pages previously showed entries like "CAMELLA MANORS CALOOCAN." Names now render as "Camella Manors Caloocan" everywhere they appear: the city and barangay summaries, the FAQ, value rankings, the barangay filter, the tax estimator, search results, market snapshots, vicinity clusters, page headings, and nearby-area links. Real Philippine naming conventions are respected: Roman numerals stay uppercase (BF Homes Phase III), genuine acronyms stay uppercase (EDSA, NHA, NIA, GSIS), ordinals lower their suffix (21st Avenue), block labels are left intact (S.B. Park 3B), and connectors read naturally (Biak na Bato). This is a display-only change; the stored data is untouched.
- **City summaries drop the redundant "City of" lead-in.** The narrative paragraph on a city page now opens "Caloocan is a city in Metro Manila..." instead of "City of Caloocan is a city in Metro Manila...". The official city name is unchanged in titles, breadcrumbs, and structured data.

### Internal notes
- New `formatPlaceName()` and `stripCityOfPrefix()` in `src/shared/lib/utils/format.ts`, replacing the unused naive `formatName()`. The acronym and Roman-numeral sets were grounded against ~195K real street names in the parser output so the keep-uppercase list stays tight and does not freeze proper nouns. 26 unit tests cover acronyms, Roman numerals vs initials, ordinals, alphanumeric labels, possessives, accented letters, and connectors. Wired through `buildCitySummary`, `buildBarangaySummary`, `buildBarangayFAQ`, and 11 display components/pages. Full suite green (480 tests).

## [2.20.3] - 2026-05-29

### Fixed
- **Siquijor zonal pages keep working after the province move.** The per-province NIR fix (v2.20.1) reassigns Siquijor's 6 municipalities (Siquijor, Larena, Lazi, Maria, San Juan, Enrique Villanueva) from the Negros Oriental province path to their own Siquijor path. Once the reground and import land that move, the old `/tools/zonal-value/negros-oriental/<municipality>/...` addresses (the city pages and every barangay under them) would otherwise return "not found." Permanent redirects now send each old address to its new `/tools/zonal-value/siquijor/...` location, so existing links and search-engine results carry over cleanly.

### Internal notes
- New `src/shared/config/siquijor-region-migration-redirects.ts` (12 entries: 6 municipalities × {city page, `:barangay` wildcard}), wired into `next.config.ts`, same shape as `rizalRegionMigrationRedirects`. The wildcard covers all 133 grounded Siquijor barangays. Source slugs verified against prod (all 6 currently serve under `negros-oriental` with the expected bare slugs) and confirmed collision-free against real Negros Oriental municipalities. Inert until the bundled reground + truncate-import lands the province move; must deploy with or after that import, never ahead of it. Premerged SAFE TO MERGE.

## [2.20.2] - 2026-05-29

### Fixed
- **Angeles City zonal pages will resolve once the next reground lands.** Highly urbanized and independent component cities carry their own pseudo-province code in the Philippine Standard Geographic Code, so the reference data files them under the last regular province in their region (Angeles and Olongapo under Aurora, Baguio under Apayao) rather than their geographic province. The parser scopes its first city-matching pass to the tax district's geographic province, so these cities are never in that pool. Most still resolve on a nationwide pass, but Angeles failed that fallback too because "Angeles" is also a common barangay name, which trips a safeguard against matching a city to a coincidental barangay. Angeles City and its 33 barangays were left ungrounded. A new region-scoped fallback now matches against the highly urbanized and independent cities in the tax district's own region when the earlier passes fail, recovering Angeles without weakening the safeguard.

### Internal notes
- Parser-only change in `agents/grounding.py`: a Phase-3 `match_city` fallback builds a region-scoped pool restricted to HUC/ICC city classes (about 38 cities nationwide) so it cannot pull a same-named municipality from another region. New `region_huc` match type is metadata-only. Inert against the live database until the next reground and import; bundled into the next deploy alongside the NIR fix. A full nationwide reground confirms Angeles grounds to PSGC `0330100000` with 33 barangays (100% of its PSGC barangays); Baguio and Lucena still resolve via the nationwide pass unchanged. Tests: new `test_huc_region_fallback` 6/6, full parser suite (26 files) green.

## [2.20.1] - 2026-05-29

### Fixed
- **Negros Oriental and Siquijor zonal pages now resolve to the correct province.** The Negros Island Region (NIR) was abolished in 2017, but the Philippine Standard Geographic Code still files its provinces under the region-18 prefix. The parser mapped all of region 18 to Western Visayas, which mismatched the Central Visayas tax district that serves Negros Oriental and Siquijor and caused those cities to be dropped from grounding. Region 18 is now resolved per-province: Negros Oriental and Siquijor route to Central Visayas (their post-NIR home), Negros Occidental stays in Western Visayas. As a result 31 cities ground with their real PSGC codes, and 131 Siquijor barangays move out of being mis-filed under Negros Oriental into their own Siquijor province.

### Internal notes
- Parser-only change: a single `_psgc_region_slug` helper now drives the cross-region guard, the city/region resolver, and the province-attribution validator so they cannot disagree. Inert against the live database until the next reground and import; when it lands, Siquijor URLs move from `/...negros-oriental...` to `/siquijor/...` and will need redirects, bundled into the next deploy. Tests: `test_cross_region_guard` 9/9, `test_resolve_city_region` 25/25.

## [2.20.0] - 2026-05-29

### Added
- **City zonal-value pages now carry citable market insights.** Each city page (`/tools/zonal-value/[province]/[city]`) gained a layer of aggregated, plain-language insights aimed at the questions people actually ask and at being quotable by AI assistants:
  - **Narrative summary** at the top: how many barangays and streets are indexed, the citywide residential and commercial ranges and medians, the most expensive and most affordable barangays by name, the single highest-valued street, and the BIR RDO, effective date, and PSGC code, all in one paragraph where every figure is a named anchor.
  - **Quick-stats strip**: median residential, median commercial, barangays indexed, streets indexed, and buildings/condos tracked.
  - **Three barangay rankings**: most expensive by residential value, most expensive by commercial value, and most affordable by residential value, each linked, with a "Top 10" or "Showing all N" label.
  - **Worked tax examples**: estimated CGT and DST for 50, 100, and 200 sqm at the city's median residential value, as static text that mirrors the interactive estimator.
  - **Market-value note**: a short text explanation that market value is not a multiple of the BIR zonal value, deferring to a licensed appraiser or broker (no link until per-city broker coverage matures).
  - **Freshness signal**: the city's latest BIR schedule date plus the RA 12001 (RPVARA) transition note.
  - **A-Z sort** toggle on the browse-all-barangays list (alongside the existing by-value order).

### Changed
- **City-page commercial and condo values are no longer understated.** The city-stats function (`get_city_stats`) now folds condominium classifications into the headline numbers: `residential_condo` into residential and `commercial_condo` into commercial, for the median, minimum, maximum, average, and counts. Condo-heavy business districts (Makati CBD, BGC, Ortigas), where commercial values are often published only as a condo classification, previously had those values dropped from the city totals entirely. This brings the single-city function to parity with the province-level function, which already did this. A new **commercial median** is also reported, computed on the same basis as the residential median so the two are directly comparable.

### Internal notes
- Migration `00045_city_stats_include_condo_and_commercial_median` redefines `get_city_stats` only (no table changes, so it is exempt from the zonal schema-swap dual-apply contract). Applied to production via `scripts/setup/apply-migration-00045.sh` ahead of this deploy and spot-checked against Makati. The currently-deployed code does not read the new field, so applying early is safe; cached city pages reflect the corrected numbers on the next cache-flush deploy.
- New shared aggregation library under `src/domains/zonal-values/lib/` (stats, tax-utils, archetype, entity-type, street-grouping). The CGT/DST math was de-duplicated out of the barangay query and the interactive estimator into one `tax-utils` module. Building/subdivision detection is heuristic for now (condo-value columns and a name pattern) behind clean interfaces, pending a future parser-level type tag. 58 new unit tests; full suite green.
- City aggregates compute once per page revalidation inside the existing cache boundary, not per request. No new database round-trips on the city page.

## [2.19.0] - 2026-05-29

### Added
- **Broker profile takedown (admin).** Admins can now remove a broker's public profile page on request from a new console at `/admin/brokers`. A broker carries a `visibility_status` (active / no-index / delisted / erased) rather than a single on-off flag, so the consequences of each action are explicit. **Delisted** removes the profile page (it redirects to the broker's exam-passer roster) while keeping the broker's name on that published PRC roster as plain text, since the roster mirrors an official public record. **Erased** removes the page and the name entirely (reserved for data-privacy erasure) and is permanent. Every change is written to an append-only audit log. The takedown propagates to every surface that linked to the profile (cohort roster, search, location and realty listings, accredited-seller lists, and the structured-data graph) so no link points at a removed page. This release ships the database-backed enforcement, which takes effect on the next page rebuild; an instant edge-level takedown (Cloudflare KV) follows in a later release.

## [2.18.3] - 2026-05-29

### Fixed
- **Property-value guide: corrected RMC 85-2024 attribution.** Step 4 of `/guides/how-to-compute-property-value-philippines` previously described one of the price-pattern cases as "areas where the BIR recently updated zonal values (like the 2024 update under RMC 85-2024)". That was wrong: RMC 85-2024 is the BIR's circularization of Republic Act No. 12001 (RPVARA), not a zonal-value revision for any district. A reader running the comp-adjustment math against that line would have anchored their pricing on a non-existent zonal update. Replaced with a neutral "areas where the BIR has recently revised its zonal value schedule for that district" that holds regardless of which DO actually moved.

### Added
- **Property-value guide: RPVARA / SMV transition note in Step 1.** Calls out that the BIR zonal-value system is being phased out under RA 12001 (effective July 5, 2024), that BLGF will administer a single Schedule of Market Values (SMV) updated every three years to replace the dual zonal/LGU setup, that the rollout is happening LGU-by-LGU so a property in 2026 may still be on the old zonal schedule or already on a new SMV (check both), that BIR zonal values have generally run *higher* than the old LGU schedules so the unified SMV will not automatically lower anyone's tax base, and that the RPT amnesty under RPVARA runs until July 5, 2026 (settle pre-2024 delinquencies penalty-free before then).
- **Property-value guide: three new adjustment factors in Step 3.**
  - **Title and legal status:** annotated adverse claims, unsettled estates, overlapping titles, and unresolved rights-of-way can knock 10-40% off realizable value regardless of comps, and in the worst cases make a lot effectively unsellable until the issue clears. Cross-linked to `/resources/due-diligence-checklist`.
  - **Infrastructure, built vs. announced:** confirmed operational infrastructure supports value; announced or rumored projects (future expressway extensions, rail "coming soon") frequently slip or get shelved, especially in growth corridors like Cavite and Laguna. Don't pay today's premium for tomorrow's maybe.
  - **Liquidity and time on market:** a comparable that sold in two weeks tells you something different from one that sat for a year. Thin demand, limited financing, or a shallow buyer pool means "market value" is theoretical until someone shows up with cash. Factor 6-12 month flat-market timelines into both asking price and expected timeline.

### Internal notes
- Content-only patch, no code paths affected. The branch (`fix/property-value-guide-rpvara-redline`) was originally cut before v2.18.1/v2.18.2 and merged main back in before stamping. The MDX file is in the stable build-ID hash input set, so the deploy bundles with the v2.18.2 parser-data refresh on the same cache-flush cycle. No reground, no migration, no DB change.

## [2.18.2] - 2026-05-29

### Fixed
- **Zonal barangay pages now report the correct BIR DO effective date.** Three parser bugs in `scripts/agentic-parser/` were corrupting `effectivity_date` for hundreds of grounded barangays. The page header, the Dataset JSON-LD `datePublished` (added in v2.18.1), and the SEO freshness signal that flows from it all now reflect the actual DO each barangay was last revalued under.
  - **Column-header sub-band leak (RDO 012 Lagawe, Ifugao; 178 barangays across 11 cities).** Sheet 4 of `DO 074-2018` writes the proposed-valuation column-label band in row 354: col 5 = `Effective Oct. 17, 2009` (an annotation describing what the "Existing / Approved ZV, 2nd Revision" column represents), col 6 = `ASSESSOR`, col 7 = `B I R`, col 8 = `PRIVATE APPRAISER`. The extractor's standalone-effectivity catch-all accepted any row carrying an `EFFECTIV` token plus a date, so cell 5 overrode the correct `24-Feb-19` (Feb 24 2019) captured from the per-barangay header rows that came just before. The 2009 date then propagated to every barangay in the entire RDO. Fixed by a new `_is_column_header_band` predicate in `agents/extractor.py` that rejects standalone capture when the row carries `ASSESSOR` / `APPRAISER` / `PROPOSED VALUATION` / `RECOMMENDED VALUATION` column-label markers. Pages affected: `/tools/zonal-value/cordillera-administrative-region/<11 Ifugao cities>/<177 brgys>` (one barangay, Alfonso-Lista's `poblacion`, legitimately stays on DO 33-09 from 2009 since that's its actual source sheet).
  - **Dual-date header row (RDO 030 Binondo Sheet 6 DO 062-2017; 10 grounded barangays, 121 streets).** When a DO supersedes a prior DO, BIR writes both effectivity dates side by side in the per-barangay header: col 7 = prior DO's date (`1996-09-22`), col 8 = current DO's date (`2017-11-27`). `_extract_effectivity_date` returned the first regex match, the prior date, so Manila Binondo Barangay 287 through Barangay 296 anchored to 1996 even though their values live on the 2017 DO. Fixed by scanning every pattern with `finditer`, normalizing each match to ISO via a new `_date_string_to_iso` helper, and returning the raw string corresponding to the latest. The bug also recurs at smaller scale in RDO 025 Bulacan, RDO 092 Pagadian, and RDO 037 Mindoro per `audit/parser_date_mismatch_brgys.csv`; all clean at the next full reground.
  - **Inter-RDO date splice (Pio Del Pilar pattern, Makati and similar boundary-barangay cases).** When a barangay's streets span two adjacent RDOs (Makati 048 and 049 for example), `recompute_barangay_metadata` picks the dominant RDO by street count to drive `rdo_code` / `source_sheet` / `additional_rdos`. The earlier R37b refresh, separately, set `effectivity_date` to the max date across ALL surviving streets. When the secondary RDO carried a single street with a newer per-section date than every street of the primary RDO (Pio Del Pilar: 90 streets on RDO 048 DO 36-2021 dated 12/22/2021, 1 street on RDO 049 DO 35-2021 dated 1/8/2022), the brgy header rendered `DO 36-2021 · Effective: 1/8/2022`, a date from a DO the page never names. Fixed by re-tying `effectivity_date` inside `recompute_barangay_metadata` to `MAX(date)` among streets that share the primary RDO. When the primary RDO's streets carry no parseable date the existing value is left untouched so the date never gets downgraded to empty.

### Internal notes
- Three orthogonal fixes shipped on one branch (`fix/zonal-supersedes-reference-date`) so a single reground covers all three. Code surface: `agents/extractor.py` (`_extract_effectivity_date` rewritten to MAX-date pick, new `_is_column_header_band` predicate, new `_date_string_to_iso` local helper) and `dedup_streets.recompute_barangay_metadata` (Part B: primary-RDO date tie, new `metadata_effectivity_refreshes` diagnostic in the reground summary). 25 new tests across `test_metadata_recompute.py` (5 new) and `test_effectivity_extractor_v2182.py` (11 new). Targeted single-RDO regrounds on Ifugao 012 and Manila Binondo 030 verified the fix end-to-end. All 24 existing parser test modules still green.
- Discovered via an audit run on the v2.18.0 grounded artifact (`chore/flag-stale-do-dates-2010` branch): 2,655 barangays carried `effectivity_date ≤ 2010-12-31`; 232 of those had a `source_sheet` ≥ 5 years newer than their stored date, with 96.5% of those being PSGC-grounded (the inverse of the broader stale population's 90.5% ungrounded rate). The audit deliverables (`audit/stale_do_dates_2010_*.csv`, `audit/pre2000_coverage_probe.{md,csv}`, `audit/parser_date_mismatch_brgys.csv`, `audit/pre2010-investigation-findings.md`) remain on `chore/flag-stale-do-dates-2010` for the residual ~845 ungrounded pre-2000 orphan class which a future v2.19 prune pass will handle.
- Premerge review confirmed two minor caveats both documented as intentional: `_date_string_to_iso`'s format set mirrors `generate_output._parse_date` (dash and space variants of day-month-year, not slash variants, extremely unlikely to surface in BIR sheets and harmless for single-date rows since the raw string passes through); and Part B's date re-tie uses `!=` rather than `>`, so when the primary RDO is older than the displayed date the date moves backward, deliberate per the design plan, since the goal is to keep the cited DO and its date internally consistent on the page label.

## [2.18.1] - 2026-05-29

### Fixed
- **Zonal `Dataset` JSON-LD now emits accurate, ISO 8601 `datePublished` + `dateModified`.** Barangay zonal-value pages (`/tools/zonal-value/[province]/[city]/[barangay]`) previously emitted a single `dateModified` set to the BIR Department Order effective date as a human-readable string (e.g. `"May 23, 2024"` on `/leyte/ormoc-city/san-pablo`). That conflated the data's provenance with the page's freshness and used a non-ISO format, so crawlers and AI assistants read the page as unchanged for ~2 years even though the data and page are current. The Dataset block now emits both fields in ISO 8601: `datePublished` carries the DO effective date (real provenance, e.g. `"2024-05-23"`), and `dateModified` carries the page's build/regeneration date (e.g. `"2026-05-29"`). Affects all ~33K barangay pages through the single shared route block.

### Internal notes
- DO effective dates are stored in the DB as raw, inconsistent strings (`"May 23, 2024"`, `"02-Sept-06"`, `"05/31/2017"`, `"1-March-2004"`, `"16-Nov.-03"`). `parseEffectivityDate` (which already lived in the importer) was extracted to `src/shared/lib/zonal-date.ts` and is now shared by both the schema layer and the importer. It builds ISO from local day/month/year components rather than `new Date(s).toISOString()`, which in PHT shifts `"May 23, 2024"` to `"2024-05-22"` (the bug in the existing `formatSchemaDate` helper, deliberately not reused). `dateModified` reads a build-time `BUILD_DATE` env injected in `next.config.ts`, inlined into the SSG'd HTML, so it bumps exactly when pages re-render against the stable content-hash build ID. 20 unit tests added.

## [2.18.0] - 2026-05-28

### Added
- **Parser-level dedup of stale-DO orphan barangays (Pass 4.5 + 4.6 in `dedup_streets.py`).** The agentic zonal parser now drops ungrounded pre-2010 barangays that BIR has since renamed/superseded but that were leaking 10-30 year old values onto the live site. Two new passes:
  - Pass 4.5 (`prune_stale_sibling_orphan_as_barangay`): drops ungrounded brgys whose distinctive-token jaccard ≥ 0.5 matches a grounded sibling in the same city, where the sibling is ≥ 5 years newer and per-class freshness shows the orphan is uniformly stale (no shared class has orphan ≥ sibling AND at least one shared class has sibling ≥ 3× orphan). Catches Tagaytay's `MENDEZ JUNCTION` (eff 2007-10-22, BIR DO 38-07) which is the pre-rename name for what PSGC and the 2021 BIR DO call `Mendez Crossing East/West`. The page at `/tools/zonal-value/cavite/city-of-tagaytay/mendez-junction` had been serving 14-year-old residential values (P690-P4,815) alongside the modern Mendez Crossing East (P2,500-P30,500). Nationwide impact: 74 brgys / ~600 streets drop, spanning shapes like initial-expansion (`BO. BARRA` → `Barra` in Lucena, `INDL VALLEY` → `Industrial Valley` in Marikina, `P. DIAZ` → `Padre Diaz` in Bulan), range-headers (`NIOG I & NIOG II` → `Niog` in Bacoor, `LIGTONG 1 TO 4` → `Ligtong I` in Rosario), and comma-joined BIR rollup rows (Davao region's `BACULIN, BANA-O, BATAWAN...` → distinct grounded brgys).
  - Pass 4.6 (`prune_known_not_a_barangay`): drops 9 ungrounded Makati BIR annotation rows (`LEGASPI VILL`, `LEGASPI VILLAGE`, `MAKATI COMML CENTER`, `MAKATI COMMERCIAL CENTER`, `AYALA CENTER`, `SALCEDO VILLAGE`, `ARNAIZ P. DEL PILAR N/S`, `RIZAL`) via a curated `(city_slug, brgy_slug)` blocklist mirroring the `KNOWN_BIR_ZONE_LABEL_FAKES` set in `src/domains/zonal-values/lib/supabase-loader.ts:52-62`. BIR's own footnote rows in DO 23-12 explicitly say these are not barangays (e.g., row 87: "AYALA CENTER (MAKATI COMMERCIAL CENTER) IS NOT A BARANGAY BUT ONLY A PORTION OF BARANGAY SAN LORENZO"). The generic annotation-pattern classifier (v2.13.6) can't detect named-place annotations, so this curated bridge handles them until a footnote-aware extractor lands. Once the parser drops these, the app-layer mask becomes redundant and can be removed in a separate cleanup.

### Changed
- **App-layer Makati blocklist (`KNOWN_BIR_ZONE_LABEL_FAKES`) is now redundant after a reground+import.** The 9 entries in `supabase-loader.ts:52-62` previously masked stale Makati rows at the application layer (returning "Barangay Not Found" templates instead of stale values). With Pass 4.6 dropping them at the parser level, the row never reaches Supabase. The TS list stays in place until a clean reground completes; planned removal in a follow-up release.

### Internal notes
- Two rounds of adversarial `/run-premerge` review surfaced four real bugs (a critical orchestrator persistence bug where the file-write conditional missed `stale_sibling_drops` and pure in-memory tests couldn't see; the design-plan-said-grounded-sibling-but-impl-allowed-any-sibling drift; silent loss of orphan-only-classification values without diagnostic surfacing; Roman-numeral mismatch where `BARANGAY IX` vs `Barangay 1` could false-match at jaccard 0.5) plus one dead-code helper. All resolved before commit. 18 unit tests cover positive cases, false-positive guards, and one end-to-end test that round-trips a region JSON through `process_region` and asserts the file on disk was rewritten — the test class that would have caught the orchestrator persistence bug.
- Design plan: `docs/plans/2026-05-28-ungrounded-sibling-orphan-merge.md`. Investigation artifacts (scan scripts, side-by-side verify report, CSV exports) under `audit/ungrounded-stale-orphans*` and `audit/stale-eff-date-barangays*`.

## [2.17.3] - 2026-05-28

### Fixed
- Antipolo zonal value URL preserved across the Rizal region migration. The v2.17.2 deploy applied migrations 00039-00042 which moved the four Rizal cities (`city-of-antipolo`, `rodriguez`, `san-mateo`, `teresa`) from metro-manila to rizal/calabarzon. Prod was also serving `/tools/zonal-value/metro-manila/antipolo` as a working page, but that URL's data lived in OpenNext R2 cache rather than a live DB row at slug `antipolo`. Without a redirect, the URL would 404 once the cache flushed. This release adds two redirect entries covering `/metro-manila/antipolo` and `/metro-manila/antipolo/:barangay` pointing at `/rizal/antipolo`. The four `city-of-`-prefixed redirects from v2.17.0 stay in place for the post-reground future state.

### Added
- Migration 00043 (`00043_zonal_antipolo_actual_slug_fix.sql`) repoints any city row at slug=`antipolo` under metro-manila to rizal/calabarzon. Applied during this deploy and reported `moved 0 rows`, which confirms no such row exists in prod today; the migration stays for dev clones and future imports that might end up with the slug. Dual-applied against `zonal_staging` per the schema-swap contract from v2.15.0.

### Internal notes
- This release is a follow-on to v2.17.2 (the Cloudflare cost deploy that also shipped the v2.17.0 + v2.17.1 backlog). The Antipolo case surfaced when a slug-drift audit revealed prod was serving zonal data at 133 city slugs that differ from what the current parser produces (parser produces `city-of-X`, prod has `X`). The full slug-drift fix is deferred until the parser slug-stability question is investigated; this release ships only the user-visible Antipolo repair.
- Migrations 00036 (view-tracking conflict_target fix), 00037 (zonal_staging schema), 00039, 00040, 00041, 00042 also landed in this deploy's `supabase db push --include-all` since they had never been recorded as applied on remote (they had previously been applied by hand via psql per the project's historical pattern). All explicitly idempotent per their headers; the push surfaced "already exists" / "moved N rows" notices, no errors.

## [2.17.2] - 2026-05-28

### Changed
- **Cloudflare cost reduction (Top-3 fixes shipped together).** Investigation traced the $46.81 May cycle to three structural drivers: every deploy invalidated the entire OpenNext R2 cache because `NEXT_BUILD_ID` was a fresh random nanoid each build (cache key includes the buildId), then crawler/user traffic re-hydrated all 60K cached pages via full SSR renders (Workers CPU + R2 PUTs); the Supabase auth middleware called `getUser()` on every public-page request even when OpenNext served HTML straight from R2; and 2-6 deploys per heavy day compounded the cache thrash. Three structural changes target an estimated $25-30/cycle savings ($15-22 final bill).

- **Stable build ID from a hash of tracked source.** `next.config.ts` now sets `generateBuildId` to a SHA-256 of `src/`, `content/` (MDX guides + reports), `next.config.ts`, `package.json`, `package-lock.json`, `tsconfig.json`, `postcss.config.mjs`, `open-next.config.ts`. The hash is computed at build time via `git ls-files -z` + Node `fs`/`crypto` (no shell pipeline), so a deploy with no source change reuses the same build ID, R2 cache keys stay stable, and existing cached pages serve instead of being cold-rendered. A source change still flips the ID and cold-caches everything as intended.

- **Middleware matcher narrowed to authenticated routes only.** `src/middleware.ts` previously ran `updateSession()` on every request matching `/((?!_next/static|...).*)`, which fired `supabase.auth.getUser()` on 60K+ cached public pages with no session-dependent rendering. The matcher now lists only the route trees whose server components or actions actually read the Supabase session: `/admin`, `/auth`, `/claim`, `/listings`, `/profile`, `/realty` (singular). Public realty profile pages live at `/realties` (plural) and are intentionally excluded. All `/api` routes were verified to make zero `getUser()` / `createServerClient` calls and are excluded too. A drift-warning comment in the matcher tells future authors to add new server-auth'd routes to the allowlist or users on the edge of token expiry will bounce to `/login`.

- **Bundle-deploys discipline reinforced (process change, no code).** Heavy days in the May billing cycle (May 9: 3 deploys; May 26: 6 deploys) compounded the per-deploy cold-cache cost. Now that the build ID only flips on actual source changes, non-source deploys (config tweak, dep bump that doesn't alter rendered output) become free for the cache, and the existing Deploy Batching workflow in `CLAUDE.md` matters more, not less.

### Added
- **Dirty-tree assertion in the deploy script.** `scripts/setup/build-with-prod-env.sh` now runs `git status --porcelain` against the same `HASH_INPUTS` paths as `generateBuildId` before building, failing loud with "working tree is dirty in build-ID hash inputs" if either (a) an untracked file under `src/` would be invisible to the hash but bundled into the deploy (producing a stale-cache deploy that looks fresh), or (b) an uncommitted edit would produce a build ID nobody can reproduce from a `git checkout`. The two `HASH_INPUTS` lists in `next.config.ts` and the shell script must move in lockstep (cross-reference comments in both files make this explicit); a future SSOT via shared `.build-hash-inputs.txt` is noted but deferred until the list grows past ~10 entries.

### Documentation
- `CLAUDE.md` "Deploy Batching" section updated to call out the new cache-flush reality: a deploy with zero source changes no longer flushes the OpenNext R2 cache because the build ID stays stable. Workaround for pure data-only deploys (Supabase reimport with no code change) is to bundle the deploy with at least one source change (cheapest: bump a comment in any hashed file). In practice, data fixes almost always ship alongside at least one code fix in the batch.

### Internal notes
- This release pairs with v2.17.1 (SPLE cohort URL gate). Both branches went through two adversarial premerge rounds; the round-1 findings on this branch (rewrote the shell pipeline as Node `execFileSync` + `crypto`, fixed "committed source" wording, added drift warning) and the round-2 finding (added `content/` to both hash and dirty-check lists, closing the silent-stale-cache path for MDX edits) were addressed before merge. Premerge verdict on the merged state was SAFE TO MERGE with the round-2 fix in place.
- The exact savings depend on traffic volume, deploy cadence, and whether a hidden `/api/revalidate { all: true }` caller exists. If May 9's $12 DO spike repeats on the next heavy deploy day, the next branch should hunt that caller down. Otherwise the structural fixes here should land the bill in the $15-22 range and a follow-up branch can pick up the next 4 items in the cost-reduction plan (revalidate caller audit, `/api/track-view` beacon batching, `generateStaticParams` coverage expansion, observability flag).

## [2.17.1] - 2026-05-28

### Fixed
- SPLE cohort URLs (`/cohorts/april-2023-sple`, `/cohorts/june-2024-sple`, `/cohorts/june-2025-sple`) now render. The cohort URL gate `isValidCohortFormat` in `src/domains/directory/queries/hubs.ts` rejected slugs with the `-sple` suffix because its regex only matched two parts (`month-year`), so every SPLE cohort page returned 404 even though the catalog metadata (`src/shared/lib/exam-catalog.ts`), narrative copy (`src/domains/directory/data/cohort-highlights.ts`), and era classification (`src/shared/lib/broker-content.ts`) were already in place for all three SPLE batches. The regex now accepts an optional `-sple` third group.
- Cohort sort and "latest cohort" stats are now deterministic when the same month/year appears as both a regular and SPLE cohort (e.g., june-2024 and june-2024-sple). Without the tie-breaker, sort order flipped between cache refreshes and a city's "Latest cohort" widget could show either label inconsistently. Regular cohort outranks its SPLE sibling, mirroring the administrative ordering of the exam program.

### Changed
- Cohort labels now append " SPLE" for SPLE cohorts across page headers, breadcrumbs, structured data, and broker profile cohort references. `formatCohortDisplay` returns "June 2024 SPLE" instead of "June 2024" when the slug carries the `-sple` suffix; `formatCohortName` returns "June 2024 SPLE Board Exam Passers" for JSON-LD CollectionPage labels.
- Unified the three previously-divergent cohort parsers (`formatCohortDisplay` in `hubs.ts`, `parseCohort` + `formatCohortDisplay` in `format.ts`, `formatCohortName` + `formatCohortMonthYear` in `schema-helpers.ts`) behind a single canonical parser `parseCohort` in `format.ts`. The parser now enumerates full English month names explicitly (`january|february|...|december`) so URL slugs like `foo-2024` no longer parse as valid cohorts. JSON-LD labels and the URL gate share one definition of "valid slug". Broken data renders raw rather than as a plausible-looking fake label.

### Internal notes
- New vitest specs lock in the URL-gate regex (`src/domains/directory/queries/hubs.test.ts`, 14 assertions) and the JSON-LD label formatters (`src/shared/lib/schema-helpers.test.ts`, 6 assertions). Tie-break coverage for `getLatestCohort` includes the regular-vs-SPLE sibling case and ignore-garbage behavior. 564 tests pass across the suite.
- No DB schema or RLS changes; no migrations. If `/cohorts/june-2024-sple` still 404s after the next deploy, the prod `profiles` table has no rows with `exam_cohort` ending in `-sple`. That is a data-import concern separate from this release.

## [2.17.0] - 2026-05-28

### Fixed
- 58 cities filed under the wrong region by a cross-region guard in the agentic parser that was over-firing on legitimate PSGC-grounded matches. The guard at `scripts/agentic-parser/generate_output.py:merge_into_regions()` exists to drop the Tagaytay/Ormoc class of leaks (RDO 89 in Eastern Visayas globally-matching "TAGAYTAY" to Cavite via the grounder's `global` tier and routing Leyte data into Cavite). Its shape is "if PSGC region differs from RDO region, drop the grounding," but that same shape also dropped legitimate matches where BIR's RDO structure deliberately covers cross-region LGUs. Two clusters were caught: (1) the 4 Rizal LGUs City of Antipolo (15 brgys / 948 streets), Rodriguez (11/250), San Mateo (14/419), and Teresa (9/119) carried by RDO 045 Marikina, an NCR RDO whose grounder pool already expands to Rizal/Bulacan/Cavite/Laguna via `METRO_MANILA_ADJACENT_PROVINCES` in `agents/grounding.py`; the guard wiped the calabarzon grounding and the 4 cities ended up under metro-manila with a slug-as-psgc fallback. (2) The 54 BARMM cities served by zamboanga-peninsula RDO 094 Basilan and RDO 096 Tawi-Tawi (15 cities) plus northern-mindanao RDO 102 Marawi/Lanao del Sur (39 cities); PSGC files all BARMM under region 19 which this codebase maps to soccsksargen (where Maguindanao N/S already live post-migration 00035). The 10 other Rizal cities (Cainta, Taytay, Angono, Baras, Binangonan, Cardona, Jala-Jala, Morong, Pililla, Tanay) served via RDO 046 Cainta-Taytay were always correct because RDO 046's manifest already says `region: calabarzon`, so the guard never fired on them. This release adds an explicit `_ALLOWED_CROSS_REGION_GROUNDINGS` whitelist in `generate_output.py` mirroring the grounder's adjacency intent: `metro-manila` is allowed to ground into calabarzon and central-luzon, `zamboanga-peninsula` and `northern-mindanao` are allowed to ground into soccsksargen. The Tagaytay/Ormoc defense stays intact because eastern-visayas has no whitelist entry, so global-tier leaks are still dropped. Negros Oriental (30 cities under RDO 079) intentionally not whitelisted: PSGC files it under region 18 (NIR, abolished by E.O. 38 in 2017 when Negros Oriental went back to Central Visayas administratively), and the cleaner fix there is a per-province `PSGC_REGION_MAP` refactor rather than a whitelist entry that would route 30 cities to Western Visayas listings against admin reality. Tracked as a known divergence in the validator with explicit follow-up notes; the cross-region guard correctly keeps Negros Oriental in central-visayas.

### Added
- Companion data migrations to mirror what the next reground will produce, so cached URLs and DB queries stop misfiling Rizal and BARMM before the reground lands. `supabase/migrations/00039_zonal_rizal_region_backup.sql` snapshots the 4 Rizal cities' current `province_id` into `_zonal_cities_region_backup_20260527`. `supabase/migrations/00040_zonal_rizal_region_fix.sql` repoints the 4 cities to `calabarzon/rizal` via slug-based UUID lookups (no hardcoded prod UUIDs, per the v2.10.2 / migration 00035 lesson). `supabase/migrations/00041_zonal_barmm_region_backup.sql` snapshots the 3 BARMM provinces basilan, tawi-tawi, lanao-del-sur into `_zonal_provinces_region_backup_20260528`. `supabase/migrations/00042_zonal_barmm_region_fix.sql` moves those 3 province rows from zamboanga-peninsula and northern-mindanao to soccsksargen; the 54 cities under them follow by parent-key cascade and need no per-city UPDATE. All four migrations dual-apply against `zonal_staging.zonal_*` per the schema-swap contract introduced in v2.15.0; `scripts/check-zonal-dual-apply.sh` passes clean. Migrations are idempotent on re-run (WHERE `<>` target guards plus ON CONFLICT DO NOTHING on backups).
- `src/shared/config/rizal-region-migration-redirects.ts` plus wiring in `next.config.ts` for 8 308-permanent redirects covering the 4 Rizal cities' old URLs under `/tools/zonal-value/metro-manila/...` plus their `:barangay` wildcards. BARMM URLs need no redirects because the URL pattern is `/tools/zonal-value/{province_slug}/{city_slug}` and the BARMM province slugs (basilan, tawi-tawi, lanao-del-sur) don't change; only the region the city appears under in listing pages and breadcrumbs shifts.
- `scripts/agentic-parser/test_cross_region_guard.py` (new, 7 tests) exercises the guard at the merge layer: Rizal cities on RDO 045 pass through, Tagaytay/Ormoc-style cross-region leak still dropped, Bulacan on NCR RDO passes through (central-luzon side), Cainta on RDO 046 baseline unaffected, Basilan on zamboanga-peninsula RDO 094 passes (BARMM), Lanao del Sur on northern-mindanao RDO 102 passes (BARMM), Negros Oriental on RDO 079 still drops (pinning the current deferral policy). The original resolver-level test `test_resolve_city_region.py` could not catch this class because the guard runs upstream of `_resolve_city_region` and erases the input the resolver would have decided on correctly; the new test sits at the same layer as the guard. `test_resolve_city_region.py` itself gains 8 cases (4 Rizal-on-RDO-045, 3 BARMM, 1 Negros Oriental policy pin) so both layers stay covered.
- A new C36 validator check in `scripts/agentic-parser/validate_province_attribution.py` that catches the broader class: ungrounded cities (psgc_code is the slug, not a 10-digit PSGC code) whose grounded barangays all sit in the same off-region province. C35 alone could not see this class because it skips non-numeric psgc_codes (line 74). C36 walks the barangays under each ungrounded city, counts which PSGC region they collectively point to, and flags when 90%+ of them agree on an off-file region. A `_KNOWN_C36_DIVERGENCES` set tracks expected noise (currently only Negros Oriental's central-visayas to western-visayas pair, pending the per-province `PSGC_REGION_MAP` refactor) so the validator can gate regrounds against new regressions while staying quiet about the deferred case. A `_C36_MIN_BARANGAY_COUNT = 2` threshold suppresses single-barangay false positives like the city-of-sagay case (which was actually the guard correctly dropping a Tagaytay/Ormoc-style global-tier false match; the original `_KNOWN_C36_DIVERGENCES` list had incorrectly lumped Sagay with the real bugs).

### Internal notes
- Sequencing: parser fix is the source-of-truth change that makes future regrounds correct; migrations 00040 and 00042 mirror what the next reground will produce so live URLs work in the meantime. Without the migrations, prod stays on its current misfile until the next reground completes (~20-40 min reground + import + cache-flush deploy). With the migrations applied first and the parser fix shipped, the next reground will re-import the same rows into the same shape and the migration is silently idempotent. Order doesn't matter operationally.
- Premerge findings (all minor, non-blocking): (1) `zonal_cities(province_id, slug)` and `zonal_provinces(region_id, slug)` are UNIQUE; the migrations rely on WHERE-clause idempotency rather than a defensive `EXCEPTION WHEN unique_violation` block. None of the moving slugs (city-of-antipolo, rodriguez, san-mateo, teresa under rizal; basilan, tawi-tawi, lanao-del-sur under soccsksargen) collide with existing entries on prod. (2) `_C36_MIN_BARANGAY_COUNT = 2` is intentionally generous; a genuinely-misrouted city with only 1 grounded barangay would slip past. All 58 cities in this fix have 9+ brgys, so the threshold catches the in-scope class. (3) Negros Oriental policy is deferred but documented; the redirects file has no entries for the eventual Negros move, so the per-province refactor PR will need to add them itself. (4) Rollback instructions are header comments in 00039 and 00041, not standalone `rollback-XXXXX.sql` scripts; acceptable for a 4-city / 3-province blast radius.
- Operational follow-ups for the next reground + import: the C36 violations report should drop from 56 to 0 in metro-manila + zamboanga-peninsula + northern-mindanao (the 30 Negros Oriental warnings stay until the per-province refactor); the 4 Rizal slugs disappear from `metro-manila.json` and surface in `calabarzon.json` with real PSGC codes (0405802000, 0405808000, 0405811000, 0405814000) instead of slug-as-psgc; the 54 BARMM cities consolidate under soccsksargen alongside Maguindanao N/S; users reaching the old `/tools/zonal-value/metro-manila/city-of-antipolo` family get a 308 to `/rizal/...`; BARMM URLs continue to resolve at their existing `/basilan/...`, `/tawi-tawi/...`, `/lanao-del-sur/...` paths.
- This release ships parser code, 4 migrations, 7 new merge-guard tests, 8 added resolver test cases, new C36 validator coverage, 8 redirects, and documentation. The visible improvement for Rizal takes effect at the next deploy once migration 00040 has applied (cache-flush deploy required since the URL plumbing is in `next.config.ts`); the BARMM improvement takes effect at the next reground and reimport since the migration 00042 province move shifts where queries land but the underlying cities still hold their slug-as-psgc until reground.
- Dual-apply contract from v2.15.0 is exercised here for the first time across two migrations; both 00040 and 00042 ship PHASE C blocks that mirror PHASE B against `zonal_staging` and gracefully no-op when the staging schema is empty (fresh local) or the staging province rows don't exist yet.

## [2.16.5] - 2026-05-27

### Fixed
- The 582 barangays still rendering empty effectivity dates after the v2.16.4 RDO 102 MM-DD-YYYY fix. Probed one source RDO per geographic concentration (western-visayas 332, ilocos-region 58, soccsksargen 41, northern-mindanao 29) and found four distinct BIR layout variants, all of which now recover via small targeted patches in `scripts/agentic-parser/agents/extractor.py`. (1) RDO 071 Kalibo Sheet 6 (`DO 010-2021`) misspells "Effectivity" as "Effrectivity" (extra R between EFF and E) on 130 per-section header rows; the v2.16.4 substring guard accepted only `EFFECTIV` and `EFFECIV`, so those 130 dates dropped silently — and the 208 dateless peer barangays in the same sheet that would inherit via `ctx.effectivity_date` propagation stayed blank too. Adding `EFFRECTIV` to the substring guard plus matching updates in `_clean_location_name`'s strip regex and `_extract_header_value`'s skip list recovers all 338 RDO 71 brgys (130 direct + 208 via ctx). (2) RDO 001 Laoag Sheet 8 (`DO 64-17`) writes per-section dates as `22-Dec.-17` with a period between the month abbreviation and the second dash; the existing pattern's `\w*` after the month didn't consume the period, so the row matched nothing. The pattern now allows an optional `\.?` between the month and the dash. (3) RDO 111 Koronadal Sheet 1 (`DO 78-94`) writes per-section dates as `09-28--94` with two consecutive dashes between day and year; the existing pattern required a single dash. A one-shot `_MULTI_DASH_RE.sub("-", row_text)` collapse runs after the substring guard passes, so date strings like `09-28--94` normalize to `09-28-94` before regex matching and downstream `_parse_date` handles them via the existing `%m-%d-%y` format. The collapse is scoped to rows that already contain `EFFECTIV`/`EFFECIV`/`EFFRECTIV`, so it cannot accidentally normalize unrelated cells. (4) RDO 101 Iligan Sheet 2 (`DO 6-95`) uses a multi-barangay BARANGAY header (a single header naming five-to-twenty barangays separated by commas across continuation rows, producing a slug like `alegria-babalaya-babalayan-townsite-binuni`) immediately followed by a MUNICIPALITY row that carries the effectivity date: `MUNICIPALITY: BALO-I | Effectivity Date | 1995-04-19`. The city handler's four return branches (MUNICIPALITY single-cell with colon, `MUNICIPALITY OF`, `CITY/MUNICIPALITY`/`CITY :` labels, and bare city header) used to set `ctx.city` and return without calling `_extract_effectivity_date(row)`, so the date never reached the active brgy ctx. All four branches now harvest same-row dates before returning. Same shape applies to RDO 109 Tacurong and RDO 111 Koronadal's multi-brgy headers. Real-source probe on the four sample sheets: RDO 71 Sheet 6 went from 338 dateless barangays to 1 (a classification-as-brgy noise row unrelated to this fix), RDO 1 Sheet 8 from many to 1, RDO 101 Sheet 2 22/22 recovered, RDO 111 Sheet 1 29/29 recovered. The visible improvement takes effect on the next zonal reground and reimport. The RDO 110 `Sarangani Province` summary tab (13 brgys with no DO references anywhere in the sheet body) is deferred — would need NOTICE-tab cross-referencing for a 13-brgy recovery, not worth the complexity for v2.16.5.
- The page-render layer's `ZonalCitySearch.tsx` component on barangay pages still showed only 7 of the 10 BIR zonal value classifications. The other three — industrial (already wired but undocumented), institutional (BIR code `X`), and government_land (BIR code `GL`) — were correctly parsed by the agentic parser, stored in the production database, and exposed in `ZonalValues` types and the Supabase loader as of earlier releases. Only the UI plumbing was missing. Forbes Park (Makati) has an institutional row in its `DO 38-2021` source at PHP 369,000 per sqm sitting in the production database since the v2.16.4 reground, but the table on `/tools/zonal-value/metro-manila/city-of-makati/forbes-park` silently dropped that row. This release extends `ZoneRow` in `src/domains/zonal-values/queries/city.ts` with `institutional` and `governmentLand` fields, populates both in `flattenZones` (city query) and `flattenBarangayStreets` (barangay query), adds `showInstitutional` and `showGovernmentLand` conditional columns and props to `ZonalCitySearch.tsx`, extends the `hasAnyValue` check to include both fields, and derives the show-flags on the barangay page from `streets.some(z => z.institutional !== null)` and `streets.some(z => z.governmentLand !== null)`. The city page is unaffected — it renders summary `barangayList` rows from a different query path. Headers read `Institutional` and `Govt Land`; the columns only render when at least one street in the barangay has a non-null value, so brgys with no `X` or `GL` data show no change.

### Added
- `scripts/agentic-parser/test_v2165_effectivity_recovery.py` — 10 unit tests covering each of the four layout variants (Effrectivity typo, dot-dash separator, double-dash separator, city-row date harvest after multi-brgy header), the no-date-still-sets-city regression case, and end-to-end round-trips through `generate_output._parse_date` for the three new date formats. Full 22-file agentic parser test suite continues to pass.

### Internal notes
- The `scripts/validate-zonal-staging.ts` barangay-count range hotfix flagged in the v2.15.0 cutover memory had already shipped in commit `768ed64` — the validator's `barangays: { min: 36000, max: 42000 }` matches actual prod numbers since v2.14.0 (~38,879 to 39,093). No code change needed; documenting here to close the loop. The `--skip-validate` workaround mentioned in earlier release notes is no longer required.
- The Effrectivity typo handler is intentionally loose — `EFFR?E?C?TIV\w*` in `_clean_location_name` also matches `EFFTIV`, `EFFETIV`, `EFFCTIV`. Premerge round flagged this as a minor permissiveness concern; the risk of false-positive against a real Philippine place name is effectively nil (no PSGC entry starts with EFF…TIV), but worth noting for future maintainers.
- Sister-RDO sweep deferred: the RDO 110 `Sarangani Province` summary tab and similar legacy no-DO-in-sheet tabs in soccsksargen would need a NOTICE-tab cross-reference mechanism to date their brgys. ~13 brgys nationwide fall in this class — out of scope for v2.16.5. Will revisit if a future probe surfaces a broader pattern.
- The dual-apply contract introduced in v2.15.0 is not exercised here — this release adds no migrations.
- This release ships parser code, UI plumbing, tests, and documentation; the visible barangay-table column improvement takes effect at the next deploy (no DB change required since the data is already there), and the effectivity-date improvement takes effect on the next zonal reground and reimport.
- CLAUDE.md gains a "Premerge Convention" section: every `/run-premerge` recommendation must now include the exact worktree path and branch the new session should open in, so the assistant no longer needs to be asked "which worktree?" each time.

## [2.16.4] - 2026-05-27

### Fixed
- Barangay zonal value pages displaying stale Department Order labels in their header. Forbes Park (Makati) read `DO 135-91 · Effective: 1992-07-31` at the top of its page despite every surviving street being from `DO 38-2021` at PHP 338,000 per sqm residential — modern 2021 prices under a 1991 DO label. Imus barangays Anabu I-A, Bayan Luma I, Medicion I-A and ~325 others nationwide read `DO 39-07` or similar headers while serving 2021 data. The street values themselves were correct (v2.16.2's R37b coverage supersession dropped the older-DO rows); the brgy-level `rdo_code`, `rdo_name`, `source_sheet`, and `additional_rdos` metadata that drives the header label was written pre-dedup by `generate_output._aggregate_barangay_rdo` and never refreshed after R37b dropped its older counterpart rows. If a barangay had 50 streets from RDO 049's 1991 DO and 24 from RDO 050's 2021 DO at cross-RDO merge time, the dominant-count algorithm picked 049 as primary; R37b then dropped the 50 older rows leaving only the 24 from RDO 050, but the brgy metadata still pointed at RDO 049. This release adds a post-dedup recompute pass in `scripts/agentic-parser/dedup_streets.py` (`recompute_barangay_metadata`) that mirrors the pre-dedup aggregator's tiebreaker (-count, -do_year, code) but operates on POST-R37b surviving streets. Wired into `process_region` AFTER all dedup/prune passes complete and BEFORE `strip_internal_fields` removes the source_rdo_code / do_year / source_sheet scaffolding the recompute reads. The same change adds a `metadata_refreshes` counter to the dedup_streets summary (2,649 brgys nationwide had their metadata corrected on the v2.16.4 reground), and adds `or metadata_refreshes` to the file-write trigger so a region whose only change is a metadata refresh still gets persisted. Forbes Park now reads `DO 38-2021 · Effective: Dec. 22, 2021` (after this release also unlocks the date plumbing, below).
- The 1,177 barangays in RDO 102 (Marawi City / Lanao del Sur / BARMM, covering 53 municipalities including Amai Manabilang, Balindong, Buadiposo, Ditsa-an Ramain, Ganassi, Madalum, Madamba, Marogong, Masiu, and others) showed empty effectivity dates on their zonal value pages. The dates were actually in the BIR sheet: per-section `Effectivity Date | 12-15-2020` rows immediately below each `BARANGAY: AMBOLONG` header. The agentic parser's `agents/extractor.py:_DATE_PATTERNS` had four regexes covering month-name formats, ISO `YYYY-MM-DD`, and `M/D/Y` with slashes — none matching `MM-DD-YYYY` with dashes. So `_extract_effectivity_date` returned empty for all 1,177 RDO 102 barangays, and the brgy-level `effectivity_date` field stayed `null` all the way through to the database and the rendered page. This release adds a fifth regex `\b(\d{1,2})-(\d{1,2})-(\d{2,4})\b` to `_DATE_PATTERNS` with word-boundary anchors so it doesn't match parts of longer numbers or the tail of the ISO `YYYY-MM-DD` pattern (which sits earlier in the list and wins for ISO strings). The mirroring change adds `%m-%d-%Y` and `%m-%d-%y` to both `generate_output._DATE_FORMATS` and `dedup_streets._DATE_FORMATS` so date comparisons agree across the pipeline. Per the 2026-05-20 `prompts/2026-05-20-zonal-do-date-investigation-handoff.md` and `memory/project_zonal_do_date_fixes.md`, this is the "future parser session" that the prior date-format work explicitly punted on. Same shape as v2.16.3's Bohol column-header trap — small extractor patch plus matching format-list additions. Nationwide brgys with empty effectivity_date drop from approximately 2,142 (per the pre-fix Investigation 1 baseline) to 582, a 1,560-brgy improvement; remaining concentrations sit in western-visayas (332), ilocos-region (58), soccsksargen (41), and northern-mindanao (29) and likely use yet another date-layout variant — tracked for v2.16.5.
- The BIR `Effecivity` typo (missing the second T) in RDO 050 Sheet 9 (`DO 38-2021`) and similar Makati sheets caused the extractor to silently skip the per-section effectivity date row, leaving Forbes Park, Pinagkaisahan, Dasmariñas, and likely dozens of other Makati barangays on a stale cross-RDO-merge date inherited from the older DO 135-91. The `_extract_effectivity_date` substring check `if "EFFECTIV" not in row_text.upper()` failed against `EFFECIVITY` (missing the T between EC and IV), so the date `Dec. 22, 2021` sitting in column 3 of row 1489 never reached the barangay. Bel-Air looked correct on the page (`1/8/2022`) only because it gets the date from RDO 049 where the spelling is right; barangays whose ONLY source was the typo'd sheet stayed broken. This release tolerates the typo by also accepting the `EFFECIV` substring; `EFFECIV` is a strict subset of correctly-spelled `EFFECTIVITY` so this doesn't false-fire on properly-spelled rows. Post-fix Forbes Park reads `effectivity_date = Dec. 22, 2021`; same fix unlocks Pinagkaisahan, Dasmariñas, and other Makati DO 38-2021 brgys whose date sources are typo'd. Bel-Air's metadata is unchanged (already correct via its other source RDO).

### Added
- `scripts/agentic-parser/test_metadata_recompute.py` — 9 unit tests covering the Forbes Park anchor shape (winners all from one DO, primary flips to that DO), mixed-winners (additional_rdos populated correctly), single-source no-op, no-streets edge, count/year/code tiebreaker (both rungs), partial-missing source_rdo_code handling, and idempotency under double-run.
- `scripts/agentic-parser/test_mm_dd_yyyy_dates.py` — 10 unit tests covering the MM-DD-YYYY round-trip from extractor through both `_parse_date` and `_to_iso`, no-regression on the existing 4 date patterns, ISO not mis-matched as MM-DD-YYYY, and the BIR `Effecivity` typo tolerance.

### Internal notes
- This release ships parser code, two test suites, and an audit script; the visible header-label improvement takes effect on the next zonal reground and reimport. All 19 existing parser test suites continue to pass — `recompute_barangay_metadata` runs strictly AFTER all dedup/prune passes (Pass 0 R37b coverage supersession + Pass 1 row dedup + Pass 2 subdivision prune + Pass 3 annotation prune + Pass 4 legacy short-form + Pass 5 stale-DO merge) and BEFORE `strip_internal_fields`, so downstream consumers see the same row shape they always did.
- Two premerge rounds. Round 1 covered Part A + Part B; round 2 (after the Effecivity typo commit) confirmed SAFE TO MERGE for all 4 commits with three minor non-blocking findings (no-counts contract divergence between recompute and pre-dedup aggregator — theoretical only; city-level RDO metadata still pre-dedup — out of scope for v2.16.4; one-off audit script has a hardcoded path).
- Out of scope and tracked for v2.16.5: the page-render layer's `ZonalCitySearch.tsx` component only shows 7 of 10 classification columns (residential, commercial, agricultural, general_purpose, parking_slot, residential_condo, commercial_condo). The other three — industrial, institutional, government_land — are correctly parsed and stored in the database but never rendered on the public page. Forbes Park has an `Institution / School / Embassy` row at `institutional: PHP 369,000 per sqm` in its DO 38-2021 source and in the production database, but the table currently hides it. v2.16.5 will add the missing three columns plus their show/hide flags.
- The sister-RDO scan for similar effectivity-date extraction misses (western-visayas, ilocos-region, soccsksargen, northern-mindanao concentrations totaling roughly 460 brgys) is tracked under the v2.16.5 follow-up; the layout variants probably differ from RDO 102's MM-DD-YYYY pattern and need their own probes.
- The dual-apply contract introduced in v2.15.0 is not exercised here — this release adds no migrations.

## [2.16.3] - 2026-05-27

### Fixed
- Bohol barangay zonal value pages trapped on 2002 prices despite 2022 and 2024 Department Orders being present in our spreadsheet stash. The full 48 municipalities of Bohol (under RDO 84 Tagbilaran City) plus Calasiao under RDO 4 (Central Pangasinan) had been rendering their pages off `DO 045-02` (Dec 28, 2002) values even though `DO 20-22` (May 14, 2022) and `DO 043-2024` cover the same barangays in BIR's newer sheets. The newer-DO data lived in 1,167 source rows but landed in phantom municipality-level slugs of the shape `all-barangays-of-tagbilaran-city`, `all-barangays-of-inabanga`, etc., holding 2,525 stranded street rows across the 49 phantom slugs that no real barangay page could ever read. Root cause: BIR's newer Bohol sheets emit a column-header row immediately after each barangay header reading `STREET NAME/BARANGAY  SUBDIVISION/CONDOMINIUM | VICINITY | CLASSIFICATION | 1ST REVISION ZV/SQM`. The agentic parser's `extract_location` did a substring match for `BARANGAY` against the row text; the literal token `BARANGAY` appears inside the column-header phrase `STREET NAME/BARANGAY`, so the match fired one row after the real barangay header had set `ctx.barangay = "EAST POBLACION"` (or "ILAUD (POBLACION)", or whichever section). The substring match then passed the row to `_extract_header_value`, which greedily took the next non-empty cell (`VICINITY`) as the barangay name, clobbering the real context. `VICINITY` is in the grounder's wildcard allow-list (`_is_wildcard_entry` at `agents/grounding.py:204-211`), so every subsequent data row got routed to the municipality-wildcard slug `all-barangays-of-{city}` with the municipality PSGC code instead of the real barangay. This release adds a `_is_column_header_row` discriminator in `scripts/agentic-parser/agents/extractor.py` that rejects rows whose cell 0 contains both `BARANGAY` and `STREET`, or whose cell 1 is the literal `VICINITY` with cell 2 or 3 carrying classification or ZV column headers. The guard runs immediately after `_is_data_row` in `extract_location`, so any row that already qualifies as a value row passes through untouched and the column-header row is now silently skipped. Nationwide probe (`audit/bohol-column-header-leak-probe.py`) confirms only two RDOs hit this trap: RDO 84 Bohol with 1,165 trap rows across Sheets 5 and 6, RDO 4 Calasiao with 2 trap rows in Sheet 12. Eighty-eight other RDOs have a similar `VICINITY | CLASSIFICATION` column-header layout but their col 0 reads `STREET NAME` or `STREET / SUBDIVISION` without `BARANGAY`, so they never tripped the original substring match and remain unaffected by the new guard. Expected impact on the next reground: ~49 phantom municipality-wildcard slugs disappear from the grounded artifact, the 2,525 stranded street rows re-attach to ~1,150 real barangay slugs across Bohol and Calasiao, and the existing R37b/R37c coverage supersession shipped in v2.16.2 then cascades — the 2002 `DO 045-02` rows that were also published in the same barangay get dropped in favor of the 2022/2024 data, dropping Bohol's "frozen on 2002" cluster from the old-DO cluster (an audit-side count of 3,283 brgys nationwide whose winning DO is itself pre-2010 shrinks to roughly 2,680).

### Added
- `scripts/agentic-parser/test_column_header_row_fix.py` — 13 unit tests covering all three observed trap variants (Bohol Sheets 5 and 6, RDO 4 Calasiao Sheet 12), confirming real barangay headers from both sheets are not flagged, data rows including ones with `BARANGAY` inside vicinity text are not flagged, municipality headers are not flagged, the end-to-end `extract_location` regression case where `ctx.barangay` must stay at `EAST POBLACION` across the column-header row, and the next-barangay-header-still-works guard. All 9 existing parser test suites continue to pass.
- `audit/phantom-multi-brgy-concat.py` and `audit/bohol-column-header-leak-probe.py` — two re-runnable diagnostic scripts plus four findings documents (`audit/bohol-rdo-84-root-cause-2026-05-27.md`, `audit/bohol-rdo-84-quantification-2026-05-27.md`, `audit/phantom-multi-brgy-concat-findings-2026-05-27.md`, original Bohol hypothesis preserved at `audit/bohol-rdo-84-format-bug-findings-2026-05-27.md`). The multi-brgy concat findings doc quantifies a second phantom class still to fix (124 HIGH and 456 MEDIUM concat phantoms nationwide where BIR DOs use a single `BARANGAYS:` header naming 6 or 25 barangays across 5 continuation rows, and our parser captures only the first row, silently dropping the continuation barangays).

### Internal notes
- This release ships parser code, a unit test, and audit scripts; the visible data improvement takes effect on the next zonal reground and reimport. Until then the on-disk grounded JSON is unchanged and the affected Bohol and Calasiao pages render the same as v2.16.2.
- Earlier hypothesis-vs-reality contrast preserved in the audit folder: the initial finding doc proposed a 50-200 line column-layout dispatcher to teach the extractor a new 4-column header format. Live-tracing `extract_location` against the failing rows broke that hypothesis in minutes — the real barangay header row was already parsing correctly; the bug was the column-header row one line later that re-fired the substring match. The corrected root-cause walkthrough at `audit/bohol-rdo-84-root-cause-2026-05-27.md` documents the trace.
- Premerge verdict: SAFE TO MERGE with three MINOR items, none blocking. All 19 parser test suites pass; three-way merge dry-run is clean against v2.16.2's `effectivity_refreshes` write trigger; the discriminator's belt-and-suspenders second clause (cell 1 == `VICINITY` plus classification/ZV in cells 2-3) is broader than strictly needed but verified safe — those rows were already no-ops in `extract_location` (they fell through every label loop without matching).
- Out of scope and tracked: the multi-barangay comma-concatenation phantom class quantified in `audit/phantom-multi-brgy-concat-findings-2026-05-27.md` is a separate parser fix (extractor-side header splitter for multi-row `BARANGAYS:` continuation rows). The follow-up worktree at `rendir-phantom-brgy/` still carries those findings and scripts pending a future version bump.

## [2.16.2] - 2026-05-27

### Fixed
- Stale older-Department-Order rows leaking into barangays whose newer DO has authoritative coverage. The previous row-level merge keyed each value on `(city, barangay, street_normalized, vicinity_normalized, class_code)` and let any older-DO row survive whose normalized slug did not appear in the newer DO. The legal authority on this is clear: the Supreme Court in *CIR v. Aquafresh Seafoods* (G.R. No. 170389, 2010) held that the zonal valuation existing at the time of the sale should be taken into account, and BIR Ruling No. 041-2001 lists the within-schedule fallbacks (`ALL OTHER STREETS`, adjacent barangay of similar conditions) for streets not individually listed in the current schedule — older Department Orders are not among those fallbacks. The old row-grain merge let older rows linger anyway: Anos in Los Baños carried `CARBERN SUBD` at PHP 550 per sqm and `BARANGAY ROAD` at PHP 750 per sqm sourced from `DO 8-91` (1991, RDO 057 Biñan, West Laguna) alongside the DO 059-23 (Oct 13, 2023, RDO 056 Calamba) data that covers the barangay; Quezon City's Tandang Sora carried 89 leaking rows from `DO 008-2020` against `DO 037-2024`; Bel-Air in Makati carried 55 rows from `DO 35-2021` against `DO 38-2021` in the same year; Masambong (QC) carried a 29-street `SAN JOSE` vicinity cluster flat at PHP 2,500 from `DO 29-93` (RDO 028) against a 2024 DO 033-2024 that already covered the barangay. This release adds a new first pass to the zonal parser (`coverage_supersession_pass` in `scripts/agentic-parser/dedup_streets.py`) that operates at `(city, barangay)` grain before the existing row-level dedup. For every barangay, the pass identifies the winning Department Order (newest year contributing rows after R45 footnote exclusions) and drops every row whose source DO is older than the winning DO; the existing R37-R40 row-level merge (vicinity supersession, equal-effectivity MAX selection, etc.) then runs on the survivors with its rules unchanged. The default same-year tiebreaker is `strict_year` (per spec R37c.1) — two same-year DOs covering one barangay both survive Pass 0 and fall through to the existing row-level dedup, so 91 Bel-Air-class rows from `DO 35-2021` stay alive next to `DO 38-2021` pending a BIR-domain confirmation that DO 38-2021 is a full re-issue rather than a partial amendment; an alternative `by_source_sheet` strategy is implemented and unit-tested for a future flip if the BIR-domain answer comes back the other way. Nationwide impact on the next reground: 12,070 row drops across 2,648 barangays. Top regions Central Luzon 4,960, Metro Manila 4,249, Calabarzon 2,017, Central Visayas 713. Dominant leak ages 1993 (3,908 rows, the 1993 NCR-wide DO that was still surviving in most QC and Manila barangays), 2009 (2,040), 2005 (2,006), 2007 (1,848). Visible effect on the affected pages: stale rows disappear, the page's apparent floor value rises to the current schedule's actual minimum, and any user who searches for a street that the current DO does not individually list resolves through the within-schedule fallback (the page's `ALL OTHER STREETS` catchall plus vicinity) rather than to a 32-year-old value.
- Stale `effectivity_date` rollup on barangays whose cross-RDO merge picked an older Department Order's per-section date. Pinagkaisahan in Makati read "Effectivity Date: 1992-07-31" on its zonal value page despite carrying 2021 streets, because the cross-RDO merge in v2.16.0 chose the older DO's parseable date over the newer DO's empty per-section row. The new pass now refreshes `brgy.effectivity_date` to the winning DO's date when surviving winners carry a parseable date; when they do not, a separate `effectivity_stale_no_refresh` counter surfaces the count for follow-up (429 brgys in metro-manila on the current artifact — the page would otherwise show an older-DO label on what are now newer-DO street values). The refresh fires even when no rows are dropped (single-DO barangay whose rollup was stamped with a stale date upstream), and the file-write trigger correctly persists the refresh-only case.
- `do_year=0` rows from BIR DOs predating 1990 (the `DO 10-89`, `DO 26-89` family) were treated as having no parseable year and skipped by the supersession comparison, leaving 35 metro-manila rows in Manila's barangay-649 and barangay-897 visible alongside 2017 DO data. The new `_effective_do_year` helper re-scans the source sheet name for a pre-1990 token; matches synthesize year 1989 (so the row drops against any newer DO, which is the correct outcome — a 1989 row next to a 2024 DO is stale by definition); non-matches return `None` (so the row is preserved when the year is genuinely unknown, since dropping it would be silent data loss). The same helper is used by the new `validate-c33-coverage-supersession.py` validator so audit results agree with the parser's behavior.

### Added
- `scripts/agentic-parser/validate-c33-coverage-supersession.py` — exits 1 if any post-fix row violates the supersession rule for its barangay's winning DO. Currently exits 0 (zero violators) against the grounded artifact, becoming a permanent regression gate on future regroundings.
- `scripts/agentic-parser/validate-c34-orphans.py` — non-fatal reporter for phantom barangays (`psgc=None`). Surfaces 3,834 phantoms nationwide today; resolution is a separate follow-up class (see Internal notes).

### Internal notes
- This release ships parser code, validators, and tests; the visible data improvement takes effect on the next zonal reground and reimport. Until then the on-disk grounded JSON is unchanged and the page renders the same as v2.16.1.
- 18 unit tests added under `scripts/agentic-parser/test_coverage_supersession.py` covering the canonical Anos and Masambong cases, the phantom-barangay-only-old-DOs case, both same-year tiebreaker strategies, do_year=0 disambiguation (pre-1990 floor vs parser failure), the Pinagkaisahan effectivity refresh, the refresh-fires-without-drops regression case, and the stale-no-refresh flag invariants. All existing parser tests (`test_all_lots_fix.py`, `test_subdivision_as_brgy_fix.py`, `test_legacy_short_form_fix.py`) continue to pass — the new Pass 0 runs strictly before the existing Pass 1 (`dedup_barangay_streets`) and only reduces `brgy.streets` cardinality, so downstream passes see the same row shape they always did. Four premerge rounds (the round-3 finding caught a missed file-write trigger for single-DO refresh-only barangays; the round-4 verdict was SAFE TO MERGE).
- Out of scope and tracked separately: a phantom-barangay class where newer-DO data lives under a different slug than the older-DO data on the same physical area (Makati's `legaspi-village` vs `san-lorenzo` shape; Bohol's `all-barangays-of-X` municipality-level slugs trapping newer-DO data behind a Structure-Agent header-format failure; sub-area / sitio / pre-redistricting BIR names in the BARMM region that don't match modern PSGC; multi-barangay comma-concatenation header rows that glue 6 or 20 barangays into one phantom slug). Together this class accounts for 3,283 brgys (8.3% of all barangays nationwide) whose winning Department Order is itself pre-2010, including the entire RDO 84 Bohol coverage that BIR last refreshed in DO 045-2002 plus the newer DO 043-2024 / DO 20-22 / DO 33-20 sitting in our spreadsheet stash but trapped behind the parser failure. The follow-up worktree at `rendir-phantom-brgy/` carries the audit scripts and findings.
- The dual-apply contract introduced in v2.15.0 (any change to a `public.zonal_*` table must also apply to `zonal_staging.zonal_*`) is not exercised here — this release adds no migrations.

## [2.16.1] - 2026-05-26

### Fixed
- Stale 1993-era zonal value rows surfacing on 2024 pages. Several Quezon City barangay pages were rendering both their current Department Order's prices and orphaned rows from the 1993 BIR DO 29-93 schedule under district-rollup vicinity labels (NOVALICHES, BAGO BANTAY, MURPHY, CUBAO, SAN JOSE, LA LOMA, CAPITOL, BALINTAWAK, QUADRANGLE, CENTRAL). The 1993 rows showed residential floor values as low as PHP 1,200 to PHP 2,500 per sqm next to the modern rows at PHP 16,000 to PHP 200,000 per sqm on the same page, dragging visible floors to misleading levels. Kaligayahan had 17 stale rows including bare `ZABARTE SUBD` at PHP 1,200 alongside its modern counterpart `NORTH ZABARTE SUBD (fmly: zabarte subd)` at PHP 16,000 from DO 037-2024. Masambong had 29 stale rows including an 11-street SAN JOSE vicinity cluster all at PHP 2,500 that also existed at modern values (PHP 32,000 to PHP 98,000) under granular real vicinities like MALASIMBO, MALAC, INAMIN, and DEL MONTE. Quezon City alone had 998 suffix-rename collisions across 110 of 140 barangays before the fix; nationwide the v2.16.0 per-barangay RDO metadata exposed 2,001 barangays carrying pre-2010 DO rows. The bug class was the same one progressively fixed by v2.13.4 (whole-vicinity older-DO batches), v2.13.5 (subdivision-as-barangay), and v2.13.6 (annotation classifiers), but with three remaining shapes those rules could not reach: explicit BIR rename annotations like `(fmly: zabarte subd)` or `(FORMERLY HIGHWAY 54)` that document a rename in the new DO but leave the legacy row behind; suffix renames across DO versions where the new DO publishes a street as `<NAME> VILLAGE TOWNHOMES` while the old DO keeps `<NAME> SUBD`; and known district-rollup vicinity labels that the old DOs used as catch-alls (BAGO BANTAY, MURPHY, CUBAO, etc.) while the new DOs publish under granular real vicinities (NORTH AVE, KATIPUNAN, DEL MONTE). This release adds three post-vicinity-prune rules in `dedup_streets.py` that close those three shapes: Rule 3 reads the parenthetical legacy name and drops the same-barangay older-DO row that matches; Rule 1 groups rows by aggressively normalized name (strip SUBD/VILLAGE/HOMES/HEIGHTS/TOWNHOMES/PARK/ESTATES suffixes, drop parentheticals, alphanumeric only) and drops the older row when any classification value differs by 3x or more from the newer row; Rule 2 hard-codes the known stale rollup vicinity allowlist and drops pre-2010 rows under those labels when the barangay also has 2020+ data, gated to Metro Manila region only to prevent generic labels like SAN JOSE or CENTRAL from false-firing in other regions. Live verification post-deploy: Kaligayahan 17 stale rows -> 0, Masambong 29 stale rows -> 0, QC citywide suffix-rename collisions 998 -> 1 (the 1 has missing source-DO metadata so all rules conservatively abort, which is the documented fallback pattern). Nationwide impact: 9,667 stale value rows removed from the live data (248,752 -> 239,085). The new rules emit a per-drop diagnostic CSV at `output/diagnostics/pruned-stale-do-merge.csv` carrying the kept row, dropped row, classification, value ratio, and the legacy name extracted from any annotation; 3,464 rows after this reground, attributed by rule.

### Internal notes
- All three rules abort cleanly when `do_year` is missing on any row in the barangay, mirroring the v2.13.4 conservative fallback. No regression risk on grounded JSON written before the per-street source-DO fields were propagated.
- The v2.16.0 `additional_rdos.street_count` metadata still reflects the pre-dedup row count per source RDO. Recomputing it post-dedup so the per-barangay RDO display matches the actual rendered street list is a follow-up; until then the metadata is slightly stale relative to the page contents.

## [2.16.0] - 2026-05-26

### Added
- Every barangay zonal value page now shows its own source RDO, not the city's. Previously, a Quezon City barangay page read `BIR RDOs 028, 038, 039, 040` regardless of which Department Order actually published the values; a Manila barangay read `BIR RDOs 029, 030, 031, 032, 033, 034`. The v2.13.1 prose relabel stopped the page from implying a single jurisdiction, but the underlying data was still the entire city's RDO set inherited by every barangay. This release puts honest per-barangay data behind that prose. Each barangay now carries its dominant source RDO (the Revenue District Office whose Department Order supplied the most winning streets) plus an optional list of secondary source RDOs that also contributed streets. A new italic subtitle reads "Also drawn from RDO 038 (North Quezon City)" when secondaries exist; single-source barangays show only the primary line. Quezon City's Kaligayahan reads `RDO 028 (Novaliches, Quezon City) — Also drawn from RDO 038 (North Quezon City)` with the DO number resolving to `DO 037-2024` from the dominant source instead of the union of every DO that ever touched the city. Multi-source barangays are roughly 70% of Quezon City, 37% of Makati, 11% of Manila barangays (driven by Department Order vintage, not jurisdiction — recent comprehensive DOs revalue whole cities under one RDO file while older DOs cover individual streets in other RDO files). The 4,612-or-so barangays that previously inherited a comma-joined city RDO now show their actual attribution. About These Values prose extends to mention secondary sources when present: "Some streets in this barangay were last revalued under Department Orders published by RDO 038 (North Quezon City)." A new italic note in the same section spells out the source-vs-jurisdictional distinction so readers don't infer where to file taxes from the displayed RDO: jurisdictional RDO assignments are governed by BIR's Revenue Memorandum Orders (territorial issuances) and may differ from the source RDO whose DO is reflected in these prices.
- Barangay and city pages now display PSGC codes in the header metadata. The barangay header reads `PSGC 1381300046 · City PSGC 1381300000`; the city header gains a single `PSGC 1381300000` line below the existing DO and effectivity row. Codes come from the Philippine Standard Geographic Code reference data already in the zonal schema; no new external dependency.
- Per-barangay DO number now reads from the barangay's source sheet rather than the city's. Previously, `extractDoNumber()` in the barangay page query took `cityData.source_sheet`, which for multi-RDO cities was the union of every Department Order across every contributing RDO (often four or five DOs joined by commas). The barangay's DO now reflects the Department Order that published the barangay's primary values; the source sheet for the dominant RDO becomes the single source.

### Changed
- Database schema: `zonal_barangays` adds four nullable columns. `rdo_code` and `rdo_name` carry the dominant source RDO per barangay. `source_sheet` carries the BIR Excel sheet name for the dominant RDO's Department Order, used to derive the DO number. `additional_rdos` is a JSONB array of `{code, name, source_sheet, street_count}` entries for secondary source RDOs that contributed at least one winning street, sorted by `street_count` descending with `do_year` and code as tiebreakers; `NULL` for single-source barangays. The schema additions also dual-apply to `zonal_staging.zonal_barangays` per the schema-swap contract introduced in v2.15.0, so the next Phase 3 atomic promote does not silently reverse the public-side change.
- Agentic parser: `process_rdo` now stamps `source_rdo_code`, `source_rdo_name`, and `source_sheet` on each street value at parse time. `merge_into_regions` carries these through the cross-RDO city merge unchanged; a new aggregation pass (`_aggregate_barangay_rdo`) runs after merge, counts winning streets per source RDO inside each barangay, writes the dominant attribution to the barangay row, and drops the per-street scaffolding via `strip_internal_fields`. The grounded JSON shape stays clean for downstream consumers (the importer, the page renderer) — the per-street source fields are internal only.
- The import script gains four passthrough fields on the barangay row (`rdo_code`, `rdo_name`, `source_sheet`, `additional_rdos`) and feeds them into both the `--staging` and direct-public paths.

### Internal notes
- This release ships the code path and schema; the visible per-barangay RDO change takes effect after the next zonal data reground and reimport (where `_aggregate_barangay_rdo` populates the new columns). Until then, the four new columns are `NULL` on every existing row and the page falls back to the city's RDO via the existing inheritance logic, so no user-visible regression during the gap.
- The reground and reimport themselves take roughly 20-40 minutes for the parser plus another 10 minutes for the staging import; the schema-swap path introduced in v2.15.0 means the cutover itself is sub-second with no user-visible window.

## [2.15.2] - 2026-05-26

### Fixed
- The Makati city zonal value page and several Makati barangay pages were surfacing 1987 to 1998 prices alongside the current 2022 to 2024 prices, dragging visible floor values down to misleading levels. The Makati listing showed 32 barangay cards instead of the 23 real Makati barangays, and the city page strip reported a minimum residential value around PHP 6,000 to PHP 25,000 per sqm pulled from a 1987 LEGASPI VILL row. Direct URLs like `/tools/zonal-value/metro-manila/city-of-makati/legaspi-village`, `/salcedo-village`, `/ayala-center`, `/makati-commercial-center`, `/makati-comml-center`, `/arnaiz-p-del-pilar-north`, `/arnaiz-p-del-pilar-south`, `/legaspi-vill`, and `/rizal` all served full Zonal Values pages on barangays that do not exist. These nine entries were BIR zone labels (vicinity-style section headers from older Department Orders like DO 23-12) that the parser persisted as if they were real barangays, carrying values from BIR sheets dating back to 1987. A blanket fix to hide every ungrounded barangay nationwide would have broken 70 other city pages where most barangays are legitimately ungrounded due to PSGC versus BIR naming mismatches (Cebu City, Angeles City, Cavite City, etc.), so this release ships a targeted per-row exclude list for the nine audited Makati fakes only. The exclude list is wired into the Makati city page card grid, direct-URL barangay access (now returns the Not Found template), the static build params, the sitemap, and the autocomplete search results. The homepage summary count of total barangays subtracts the fakes too, and the Makati city page stats strip (averages, minimum, maximum, median, total barangay count) is recomputed in JavaScript over the filtered list so the numbers no longer pull from filtered-out rows. As a side effect of the recompute, Makati's reported residential and commercial averages now fold the BIR condo classifications (RC and CC) into their parent classes, matching the province card behavior already in place since v2.10.x but ahead of the rest of the country; expect Makati's numbers to read higher post-deploy versus the previous build. Cached pages drain on cache TTL or next deploy. The permanent fix (parser-side rejection of ungrounded NCR barangay candidates plus a clean reground) is drafted and will collapse the exclude list to empty when it lands.

## [2.15.1] - 2026-05-26

### Fixed
- Internal-only: `scripts/validate-zonal-staging.ts` pre-promote barangay-count range lowered from 40,000-44,000 to 36,000-42,000 to match actual prod state. The previous range was based on aspirational CLAUDE.md guardrails that never reflected reality (prod has run 36,251 to 39,434 barangays across the 2026 series, currently 38,879 since v2.14.0). False-FAILed the first Phase 4 zonal-staging cutover. No runtime or user-facing change; CLI tooling only.

## [2.15.0] - 2026-05-26

### Added
- Zero-downtime zonal data reimports via a parallel `zonal_staging` schema and atomic schema swap. Previously, every reimport ran `TRUNCATE ... CASCADE` against the live zonal tables and re-inserted at ~250 rows/batch for 10 to 15 minutes; during that window any SSR hit on a half-filled city or barangay returned 0 rows, the OpenNext page cache locked in that empty response, and the affected pages stayed stale until cache TTL or the next deploy. Several user-visible "this barangay shows 0 streets" incidents in the v2.11 to v2.13 series traced back to this exact window. The new path mirrors the 6 active zonal tables (regions, provinces, cities, barangays, values, slug_aliases) in a separate `zonal_staging` schema, runs the reimport against the mirror while the live `public.zonal_*` keeps serving traffic, validates the staged result against per-table count ranges (cities 1,500 to 1,700, barangays 40,000 to 44,000, etc.), then atomically promotes via `ALTER TABLE ... SET SCHEMA public` inside a single transaction. The cut is sub-second instead of 10 to 15 minutes; no user-visible window with empty tables. Operator-curated `zonal_slug_aliases` entries are preserved across the swap via in-transaction snapshot-and-restore so manual city-rename redirects don't get wiped. The 4 FK constraints, 24 RLS policies, and all indexes follow the table through `SET SCHEMA` by OID, empirically verified on local Supabase via a 3-cycle dress rehearsal. The previous `TRUNCATE` path remains available for now; the staging path will become the default after two clean prod cutovers.

### Fixed
- Production builds were sometimes shipping stale zonal data even after a fresh import landed in the database. Next.js `unstable_cache` persisted Supabase fetch results in `.next/cache/fetch-cache` across builds, so the build that immediately followed a reimport would render listing pages from the PRIOR import's data and the resulting HTML went out to the edge. v2.14.0's deploy hit this: three fake Metro Manila cities were removed in the DB and the build went out with the pre-removal HTML because the build re-used cached fetches. The prod build script now clears `.next/cache/fetch-cache` before every build (webpack/turbopack incremental compilation cache survives, so only fetch results are dropped). Every deploy from this version forward picks up the live database state at build time.
- Migration `00035_zonal_province_misattribution_fix.sql` hardcoded 11 production region UUIDs that don't exist on a fresh local Supabase, breaking `supabase db reset` on a clean clone with a foreign-key violation. The fix rewrites PHASE A as a slug-based JOIN against `zonal_regions`, so it silently no-ops on fresh local (empty regions table) and continues to insert the 11 missing provinces correctly on production-like data. Pure dev-experience improvement; production was already past this migration before the rewrite.

## [2.14.0] - 2026-05-26

### Fixed
- Three URLs under Metro Manila served zonal value pages titled with raw BIR footnote text, presenting non-existent jurisdictions as if they were real cities: `/tools/zonal-value/metro-manila/belongs-to-makati` showed up as "BIR Zonal Values in ** -  BELONGS TO MAKATI, Metro Manila" with 27 fake barangays under it; `/tools/zonal-value/metro-manila/unang-hakbang-under-jurisdiction-of-quezon` showed "***UNANG HAKBANG UNDER JURISDICTION OF QUEZON, Metro Manila" with 3 fake barangays; and `/tools/zonal-value/metro-manila/all-lots-within-global` showed "ALL LOTS WITHIN GLOBAL, Metro Manila" with one barangay (Fort Bonifacio) orphaned from its real parent city Taguig. All three came from the same parser defect: `_extract_bare_city_header` accepted any single-cell row that ended in the literal word "CITY" as a city header, so BIR footnote prose like "** - Belongs to Makati City" (RDO 51 Pasay, DO 38-09), "***UNANG HAKBANG under jurisdiction of Quezon City" (RDO 32 Quiapo, DO 21-19), and "ALL LOTS WITHIN GLOBAL CITY" (RDO 44 Taguig, DO 005-24) all got promoted to standalone cities, and the next BARANGAY: rows in the sheet then attached under those fake cities. The same defect at barangay level was fixed in v2.13.6 with an annotation-pattern classifier on the BARANGAY: label path; this release wires the same classifier to the city-header paths (bare-city and labeled CITY/MUNICIPALITY), reusing the existing pattern blocklist (BELONGS TO, UNDER JURISDICTION OF, ALL LOTS, etc.) since all three cases match patterns that were already present. A post-parse safety-net pass also drops any ungrounded city whose display_name matches the blocklist, in case future BIR formatting variants slip the parse-time gate. Fort Bonifacio reattaches to Taguig automatically (its 19 streets under the fake city were mostly duplicates of streets already filed correctly under Taguig's real Fort Bonifacio barangay, and the dedup pass merges the overlap). The 3 fake city URLs serve the Not Found template after the next zonal data refresh. All 1,639 real Metro Manila and nationwide cities are unchanged, and the mis-regioned-but-real Rizal cohort (Antipolo, Rodriguez, San Mateo, Teresa, separately tracked) is explicitly preserved by the classifier. Corrections apply on the next zonal data refresh.

## [2.13.7] - 2026-05-25

### Fixed
- Eight numbered barangays in Pasay City stopped appearing in the zonal value data after the v2.13.6 parser change took effect. Pasay has 201 numbered barangays per PSGC; the rebuild surfaced only 177 of them, dropping `Barangay 183`, `Barangay 187` through `Barangay 191`, `Barangay 197`, and `Barangay 201` outright (43 streets total). Cause: the v2.13.6 annotation classifier added a regex that was meant to catch zone-range descriptors like `195 TO 196 & 198 ZONE 20`, but it also matched the BARANGAY: header cell in BIR's newer Pasay Department Order 43-2023, which names every real barangay as `<N>     ZONE <Z>` (e.g. `183 ZONE 19`). 498 real Pasay rows were silently rejected; older Department Orders (9-89, 19-93, 38-09, 36-2018) papered over most of the loss with fallback data, but eight barangays only exist in the 2023 sheet and disappeared. Patch tightens the regex to require an explicit multi-number separator (comma, ampersand, or hyphen between digits) before `ZONE`, so single-number rows pass through. The two patterns that catch real range descriptors (`TO`-form and `,`-form) are unchanged. After the fix: all 8 barangays recovered, and two of them (Barangay 191, Barangay 197) now show more streets than they did before v2.13.6 because the newer 2023 Department Order data finally flows through. Corrections apply on the next zonal data refresh.

## [2.13.6] - 2026-05-25

### Fixed
- Several barangay zonal value pages in Metro Manila listed real-looking street data under a fake barangay name. Paranaque had `MARCELO` (1993 values from PHP 500 to 3,000 per sqm) sitting next to the real `Marcelo Green Village` (2023 values from PHP 24,000 to 179,000 per sqm); the 1987 BIR Department Order 85-87 used the legacy short form `MARCELO (7)` for Zone 7, which the parser was treating as a separate barangay. The same DO's row for San Martin De Porres read `SAN M DE PORES (13)` (BIR Zone 13), which surfaced as a fake `/san-m-de-pores` page next to the real `/san-martin-de-porres`. Paranaque, Makati, Pasay, Muntinlupa, Manila, and Taguig also had fake barangay pages built from BIR category labels like `LIST OF CONDOMINIUMS (CCT)`, `VARIOUS BARANGAYS (MAIN THOROUGHFARES)`, `POST PROPER NORTH SIDE`, and zone-range descriptors like `195 TO 196 & 198 ZONE 20`. DO 23-12 (East Makati, 2012) even wrote its own disclaimer in the source spreadsheet: "AYALA CENTER (MAKATI COMMERCIAL CENTER) IS NOT A BARANGAY BUT ONLY A PORTION OF BARANGAY SAN LORENZO". The parser was reading whatever followed `BARANGAY :` as a barangay name and trusting it. The parser now gates the `BARANGAY :` label match against a blocklist for these category and zone-descriptor patterns, drops the resulting empty-name barangays in a post-parse pass, and folds away legacy short-form names that are word-prefixes of a modern barangay in the same city (Iloilo's `LEGASPI`, `PALE`, `YULO`, `BURGOS`, `LOBOC` and Calaca's `CORAL` clear up in the same pass, alongside Paranaque's MARCELO). About 207 fake barangay pages drop nationwide. Corrections apply on the next zonal data refresh.

## [2.13.5] - 2026-05-24

### Fixed
- Quezon City had two distinct orphan-barangay artifacts in the zonal value data, both originating in the 1988 Department Order 138-87 sheet. First, the Alta Vista subdivision in White Plains and Loyola Heights was parsed as its own BARANGAY: header in the 1988 sheet, so it surfaced as `/tools/zonal-value/metro-manila/quezon-city/alta-vista` with three streets all priced at PHP 1,000 per sqm in 1988 currency, while the real Alta Vista Subdivision rows under Loyola Heights and White Plains carry current 2024 values. Second, a fake city `boundary-of-caloocan-and-quezon` held 41 barangays at 1988 PHP 500-1,000 per sqm values, e.g. `/tools/zonal-value/metro-manila/boundary-of-caloocan-and-quezon/holy-spirit` showed PHP 500-1,000 per sqm while the real `/tools/zonal-value/metro-manila/quezon-city/holy-spirit` showed PHP 15,000-126,000 per sqm. The fake city came from the parser misreading the second line of a multi-line VICINITY: description ("ALONG QUIRINO HIGHWAY AND KATIPUNAN ROAD, / BOUNDARY OF CALOOCAN AND QUEZON CITY") as a city header, then attributing the next 40+ barangays under it. The parser now disqualifies a bare-city-header candidate when its row is indented and sits inside an open VICINITY: continuation block (catches the boundary-of-caloocan signature at source). A separate post-parse safety net drops an ungrounded pre-1995 barangay when its name appears as a subdivision-suffix street or vicinity (SUBD, SUBDIVISION, VILLAGE, HOMES, HEIGHTS, PARK) in another barangay of the same city (catches Alta Vista). Both fix layers ride the next zonal data refresh. Both URL families stop being generated and drop from the sitemap; cached pages drain on cache TTL or next deploy.

## [2.13.4] - 2026-05-24

### Fixed
- Some barangay zonal value pages still showed a stale floor price (around PHP 3,500-6,000 per sqm from 1988-1993 Department Orders) next to the correct modern values (PHP 55,000-350,000 per sqm from 2021-2024 DOs), e.g. Makati's Guadalupe Nuevo showed "PHP 3,500 to PHP 350,000 per sqm" because 47 stale 1991 EDSA streets sat under the same barangay as the 2021 streets in other vicinities. The previous fix in 2.13.3 dedupes same-named streets across vicinity renames, but it cannot reach this pattern: an entire batch of old-DO rows preserved under one vicinity label with no same-name twin in the modern DO. The parser now drops a vicinity outright when every street under it carries an older Department Order than the barangay's dominant DO and the values match the urban stale-DO clash signature (a cluster of at least 3 low rows under PHP 10,000 alongside another row in the same barangay above PHP 30,000 at a 5x ratio). A stricter variant of the same rule fires when a single vicinity contains both modern and stale rows: only the stale older-DO rows are dropped, and the in-vicinity modern rows survive (e.g. Quezon City's San Bartolome had 26 stale 1993 rows at PHP 1,200-6,000 alongside 2 modern 2024 rows at PHP 39,000 under the same vicinity label). About 1,300 stale street rows across roughly 200 barangays nationwide will be repaired in this pass, concentrated in Metro Manila (Makati's Guadalupe Nuevo, plus Quezon City's San Bartolome, Matandang Balara, Paraiso, and several Manila numbered barangays). A smaller residual class where stale rows spread thinly across multiple vicinities below the 3-row cluster threshold is deferred to a follow-up. Corrections apply on the next zonal data refresh.

## [2.13.3] - 2026-05-23

### Fixed
- Quezon City barangay zonal value pages still surfaced a stale 1988-era floor (around PHP 2,500-6,000 per sqm) next to the correct 2024 values (PHP 55,000-350,000 per sqm) on the same street, e.g. Bagong Lipunan ng Crame showed "PHP 2,500 to PHP 170,000 per sqm" because the page reported the lowest street as the floor. The duplicates come from BIR Department Orders that rename the vicinity label across revisions, so the same physical street ends up as two database rows under different vicinity labels (1ST AVENUE under "CUBAO" at PHP 2,500 from an older DO, and under "BONNY SERRANO - NORTH RD." at PHP 55,000 from the 2024 DO). The street dedup step required vicinity labels to look alike before treating two same-name rows as a stale pair, so vicinity renames slipped through. The dedup now also fires on dissimilar-vicinity pairs when the values match the urban DO-vintage clash signature (residential ratio at least 5x with the low side under PHP 6,000 and the high side over PHP 30,000). The signature does not occur naturally in legitimate multi-vicinity streets, so rural agricultural sub-categories (Fishpond, Riceland, etc.) and other within-DO variation are not affected. About 843 stale street rows across 150 barangays nationwide will be repaired in this pass, overwhelmingly Quezon City (122 barangays) with a few in Manila, Makati, Cebu City, and Cagayan de Oro. Corrections apply on the next zonal data refresh.

## [2.13.2] - 2026-05-23

### Fixed
- Some barangay zonal value pages were still serving 1988-1993 prices (around PHP 2,500-6,000 per sqm) when the 2024 prices (PHP 55,000-350,000 per sqm) for the same barangay were available, e.g. Quezon City's Bagong Lipunan ng Crame. The parser keeps the newest Department Order per barangay, but it identifies barangays by their PSGC code, and older DOs sometimes spell the barangay differently from the current one ("B. Lipunan ng Crame" vs "Bagong Lipunan ng Crame", "St Ignatius" vs "Saint Ignatius", "Old Balara" vs "Matandang Balara"). The old spelling failed PSGC matching, the entry got a synthetic placeholder identity, and the "newest DO wins" step kept it alive alongside the correctly identified 2024 entry, so the page showed both. The barangay matcher now expands the periodless abbreviations "ST"/"SN" to "Saint"/"San" and applies a small curated translation map (Pagasa to Bagong Pag-asa, Bagong Buhay to Bagumbuhay). A safety net then folds an unmatched barangay onto a matched one in the same city when they share an exact rare token, with strict uniqueness guards so distinct barangays (e.g. San Jose vs San Jose Sico) are never merged. About 335 affected barangays across 123 cities were repaired in this pass. Corrections apply on the next zonal data refresh.

## [2.13.1] - 2026-05-23

### Fixed
- Barangay zonal value pages in the 126 cities covered by more than one BIR Revenue District Office (including Manila, Quezon City, and Makati) listed every RDO for the whole city, e.g. "RDO 028, 038, 039, 040", as if a single office governed the barangay. A given barangay's values come from only one or two of those offices, so the page now reads "sourced from the BIR RDOs that cover {city}" instead of implying one jurisdiction. Single-RDO barangays are unchanged. (Display fix; per-street RDO attribution is planned separately.)

## [2.13.0] - 2026-05-23

### Added
- The Pag-IBIG Housing Loan Calculator now includes a step-by-step sample computation (a worked PHP 2.25M example with a year-by-year breakdown) and a quick-reference monthly amortization table covering common loan amounts at both the Standard 6.5% rate and the 4PH 3% rate. Both are computed from the same rate data the calculator uses, so they stay accurate, and they render as static HTML for search engines and AI Overviews.
- BreadcrumbList structured data and an author reference on the calculator page, alongside the existing WebApplication, FAQPage, and HowTo schemas.
- Internal links to the Pag-IBIG calculator from the homepage tools grid, the Transfer Tax Calculator, the BIR Zonal Value lookup, and the broker and License to Sell verification pages.

### Changed
- Updated the Pag-IBIG calculator's page title to lead with the 4PH 3% rate, and added a page-specific Twitter/X card so shared links no longer fall back to the site-wide default.
- Removed the generic site-wide meta keywords tag, which search engines ignore.

## [2.12.1] - 2026-05-22

### Fixed
- The barangays section of the sitemap shipped in 2.12.0 listed only 1,000 barangay pages instead of all eligible ones. The query that counts streets per barangay to decide which pages have real data returns one row per barangay (tens of thousands), but Supabase silently caps a single response at 1,000 rows, so only the first 1,000 barangays were considered and the rest were dropped. That count query now pages through its full result set, so every barangay with at least one street of zonal data is included.

## [2.12.0] - 2026-05-22

### Fixed
- The XML sitemap listed only about 2,800 URLs and was missing the vast majority of the site. Two causes: the broker query asked for up to 10,000 profiles but Supabase silently caps a single request at 1,000 rows, so roughly 34,000 of the ~35,000 broker profiles never made it into the sitemap; and barangay-level zonal value pages (tens of thousands of pages with unique street-level data) were left out entirely. Search engines were therefore left to discover most pages on their own through internal links, which is slow and incomplete.

### Changed
- Rebuilt the sitemap as a sitemap index. `/sitemap.xml` is now an index that points to per-type sitemap files (core pages, brokers, realties, barangays), each well under the 50,000-URL limit. Broker and realty lists now page through the full result set instead of stopping at 1,000. Broker profiles are included when they are backed by real PRC or exam-cohort data, and barangay pages are included when they have at least one street of zonal data, so empty placeholder pages stay out of the index. The sitemap rebuilds once daily.

## [2.11.1] - 2026-05-21

### Fixed
- Some zonal value pages were missing their catch-all "ALL LOTS" street, and the street listed just above it showed prices that did not belong to it. BIR sheets name this street on a row whose first classification is footnoted out (e.g. `ALL LOTS | RR | ***`) and then list the real values on the rows beneath it, which rely on inheriting the street name from the row above. The parser recorded the street name only after deciding a row's own value survived, so the naming row (with the footnoted, value-less first classification) was skipped before its name was saved; the value rows beneath then inherited the previous street's name, welding "ALL LOTS" prices onto it. Where "ALL LOTS" was a barangay's first street, its rows became nameless and were dropped entirely. Example: Hermosa, Bataan. The parser now records the street/vicinity context for any row with a valid classification, even when that row's own value is footnoted out, so "ALL LOTS" (and any street named on a footnoted row) keeps its values. Bataan alone recovered 156 streets. Corrections apply on the next zonal data refresh

## [2.11.0] - 2026-05-21

### Fixed
- Some zonal value pages listed the same subdivision twice with contradictory prices, e.g. Santa Rosa, Laguna's "Dila" barangay showed GOLDEN CITY SUBDIVISION at ₱11,000/sqm next to GOLDEN CITY SUBD. at ₱5,500/sqm. The rows came from two different Department Orders (a recent DO and an older superseded one) that the parser failed to reconcile because the orders spell the city differently (e.g. `STA. ROSA CITY` vs `SANTA ROSA`, or `LEGAZPI` vs the older `LEGASPI`), so the "keep only the newest order" step treated them as different cities and kept both. The deduplication now runs on each location's official PSGC identity (which both spellings resolve to) and keeps the newest order per barangay, so superseded values are dropped wherever a newer order covers the barangay. The same root cause was also producing duplicate barangay entries (a barangay listed twice under variant city spellings); those are now merged. Separately, this corrected a long-standing under-count: the previous per-city logic silently discarded barangays that an older order covered but a newer one for the same city did not re-issue, so several thousand barangays with valid values were missing entirely and are now restored. Corrections apply on the next zonal data refresh
- Some zonal value street rows showed a stray "((NEW))" label. BIR marks newly added streets with a "(NEW)" annotation, which the parser was storing as the street's vicinity (location) and then wrapping in its own parentheses on display. The annotation is now recognized and dropped from the vicinity, leaving the street name clean. Corrections apply on the next zonal data refresh

## [2.10.8] - 2026-05-21

### Fixed
- Claiming a broker profile via "Continue with Google" dropped you on the search page instead of the profile you were trying to claim. The intended destination rode along as a `?redirect=` query parameter on the sign-in callback URL, but that parameter is not reliably preserved through the Google OAuth round-trip. When it was lost, the callback fell back to `/profile`, and the dashboard then bounced brand-new users with no claimed profile to `/search`, so the claim flow never completed. The destination is now stashed in a short-lived first-party cookie before the round-trip and read back on return (the query parameter remains a fallback). Both values are sanitized so a tampered cookie cannot redirect you off-site. Magic-link and email-signup confirmations use the same mechanism

## [2.10.7] - 2026-05-20

### Fixed
- Broker profile and project view counters were stuck at 0 (or 1) and never increased. Both pages set `revalidate=false` and called `trackProfileView` / `trackProjectView` from inside their Server Components, so the tracking RPC only ran when Next.js first rendered the page (top 500 brokers at build time, the rest on first on-demand visit). Every subsequent visit served cached HTML without re-running server code. Compounded on Cloudflare Workers, where the fire-and-forget async call was not wrapped in `waitUntil` and could be cancelled before the RPC landed, leaving many pages at 0 even after the first render. Replaced server-side tracking with a client beacon: a new `/api/track-view` route handler (same-origin guard via Origin header with Referer fallback, `cf-connecting-ip` for honest per-IP dedupe, `force-dynamic` to defeat caching) is called once per session per entity from a tiny `<TrackView>` client component using `navigator.sendBeacon` with a `fetch keepalive` fallback. Pages stay fully static, the cached HTML is unchanged, and view counts now reflect actual visitors
- The view-tracking database functions (`track_profile_view` / `track_project_view`) had been throwing on every call since they were written: their `ON CONFLICT (…, DATE(viewed_at))` targeted an expression with no matching unique index (the unique index is on the stored `viewed_date` column), so Postgres rejected every insert and the error was swallowed by the caller, recording zero views. Repointed the conflict target at `viewed_date`, which carries the matching index and defaults to the current date on insert, preserving the one-view-per-viewer-per-day dedupe. This was the deepest cause of the stuck counters; without it the client-beacon rewrite above would still have recorded nothing
- Deleted the orphaned server-side helpers (`src/shared/lib/view-tracking.ts`, `src/domains/directory/actions/views.ts`, `src/domains/projects/actions/views.ts`) so the obsolete pattern cannot be re-imported

## [2.10.6] - 2026-05-20

### Fixed
- Some zonal value pages showed phantom "streets" that were really subdivision/vicinity labels, carrying values fused from unrelated rows and frozen on an old, superseded Department Order. Example: Tagaytay/Calabuso listed a `BELLE CORP/TAGAYTAY HIGHLANDS` "street" that merged the barangay's land catchall with a separate condominium block at 2017 values, even though the barangay's current DO is from 2021. Root cause was two parser defects: (1) bare section headers like `TAGAYTAY CITY` / `CITY OF TAGAYTAY` in older multi-city Department Order sheets were not recognized, so a barangay's old-DO data was filed under the wrong city and the "keep only the newest DO" merge could not replace it; (2) the layout detector sometimes collapsed the street and vicinity columns into one, discarding the real street names and mislabeling rows with the vicinity. Both are fixed (313 affected sheets across 90 revenue districts corrected); the example barangay now shows only its 12 real streets. Corrections apply on the next zonal data refresh

## [2.10.5] - 2026-05-20

### Fixed
- Zonal value Department Order (DO) effectivity dates were silently dropped for 6,487 barangays. The agentic parser's date reader only understood 5 formats, but BIR DOs heavily use an abbreviated-month-with-period style (`Sept. 2, 2022`, `Oct. 13, 2023`, `Feb. 9, 2024`) plus minor `29-July-2015` and `06-Jan-2022` variants that none of the 5 matched. Unmatched dates fell to a sentinel that sorts as oldest-possible, so mostly-recent (2019-2024) dates were treated as ancient. No zonal values were lost (dates only affect ordering, never inclusion), but the effectivity metadata was wrong. The parser now normalizes the string (collapse spaces, drop periods, map `Sept`->`Sep`) and covers the missing formats; all 6,487 dates parse with zero regressions. Corrected dates apply on the next zonal data refresh
- City "last updated" date (`effective_date`) could show an older date than the city's newest DO. The importer picked the most common barangay date string, so a recent DO that only touched some barangays of a city was masked by the older majority. 25 cities were affected (incl. Anao, Camiling, Mayantoc, Moncada, Ramos, San Clemente in Tarlac, plus parts of Bohol and Bulacan). The city date now reflects the newest DO across its barangays. Applies on the next zonal data refresh

## [2.10.4] - 2026-05-20

> Note: this is the property-value guide IA migration that was originally stamped as 2.10.0 on a feature branch but never merged to main (main went v2.9.0 -> v2.10.1, skipping 2.10.0). Re-applied onto current main and shipped here as 2.10.4. The old [2.10.0] section below is retained as a historical marker.

### Changed
- Information architecture for long-form how-to content. `/insights/blog/how-to-compute-property-value-philippines` (the only post on the blog) was structurally a step-by-step guide with HowTo schema, not commentary. Moved to `/guides/how-to-compute-property-value-philippines` so all procedural how-to content lives at the same URL pattern as the title-transfer guide shipped in v2.9.0. `/insights/blog/` and `/insights/` stay alive for future commentary-style posts (no HowTo schema, opinion/market-take content). The four pillars are now distinct: `/guides/*` for procedural how-to, `/insights/reports/*` for data-heavy research with Dataset schema, `/insights/blog/*` for commentary, `/resources/*` for reference material (checklists, templates)
- Old `/insights/blog/how-to-compute-property-value-philippines` URL now returns HTTP 308 Permanent Redirect to the new `/guides/` URL. Implemented via `next.config.ts` `redirects()`, so it runs at the Worker level before route matching. Existing inbound links continue to work without breaking. Google should re-index the new URL within 1-4 weeks; the redirect preserves link equity per Google's documented behavior

### Added
- New dynamic route `/guides/[slug]` that renders MDX from `content/guides/` using the same MDXRemote pipeline as `/insights/blog/[slug]` and `/insights/reports/[slug]`. Reuses the existing `mdx-components`, `TableOfContents`, and `ShareButtons` from the reports renderer. Extends `getContentBySlug` / `getAllSlugs` / `getAllContent` in `src/shared/lib/mdx.ts` to accept `'guides'` as a content type. The static title-transfer guide at `/guides/how-to-transfer-property-title-philippines/page.tsx` keeps its own JSX page (Next.js explicit segments win over `[slug]`, so no routing conflict). New MDX-based guides only need an `.mdx` file in `content/guides/` plus an entry in the static `guideSchemas` overlay for per-guide HowTo steps, tools, and entity mentions
- Same schema rigor as the title-transfer guide on the new dynamic route: `WebPage` + multi-type `Article` + `LearningResource` (with `learningResourceType: Guide`, `educationalLevel: Beginner`, `audience`, `image` `ImageObject` pointing to the OG card) + `HowTo` with 5 anchored steps and 5 tools (the renderer conditionally emits the `HowTo` node only when the slug overlay provides steps, so a future MDX guide added without a registry entry will never ship an invalid empty `HowTo` to Search Console) + `BreadcrumbList`. Author `hasCredential` linking the PRC license to the Professional Regulation Commission as `GovernmentOrganization` `recognizedBy`. 10 entity `mentions` for the property-value guide, each with `sameAs` arrays linking Wikidata first then Wikipedia (BIR Q4998387, LRA Q17075354, PRC Q7248019, HDB Singapore Q1934365, Quezon City Q1475, Ang Mo Kio Q4761845, Philippines Q928, Singapore Q334) for stronger Knowledge Graph entity resolution and AI Overview citation on valuation queries
- Per-guide OG card at `/og/how-to-compute-property-value-philippines.png`, generated by `npm run og:generate` after adding the variant to `scripts/generate-og-images.tsx`. Wired into the renderer at three places: `Article.image` `ImageObject`, `openGraph.images`, and `twitter.images`. The renderer accepts an optional `image` field on each `guideSchemas` overlay entry and falls back to `/og/default.png` when not set, so social shares of MDX guides no longer fall back to the generic site default
- Visible author bio card on every dynamic guide: PRC license number, year licensed, founder credentials, link to `/about`. Same E-E-A-T pattern as the title-transfer guide. Renderer adds it automatically for any MDX guide
- The migrated guide gets a richer related-links section linking to the title-transfer guide, BIR Zonal Value tool, Transfer Tax Calculator, and Due Diligence Checklist. Cross-link from the title-transfer guide back to this one is implicit via the `/guides` index

### Removed
- `content/blog/how-to-compute-property-value-philippines.mdx` source file. Migrated to `content/guides/`. The 308 redirect handles any inbound traffic to the old URL. `/insights/blog/` index now shows its "Coming soon" fallback until commentary-style posts are added

## [2.10.3] - 2026-05-20

### Fixed
- Zonal value pages served decades-old values for cities whose newest BIR Department Order uses a padding-spaces city header. The agentic parser matched the literal label `"CITY :"`, but newer DOs write `"CITY                      : TAGAYTAY"` with many spaces before the colon. When a city header was missed, its barangays inherited the previously-detected city, so `_merge_by_newest_do` kept stale older-DO values as the city's "newest." Concrete cases: Tagaytay served 1989 DO 48-89 values (e.g. Mendez Junction at ₱400/sqm with a 1990-03-08 effectivity) while its real 2021 barangays were mis-attributed to Imus; Tabaco was stuck on 1997 values, Ligao on 2009, plus El Salvador, Oroquieta, Ozamiz, and Trece Martires. A sweep of all 118 RDO files found 13 RDOs using this header format in their newest DO (051, 054A, 065, 066, 067, 068, 070, 086, 089, 098, 100, 101, 102). The parser now whitespace-normalizes both the joined row text and each cell before matching location labels (`scripts/agentic-parser/agents/extractor.py`). After regenerating and reimporting: Tagaytay now has 31 barangays all on the Oct 23 2021 DO with zero pre-2021 fossils, Imus is back to its PSGC-correct 97 barangays, and Tabaco/Ligao are fully on their April 2024 DO. Production reimported 2026-05-20 (232,547 value rows)
- Closed a parser regression risk that surfaced during this fix: the import script's `--truncate` hardcoded local psql credentials and its DELETE-all fallback timed out on prod-sized tables. It now honors `DATABASE_URL`/`SUPABASE_DB_URL` for the fast psql TRUNCATE and pages the fallback delete by id so each statement stays under the server statement timeout

## [2.10.2] - 2026-05-19

### Fixed
- Applied the prod data migration promised in v2.10.1. Migration `00035_zonal_province_misattribution_fix.sql` inserts 11 missing `zonal_provinces` rows (Batanes, Apayao, Dinagat Islands, Davao de Oro, Davao Occidental, Biliran, Camiguin, Sarangani, Maguindanao del Norte, Maguindanao del Sur, Guimaras) and repoints 96 mis-attributed cities to their correct PSGC provinces. Each UPDATE is guarded by `province_id <> target` so the migration is idempotent. Companion migration `00034_zonal_province_misattribution_backup.sql` snapshots the pre-fix `(city_id, slug, province_id, current_province_slug, rdo_code)` tuples into `_zonal_cities_province_backup_20260519` for rollback. Both migrations rely on `ON CONFLICT DO NOTHING` and can be re-run safely
- Added 192 permanent 308 redirects in `next.config.ts` covering the 96 moved cities and their barangay subroutes (`/tools/zonal-value/{old-province}/{city}` and `/tools/zonal-value/{old-province}/{city}/:barangay` -> the new province paths). Source list lives in `src/shared/config/province-migration-redirects.ts`. Preserves SEO equity for indexed URLs like `/tools/zonal-value/cagayan/basco` which now route to `/tools/zonal-value/batanes/basco`

### Added
- `scripts/generate-province-migration.ts` is the canonical regenerator: reads prod, applies the PSGC region/province mapping with the NCR slug alias, and emits the JSON audit payload, both SQL migrations, and the redirect TS module in one shot. Idempotent; safe to re-run if the source-of-truth in `migration/zonal-province-misattribution.json` ever needs to be refreshed
- `scripts/preflight-task3.ts` and `scripts/preflight-task3-deeper.ts`, read-only audit scripts that verified before applying: which target province slugs already exist, no slug collisions at `(target_province_slug, city_slug)`, no other tables denormalize province text by id, and a spot-check that real Cagayan cities (e.g. Aparri) are not in the move set

## [2.10.1] - 2026-05-19

### Fixed
- Zonal value pages were attributing 97 cities to the wrong province because the agentic parser hardcoded one province per RDO file in `rdo_files.json` and the resolver only re-routed cities when their PSGC region differed from the RDO's region. Same-region province splits silently inherited the RDO's manifest province. Concrete cases: the six Batanes municipalities (`/zonal-values/cagayan/{basco,itbayat,...}`) were filed under Cagayan because BIR's RDO 013 covers both Cagayan and Batanes through a shared Excel file; 37 cities of the 2022 Maguindanao split were filed under "Maguindanao" rather than del Norte / del Sur; Compostela Valley municipalities still showed as Davao del Norte even after the 2019 rename to Davao de Oro; and the splits for Biliran, Apayao, Dinagat Islands, Sarangani, Davao Occidental, Guimaras, and Camiguin all carried the parent province's slug. `scripts/agentic-parser/generate_output.py:_resolve_city_region` now derives both region (PSGC positions 1-2) and province (positions 1-5) unconditionally from the city's grounded PSGC code, with an alias mapping the PSGC slug `national-capital-region-ncr` to the app's canonical `metro-manila`. The RDO manifest is only used as a last-resort fallback for ungrounded cities. The fix only affects the data pipeline going forward; an explicit prod data migration will repoint the existing ~96 mis-attributed cities and add 301 slug aliases for old URLs

### Added
- `scripts/agentic-parser/validate_province_attribution.py`, a regression gate (validator C35) that walks every grounded region JSON, looks up each city's PSGC province at positions 1-5, and exits non-zero if any city's assigned `province_slug` disagrees. Honors the same NCR alias as the parser. HUC/ICC PSGCs whose province segment is the city's own 3-digit code (Lucena 04312, Baguio 14303, Butuan 16304, etc.) get warned but not failed because PSGC has no province row at those prefixes and the parser correctly falls back to the RDO manifest there. Verified against the pre-fix grounded output: catches all 96 known intra-region mismatches and exits 1. Intended to run between the parser pipeline and any DB import
- `scripts/agentic-parser/test_resolve_city_region.py`, focused tests for the parser resolver covering all 11 multi-province RDO pairs from the sweep, the NCR alias, the ungrounded fallback, and a non-split control case (15 cases, all passing)
- `scripts/agentic-parser/rdo_config.py` header note: clarifies that the `province` / `province_slug` fields in `rdo_files.json` are RDO-tier metadata only, no longer authoritative for grounded cities. Project CLAUDE.md pre-push checklist gains item 8: run the C35 validator before any push or import of zonal data, must exit 0
- `docs/plans/2026-05-19-batanes-cagayan-investigation.md` and four read-only investigation scripts (`find-10yr-old-zonal.ts`, `investigate-batanes-cagayan.ts`, `check-batanes-values.ts`, `sweep-multi-province-rdos.ts`) documenting the original 97-city blast radius and the multi-province RDO sweep that surfaced the 11 problem pairs

## [2.10.0] - never released

This version number was stamped on the `feature/migrate-property-value-guide` branch but never merged to main. Main advanced v2.9.0 -> v2.10.1 (province work) without it, so 2.10.0 was skipped on the mainline. The work it described (property-value guide IA migration) was later re-applied onto current main and shipped as **[2.10.4]** above. This stub is kept so the version sequence is not silently missing an entry.

## [2.9.0] - 2026-05-18

### Added
- New top-level `/guides` route as the home for long-form how-to walkthroughs, distinct from `/resources` (reference material like checklists and templates). First entry is the title-transfer guide; the index is a stub that will grow as more guides ship. Both routes added to `sitemap.ts` at priority 0.85 (index) and 0.9 (guide), with monthly change frequency on the guide and weekly on the index
- `/guides/how-to-transfer-property-title-philippines` (~3,200 words). Four-agency walkthrough covering BIR (CGT/DST/eCAR), Local Treasurer (Transfer Tax), Registry of Deeds (TCT/CCT issuance), and Assessor's Office (Tax Declaration update). Includes a TL;DR card for AI Overview extraction, the embedded MiniTransferTaxCalculator inline in the Quick Cost Estimate section, the 5-step procedural walkthrough with anchored section IDs (`#step-1` through `#step-5`), a Required Documents Checklist, realistic Timeline + Cost tables, six named pitfalls, a Special Cases section pointing to future guides (estate, donation, corporate, foreign, bank/Pag-IBIG, foreclosure), and 10 article-specific FAQs. Author bylined Aaron Zara with PRC license #0025157 and a visible E-E-A-T credentials Card. Last-updated freshness line. Disclaimer at the end
- JSON-LD on the guide page: `Article` + `LearningResource` (multi-type, with `learningResourceType: Guide`, `audience`, `educationalLevel: Beginner`), `HowTo` with `totalTime: P90D`, 8 `HowToTool` entries, and 5 anchored `HowToStep` entries; `FAQPage` mirroring the 10 visible FAQs; `BreadcrumbList`. `estimatedCost` was intentionally omitted from HowTo — the real outlay (8-10% of property value in CGT/DST/transfer tax/registration) scales with the deal, so a flat MonetaryAmount would misrepresent it. The Timeline and Costs section in the article body covers the percentage breakdown thoroughly. Author has `hasCredential` (EducationalOccupationalCredential) linking the PRC license to the Professional Regulation Commission as `GovernmentOrganization` `recognizedBy`. Article publisher and author use `@id` linking into the existing identity graph (`ren.ph/#organization`, `godmode.ph/#principal`)
- 12 entity `mentions` on the guide's Article schema, five with Wikipedia `sameAs` links for AI Overview citation strength: Bureau of Internal Revenue, Land Registration Authority, DHSUD, TRAIN Law (RA 10963), Local Government Code (RA 7160). Plus Property Registration Decree (PD 1529), Real Estate Service Act (RA 9646), and topical Things for CGT, DST, TCT, CCT, and eCAR
- `<MiniTransferTaxCalculator />` client component at `src/domains/tools/components/mini-transfer-tax-calculator.tsx`. Two-input inline calculator (selling price + optional BIR zonal value) that computes CGT (6%) and DST (1.5%) on the higher of the two. Imports the same `tax-calculations.ts` util as the full `/tools/transfer-tax-calculator` form, so math is single-sourced. "Open Full Calculator" CTA deep-links into the full calculator with `?price=N` so the user's number carries over. Not iframed; chose a shared-utility React component so the guide page passes SEO value and avoids cross-origin fragmentation
- `/services/title-transfer` landing page for the managed title-transfer service. Flat fee ₱30-50k for typical residential transactions (complex cases priced separately), 2-3 month timeline, run by PRC-licensed brokers. Hero, pricing strip, what's included / what's not, 5-stage sample case timeline with icons, trust signals (PRC license display, realistic timelines, flat fee), 6 service-specific FAQs, and two prominent CTAs (mailto + /contact). JSON-LD: `Service` + `Offer` + `PriceSpecification` MonetaryAmount, plus `FAQPage` and `BreadcrumbList`. Two CTAs inside the title-transfer guide link here
- Responsive hero image on the guide. `<picture>` element with three WebP variants (800/1200/1600w, 28/50/70 KB) and JPEG fallbacks (800/1200/1600w, 36/67/104 KB) at `public/images/guides/transfer-title-hero-*`. Mobile gets the 28 KB WebP, desktop the 50 KB, high-DPI the 70 KB. Sizes attribute `(min-width: 1024px) 768px, 100vw` matches the article's max-w-3xl reading column. `loading="eager"` + `fetchpriority="high"` because the hero is in the LCP candidate set. Explicit `width`/`height` prevent CLS. Semantic alt text describes the photo (Philippine land title document on a desk with house keys and a pen)
- Replaced the satori-generated OG card for the guide (`public/og/title-transfer-guide.png`) with a 1200x630 crop of the real hero photo, rendered via sharp at quality 90. Removed the `title-transfer-guide` variant from `scripts/generate-og-images.tsx` (with a comment explaining the manual replacement) so `npm run og:generate` no longer overwrites it. The OG card for the service page (`public/og/title-transfer-service.png`) stays as the auto-generated satori card
- Inbound links to the new guide added from `/tools/transfer-tax-calculator` (intro paragraph + Related Resources sidebar), `/tools/zonal-value` (CTA card copy), `/resources/due-diligence-checklist` (Related Resources sidebar), `/resources/condo-turnover-guide` (Related Resources footer), `/resources/hoa-guide` (Related Resources footer). Cross-link from the guide's "Need Help?" section and FAQ to `/services/title-transfer`

### Changed
- Root `<html lang>` from `en` to `en-PH`. The article schema already used `inLanguage: en-PH`; aligning the document-level attribute closes the inconsistency and gives crawlers a stronger geo signal for the Philippines-specific catalog
- Page metadata `title` and `description` on the new guide are tuned to fit Google SERP truncation: 63 chars for `<title>` (including the auto-appended `| REN.PH` suffix) and 143 chars for the meta description. Page-level `title` no longer carries the `| REN.PH` suffix in either openGraph or twitter blocks, deferring to the root layout's title template, which fixes the double-suffix issue (`Foo | REN.PH | REN.PH`) that also affected `/services/title-transfer` and `/guides` index on first render

## [2.8.3] - 2026-05-18

### Fixed
- v2.8.2 shipped `src/app/opengraph-image.tsx` and `src/app/twitter-image.tsx` as Next.js dynamic OG routes backed by `next/og` `ImageResponse`. Those routes returned HTTP 500 in production with `TypeError: Cannot read properties of undefined (reading 'default')`. Root cause: `next/og` pulls in `@vercel/og` which uses WASM-based satori + resvg; that bundle does not load through OpenNext's Cloudflare Workers pipeline. The pre-existing `/brokers/[slug]/opengraph-image` route was also silently broken under the same bug, returning 404 for valid broker slugs since the Cloudflare migration. Replaced both with static PNGs generated at build time using the same renderer (`satori` + `@resvg/resvg-js`) in a Node script, shipped from `/public/og/`. Social previews on Facebook, X, LinkedIn, Slack, Discord, iMessage, and AI link unfurlers now render the branded card instead of a broken image
- Removed `src/app/opengraph-image.tsx`, `src/app/twitter-image.tsx`, `src/shared/lib/og-default-image.tsx`, and the latent broken `src/app/(public)/brokers/[slug]/opengraph-image.tsx` so future maintainers do not re-add the dynamic route pattern that does not work on this stack

### Added
- 17 branded OG cards generated by `npm run og:generate` from `scripts/generate-og-images.tsx`. Variants for the default fallback plus the homepage, `/verify/broker`, `/verify/lts`, `/tools`, `/tools/transfer-tax-calculator`, `/tools/pagibig-housing-loan-calculator`, `/tools/zonal-value`, `/resources`, `/resources/due-diligence-checklist`, `/resources/foreclosure-guide`, `/resources/condo-turnover-guide`, `/resources/hoa-guide`, `/resources/legal-templates`, `/insights`, `/academy`, and `/about`. Each is 1200x630 PNG, ~140 KB. Green gradient matches the brand, with page-specific title, subtitle, and three contextual chips (e.g. `LRA · BIR · DHSUD` on the due-diligence card). Re-run the script whenever copy changes
- `openGraph.images` block added to the 14 main pages that previously inherited the root default, so each page now advertises its variant. Layout fallback (`siteConfig.ogImagePath`) repointed at `/og/default.png` so any page without an explicit override still ships a working image

## [2.8.2] - 2026-05-18

### Fixed
- Social previews (Open Graph and Twitter Card images) were 404ing on every page because `siteConfig.ogImage` pointed at `/og-image.png`, a static asset that does not exist in `/public`. Facebook, X, LinkedIn, Slack, iMessage, and AI link unfurlers all rendered a broken image (or no preview) when ren.ph URLs were shared. Replaced with Next.js dynamic OG routes (`/opengraph-image` and `/twitter-image`) backed by a shared `next/og` renderer that produces a branded 1200x630 PNG with the site name, tagline, and pillar chips at request time. Root layout, homepage, and `/resources/due-diligence-checklist` now point at the dynamic routes; per-page `images` blocks include explicit `width`, `height`, and contextual `alt` so the metadata is unambiguous under Next.js metadata shallow-merge. `siteConfig.ogImage` is renamed to `ogImagePath` (with a new `twitterImagePath` sibling) to make the role of the field clear at call sites
- Organization JSON-LD on the homepage was still hardcoding `${siteConfig.url}/og-image.png` in its `image` field, shipping the same 404'ing URL to Google's knowledge graph and to any AI crawler that consumes Schema.org Organization data. Repointed at the dynamic OG route so the homepage's structured data, OpenGraph, and Twitter Card all advertise the same valid asset
- Twitter Card `images` blocks in the root layout and on `/resources/due-diligence-checklist` were emitting bare URL strings, which causes the X card validator to omit `twitter:image:alt` and to drop image dimensions. Expanded both blocks to structured objects with `width: 1200`, `height: 630`, and contextual `alt` text matching the OpenGraph metadata, so `summary_large_image` renders consistently across X, LinkedIn, and Discord

### Changed
- Dropped the redundant intro paragraph on `/resources/due-diligence-checklist`. The AIO opening added in v2.8.1 (226bbe8) already covers the same 24-step / title / tax / seller framing, so the second paragraph was duplicative for both readers and crawlers

## [2.8.1] - 2026-05-18

### Added
- FAQ section on `/verify/broker` with 12 questions covering RA 9646, the PRC LERIS relationship, unclaimed vs verified profiles, DHSUD/LTS overlap, the broker vs salesperson distinction, and OFW remote-buying precautions. Server-rendered with native `<details>` (no client JS), first three open by default, content available to crawlers regardless of collapsed state
- `FAQPage` JSON-LD on `/verify/broker` mirroring all 12 questions, so AI Overviews / ChatGPT / Perplexity can cite passage-level answers without scraping the rendered DOM. Cross-links the on-page answers to `/academy/courses/ra-9646-essentials` and `/verify/lts`

## [2.8.0] - 2026-05-18

### Added
- Pag-IBIG housing loan calculator at `/tools/pagibig-housing-loan-calculator`. Three calculation modes: "How much can I borrow?" computes the max loan from income against the 35% affordability rule with the right program ceiling applied; "Monthly on this property" derives the loan as price minus down payment and auto-detects whether 4PH applies based on income, property ceiling, and OFW status; "Monthly on this loan" runs the amortization formula directly on a chosen loan amount. Standard tier rate is iterated to a true fixed point so the displayed (rate, loan) pair always matches what Pag-IBIG would actually approve together
- Repricing scenarios on the same calculator. For 4PH and the non-socialized promo, the post-subsidy scenarios anchor on the standard Pag-IBIG tier rate the loan actually reprices into (currently 5.875% to 9.75%), not on the subsidized rate plus or minus a small move. A 4PH borrower at 3% now sees an honest +30% to +75% jump in monthly amortization after the 5-year subsidy ends, instead of a misleadingly soft range around 3%
- Prepayment what-if (compute time and interest saved from extra monthly payments) and a paginated full amortization schedule on the calculator
- Standalone Pag-IBIG eligibility checker on the same page: contribution months, age at application, planned term, stable income, prior defaults, property location. Returns eligible / has issues / not eligible with hard vs soft severity. Age below 18 is treated as a hard issue, with distinct copy for the empty-input case
- JSON-LD structured data on the calculator page: `WebApplication` (typed as `FinanceApplication`), `FAQPage` mirroring the on-page FAQs, and `HowTo` for the amortization formula
- Pag-IBIG calculator wired into the Tools dropdown in the site header, promoted from "Coming Soon" into the `/tools` index grid, and surfaced as a related-tools cross-link on the new page

### Changed
- `/tools/transfer-tax-calculator` now accepts an optional `?price=` query parameter (e.g. `?price=3000000`). When present and positive, the selling-price field is prefilled and the tax breakdown auto-computes on first render. Used by the Pag-IBIG calculator's "Compute closing costs for this property" cross-link so users carry the same property value across both tools without retyping. Server-side `searchParams` shape (Next 16 `Promise<{ price?: string }>`) feeds an `initialPrice` prop into the form; no client-side `useSearchParams` in the form, so the React Compiler "no setState in useEffect" rule is satisfied

### Notes
- Standard tier rates (5.875% to 9.75%) in the rate config are indicative and should be cross-checked against pagibigfund.gov.ph before heavy promotion. The 4PH 3% rate and the 4.5% Non-Socialized Promo rate are confirmed from public news sources. The calculator surfaces this caveat under the hero and in the results disclaimer
- Mortgage Redemption Insurance (MRI) premium is not included in the monthly amortization. Pag-IBIG's official calculator adds roughly PHP 45 + 0.225% of loan annually for MRI. The on-page disclaimer flags this
- 4PH eligibility check sums primary + co-borrower income against the program's individual income ceiling. This is the conservative direction (more likely to flag a borrower as ineligible for the 3% subsidy). Pag-IBIG's actual rule applies the income ceiling to the principal applicant only; users wanting to check this can uncheck the co-borrower toggle
- 4PH program defaults to a 5-year fixed pricing period in the calculator. Early-bird qualifiers (first 30,000 slots) get 10 years fixed but the calculator doesn't expose that flag yet; default 5 is the conservative assumption

## [2.7.3] - 2026-05-17

### Fixed
- Canonical URLs (`<link rel="canonical">`, `<meta property="og:url">`, sitemap, robots.txt, JSON-LD across every page, and the X/Facebook/LinkedIn share buttons on insights posts) were emitting `http://localhost:3000` on the live site because `NEXT_PUBLIC_APP_URL` was inlined as a localhost value during the last production build. Google reads a canonical pointing at localhost as a directive to treat the public URL as a non-canonical alias of an unreachable origin, with real risk of de-ranking and de-indexing
- `siteConfig.url` now resolves through a guarded helper that throws at module load if `NODE_ENV=production` and the env value contains `localhost` or `127.0.0.1`, instead of silently falling through to a default. `scripts/setup/build-with-prod-env.sh` was extended to refuse the build if the prod env file still carries a localhost `NEXT_PUBLIC_APP_URL`, mirroring the existing Supabase URL guard. Same bug class as the February incident; the previous fix relied on operator memory to pass the right env var on the build command line, the fix now lives in code
- Reverted v2.7.2's `middleware.ts` -> `proxy.ts` rename. Next 16 mandates `proxy.ts` runs on the Node runtime with no route-segment config allowed; OpenNext for Cloudflare Workers only supports Edge middleware. The two specs are currently incompatible. Restored `src/middleware.ts` with `export const runtime = 'edge'`, which is what OpenNext requires. The v2.7.2 rename was acting on a theory that `middleware.ts` execution under OpenNext was the root of intermittent session loss, but that rename had never reached production. The four other auth fixes in v2.7.2 (OAuth callback `x-forwarded-host`, `safeRedirectPath` util, login-form race, claim integrity migration) are independently sufficient candidates and all still ship

### Notes
- `NEXT_PUBLIC_*` env vars are inlined into the JS bundle at build time, so `wrangler.jsonc [vars]` (a runtime mechanism) cannot fix them after the fact. The `NEXT_PUBLIC_APP_URL` line in `wrangler.jsonc` was correct the whole time the bug was live; it just had no way to influence the already-compiled bundle. Any `NEXT_PUBLIC_*` var that affects URLs, metadata, or SEO output must be correct in the shell environment at the moment `next build` (or `opennextjs-cloudflare build`) runs

## [2.7.2] - 2026-05-16

### Security
- Open-redirect check on auth flows replaced with `safeRedirectPath` util. The previous inline guard (`raw.startsWith('/') && !raw.startsWith('//')`) allowed `/\evil.com` because the WHATWG URL parser normalizes backslashes in special schemes into forward slashes, turning the path into `//evil.com` after the check passed. Tabs and newlines were also stripped during URL resolution, so `/\t/evil.com` slipped through. The new util resolves against a sentinel origin and rejects anything that doesn't land back on the sentinel. One implementation, 10 tests, used by `callback/route.ts` and `login-form.tsx`

### Added
- Migration `00033_claim_integrity_constraints.sql`: enforces `UNIQUE(profiles.user_id)` (one auth account = one claimed profile) and a partial `UNIQUE(user_id, profile_id)` on incomplete claim challenges (dedupes in-progress quizzes). Includes a non-destructive pre-flight that raises with the duplicate count before any constraint is added

### Fixed
- `verifyAndClaimProfile` returned `{ success: true }` for zero rows after the `.eq('tier','unclaimed')` race-condition guard matched nothing. Action now selects the updated row and checks `updated.length`. The user no longer sees "claimed" UI while the DB still says unclaimed
- Login form left users stranded after signup-with-session by clearing loading state before the navigation completed. Form now navigates via `window.location.assign` so the post-signup transition is reliable
- OAuth callback redirect on Cloudflare Workers + OpenNext: `request.url`'s origin can be an internal host or wrong protocol behind the proxy. Callback now uses `x-forwarded-host` + `x-forwarded-proto` for the user-facing redirect base, falling back to `origin` for local dev. Fixes "signed in with Google, still logged out"
- `verifyAndClaimProfile` now maps PG `23505` (unique_violation) from the new `UNIQUE(profiles.user_id)` constraint to `"You already have a claimed profile."` instead of the generic `"Failed to claim profile"`. Users who already own a profile now see why the second claim fails

### Changed
- `src/middleware.ts` renamed to `src/proxy.ts` to match the Next.js 16 spec. The deprecated `middleware.ts` name is not guaranteed to execute under OpenNext on Workers, which was the most likely root of intermittent "logged in but session lost" behavior

### Notes
- Migration `00033` deletes orphan in-progress claim challenges (per `(user_id, profile_id)` keep-most-recent dedup). Users mid-quiz at deploy time will need to restart the quiz; claim cooldowns are not affected. Coordinate deploy timing accordingly
- The OAuth callback's reliance on `x-forwarded-host` is safe under the current Cloudflare Workers + OpenNext deployment because the Worker is the origin and CF normalizes the header. Trust boundary documented inline in `callback/route.ts` so the assumption is reviewable if the deployment topology ever changes

## [2.7.1] - 2026-05-15

### Changed
- Zonal value search (`/tools/zonal-value` autocomplete) rewritten as a single ranked Postgres RPC (`search_zonal_locations`). Trigram indexes (`gin_trgm_ops`) replace unindexed ILIKE scans on 36K barangays + 1,620 cities + 72 provinces; results are ranked by similarity + prefix bonus across all three entity types in one query. Autocomplete execution drops from seconds to single-digit milliseconds, and barangays are no longer starved out of the result set by client-side push order
- Cities formatted "City of X" or "Municipality of X" (135 of 1,620 entries) now rank correctly against barangay namesakes. Previously, typing "tagaytay" surfaced 8 obscure barangays before "City of Tagaytay" because the formal prefix diluted the similarity score. Score now compares against the stripped name; full display name still drives recall
- When scores tie, broader entities win: a query of "cebu" surfaces Cebu province, then City of Cebu, then barangay Cebu, not the other way around

### Fixed
- Zonal search no longer strips ñ and punctuation from the query, so accented place names like "Las Piñas" and "Sto. Niño" match when typed with the correct characters. Cross-accent folding ("pinas" matching "piñas") remains a separate follow-up that needs the `unaccent` extension
- Autocomplete RPC errors now surface in server logs (`console.error` with code + message) instead of silently degrading to an empty dropdown, so permission-denied or RPC-missing failures are debuggable
- `search_zonal_locations` carries an explicit `GRANT EXECUTE` to `authenticated, anon` matching the pattern used by every other RPC in the repo, so it works regardless of role-default state on production

### Notes
- Migration `00030_zonal_search_trgm_indexes.sql` is fully idempotent (`CREATE EXTENSION IF NOT EXISTS`, `CREATE INDEX IF NOT EXISTS`, `CREATE OR REPLACE FUNCTION`). Drops the now-unused tsvector FTS indexes from migration 00022 (`idx_zonal_cities_search`, `idx_zonal_barangays_search`) that the old `.fts(simple)` branch relied on
- Applied to production via direct psql, not `supabase db push` (consistent with the 00031/00032 pattern)

## [2.7.0] - 2026-05-15

### Added
- `LicensedBadge` component on broker pages: visible PRC licensure trust signal that shows the PRC license number when claimed and the cohort-verified credential when unclaimed. Returns null when no evidence on file rather than making an unbacked claim
- Social media icons (Facebook, LinkedIn, Twitter/X, Instagram, YouTube, plus a generic fallback) rendered from the previously-unused `social_links` column. Same URLs also feed `Person.sameAs` in structured data
- Badges section on broker pages rendering the previously-unused `badges` array as muted pills, visually distinct from verified badges so it's clear these are broker-supplied labels
- `generateMetaDescription` utility composing varied per-broker meta descriptions from cohort era, seniority, exam location, service areas, and specializations, capped at 160 chars at a word boundary. 11 vitest cases

### Changed
- Broker JSON-LD `@type` upgraded from `Person` to `['Person', 'RealEstateAgent']` for Google rich-results compatibility
- `Person.sameAs` populated from broker `website` plus valid http(s) URLs in `social_links` for entity disambiguation and AI search citation
- `Person.workLocation` now carries `containedInPlace: Philippines` hierarchy on every Place; falls back to exam location for unclaimed brokers so every broker has at least one geographic signal
- Broker pages now declare `isPartOf: REFS.dataset`, wiring the 24K profiles into the site-level identity graph in `schema-entities.ts`
- Broker page meta description no longer a near-duplicate sentence across 24K pages: built from cohort, location, experience, service areas, specializations (replaces the previous one-sentence templated fallback)
- Page title now includes the licensure city when known (`{Name} - Licensed Real Estate Broker, {City}`) so search snippets and tab labels differ between brokers with the same name root
- Cohort narrative now fills the About section for any broker without a user-written bio (previously gated to unclaimed only), so claimed brokers who haven't written a bio see useful 3rd-person prose instead of an empty section. The broker's own bio still wins when set
- Unclaimed claim CTA copy: "Are you {firstName}?" preamble above the Claim button so the empty state reads as a direct prompt

### Notes
- No content is AI-generated. The 24K unclaimed broker pages stay honestly thin in voice (claim-flow-supplied bios only); enhancement is via structured data, metadata variation, and surfacing fields that already existed
- `profile.licenseStatus` is deliberately not consumed by `LicensedBadge` because that field is `'pending'` for every broker today (the claim flow never advances it). Fix belongs in the deferred PRC-verification workstream

## [2.6.0] - 2026-05-15

### Added
- `lts_records` table on production: immutable DHSUD source data with normalized fields (project name, developer, city slug, region), confidence scoring (high/medium/low), parsed dates, and an optional FK to `projects` for linked records. RLS: public read, service-role write
- `get_lts_stats()` RPC: returns total records, confidence breakdown, linked/unlinked counts, active/expired LTS counts, unique developer/city counts. SECURITY DEFINER with hardened search_path
- `link_lts_to_project` and `exclude_lts_record` admin RPCs (gated by `is_admin_or_service()`) for the admin LTS queue
- `scripts/verify-lts-records.ts`: end-to-end regression check (table read, RPC call, row count band, search query) usable against local or production via env vars
- 9,922 LTS records imported to production from the 2026-05-15 DHSUD callback dump (97.5% high confidence, 2.5% medium, 0% low; covers 2,994 unique developers across 550 cities)

### Fixed
- `/verify/lts` and `/admin/lts` showed "0 LTS records" on production: schema drift caused by the original migration `00025_lts_pipeline_rebuild.sql` welding `CREATE TABLE lts_records` to a destructive `TRUNCATE projects/developers CASCADE`, so the migration was deferred indefinitely. Split the migration into a non-destructive form (table + RPCs only, fully idempotent), applied to production, and populated the table. `projects` and `developers` were not touched

### Notes
- **Local-dev recovery:** any developer who previously applied the OLD destructive `00025_lts_pipeline_rebuild.sql` to their local Supabase will have empty `projects` and `developers` tables. The renamed `00025_lts_records_table.sql` is purely additive and will not restore that data. Reseed locally or re-pull from production

## [2.5.0] - 2026-05-14

### Added
- Lead capture modal on barangay zonal value pages: 3-step Yelp-style flow (intent, timeline, contact), automatic lead scoring (hot/warm/cool/cold tiers), Resend transactional email notification for hot/warm tiers
- `/admin/leads` inbox with tier and status filters, location and date filters, per-lead detail view with status updates (new/notified/called/qualified/closed/dead/nurture)
- `/admin/diagnostics` page for verifying production Cloudflare Worker secrets by calling the real APIs (Resend, Turnstile, Supabase), without ever displaying values
- Cloudflare Turnstile bot protection on the lead form with per-IP rate limit (sha256-hashed IP) and honeypot field
- PH mobile number normalizer (`+63` country code) shared across the lead form and future forms
- Migration `00031_lead_captures`: `leads` table with deny-all RLS (anon+authenticated cannot read or write directly; service-role server actions only)
- Setup script runbook under `scripts/setup/` covering: Resend secrets, Turnstile keys, Supabase service-role key, production migration application via direct psql (bypassing the deferred 00025/00026 push trap), DB password rotation across local files, and connection-string testing

### Changed
- Content Security Policy allows `https://challenges.cloudflare.com` in `script-src` and `frame-src` so the Turnstile widget can load

## [2.4.2] - 2026-05-09

### Fixed
- Academy "Last reviewed" pill: force UTC timezone in date formatter so 1st-of-month dates (e.g. 2026-06-01) no longer display the previous month when the runtime is west of UTC
- Academy JSON-LD `datePublished` no longer drops silently when `datePublished` is malformed but defined; falls back to `lastReviewed` independently of `datePublished` validity

## [2.4.1] - 2026-05-09

### Fixed
- Academy Capital Gains Tax lesson: principal-residence exemption corrected from "once in a lifetime" to "once every 10 years" per NIRC Sec. 24(D)(2), in both the Quick Answer block and the pre-existing FAQ
- Academy VAT on Real Estate lesson: Quick Answer now reflects CREATE Act (residential lot exemption repealed except socialized housing under RA 7279) and references the current BIR threshold instead of the pre-TRAIN P1.5M/P2.5M figures
- Academy Documentary Stamp Tax lesson: filing deadline corrected to "5 days after the close of the month of notarization" per Sec. 200 NIRC; customary payor aligned with the FAQ on the same lesson
- Academy Transfer Tax & LRA Fees lesson: scenario and FAQ now agree on how the LRA registration fee scales across the P3M-P5M range
- Academy Commission Calculations lesson: description and Quick Answer reconciled on leasing commission convention
- Academy date validation rejects impossible ISO dates (e.g., 2026-02-30) via round-trip check

### Changed
- Academy lesson and course schemas: separate `datePublished` and `lastReviewed` fields so future review bumps update only `dateModified` in JSON-LD, preserving original publication date for SEO freshness signals
- Academy Quick Answer component renamed from `LessonQuickAnswer` to `QuickAnswerCallout` to reflect dual use on lesson and course pages
- 11 Academy SEO titles trimmed to 60 chars or less to avoid SERP truncation: property classifications, commission calculations, DST, transfer tax, VAT, CWT, security deposit, eviction grounds, lease renewal, max allowable increase, rent control violations

## [2.4.0] - 2026-05-06

### Added
- Academy Quick Answer block: above-the-fold answer callout on every lesson page and on the rent-control-essentials course hub
- Last reviewed date stamp in lesson and course page headers
- `datePublished` and `dateModified` (Schema.org) on Academy `LearningResource` and `Course` JSON-LD via the new `lastReviewed` field
- LRA registration fee schedule topic and FAQ entry in the Transfer Tax & LRA Fees lesson, pointing to the LRA ERCF tool

### Changed
- Rewrote titles, meta descriptions, and Quick Answer copy across 17 Academy lessons and the rent-control-essentials course hub for SERP clarity and consumer comprehension
- Lesson page header metadata row wraps on small screens to accommodate the new "Last reviewed" pill

## [2.3.1] - 2026-04-13

### Fixed
- Empty Kalinga city in extractor (clean name before length guard)
- Garbage "236/22" Manila city from BIR zone-reference formatting errors (reject numeric zone refs like `\d+/\d+`)
- DO number "037-2022" misidentified as Atimonan barangay (REVISION skip now anchored to start-of-string, allowing location names that mention "revision" to pass through)
- Footnote definition rows shadowing data rows with asterisked street names (skip footnote detection when row has a classification code)
- Leading asterisks stripped from street display names (footnote markers, not part of the name)

### Changed
- Barangay page H1, SEO title/description, and Dataset schema now prefix "Brgy." to disambiguate from city pages (368 slug collisions nationwide)
- Zonal import batch size reduced from 500 to 250 for remote Supabase stability
- Import script now retries each batch up to 3 times with fresh Supabase client and exponential backoff; adds 2s delay between batches to avoid socket exhaustion

### Added
- `--resume` flag on zonal import script to continue value inserts after partial failure

## [2.3.0] - 2026-04-05

### Added
- Cloudflare Workers deployment: migrated from Vercel to OpenNext on Cloudflare Workers with R2 cache, D1 tag cache, and ISR
- Content-Security-Policy header with restrictive default policy (includes GA4 allowlist)
- Security headers: HSTS (63072000s, includeSubDomains, preload), X-Frame-Options DENY, nosniff, Referrer-Policy, Permissions-Policy
- Street dedup post-processor with vicinity-aware merge and phantom street filter
- Reverse validator for zonal value pipeline (99.75% accuracy on 1000-sample test)
- Max-value sanity cap and zero-value rejection for zonal value pipeline
- Condo classification columns folded into residential/commercial stats

### Changed
- Hosting: Vercel to Cloudflare Workers ($5/month Workers Paid plan)
- Images set to unoptimized (CF Free plan has no Image Resizing)
- Static page generation limited to 200 cities + 500 barangays (ISR handles rest)
- Removed `x-powered-by: Next.js` header disclosure
- Barangay display names normalized to collapse multiple spaces

### Fixed
- `localhost:3000` baked into all canonical URLs, og:url, sitemap, robots.txt, and JSON-LD when building with local env vars. Build now requires production `NEXT_PUBLIC_APP_URL`
- PostgREST 1000-row limit truncating city zonal values for large cities (batch fetch with size 10)
- Barangay cards showing no values when only street-level data exists (fall back to street-level averages)
- Manila NNN/DD barangay format grounding and stale-DO dedup across all regions
- Phantom streets where display_name equals vicinity stripped from output
- `city-of-` slug prefix normalization across all zonal value query paths
- 6 grounding gaps: province expansion (Davao de Oro/Occidental), IGACOS districts, reverse base number matching, bare Poblacion fallback, compound barangay splitting, manual override ordering
- 4 grounding issues: float barangays, zone sub-headers parsed as cities, province-as-city, footnote filter ordering
- False city import from BIR zone/block numbers parsed as barangays
- Duplicate `validBarangays` declaration in import script preventing compilation
- 10 ghost barangays (empty name/slug parser artifacts) deleted from production
- Ungrounded BIR continuation sections merged into grounded parent barangays
- Rizal cities (Antipolo, Rodriguez, San Mateo, Teresa) misclassified under Metro Manila
- City highlights showing stale barangay defaults instead of street-level data
- Empty-name barangay parsing artifacts appearing in city highlights

### Data Quality
- 95.1% barangay grounding rate (up from ~93%)
- 1,621 cities, 36,080 barangays, 219,644 value rows in production
- 310 barangays recovered via 6 systematic grounding fixes
- Davao City grounding improved from 70% to 94%

## [2.2.0] - 2026-03-19

### Added
- LTS pipeline rebuild: new `lts_records` table replaces `lts_verification_queue` and `project_research_queue`. Single-table design with direct DHSUD re-parse import, shared normalizer module, and streamlined admin review UI
- LTS admin RPC functions (`link_lts_to_project`, `exclude_lts_record`) with SECURITY DEFINER and admin permission checks, replacing direct table writes that were silently failing due to RLS
- Shared normalizer module (`src/shared/lib/normalize.ts`): consolidated developer name normalization, region normalization, and LTS grouping logic extracted from scattered scripts
- React.cache() request deduplication on 8 query functions (profiles, realties, projects, accreditations) to reduce Supabase egress from layout/page/generateMetadata triple-calls
- Query bounds (`.limit()`) on unbounded listing and hub fallback queries to prevent 35K+ row fetches
- Zonal parser: street name normalization for DO merge (periods, initials, suffixes), DO vicinity superseding for stale entries, cross-city PSGC barangay deduplication

### Changed
- LTS admin pages rewritten for `lts_records` schema: queue review, manual entry, expiring records views
- Admin sidebar updated with LTS record counts from new `get_lts_stats` RPC

### Fixed
- LTS admin write actions silently failing: RLS only allowed `service_role` but admin client used `authenticated` session. Now uses SECURITY DEFINER RPCs with `is_admin_or_service()` checks
- 14 audit findings from adversarial review: RPC security (caller permission checks), publish_status validation, DHSUD parser newline handling, date fallbacks, regional format support
- DROP FUNCTION statements with wrong parameter signatures leaving orphaned functions in database
- `get_lts_stats` SECURITY DEFINER function missing `SET search_path = public`
- Manila numbered barangay grounding: plain numbers ("10", "100") now matched as "BARANGAY N". Tondo coverage 0.2% to 52%, Caloocan 0% to 85%, Binondo 0% to 97%
- 18 ungrounded cities resolved via BIR district overrides and DO-number-as-city overrides
- Street suffix stripping preserving distinct street types (RIZAL ST vs RIZAL AVE no longer falsely merged)
- Zonal import truncate timeout on large tables: uses psql TRUNCATE CASCADE instead of PostgREST DELETE

### Removed
- Dead LTS pipeline code: matcher, verification queue, research queue, bulk-create scripts, seed scripts
- Old `lts_verification_queue` and `project_research_queue` tables (replaced by `lts_records`)

## [2.1.0] - 2026-03-16

### Added
- Agentic zonal parser pipeline: 3-stage Python pipeline (structure, extraction, grounding) replaces rule-based parser. Processes 120 BIR RDO Excel files with PSGC entity resolution
- Supabase zonal schema: 6 tables (regions, provinces, cities, barangays, values, slug aliases) with RLS, full-text search indexes, and RPC functions for stats/highlights
- Import script with key-based ID mapping, street slug deduplication, and looped truncate for reliable re-imports
- Paginated query layer (supabase-loader.ts) replacing static JSON data loader. Handles 39K+ barangays and 225K+ value rows without Supabase 1000-row limit truncation
- RPC functions: get_city_stats, get_city_highlights, get_top_cities_by_residential, get_street_counts_per_barangay
- City slug alias resolution for both city and barangay page routes
- Popular cities homepage section powered by server-side aggregation

### Changed
- Zonal value data source: static JSON files (164 MB) replaced by Supabase queries
- City stats computed server-side via single RPC (was duplicated client-side)
- Barangay pages now show real city stats and RDO code/name from parent city
- Zone types expanded: residential_condo, commercial_condo, institutional, government_land added to ZonalValues interface
- Search sanitized against ILIKE wildcards and tsquery parse errors

### Fixed
- Import ID mapping: key-based composite matching replaces positional array index (prevented silent data corruption)
- Deleted values excluded from stats, highlights, and assembled barangay data
- Zero-value zone types preserved (|| null changed to ?? null)
- City redirect loop guard on aliased slugs
- Homepage metadata updated from 2025 to 2026

## [2.0.1] - 2026-03-04

### Fixed
- LTS timezone off-by-one: `getFutureDatePH` used +08:00 offset that caused `setDate`/`getDate` to operate on UTC day, making all "expiring within N days" windows one day short on UTC servers (Vercel)
- LTS placeholder dates: DHSUD sentinel values like "31-Dec-1899" now rejected (pre-2000 dates treated as missing)
- LTS data quality: LTS number format classifier added (standard, regional, amendment, numeric_only) with confidence adjustments for amendment records
- LTS expiry UI: verified projects with missing expiry dates now show dashed badge border and warning message instead of silently omitting the field
- All date comparisons in LTS queries now use Philippine timezone (Asia/Manila) instead of UTC

## [2.0.0] - 2026-03-03

### Added
- Zonal values footnote extraction: BIR Excel footnote legends parsed and linked to street entries. 5,825 streets now carry footnote annotations, 494 streets marked as deleted/defunct (not existing, transferred, merged, consolidated). 19,653 streets and 1,061 barangays had embedded asterisks stripped from display names
- Zonal values validation tool: standalone script comparing parsed JSON against source Excel files, producing diff reports (JSON + markdown) showing parsed, missed, and mismatched values
- Blog system: full MDX-powered blog with post listing, TOC sidebar, share buttons, and SEO metadata
- First blog post: "How to Compute Property Value in the Philippines"
- 3-node JSON-LD @graph schema for blog posts: WebPage (reviewedBy, lastReviewed), TechArticle (mentions, dependencies), HowTo (5 steps for rich snippets). Person references unified to site-wide `/#principal` @id.
- Image MDX component with figure/figcaption rendering
- /insights section with Reports and Blog subsections
- "State of Philippine Real Estate 2025" data report: MDX-powered with sticky TOC, intersection observer active section tracking
- AEO enhancements: JSON-LD Report + Dataset schemas, Key Figures box, APA/MLA citation block with copy buttons
- Downloadable CSV data supplement (864 LTS records from DHSUD 2025 data)
- Enhanced Open Graph tags with structured description for report pages
- Responsive ReportTable component: bordered table on desktop, stacked cards on mobile with auto numeric alignment
- Share buttons (X/Twitter, Facebook, LinkedIn, copy link) on report pages
- Insights link in site header (desktop + mobile) and footer

### Fixed
- LTS Report v1.1: corrected Calamba emerging cities count (12 → 22 to match Top 20 table), clarified city name deduplication methodology note, added changelog section to report
- Zonal values parser audit: 17 bugs fixed (BUG-1 through BUG-17) across critical, moderate, and minor severity. All 120 RDO files re-parsed. Value extraction jumped from ~99K to 1,017,019 values (10x improvement across 2,053 cities)
- Zonal values BUG-1 (critical): multi-sheet parsing now captures all municipalities per Excel file, not just the latest sheet
- Zonal values BUG-2 (critical): street/vicinity state reset correctly between barangays, fixing misattributed streets
- Zonal values BUG-4 (critical): bare "A" agricultural classification code no longer silently dropped
- Zonal values BUG-5 (critical): improved barangay header detection reduces false triggers from data rows
- Zonal values BUG-6: avg_commercial calculated properly in city merges instead of hardcoded 0
- Zonal values BUG-7: summary stats use merged cityIndex to avoid overcounting multi-RDO cities
- Zonal values BUG-9: footnotes split into city-level and barangay-level dictionaries so city footnotes survive barangay-level changes
- Zonal values BUG-10: DO year extraction rejects values < 1990 (were picking up DO number ranges)
- Zonal values: slug collisions resolved. Streets like "A. MABINI ST." and "A. MABINI" both slugified to `a-mabini`, causing 11,432 value mismatches across 61 RDOs. Duplicate slugs now get `-2`, `-3` suffixes. Empty street slugs become `area-1`, `area-2`. L3 accuracy: 98.3% to 100.0%
- Zonal values: deleted/defunct streets excluded from search index, province zone counts, and city min/max residential ranges (premerge finding)
- Zonal values: newlines collapsed in street and barangay display names (premerge finding)
- Zonal values: Sta. Rosa City (Laguna) now correctly separated from Biñan City in RDO 057. 16 barangays (Dita, Balibago, Macabling, Sinalhan, Tagapo, etc.) were incorrectly grouped under Biñan due to a parser regex that didn't handle abbreviated city names with periods (STA., STO., GEN.)
- Zonal values: mixed barangay header formats within a single BIR Excel sheet now handled correctly. RDO 013 (Cagayan) had 19 municipalities stuck at 1 barangay each because some used "Barangay : NAME" format while others used "ZONE/BARANGAY NAME". RDO 078 (Negros Occidental) and RDO 091 (Zamboanga del Norte) had similar issues. Parser now detects barangay headers format-agnostically.
- Zonal values: city names normalized to uppercase across all extraction formats, fixing duplicates from mixed-case Excel headers (e.g., "Himamaylan" vs "HIMAMAYLAN" merged)
- Zonal values: leading colons and trailing underscores stripped from city/barangay names extracted from BIR Excel files
- Zonal values: 3-cell colon format (`Label | : | VALUE`) now detected for barangay/municipality headers, fixing 33 cities in RDO 009 (Benguet), 011 (Kalinga/Apayao), 012 (Ifugao) that had all barangays collapsed into 1
- Zonal values: plural "BARANGAYS" label recognized (RDO 072 Capiz), fixing 4 municipalities (Mambusao, Panay, Panitan, Pilar)
- Zonal values: false positive city detection blocked for parenthetical context like "(WITHIN THE MUNICIPALITY)" (RDO 087 Samar)
- Zonal values: hyphenated city name variants now merge with spaced versions (PRIETO-DIAZ merged with PRIETO DIAZ in RDO 068)
- Zonal values: duplicate "CITY CITY" suffix collapsed (GENERAL SANTOS CITY CITY in RDO 110)
- Zonal values: garbage city names filtered (vicinity descriptions, classification codes as city names)
- Person @id aligned to `/#principal` across all JSON-LD graphs so Google connects them as a single entity
- External nofollow links now correctly get both `nofollow` and `noopener noreferrer` rel attributes
- Markdown tables in report pages rendering as raw pipe-delimited text (missing remark-gfm plugin)
- Narrow tables (2-3 columns) no longer stretch to full width, auto-sized to content instead
- All tables (reports + zonal values) now horizontally scrollable on mobile with sticky first column and fade hint, replacing the card-based mobile layout
- State of RE 2025 report: merged split city name variants in Top 20 ranking (e.g. "City of Calamba" + "Calamba" = 22), clarified total vs. residential unit counts (619,937 total / 329,852 residential), added Data Dictionary, Transformation Notes, and Limitations to Methodology

### Changed
- Updated MASTER-TODO with live database stats: 25,264 broker profiles, 5,046 projects, 2,282 developers, 7,820 LTS records, 1,441 cities, 33,633 barangays, 199,674 zonal value records

## [1.5.0] - 2026-02-20

### Added
- Full effectivity dates extracted from Excel barangay headers (100% coverage: 33,632/33,633 barangays, 1,441/1,441 cities)
- Barangay-level search: 33K+ barangays searchable by name or "barangay city" combo
- RDO-to-barangay mapping: each barangay now carries its specific RDO code and name
- RDO grouping on multi-RDO city pages (Makati, QC, Manila, Cebu City, Davao City)
- GitHub profile (GodModeArch) in person sameAs across all schema entities
- Interactive tax estimator on zonal value pages
- General Purpose (GP) column as distinct BIR classification
- AEO infrastructure: llms.txt, answer-first hero, homepage FAQ schema

### Fixed
- Barangay headline values use median instead of max, fixing 930 barangays inflated by condo outliers
- Province assignments for 85 cities across 13 regions (parser used global name map instead of RDO config)
- Barangay pages in multi-RDO cities now show their specific RDO, not the merged city RDO list
- Parking Slot (PS) separated from Commercial classification
- Street vicinity preservation in barangay headline values

### Changed
- Province derivation: cities inherit province from their RDO config, with cross-province overrides only for RDO 045 (Rizal) and RDO 079 (Siquijor)
- Removed 260-line CITY_PROVINCE_MAP and data-loader workarounds (PROVINCE_FIX, buildAcceptedRegions)
- All pages set to fully static with 24h cache and on-demand revalidation
- AEO bots allowed in robots.txt

## [1.4.0] - 2026-02-13

### Added
- Barangay-level zonal value pages with zone distribution charts
- ISR rendering for barangay and broker profile pages

### Fixed
- Latest DO spreadsheet per RDO used for data generation
- City key normalization strips punctuation correctly

## [1.3.0] - 2026-02-06

### Added
- Enhanced zonal value parser: extracts all municipalities from multi-sheet Excel files
- 1,764 city-level zonal value pages

### Fixed
- Province tagging for Metro Manila cities
- Effective date computed from actual DO year instead of hardcoded 2023

## [1.2.0] - 2026-02-01

### Added
- Trust chain schema for broker credentials
- Verification provenance layer for AEO trust signals
- .well-known identity verification and data provenance table
- FAQPage glossary for RAG system targeting
- Circular trust schema linking ren.ph and godmode.ph identity

### Fixed
- JSON-LD schemas rendered outside Suspense for initial HTML visibility
- Provenance stats updated to 97.7% official / 2.3% third-party
- Zonal value parser accuracy improved to 91% quality score

## [1.1.0] - 2026-01-28

### Added
- Market Snapshot section on zonal value city pages
- BIR source citation on zonal value pages
- Print-friendly due diligence checklist
- Legal pages (Terms of Service, Privacy Policy)

### Fixed
- Duplicate keys in popular cities list
- Multi-RDO city slug normalization

## [1.0.0] - 2026-01-03

### Added
- Broker verification engine with 25,264+ PRC-verified records
- License to Sell verification against 8,690 DHSUD records
- BIR Zonal Values lookup for 34,000+ barangays
- Developer directory with project-centric search
- Schema.org structured data (Phases 1-3: foundation, core entities, directory schemas)
- Broker profile pages with contextual content and SEO enrichment
- Project pages with amenities, units, landmarks, and FAQ schema
- REN Academy with free courses: RA 9646 Essentials, PD 957, Maceda Law, Condominium Act
- Due diligence checklist
- Google Analytics integration
- EEAT micro-copy and footer trust signals
- Trigram indexes for search performance
- Static generation for top 1,000 broker profiles
