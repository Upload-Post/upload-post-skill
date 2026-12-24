# LinkedIn Ads: sponsor a Page post

Advertise a post of a LinkedIn Page, from the user's own LinkedIn ad account. LinkedIn charges the ad spend to that account; Upload-Post never does. Full reference: https://docs.upload-post.com/api/linkedin-ads

## Rules to know first

- **Everything is created as a draft.** Nothing spends until the campaign group, the campaign and the creative (the ad) are all `ACTIVE` and LinkedIn has approved the ad. Resuming, or sending an active status, spends the user's money: ask first, with the budget, the dates and the targeting in front of them.
- **Money is in whole units** of the ad account's currency, not micros: `20` is 20.00. Dates are epoch milliseconds.
- **Without `run_schedule` a boost starts now and has no end.** Send `end` unless the user wants it to run until paused. The start cannot be changed later.
- **`political_intent`, `POLITICAL` or `NOT_POLITICAL`, is the user's own declaration to LinkedIn.** `NOT_POLITICAL` confirms that none of the ads is political advertising. Ask them; never assume it. LinkedIn takes no political ads aimed at the EU.
- **LinkedIn serves nothing to fewer than 300 members.** Check the targeting with `audience-count`.
- **It has its own sign-in.** Connecting or disconnecting LinkedIn Ads never touches the LinkedIn connection used to publish. The person who signs in needs a role on the ad account, and on the Page to sponsor its posts.
- **Never repeat a write that answered `502 write_outcome_unknown`.** LinkedIn may have applied it: list the campaigns first.

## With the API

Base: `https://api.upload-post.com/api/uploadposts/ads/linkedin`, header `Authorization: Apikey YOUR_KEY`. With several ad accounts connected, add `X-Ads-Account-Id: <account_id>`, or `?profile_username=` for the account linked to a profile.

```bash
L=https://api.upload-post.com/api/uploadposts/ads/linkedin
AUTH='Authorization: Apikey YOUR_KEY'

# 1. Is an ad account connected? If not, POST $L/connect returns authorize_url for the user to open
curl "$L/accounts" -H "$AUTH"

# 2. Find the post: the Page, then its posts (use the id of the post, a urn:li:share or urn:li:ugcPost)
curl "$L/pages" -H "$AUTH"
curl "$L/pages/1234567/posts" -H "$AUTH"

# 3. Targeting values, how many members they reach, and the suggested bid (in the ad account's currency)
curl -G "$L/targeting/entities" -H "$AUTH" \
  --data-urlencode 'facet=locations' --data-urlencode 'query=Spain'
TARGETING='{"include": {"and": [{"or": {"urn:li:adTargetingFacet:locations": ["urn:li:geo:105646813"]}}]}}'
curl -X POST "$L/targeting/audience-count" -H "$AUTH" -H 'Content-Type: application/json' \
  -d "{\"targeting_criteria\": $TARGETING}"
curl -X POST "$L/budget-pricing" -H "$AUTH" -H 'Content-Type: application/json' \
  -d "{\"targeting_criteria\": $TARGETING, \"bid_type\": \"CPM\"}"

# 4. Create the boost, as a draft: 20.00 a day, from 1 to 8 January 2027
curl -X POST "$L/boost" -H "$AUTH" -H 'Content-Type: application/json' -d "{
  \"post_urn\": \"urn:li:share:7000000000000000001\",
  \"daily_budget\": 20,
  \"unit_cost\": 12,
  \"targeting_criteria\": $TARGETING,
  \"political_intent\": \"NOT_POLITICAL\",
  \"run_schedule\": {\"start\": 1798761600000, \"end\": 1799366400000},
  \"idempotency_key\": \"launch-boost-1\"
}"
# {"success": true, "campaign_group_id": "601", "campaign_id": "701", "creative_id": "801", "status": "DRAFT", ...}

# 5. After the user says yes: turn it on (this starts spending)
curl -X POST "$L/campaign-groups/601/resume" -H "$AUTH"
curl -X POST "$L/campaigns/701/resume" -H "$AUTH"
curl -X POST "$L/creatives/801/resume" -H "$AUTH"

# 6. Results, and who saw it
curl "$L/campaigns/701/insights" -H "$AUTH"
curl "$L/campaigns/701/insights?breakdown=job_title" -H "$AUTH"
```

