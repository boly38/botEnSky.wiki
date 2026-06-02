| Provider | Auth | Free quota | API style | Comment |
|---|---|---|---|---|
| **TinyURL** | None | Unlimited | `GET api-create.php?url=` | 👎 ads on intermediate redirect page|
| **dub.co** | Bearer token | 25 links/month | REST + SDK (TS/JS) | not tested |
| **Short.io** | API key | 1 000 links total | REST | not tested |
| **Bitly** | OAuth | 10 links/month | REST | not tested |


## Historic 2026
- Jan 26 - #153 - replace TinyURL by is.gd
- May 20 - #182 - is.gd 403 (cloudflare challenge)
- May 28 - #190 - v.gd as fallback 
- May 30 - #201 - is.gd and v.gd cloudflare challenge -> revert to TinyURL
- May 31 - #207 created - need an alternative