<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img src="assets/banner-dark.svg" alt="Rayed Riasat Rabbi - machine learning research on multimodal reliability and efficient inference, and research software" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2800&pause=800&color=34D399&center=true&vCenter=true&width=820&height=40&lines=%24+evaluate+vision_language_models+--controlled-baselines;%24+compress+speech_models+--fit-4gb-gpu;%24+reproduce+published_methods+--end-to-end;%24+ship+research_software+--offline-first">
  <source media="(prefers-color-scheme: light)" srcset="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2800&pause=800&color=047857&center=true&vCenter=true&width=820&height=40&lines=%24+evaluate+vision_language_models+--controlled-baselines;%24+compress+speech_models+--fit-4gb-gpu;%24+reproduce+published_methods+--end-to-end;%24+ship+research_software+--offline-first">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2800&pause=800&color=34D399&center=true&vCenter=true&width=820&height=40&lines=%24+evaluate+vision_language_models+--controlled-baselines;%24+compress+speech_models+--fit-4gb-gpu;%24+reproduce+published_methods+--end-to-end;%24+ship+research_software+--offline-first" alt="Terminal-style typing animation">
</picture>

<a href="https://rayedriasat.github.io/"><img src="https://img.shields.io/badge/Portfolio-1F44D6?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
<a href="https://rayedriasat.github.io/files/Rayed_Riasat_Rabbi_CV.pdf"><img src="https://img.shields.io/badge/CV-PDF-18213A?style=for-the-badge&logo=readthedocs&logoColor=white" alt="CV (PDF)"></a>
<a href="mailto:rayed.rabbi@northsouth.edu"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=minutemailer&logoColor=white" alt="Email: rayed.rabbi@northsouth.edu"></a>
<a href="https://www.linkedin.com/in/rayed-riasat-rabbi/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>

<img src="assets/divider.svg" width="100%" alt="">

</div>

## ./whoami

<table>
  <tr>
    <td width="140"><b>Identity</b></td>
    <td>Senior Computer Science and Engineering undergraduate at North South University, Dhaka &middot; CGPA 3.83/4.00 &middot; 100% merit-based scholarship</td>
  </tr>
  <tr>
    <td><b>Seeking</b></td>
    <td><b>Funded MSc and PhD positions in machine learning</b>; also open to research assistant roles</td>
  </tr>
  <tr>
    <td><b>Research focus</b></td>
    <td>Multimodal reliability and evaluation &middot; interpretability and model editing &middot; efficient inference and compression &middot; speech and language models</td>
  </tr>
  <tr>
    <td><b>Recognition</b></td>
    <td>Lead-author manuscript under review &middot; <b>ICPC Asia Dhaka Regionalist</b> (2025, qualified again for 2026) &middot; <b>Best Session Performer</b>, IEB Annual Paper Meet 2025</td>
  </tr>
</table>

I study whether AI models are as reliable as their evaluations claim, and how to make them cheaper to run.
Most of my work is on vision-language and speech models: controlled baselines, independent reproductions, and results
someone else can rerun. I also ship complete software, from offline-first apps to a compressed speech translator
running on a 4&nbsp;GB laptop GPU.

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

## ./research

<sub>Code and manuscripts for unpublished work stay private until review ends. Summaries only; happy to walk prospective supervisors through the details.</sub>

