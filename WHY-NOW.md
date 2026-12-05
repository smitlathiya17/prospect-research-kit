# Why Now? Find and verify buying signals

Use this playbook when a user wants timely business prospects. Run it either after basic fit verification or as a discovery route in its own right (especially procurement). The question is “What changed that makes this offer more relevant now?” Record the observable change separately from the possible need. A timely event is not permission to contact anyone.

Trademark records are for [identity verification only](PLAYBOOKS.md#trademark-lookup-identity-verification-only). Do not use filing activity as a lead source or timing signal.

## 1. Set timing and search scope

Use the user's buying cycle if known. Otherwise start with events announced or verified in the last **90 days**, and upcoming milestones in the next **90 days**. As a targeted exception, an open tender inside scope remains relevant regardless of its original publication date; a longer lead-time launch can be retained as Watch with a suggested recheck date. Use an explicit as-of date. Record both signal/announcement date and event date or deadline; never substitute the search crawl date, article update date, or today's check date for the event date. Try two or three queries per signal family in the target markets; translate key terms if useful.

## 2. Search and verify by signal

| Signal | Where to look and what to search | What qualifies |
| --- | --- | --- |
| Public RFP/RFQ/tender | The buyer's procurement portal, municipality/school/hospital tender page, [CanadaBuys](https://canadabuys.canada.ca/en/tender-opportunities), or [SAM.gov Contract Opportunities](https://sam.gov/contracting). Try `"request for proposals" "commercial cleaning" "Ontario"`, `"appel d'offres" "entretien ménager" "Québec"`, and category synonyms on the portal. | On the authoritative notice, verify buyer, notice ID, status, scope, latest amendments, response deadline **with timezone**, and official response channel. Check obvious eligibility constraints, mandatory site visits and separate questions deadlines. An open, relevant and apparently feasible solicitation is direct evidence of demand. An RFI, forecast, prequalification, award, expired or cancelled notice is not an open bid for the contract. If prequalification is open, label it separately; don't imply an award opportunity. No side-channel pitching or bids. |
| Store opening, relocation, new facilities | Company newsroom, official location page, dated company social post, mall/landlord announcement, municipal permits, local trade press. Try `"opening soon" bakery "Kingston"`, `"new location" "physiotherapy" "Guelph"`, `"[company]" "grand opening"`. | Confirm location and planned vs open status on the company or property operator's official page; corroborate dates if inconsistent. A permit proves a filing, not an opening. Explain the likely need tied to the opening (e.g., fixtures before opening); existing supplier and budget remain unknown. |
| New service/product line or market | Company launch or press page, dated product/category announcement, authorized dealer announcement, or verified official ad. Try `"[company]" "now offering"`, `"introducing" "mobile grooming" "Barrie"`, `"[company]" launch distributor`. | Match the exact launch, market and date to the user's offer. A recently updated product page or routine promotional ad alone does not prove the service is new. Keep direct evidence of the announcement. |
| Relevant hiring | Employer's official careers site and linked recruiting platform; use job boards as pointers. Try `"[company]" careers "inventory coordinator"` or `"opening team" "store manager" "Stratford"`. | Confirm relevant duties, employer, location and posting date/status. A current, directly relevant opening can support a timing inference; one generic role, evergreen listing, recruiting-agency post, or removed job normally stays weak/unverified. Hiring may be replacement or an in-house alternative to the offer; say so when plausible. |
| Supplier or partner call | Official partner, vendor or franchise page, buyer's expo announcement, or dated procurement page. Try `"[category]" "seeking suppliers" "[region]"` or `"[company]" "vendor applications" deadline`. | Verify an actual intake window and scope. A static partner form is a contact route, not a timing signal. Record deadline and route without registering or submitting. |

## 3. Rank with the existing rubric

- **Signal 2 / Act-now candidate:** Dated, verified and directly relevant, with a still-open or useful window. Label the *basis* `direct-demand` (such as a qualifying open RFP) or `timing-inference` (such as a confirmed opening that may create a fit). Check hard exclusions first; a high timing score never bypasses them.
- **Signal 1 / Watch or Review:** Credible change but weaker connection, early timing, unclear remaining window, or eligibility not yet confirmed. Provide a specific next check. An otherwise relevant lead can still be strong for reasons outside timing, but do not present it as ready for this opportunity.
- **Signal 0 / No verified timing reason:** Stale, closed, cancelled, duplicate, unrelated or unsupported as a current opportunity. Log any useful historical evidence separately. Do not turn a tender award or closure into an urgent lead.

For each business, attach at most the two most relevant events. Retain one lead per buying entity and merge duplicate reports of the same event. Record distinct notices under their notice IDs without double-counting them as separate businesses. For active deadlines, recheck the authoritative notice immediately before handoff and flag missing timezone or mandatory dates; don't silently assume. Recommend an action for the human to consider, not any autonomous outreach, calendar watch, registration, or submission.

## 4. Output one sentence a reviewer can test

**Pattern:** “[Business] [verified event] on/for [date]; that may make [offer] useful because [specific reason]. [Uncertainty or gate]. [Review action].”

**Fictional dry runs:**
- **Open demand:** A fictional city amends its cleaning tender from Jan 10 to Jan 18, 2027, 2 p.m. ET; a Dec 20, 2026 site visit is mandatory. As of Dec 15, use the amended deadline and flag the visit before recommending procurement review. If the visit was missed by the time of the check and that disqualifies the vendor, Hold even if the bid portal is open.
- **Timing inference:** A fictional clinic confirms a second site opening Feb 1, 2027. An inventory software vendor can flag possible two-location stock coordination, not claim purchasing intent. A generic receptionist vacancy adds no unique support.
- **False positive:** A job-board copy and two news articles repeat a store announcement from a year ago; a recently refreshed page doesn't make it current. Keep one historical signal if useful and assign no current timing points.

**CSV:** Use the existing observation, signal date, source URLs and checked-on fields. Add the `why_now_*` fields only when relevant. In `why_now_deadline_with_timezone`, use the official date/time and timezone (or `unknown`); leave blank when no deadline applies. In `why_now_status` use `act-now-candidate`, `watch-review`, or `no-verified-timing`. For `why_now_basis`, use `direct-demand`, `timing-inference`, or `unverified`. Include the specific source link in `source_urls`.
