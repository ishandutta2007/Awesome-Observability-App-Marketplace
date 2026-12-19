# Awesome-Observability-App-Marketplace

# Top Observability App Marketplace Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Plugin Catalogs, Commercial Extensions & Self-Hosted Integration Frameworks*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Observability App Marketplaces**. These platforms let you discover, trial, and purchase integrations—data sources, dashboards, alerts, and apps—that extend observability tools to cover your stack, while giving developers a commercial path to fund ongoing plugin maintenance.

**Examples** include Dynatrace Hub, Datadog Marketplace, New Relic Instant Observability, Grafana Marketplace, Splunkbase, ServiceNow Store, Atlassian Marketplace, Salesforce AppExchange, AWS Marketplace, Cloudflare Apps, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the framework and catalog layers**, though the marketplaces themselves are commercial distribution channels. **Grafana's plugin catalog** is the most open—**300+ plugins** built by Grafana Labs, partners, and the community, with the Marketplace adding a commercial path while **community and open-source plugins remain a core part** and developers can continue publishing free plugins . **New Relic's Instant Observability catalog is open source**—you can edit an existing quickstart or contribute a new one on GitHub . The gap versus SaaS is **curated commercial support guarantees**—Grafana Marketplace partners must remediate critical vulnerabilities within 7 days , and Atlassian requires annual CREST-accredited penetration testing for cloud apps .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Grafana Marketplace](https://grafana.com/plugins)**  
  **GA October 2026**—extends the existing plugin catalog with a commercial path for partners to sell and distribute plugins . **Catalog**: **300+ plugins** built by Grafana Labs, partners, and the community . **Marketplace**: **30+ partner-backed plugins** for high-demand data sources and apps—network and security (Cisco Meraki, Rubrik, Zscaler, Akamai), storage and virtualization (NetApp ONTAP, Dell PowerScale, VMware vSphere, Proxmox VE), productivity (SharePoint, Citrix Cloud, Tableau, Zoom), cost and compute (Kubecost, Nutanix), industrial (Helin Connect Data Hub) . **Guarantees**: every listing reviewed by Grafana Labs; plugins must be cryptographically signed and must encrypt sensitive data; partners contractually obligated to remediate critical vulnerabilities within **7 days** and high-severity within **30 days** . **Trial**: **14-day free trial** for any Grafana Cloud user . **Community plugins remain free**—the Marketplace adds a path for developers who want to sell, not a replacement . **Support**: comes directly from the partner; Grafana Labs handles billing . **Best for**: teams wanting to extend Grafana with free or commercial data sources and apps backed by ongoing support.

- **[Dynatrace Hub](https://www.dynatrace.com/hub/)**  
  **Single entry point for discovering and activating monitoring across your stack** . **700+ ready-made apps and integrations** (and **900+ advanced integrations** per Dynatrace's open ecosystem page). **Discover**: explore technologies supported by OneAgent plus open standards like OpenTelemetry, FluentD, and Prometheus. **Learn**: detail pages with documentation links, similar technologies, customer stories, and "Try in Playground" for many apps. **Activate**: one-click install or setup from your Dynatrace environment; guided onboarding journeys for Kubernetes and log ingestion. **Governance**: IAM user policies restrict installation by default—users without permissions can "Request install" with business justification. **Workflows Connectors**: install from Dynatrace Hub to use actions in workflow tasks—AWS, GitHub, GitLab, Jenkins, Jira, Kubernetes, Microsoft 365, Azure, Entra ID, Teams, PagerDuty, Ansible, ServiceNow, Slack, Snowflake . **Best for**: Dynatrace customers wanting a single entry point to discover, learn, and activate monitoring across their stack.

- **[Datadog Marketplace](https://www.datadoghq.com/)**  
  **700+ pre-built integrations**—the largest published catalog among observability platforms, particularly across cloud services and developer tooling. **Marketplace model**: third-party integrations built and maintained by partners (e.g., LogicInsight and RapDev for Nutanix AHV monitoring) . **Strength**: breadth and speed of new feature releases; accessible for developer self-service. **Pricing caveat**: each module independently priced—cost can scale aggressively with high-cardinality data. **Best for**: cloud-native engineering teams wanting the broadest integration coverage with OpenTelemetry support.

- **[New Relic Instant Observability](https://newrelic.com/instant-observability)**  
  **799 quickstarts**—packaged sets of instructions and building blocks (dashboards and alerts) for specific technologies . **Catalog is open source**: edit an existing quickstart or contribute a new one on GitHub . **Guided install**: discovers applications, infrastructure, and log sources running in your environment, recommends what to instrument, and automates setup . **Content varies**: some quickstarts include dashboards and alerts, others only one—NGINX quickstart includes one dashboard and no alerts . **Pitfall warning**: verify ingestion with NRQL before assuming alerts are configured; prebuilt dashboards are a starting point, not finished . **Best for**: New Relic customers wanting same-day instrumentation with prebuilt dashboards and alerts.

- **[Splunkbase](https://splunkbase.splunk.com/)**  
  **2,000+ apps, add-ons, and tools** from Splunk, partners, and the community. **App vs. add-on**: apps analyze and display knowledge around a data source (dashboards, searches, auth management); add-ons provide data gathering, normalization, and enrichment (inputs, parsing, lookups). **Examples**: Splunk App for Microsoft Exchange, Splunk App for AWS, Splunk DB Connect, Splunk Add-on for Checkpoint OPSEC LEA, Splunk Add-on for Box. **Support**: Splunk does **not** support all apps—support options vary by listing. **Splunk Add-on for AWS** has crossed **one million downloads**. **AI-era**: newer listings include Splunk MCP Server and Splunk AI Toolkit. **SOCRadar apps**: five apps on Splunkbase including Incidents MSSP (multi-company incidents with per-company dashboards and status sync) and Vulnerability (ASM and mobile app findings with alarm closure from Splunk) . **Best for**: Splunk customers wanting pre-built integrations, dashboards, and AI-ready tools—accepting varying support levels.

- **[Atlassian Marketplace](https://marketplace.atlassian.com/)**  
  **8,000+ apps** built by **137 tiered marketplace partners** (Platinum 23, Gold 40, Silver 74). **Marketplace revenue**: **~19% CAGR since 2021**, averaging roughly **6% of total Atlassian revenue**. **Multi-app compatibility GA (April 2026)**: a single app can be used across **both Jira and Confluence**—install once, use everywhere . **Listing attributes**: **Requires** (primary app the plugin installs into) and **Works With** (additional apps for cross-app functionality) . **Connection**: admins configure a connection to the Works With app from the Connected apps tab in Atlassian Administration—not connected by default . **Pricing**: seat pricing tied to the required installation context; connecting to other Atlassian apps comes at **no additional cost** . **20+ multi-compatible apps live** with more added daily; 30-day free trials . **Security**: Atlassian requires **CREST-accredited penetration testing annually by October** for cloud apps. **Best for**: teams wanting extensions that bridge Jira and Confluence with a mature commercial ecosystem.

- **[ServiceNow Store](https://store.servicenow.com/)**  
  **Certified apps** to enhance the ServiceNow platform. **App types**: **Standalone apps** (purchased and installed independently—third-party and many ServiceNow apps) and **In-product apps** (included as part of a product bundle). **Tags**: **Free** (green, usable in production and non-production), **Paid** (blue, requires contract for production; trials sometimes available on non-production), **Product** (yellow, product suite page), **In Product** (black, single app page). **Terms and conditions**: as of December 2025, accept standard terms once—then instantly install all free apps and in-contract paid apps; custom terms still require visiting the Store page. **Production vs. non-production**: all free apps installable; paid apps only if included in contract (red **Not Licensed** tag otherwise). **Security**: ServiceNow requires partners to submit **NowScan automated scan output**; external penetration test evidence accelerates approval for sensitive enterprise data. **Naitiv insurance apps**: Naitiv Insurance Core and Personal Lines Customer Onboarding are store-certified applications that install directly on existing Financial Service Operations instances . **Best for**: ServiceNow customers wanting certified extensions with clear licensing and installation governance.

- **[Salesforce AppExchange](https://appexchange.salesforce.com/)**  
  **Mandatory security review** for every managed package—**6–9 weeks**, **$999 per attempt** for paid apps, roughly **half of first-time submissions fail**. **DAST required**: since Salesforce retired Chimera in June 2025, partners must run their own DAST scan using **OWASP ZAP, Burp Suite, or Qualys** and submit the report. **Periodic re-reviews**: triggered by new vulnerability patterns or significant updates introducing new objects, callouts, or data access patterns. **Connected Apps (CAs) and External Client Apps (ECAs)**: new integrations must use ECAs instead of Connected Apps; CAs and ECAs should be packaged for distribution . **Security practices**: apps must not rely on device flow, implicit grant flow, or username/password flow (retiring Winter '27); apply least privilege when using scopes; avoid mixed-use callback URLs . **Best for**: ISVs distributing B2B SaaS on Salesforce—accepting the security review gate and per-attempt fees.

- **[AWS Marketplace](https://aws.amazon.com/marketplace)**  
  Cloud marketplace with observability and infrastructure software listings. **Take rate**: roughly **3% falling to 0.5%** on professional-services listings. **Trial terms vary**: Datadog and Databricks offer 14-day trials; CrowdStrike 15 days; Alteryx and Confluent 30 days . **Open-source status varies**: check the licence entry for the specific tool—a free plan does not mean its code is public . **Grafana Cloud Application Observability** listed with a free plan, scored 7.3/10 . **Best for**: AWS customers wanting software billed through their AWS account.

- **[Cloudflare Apps](https://www.cloudflare.com/apps/)**  
  Extensions for Cloudflare's edge platform. **Best for**: Cloudflare customers wanting edge integrations. **Cloudflare Wiz partnership**: integration of Cloudflare's AI Security for Apps into Wiz Security Graph—no custom workflows or additional agents to deploy .

## Open-Source GitHub Projects

- **[Grafana (open source plugin catalog)](https://github.com/grafana/grafana)**  
  **Open-source visualization platform** with a plugin catalog—data sources, panels, and apps . **300+ plugins** built by Grafana Labs, partners, and the community—**community and open-source plugins remain a core part** of the ecosystem . **Plugin catalog** allows browsing and managing plugins from within Grafana; admins can install/uninstall/update depending on role. **Marketplace addition**: commercial plugins now available alongside free ones—developers who prefer to publish at no cost are unaffected . **Best for**: teams wanting to extend Grafana with free data sources, panels, or apps—with a commercial path available if needed.

- **[New Relic Instant Observability (open source catalog)](https://github.com/newrelic/instant-observability)**  
  **Open-source catalog of quickstarts**—edit an existing quickstart or contribute a new one on GitHub . **799 quickstarts** covering AWS, Azure, GCP, Kubernetes, infrastructure, logging, security, and Prometheus . **Guided install** discovers what's running and automates setup . **Best for**: teams wanting to contribute or customize New Relic quickstarts without waiting for vendor updates.

- **[OpenTelemetry Collector Contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib)**  
  **100+ open-source receivers** for collecting telemetry from databases, cloud services, and infrastructure—the raw material that many marketplace integrations wrap. **Databases**: Oracle DB (alpha), Microsoft SQL Server (beta), PostgreSQL (beta), MongoDB (beta), Redis (beta), Memcached (beta), CouchDB (beta), Elasticsearch (beta). **Cloud**: AWS (Container Insights, ECS, Kinesis, Lambda, S3), Azure (Event Hub, Monitor, Blob), Google (Pub/Sub, Cloud Spanner). **Infrastructure**: Apache Web Server, HAProxy, Kafka, RabbitMQ, NTP, SSH Check, Windows Performance Counters. **Maintenance caveat**: components marked ⚠️ are **unmaintained**—no active codeowners; may not receive updates or bug fixes. **Best for**: teams building custom observability pipelines wanting open-source receivers with no vendor lock-in.

### Additional Strong Open-Source Options

- **Fluent Bit / Fluentd** — Open-source log processors and forwarders with plugin ecosystems; Fluent Bit is CNCF-graduated with ~100 plugins. **Best for**: log collection and forwarding as part of an observability pipeline.
- **Prometheus** — CNCF-graduated metrics collection and alerting toolkit; pairs with OpenTelemetry Collector and Grafana for metrics pipelines. **Best for**: metrics collection as part of an observability stack.

**Frameworks for building custom systems**: For **extending Grafana with free or commercial plugins**, the **Grafana plugin catalog** offers 300+ options with the Marketplace adding a commercial path . For **contributing or customizing New Relic quickstarts**, the **Instant Observability catalog** is open source on GitHub . For **collecting telemetry from databases and cloud services**, **OpenTelemetry Collector receivers** provide 100+ open-source options—accepting that some are alpha or unmaintained. **No open-source project matches Datadog's 700+ pre-built integrations** or **Atlassian's 8,000+ apps**—those are ecosystem effects built over decades.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Marketplaces vs. catalogs vs. frameworks are distinct**: Grafana Marketplace, Datadog Marketplace, and Atlassian Marketplace are **commercial distribution channels**—they handle billing, listing review, and support guarantees . New Relic Instant Observability and Splunkbase are **curated catalogs**—they list integrations with varying support levels . OpenTelemetry Collector receivers are **open-source frameworks**—they provide collection components but not marketplace discovery. These solve different problems.
- **Grafana Marketplace guarantees are contractual**: Partners must remediate critical vulnerabilities within **7 days** and high-severity within **30 days**; plugins must be cryptographically signed and encrypt sensitive data . Community plugins remain free—Marketplace adds a commercial path, not a replacement .
- **Atlassian multi-app compatibility requires explicit connection**: Apps with "Works With" are not connected by default—admins must configure the connection from the Connected apps tab . Seat pricing is tied to the required installation context; connecting to additional Atlassian apps comes at no additional cost .
- **Salesforce AppExchange has a mandatory security review gate**: **6–9 weeks**, **$999 per attempt** for paid apps, roughly **half of first-time submissions fail**. New integrations must use ECAs instead of Connected Apps; device flow, implicit grant flow, and username/password flow are prohibited .
- **New Relic quickstarts vary in content**: Some include dashboards and alerts, others only one—NGINX quickstart includes one dashboard and no alerts . Verify what each quickstart ships with before assuming alerting is configured.
- **OpenTelemetry Collector receivers have maintenance gaps**: Components marked ⚠️ are **unmaintained**—no active codeowners; may not receive updates or bug fixes. Verify maintenance status before relying on a receiver for production telemetry.

---

**Made for platform engineers, observability architects, and developers evaluating integration marketplaces and extension catalogs.**  
Let's make marketplace choices more open, support-aware, and honestly scoped.
