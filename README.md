<div align="center">

# Ubai Ammuneh

**Software Architect · Embedded Web & Mobile SDKs · Fintech**

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&pause=1400&color=2EA043&center=true&vCenter=true&width=700&lines=%24+whoami+%E2%86%92+architect%2C+builder%2C+systems+nerd;Designing+SDKs+that+run+inside+other+people's+apps;Boundaries+%3E+frameworks.+Contracts+%3E+conventions.;Accessibility%2C+performance+%26+supply+chain+as+architecture;Orchestrating+multi-agent+AI+engineering+workflows" alt="Typing intro" />

</div>

```yaml
# ~/.profile.yaml
apiVersion: human/v1
kind: SoftwareArchitect
metadata:
  name: ubai-ammuneh
  labels:
    domain: fintech / banking personalization
    languages: [en, ar]          # I ship RTL as a first-class layout, not a mirror hack
spec:
  focus:
    - Embeddable SDK architecture: web (React/TS), iOS, Android, Flutter, React Native
    - Host <-> SDK contracts: isolation, versioning, backwards compatibility
    - Design systems as platform infrastructure
    - Quality as architecture: a11y, performance budgets, E2E on real devices
    - Software supply chain: SBOMs, dependency automation, release pipelines
    - AI-assisted engineering: agent orchestration, verification loops
  principles:
    - "Make the boundary explicit; everything else is an implementation detail."
    - "If it isn't measured in CI, it's a wish, not a requirement."
    - "Accessibility is a contract with users, not a ticket."
    - "Prefer boring tech in the core, experiment at the edges."
    - "Write the ADR before the code."
status:
  currentlyExploring: [multi-agent systems, offline-first mobile, local-first data]
  coffee: required
```

### 🏛️ How I think about systems

```mermaid
flowchart LR
    subgraph Host["Host app (bank: web / iOS / Android / Flutter / RN)"]
        H[Integration layer]
    end
    subgraph SDK["Embedded SDK"]
        B[Bridge & public contract] --> C[Core runtime]
        C --> DS[Design system]
        C --> W[Widgets]
    end
    subgraph Quality["Fitness functions (in CI)"]
        A11y[a11y audits]
        Perf[perf budgets]
        E2E[E2E on real devices]
        SBOM[SBOM & dependency scans]
    end
    H <-->|versioned contract| B
    Quality -.guards.-> SDK
```

### 🧪 Lab — things I build for fun

| | Project | Architecture notes | Stack |
|---|---|---|---|
| 🎼 | **[Maestro](https://github.com/UbaiAmmuneh/maestro)** | Tiered multi-agent orchestration for Claude Code. An expensive model plans, judges and verifies; cheap models scout, run and build. Risk-triggered review and differential repro verification. | Claude Code plugin · agents · hooks |
| 🐾 | **Furrminal** | Event-driven macOS app: Claude Code hooks → a tiny CLI → one animated pet per session. Fully local, every asset drawn in code. | Swift · AppKit · SwiftUI |
| 🐑 | **Raai · راعي** | Offline-first, Arabic-first farm management for low-tech-literacy users. Pure domain layer, rules engine for protocols, offline symptom matcher, no backend. | Expo · React Native · SQLite |
| 🌅 | **Daytide** | Nutrition, training and habits app with a typed local data layer, GPU-drawn charts and bilingual RTL UI. | Expo · Drizzle · Skia · Reanimated |
| 🏋️ | **Cut Tracker** | "Plan is data, not code": the whole regime is a schema edited in-app, with SQLite locally and Drive backup. | Expo · SQLite · Google Drive API |

<sub>Projects without links are private for now.</sub>

### 🧰 Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,react,nodejs,swift,kotlin,java,flutter,python&perline=9" alt="Languages and frameworks" />
  <br/>
  <img src="https://skillicons.dev/icons?i=githubactions,docker,aws,kubernetes,vite,jest,figma,git,linux&perline=9" alt="Platforms and tools" />
</p>

---

<div align="center">

```text
 ┌──────────────────────────────────────────────────────────┐
 │  $ git log --graph --all | lolcat                        │
 │  > scroll down; my contribution graph is hand-drawn 👾    │
 └──────────────────────────────────────────────────────────┘
```

</div>
