### Divya Monga

Robotics & AI engineering student at Thapar Institute (B.E., graduating 2027). I build AI systems that act in the real world, such as agents that post, triage and recover payments, and models that size leaks in pneumatic hardware. I care most about the parts that decide whether those systems can be trusted: evaluation, failure handling, and keeping a human or a deterministic rule in charge of irreversible actions.

Looking for AI / ML engineering internships and entry-level roles.
[Email](mailto:ddivya.officially@gmail.com) · [LinkedIn](https://www.linkedin.com/in/divya-ji4) · [Portfolio](https://divya5-11-04.github.io/portfolio/)

---

#### Selected work

| Project | Problem | What's technically interesting | Evidence |
|---|---|---|---|
| [**Saturation-robust leak sizing**](https://doi.org/10.5281/zenodo.24368155) | Sizing air leaks in pneumatic actuators when the flow sensor saturates (75 of 105 runs) | Pressure + stroke-timing features; grouped 10-seed CV and leave-one-level-out; paired significance tests, including the finding that the physics loss did *not* help | 5.02 ± 0.14% MAE on 105 hardware runs (vs 15.74% flow-only). Paper under review |
| [**linkedin-agent**](https://github.com/divya5-11-04/linkedin-agent) | Turning my repos into LinkedIn posts without anything going live that I didn't approve | LLM draft → rule validation → Telegram approval → post. Retries only when a request provably did nothing; SHA-256 dedup | Runs on GitHub Actions; 31 tests covering timeouts and duplicate posts |
| [**tideline**](https://github.com/divya5-11-04/tideline) | Data-platform teams answering the same Slack questions all day | BM25 + lexicon triage, tool-calling agent with deterministic fallback, Slack signature checks, SLA metrics, Prometheus | 42 tests; 100% service / 95.8% category accuracy on 24 hand-written messages |
| [**quotelens**](https://github.com/divya5-11-04/quotelens) | Retyping supplier quotations (PDFs, photos) into spreadsheets, with errors | OCR preprocessing, digit repair constrained by qty × rate = amount, size-aware catalog matching, MAD price-anomaly checks | Clean PDFs 100% exact; phone scans 58.6%, so scans always go to human review |
| [**Relay (ai-news-agent)**](https://github.com/divya5-11-04/ai-news-agent) | News summaries that cite sources they never used | Model-chosen search query; every key point must cite a retrieved article, and uncited claims are dropped in code | [Live demo](https://ai-news-agent-kappa.vercel.app); groundedness eval set |
| [**RecoverAI**](https://github.com/divya5-11-04/recoverai-repo) | Deciding which failed checkouts are worth recovering, and how | ML + LLM only *recommend*; a deterministic policy engine authorizes; idempotent payment provider; failure lab | ROC-AUC 0.79 on a held-out split (synthetic data) |

Also: [quantdesk](https://github.com/divya5-11-04/quantdesk) (five MCP agent servers, walk-forward validation, model promotion gate) · [ROS 2 service robot](https://github.com/divya5-11-04/ros2_project) (SLAM Toolbox, Nav2, PID) · [Logbook](https://github.com/divya5-11-04/logbook) (Next.js + Supabase with row-level security)

#### Research & industry

- **Undergraduate Research Fellow, Thapar** (Jan–May 2026). Physics-aware ML for leak prognosis on a Festo MPS.pa rig with a Siemens S7 PLC. Presented at TICSR 2026; full paper under review.
- **Engineering Intern, Trident Group** (Jun–Aug 2026). Built and deployed a computer-vision towel defect inspection system (Python, OpenCV) that replaced a manual inspection step; commissioned a cross-hemming machine with OEM engineers. *Code is employer-owned and not public.*
- **Full-stack developer, Yog Sadhna Kendra (NGO)** (2025). Built and shipped the organization's [website](https://github.com/divya5-11-04/Yog-Sadhna-Kendra).
- Top 10 (Gold League), Google Cloud GenAI Hackathon, Phase 1 · Merged PR to [Smart House Research Toolkit](https://github.com/divya5-11-04/smart-house-research-toolkit)

#### Tools I've used in the projects above

- **ML:** scikit-learn, PyTorch, XGBoost, OpenCV, Tesseract, pandas
- **LLM systems:** Gemini, Claude and Groq APIs, tool calling, MCP, structured-output validation, BM25 retrieval
- **Backend:** Python, FastAPI, Flask, TypeScript, Next.js, React
- **Data:** SQLite, PostgreSQL (Supabase)
- **Infra:** Docker, GitHub Actions, Vercel, pytest
- **Robotics & industrial:** ROS 2, Gazebo, Nav2, SLAM Toolbox, Siemens S7, FluidSIM
