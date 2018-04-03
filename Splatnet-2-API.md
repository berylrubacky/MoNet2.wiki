## About
The Splatnet 2 API is a Nintendo Hosted API that is accessed normally by requesting a game web token in the Nintendo Account API. Requests to this API require a cookie, which is passed through the header "Cookie", in the format "iksm_token={cookie}".

## Endpoints
* [Home (/)](https://github.com/msruback/MoNet2/wiki/Home-Endpoint)
* Nickname and Icon (/nickname_and_icon)
* [ Timeline (/api/timeline) ](https://github.com/msruback/MoNet2/wiki/Timeline-Endpoint)
* [ Results (/api/results) ](https://github.com/msruback/MoNet2/wiki/Results-Endpoint)  
  * [ Specific Result (/api/results/{id})](https://github.com/msruback/MoNet2/wiki/Specific-Result-Endpoint)
* Records (/api/records)
  *  Solo Campaign Records (/api/records/hero)
* Map Schedule (/api/schedules)
* Salmon Run Schedule (/api/coop_schedules)
* Splatfests
  * Current Splatfest (/api/festivals/active)
  * Past Splatfests (/api/festivals/pasts)
  * Specific Splatfest
    * Votes (/api/festivals/{id}/votes)
    * Rankings (/api/festivals/{id}/rankings)
* Annie's Shop
  * Merchandise (/api/onlineshop/merchandises)
  * Order (/api/onlineshop/order/{id})
* Share
  * Profile (/api/share/profile)
  * Summary (/api/share/summary)
  * Battle (/api/share/results/{id})
  * Challenge (/api/share/challenges/{id})