This page is a study of free hosting solution for nodeJs Application

( new version of [historical one](https://github.com/boly38/botEnTrain/wiki/Free-nodeJs-app-hosting) / quoted in [#142](https://github.com/boly38/botEnSky/issues/142) )

not retained : 
- `Cyclic.sh` has been stopped ([blog post](https://www.cyclic.sh/posts/cyclic-is-shutting-down/))
- [fly.io](http://fly.io/) free allowance is now in [discontinued-plans](https://fly.io/docs/about/pricing/#discontinued-plans) a deprecated section :'(
- [glitch](https://glitch.com/) is dead
- [railway.com](https://railway.com/pricing) seems no more free / free only 30 days

## other ?
- [vercel.com](https://vercel.com/pricing) / to re-check ([last study](https://github.com/boly38/botEnTrain/wiki/Free-nodeJs-app-hosting) - node app was not supported)
- Koyeb (Free Instance) — Instance gratuite (512 MB, 0.1 vCPU), auto-deploy depuis Git, mais les services free peuvent “dormir” (réveil/cold start). Bon pour staging, micro-APIs. [Koyeb](https://www.koyeb.com/docs/faqs/pricing) [Koyeb Community](https://community.koyeb.com/t/web-service-keeps-being-unreachable-on-free-tier/3545)
- Google Cloud Run (Always Free) — Déploie un container (Node) depuis GitHub via Cloud Build, quotas gratuits mensuels (CPU/RAM) qui suffisent à de petits services. Plus “cloud”, mais reste simple. [prices](https://cloud.google.com/free/docs/free-cloud-features?hl=fr#free-tier-usage-limits)



## render.com
- https://render.com/
- was used by botEnTrain, currently used by [botEnSky](https://github.com/boly38/botEnSky)

Pro
- works well, good UI

Con
- sleep/down time
- plantNet API is filtering this origin ([#135](https://github.com/boly38/botEnSky/issues/135)) 