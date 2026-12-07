<div align="center">

<img src="assets/banner-readme.png" width="100%" alt="Miguel Vaz: full stack developer and AI engineering"/>

<a href="https://miguelvaz.io"><img src="https://img.shields.io/badge/portfolio-0a2541?style=for-the-badge&logo=vercel&logoColor=cfe2fa" alt="Portfolio"/></a>
<a href="https://linkedin.com/in/miguelvzs"><img src="https://img.shields.io/badge/linkedin-0a2541?style=for-the-badge&logo=linkedin&logoColor=cfe2fa" alt="LinkedIn"/></a>
<a href="mailto:miguelsouza7970@gmail.com"><img src="https://img.shields.io/badge/email-0a2541?style=for-the-badge&logo=gmail&logoColor=cfe2fa" alt="Email"/></a>

</div>

<br/>

I'm a full stack developer from Extrema, Brazil. I take systems from the first conversation with the people who will use them to production: data model, API, interface, cloud, deploy and the AI pieces in between. Before software I worked in manufacturing R&D and operations, so I tend to build for the people on the floor, not for the demo.

<br/>

## What I work on

<table>
<tr>
<td width="50%" valign="top">

**Product engineering**<br/>
TypeScript end to end: Next.js and React on the front, Node.js with Fastify or Express on the back, PostgreSQL with Prisma underneath. Accessible interfaces (WCAG AA), role-based access, audit trails.

</td>
<td width="50%" valign="top">

**Cloud and delivery**<br/>
Google Cloud with Terraform: Cloud Run, Cloud SQL, Secret Manager, load balancing. CI/CD on GitHub Actions with Workload Identity Federation, secret scanning, QA on every merge and gated production deploys. Production database migrations with rehearsal, checksums and rollback.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Applied AI**<br/>
LLM pipelines that hold up in production: structured output validated with Zod, answers anchored to their source to catch hallucinations, a second model reviewing the first, confidence thresholds with human approval, and models picked by blind evaluation. Streaming transcription, document OCR, vision, MCP servers. Claude, Gemini and GPT through Vertex AI and OpenRouter.

</td>
<td width="50%" valign="top">

**Data and security**<br/>
PostgreSQL modeled in raw, trusted and refined layers, row-level security and outbox-based integrations. Secrets only in a secret manager, no direct access to production data, LGPD from the first spec.

</td>
</tr>
</table>

<br/>

## How I work

- **Spec before code.** Product, scope and security written in markdown first; decisions recorded as ADRs; open questions stay open instead of becoming guesses.
- **Tests as the contract.** Vitest and Playwright. Studoo runs 1,587 automated tests in CI, and Morada's API has more than 1,100.
- **AI agents in the loop, with guardrails.** I build with Claude Code and Cursor; the spec, the tests and code review decide what ships.

<br/>

## Projects

<table>
<tr>
<td width="50%" valign="top">

