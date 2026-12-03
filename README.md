# Feature flag tools: open dataset

Facts about 23 feature flag tools (hosted and open source): license, hosting, free tier, pricing,
OpenFeature support, how flags are evaluated, SDKs, plan gating, plus GitHub and npm activity.

Maintained by [feature-flag.com](https://feature-flag.com/), where every tool has a profile page. Every hand-written fact is
`{ "value", "source" }` with the official page it came from; `verified` is the date it was checked.
GitHub and npm numbers as of 2026-12-03.

- `tools.json`: all tools in one file
- `tools/<slug>.json`: one file per tool

| Tool | License | Hosting | GitHub stars | Latest release | OpenFeature | Price |
|---|---|---|---|---|---|---|
| [PostHog](https://feature-flag.com/tools/posthog/) | MIT | Cloud (US or EU), Self-hosted Docker Compose (free,… | 41,323 | 2026-12-01 | Yes | 1M flag requests free per month, then from $0.0001 per request (cheaper at volume) |
| [Unleash](https://feature-flag.com/tools/unleash/) | AGPL-3.0 | Cloud, Self-hosted, Hybrid (Enterprise) | 14,355 | 2026-10-29 | Yes | Open source free (self-hosted); hosted Pay-As-You-Go $75 per seat per month |
| [Flagsmith](https://feature-flag.com/tools/flagsmith/) | BSD-3-Clause | Cloud, Private cloud, Self-hosted | 10,611 | 2026-12-01 | Yes | Free cloud plan (50,000 requests a month); Start-Up $40 per month billed yearly |
| [GrowthBook](https://feature-flag.com/tools/growthbook/) | MIT core | Cloud, Self-hosted | 8,680 | 2026-11-16 | Yes | Free (cloud Starter up to 3 users, or self-hosted); Pro $40 per seat per month |
| [Flipt](https://feature-flag.com/tools/flipt/) | Fair Core License 1.0 | Self-hosted only (Docker, binary, Homebrew,… | 4,957 | 2026-11-18 | Yes | $200 per month or $2,000 per year (Pro, up to 10 instances) |
| [Flagr](https://feature-flag.com/tools/flagr/) | Apache-2.0 | Self-hosted only (Docker image ghcr.io/openflagr/flagr) | 2,617 | 2026-11-13 | Yes | Free (Apache-2.0); no paid tier |
| [GO Feature Flag](https://feature-flag.com/tools/go-feature-flag/) | MIT | Self-hosted only: run the stateless relay proxy, or embed… | 2,154 | 2026-11-18 | Yes | Free (MIT); enterprise support on request, no published price |
| [FeatBit](https://feature-flag.com/tools/featbit/) | Open core: MIT for most of the code | Self-hosted (Docker Compose or Kubernetes with Helm),… | 2,006 | 2026-11-26 | Yes | Self-hosted: free, or Enterprise $3,999 per year; cloud: free to 1,000 MAU, then from $49… |
| [Azure App Configuration](https://feature-flag.com/tools/azure-app-configuration/) | Service is closed source | Azure managed service (stores per region, optional replicas) | 1,184 | 2026-09-24 | Yes | Free tier; Developer $0.12, Standard $1.20, Premium $9.60 per store per day (East US) |
| [flagd](https://feature-flag.com/tools/flagd/) | Apache-2.0 | Self-hosted: binaries, Docker image… | 1,034 | 2026-11-17 | Yes | Free (Apache-2.0) |
| [Vercel Flags](https://feature-flag.com/tools/vercel-flags/) | Hosted service is closed source | Vercel-hosted: flags live inside a Vercel project and… | 633 | 2026-12-01 | Yes | Hobby: capped at 10,000 flag requests per month; Pro: $0.03 per 1,000 requests |
| [Reflag (formerly Bucket)](https://feature-flag.com/tools/reflag/) | Hosted service is closed source | Cloud (SaaS); EU-only data residency on request, on every… | 26 | 2026-12-02 | Yes | Free to 1,000 MTUs; Pro $125 per month ($100 billed annually) for 10,000 MTUs |
| [AWS AppConfig](https://feature-flag.com/tools/aws-appconfig/) | Closed source | AWS managed service (listed under AWS Systems Manager… | — | — | Yes | $0.0000002 per configuration request + $0.0008 per configuration received |
| [ConfigCat](https://feature-flag.com/tools/configcat/) | Closed source | Cloud (SaaS), Dedicated private cloud, On-premise | — | — | Yes | $110 per month (Pro, billed monthly); unlimited seats on all plans |
| [Datadog Feature Flags](https://feature-flag.com/tools/datadog-feature-flags/) | Closed source | Cloud (SaaS) in US-, EU- and APAC-hosted Datadog accounts;… | — | — | Yes | Free under 1M monthly configuration requests; then $55 per 1M (annual), $89 (monthly),… |
| [DevCycle](https://feature-flag.com/tools/devcycle/) | Closed source | Cloud (SaaS on Cloudflare Workers and CDN), Self-hostable… | — | — | Yes | $500 per month billed annually (Business, 100,000 client-side MAU) plus metered config… |
| [Eppo (Datadog Experiments)](https://feature-flag.com/tools/eppo/) | Closed source | Cloud (SaaS), with experiment analysis run in your own… | — | — | Yes | No Eppo price page; Datadog lists Experiments from $450 per launched experiment per… |
| [Firebase Remote Config](https://feature-flag.com/tools/firebase-remote-config/) | Closed source | Google-managed service (Firebase) | — | — | Yes | 100,000 fetches per day free; on Blaze $0.000006 per fetch up to 10M a day, $0.000001… |
| [LaunchDarkly](https://feature-flag.com/tools/launchdarkly/) | Closed source | Cloud (SaaS), EU instance in Frankfurt (Enterprise plans),… | — | — | Yes | $10 per service connection after 5 free, plus $8.33 per 1,000 client-side MAU after 1,000… |
| [Optimizely Feature Experimentation](https://feature-flag.com/tools/optimizely/) | Closed source | Cloud (SaaS), Optional self-hosted Optimizely Agent… | — | — | Yes | Quote-based (individually packaged), metered by MAUs or impressions; free Rollouts plan… |
| [Split (Harness FME)](https://feature-flag.com/tools/split/) | Closed source | Cloud (SaaS), Optional self-hosted Split Proxy, Split… | — | — | Yes | Harness Free plan (1,000 units a month, up to 25 users); paid usage in Harness units per… |
| [Statsig](https://feature-flag.com/tools/statsig/) | Closed source | Cloud (SaaS; EU hosting on Enterprise), Warehouse Native on… | — | — | Yes | Flag checks free and unlimited; Pro $150 per month (5M events, then $0.05 per 1,000) |
| [Tggl](https://feature-flag.com/tools/tggl/) | Closed source | Cloud (SaaS, data stored in the EU on AWS), Self-hosted… | — | — | Yes | €18 per month (Standard, remote evaluation only); €89 (Pro, local evaluation and proxy);… |

Pricing changes often: see each tool's `priceSummary` source and the
[pricing comparison](https://feature-flag.com/pricing/) for worked examples. How tools are compared:
[methodology](https://feature-flag.com/methodology/). Found an error? [Report a correction](https://feature-flag.com/about/#corrections) or open an issue.

## License

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "feature-flag.com" with a link to
https://feature-flag.com/.
