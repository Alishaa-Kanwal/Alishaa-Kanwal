<div align="center">

<a href="https://alishaa-kanwal.github.io"><img src="assets/banner.svg" width="100%" alt="Alisha Kanwal, AI engineer in Lahore: generative AI, AI agents, RAG, LangGraph, voice AI"></a>

<img src="assets/typing.svg" width="720" alt="Building multi-agent systems with LangGraph; voice agents that answer real phone calls; RAG grounded in your own data; shipping AI that holds up in production">

<br><br>

<a href="#about-me"><img src="assets/nav-about.svg" height="34" alt="About"></a>
<a href="#tech-stack"><img src="assets/nav-stack.svg" height="34" alt="Stack"></a>
<a href="#github-metrics"><img src="assets/nav-metrics.svg" height="34" alt="Metrics"></a>
<a href="#featured-projects"><img src="assets/nav-projects.svg" height="34" alt="Projects"></a>
<a href="#experience"><img src="assets/nav-experience.svg" height="34" alt="Experience"></a>
<a href="#lets-connect"><img src="assets/nav-connect.svg" height="34" alt="Connect"></a>

<br><br>

<img src="https://img.shields.io/github/followers/Alishaa-Kanwal?label=FOLLOWERS&style=flat-square&labelColor=0a0a0a&color=b4ff39&logo=github&logoColor=white" alt="Followers">
<img src="https://komarev.com/ghpvc/?username=Alishaa-Kanwal&label=PROFILE%20VIEWS&color=b4ff39&style=flat-square" alt="Profile views">
<img src="https://img.shields.io/badge/BASED_IN-LAHORE,_PK-b4ff39?style=flat-square&labelColor=0a0a0a" alt="Based in Lahore, Pakistan">

</div>

<br>

## About me

<table width="100%">
<tr>
<td width="58%" valign="top">

I'm an **AI engineer** who builds agentic systems for real businesses: **multi-agent orchestration on LangGraph**, **voice agents that answer live phone lines**, and **retrieval grounded in a client's own data**.

I've shipped production work across **healthcare, e-commerce and recruitment**, first at Thorvix and now as a freelancer. Most of my time goes into the unglamorous part: state, fallbacks, safety checks and evaluation, so the system still behaves at 3 a.m.

```python
class AlishaKanwal:
    role     = "AI Engineer"
    based_in = "Lahore, Pakistan"
    focus    = ["Multi-agent systems", "Voice AI", "RAG", "LLM reliability"]
    stack    = {"agents": "LangGraph", "api": "FastAPI",
                "memory": "Redis",     "voice": "Vapi.ai"}

    def principle(self):
        return "Ship it, then make it survive production."
```

</td>
<td width="42%" valign="top" align="center">

<img src="assets/stats.svg" width="100%" alt="About 70% faster query resolution on ShopMind; 80% less manual support work; about 90% output consistency on multi-intent tests; 1M healthcare rows modelled">

</td>
</tr>
</table>

### How I build

```mermaid
flowchart LR
    A([Problem]) --> B[Agent design<br/>LangGraph]
    B --> C[Tools + RAG<br/>FAISS · Pinecone]
    C --> D[Guardrails<br/>+ evals]
    D --> E[Ship<br/>FastAPI · Docker]
    E --> F([Monitor + iterate])
    F -.-> B
    classDef box fill:#0a0a0a,stroke:#b4ff39,color:#f4f4ef,stroke-width:1.5px;
    classDef pill fill:#b4ff39,stroke:#b4ff39,color:#0a0a0a;
    class B,C,D,E box;
    class A,F pill;
```

<br>

## Tech stack

<img src="assets/toolkit.svg" width="100%" alt="LangGraph, LangChain, RAG, FAISS, Pinecone, OpenAI, FastAPI, Vapi.ai, Azure STT/TTS, WebSockets, n8n, Redis, PostgreSQL, PyTorch, XGBoost, scikit-learn, Hugging Face, Docker, AWS, Azure">

<table width="100%">
<tr>
<td width="50%" valign="top">

**Agents & LLMs**

`LangGraph` `LangChain` `OpenAI API` `GPT-4o` `RAG` `Prompt engineering` `Hugging Face` `Open-source LLMs`

**Machine learning**

<img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,sklearn&theme=dark" alt="Python, PyTorch, TensorFlow, scikit-learn">

`XGBoost` `spaCy` `NLTK` `Pandas` `NumPy` `Plotly / Dash`

**Voice & automation**

`Vapi.ai` `Azure STT/TTS` `WebSockets` `n8n` `GoHighLevel` `WhatsApp Business API`

</td>
<td width="50%" valign="top">

**Backend & data**

<img src="https://skillicons.dev/icons?i=fastapi,flask,postgres,mysql,redis&theme=dark" alt="FastAPI, Flask, PostgreSQL, MySQL, Redis">

`FAISS` `Pinecone` `REST` `Async endpoints`

**Cloud & tools**

<img src="https://skillicons.dev/icons?i=aws,azure,docker,git,github,linux&theme=dark" alt="AWS, Azure, Docker, Git, GitHub, Linux">

`CI/CD` `Railway`