<table>
  <tr>
    <th align="left" width="30%">Project</th>
    <th align="left">Question and what I did</th>
    <th align="left" width="17%">Status</th>
  </tr>
  <tr>
    <td><b>Hallucination mitigation in vision-language models</b><br><sub>Lead author &middot; NSU, with faculty co-authors</sub></td>
    <td>Do training-free fixes make a model more visually grounded, or do they mostly make it say less? I designed an evaluation protocol with controls that separate the two effects, built the experiment and analysis tooling, and ran it across multiple open models and standard benchmarks with uncertainty estimates.</td>
    <td>Under double-blind review</td>
  </tr>
  <tr>
    <td><b>Silence and padding in speech-recognition transformers</b><br><sub>Researcher &middot; collaborative research</sub></td>
    <td>Whisper-family models always encode a fixed 30-second window, so short utterances are mostly padding. I study what that silence does inside the network and am developing a training-free method that skips most of the redundant encoder computation while keeping accuracy close to the standard model, evaluated on several model sizes and tens of thousands of utterances.</td>
    <td>Manuscript in preparation</td>
  </tr>
  <tr>
    <td><b>Training-free concept erasure in vision-language models</b><br><sub>CSE498R supervised research with Dr. Shafin Rahman</sub></td>
    <td>When a weight edit claims to remove a concept, is it really gone? I reproduced a published editing method end to end on a single rented GPU, audited which weights it changes, and collected activation statistics that now inform a closed-form edit designed to keep measured capabilities.</td>
    <td>Ongoing</td>
  </tr>
  <tr>
    <td><b>Attention-guided self-correction for diffusion language models</b><br><sub>CSE499A/B capstone</sub></td>
    <td>Can a model's own attention tell it which parts of its code to fix together? I instrumented an 8-billion-parameter masked diffusion language model to read its attention during generation and combine it with code syntax to group tokens for revision.</td>
    <td>Prototype, pilot results</td>
  </tr>
  <tr>
    <td><b><a href="https://github.com/rayedriasat/Pruning-SeamlessM4T">Compressing a multilingual speech translator</a></b><br><sub>CSE465, supervised by Dr. Nabeel Mohammed &middot; team of three</sub></td>
    <td>How small can Meta's 1.8B-parameter SeamlessM4T v2 get while still translating usefully? Team result: 39.7% fewer parameters and 1.84x faster inference with 72.6% of baseline ChrF, deployed on a 4&nbsp;GB laptop GPU. My individual study pruned the speech encoder and showed why one recovery objective failed where another worked (<a href="https://github.com/rayedriasat/cse465-voice-project/blob/main/CSE465_Project_Summary_Report.md">report</a>).</td>
    <td>Completed, public</td>
  </tr>
</table>

**Papers and presentations**

- **Under review (2026).** Lead-author manuscript testing whether training-free hallucination fixes make vision-language models more grounded or only quieter. Title withheld during double-blind review.
- **In preparation (2026).** Manuscript on silence and padding inside Whisper-family speech-recognition models, with a training-free inference method.
- **Presented (2025).** **R. R. Rabbi**, J. K. Tanzim, B. Basak, M. U. Ahmed. "ScholarMate: An Offline-First Cross-Platform AI Research Workspace with Real-Time Collaboration." 6th Annual Paper Meet (APMEE), Electrical Engineering Division, Institution of Engineers, Bangladesh, December 2025. **Best Session Performer.**

<sub><b>How the research work runs:</b> smoke tests on a 4&nbsp;GB laptop GPU, larger runs on Kaggle T4s and rented RunPod GPUs
under explicit GPU-hour budgets, short ablations before big runs, artifacts synced with rclone, environments pinned with uv,
and saved logs and checksums so every reported number traces back to a run.</sub>

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

## ./recent

