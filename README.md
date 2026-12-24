# Feature flag tools: open dataset

Facts about 23 feature flag tools (hosted and open source): license, hosting, free tier, pricing,
OpenFeature support, how flags are evaluated, SDKs, plan gating, plus GitHub and npm activity.

Maintained by [feature-flag.com](https://feature-flag.com/), where every tool has a profile page. Every hand-written fact is
`{ "value", "source" }` with the official page it came from; `verified` is the date it was checked.
GitHub and npm numbers as of 2026-12-24.

- `tools.json`: all tools in one file
- `tools/<slug>.json`: one file per tool

| Tool | License | Hosting | GitHub stars | Latest release | OpenFeature | Price |
|---|---|---|---|---|---|---|
| [PostHog](https://feature-flag.com/tools/posthog/) | MIT | Cloud (US or EU), Self-hosted Docker Compose (free,… | 41,752 | — | Yes | 1M flag requests free per month, then from $0.0001 per request (cheaper at volume) |
| [Unleash](https://feature-flag.com/tools/unleash/) | AGPL-3.0 | Cloud, Self-hosted, Hybrid (Enterprise) | 14,406 | 2026-12-10 | Yes | Open source free (self-hosted); hosted Pay-As-You-Go $75 per seat per month |
| [Flagsmith](https://feature-flag.com/tools/flagsmith/) | BSD-3-Clause | Cloud, Private cloud, Self-hosted | 10,565 | 2026-12-24 | Yes | Free cloud plan (50,000 requests a month); Start-Up $40 per month billed yearly |
| [GrowthBook](https://feature-flag.com/tools/growthbook/) | MIT core | Cloud, Self-hosted | 8,743 | 2026-12-16 | Yes | Free (cloud Starter up to 3 users, or self-hosted); Pro $40 per seat per month |
| [Flipt](https://feature-flag.com/tools/flipt/) | Fair Core License 1.0 | Self-hosted only (Docker, binary, Homebrew,… | 4,971 | 2026-12-14 | Yes | $200 per month or $2,000 per year (Pro, up to 10 instances) |
| [Flagr](https://feature-flag.com/tools/flagr/) | Apache-2.0 | Self-hosted only (Docker image ghcr.io/openflagr/flagr) | 2,621 | 2026-12-20 | No | Free (Apache-2.0); no paid tier |
| [GO Feature Flag](https://feature-flag.com/tools/go-feature-flag/) | MIT | Self-hosted only: run the stateless relay proxy, or embed… | 2,173 | 2026-12-22 | Yes | Free (MIT); enterprise support on request, no published price |
| [FeatBit](https://feature-flag.com/tools/featbit/) | Open core: MIT for most of the code | Self-hosted (Docker Compose or Kubernetes with Helm),… | 2,014 | 2026-12-22 | Yes | Self-hosted: free, or Enterprise $3,999 per year; cloud: free to 1,000 MAU, then from $49… |
| [Azure App Configuration](https://feature-flag.com/tools/azure-app-configuration/) | Service is closed source | Azure managed service (stores per region, optional replicas) | 1,187 | 2026-09-24 | Not vendor-supported | Free tier; Developer $0.12, Standard $1.20, Premium $9.60 per store per day (East US) |
| [flagd](https://feature-flag.com/tools/flagd/) | Apache-2.0 | Self-hosted: binaries, Docker image… | 1,041 | 2026-11-17 | Yes | Free (Apache-2.0) |
| [Vercel Flags](https://feature-flag.com/tools/vercel-flags/) | Hosted service is closed source | Vercel-hosted: flags live inside a Vercel project and… | 633 | 2026-12-17 | Yes | Hobby: capped at 10,000 flag requests per month; Pro: $0.03 per 1,000 requests |
| [Reflag (formerly Bucket)](https://feature-flag.com/tools/reflag/) | Hosted service is closed source | Cloud (SaaS); EU-only data residency on request, on every… | 26 | 2026-12-14 | Yes | Free to 1,000 MTUs; Pro $125 per month ($100 billed annually) for 10,000 MTUs |
| [AWS AppConfig](https://feature-flag.com/tools/aws-appconfig/) | Closed source | AWS managed service (listed under AWS Systems Manager… | — | — | No | $0.0000002 per configuration request + $0.0008 per configuration received |
| [ConfigCat](https://feature-flag.com/tools/configcat/) | Closed source | Cloud (SaaS), Dedicated private cloud, On-premise | — | — | Yes | $120 per month (Pro, billed monthly; $110 billed annually); unlimited seats on all plans |
| [Datadog Feature Flags](https://feature-flag.com/tools/datadog-feature-flags/) | Closed source | Cloud (SaaS) in US-, EU- and APAC-hosted Datadog accounts;… | — | — | Yes | Free under 1M monthly configuration requests; then $55 per 1M (annual), $89 (monthly),… |
| [DevCycle](https://feature-flag.com/tools/devcycle/) | Closed source | Cloud (SaaS on Cloudflare Workers and CDN), Self-hostable… | — | — | Yes | $500 per month billed annually (Business, 100,000 client-side MAU) plus metered config… |
| [Eppo (Datadog Experiments)](https://feature-flag.com/tools/eppo/) | Closed source | Cloud (SaaS), with experiment analysis run in your own… | — | — | No | No Eppo price page; Datadog lists Experiments from $450 per launched experiment per… |
| [Firebase Remote Config](https://feature-flag.com/tools/firebase-remote-config/) | Closed source | Google-managed service (Firebase) | — | — | Not vendor-supported | 100,000 fetches per day free; on Blaze $0.000006 per fetch up to 10M a day, $0.000001… |
| [LaunchDarkly](https://feature-flag.com/tools/launchdarkly/) | Closed source | Cloud (SaaS), EU instance in Frankfurt (Enterprise plans),… | — | — | Yes | $10 per service connection after 5 free, plus $8.33 per 1,000 client-side MAU after 1,000… |
| [Optimizely Feature Experimentation](https://feature-flag.com/tools/optimizely/) | Closed source | Cloud (SaaS), Optional self-hosted Optimizely Agent… | — | — | Not vendor-supported | Quote-based (personalized quote), metered by MAUs or impressions; free Rollouts plan… |
| [Split (Harness FME)](https://feature-flag.com/tools/split/) | Closed source | Cloud (SaaS), Optional self-hosted Split Proxy, Split… | — | — | Yes | Harness Free plan (1,000 units a month, up to 25 users); paid usage in Harness units per… |
| [Statsig](https://feature-flag.com/tools/statsig/) | Closed source | Cloud (SaaS; EU hosting on Enterprise), Warehouse Native on… | — | — | Not vendor-supported | Flag checks free and unlimited; Pro $150 per month (5M events, then $0.05 per 1,000) |
| [Tggl](https://feature-flag.com/tools/tggl/) | Closed source | Cloud (SaaS, data stored in the EU on AWS), Self-hosted… | — | — | Yes | €18 per month (Standard, remote evaluation only); €89 (Pro, local evaluation and proxy);… |

Pricing changes often: see each tool's `priceSummary` source and the
[pricing comparison](https://feature-flag.com/pricing/) for worked examples. How tools are compared:
[methodology](https://feature-flag.com/methodology/). Found an error? [Report a correction](https://feature-flag.com/about/#corrections) or open an issue.

## License

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "feature-flag.com" with a link to
https://feature-flag.com/.
