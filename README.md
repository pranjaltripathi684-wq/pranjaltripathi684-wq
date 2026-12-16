<p align="center">
  <img src="assets/profile-banner.svg" alt="Pranjal Tripathi: Cybersecurity · Secure AI systems · Backend engineering" width="100%"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open_to-Security_%7C_Backend_%7C_AI%2FML_internships-16a34a?style=flat-square" alt="Open to security, backend and AI/ML internships"/>
  <img src="https://img.shields.io/badge/Based_in-Navi_Mumbai,_India-22d3ee?style=flat-square&logo=googlemaps&logoColor=white" alt="Based in Navi Mumbai, India"/>
  <a href="https://www.linkedin.com/in/pranjaltripathi-sec"><img src="https://img.shields.io/badge/LinkedIn-pranjaltripathi--sec-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:pranjaltripathi684@gmail.com"><img src="https://img.shields.io/badge/Email-pranjaltripathi684%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

## About me

I'm a computer science student at **Lokmanya Tilak College of Engineering** (2025–2029), working towards a career in **cybersecurity**. I build real, working tools rather than toy apps, and most of them sit where **security, backend engineering and AI** meet: detecting threats, explaining them, and making AI systems that are hard to misuse.

| Area | What I work on |
| --- | --- |
| 🛡️ **Security** | Threat detection and triage, digital forensics, application security, network fundamentals and reconnaissance on Kali Linux |
| 🤖 **Secure AI** | Local LLM agents, prompt-injection defences, sandboxing, red-teaming my own systems |
| ⚙️ **Backend** | Python with FastAPI and Flask, SQLite and SQLAlchemy, React on the frontend |
| 📡 **Curious about** | Wireless networking, radio-frequency engineering, RAG |

## Highlights

