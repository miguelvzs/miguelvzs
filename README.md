<div align="center">

<img src="assets/banner-readme.png" width="100%" alt="Miguel Vaz: full stack developer and AI engineering"/>

<a href="https://miguelvaz.io"><img src="https://img.shields.io/badge/portfolio-0a2541?style=for-the-badge&logo=vercel&logoColor=cfe2fa" alt="Portfolio"/></a>
<a href="https://miguelvaz.io/cv/miguel-vaz-cv-en.pdf"><img src="https://img.shields.io/badge/cv-0a2541?style=for-the-badge&logo=readdotcv&logoColor=cfe2fa" alt="CV"/></a>
<a href="https://linkedin.com/in/miguelvzs"><img src="https://img.shields.io/badge/linkedin-0a2541?style=for-the-badge&logo=linkedin&logoColor=cfe2fa" alt="LinkedIn"/></a>
<a href="mailto:miguelsouza7970@gmail.com"><img src="https://img.shields.io/badge/email-0a2541?style=for-the-badge&logo=gmail&logoColor=cfe2fa" alt="Email"/></a>

</div>

<br/>

I'm a full stack developer at Enviagora, in Extrema, Brazil, where I'm part of the team building EnviaMind: one platform for HR, operations, the gatehouse, finance and leadership, running on Google Cloud with Terraform. I take systems from the first conversation with the people who will use them to production: data model, API, interface, cloud, deploy and the AI pieces in between. Before software I worked in manufacturing R&D and operations, so I tend to build for the people on the floor, not for the demo.

