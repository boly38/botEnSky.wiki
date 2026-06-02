| Provider | Auth | Free quota | API style | Comment |
|---|---|---|---|---|
| **TinyURL** | None | Unlimited | `GET api-create.php?url=` | 👎 ads on intermediate redirect page|
| **is.gd / v.gd** | None | large free quota| `GET create.php?url=` [example](https://github.com/boly38/botEnSky/blob/main/tests/manual/isgd_raw_api.js) | 🚫 protected by cloudflare / ⁉️ no response to contact (May28)|
| **dub.co** | Bearer token | [25 links/month](https://dub.co/pricing/links) | REST + SDK (TS/JS) | not tested / may be one of a provider "list"|
| **Short.io** | API key | [1 000 links total](https://short.io/fr/pricing/?currency=EUR) | REST | not tested / ➖ fixed quota limit|
| **Bitly** | OAuth | [5 links/month](https://bitly.com/pages/fr/tarifs) | REST | not tested / may be one of a provider "list" |


## Historic 2026
- Jan 26 - [#153](https://github.com/boly38/botEnSky/issues/153) - replace TinyURL by is.gd
- May 20 - [#182](https://github.com/boly38/botEnSky/issues/182) - is.gd 403 => 🚫 protected by cloudflare
- May 28 - [PR#190](https://github.com/boly38/botEnSky/pull/190) - v.gd as fallback 
- May 30 - [#201](https://github.com/boly38/botEnSky/issues/201) - is.gd and v.gd => 🚫 both protected by cloudflare => revert to TinyURL
- May 31 - [#207](https://github.com/boly38/botEnSky/issues/207) created - need an alternative