| When | What |
|---|---|
| 2026 | Lead-author manuscript on evaluating hallucination fixes in vision-language models is under double-blind review. |
| 2026 | Qualified for the [ICPC Asia Dhaka Regional 2026](https://icpc.global/ICPCID/26M4UKZQFUHS), my second regional in a row. |
| 2026 | Completed the AI and Society short course led by [Prof. Mor Naaman](https://tech.cornell.edu/people/mor-naaman/) of Cornell Tech. |
| 2025 | Won Best Session Performer at the IEB Annual Paper Meet (APMEE 2025) for the ScholarMate paper. |
| 2025 | Competed in the ICPC Asia Dhaka Regional with team NSU_TLE. |

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

## ./selected-work

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/Scholarmate.png" alt="ScholarMate screenshot" width="100%">
      <h3>ScholarMate</h3>
      <p><b>Offline-first AI research workspace</b> &middot; <sub>CSE299, team of four</sub></p>
      <p>Read, annotate, scan, search and discuss research papers, with every file kept in the user's own Google&nbsp;Drive:
      local Drift/SQLite cache, OCR, read-aloud, RAG chat with citations, sharing and real-time collaboration.</p>
      <p>
        <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter">
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
        <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase">
        <img src="https://img.shields.io/badge/Google%20Drive%20API-4285F4?style=flat-square&logo=googledrive&logoColor=white" alt="Google Drive API">
      </p>
      <p><b>My part:</b> project lead across the Flutter client and FastAPI backend; presented the paper at IEB APMEE 2025 (Best Session Performer); later mentored two student teams building V2.</p>
      <p><a href="https://rayedriasat.github.io/projects/scholarmate/"><b>Case study</b></a> &nbsp;&middot;&nbsp; <a href="https://github.com/rayedriasat/ScholarMate">Repository</a></p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/duplex_webapp_demo.png" alt="Duplex speech translation web app" width="100%">
      <h3>Pruning-SeamlessM4T</h3>
      <p><b>Model compression for speech translation</b> &middot; <sub>CSE465, team of three</sub></p>
      <p>Structured pruning, recovery and deployment of Meta's 1.8B-parameter SeamlessM4T&nbsp;v2, ending in a duplex
      speech-to-speech translation web app that runs on a 4&nbsp;GB laptop GPU.</p>
      <p>
        <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
        <img src="https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=000" alt="Hugging Face Transformers">
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
      </p>
      <p><b>Team result:</b> 39.7% fewer parameters, 1.84x faster, 72.6% of baseline ChrF, about 2.1&nbsp;GB VRAM.
      <b>My part:</b> compression pipeline, final multilingual notebooks, local inference and the duplex web app.</p>
      <p><a href="https://rayedriasat.github.io/projects/pruning-seamlessm4t/"><b>Case study</b></a> &nbsp;&middot;&nbsp; <a href="https://github.com/rayedriasat/Pruning-SeamlessM4T">Repository</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/logicpuzzlex.jpg" alt="LogicPuzzleX solving a Sudoku in the browser" width="100%">
      <h3>LogicPuzzleX</h3>
      <p><b>Constraint satisfaction and SAT</b> &middot; <sub>CSE440, team of four</sub></p>
      <p>A Sudoku solver that shows its reasoning: a ladder from backtracking through forward checking, MRV, LCV and arc
      consistency to a DPLL solver over CNF, with replays and plain-language explanations, running in the browser via Pyodide.</p>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
        <img src="https://img.shields.io/badge/Pyodide-654FF0?style=flat-square&logo=webassembly&logoColor=white" alt="Pyodide / WebAssembly">
        <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest">
      </p>
      <p><b>Results:</b> 23x fewer search nodes with MRV than forward checking (paired median, 1,000 puzzles); arc consistency solves 1,000/1,000 within 10&nbsp;s.
      <b>My part:</b> puzzle modelling, constraint propagation and the puzzle generator.</p>
      <p><a href="https://rayedriasat.github.io/logic-puzzle-x/"><b>Live demo</b></a> &nbsp;&middot;&nbsp; <a href="https://rayedriasat.github.io/projects/logic-puzzle-x/">Case study</a> &nbsp;&middot;&nbsp; <a href="https://github.com/rayedriasat/logic-puzzle-x">Repository</a></p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/lumina_walkthrough.gif" alt="Lumina walkthrough" width="100%">
      <h3>Lumina</h3>
      <p><b>Offline course player, PWA and desktop</b> &middot; <sub>individual project</sub></p>
      <p>Plays course folders straight from your disk with no backend or account: searchable subtitles, PDF and HTML
      lessons, Markdown notes, bookmarks, duration-weighted progress and an activity heatmap. A Tauri build runs on Windows.</p>
      <p>
        <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=000" alt="JavaScript">
        <img src="https://img.shields.io/badge/Tauri-24C8DB?style=flat-square&logo=tauri&logoColor=000" alt="Tauri">
        <img src="https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white" alt="PWA">
        <img src="https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
      </p>
      <p><b>My part:</b> designed and built the whole application. Files never leave the device (File System Access API, IndexedDB, service worker).</p>
      <p><a href="https://rayedriasat.github.io/lumina/"><b>Live app</b></a> &nbsp;&middot;&nbsp; <a href="https://rayedriasat.github.io/projects/lumina/">Case study</a> &nbsp;&middot;&nbsp; <a href="https://github.com/rayedriasat/lumina">Repository</a></p>
    </td>
  </tr>
</table>

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

## ./live-demos

Static apps on GitHub Pages; they run entirely in your browser.

| Demo | What it is | My role |
|---|---|---|
| [Lumina](https://rayedriasat.github.io/lumina/) | Offline course player for local video folders, with notes, bookmarks, searchable subtitles and progress tracking. | Individual project |
| [LogicPuzzleX](https://rayedriasat.github.io/logic-puzzle-x/) | Sudoku solver that runs Python in the browser and replays how each search strategy reasons. | Team of four, CSE440 |
| [RDS2 Simulator](https://rayedriasat.github.io/rds2simulator/) | Searchable NSU course offerings with seat counts, starred courses, a change tracker and routine generation. | Primary developer |
| [PyTorch course reader](https://rayedriasat.github.io/pytorch-zerotomastery/) | Progress tracking, highlights, drawing annotations and import/export layered on Daniel Bourke's PyTorch course. Course content by Daniel Bourke. | Reader features only |
| [NSU Debate Club recruitment](https://rayedriasat.github.io/NSUDC-recruitment-2025-website/) | Recruitment site; I connected its registration form to Google Forms and restyled the landing page. | Contributor |

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

## ./more-builds

<table>
  <tr>
    <th align="left" width="24%">Project</th>
    <th align="left" width="46%">What it does</th>
    <th align="left" width="30%">My part</th>
  </tr>
  <tr>
    <td><a href="https://github.com/rayedriasat/intelligent_task_planner">KajBuzz</a><br><sub>Django &middot; HTMX &middot; MySQL</sub></td>
    <td>Academic task planner that places assignments into free time by priority, deadline and estimated effort, flags overload, and syncs with Google Calendar and Canvas LMS.</td>
    <td>Lead developer: scheduling engine, integrations and most of the interface; two collaborators contributed smaller changes.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/rayedriasat/StudyManager">Syncora (StudyManager)</a><br><sub>React Native &middot; Expo &middot; Supabase</sub></td>
    <td>Student task manager combining manual tasks, Canvas LMS and Google Calendar.</td>
    <td>Team of four, CSE323. Canvas setup and data retrieval; progress report with a 90-day heatmap and PDF export.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/rayedriasat/android-tv-makeover">Android TV Makeover</a><br><sub>Java &middot; Android SDK &middot; ADB</sub></td>
    <td>A Wi-Fi phone remote with PIN pairing, plus live news and weather cards on the home screen of a cleaned-up Android TV box.</td>
    <td>The remote, glance cards and device-specific cleanup, built on <a href="https://github.com/Gathin23/cleanyourtv">cleanyourtv</a> by Gathin23 (debloat procedure and launcher are theirs).</td>
  </tr>
  <tr>
    <td><a href="https://github.com/rayedriasat/bconnect">BloodConnect</a><br><sub>PHP &middot; MySQL &middot; Leaflet</sub></td>
    <td>Blood-donation platform matching donors to requests by blood type, availability, urgency and distance, with appointments and messaging.</td>
    <td>Developer</td>
  </tr>
  <tr>
    <td><a href="https://github.com/rayedriasat/Rays_mpv_conf">MPV configuration and automation</a><br><sub>Lua &middot; PowerShell</sub></td>
    <td>Resume, playlist memory and one-key subtitle search that verifies title, season and episode before downloading.</td>
    <td>Individual</td>
  </tr>
  <tr>
    <td><a href="https://github.com/rayedriasat/rds2tg">rds2tg</a> &middot; <a href="https://github.com/rayedriasat/vjudge-transfer">vjudge-transfer</a><br><sub>Python &middot; Selenium &middot; Telegram Bot API</sub></td>
    <td>A Telegram bot for NSU course, faculty, section and schedule queries, and a Selenium script that archives contest solutions locally with resumable runs.</td>
    <td>Individual</td>
  </tr>
</table>

<sub>Also in the archive: <a href="https://github.com/rayedriasat/clothStore-Manager">clothStore-Manager</a> (Java Swing, team coursework),
<a href="https://github.com/rayedriasat/PyModoro">PyModoro</a>,
<a href="https://github.com/rayedriasat/TurtleRoadCrossGame">TurtleRoadCrossGame</a>,
<a href="https://github.com/rayedriasat/cse115project">cse115project</a> (bank management in C).</sub>

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

## ./stack

<div align="center">

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=000)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Lua](https://img.shields.io/badge/Lua-2C2D72?style=for-the-badge&logo=lua&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

**Machine learning and research**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Transformers](https://img.shields.io/badge/Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=000)
![LoRA / DoRA](https://img.shields.io/badge/LoRA%20%2F%20DoRA-FF9D00?style=for-the-badge&logo=huggingface&logoColor=000)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**Compute and experiment infrastructure**

![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)
![RunPod](https://img.shields.io/badge/RunPod-7C3AED?style=for-the-badge)
![Vast.ai](https://img.shields.io/badge/Vast.ai-00A3A3?style=for-the-badge)
![Hugging Face Hub](https://img.shields.io/badge/HF%20Hub-FFD21E?style=for-the-badge&logo=huggingface&logoColor=000)
![uv](https://img.shields.io/badge/uv-DE5FE9?style=for-the-badge&logo=uv&logoColor=white)
![rclone](https://img.shields.io/badge/rclone-3F79B9?style=for-the-badge&logo=rclone&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=000)

**Applications and data**

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React%20Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tauri](https://img.shields.io/badge/Tauri-24C8DB?style=for-the-badge&logo=tauri&logoColor=000)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)

</div>

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

## ./certificates

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>CS50x</h3>
      <p><b>Harvard University</b>, 2025</p>
      <img src="assets/CS50x%20cert.png" alt="CS50x certificate" width="100%">
      <p><a href="https://cs50.harvard.edu/certificates/e34a2ad2-10c6-4dba-b480-3309c36df920">Verify certificate</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>Supervised Machine Learning</h3>
      <p><b>DeepLearning.AI &middot; Stanford Online</b>, 2025</p>
      <img src="assets/Supervised%20ML%20cert.png" alt="Supervised Machine Learning certificate" width="100%">
      <p><a href="https://coursera.org/verify/CABAIJ27871G">Verify certificate</a></p>
    </td>
  </tr>
</table>

<sub>Also: AI and Society short course led by Prof. Mor Naaman, Cornell Tech (2026), and the APMEE 2025 certificate of presentation.
All six certificates are on the <a href="https://rayedriasat.github.io/#certificates">portfolio</a>.</sub>

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

## ./github-pulse

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/stats-light.svg">
  <img src="assets/stats-dark.svg" alt="GitHub at a glance: public repositories, stars, forks and language mix" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=rayedriasat&hide_border=true&background=00000000&ring=34D399&fire=22D3EE&currStreakLabel=34D399&currStreakNum=E6EDF3&sideLabels=A8BACD&sideNums=A8BACD&dates=6B8299&stroke=1E3A4A">
  <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=rayedriasat&hide_border=true&background=00000000&ring=047857&fire=0369A1&currStreakLabel=047857&currStreakNum=0B1B2B&sideLabels=41566B&sideNums=41566B&dates=64798F&stroke=D5DEE6">
  <img src="https://streak-stats.demolab.com?user=rayedriasat&hide_border=true&background=00000000&ring=34D399&fire=22D3EE&currStreakLabel=34D399&currStreakNum=E6EDF3&sideLabels=A8BACD&sideNums=A8BACD&dates=6B8299&stroke=1E3A4A" alt="GitHub commit streak" height="180">
</picture>

<sub>The card above is generated from the GitHub API by
<a href="scripts/generate_profile_stats.py"><code>scripts/generate_profile_stats.py</code></a> and committed to this repo,
so it never depends on a third-party widget staying online.</sub>

</div>

<!-- ./contribution-snake ---------------------------------------------------

The "Refresh profile" workflow publishes a snake animation of this
contribution graph to the `output` branch. That branch does not exist until
the workflow has run once, so this block stays commented out to avoid a
broken image.

To turn it on: merge to `main`, open Actions -> "Refresh profile" -> Run
workflow, then delete the two comment markers around the block below.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rayedriasat/rayedriasat/output/snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/rayedriasat/rayedriasat/output/snake-light.svg">
  <img src="https://raw.githubusercontent.com/rayedriasat/rayedriasat/output/snake-dark.svg" alt="Snake eating my contribution graph" width="100%">
</picture>

</div>

-------------------------------------------------------------------------- -->

<div align="center">

<img src="assets/divider.svg" width="100%" alt="">

<b>Looking for funded MSc and PhD positions in machine learning.</b><br>
<sub>Full portfolio, research summaries and CV: <a href="https://rayedriasat.github.io/">rayedriasat.github.io</a></sub>

<br><br>

<a href="mailto:rayed.rabbi@northsouth.edu"><img src="https://img.shields.io/badge/Email%20me-D14836?style=for-the-badge&logo=minutemailer&logoColor=white" alt="Email me: rayed.rabbi@northsouth.edu"></a>
<a href="https://rayedriasat.github.io/files/Rayed_Riasat_Rabbi_CV.pdf"><img src="https://img.shields.io/badge/Download%20CV-18213A?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Download CV"></a>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://komarev.com/ghpvc/?username=rayedriasat&style=flat-square&color=34D399&label=Profile+views">
  <source media="(prefers-color-scheme: light)" srcset="https://komarev.com/ghpvc/?username=rayedriasat&style=flat-square&color=047857&label=Profile+views">
  <img src="https://komarev.com/ghpvc/?username=rayedriasat&style=flat-square&color=34D399&label=Profile+views" alt="Profile views">
</picture>

</div>
