<p align="center"><img src="header.svg" alt="Williams Malachy, software engineer: payments, backend and cloud infrastructure" width="100%"></p>

<p align="center">
  <a href="https://www.linkedin.com/in/williams-malachy/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://williams-malachy.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=netlify&logoColor=white" alt="Portfolio"></a>
</p>

I've spent the last few years in fintech, building payment systems where reliability and data integrity are the job. Outside work I build AI agents, CLIs and the infrastructure under my own projects. I like systems that fail safely and say so clearly.

| 🎯 Focus | 🧰 Daily drivers | 📍 Based in |
| --- | --- | --- |
| Payments, backend services, cloud infrastructure, AI agents with guardrails | Java and Spring Boot, TypeScript, Go, AWS, OpenTofu | Lagos, Nigeria |

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/billmal071/dispute-copilot">dispute-copilot</a></h3>
      An AI agent that investigates a PayPal dispute, drafts the evidence and scores it, and sends nothing until a human approves. Read-only agent client, idempotent approvals, hash-chained audit log.<br><br>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/Hono-E36002?logo=hono&logoColor=white" alt="Hono">
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/billmal071/lobster">lobster</a> ⭐ 17</h3>
      A security-hardened terminal media streamer. A Go rewrite of a shell script that replaces every unsafe <code>eval</code> and shell interpolation with auditable code.<br><br>
      <img src="https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white" alt="Go">
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/billmal071/job-agent">job-agent</a> ⭐ 8</h3>
      An autonomous job-application agent: discovers jobs, scores them against your profile, tailors resumes, and applies. Includes a web dashboard.<br><br>
      <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white" alt="Flask"> <img src="https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white" alt="Playwright">
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/billmal071/bookdl">bookdl</a> ⭐ 17 · <a href="https://github.com/billmal071/audbookdl">audbookdl</a> ⭐ 3</h3>
      Go CLIs for finding and downloading books and audiobooks. audbookdl adds a full-screen TUI, a built-in player and resumable downloads.<br><br>
      <img src="https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white" alt="Go">
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/billmal071/redacto">redacto</a></h3>
      A privacy-first dispute assistant. Redacts on-device with Gemini Nano, then drafts in the cloud.<br><br>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black" alt="Firebase">
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/billmal071/necromancer">necromancer</a></h3>
      Revives abandoned Node repos. Built for the Kiroween hackathon.<br><br>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white" alt="Node.js">
    </td>
  </tr>
</table>

Also: [openproject-mcp-server](https://github.com/billmal071/openproject-mcp-server), an MCP server that lets AI assistants manage OpenProject.


### How an approval-gated agent works

The idea behind dispute-copilot: the agent can read and draft, but only a person can make it write.

```mermaid
flowchart LR
    A[Sync disputes] --> B[Agent investigates<br/>read-only client]
    B --> C[Draft evidence<br/>and score it]
    C --> D{Human reviews the<br/>exact outbound request}
    D -->|approve| E[Send once<br/>idempotent write]
    D -->|reject| F[Nothing sent]
    B -.-> L[(Hash-chained audit log)]
    C -.-> L
    D -.-> L
    E -.-> L
```

## How I build

<details open>
<summary><b>Agents that can't act on their own</b></summary>

The agent only gets a read-only client. Writes live on a separate client that only the approval handler can call, and a test scans the source to enforce it. Approval shows the exact outbound request, and its key doubles as the idempotency key, so a retry can't submit twice.
</details>

<details>
<summary><b>Infrastructure as code, deployed by pull</b></summary>

My side projects run on OpenTofu and cloud-init. GitHub builds and pushes an image; the server polls for it, runs migrations, switches over, verifies health, and rolls back if the check fails. State is encrypted and remote, and one shared host handles build and staging. The repos are private, but I'm happy to walk through the design.
</details>

<details>
<summary><b>Security as a default, not a phase</b></summary>

From PCI DSS-aware payment work to rewriting a shell script's `eval` calls in Go, I treat input as untrusted and make dangerous actions explicit.
</details>

## Stack

| | |
| --- | --- |
| **Backend** | ![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white&style=flat-square) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white&style=flat-square) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white&style=flat-square) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white&style=flat-square) ![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white&style=flat-square) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=flat-square) ![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white&style=flat-square) |
| **Frontend** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=flat-square) ![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black&style=flat-square) ![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white&style=flat-square) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white&style=flat-square) |
| **Cloud & DevOps** | ![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white&style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=flat-square) ![OpenTofu](https://img.shields.io/badge/OpenTofu-FFDA18?logo=opentofu&logoColor=black&style=flat-square) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=flat-square) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white&style=flat-square) ![DigitalOcean](https://img.shields.io/badge/DigitalOcean-0080FF?logo=digitalocean&logoColor=white&style=flat-square) |

## Let's talk

I'm open to Software Engineering roles, especially payments, backend and platform work. The quickest way to reach me is [LinkedIn](https://www.linkedin.com/in/williams-malachy/).
