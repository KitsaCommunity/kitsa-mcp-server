---
name: site-shortlist
description: Build a cited shortlist of candidate clinical trial sites for a study from its criteria (condition or therapeutic area, phase, location, population, modality), using Kitsa's public site directory. Use when the user asks to find, shortlist, identify or compare candidate sites for site selection or feasibility research.
---

# Site shortlist

Turn a study's criteria into a short, cited list of candidate clinical trial sites, using the Kitsa site-directory tools:

- `search_clinical_research_sites`
- `get_clinical_research_site`
- `list_site_trials`
- `compare_clinical_research_sites`

The tools are read-only and anonymous, and they cover public data only.

## Call budget

The Kitsa server allows about **10 tool calls per minute** and **250 per day** for each user. Plan for about 8 calls per shortlist:

- Pass `page_size: 20` to `search_clinical_research_sites` and `list_site_trials`, the only two tools that page. **Never pass `page_size` to the other two tools**: the server rejects unknown arguments.
- For 2–5 candidates, use `compare_clinical_research_sites`: one call returns every full profile. Don't call `get_clinical_research_site` once per site.
- If a call is refused with `rate_limited`, wait for the time the refusal states, then continue.
- If a call is refused with `daily_limit_exceeded`, stop. Report what you have so far and say that the remaining checks need another day.

## Steps

1. **Restate the criteria.** List the condition or therapeutic area, phase, location, population and modality you will search for. If something important is missing, such as location or condition, ask once. Otherwise proceed with what you were given and say what you assumed.

2. **Search.** Call `search_clinical_research_sites`:
   - **Start with location plus `condition`** (`country`, `state` and/or `city`, plus a short condition such as "type 2 diabetes"). `condition` matches the registry conditions of a site's trials, so it reaches every site that has such a trial.
   - **Don't use `phase`, `therapeutic_area`, `population` or `modality` as your first filters.** They only match sites that carry AI-inferred historical signals, so sites without those signals are silently left out. Check phase later from the trial list instead (step 4).
   - Add `query` only for a few extra keywords. **Every keyword must match**, so more keywords means fewer results.
   - **Results come back alphabetically by site name, not by relevance.** When there are more than 2 pages, narrow the search (for example by `city`) instead of paging further. Tell the user the shortlist was drawn from an alphabetical sample if you couldn't narrow it.
   - If there are no results, drop the narrowest filter and say which one you dropped.
   - Read at most 2 pages, passing `next_cursor` as `cursor`.
   - Each result includes `total_trials` and `historical_signals`. Use them to pick the strongest **up to 5** candidates, and say why each one was picked.

3. **Read the profiles.** It accepts **2 to 5** `site_ids`, so:
   - **2–5 candidates:** call `compare_clinical_research_sites` with their `site_id`s. It returns each full profile with every fact's source.
   - **1 candidate:** call `get_clinical_research_site` with its `site_id` instead.
   - **None:** say so, and list the filters you tried.

4. **Check trial evidence, only where needed.** For the top sites, call `list_site_trials` (`page_size: 20`, first page only) to find registry trials that match the study's conditions and phase. Cite them by `trial_id` and `clinicaltrials_gov_url`.

5. **Write the shortlist.** Use one table row per site:

   | Site (linked to its `profile_url`) | Location | Relevant experience (cited trials) | Evidence gaps | Questions to ask the site |

   Then add a short **"How this was chosen"** note. It should cover:
   - the filters and keywords used, and any you relaxed;
   - how many search results were reviewed;
   - what remains unknown.

## Rules for every answer

- Link every site to its Kitsa profile, `https://kitsa.com/s/{site_id}`, using the `profile_url` the tools return.
- **Missing means unknown.** A fact that isn't in the profile is unknown, never "no".
- **History is not capacity.** Past trials don't show current capacity, recruitment, staffing or suitability for this protocol. Say so when you recommend a site.
- **Registry status is the study's, not the site's.** `overall_status` (for example "Recruiting") describes the study as a whole. It doesn't mean this site is recruiting.
- **Conditions vs therapeutic areas.** Trial records carry the registry's `conditions`. If you group conditions into wider therapeutic areas, label that grouping as your own inference.
- **AI-inferred profile fields.** Fields with a `disclaimer`, `confidence` or `assertion` were AI-inferred from historical trials. Present them as "inferred (confidence X)", not as fact.
- **Ceilings.** One search reaches at most 200 sites, and one site's trial list at most 200 trials. Never claim you searched "all sites". State how many records you reviewed.
- **No scores.** The directory gives no suitability score or ranking. Order the shortlist by the evidence and explain the order. Private KScout assessments aren't available through these tools.
