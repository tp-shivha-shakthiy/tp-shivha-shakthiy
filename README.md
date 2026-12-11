## Shivha Shakthiy

**Backend engineer and CS student (AI & Data Science) at IIIT Kottayam.** Open to software engineering internships and full-time roles.

I care about the parts of software that decide whether it holds up: authentication, data boundaries, background jobs, and what happens when something runs twice. I also do applied ML research.

[Portfolio](https://tp-shivha-shakthiy.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/t-p-shivha-shakthiy-801723346/) · [Email](mailto:tpshivhashakthiyy@gmail.com)

---

### Projects

**[TRACE](https://github.com/tp-shivha-shakthiy/Trace)** · [Live](https://trace-lrrv.onrender.com)
*Solo project · v0.3, in active development*

Syncs a developer's GitHub activity into PostgreSQL and serves it as a structured profile, including a technical-domain breakdown.

- Re-running a sync never duplicates data: writes are PostgreSQL upserts backed by unique constraints
- GitHub OAuth with server-side sessions; private repository data is visible only to its owner
- Syncs run in the background, with each job's status tracked in the database
- 100+ automated tests, run against a real PostgreSQL instance with the GitHub API mocked

`Python` `FastAPI` `PostgreSQL` `SQLAlchemy` `React` `TypeScript` `Docker`

**[NeuroBridge](https://github.com/Civora-Forge/NeuroBridge)** · [Live](https://neuro-bridge-olive.vercel.app/)
*Adaptive engine architect, team of 4 · Runner-up, Girlathon 4.0*

A support platform for neurodivergent users that adapts to their current state, not only their diagnosis. It covers nine conditions, including ADHD, autism, dyslexia and anxiety.

- My part: designed and built the adaptive engine, and led the autism and anxiety modules
- The engine models user state, ranks interventions, resolves conflicts between them, and passes each decision through a safety gate

`JavaScript` `React` `FastAPI` `Supabase`

**[Vanta AI](https://github.com/tp-shivha-shakthiy/VantaAI)** · [Live](https://vanta-ai-eight-eight.vercel.app/)
*Backend engineer, team of 3 · Runner-up, Girlathon 2025*

A web app that helps people respond to image-based abuse.

- My part: the chatbot backend and its deployment, plus work on the takedown and legal-rights pages
- Streams responses from a local Phi-3 model over SSE; the hosted demo (backend on Railway) uses prewritten answers instead

`Node.js` `Express` `React` `Ollama`

---

### Research

**[Network intrusion detection](https://github.com/tp-shivha-shakthiy/Intrusion-Detection-System)**
*Student Researcher, IIIT Kottayam · 2026–present · Dr. Balasubramanian P.*

First-author paper accepted for oral presentation at ICTCS 2026 (Springer LNNS): *"A novel intrusion detection framework with Hybrid Feature Engineering and Class Imbalance Techniques"*

- Compared classical and deep learning models on UNSW-NB15: 2.54M records, 10 traffic classes
- Found data leakage in my own pipeline, rebuilt the preprocessing to run inside each fold, and replaced the inflated results
- Added 70+ regression tests, including leakage checks, so the bug can't come back
- Best results on the held-out test set: 98.70% binary accuracy and 0.50 macro F1 across all 10 classes (from different models). Rare attack types remain the hard part.

`PyTorch` `scikit-learn` `XGBoost`

**[Visible-infrared person re-identification](https://github.com/tp-shivha-shakthiy/sthf-vi-reid)**
*Research Intern, NIT Tiruchirappalli · May–Jul 2026 · Dr. Brindha M.*

A PyTorch reproduction and extension of a published method for matching people across visible and infrared video, built with one teammate.

- Designed the core frequency-filtering modules, including an adaptive version that learns which frequencies to keep
- Code and tests are done; full training runs and final results are still pending

`PyTorch` `Computer Vision`

---

### Also

Google Student Ambassador (2026) · Top 10, She Builds Tech 2.0, Kerala Startup Mission (2025)

I started in biology and switched to CS because I wanted to build things, not just study them. Away from the keyboard, I dance.
