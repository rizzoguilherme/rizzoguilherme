<p align="center">
  <img src="assets/header.svg" alt="Guilherme RIZZO" width="100%">
</p>

### Hi, I'm Guilherme Rizzo

I'm a First Lieutenant in the Brazilian Army, working as a unit treasurer in Rio de Janeiro, and I'm studying Software Engineering at Estácio. Most of what I build starts as a problem I hit at work, usually paperwork in public procurement and payments. I write Java for school and Python and TypeScript for everything else. I use AI coding tools every day, and a person checks whatever they produce before it leaves the machine.

From 2022 to 2025 I ran procurement and contracts for my unit, around 100 public tenders a year. I automated part of that pipeline with Python and Power BI and cut processing time by about 40%. As treasurer I built [SIAFI Automation Hub](https://github.com/rizzoguilherme/siafi-automation-hub), a Java desktop app that processes invoice settlements and tax payments in the federal finance system in about 30 seconds each, down from at least 5 minutes. The officer in charge still reviews every one before it goes through.

### Projects

| Project | What it does | Stack |
| --- | --- | --- |
| [SIAFI Automation Hub](https://github.com/rizzoguilherme/siafi-automation-hub) | Desktop app that fills invoice settlements and tax payments in the federal finance system in about 30 seconds and stops so a person can check and submit. | Java, JavaFX, Playwright |
| [Chargar](https://github.com/rizzoguilherme/chargar) | Personal AI assistant on my own GPU, over Telegram, that asks before it writes anything. | Python, local LLM, MCP, ESP32 |
| [CPhix](https://github.com/rizzoguilherme/cphix) | Telegram and WhatsApp bot that splits a group bill and holds the money in a Solana escrow until everyone pays. Built at WoHackathon. | TypeScript, Solana devnet, Baileys |
| [Medidor de Sentimento NFL](https://github.com/rizzoguilherme/medidor_de_sentimento_nfl) | Rates fan sentiment per NFL player from play descriptions and compares it with on-field stats. Estácio + AWS + NFL hackathon. | Python, Amazon Bedrock |

### What I'm working on

[Chargar](https://github.com/rizzoguilherme/chargar), a personal assistant that runs on my home PC and a cloud VM. I benchmarked local models on a 16 GB RTX 5060 Ti before picking one: Gemma 4 26B got every tool call right where gpt-oss 20B was faster but missed some. If the local model doesn't answer in 15 seconds, Chargar switches to a cloud model and tells me. I also wired an ESP32-S3 with a microphone and a relay so two claps turn the PC on. It was my first time soldering.

### Tools

Java · Python · TypeScript · FastAPI · Docker · n8n · AWS (Bedrock) · PostgreSQL · Power BI · ESP32 / Arduino · Git

### Contact

[LinkedIn](https://www.linkedin.com/in/rizzoguilherme) · Rio de Janeiro, Brazil · Portuguese (native), English

<details>
<summary>Em português</summary>

Sou 1º Tenente do Exército, tesoureiro de uma organização militar no Rio de Janeiro, e curso Engenharia de Software na Estácio. Quase tudo que construo começa num problema do trabalho: licitações, pagamentos, papelada que toma horas. Entre 2022 e 2025 chefiei aquisições e contratos (cerca de 100 licitações por ano) e automatizei parte do fluxo com Python e Power BI, reduzindo o tempo de processamento em uns 40%. Como tesoureiro, criei o SIAFI Automation Hub, que faz liquidações e pagamentos de imposto no SIAFI Web em cerca de 30 segundos por nota (antes, pelo menos 5 minutos). O encarregado confere tudo antes de seguir.

</details>