- 🧱 **34 / 34** prompt-injection attacks stopped by [Bulkhead-agent](https://github.com/pranjaltripathi684-wq/bulkhead-agent)'s full defences when it runs unattended, measured by its own red-team harness
- 🔎 **16 / 20** real attack scenarios (OTRF datasets) detected by [TriageLens](https://github.com/pranjaltripathi684-wq/triagelens), and **10 / 10** log-borne prompt injections resisted
- 🖱️ **Reverse-engineered** an undocumented USB protocol to build [blazectl](https://github.com/pranjaltripathi684-wq/blazectl), an open-source mouse configurator
- 🏆 **Smart India Hackathon** team participant (AEGIS) and **Dropcode 7-hour hackathon** participant (AgentCreator)

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/pranjaltripathi684-wq/bulkhead-agent"><img src="assets/projects/bulkhead-agent.png" alt="Bulkhead-agent red-team results"/></a>
      <h3>🧱 Bulkhead-agent</h3>
      <sub><b>Solo · Secure AI · Python</b></sub>
      <p>A personal AI agent for Linux built on the assumption that the model <b>will</b> be tricked by prompt injection, so a fooled model still can't do much damage.</p>
      <ul>
        <li>Every tool call passes a YAML policy engine, signed task scopes and taint tracking</li>
        <li>Shell commands run in a bubblewrap / Docker sandbox with no network</li>
        <li>Hash-chained, Ed25519-signed audit log; 230+ tests and a 34-attack red team</li>
      </ul>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
      <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white"/>
      <img src="https://img.shields.io/badge/MCP-6E56CF?style=flat-square"/>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
      <br/><br/>
      <a href="https://github.com/pranjaltripathi684-wq/bulkhead-agent/blob/main/docs/redteam-report.md"><b>Red-team report</b></a> &nbsp;·&nbsp;
      <a href="https://github.com/pranjaltripathi684-wq/bulkhead-agent"><b>Code</b></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://triagelens-rho.vercel.app"><img src="assets/projects/triagelens.png" alt="TriageLens incident queue"/></a>
      <h3>🔎 TriageLens</h3>
      <sub><b>Solo · SOC / blue team · Python</b></sub>
      <p>An offline SOC triage engine that turns raw Windows Sysmon and Security logs into ranked, explained incidents, without sending anything to the cloud.</p>
      <ul>
        <li>21 curated Sigma rules run by my own matcher, mapped to MITRE ATT&amp;CK</li>
        <li>Process trees and 15-minute host correlation into severity-ranked incidents</li>
        <li>Local-LLM summaries checked against the evidence and defended against log-borne prompt injection</li>
      </ul>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
      <img src="https://img.shields.io/badge/Sigma-1f6feb?style=flat-square"/>
      <img src="https://img.shields.io/badge/MITRE_ATT%26CK-E8333F?style=flat-square"/>
      <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
      <br/><br/>
      <a href="https://triagelens-rho.vercel.app"><b>▶ Live demo</b></a> &nbsp;·&nbsp;
      <a href="https://github.com/pranjaltripathi684-wq/triagelens"><b>Code</b></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://email-threat-detection-sih.vercel.app"><img src="assets/projects/aegis.png" alt="AEGIS email forensics dashboard"/></a>
      <h3>🛡️ AEGIS: Email Threat Forensics</h3>
      <sub><b>Team · Smart India Hackathon · I built the backend</b></sub>
      <p>Takes a raw <code>.eml</code> and explains how dangerous it is, with evidence a forensic analyst can follow.</p>
      <ul>
        <li>Rebuilds the SMTP relay path and finds the earliest public IP</li>
        <li>Checks SPF / DKIM / DMARC alignment, lookalike domains and deceptive links</li>
        <li>Explainable 0–100 risk score with a chain-of-custody log</li>
      </ul>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
      <img src="https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61DAFB"/>
      <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
      <img src="https://img.shields.io/badge/NetworkX-2c3e50?style=flat-square"/>
      <br/><br/>
      <a href="https://email-threat-detection-sih.vercel.app"><b>▶ Live demo</b></a> &nbsp;·&nbsp;
      <a href="https://github.com/pranjaltripathi684-wq/email-threat-detection-sih"><b>Code</b></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://pranjaltripathi684-wq.github.io/blazectl/"><img src="assets/projects/blazectl.png" alt="BLAZE Control button mapping screen"/></a>
      <h3>🖱️ BLAZE Control (blazectl)</h3>
      <sub><b>Solo · Reverse engineering · Python</b></sub>
      <p>My gaming mouse's software was Windows-only and buggy, so I reverse-engineered its USB protocol and wrote my own.</p>
      <ul>
        <li>Works on Windows, Linux and in the browser (WebHID)</li>
        <li>Buttons, macros, DPI, polling and RGB, plus per-app profiles</li>
        <li><code>blazectl audit</code> scans stored macros for keystroke-injection payloads</li>
      </ul>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
      <img src="https://img.shields.io/badge/USB_HID-reverse_engineered-E8333F?style=flat-square"/>
      <img src="https://img.shields.io/badge/WebHID-4FD1C5?style=flat-square"/>
      <img src="https://img.shields.io/badge/GPL--3.0-blue?style=flat-square"/>
      <br/><br/>
      <a href="https://pranjaltripathi684-wq.github.io/blazectl/"><b>▶ Try in browser</b></a> &nbsp;·&nbsp;
      <a href="https://github.com/pranjaltripathi684-wq/blazectl/releases/latest"><b>Download</b></a> &nbsp;·&nbsp;
      <a href="https://github.com/pranjaltripathi684-wq/blazectl"><b>Code</b></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://vaultledger-black.vercel.app"><img src="assets/projects/vaultledger.png" alt="VaultLedger overview screen"/></a>
      <h3>🔐 VaultLedger</h3>
      <sub><b>Solo · Full stack · Flask + React</b></sub>
      <p>A private, offline-first finance ledger where you type entries in plain English (<i>"lunch 250 yesterday"</i>).</p>
      <ul>
        <li>Learns categories, detects recurring bills and forecasts month-end spending</li>
        <li>Six currencies, budgets and reports</li>
        <li>Every entry chained with SHA-256, so edits made outside the app are detected</li>
      </ul>
      <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white"/>
      <img src="https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61DAFB"/>
      <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white"/>
      <img src="https://img.shields.io/badge/SHA--256_ledger-22d3ee?style=flat-square"/>
      <br/><br/>
      <a href="https://vaultledger-black.vercel.app"><b>▶ Live demo</b></a> &nbsp;·&nbsp;
      <a href="https://github.com/pranjaltripathi684-wq/VaultLedger"><b>Code</b></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/404Founders-26/AgentCreator"><img src="assets/projects/agentcreator.png" alt="AgentCreator distillation run"/></a>
      <h3>🧪 AgentCreator</h3>
      <sub><b>Team of 4 · Dropcode 7-hour hackathon · I built the FastAPI backend</b></sub>
      <p>Distils a big open-source LLM into a small, fast specialist that runs on an 8 GB laptop GPU.</p>
      <ul>
        <li>Keeps only teacher answers that pass their unit tests, then LoRA-trains the student</li>
        <li>Demo run: a 0.8B student went from 26% to 34% on held-out Python problems, about 5× faster than the teacher</li>
        <li>My part: the FastAPI backend (one GPU job at a time, stop / resume, live log streaming) and testing</li>
      </ul>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
      <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
      <img src="https://img.shields.io/badge/LoRA-Unsloth-6E56CF?style=flat-square"/>
      <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white"/>
      <br/><br/>
      <a href="https://github.com/404Founders-26/AgentCreator"><b>Code</b></a>
    </td>
  </tr>
</table>

<sub>The TriageLens, AEGIS and VaultLedger demos open in one click with sample data, with no sign-up needed.</sub>

## Tech stack

<table>
  <tr>
    <td><b>Languages</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
      <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
      <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=sqlite&logoColor=white"/>
      <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td><b>Security</b></td>
    <td>
      <img src="https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white"/>
      <img src="https://img.shields.io/badge/Sigma_rules-1f6feb?style=flat-square"/>
      <img src="https://img.shields.io/badge/MITRE_ATT%26CK-E8333F?style=flat-square"/>
      <img src="https://img.shields.io/badge/Sysmon-0078D4?style=flat-square"/>
      <img src="https://img.shields.io/badge/bubblewrap_sandbox-2c3e50?style=flat-square"/>
    </td>
  </tr>
  <tr>
    <td><b>Backend &amp; data</b></td>
    <td>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
      <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white"/>
      <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white"/>
      <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td><b>AI / ML</b></td>
    <td>
      <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white"/>
      <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
      <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
      <img src="https://img.shields.io/badge/MCP-6E56CF?style=flat-square"/>
    </td>
  </tr>
  <tr>
    <td><b>Frontend</b></td>
    <td>
      <img src="https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61DAFB"/>
      <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white"/>
      <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white"/>
      <img src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white"/>
    </td>
  </tr>
  <tr>
    <td><b>Tooling</b></td>
    <td>
      <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
      <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
      <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
      <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white"/>
    </td>
  </tr>
</table>

## Currently

- 🧠 **Learning:** RAG and LLM agents, and going deeper into network security
- 🛠️ **Building:** a first-person 3D horror game in Three.js, alongside improving Bulkhead-agent
- 🌱 **Next:** contributing to open-source security tools

## Get in touch

I'm looking for **cybersecurity, backend or AI/ML internships**. The fastest way to reach me is [LinkedIn](https://www.linkedin.com/in/pranjaltripathi-sec) or [email](mailto:pranjaltripathi684@gmail.com).

<p align="center"><sub>Always happy to talk security, backend systems, or a good bug.</sub></p>
