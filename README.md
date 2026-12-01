# John Oluwaseun Fashola

**Machine Learning Engineer**

I run a live price intelligence system for Nigerian agriculture and ship whole products around it, from the model to the API to the payment flow. Based in Abuja, Nigeria. Available for remote international contracts.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/john-fashola-67a149228/)
[![X](https://img.shields.io/badge/X-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/John_TheAnalyst)
[![Portfolio](https://img.shields.io/badge/Portfolio-111111?style=flat-square&logo=vercel&logoColor=white)](https://john-fash.netlify.app/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:fashjohn04@gmail.com)
![Available](https://img.shields.io/badge/Status-Available%20for%20contracts-00B896?style=flat-square)

---

## Projects

| Project | Domain | Status | Links |
|---|---|---|---|
| AgPIS: Agrolinking Price Intelligence System | Agricultural forecasting | ![Live](https://img.shields.io/badge/-Live-00B896?style=flat-square) | [App](https://pis.agrolinking.com) · [API docs](https://pis-api.agrolinking.com/docs) |
| AgLens | Satellite farm intelligence | ![Live](https://img.shields.io/badge/-Live-00B896?style=flat-square) | Internal service |
| Agrolinking Knowledge Base | Crop rules and validation | ![Live](https://img.shields.io/badge/-Live-00B896?style=flat-square) | [API docs](https://validation.agrolinking.com/docs) |
| ERNIE: Retention Intelligence Engine | Churn-risk product | ![Product](https://img.shields.io/badge/-Product-00B896?style=flat-square) | [GitHub](https://github.com/04-John/ERNIE) |
| Tickmark | DAO treasury accounting | ![Live](https://img.shields.io/badge/-Live-00B896?style=flat-square) | [Site](https://04-john.github.io/Tickmark/) · [GitHub](https://github.com/04-John/Tickmark) |
| Doorman | Agent commerce, payments | ![Live demo](https://img.shields.io/badge/-Live%20demo-00B896?style=flat-square) | [Demo](https://doorman-ppw2.onrender.com) · [GitHub](https://github.com/04-John/Doorman) |
| Ownling | On-chain AI companion | ![Testnet](https://img.shields.io/badge/-Testnet-00B896?style=flat-square) | [Demo](https://ownling.onrender.com) · [GitHub](https://github.com/04-John/Ownling) |
| FRIDAY: Liquidity Intelligence Platform | Fintech ML | ![Deployed](https://img.shields.io/badge/-Deployed-00B896?style=flat-square) | [Demo](https://friday-beige-beta.vercel.app) |
| Solana AI Agent Wallet | DeFi, autonomous agent | ![Deployed](https://img.shields.io/badge/-Deployed-00B896?style=flat-square) | [Demo](https://solana-ai-agent-wallet.vercel.app/) |
| Zenom Studio | Full-stack commerce | ![Live](https://img.shields.io/badge/-Live-00B896?style=flat-square) | [Site](https://zenomstudio.netlify.app) · [GitHub](https://github.com/04-John/Zenom) |
| Mobile Ad Fraud Detection | Anomaly detection | ![Analysis](https://img.shields.io/badge/-Analysis-7A8599?style=flat-square) | [GitHub](https://github.com/04-John/mobile-adfraud-clustering) |
| Crime Analytics Platform | Public safety ML | ![In development](https://img.shields.io/badge/-In%20development-F59E0B?style=flat-square) | Coming soon |

---

## AgPIS: Agrolinking Price Intelligence System

**Lead Data Analyst and ML Engineer · Agrolinking Solutions · Live in production**

Daily national and state wholesale prices, and forecasts from next day to six months with ranges, for 18 Nigerian agricultural commodities across 12 states in 6 geopolitical zones. The data run is scheduled and unattended. I own the data, the forecasting, and the API.

```
Stack: Python · pandas · statsmodels · Prophet · XGBoost · LightGBM · FastAPI · PostgreSQL · TimescaleDB · GitHub Actions · Claude API · pytest
```

| Metric | Result |
|---|---|
| Live accuracy at 1 week, November 2026 | 94.6% over 224 forecasts ("price holds" baseline: 94.5%) |
| Live accuracy at 1 month, November 2026 | 90.1% over 160 forecasts ("price holds" baseline: 90.8%) |
| Commodities | 18 |
| Forecast horizons | 6 (next day to 6 months) |
| Candidate forecasting methods | 8, with a champion chosen per commodity by rolling backtest |
| API routes | 44 |
| Tests | 105 |

Accuracy is 100 minus the average percentage error against real prices that arrive later. At these horizons the forecasts match the "price stays the same" baseline rather than beat it, and I publish that comparison every month.

**What changed in 2026**

- Replaced my own ML ensemble after a 104-week backtest showed simple, explainable methods beat it. The ensemble now runs only as a comparison.
- Retired the 1.7% error figure I used to quote. It was measured after pulling forecasts toward reference prices, a correction I no longer apply.
- Calibrated forecast ranges, which held 39% of the time at one week and now hold about 80%.
- Labelled every price as a real observation or an estimate.
- Added verified sign-in on saved alerts, rate limits, restricted CORS, and least-privilege database access.
- Added a quality gate with last-good-day fallback, uptime checks, and a monthly accuracy report.
- Built the farm-price feed that AgLens uses to put a naira value on each farm's harvest.

---

## AgLens

**Lead Data Analyst and ML Engineer · Agrolinking Solutions · Live in production**

The farm intelligence engine behind AgTrail, Agrolinking's farm-management product. Formerly AgTrail AI. AgTrail sends it signed events for farms, crop cycles, logged operations, and monitoring photos, and calls it back for the results. It went from an empty repository to a live service on the company's own server in 11 weeks.

```
Stack: Python · FastAPI · PostgreSQL · PostGIS · Sentinel-1 · Sentinel-2 · PyTorch · EfficientNet · Mapbox · Docker · pytest
```

| Component | Detail |
|---|---|
| Crop health | Sentinel-2 readings per farm with cloud removed pixel by pixel |
| Rainy season coverage | Sentinel-1 radar, which is not blocked by cloud or night |
| Rule checks | Each logged farm operation judged against crop rules: step, order, timing, evidence |
| Harvest estimate | Quantity, timing, and naira value as a labelled range, with a reason code for anything missing |
| Photo classification | EfficientNet-B0 naming the farming stage, run on a Postgres-backed job queue |
| Tests | 371 |
| Coverage | Two satellites (optical and radar), a reading about every 5 days, 25 crop rule files, 16 crops with harvest estimates |

Not proven yet: only three real monitoring photos had reached the photo model by late October, so its accuracy on real farm photos is unmeasured, and satellite coverage is limited to farms with a mapped boundary.

---

## Agrolinking Knowledge Base

**Lead Data Analyst and ML Engineer · Agrolinking Solutions · Live in production**

Crop rules and a validation engine that AgTrail and AgLens both call. Every crop is a structured file holding its operations, their order and timing, normal yields, pests, diseases, and soil needs. The engine checks whether a logged farm operation is valid, says what is due next, and checks whether a reported harvest is plausible.

```
Stack: Python · FastAPI · JSON Schema · Pydantic · Docker · Cloudflare · GitHub Actions · pytest
```

| Metric | Result |
|---|---|
| Crop rule files | 25 |
| Validation rules | 281, each naming its source |
| Crops with harvest estimates | 16 |
| Farm operations mapped | 54, into 11 job groups and 5 phases |
| Worked scenarios | 97 |
| Tests | 304 |

In November 2026 I audited the 95 rules and entries that rested on working defaults or farming websites against IITA, FAO, ICRISAT, Nigerian research institutes, and peer-reviewed papers. A limit that no source supports can now only warn, never reject a farmer's record, and a test fails if any rule names no source.

[![API Docs](https://img.shields.io/badge/Live%20API-validation.agrolinking.com-00B896?style=flat-square)](https://validation.agrolinking.com/docs)

---|---|
| Crop rule files | 24 |
| Farm operations mapped | 54, into 11 job groups and 5 phases |
| Crops with sourced harvest ranges | 10 |
| Sources | Company agronomy ruleset, IITA, FAO national yields for Nigeria |

---

## ERNIE: Engagement and Retention Network Intelligence Engine

**Solo build · Independent project**

Tells a wallet infrastructure company which fintech customers are going quiet before they churn. It connects read-only to a Blockradar wallet and scores each fintech's behaviour. It began as a pitch to Blockradar and was rebuilt from a Streamlit dashboard into a multi-tenant product. It is independent and not affiliated with Blockradar.

```
Stack: FastAPI · SQLAlchemy · PostgreSQL · pandas · React 19 · TanStack Query · Recharts · Stripe · Claude API · Docker · GitHub Actions
```

| Component | Detail |
|---|---|
| Risk score | Rule-based and explainable: silence (35%), volume change (25%), dormant wallets (20%), low activity (20%) |
| Intelligence | 30-day Holt-Winters forecast, anomaly days, cohorts, 0 to 100 health score |
| Alerts | Email, Slack, or signed webhook on risk tier changes |
| Product | Workspaces, roles, invites, Google sign-in, audit log, Stripe plans, pay-per-call public API |
| Tests | 238 |

There is no trained model yet. No real churn outcomes exist to train on, so daily scores are stored until they do.

---

## Tickmark

**Solo build · NEAR Hackathon · November 2026**

Books and audit questions for any NEAR treasury, read straight from the chain. It lists every payment a Sputnik DAO made, dates it by the approving vote, prices it in USD, places it in a chart of accounts, and raises the questions an auditor would ask.

```
Stack: TypeScript · Node · React 19 · Vite · NEAR · NEAR AI · GitHub Pages
```

| Metric | Result |
|---|---|
| Paid out by 92 NEAR DAOs, 12 months to November 2026 | $99.8M |
| Unexplained | $67.7M (68%) |
| Audit rules | 8 |
| Tests | 92 |

Reports are reproducible: every run reads the chain at one block and fingerprints the result, and anyone can rebuild the same books and compare. AI suggestions are kept out of the ledger.

---

## Doorman

**Solo build · PayPal AI Hackathon · November 2026**

Know Your Agent for PayPal merchants. Lets real customers' AI agents shop a store, keeps scalper bots out of limited drops, and ends every agent purchase with the customer approving the payment in PayPal.

```
Stack: TypeScript · Hono · PayPal Orders v2 · MCP · Ed25519 · PostgreSQL · Drizzle · React 19 · AG Grid · Gemini · Render
```

| Component | Detail |
|---|---|
| Identity tiers | Unknown, Signed (HTTP Message Signatures), Verified (customer-issued pass with a spending cap) |
| Decisions | Allowed, step up, throttled, or blocked, from a deterministic rules engine |
| Agent interface | MCP server with 6 tools |
| Checkout | Authorize first, verify the payer matches the pass, then capture |
| Footprint | About 80 MB idle on a 512 MB server |

The demo runs in the PayPal sandbox. No real money moves.

---

## Ownling

**Solo build · NEAR Hackathon · 7 to 14 November 2026**

An AI pet that lives on NEAR instead of on a company's servers. It needs no wallet, pays for its own AI from a NEAR budget, keeps a diary only its owner can read, and keeps running if Ownling shuts down.

```
Stack: Rust · near-sdk · Node · React 19 · Vite · NEAR AI · Capacitor · Electron · Render
```

| Metric | Result |
|---|---|
| Tests | 50 (25 contract, 25 shared) |
| Average cost per reply | About $0.00008 |
| Access keys left on the contract | 0 |
| Network | NEAR testnet |

The contract has no admin and no upgrade path, which is what makes the ownership claim true. The cost is that a bug in the contract cannot be fixed in place.

---

## FRIDAY: Liquidity Intelligence Platform

**ML Engineer · Paycrest case study**

Predicts payment corridor failures in African fintech before they happen. Built as a case study for Paycrest, deployed and publicly accessible.

```
Stack: Random Forest · XGBoost · LightGBM · SHAP · FastAPI · APScheduler · React · TypeScript · pytest
```

| Metric | Result |
|---|---|
| Ensemble models | 3 (RF, XGBoost, LightGBM) |
| Precision improvement over best single model | ~8% on critical failure class |
| API endpoints | 11 |
| Test suite | 39 tests (unit, integration, API) |
| Explainability | SHAP ranked contributing factors |

---

## Solana AI Agent Wallet

**DeFi Developer · Superteam Nigeria Challenge**

An autonomous DeFi agent that controls its own private keys and makes BUY, SELL, and HOLD decisions on-chain every 20 seconds from moving-average signals. Every decision is recorded through the Solana Memo Program. Ships with an SDK usable from LangChain, AutoGen, and ElizaOS.

```
Stack: Solana · TypeScript · LangChain · ElizaOS · AutoGen · REST API · Render
```

---

## Mobile Ad Fraud Detection via Clustering

**Anomaly detection · Analysis**

Unsupervised clustering of mobile ad clicks to surface IPs that behave like device farms, on a 100,000-click sample of the TalkingData dataset.

```
Stack: Python · DBSCAN · scikit-learn · SciPy · pandas
```

| Component | Detail |
|---|---|
| Features | 5 per-IP behavioural features |
| Clustering | DBSCAN, with eps chosen from a k-distance elbow |
| Finding | 4 candidate clusters converting at 0% to 0.16%, against 0.67% for normal traffic (chi-square p below 0.001) |
| Threshold | 95th percentile of distance from normal flags all candidates at a 4.8% false-positive rate |
| Not built yet | Scoring API, explainability, streaming |

---

## Technical Stack

**Machine Learning and Data**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189AB4?style=flat-square)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat-square)
![Prophet](https://img.shields.io/badge/Prophet-003087?style=flat-square)
![SHAP](https://img.shields.io/badge/SHAP-111111?style=flat-square)

**Engineering and Deployment**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)
![PayPal](https://img.shields.io/badge/PayPal-003087?style=flat-square&logo=paypal&logoColor=white)

**Blockchain**

![NEAR](https://img.shields.io/badge/NEAR-000000?style=flat-square&logo=near&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Solana](https://img.shields.io/badge/Solana-9945FF?style=flat-square&logo=solana&logoColor=white)

**Business Intelligence**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)

---

## Work Experience

| Role | Organisation | Period |
|---|---|---|
| Lead Data Analyst and ML Engineer | Agrolinking Solutions | May 2024 to Present |
| Data Engineering Lead | StarkLytics | Sep 2025 to Dec 2025 |
| Analytics Facilitator | TenderDexta | Apr 2025 to Aug 2025 |
| Research Analyst | DataRactive | Aug 2024 to Sep 2024 |

---

## Awards and Recognition

| Award | Organisation | Year |
|---|---|---|
| Hackathon Winner: Best Infrastructure Tool | StarkLytics, StarkNet Ecosystem | Sep 2025 |
| Award for Leadership and Contribution to Data Education | TenderDexta Analytics Bootcamp | 2025 |
| DataCamp Scholarship Recipient | Data Community Africa | 2026 |

---

## Education and Certifications

**B.Sc. Criminology** · Federal University Oye-Ekiti (FUOYE) · Final Year · Oct 2022 to Jul 2026

| Certification | Issuer | Year |
|---|---|---|
| Data Engineering and ML Track | DataCamp, Data Community Africa Scholarship | 2026 |
| IBM Data Science Professional Certificate | IBM and Coursera | Apr 2023 |
| Google Data Analytics Certificate | Google and Coursera | Sep 2021 |
| Data Analytics Nanodegree | Udacity | Jan 2021 |

---

## GitHub Stats

<div align="center">

![John's GitHub Stats](https://github-readme-stats.vercel.app/api?username=04-John&show_icons=true&theme=default&count_private=true&hide_border=true&title_color=000000&icon_color=00B896&text_color=333333&bg_color=ffffff)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=04-John&layout=compact&hide_border=true&title_color=000000&text_color=333333&bg_color=ffffff&langs_count=6)

</div>

---

<div align="center">

**Rate: $35 to $55/hr · Available immediately for remote contracts**

[![Portfolio](https://img.shields.io/badge/View%20Portfolio-john--fash.netlify.app-111111?style=flat-square)](https://john-fash.netlify.app/)
[![Email](https://img.shields.io/badge/Contact-fashjohn04%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:fashjohn04@gmail.com)

</div>
