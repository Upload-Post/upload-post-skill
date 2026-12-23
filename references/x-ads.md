# X Ads: boost a post

Advertise a post that is already on X, from the user's own X ad account. X charges the ad spend to that account; Upload-Post never does. Full reference: https://docs.upload-post.com/api/x-ads

## Rules to know first

- **Everything is created paused.** Nothing spends until the line item and the campaign are both `ACTIVE`. Resuming, or sending `"status": "ACTIVE"`, spends the user's money: ask first, with the budget, the dates and the targeting in front of them.
- **Money is in micros** of the ad account's currency: `5500000` is 5.50.
- **The daily budget goes on the line item** (X's ad group) and is required. A campaign takes no daily budget, only an optional total cap.
- **Without targeting X serves the ad worldwide.**
- All the line items of a campaign share one `objective`. `FOLLOWERS` needs `product_type` `PROMOTED_ACCOUNT` (a boost sets it for you).
- **Never repeat a write that answered `502 write_outcome_unknown`.** X may have applied it: list the campaigns first.

## With the API

Base: `https://api.upload-post.com/api/uploadposts/ads/x`, header `Authorization: Apikey YOUR_KEY`. With several ad accounts connected, add `X-Ads-Account-Id: <account_id>`, or `?profile_username=` for the account linked to a profile.

```bash
X=https://api.upload-post.com/api/uploadposts/ads/x
AUTH='Authorization: Apikey YOUR_KEY'

# 1. Is an ad account connected? If not, POST $X/connect returns authorize_url for the user to open
curl "$X/accounts" -H "$AUTH"

# 2. Find the post (ids are strings) and the targeting values
curl "$X/posts?type=organic" -H "$AUTH"
curl -G "$X/targeting/options/locations" -H "$AUTH" \
  --data-urlencode 'q=Spain' --data-urlencode 'location_type=COUNTRIES'

# 3. Create the boost, paused
curl -X POST "$X/boost" -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "post_id": "1990000000000000001",
  "daily_budget_amount_local_micro": 10000000,
  "total_budget_amount_local_micro": 50000000,
  "end_time": "2027-01-08T00:00:00Z",
  "targeting": [{"targeting_type": "LOCATION", "targeting_value": "0123456789abcdef"}],
  "idempotency_key": "launch-boost-1"
}'
# {"success": true, "campaign_id": "hx7k2", "line_item_id": "m4p9z", "status": "PAUSED", ...}

# 4. After the user says yes: turn it on (this starts spending)
curl -X POST "$X/line-items/m4p9z/resume" -H "$AUTH"
curl -X POST "$X/campaigns/hx7k2/resume" -H "$AUTH"

# 5. Results
curl "$X/insights?entity=CAMPAIGN&entity_ids=hx7k2" -H "$AUTH"
```

- Search targeting in English. For a country always send `location_type=COUNTRIES`: without it X may answer only with cities and regions.
- `objective` is `ENGAGEMENTS` by default; also `REACH`, `VIDEO_VIEWS` (the post needs a video), `WEBSITE_CLICKS` (it needs a link) and `FOLLOWERS`.
- If a boost stops half way, `details.created` lists what already exists on X: finish it or delete the campaign.
- Spend in the metrics is `billed_charge_local_micro`. Every metric is a list, with one value per item of `periods`.
- To stop: `POST /campaigns/<id>/pause`. To remove: `DELETE /campaigns/<id>?confirm=true` (final).

## With the MCP server

The same steps with the tools `x_ads_read` and `manage_x_ads`:

1. `x_ads_read` `{"action": "accounts"}`. With none connected, `manage_x_ads` `{"action": "connect"}` returns the `authorize_url` the user opens.
2. `x_ads_read` `{"action": "posts", "params": {"type": "organic"}}` and `{"action": "targeting_options", "kind": "locations", "params": {"q": "Spain", "location_type": "COUNTRIES"}}`.
3. `manage_x_ads` `{"action": "boost", "params": {"post_id": "1990000000000000001", "daily_budget_amount_local_micro": 10000000, "end_time": "2027-01-08T00:00:00Z", "targeting": [{"targeting_type": "LOCATION", "targeting_value": "0123456789abcdef"}]}}`.
4. After the user approves: `{"action": "resume_line_item", "line_item_id": "m4p9z"}` and `{"action": "resume_campaign", "campaign_id": "hx7k2"}`. Outside ChatGPT the first call returns a preview; repeat it with `"confirmed": true` once they agree.
5. `x_ads_read` `{"action": "insights", "params": {"entity": "CAMPAIGN", "entity_ids": ["hx7k2"]}}`.
