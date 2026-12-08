<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rajeevkumar-05/rajeevkumar-05/main/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/rajeevkumar-05/rajeevkumar-05/main/assets/banner-light.svg">
  <img src="./assets/banner-dark.svg" width="100%" alt="Rajeev Kumar: backend, applied AI and secure systems">
</picture>

<p align="center">
  <b>Computer Science &amp; Engineering undergraduate</b> at BMS Institute of Technology and Management, Bengaluru
  <br>
  I build systems in <b>Python</b>, <b>TypeScript</b> and <b>Kotlin</b>: geometry engines, secure offline protocols and backend services.
</p>

<p align="center">
  <a href="#featured-projects">Projects</a> ·
  <a href="#engineering-focus">Focus</a> ·
  <a href="#technology">Technology</a> ·
  <a href="#contact">Contact</a>
</p>

---

## About

I'm Rajeev, a CSE undergraduate at BMSIT&M (CGPA 8.76). I'm drawn to problems where correctness matters: geometry that has to come out identical on every operating system, rescue commands that must not be forgeable, and backends that handle accounts and personal data safely.

I prefer complete systems to tutorial projects, and I like to understand why a design works before I ship it.

## Engineering focus

- **Software engineering**: strictly typed, tested code with cross-platform CI and written design decisions (ShapeIn3D).
- **Backend systems**: REST APIs, authentication and data layers with FastAPI and Express; SQLite full-text search; MongoDB aggregation pipelines.
- **AI / ML**: LLM integration with hosted and local models (Gemini, Ollama), and a leakage-aware text-classification experiment with scikit-learn.
- **Cybersecurity**: security built into the applications I write, such as ECDSA-signed, replay-protected Bluetooth commands, bcrypt with login throttling, and a hardened client for an external API.
- **Robotics & intelligent systems**: sensor-driven Android work (Bluetooth ranging with a Kalman filter, motion and knock detection). Robotics is where I want to take this next.

---

## Featured projects

### ShapeIn3D

**Local-first Python SDK that generates, verifies and exports 3D-printable parts before anyone prints them.**

<sub><b>COLLABORATIVE</b> · repository owner and author of the SDK core · built spec-first with Kiro</sub>

**Problem.** A printed part that doesn't fit wastes a full print. ShapeIn3D checks mesh soundness, dimensions, assembly interference and clearance first, then exports STL, OBJ, PLY or GLB.

**What makes it interesting**
- Results are identical on Linux, Windows and macOS. The SDK uses its own correctly rounded sine and cosine, and CI compares output across all three systems.
- Interference and clearance between parts are computed exactly, with no tolerance. A case that can't be decided is reported as indeterminate, never as a pass.
- Designs compile into a plan identified by a SHA-256 digest, which runs from a fixed table of operations. Generated code is never executed.