- `total_budget` can replace `daily_budget`. `unit_cost` is the bid: required, except with an automatic bid (`"optimization_target_type": "MAX_CLICK"`, `MAX_IMPRESSION`...).
- `objective_type` is `ENGAGEMENT` by default; also `BRAND_AWARENESS`, `WEBSITE_VISIT`, `WEBSITE_CONVERSION`, `VIDEO_VIEW` and `LEAD_GENERATION`, which needs `leadgen_call_to_action`: `{"destination": "urn:li:adForm:<form_id>", "label": "SIGN_UP"}`. `cost_type` is `CPM` by default; also `CPC` and `CPV`.
- `locale` follows the interface language in the targeting (`interfaceLocales`), else `{"country": "US", "language": "en"}`: leave it out.
- `"offsite_delivery_enabled": true` also shows the ad on the LinkedIn Audience Network (off by default).
- With `campaign_group_id` the campaign goes in a group that already exists, whose own status never changes.
- A targeting facet goes by its name in the search (`locations`, `seniorities`, `titles`, `industries`...) and by its URN in `targeting_criteria`. `GET /targeting/facets` lists them; without `query`, `/targeting/entities` returns the whole list of a small facet such as `seniorities`.
- If LinkedIn refuses a step of a boost, the drafts already made are deleted. `details.created` lists what is left, if anything: check it on LinkedIn.
- `totals` in a report has `spend`, `impressions`, `clicks`, `ctr`, `cpc` and `cpm`. Without dates it covers the last 30 days; from more than 6 months ago, whole months. One ad has its own report too: `/creatives/<id>/insights`. Breakdowns by job title, seniority, industry, company size or country are approximate and up to 48 hours late.
- To stop: `POST /campaigns/<id>/pause`. An ad in review cannot be paused: pause its campaign. To change: `PATCH /campaigns/<id>`, where a field sent as `null` is removed. To remove: `DELETE /campaigns/<id>?confirm=true` (final; a draft is deleted, the rest is marked for deletion).
- Building it by hand (campaign group, campaign, creative), posts only for ads, lead forms, leads and conversions use LinkedIn's own field names (`runSchedule`, `dailyBudget`, `politicalIntent`...): see the docs above.

## With the MCP server

The same steps with the tools `linkedin_ads_read` and `manage_linkedin_ads`:

1. `linkedin_ads_read` `{"action": "accounts"}`. With none connected, `manage_linkedin_ads` `{"action": "connect"}` returns the `authorize_url` the user opens.
2. `linkedin_ads_read` `{"action": "pages"}`, then `{"action": "page_posts", "organization_id": "1234567"}`.
3. `linkedin_ads_read` `{"action": "targeting_entities", "params": {"facet": "locations", "query": "Spain"}}`, then `audience_count` and `budget_pricing` with `params.targeting_criteria`.
4. `manage_linkedin_ads` `{"action": "boost", "params": {"post_urn": "urn:li:share:7000000000000000001", "daily_budget": 20, "unit_cost": 12, "targeting_criteria": {"include": {"and": [{"or": {"urn:li:adTargetingFacet:locations": ["urn:li:geo:105646813"]}}]}}, "political_intent": "NOT_POLITICAL", "run_schedule": {"start": 1798761600000, "end": 1799366400000}}}`.
5. After the user approves: `{"action": "resume_campaign_group", "campaign_group_id": "601"}`, `{"action": "resume_campaign", "campaign_id": "701"}` and `{"action": "resume_creative", "creative_id": "801"}`. Outside ChatGPT the first call returns a preview; repeat it with `"confirmed": true` once they agree.
6. `linkedin_ads_read` `{"action": "insights", "campaign_id": "701", "params": {"breakdown": "job_title"}}`.
