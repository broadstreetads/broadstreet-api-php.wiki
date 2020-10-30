Broadstreet's PHP-based REST Client is used by the Broadstreet Wordpress plugin. The underlying REST API is used by Broadstreet customers for general data access, updates, and reporting.

All API calls take an access token as a parameter. Every network administrator has an access token, available here: [http://my.broadstreetads.com/access-token](http://my.broadstreetads.com/access-token)

The API base URL is: https://api.broadstreetads.com

And example of an API call to retrieve a list of accessible networks would be: https://api.broadstreetads.com/api/0/networks?access-token=ACCESS_TOKEN_HERE

# Networks

## List

GET /api/0/networks

## Show

GET /api/0/networks/NETWORKID

# Zones

## LIST

## List

GET /api/0/networks/NETWORKID/zones

## Show

GET /api/0/networks/NETWORKID/zones/ZONEID

# Advertisers

## List

GET /api/0/networks/NETWORKID/advertisers

## Show

GET /api/0/networks/NETWORKID/zones/ZONEID

# Campaigns

## List

GET /api/0/networks/NETWORKID/advertisers/ADVERTISERID/campaigns

# Reports

## Monthly Campaign Records as CSV

GET /networks/NETWORKID/advertisers/ADVERTISERID/campaigns/CAMPAIGN_ID/campaign_records.csv?month=9&year=2018

This endpoint takes additional query string parameters:

month: A numeric digit representing the month, such as "1" for January
year: Four digits representing the year, like "2020"


