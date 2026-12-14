### Hi, I'm Lucas

**Data & BI Analyst | Data Engineer** · SQL · Python · Power BI · Azure · Microsoft Fabric 

I work where operations meet data: ERP systems, legacy databases and spreadsheets that nobody wants to reconcile by hand.
I turn that into automated pipelines and dashboards people actually use. 3+ years at **Toyota**, **Bosch** and **AC Metais**, working daily in English with teams in Japan, Thailand and the United States.

📍 EU citizen (no visa required), **based in Lisbon from 31 January 2027** · [Download CV (PDF)](https://github.com/lucasnunesf/CV/raw/main/Lucas_Fernandes_Nunes_CV.pdf)

---

### 🛠️ Stack

![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI%20%2B%20DAX-F2C811?style=flat&logo=powerbi&logoColor=black)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-117865?style=flat)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat&logo=postgresql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![SAP](https://img.shields.io/badge/SAP%20ERP-0FAAFF?style=flat&logo=sap&logoColor=white)
![VBA](https://img.shields.io/badge/VBA-867DB1?style=flat)

---

### 📈 Impact so far

- **5 h 10 min → 8 min 38 s per order (up to 97% faster)**: automated PR/PO creation in SAP ERP with Python + VBA at **Toyota do Brasil**, **1st place in the Toyota Business Practices (TBP) final presentation** to the board (December 2026)
- **163 supplier files → 1 dashboard**: cost reduction tracking that replaced days of monthly manual work with one refresh
- **30 spreadsheets → 1 Power BI view**: replaced a 30-spreadsheet reporting routine with a single report
- **Weekly executive dashboards** for Engineering Change (ECI) tracking, fed by Python + SQL extractions from the legacy SIQ system
- **ERP migration (TOIOS → SAP)**: standardized databases and data workflows across the TLAC region (Brazil and Argentina)
- **Azure data platform at AC Metais**: delivered the Power BI reporting layer on top of the gold models in Microsoft Fabric and supported the data integration into ADLS Gen2
- **−60% sheet metal lookup time, −15% scrap**: Power BI dashboards integrated with the Kiron ERP at **AC Metais**
- **≈60% fewer inventory losses and rework** at **Bosch**: contributed to a QR-code based prototype inventory solution, plus Python scripts parsing emails into Power BI for real-time stock visibility

### 🚀 Projects

Every project is based on a real case and runs on synthetic data.

**Data engineering**

| Project | What it does | Tech stack |
|---|---|---|
| [industrial-data-platform](https://github.com/lucasnunesf/industrial-data-platform) | End-to-end rebuild of the Azure + Microsoft Fabric data platform I worked on at AC Metais: plant simulator and PostgreSQL ERP → incremental ingestion to ADLS Gen2 (bronze) → cleaning in Microsoft Fabric (silver) → dbt star schema (gold) → three-page Power BI report on bottlenecks, on-time delivery and order margin | Azure · Microsoft Fabric · dbt · SQL · Python · Power BI · DAX |

**BI & Analytics**

| Project | What it shows | Tech stack |
|---|---|---|
| [pipeline-cost-reduction-powerbi](https://github.com/lucasnunesf/pipeline-cost-reduction-powerbi) | Cost reduction ideas from 150 supplier Excel files joined into one table and a Power BI dashboard: 29% of the target implemented, and the gap still to find | Excel · Python · SQL · Power BI |
| [pipeline-eng-change-powerbi](https://github.com/lucasnunesf/pipeline-eng-change-powerbi) | Two Power BI dashboards for engineering changes: which are late and which team is holding them up. The weekly report went from ~20 min by hand to one command | Excel · Python · SQL · Power BI |
| [production-planning-dashboard](https://github.com/lucasnunesf/production-planning-dashboard) | Capacity vs load by work center: the shop runs at 76%, but welding is the bottleneck, over 100% in 7 weeks and up to 138% | Power BI · DAX · Power Query · Excel |
| [sheet-metal-intake-dashboard](https://github.com/lucasnunesf/sheet-metal-intake-dashboard) | Supplier scorecard for sheet metal receiving: the cheapest mill is 10–12% cheaper but on time only 64% of the time, vs 95% for the best service center | Power BI · DAX · Power Query · Excel |
| [laser-remnant-inventory](https://github.com/lucasnunesf/laser-remnant-inventory) | Laser cutting offcuts: stock, aging and reuse vs scrap. With a control process, reuse goes from 20.5% to 74.1% | Power BI · DAX · Power Query · Excel |

**Process automation**

| Project | What it does | Tech stack |
|---|---|---|
| [prototype-inventory-sql](https://github.com/lucasnunesf/prototype-inventory-sql) | QR code part tracking: form answers exported to Excel, loaded into SQL with Python and ready for Power BI. Shows where every part is and which parts are outside the site | Excel · Python · SQL · Power BI |
| [sap-automation](https://github.com/lucasnunesf/sap-automation) | Creates requisitions and POs in SAP from 5 supplier formats: up to 97% faster, 5 h 10 min → 8 min 38 s per order (1st place, Toyota TBP 2026) | Python · VBA · SAP GUI · Excel |

**Embedded**

| Project | What it does | Tech stack |
|---|---|---|
| [robot-sumo-competition](https://github.com/lucasnunesf/robot-sumo-competition) | Sumo robot firmware with a state machine and a match simulator that found a rule losing wins: 97% of simulated matches won instead of 72% (simulator results, not a real competition) | C++17 · Arduino · ESP32 |

### 📊 Case studies

Full write-ups (problem, approach and results; all data anonymized or synthetic):

- [**Industrial Data Platform**](https://lucasnunesf.notion.site/Industrial-Data-Platform-415917c89c1781d5803ff41dbe762350): the end-to-end Azure + Microsoft Fabric lakehouse, from the ERP to the Power BI dashboard
- [**Automating the purchasing cycle in SAP**](https://lucasnunesf.notion.site/Automating-the-purchasing-cycle-in-SAP-a73917c89c1783d49fb301b2a65ab928): requisitions and purchase orders created automatically, cutting time per order by up to 97%
- [**Automotive Cost Reduction Tracking**](https://lucasnunesf.notion.site/Automotive-Cost-Reduction-Tracking-3de917c89c1780c38feccacc9238ab6e): 163 supplier files brought into one Power BI dashboard, showing the gap to the fiscal year target mid-year
- [**Power BI – Engineering Change Tracking**](https://lucasnunesf.notion.site/Power-BI-Engineering-Change-Tracking-3e5917c89c1780978911c01acd0b21b3): two dashboards for change requests, with field parameters switching six approval stages on one page
- [**Production planning: capacity vs load**](https://github.com/lucasnunesf/production-planning-dashboard): load vs capacity by work center and week, with the welding bottleneck the shop total hides
- [**Sheet metal intake: supplier performance**](https://github.com/lucasnunesf/sheet-metal-intake-dashboard): price next to on-time, fill rate and quality for each sheet metal supplier
- [**Laser remnant inventory**](https://github.com/lucasnunesf/laser-remnant-inventory): laser offcuts from cut to reuse or scrap, before and after a control process
- [**Tracking prototype parts with QR codes**](https://lucasnunesf.notion.site/Tracking-prototype-parts-with-QR-codes-81a917c89c17830b82b38101d66af8e3): the QR code → form → spreadsheet process introduced at Bosch, which cut inventory losses and rework by about 60%

→ [Full portfolio](https://lucasnunesf.notion.site/Lucas-Nunes-Data-BI-Analyst-3de917c89c178092885cf639b619767b)

### 🎓 Education & training

- **MSc in Information Management**, NOVA IMS, Universidade NOVA de Lisboa (2027–2028, expected): applying for the 2027/28 intake, taking single courses from February 2027
- **Bachelor's Degree in Engineering**, FACENS (2022–2026) · **Technical Degree in Business Intelligence and Administration**, ETEC (2020–2022)
- **Microsoft Fabric Analytics Engineer (DP-600)**: exam scheduled for December 21, 2026
- **IBM Data Engineering** – Professional Certificate course, IBM via Coursera (2026)
- **Microsoft Power BI Data Analyst** – Professional Certificate course completed, Microsoft via Coursera (2026): Power Query ETL, star schema modeling and DAX
- 🇧🇷 Portuguese (native) · 🇬🇧 English (professional working proficiency, CEFR B2)

### 🤖 Beyond data

Led the design and assembly of combat robots at **Omegabotz (FACENS)**, programming microcontroller and motor control logic in C++ and analyzing real-time telemetry data. **2nd place at an international championship in Greece.** Also built data acquisition routines for the **SAE Formula/Baja** team and coordinate the automation and electrical sub-teams at **Falcons Aerodesign**. Competing taught me the same thing the factory did: a system is only as good as the data you can read from it while it runs.

### 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lucasfernandesnunes)
[![Portfolio](https://img.shields.io/badge/Portfolio-Notion-000000?style=flat&logo=notion&logoColor=white)](https://lucasnunesf.notion.site/Lucas-Nunes-Data-BI-Analyst-3de917c89c178092885cf639b619767b)
[![Email](https://img.shields.io/badge/lucasnunes100f@gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:lucasnunes100f@gmail.com)
[![CV](https://img.shields.io/badge/Download%20CV-PDF-1F3864?style=flat&logo=readdotcv&logoColor=white)](https://github.com/lucasnunesf/CV/raw/main/Lucas_Fernandes_Nunes_CV.pdf)
