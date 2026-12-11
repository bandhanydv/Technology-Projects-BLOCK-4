
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** Google
- **One digital platform** TikTok

## 1) Executive summary (≈150 words)
Google has made substantial progress in reducing the carbon intensity of its data-centre operations through carbon-free energy procurement, highly efficient infrastructure, and carbon reporting tools. However, rapidly growing AI workloads are increasing both electricity demand and water consumption, creating challenges that market-based carbon accounting alone can obscure.

TikTok, through its parent company ByteDance, has publicly committed to carbon-neutral operations by 2030 and is increasing renewable electricity use in data centres. However, public environmental disclosure remains significantly less detailed than that of large hyperscalers such as Google, particularly regarding emissions by scope and water use.

The single most impactful improvement for Google would be publishing more granular location-based (LB) emissions and water-use data by region and time period, enabling customers and engineers to make lower-carbon deployment decisions.

The single most impactful improvement for TikTok would be implementing carbon-aware scheduling of non-urgent analytics and data-processing workloads in lower-carbon regions and cleaner grid periods, reducing emissions without affecting user experience.

## 2) Case A — Data‑centre operator:Google
Google reports annually on Scope 1, Scope 2, and Scope 3 greenhouse-gas emissions as part of its Environmental Report and net-zero strategy.
Google achieved 64% carbon-free energy (CFE) matching across its global operations in 2023, continuing progress toward its goal of operating on 24/7 carbon-free energy by 2030.
Google states that its data centres are among the most efficient globally, with an average Power Usage Effectiveness (PUE) of 1.10 in 2023, compared with an industry average of approximately 1.58.
Google-owned and operated data centres are reported to be approximately 1.8 times more energy efficient than a typical enterprise data centre.
The company reported a 17% increase in water consumption in 2023, driven largely by growing cooling requirements associated with AI and data-centre operations.
Data-centre cooling consumed approximately 6.1 billion gallons of water in 2023.
Google replenished an estimated 1 billion gallons of water in 2023, equivalent to approximately 18% of freshwater consumption during that year.
Google introduced a water-risk framework that incorporates watershed health, future water demand, and carbon-free energy availability when selecting cooling strategies and infrastructure investments.
### 2.2 LB vs MB in practice (2–4 sentences)
Location-based (LB) emissions reflect the actual carbon intensity of the electricity grid supplying a facility. Market-based (MB) emissions adjust electricity emissions using renewable energy certificates, power-purchase agreements (PPAs), and other contractual instruments.

For engineering decisions, LB emissions are the more useful metric because they show the real-world impact of running workloads in a specific region and time period. Google Cloud's Carbon Footprint tool provides both LB and MB reporting, allowing customers to compare accounting results while also understanding the physical grid emissions associated with their cloud workloads

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
Data-centre siting creates a trade-off between latency, electricity carbon intensity, and water availability. Locating infrastructure near major population centres can improve service responsiveness, but these locations may rely on carbon-intensive grids. By contrast, regions with abundant renewable power can significantly reduce LB emissions but may increase network latency or data-transfer requirements.
Water management introduces another trade-off. Evaporative cooling systems can be highly energy efficient but consume substantial quantities of freshwater, particularly during hot weather. Air-cooled and refrigerant-based systems reduce water demand but can require more electricity under certain conditions. In addition, data centres can create peak-day water demand spikes that place stress on local water resources during periods when communities are already experiencing water scarcity. Google's reported increase to roughly 6.1 billion gallons of cooling water use in 2023 illustrates why electricity and water should be considered together when assessing sustainability impacts.

## 3) Case B — Digital platform: TikTok

### 3.1 What’s public (policies, metrics)
TikTok's parent company, ByteDance, has publicly stated a target of achieving carbon-neutral operations by 2030.

The company acknowledges that data-centre electricity consumption is responsible for the majority of its operational carbon emissions and has identified renewable-energy procurement as a primary decarbonisation strategy.

ByteDance reported that renewable ("green") electricity accounted for more than 35% of electricity consumption across its China data centres in 2024.

The company also reports using energy-efficiency improvements and large-scale liquid-cooling deployments in facilities such as the Qinhuai data centre to reduce electricity and water consumption.

