# Tyler Wallace, Ph.D.

**AI enablement in healthcare.** I help health systems, rural hospitals and community health centers learn AI, put it into daily work, and keep using it.

Every AI rollout is a change project. People have to learn the tool, workflows have to change around it, and someone has to measure whether it stuck. I lead that work through [Scale Street](https://scalestreet.com). The repos below are the hands-on side: AI agents with eval sets, AI-assisted research, and the data that shows what a change is worth.

📍 Athens, GA · 🌐 [tylerswallace.com](https://tylerswallace.com) · 💼 [LinkedIn](https://www.linkedin.com/in/tylerwallace/)

---

### AI enablement work

- **Ambient AI for 200+ emergency department providers.** Training, workflow redesign, and measuring whether providers actually use it.
- **The first cohort-based AI readiness program for rural hospitals.** Hospitals learn together: use cases, governance, vendor evaluation, and hands-on practice.
- **The nation's first AI certification for rural health practitioners.** AI Practitioner in Rural Health (AI-PRH), built for HomeTown Health University.
- **Microsoft's AI Learning Path for Rural and Community Healthcare.** 10 self-paced episodes, released with Microsoft Elevate in January 2026. I wrote, produced, and presented every one.
- **Generative AI training for 700+ USAID professionals** on three continents. 2,500+ learners across 75 workshops in all.
- **A security test of a voice AI scheduling agent.** It found prompt injection and persona bypass vulnerabilities, and I recommended pausing the pilot.

I speak on AI in rural health, including keynotes at Iowa HIMSS and Georgia HIMSS and an AI governance session at the National Rural Health Association Annual Conference.

### Building with AI

I build with the same AI tools I help teams adopt.

| Project | What it is | Stack |
|---|---|---|
| [**Measles Sitrep Agent**](https://github.com/Tyler-Scales/measles-sitrep) | A Claude agent that reads CDC's weekly NNDSS measles data and drafts a public-health situation report for an epidemiologist to review. The code computes every figure through tools, and a 10-case eval set with an LLM judge checks each draft for faithfulness. | Python · Claude API · CDC NNDSS · pytest |
| [**Hospital Hurricane Evacuation**](https://github.com/Tyler-Scales/hospital-hurricane-evacuation) | A national study of hospitals that sheltered in place during hurricanes and then had to evacuate. It covers 80,189 hospital–storm pairs (1990–2025) and an AI-assisted registry of 261 documented decisions, with a replication package that re-runs every reported number. *Working paper.* | Python · Claude · pandas · statsmodels · NOAA / CMS data |
| [**AI Clinical Simulator**](https://github.com/Tyler-Scales/Clinical_Tester) | A clinical-reasoning trainer: interview an AI patient, order workups and get feedback on your note | Python · Flask · OpenAI · PostgreSQL |
| [**Visual Agents**](https://github.com/Tyler-Scales/Visual-Agents) | A desktop app that shows live AI coding-agent sessions as animated pixel-art characters, using a custom canvas game engine and real-time transcript watching | Electron · React · TypeScript |

### Data behind the decision

Before a team adopts something new, leaders need to know what it is worth and where they stand today.

| Project | What it is | Stack |
|---|---|---|
| [**Rural Hospital Outmigration Scan**](https://github.com/Tyler-Scales/rural-hospital-outmigration-scan) | Shows where rural patients leave the county for care, and what AI patient engagement and a digital front door could keep local. Priced under real critical access hospital cost-report rules, with a CEO briefing and a workbook that sources every figure. | Python · JavaScript · CMS claims and cost reports · Census |
| [**Call Center Performance Dashboard**](https://claude.ai/artifact/NpiaWqbDcVgDagJMQHuKzp) | An interactive dashboard built from one week of phone-system records (8,424 calls) at a multi-site community health center network. It shows where every call ended up, which hours run short of agents, how long callers wait before hanging up, and how much volume comes from people calling back. Clinic, staff and caller details are stripped out before the data reaches the page. | Python · JavaScript · SVG (no chart library) |
| [**Hospital Website Audit**](https://github.com/Tyler-Scales/hospital-website-audit) | A passive security scanner that finds injected spam, search-engine cloaking, malicious JavaScript and hijacked former domains on hospital websites. It has been run against all 123 hospitals in Iowa. | Python (standard library only) · DNS · Internet Archive |
| [**Transfer Center ROI Calculator**](https://github.com/Tyler-Scales/Transfer-Center-ROI) | A business-case tool that helps hospital executives estimate the ROI of a patient transfer center | React · TypeScript · Express · Drizzle |

### What I work with

**AI enablement:** AI governance and readiness programs, workforce training, workflow redesign, adoption measurement, security testing of AI agents
**AI:** LLM application design, agentic workflows, evals and LLM judges, AI-assisted data collection, Claude API, Claude Code, OpenAI API
**Data:** CMS claims, cost reports (HCRIS) and Provider of Services files, NOAA/NHC storm data, Census ACS, pandas, statsmodels, reproducible pipelines
**Languages and frameworks:** Python, TypeScript, JavaScript, React, Electron, Flask, Express, Astro
**Healthcare:** Critical access hospitals, FQHCs, emergency departments, CAH reimbursement, emergency preparedness, health informatics

### Credentials

- **AI:** Claude Certified Architect – Professional (Anthropic) · Microsoft Certified Trainer · Microsoft Certified: Agentic AI Business Solutions Architect (AB-100, Expert), Azure AI Apps and Agents Developer Associate (AI-103), AI Business Professional (AB-730), Copilot and Agent Administration Fundamentals (AB-900)
- **Data:** Ph.D. in Public Health (Healthcare Management and Policy) · Microsoft Certified: Power BI Data Analyst Associate (PL-300)
- **Change and delivery:** Portfolio Management Professional (PfMP) · Six Sigma Black Belt
- I teach Health Informatics, including applied AI, in the University of Georgia MHA program.
