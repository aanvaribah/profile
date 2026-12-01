# Alex A. Anvari

**Endpoint Platform Product Owner | PhD Student in Systems Engineering & Operations Research**

> A machine-readable version of this profile is available in [`resume.json`](https://raw.githubusercontent.com/aanvaribah/profile/main/resume.json), following the [JSON Resume](https://jsonresume.org) schema (v1.0.0).

---

## About

I'm the Endpoint Platform Product Owner in Booz Allen Hamilton's Chief Information Office, where I lead the team that owns the firm's corporate laptops and workstations, including their security suite and lifecycle management. Before this I was an Enterprise Security Architect in the CISO organization, running product security reviews and using frontier AI models to find and fix code vulnerabilities in Project Glasswing and Project Daybreak. Earlier I spent over a decade on federal CDM, from solution architect up to running a 150+ person engineering organization across multiple agencies.

I'm pursuing a PhD at George Mason in Systems Engineering & Operations Research. My dissertation applies causal AI to predicting when large cyber defense programs are about to fail. Separately, I study what AI agents do when a security update breaks a running service (see Research below).

## Career Highlights

### Booz Allen Hamilton (2018 – Present)

**Endpoint Platform Product Owner** - Lead the Enterprise Endpoint Product Team in Booz Allen's Chief Information Office, owning strategy, roadmap execution, and operations for the firm's corporate laptops and workstations across Windows, macOS, and Linux. Also own the endpoint security suite (CrowdStrike, Airlock, Absolute DDS), endpoint lifecycle management, and employee experience.

**Enterprise Security Architect** - Supported the Booz Allen CISO on product security.

- Lead operator for Project Glasswing (Anthropic Claude Mythos) and Project Daybreak (OpenAI / GPT-5.5 Cyber), using agentic engineering to generate fix pull requests that product teams merged at a 77% rate (326 of 422).
- Built a 127-finding ground-truth benchmark to compare cyber models from Anthropic, OpenAI, xAI, and Mistral on recall and cost.
- Built an AI-assisted security requirements framework (NIST SP 800-53 Rev 5, FedRAMP, and crosswalks including SSDF, CMMC, and Secure by Design) that governs security reviews for more than 50 Booz Allen products.
- Conducted the full security review and hardening for the launch of Vellox Reverser, Booz Allen's first product offering.
- Served as security approver for the Vellox Ranger launch.
- Developed an AI agent swarm that validates ATO packages for IL5 and FedRAMP High, used for Booz Allen's first PaaS product offering.
- Sponsor and liaison for Booz Allen's GMU SEOR Masters Capstone, *Secure Change Control of Infrastructure-as-Code (IaC) for Rapid Application Prototyping*.

**Lead Systems Integration Manager** - Ran a 150+ person engineering organization on DHS CISA's CDM program across multiple CFO-Act agencies. Hit 0.05% variance on a multi-million dollar annual engineering budget. Built asset management maturity models combining data quality management, KEV remediation, and continuous monitoring.

**Task Order Architecture Lead** - Led cyber architecture across five federal agencies covering 2.6 million endpoints and 982,000 users. Ran CDM's largest test event with 99% IV&V requirement satisfaction. Redesigned data integration, cutting licensing costs by 60%.

**Cyber Solution Architect** - Led CDM solution architecture at multiple agencies. Built an automated ongoing authorization proof of concept for NIST 800-53 controls. Founding member of CDM Tech Scouting initiative.

### Northrop Grumman Corporation (2014 – 2018)

**System Security Lead** - ISSO for the Army's Planning, Programming & Budgeting system. Led the on-prem to AWS Cloud migration and got the system its first AWS-hosted ATO.

**Technical Lead & Project Manager** - Led CDM deployment at the Department of Justice across 20 bureaus as liaison between DHS, Northrop Grumman, and DOJ.

**Information System Security Officer** - Ran RMF for the two largest umbrella GSS systems at DOJ ATF, getting new 3-year ATOs. Led the enterprise-wide Windows 10 rollout security effort and published the agency's first Bluetooth protocol policy.

### Earlier Career (2007 – 2014)

Worked in risk analysis, requirements engineering, information assurance, and federal cybersecurity compliance at Haystax Technology, DMI, CACI International, and the Office of the Deputy Assistant Secretary of the Army (Pentagon). Started as an Operations Research Analyst analyzing weapon system acquisition costs while still an undergraduate.

## Education

| Degree | Institution | Focus |
|--------|-------------|-------|
| **Ph.D.** (in progress) | George Mason University | Systems Engineering & Operations Research |
| **M.S.** (2016) | George Mason University | Systems Engineering, C4I Concentration |
| **B.S.** (2009) | George Mason University | Systems Engineering, Control Systems |

**Dissertation research:** *The Cyber Defense Implementation Digital Twin (CDIT): A Causal AI Framework for Predicting Tipping Points and Preventing Project Failure*. Applying Monte Carlo simulation, Bayesian updating, and causal analysis to enterprise-wide cyber defense programs.

## Research

**AI agents and failed security updates** (George Mason University)

- Built a containerized research lab around real rsync, Caddy, and PostgreSQL security updates that break a running service, and measured whether AI agents restore service without reopening the patched vulnerability; ran 545 episodes across five frontier and open-weight models.
- Scored every repair with independent checks of the service's actual state, not the agent's own report, and verified lab integrity by hashing files from outside the container.
- Found that in 145 of 545 episodes the agent restored service by reintroducing the vulnerability, and in every one of them reported the service patched and working; paper under peer review at ACM TRUST 2027.

**Daily patching effort on AWS** (independent)

- Built a daily experiment on AWS that measures the work of keeping a Windows server near zero known vulnerabilities, with an AI patching agent and a scripted-updater baseline on twin machines.

## Certifications & Training

- **CISSP**, Certified Information Systems Security Professional, (ISC)²
- **AWS Certified Solutions Architect - Associate**, Amazon Web Services
- **NSF I-Corps Regional Program** (Fall 2026 cohort), George Mason University
- **AWS Certified Cloud Practitioner**, Amazon Web Services *(expired)*
- **DHS Cybersecurity Service**, Risk Management and Compliance Technical Professional *(expired)*

## Selected Achievements

- **Values-in-Practice (VIP) Award**, Booz Allen Hamilton's most prestigious individual recognition
- **Andrew G. Loerch Endowed Memorial Fund Research Scholarship** (2026), George Mason University
- **Dr. H. Gilbert Miller Noblis Endowed Research Scholarship** (2026), George Mason University
- Appointed by Virginia Governor Abigail Spanberger to the **[Secure and Resilient Commonwealth Panel](https://www.governor.virginia.gov/newsroom/news-releases/2026/june-releases/name-1120345-en.html)** (2026), Public Safety & Homeland Security
- Led Booz Allen's early-access evaluation of Mistral Large 4; the findings became the firm's published endorsement in Mistral's October 2026 launch
- **2nd Place, Booz Allen Equity in Gov't Services Hackathon** (2023), team lead at The Helix, Washington DC
- **IEEE Best Paper/Presentation**, Systems and Information Engineering Design Symposium at UVA for automated water quality monitoring system (published: [DOI 10.1109/SIEDS.2009.5166167](https://doi.org/10.1109/SIEDS.2009.5166167))


## Beyond Work

I won the Warcraft III tournament at MagFest 2015 and I'm a two-time world champion in Dark and Shattered Lands, a text-based MUD. I once wrote a paper that applied systems engineering methods to World of Warcraft raid teams. My go-to genres include ARPGs (Path of Exile, Diablo 2), strategy (Civilization, Total War), and CRPGs (Baldur's Gate, Dragon Age).

I build AI-assisted personal knowledge systems and productivity tooling. My wife and I travel internationally through home exchange, swapping houses with families abroad.

I sit on a state public-safety panel, foster kittens with the Animal Welfare League of Arlington, fostered teenagers with Arlington County, and previously helped lead a civic association.

## Contact

- **Email:** [Alex@Anvari.net](mailto:Alex@Anvari.net)
- **LinkedIn:** [LinkedIn profile](https://www.linkedin.com/in/alexaanvari)
- **GitHub:** [github.com/aanvaribah](https://github.com/aanvaribah)
