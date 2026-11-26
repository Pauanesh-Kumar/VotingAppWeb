# VotingApp Web

A **Single-Page Application (SPA)** built with **Angular 21**, **Signals** and **Bootstrap 5** for managing voters and candidates and casting votes against the [VotingAppApi](https://github.com/Pauanesh-Kumar/VotingAppApi) back end (ASP.NET Core).

> Deep-dive: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

---

## 1. Table of contents

1. [Overview](#2-overview)
2. [Tech stack](#3-tech-stack)
3. [Architecture at a glance](#4-architecture-at-a-glance)
4. [Screens and routes](#5-screens-and-routes)
5. [Project structure](#6-project-structure)
6. [Getting started (PowerShell)](#7-getting-started-powershell)
7. [Configuration](#8-configuration)
8. [Scripts](#9-scripts)
9. [Known issues and roadmap](#10-known-issues-and-roadmap)

---

## 2. Overview

| Item | Description |
|---|---|
| **Problem** | Administrators and voters need one simple screen to see who has voted, see live vote counts and submit a vote. |
| **Solution** | A zoneless, signal-based Angular SPA. Root-level services hold state in signals and **poll the API every 3 seconds**, so tables stay fresh without manual refresh. |
| **Use cases** | View voters and candidates, add/edit/delete candidates, cast a vote. |

---

## 3. Tech stack

| Area | Technology | Version (from `package.json`) | Purpose |
|---|---|---|---|
| Framework | Angular (standalone components) | `^21.0.6` | UI (User Interface) framework |
| Language | TypeScript | `~5.9.2` | Typed JavaScript |
| Reactivity | Angular Signals + RxJS | RxJS `~7.8.0` | State and async streams |
| Change detection | Zoneless (`provideZonelessChangeDetection`) | built-in | No Zone.js dependency |
| State tooling | NgRx Store, Effects, Signals, Store DevTools | `^21.0.1` | Configured in `app.config.ts`; no reducers yet |
| Styling | Bootstrap + SCSS (Syntactic Sass) | `^5.3.8` | Layout and components |
| Build | `@angular/build` (esbuild application builder) | `^21.0.4` | Dev server and production build |
| Unit tests | Jasmine + Karma | Jasmine `~5.9.0`, Karma `~6.4.0` | Component and service specs |
| Formatting | Prettier (`printWidth 100`, single quotes) | config in `package.json` | Code style |
| Secret scanning | gitleaks | `.gitleaksignore` | Prevents committed secrets |

---

## 4. Architecture at a glance

```mermaid
flowchart LR
    subgraph Browser["Angular SPA (VotingAppWeb)"]
        R["Router<br/>/ and /candidates"]
        C["Components<br/>main-voting, voters-table,<br/>candidates-table, vote-form,<br/>candidates-new"]
        S["Root services with Signals<br/>VotingService, VoterService,<br/>CandidateService"]
        R --> C --> S
    end
    S -->|"HttpClient + 3 s polling"| API["VotingApp API<br/>/api/voters, /api/candidates, /api/votes"]
    API --> DB[("SQL Server")]
```

Layering rule: **components read signals from services; only services talk to HTTP (Hypertext Transfer Protocol).**

---

## 5. Screens and routes

| Route | Component | What it shows |
|---|---|---|
| `/` | `MainVotingComponent` | Voters table, candidates table (live counts) and the **Vote!** form |
| `/candidates` | `CandidatesNewComponent` | Candidate create / edit / delete form and list |
| `**` | redirect to `/` | Fallback |

---

## 6. Project structure

```text
VotingAppWeb/
├── angular.json
├── package.json
├── tsconfig*.json
├── public/                              # Static assets (favicon)
└── src/
    ├── main.ts                          # bootstrapApplication(AppComponent, appConfig)
    ├── index.html
    ├── styles.scss
    └── app/
        ├── app.config.ts                # Providers: router, zoneless, NgRx, DevTools
        ├── app.routes.ts                # Route table
        ├── app.component.*              # Shell: navbar + <router-outlet>
        ├── environments/                # environment.ts, environment.prod.ts (apiAddress)
        ├── models/                      # Candidate, Voter interfaces
        ├── services/                    # VotingService, VoterService, CandidateService
        ├── main-voting.component/       # Page: tables + vote form
        ├── voters-table.component/
        ├── candidates-table.component/
        ├── vote-form.component/
        └── candidates-new.component/    # Candidate CRUD page
```

---

## 7. Getting started (PowerShell)

### Step 1: Prerequisites

- Node.js (an LTS version supported by Angular 21) and npm
- A running [VotingAppApi](https://github.com/Pauanesh-Kumar/VotingAppApi) instance

```powershell
node --version
npm --version
```

### Step 2: Clone and install

```powershell
git clone https://github.com/Pauanesh-Kumar/VotingAppWeb.git
Set-Location .\VotingAppWeb
npm install
```

### Step 3: Point the app at your API

Edit `src/app/environments/environment.ts`:

```ts
export const environment = {
  production: false,
  apiAddress: 'https://localhost:7097/api',
  imageServer: 'https://localhost:7097',
};
```

### Step 4: Run

Start the API first (`dotnet run --launch-profile https` in the API repo), then:

```powershell
npm start
```

Open `http://localhost:4200/`.

### Step 5: Build and test

```powershell
npm run build   # production build to dist/
npm test        # Karma + Jasmine
```

---

## 8. Configuration

| Setting | File | Default | Notes |
|---|---|---|---|
| `apiAddress` | `environments/environment.ts` | `https://localhost:7097/api` | No trailing slash |
| `apiAddress` (prod) | `environments/environment.prod.ts` | `http://localhost:5000/api/` | Placeholder; see known issues |
| Polling interval | `candidate.service.ts`, `voter.service.ts` | `3000` ms | Hard-coded `interval(3000)` |

The back end must allow the origin `http://localhost:4200` (currently CORS `AllowAll`).

---

## 9. Scripts

| Command | Meaning |
|---|---|
| `npm start` | `ng serve` (development configuration) |
| `npm run build` | `ng build` (production configuration, budgets 500 kB warning / 1 MB error) |
| `npm run watch` | Rebuild on change (development) |
| `npm test` | Unit tests with Karma |

---

## 10. Known issues and roadmap

Found while reading the code; listed so they can be fixed deliberately.

### Functional

| # | Finding | Recommended action |
|---|---|---|
| 1 | **Votes are never sent.** `VoteFormComponent.submit()` calls `votingService.castVote(...)`, which returns a *cold* RxJS `Observable`, but nobody subscribes, so no HTTP request is made. The success `alert` still shows. | `subscribe({ next, error })` (or convert to a signal-based `rxResource`/`httpResource`) and show the alert only on success. |
| 2 | Update payload mismatch: client sends `{ id, name }`, API expects `candidateName` / `voterName`. | Align field names (prefer `name` on the API). |
| 3 | `VoterService` has create/update/delete, but there is no voter management screen; the `+` button in the voters table does nothing. | Add a `voters-new` page mirroring the candidate page. |
| 4 | `angular.json` has no `fileReplacements`, so `environment.prod.ts` is never applied; its URL (`localhost:5000/`) also ends with `/`, producing `//candidates`. | Add `fileReplacements` and use a real production URL without trailing slash. |
| 5 | Navbar uses `routerLink` but `AppComponent` imports only `RouterOutlet`. | Import `RouterLink`. |
| 6 | `MainVotingComponent` and `AppComponent` both declare selector `app-root`. | Rename the page selector to `app-main-voting`. |
| 7 | Error text in tables comes from `VotingService.errorMessage` (vote errors), not the load error of each service. | Expose each service's `errorMessage`. |

### Architecture and quality

| # | Finding | Recommended action |
|---|---|---|
| 8 | NgRx `provideStore()`, `provideEffects()` and DevTools are registered without reducers or effects; state actually lives in signals. | Remove NgRx, or adopt `@ngrx/signals` `signalStore` consistently. |
| 9 | `HttpClient` is injected, but `provideHttpClient(...)` is not declared in `app.config.ts`. | Declare it explicitly with `withFetch()` and interceptors (error handling, auth). |
| 10 | Two services each run their own `interval(3000)` polling forever. | Poll only while a page is visible, or use SignalR/Server-Sent Events from the API. |
| 11 | `README` boilerplate previously mentioned Angular CLI 20.3.4 while dependencies are 21.x. | Fixed by this document. |
| 12 | `.gitleaksignore` suppresses a finding in `environment.prod.ts:7`, a line that no longer exists. | Remove the stale suppression and keep keys out of source. |
| 13 | Specs exist for each component but contain only scaffolded tests. | Add tests for services (`HttpTestingController`) and the vote flow. |

### Roadmap

1. Fix findings 1 and 2 (voting must work end to end).
2. Add authentication (JWT) and an auth interceptor.
3. Upgrade Angular to the newest major (the stack target is Angular 22) with `ng update`:

```powershell
ng update @angular/core @angular/cli
```

4. Add Docker/nginx hosting and a CI (Continuous Integration) workflow (build, test, gitleaks).

---

## License

No license file is present yet. Add one (for example MIT) if the project is meant to be reused.
