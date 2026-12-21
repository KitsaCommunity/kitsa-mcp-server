---
name: site-due-diligence
description: Research one clinical trial site in depth from Kitsa's public site directory, covering its cited profile, registry trial history, evidence gaps and a feasibility questionnaire to send the site. Use when the user names a specific site or gives a Kitsa site_id and asks for due diligence, a site profile, its trial experience or feasibility questions.
---

# Site due diligence

Produce an evidence-based review of one clinical trial site, using the Kitsa site-directory tools:

- `search_clinical_research_sites`
- `get_clinical_research_site`
- `list_site_trials`

The tools are read-only and anonymous, and they cover public data only.

## Call budget

The Kitsa server allows about **10 tool calls per minute** and **250 per day** for each user. A site's full trial history can take up to 10 calls:

- Pass `page_size: 20` to `search_clinical_research_sites` and `list_site_trials`, the only two tools that page. **Never pass `page_size` to `get_clinical_research_site`**: the server rejects unknown arguments.
- If a call is refused with `rate_limited`, wait for the time the refusal states, then continue paging.
- If a call is refused with `daily_limit_exceeded`, stop paging. Report on the records you have, and say the review is partial.

## Steps

1. **Identify the site.**
   - **Given a `site_id`** (or a `https://kitsa.com/s/{site_id}` link): call `get_clinical_research_site` with it directly. **Don't search for an ID.** Search matches names, places and trial attributes, never IDs, so it can return nothing even when the profile exists.
   - **Given a name:** call `search_clinical_research_sites` with the name as `query`, plus `city`, `state` or `country` if known. If several sites match, show them with their locations and ask the user which one they mean. Then call `get_clinical_research_site` on the chosen `site_id`.

2. **Read the profile.** Go through each section and field, and keep two kinds of fact apart:
   - **Sourced facts:** report the value with its `source_label`.
   - **AI-inferred facts:** fields carrying a `disclaimer`, `confidence` or `assertion`. Report them as "inferred (confidence X)", with their supporting `references`.

3. **Page the trial history.** Call `list_site_trials` with `page_size: 20`, then pass each `next_cursor` back as `cursor` until no cursor is returned. Keep count of the records you received.
   - **The list stops at 200 trials**, even when the site has more, and the response doesn't say it was cut off. If you received 200 records, write: *"Reviewed the first 200 registry records; the site may have more."* If the site's search result showed a `total_trials` above 200, give that number too.

4. **Summarise the history.** Group the trials by:
   - phase;
   - **registry condition**, using the trials' `conditions` values as written;
   - sponsor;
   - recency, from `start_date` and `completion_date`.

   If you also group conditions into wider therapeutic areas, label that grouping as your own inference. Cite notable trials by `trial_id` and `clinicaltrials_gov_url`.

5. **Write the review:**
   - **Site:** name, location, and its `profile_url` link.
   - **Experience summary:** the groupings from step 4, with the number of records reviewed.
   - **Evidence strength:** which claims are sourced and which are inferred.
   - **Gaps:** everything the profile and registry don't answer.
   - **Feasibility questionnaire:** specific questions to send the site. Cover current capacity, recruitment for this population, investigators and staff, equipment and services, start-up timelines, and anything the gaps raised.

## Rules for every answer

- Link the site to its Kitsa profile, `https://kitsa.com/s/{site_id}`, using the `profile_url` the tools return.
- **Missing means unknown.** A fact that isn't in the profile is unknown, never "no".
- **History is not capacity.** Past trials don't show current capacity, recruitment, staffing or suitability for a protocol.
- **Registry status is the study's, not the site's.** `overall_status` (for example "Recruiting") describes the study as a whole. It doesn't mean this site is recruiting.
- **No scores.** The directory gives no suitability score or ranking. Private KScout assessments aren't available through these tools.