**Safety & reliability**

`Crisis screening` `Escalation protocols` `HIPAA-aware logging` `Graceful degradation`

</td>
</tr>
</table>

<br>

## GitHub metrics

<div align="center">

<img src="https://streak-stats.demolab.com?user=Alishaa-Kanwal&background=0A0A0A&border=222221&stroke=222221&ring=B4FF39&fire=B4FF39&currStreakNum=F4F4EF&sideNums=F4F4EF&currStreakLabel=B4FF39&sideLabels=8C8C86&dates=8C8C86&border_radius=12" height="160" alt="GitHub streak">
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Alishaa-Kanwal&layout=compact&langs_count=8&bg_color=0a0a0a&title_color=b4ff39&text_color=f4f4ef&border_color=222221&border_radius=12" height="160" alt="Top languages">

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Alishaa-Kanwal&bg_color=0a0a0a&color=f4f4ef&title_color=b4ff39&line=b4ff39&point=f4f4ef&area=true&area_color=b4ff39&hide_border=true&radius=12" width="100%" alt="Contribution activity graph">

</div>

<br>

## Featured projects

<sub>Most of my work is client-owned, so the code is private. The case studies live on my <a href="https://alishaa-kanwal.github.io">portfolio</a>.</sub>

<table width="100%">
<tr>
<td width="50%" valign="top">

<a href="https://alishaa-kanwal.github.io/#work"><img src="assets/cover-01.svg" width="100%" alt="ShopMind: about 70% faster resolution"></a>

#### ShopMind · multi-agent e-commerce ops

Six LangGraph agents handle orders, inventory, billing, refunds, support and recommendations **in parallel**, sharing state through Redis. An orchestrator resolves conflicts between them.

`LangGraph` `LangChain` `Redis` `FastAPI`

</td>
<td width="50%" valign="top">

<a href="https://alishaa-kanwal.github.io/#work"><img src="assets/cover-02.svg" width="100%" alt="Voice AI patient registration: zero audio files stored"></a>

#### Voice AI patient registration

A phone agent that answers **real inbound calls**, registers patients by talking to them, and validates every field live. HIPAA-aware: no audio is ever stored.

`Vapi.ai` `GPT-4o-mini` `FastAPI` `PostgreSQL` `Railway`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://alishaa-kanwal.github.io/#work"><img src="assets/cover-03.svg" width="100%" alt="VoxHire: live full-duplex voice"></a>

#### VoxHire · AI interviewer

Reads the candidate's CV, then runs a **spoken interview** with questions generated for that person and role. Speech flows both ways over WebSockets.

`LangChain` `GPT-4o` `WebSockets` `STT/TTS`

</td>
<td width="50%" valign="top">

<a href="https://alishaa-kanwal.github.io/#work"><img src="assets/cover-04.svg" width="100%" alt="WhatsApp agent: about 40% more engagement"></a>

#### Brand-trained WhatsApp agent

A support agent on WhatsApp that speaks in the brand's voice. Replies went from **hours to seconds**, around the clock.

`n8n` `LangChain` `WhatsApp Business API`

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://alishaa-kanwal.github.io/#work"><img src="assets/cover-05.svg" width="100%" alt="Readmission risk: 1M rows modelled"></a>

#### Readmission risk prediction

XGBoost on a **1M-row** healthcare dataset flags high-risk patients, and a live Dash dashboard shows clinicians where to step in.

`XGBoost` `scikit-learn` `Dash` `Flask` `Plotly`

</td>
<td width="50%" valign="top">

<a href="https://alishaa-kanwal.github.io"><img src="assets/cover-06.svg" width="100%" alt="Full case studies on alishaa-kanwal.github.io"></a>

#### Want the details?

Architecture notes, the numbers behind them, and an interactive orchestration trace are all on my site.

<a href="https://alishaa-kanwal.github.io"><img src="https://img.shields.io/badge/OPEN_PORTFOLIO-b4ff39?style=flat-square&labelColor=0a0a0a" alt="Open portfolio"></a>

</td>
</tr>
</table>

<br>

## Experience

<img src="assets/experience.svg" width="100%" alt="Freelance agentic AI engineer, 2024 to now. AI engineer at Thorvix, 2025 to September 2026. Machine learning intern at Digital Empowerment Network, 2024. B.Sc. Artificial Intelligence, Superior University, Lahore.">

<br>

## Let's connect

<div align="center">

<a href="https://alishaa-kanwal.github.io"><img src="assets/btn-portfolio.svg" height="44" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/alisha-kanwal-5117092a0"><img src="assets/btn-linkedin.svg" height="44" alt="LinkedIn"></a>
<a href="mailto:alisha.kanwal.official@gmail.com"><img src="assets/btn-email.svg" height="44" alt="Email"></a>
<a href="https://alishaa-kanwal.github.io/Alisha_Kanwal_AI_Engineer.pdf"><img src="assets/btn-resume.svg" height="44" alt="Résumé (PDF)"></a>

<br><br>

<i>Got a workflow that should run itself? I'd like to hear about it.</i>

<br><br>

<img src="assets/footer-wave.svg" width="100%" alt="Thanks for stopping by">

</div>