Outside work I have two products in beta, [Morada](https://getmorada.app) and [Studoo](https://hellostudoo.com.br), I run [Vell](https://velldigital.com.br), my software house, and I build for CRIE, the APAE of Extrema.

<br/>

## What I work on

<table>
<tr>
<td width="50%" valign="top">

**Product engineering**<br/>
TypeScript end to end: Next.js and React on the web, Expo and React Native on mobile, Node.js with Fastify or Express on the back, PostgreSQL with Prisma underneath. Accessible interfaces (WCAG AA), role-based access, audit trails.

</td>
<td width="50%" valign="top">

**Cloud and delivery**<br/>
Google Cloud with Terraform: Cloud Run, private-IP Cloud SQL, Secret Manager, load balancing. CI/CD on GitHub Actions with Workload Identity Federation, secret scanning and approval-gated production deploys. I led the migration of Enviagora's HR Hub to Cloud Run: full rehearsal in QA, row counts and checksums, and a cutover of about 45 minutes with rollback ready.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Applied AI**<br/>
Model output becomes an action only with proof: a Zod contract, the source excerpt, a confidence threshold and a person's approval. In Enviagora's meeting recorder, an agent proposes commitments anchored to the transcript and they become ClickUp tasks only after approval; picking the model by benchmark took the word error rate from 13.4% to 7.6%. Streaming transcription, document OCR, vision, MCP servers. Claude, Gemini and GPT through Vertex AI and OpenRouter.

</td>
<td width="50%" valign="top">

**Data and security**<br/>
PostgreSQL modeled in raw, trusted and refined layers, row-level security, server-side RBAC and outbox-based integrations. Secrets only in a secret manager, no direct access to production data, LGPD from the first spec, and only fictional data in repositories that touch people's records.

</td>
</tr>
</table>

<br/>

## How I work

- **Spec before code.** Every delivery starts with a spec and a first slice with acceptance criteria. Decisions go into ADRs; anything not decided yet is written down as open instead of becoming a guess.
- **Whoever builds doesn't review.** I build with agents (Claude Code, Cursor) and someone else reviews: another person, or an agent from a different model family. The tests are the contract: Studoo runs 1,587 automated tests in CI, and Morada's API has more than 1,100.
- **Production with a way back.** Deploys only with approval and no static keys; migrations rehearsed in QA with rollback ready.
- **A method I can reuse.** Nine skills (spec, frontend refactor, user journeys, security, release, agent coordination and more) that the agents and I follow across EnviaMind, Vell and Morada. [Read how it works](https://miguelvaz.io/artigos/metodo-miguel/en/).

<br/>

## Projects

<table>
<tr>
<td width="50%" valign="top">

**[Morada](https://getmorada.app)** <sub>· public beta · [join the beta](https://getmorada.app/beta) · [case](https://miguelvaz.io/#morada)</sub><br/>
App for immigrants: a real balance that leaves out money still to receive or to pay, a guide to immigration paperwork with deadlines, and a monthly finance summary. Planned for Spain, Portugal, Ireland and the United States, in Portuguese, Spanish and English. My own product, from app to deploy. Balance and totals are computed only on the server, and the app carries no database secrets. On TestFlight since Oct 26, 2026.<br/>
<sub>Expo · React Native · Next.js · Zod · Prisma · PostgreSQL</sub>

</td>
<td width="50%" valign="top">

**[Studoo](https://hellostudoo.com.br)** <sub>· beta · [demo](https://app.hellostudoo.com.br) · [code](https://github.com/team-ponto-virgula/studoo-hack-brasil) · [3-min video](https://youtu.be/lGHuugtIjQU)</sub><br/>
A photo of your notebook, a PDF or just a topic becomes a path of short lessons that cite the page they came from. Get an exercise wrong and the AI finds where your reasoning went off and builds a 3-step bridge; at the end you explain the lesson to Stu, by text or voice. Built with the Ponto e Vírgula team and Julio Akamine for Hack Brasil 2026, Access to Education track. On web, Android and iPhone, free and without signing up.<br/>
<sub>Next.js · Expo · React Native · PostgreSQL · OpenAI</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Quebra-Gelo](https://github.com/JulioAkaminee/devday-hackathon)** <sub>· 1st place of 25 teams · [demo](https://quebra-gelo.julioakamine.com) · [case](https://miguelvaz.io/#quebra-gelo)</sub><br/>
Won the OpenAI DevDay Exchange Community Hackathon in São Paulo, run by the OpenAI Codex Ambassadors. Built in one day with Julio Akamine. A virtual pet that only moves forward when you meet someone at the event for real: show your QR or 4-letter code, the other person enters it, and the meeting counts for both. The game engine is a pure function, (state, action) → state, and the core runs without AI on purpose.<br/>
<sub>TypeScript · Vite · Three.js · Express · QR codes</sub>

</td>
<td width="50%" valign="top">

**[Vell](https://velldigital.com.br)** <sub>· my software house · [case](https://miguelvaz.io/#vell)</sub><br/>
Website previews built for each business by a team of AI agents, with four points where I decide: target and direction, draft, final version and sending. Automated QA fails anything under 16 px text, 44 px targets or AA contrast, or over 2.5 s of LCP, and an independent reviewer approves only with every criterion at 8.5 or higher. Nothing is made up: prices, ratings and hours only go in with a source. On the public site, the client sees three versions of their site before paying.

</td>
</tr>
</table>

### AI and automation

<table>
<tr>
<td width="50%" valign="top">

**[validador-registros-tabulares](https://github.com/miguelvzs/validador-registros-tabulares)** <sub>· [try it](https://miguelvaz.io/#demo)</sub><br/>
Validates order spreadsheets against business rules written in YAML, with no AI. An agent rereads only the rejects and recovers what can be deduced, never inventing customer, SKU, ID or deadline. Same core as CLI, FastAPI and MCP server. 5 of 10 rejects recovered in the sample batch, in under 1 s.<br/>
<sub>Python · FastAPI · Pandas · Claude · MCP</sub>

</td>
<td width="50%" valign="top">

**[pipeline-tendencia-conteudo](https://github.com/miguelvzs/pipeline-tendencia-conteudo)**<br/>
Trend to post with no human in between: reads Google Trends Brazil, refuses politics, tragedy, real people and brands, writes the copy, creates the art, builds a 9:16 video and publishes to TikTok with the AI label. 82 s from signal to confirmed post in a measured run.<br/>
<sub>Python · FastAPI · Claude · n8n · Docker · Fly.io</sub>

</td>
</tr>
</table>

### Social impact and open tools

- **[CRIE / APAE of Extrema website](https://crieextrema.vercel.app)** · [code](https://github.com/miguelvzs/site-crie) · Institutional site for a center that has served people with disabilities since 1991. WCAG 2.1 AA as a requirement: font and contrast controls, VLibras, no carousel, and a honeypot instead of a captcha. <sub>Next.js · TypeScript · Tailwind CSS · MDX</sub>
- **[CRIE request tracking system](https://github.com/Team-Cortex/sistema-demandas-crie)** · IFSP extension project, team of five. I took the back end: REST API with Flask, PostgreSQL and Alembic migrations. Only fictional data in the repository, since the institution serves minors. <sub>Python · Flask · PostgreSQL · React · Docker</sub>
- **[POO Visual](https://poo-visual.vercel.app)** · [code](https://github.com/miguelvzs/poo-visual) · Study site for object-oriented programming with Python running in the browser through Pyodide: lessons, graded exercises, a quiz and notes, with nothing to install. <sub>Pyodide · JavaScript · Vercel</sub>

<sub>Also: [assistente-estudos](https://github.com/miguelvzs/assistente-estudos) · [Toca Aí, terminal music player](https://github.com/miguelvzs/player-musicas-terminal) · [portfolio](https://github.com/miguelvzs/portfolio)</sub>

<br/>

## Writing

- [How I migrated the HR Hub to Google Cloud](https://miguelvaz.io/artigos/migracao-cloud-run/en/): Terraform, private-IP Cloud SQL, deploys with no static key, and what the cutover protocol doesn't prove.
- [AI in production with proof: anchors, benchmarks and human gates](https://miguelvaz.io/artigos/ia-em-producao-com-prova/en/): how a model's output only becomes an action with proof.
- [The Miguel Method: 9 reusable skills across EnviaMind, Vell and Morada](https://miguelvaz.io/artigos/metodo-miguel/en/): the smallest useful combination of methods for each delivery.

<sub>Each article is also in Portuguese and Spanish.</sub>

<br/>

## Stack

<img src="https://skillicons.dev/icons?i=ts,react,next,nodejs,express,python,fastapi,flask,postgres,prisma,tailwind,vite,threejs,docker,terraform,gcp,vercel,githubactions,git&perline=19" />

| Area | Tools |
|---|---|
| **Languages** | TypeScript, JavaScript, Python, SQL, C# |
| **Front end** | React, Next.js, Tailwind CSS, TanStack Query, Expo, React Native, three.js |
| **Back end** | Node.js, Fastify, Express, FastAPI, Flask, Prisma, Drizzle, Zod |
| **Data** | PostgreSQL, Cloud SQL, SQLite, Redis |
| **Cloud and ops** | Google Cloud, Terraform, Docker, GitHub Actions, Vercel, Fly.io |
| **AI** | Vertex AI, Anthropic API, OpenAI API, OpenRouter, AI SDK, MCP, Gemini Live |
| **Quality** | Vitest, Playwright, ESLint, accessibility (WCAG AA) |

<br/>

## Background

- **Recognition:** 1st place, OpenAI DevDay Exchange Community Hackathon, São Paulo, 2026 (25 teams) · SAGA SENAI Ambassador, Innovation Projects, 2026 · gold and silver medals at the Brazilian Astronomy and Astronautics Olympiad, 2021–2022
- **Education:** Systems Analysis and Development at IFSP (in progress) · Systems Development Technician at SENAI · mechanical drafting and electromechanical maintenance
- **Before software:** R&D at Soft Film, apprenticeships at Hutchinson and Panasonic

<br/>

<div align="center">

<img src="https://github-readme-stats-fmvini.vercel.app/api?username=miguelvzs&show_icons=true&hide_border=true&hide_title=true&bg_color=0a2541&icon_color=8fc0ff&text_color=cfe2fa&cache_seconds=86400" height="150"/>
<img src="https://github-readme-stats-fmvini.vercel.app/api/top-langs/?username=miguelvzs&layout=compact&hide_border=true&hide_title=true&bg_color=0a2541&text_color=cfe2fa&cache_seconds=86400" height="150"/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a2541,50:103659,100:174a72&height=100&section=footer" width="100%"/>

</div>