**[Quebra-Gelo](https://github.com/JulioAkaminee/devday-hackathon)** <sub>· 1st place, OpenAI DevDay Exchange Community Hackathon · [demo](https://quebra-gelo.julioakamine.com)</sub><br/>
Won first place out of 25 teams at the OpenAI DevDay Exchange Community Hackathon in São Paulo, run by the OpenAI Codex Ambassadors. Built in one day with Julio Akamine. A virtual pet that only moves forward when you meet someone at the event for real: you show a 4-letter code or QR, the other person enters it, and the meeting counts for both. Progress is saved on the server chapter by chapter and feeds a live board for the organizers. The game engine is a pure function, (state, action) → state, and the core runs without AI on purpose.<br/>
<sub>TypeScript · Vite · Three.js · Express · QR codes</sub>

</td>
<td width="50%" valign="top">

**[Morada](https://getmorada.app)** <sub>· public beta · [getmorada.app/beta](https://getmorada.app/beta)</sub><br/>
Mobile app for immigrants: money, who owes you, goals, document deadlines and a city community, in Portuguese, Spanish and English. Public beta on TestFlight since 26/10/2026; the API has more than 1,100 tests.<br/>
<sub>Expo · React Native · Next.js · Prisma · PostgreSQL</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Studoo](https://hellostudoo.com.br)** <sub>· beta · built with the Ponto e Vírgula team · [demo](https://app.hellostudoo.com.br)</sub><br/>
Study app for people who learn alone on their phone. Type a topic or send a photo of your notebook, a PDF, a DOCX or a CSV, and get a path of short lessons that quote the passage and the page they came from. When you get an exercise wrong, the AI finds where your reasoning went off and builds a 3-step bridge: another way to explain it, a new example and a challenge. At the end you explain the lesson to Stu, by text or voice, and get feedback in four parts. Made for Hack Brasil 2026, Access to education track, with Julio Akamine. On web, Android and iPhone; 1,587 automated tests in CI.<br/>
<sub>Next.js · Expo · React Native · PostgreSQL · OpenAI</sub>

</td>
<td width="50%" valign="top">

**[Vell](https://velldigital.com.br)** <sub>· my software house</sub><br/>
Website previews built for each business by a team of AI agents, with four points where I decide: target and direction, draft, final version and sending. Automatic QA fails anything under 16 px text, 44 px targets, AA contrast or the LCP budget, and an independent reviewer approves only with every criterion at 8.5 or higher. Previews are shared by link with `noindex`.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[validador-registros-tabulares](https://github.com/miguelvzs/validador-registros-tabulares)**<br/>
Validates spreadsheet records against business rules; an LLM agent rereads the rejects and recovers what it can. Exposed as an MCP server.<br/>
<sub>Python · FastAPI · Pandas · Claude · MCP</sub>

</td>
<td width="50%" valign="top">

**[pipeline-tendencia-conteudo](https://github.com/miguelvzs/pipeline-tendencia-conteudo)**<br/>
Trend to post with no human in the loop: signal capture, AI triage, art and video generation, TikTok publishing.<br/>
<sub>Python · Claude · Docker · Fly.io</sub>

</td>
</tr>
</table>

<sub>Also: [site-crie](https://github.com/miguelvzs/site-crie) · [portfolio](https://github.com/miguelvzs/portfolio)</sub>

<br/>

## Stack

<img src="https://skillicons.dev/icons?i=ts,react,next,nodejs,express,python,fastapi,postgres,prisma,tailwind,vite,threejs,docker,gcp,vercel,githubactions,git&perline=17" />

| Area | Tools |
|---|---|
| **Languages** | TypeScript, JavaScript, Python, SQL, C# |
| **Front end** | React, Next.js, Tailwind CSS, TanStack Query, Expo, three.js |
| **Back end** | Node.js, Fastify, Express, FastAPI, Prisma, Drizzle, Zod |
| **Data** | PostgreSQL, Cloud SQL, Redis |
| **Cloud and ops** | Google Cloud, Terraform, Docker, GitHub Actions, Vercel, Fly.io |
| **AI** | Vertex AI, Anthropic API, OpenRouter, AI SDK, MCP, Gemini Live |
| **Quality** | Vitest, Playwright, ESLint, accessibility (WCAG AA) |

<br/>

## Background

- **Recognition:** 1st place, OpenAI DevDay Exchange Community Hackathon, São Paulo, 2026 (25 teams)
- **Education:** Systems Analysis and Development at IFSP (in progress) · Systems Development Technician at SENAI · technical drawing and electromechanical maintenance
- **Before software:** R&D at Soft Film, apprenticeships at Hutchinson and Panasonic

<br/>

<div align="center">

<img src="https://github-readme-stats-fmvini.vercel.app/api?username=miguelvzs&show_icons=true&hide_border=true&hide_title=true&bg_color=0a2541&icon_color=8fc0ff&text_color=cfe2fa&cache_seconds=86400" height="150"/>
<img src="https://github-readme-stats-fmvini.vercel.app/api/top-langs/?username=miguelvzs&layout=compact&hide_border=true&hide_title=true&bg_color=0a2541&text_color=cfe2fa&cache_seconds=86400" height="150"/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a2541,50:103659,100:174a72&height=100&section=footer" width="100%"/>

</div>