**My contribution.** I built the SDK core: geometry, compiler, executor, verification and exporters, plus the cross-platform CI and the documentation. The 9-rule part checker and the two apps built on the SDK (Mold & Magic and BenchKeeper) are by [G-Ved](https://github.com/G-Ved).

**Stack** `Python 3.12` `Pydantic` `pytest` `mypy (strict)` `GitHub Actions` · about 4,000 SDK tests, 8 CI jobs, 6 architecture decision records

[Repository](https://github.com/rajeevkumar-05/ShapeIn3D) · [Open in Codespaces](https://codespaces.new/rajeevkumar-05/ShapeIn3D)

---

### Vigil

**Offline Android rescue beacon that helps rescuers locate people trapped after a disaster.**

<sub><b>HACKATHON</b> · built for Code for Change · I wrote the Android app</sub>

**Problem.** Mobile networks often fail after earthquakes and floods. Vigil works in Airplane Mode with only Bluetooth turned on.

**What makes it interesting**
- A survivor's status (battery, minutes without movement, SOS, posture) is packed into a 5-byte Bluetooth Low Energy advertisement.
- Commands that make a survivor's phone ring are signed with ECDSA P-256 and rejected if they are replayed or older than five minutes.
- Rescuers get a Kalman-filtered signal-strength distance, urgency ranking, and microphone knock detection for people without the app.

**Status.** Working prototype. The signing keys are prototype keys built into the app, as the repository documents. A multi-hop Bluetooth mesh and an iOS version are planned.

**Stack** `Kotlin` `Jetpack Compose` `Android BLE / GATT` `Coroutines` · no third-party libraries, no backend

[Repository](https://github.com/rajeevkumar-05/vigil)

---

### TypeForge

**Full-stack typing-practice platform with accounts, progress history and leaderboards.**

<sub><b>PERSONAL</b> · sole developer · deployed</sub>

**Problem.** Practice is easier to keep up when progress is visible. TypeForge saves every result and turns it into streaks, a yearly activity heatmap and rankings.

**What makes it interesting**
- MongoDB aggregation pipelines compute streaks, a 365-day heatmap and daily, weekly, monthly and all-time leaderboards.
- Password reset stores only hashed tokens, and each link works once, even under concurrent requests. The flow has 15 tests.
- A custom typing engine tracks live WPM and accuracy across 9 test modes.

**My contribution.** All of it: React frontend, Express API, data model, authentication and deployment.

**Stack** `TypeScript` `React` `Zustand` `TanStack Query` `Express` `MongoDB` `JWT` `Google OAuth`

[Live demo](https://typeforge-ai-frontend.vercel.app) · [Repository](https://github.com/rajeevkumar-05/typeforge-ai)
<br><sub>The API runs on a free Render instance and can take about a minute to wake up.</sub>

---

### Medicine Explorer

**Searchable catalogue of Indian medicine brands with a Streamlit interface and a read-only FastAPI service.**

<sub><b>PERSONAL</b> · sole developer · repository: Drug-Side-Effect-Risk-Predictor</sub>

**Problem.** Medicine Explorer puts each brand's composition, uses, listed side effects and review scores in one searchable place, with side-by-side comparison.

**What makes it interesting**
- The dataset is imported into SQLite in one transaction, keyed by its checksum, with an FTS5 full-text index ranked by bm25.
- The US drug-label client (DailyMed) caps response sizes, blocks XML entity attacks and falls back to a 24-hour cache.
- Accounts use bcrypt with persistent login throttling. 28 tests run in CI on Ubuntu and Windows.

**Scope.** It shows catalogue data and does not predict side effects. An optional scikit-learn tagging experiment is included, but it needs reviewed training data, so no results are reported.

**Stack** `Python` `Streamlit` `FastAPI` `SQLite FTS5` `Docker` `GitHub Actions`

[Repository](https://github.com/rajeevkumar-05/Drug-Side-Effect-Risk-Predictor)

---

### Also worth a look

- **[ForgeWeb](https://github.com/rajeevkumar-05/ForegeWeb)**: an approval-gated AI app generator, a team project led by [Sachin71000](https://github.com/Sachin71000). I built its SQLite-backed CRUD website builder (with tests) and per-file model fallback that includes local models through Ollama.
- **[FarmQuest](https://github.com/rajeevkumar-05/farmquest)**: a gamified sustainable-farming platform with a Gemini-powered crop advisor and an English, Hindi and Kannada interface. Sole developer.

---

## Technology

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,kotlin,react,fastapi,nodejs,mongodb,sqlite,docker,githubactions,linux,git&theme=dark" alt="Python, TypeScript, Kotlin, React, FastAPI, Node.js, MongoDB, SQLite, Docker, GitHub Actions, Linux, Git">
</p>

| Area | Technologies |
|---|---|
| Languages | Python, TypeScript, JavaScript, Kotlin, Java, C++, SQL |
| Frontend | React, Vite, Tailwind CSS, HTML and CSS, Jetpack Compose (Android) |
| Backend | FastAPI, Node.js, Express, REST APIs, JWT, OAuth 2.0 |
| AI / ML | scikit-learn, Gemini API, local LLMs with Ollama |
| Databases | SQLite (including FTS5 full-text search), MongoDB |
| Tools and infrastructure | Git, GitHub Actions, Docker, Linux, pytest, Vercel, Render |

## Currently exploring

- Deterministic geometry and verification for 3D printing (ShapeIn3D)
- Bluetooth Low Energy protocols and sensor-driven mobile systems (Vigil)
- Spec-driven development with AI coding agents, and LLM code generation with local models
- System design and advanced data structures and algorithms
- Robotics and intelligent systems, starting from sensors and signal processing

---

## GitHub activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rajeevkumar-05/rajeevkumar-05/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/rajeevkumar-05/rajeevkumar-05/output/github-snake.svg">
  <img src="https://raw.githubusercontent.com/rajeevkumar-05/rajeevkumar-05/output/github-snake-dark.svg" width="100%" alt="Animation of a snake moving across Rajeev Kumar's GitHub contribution graph">
</picture>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=rajeevkumar-05&hide_border=true&background=0B1020&stroke=1F2A4D&ring=8B7BFF&fire=22D3EE&currStreakLabel=22D3EE&currStreakNum=E6EDF7&sideNums=E6EDF7&sideLabels=9FB0D4&dates=7D8BA8">
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=rajeevkumar-05&hide_border=true&background=F8FAFC&stroke=DFE4F0&ring=6D5DFC&fire=0891B2&currStreakLabel=0E7490&currStreakNum=0F172A&sideNums=0F172A&sideLabels=334155&dates=64748B">
    <img src="https://streak-stats.demolab.com?user=rajeevkumar-05&hide_border=true&background=0B1020&stroke=1F2A4D&ring=8B7BFF&fire=22D3EE&currStreakLabel=22D3EE&currStreakNum=E6EDF7&sideNums=E6EDF7&sideLabels=9FB0D4&dates=7D8BA8" width="560" alt="GitHub contribution streak for rajeevkumar-05: total contributions, current streak and longest streak">
  </picture>
</p>

---

## Contact

<p align="center">
  <a href="https://www.linkedin.com/in/rajeev-kumar-88a1252a3/">LinkedIn</a> ·
  <a href="mailto:rajeevkumar642006@gmail.com">rajeevkumar642006@gmail.com</a> ·
  <a href="https://github.com/rajeevkumar-05">GitHub</a>
  <br>
  <sub>Bengaluru, India</sub>
</p>