Compared with hyperscale cloud providers, ByteDance publishes relatively limited public information regarding Scope 1, Scope 2, and Scope 3 emissions, location-based electricity impacts, or water-use indicators such as Water Usage Effectiveness (WUE).

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
TikTok's dominant workload is large-scale video delivery, recommendation systems, content ranking, data analytics, and increasingly AI-driven inference. User-facing video streaming must occur in real time and therefore has limited flexibility. However, many supporting workloads, including recommendation-model retraining, log analysis, indexing, analytics, and experimentation, can be executed with timing flexibility. A realistic emissions-reduction strategy would be to implement carbon-aware scheduling for these non-urgent tasks, shifting them toward regions or periods with lower location-based grid emissions. Google Cloud and other major providers have demonstrated that region selection and carbon-aware workload placement can reduce LB emissions without affecting service quality because users continue receiving content from the nearest edge infrastructure while back-end processing occurs when cleaner electricity is available.
### 3.3 Water awareness (3–5 sentences)
Public water-use reporting for TikTok and ByteDance remains limited. The company has highlighted liquid-cooling deployments that can reduce both energy and water consumption, but it does not currently publish detailed WUE metrics comparable to those produced by leading hyperscale operators [9][10][12]. Because TikTok relies heavily on large-scale data-centre infrastructure, cooling-related water demand may become increasingly important as AI and video-processing workloads expand. Future sustainability reporting should include annual water consumption, WUE values, regional water-stress assessments, and peak-day water-demand disclosures.

## 4) Two concrete recommendations (≈150–200 words total)
For Google
Google should publish region-level location-based electricity emissions and water metrics in a customer-accessible format, including WUE and peak-day water-demand capacity. Existing Carbon Footprint tools already provide LB reporting at the cloud-region level, but further transparency would help organisations optimise workload placement for both carbon and water impacts. Google should also expand carbon-aware scheduling capabilities that automatically recommend lower-carbon execution windows for flexible computing workloads.

For TikTok
TikTok should deploy carbon-aware orchestration for background analytics, machine-learning training, indexing, and large-scale reporting jobs. These workloads could be shifted toward cleaner electricity periods without affecting the user experience because content delivery remains real time. The company should also publish annual Scope 1, Scope 2 (LB and MB), Scope 3, and water-consumption metrics using widely adopted frameworks such as the GHG Protocol and GRI standards. More detailed disclosure would allow independent evaluation of progress toward its 2030 carbon-neutral operations target and help identify further opportunities for emissions reductions.
---

## References (numbered list with links)
Google. 2024 Environmental Report (2024). https://sustainability.google/reports/google-2024-environmental-report/
Google. Google 2024 Environmental Report PDF (2024). https://kstatic.googleusercontent.com/files/6bdf119f83106f7f63addadc8c4ed534d305b70405e0f10e9fede8e5f03eb7ff4abd386444ecd5c850fc5d887faf416e90adeffb22a61ea05a3a2c64abb52d28
Google. Our 2024 Environmental Report (2024). https://blog.google/company-news/outreach-and-initiatives/sustainability/2024-environmental-report/
Google Sustainability. 2025 Environmental Report Highlights (2025). https://sustainability.google/google-2025-environmental-report/
Google Cloud. Carbon Footprint (Product Overview). https://cloud.google.com/carbon-footprint
Google Cloud Documentation. View Carbon Footprint Data. https://docs.cloud.google.com/carbon-footprint/docs/view-carbon-data
Google Cloud Documentation. Carbon Footprint Reporting Methodology. https://docs.cloud.google.com/carbon-footprint/docs/methodology
Aquatech. Google: Water Stewardship and Sustainability Goals (2024). https://www.aquatechtrade.com/water-stories/water-reuse/google-water-stewardship-environmental-report-ai
ByteDance. 2024 Corporate Social Responsibility Report (China). https://gongyi.bytedance.com/report
DoNews. ByteDance 2024 CSR Report Summary (2025). https://www.donews.com/news/detail/4/5074128.html
Cnfol. ByteDance 2024 CSR Report Coverage (2025). http://hy.stock.cnfol.com/dianzixinxijishu/20250425/31272353.shtml
NE21. ByteDance Sustainability and Data-Centre Energy Initiatives (2025). https://www.ne21.com/news/show-211934.html
ByteDance Public CSR Repository. https://gongyi.bytedance.com/report
TikTok for Business Europe. Sustainability on TikTok (2025). https://issuu.com/tiktokforbusinesseu/docs/sustainability_on_tiktok
Google Cloud. Carbon Footprint Dashboard. https://cloud.google.com/carbon-footprint
Google Cloud Documentation. Market-Based and Location-Based Emissions Reporting. https://docs.cloud.google.com/carbon-footprint/docs/view-carbon-data
Google Cloud Documentation. Carbon Footprint Reporting Methodology. https://docs.cloud.google.com/carbon-footprint/docs/methodology
Google Cloud Architecture Framework. Continuously Measure and Improve Sustainability. https://docs.cloud.google.com/architecture/framework/sustainability/continuously-measure-improve
Google Cloud Blog. How Google Cloud Is Helping Companies Decarbonize Their Cloud Footprints (2023). https://cloud.google.com/blog/topics/sustainability/cop28-how-to-decarbonize-your-google-cloud-carbon-footprint
---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
