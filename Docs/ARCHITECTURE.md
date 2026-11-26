# VotingApp Web: Architecture Document

| Field | Value |
|---|---|
| Component | `VotingAppWeb` (front end) |
| Companion | [VotingAppApi](https://github.com/Pauanesh-Kumar/VotingAppApi) |
| Style | Standalone-component SPA (Single-Page Application), signal-based services, zoneless |
| Document status | Describes the code as committed on the `main` branch |

**Abbreviations used:** API (Application Programming Interface), CRUD (Create, Read, Update, Delete), DI (Dependency Injection), HTTP (Hypertext Transfer Protocol), SPA (Single-Page Application), UI (User Interface), RxJS (Reactive Extensions for JavaScript).

---

## 1. System context

```mermaid
flowchart TB
    User(["Voter / Administrator"]) --> SPA["VotingAppWeb<br/>Angular 21 SPA<br/>http://localhost:4200"]
    SPA -->|"REST + JSON<br/>poll every 3 s"| API["VotingApp API<br/>https://localhost:7097"]
    API --> DB[("SQL Server<br/>ElectionVotingDB")]
```

The SPA is static (HTML, JavaScript, CSS). All business rules and persistence live in the API.

---

## 2. Application structure

```mermaid
flowchart TB
    main["main.ts<br/>bootstrapApplication"] --> cfg["app.config.ts<br/>zoneless, router, NgRx, DevTools"]
    main --> root["AppComponent<br/>navbar + router-outlet"]
    root --> routes{"app.routes.ts"}
    routes -->|"path ''"| MV["MainVotingComponent"]
    routes -->|"path 'candidates'"| CN["CandidatesNewComponent"]
    routes -->|"'**'"| redirect["redirect to ''"]

    MV --> VT["VotersTableComponent"]
    MV --> CT["CandidatesTableComponent"]
    MV --> VF["VoteFormComponent"]

    VT --> VS["VotingService"]
    CT --> VS
    VF --> VS
    CN --> CS["CandidateService"]
    VS --> VoS["VoterService"]
    VS --> CS
    VS --> http["HttpClient"]
    VoS --> http
    CS --> http
```

### 2.1 Layers

| Layer | Files | Responsibility | Rule |
|---|---|---|---|
| Bootstrap / config | `main.ts`, `app.config.ts`, `app.routes.ts` | Start app, register providers, routes | No business logic |
| Pages | `main-voting.component`, `candidates-new.component` | Compose views per route | Own local form state only |
| Presentational components | `voters-table`, `candidates-table`, `vote-form` | Render signals, raise user actions | Read signals from `VotingService` |
| Facade service | `VotingService` | Single entry point for the voting page, and the `castVote` call | Re-exposes list signals (no duplication) |
| Data services | `VoterService`, `CandidateService` | Own state signals, call API, poll | Only layer that uses `HttpClient` |
| Models | `voter.model.ts`, `candidate.model.ts` | Type contracts matching API JSON (JavaScript Object Notation) | Keep in sync with API |
| Environment | `environments/*.ts` | API base address | One source of truth |

---

## 3. Architectural concepts

Each concept follows: **Definition, Problem, Task, Explanation, Solution, Use case, Code example**.

### 3.1 Standalone components and lazy composition

- **Definition.** A standalone component declares its own dependencies in `imports`, without an `NgModule`.
- **Problem.** NgModules add boilerplate and hide what a component really uses.
- **Task.** Make every component self-describing.
- **Explanation.** `MainVotingComponent` imports exactly the three child components it renders.
- **Solution.** `imports: [VotersTableComponent, CandidatesTableComponent, VoteFormComponent]`.
- **Use case.** Remove the vote form by deleting one import and one tag.
- **Code example:**

```ts
@Component({
  selector: 'app-root',            // note: duplicates AppComponent's selector (see roadmap)
  standalone: true,
  imports: [VotersTableComponent, CandidatesTableComponent, VoteFormComponent],
  templateUrl: './main-voting.component.html'
})
export class MainVotingComponent { title = 'Voting app'; }
```

### 3.2 Signal-based state in services (facade pattern)

- **Definition.** A *signal* is a reactive value; templates and `computed` values update automatically when it changes. A *facade* is one simple interface hiding several subsystems.
- **Problem.** Components that each call the API duplicate state and cause inconsistent screens.
- **Task.** Keep one copy of voters and candidates and let every component read it.
- **Explanation.** Writable signals stay `private`; components receive `asReadonly()` views. `VotingService` re-exports those readonly signals.
- **Solution.** `CandidateService` and `VoterService` own state; `VotingService` is the facade.
- **Use case.** The candidates table and the vote form both show the same candidate list from one signal.
- **Code example** (from `candidate.service.ts`):

```ts
private candidates = signal<Candidate[]>([]);
readonly candidatesList = this.candidates.asReadonly();
readonly hasError = computed(() => this.error() !== null);
```

### 3.3 Polling for near-real-time data

- **Definition.** Polling repeatedly requests the latest data at a fixed interval.
- **Problem.** Vote counts change on the server when anyone votes; the screen must reflect it.
- **Task.** Refresh voters and candidates without user action.
- **Explanation.** Each data service refreshes once in its constructor and then every 3000 ms; `takeUntilDestroyed()` stops it when the service is destroyed.
- **Solution.** `interval(3000).pipe(takeUntilDestroyed()).subscribe(() => this.refresh())`.
- **Use case.** Two browsers open: one votes, the other sees the count change within about 3 seconds.
- **Trade-off.** Constant traffic even when nothing changes; consider SignalR or Server-Sent Events later.

```mermaid
sequenceDiagram
    autonumber
    participant UI as Tables (components)
    participant S as CandidateService / VoterService
    participant API as VotingApp API
    S->>API: GET /api/candidates (on creation)
    API-->>S: 200 JSON list
    S->>S: candidates.set(data), loading false
    UI-->>UI: signal change re-renders the table
    loop every 3 seconds
        S->>API: GET /api/candidates
        API-->>S: 200 JSON list
        S->>S: candidates.set(data)
    end
```

### 3.4 Zoneless change detection

- **Definition.** Angular updates the view when signals or explicit notifications change, not after every async event patched by Zone.js.
- **Problem.** Zone.js adds bundle size and can trigger unnecessary checks.
- **Task.** Update the UI only when reactive state changes.
- **Explanation.** The app registers `provideZonelessChangeDetection()` and a diagnostics check (`provideCheckNoChangesConfig`).
- **Solution.** Keep UI state in signals. Plain fields (`selectedVoter`, `formName`) work for simple template binding but are the first thing to convert to signals if updates ever look stale.
- **Use case.** A signal update after an HTTP response refreshes the table without Zone.js.
- **Code example** (`app.config.ts`):

```ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideZonelessChangeDetection(),
    provideCheckNoChangesConfig({ exhaustive: true, interval: 1000 }),
    provideRouter(routes),
    provideStore(), provideEffects(), provideStoreDevtools({ maxAge: 25 })
  ]
};
```

### 3.5 Error handling with `catchError`

- **Definition.** `catchError` converts a failed stream into a fallback value.
- **Problem.** An HTTP error must not break the polling loop or crash the page.
- **Task.** Show an error message and keep running.
- **Explanation.** Services set an `error` signal and return `of([])` or `of(null)`.
- **Solution.** Every service method ends with `catchError(err => { this.error.set(...); return of(...); })`.
- **Use case.** API is down: tables show a red message and recover when the API returns.

---

## 4. Key flows

### 4.1 Cast a vote (intended flow)

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant VF as VoteFormComponent
    participant VS as VotingService
    participant API as POST /api/votes
    participant VoS as VoterService
    participant CS as CandidateService

    U->>VF: select voter + candidate, click Submit
    VF->>VS: castVote(voterId, candidateId)
    VS->>API: HTTP POST { voterId, candidateId }
    alt success
        API-->>VS: 200 Vote cast successfully
        VS->>VoS: refresh()
        VS->>CS: refresh()
        VF-->>U: success message, reset dropdowns
    else failure
        API-->>VS: error
        VS-->>VF: error signal "Vote failed: ..."
    end
```

> **Current defect.** `VoteFormComponent.submit()` does not subscribe to the observable returned by `castVote`, so step 3 never executes. Fix: `this.votingService.castVote(v, c).subscribe(res => { if (res) { /* success UI */ } });`

### 4.2 Candidate CRUD

```mermaid
flowchart LR
    A["CandidatesNewComponent<br/>form: formName, editingId"] -->|"create"| B["POST /api/candidates"]
    A -->|"edit then save"| C["PUT /api/candidates/id"]
    A -->|"confirm then delete"| D["DELETE /api/candidates/id"]
    B --> R["CandidateService.refresh()"]
    C --> R
    D --> R
    R --> L["candidatesList signal updates all views"]
```

### 4.3 API contract used by the front end

| Action | Method and route | Body sent | Note |
|---|---|---|---|
| List voters | `GET /voters` | none | Polled |
| Create / update / delete voter | `POST`, `PUT`, `DELETE /voters[/id]` | `{ name }` / `{ id, name }` | No UI yet |
| List candidates | `GET /candidates` | none | Polled |
| Create candidate | `POST /candidates` | `{ name }` | OK |
| Update candidate | `PUT /candidates/{id}` | `{ id, name }` | API expects `candidateName` (mismatch) |
| Delete candidate | `DELETE /candidates/{id}` | none | API blocks if votes exist |
| Cast vote | `POST /votes` | `{ voterId, candidateId }` | Not triggered yet (see 4.1) |

---

## 5. Component view (main page)

```mermaid
flowchart TB
    subgraph Page["MainVotingComponent (route '/')"]
        direction TB
        subgraph Row["Bootstrap row"]
            VT["VotersTableComponent<br/>name + has voted tick"]
            CT["CandidatesTableComponent<br/>name + votes<br/>link to /candidates"]
        end
        VF["VoteFormComponent<br/>I am (voter) / I vote for (candidate) / Submit"]
    end
    Page -.-> S["VotingService<br/>readonly signals: votersList, candidatesList,<br/>loading and error flags"]
```

UI rules visible in the code: voters who already voted are disabled in the dropdown; Submit is disabled until both selections are made; empty and loading states render inside the table body.

---

## 6. Build, configuration and tooling

| Aspect | Detail |
|---|---|
| Builder | `@angular/build:application` (esbuild), default configuration `production` |
| Bundle budgets | Initial: 500 kB warning, 1 MB error. Component style: 4 kB warning, 8 kB error |
| Styles | `src/styles.scss` + Bootstrap CSS added in `angular.json` |
| Environments | `environment.ts` (dev). `environment.prod.ts` exists but no `fileReplacements` is configured |
| Tests | Karma + Jasmine through `@angular/build:karma` |
| Editor support | `.vscode/` launch, tasks, extensions; `.editorconfig`; Prettier settings in `package.json` |
| Security hygiene | gitleaks (`.gitleaksignore`) |

Recommended production `angular.json` fragment:

```json
"production": {
  "fileReplacements": [
    {
      "replace": "src/app/environments/environment.ts",
      "with": "src/app/environments/environment.prod.ts"
    }
  ]
}
```

---

## 7. Deployment view

```mermaid
flowchart LR
    subgraph Dev["Development"]
        NG["ng serve :4200"] --> K["Kestrel :7097 / :5020"] --> SQL[("SQL Server")]
    end
    subgraph Prod["Recommended production"]
        CDN["Static host / nginx<br/>dist/voting-app/browser"] --> GW["Reverse proxy<br/>TLS + CORS allow-list"] --> APP["VotingApp API containers"] --> MS[("Managed SQL Server")]
    end
```

Build and package (PowerShell):

```powershell
npm ci
npm run build
Get-ChildItem .\dist -Recurse -Depth 2
```

---

## 8. Quality attributes

| Attribute | Current state | Improvement |
|---|---|---|
| Functionality | Vote submission not wired (defect 4.1) | Subscribe, handle success and error |
| Maintainability | Clear separation: components, services, models | Remove unused NgRx or adopt it fully |
| Performance | Small bundle; polling every 3 s from two services | Visibility-aware polling, push updates |
| Accessibility | Labels and aria-label present on some controls | Associate `label for` with selects, announce errors with `role="alert"` |
| Security | No auth; relies on API | JWT interceptor, route guards for admin pages |
| Testability | Scaffolded specs only | Service tests with `HttpTestingController`, component tests for vote flow |

---

## 9. Evolution path

1. **Step 1.** Fix vote submission and the PUT payload mismatch.
2. **Step 2.** Add `provideHttpClient(withFetch(), withInterceptors([...]))` explicitly; centralise error handling in an interceptor.
3. **Step 3.** Replace hand-written polling with `httpResource` or `rxResource`, or with SignalR.
4. **Step 4.** Convert `VotingService` state to an `@ngrx/signals` `signalStore` (the package is already installed) and remove unused `provideStore()`/`provideEffects()`.
5. **Step 5.** Add lazy-loaded feature routes (`loadComponent`) for the candidates and voters admin pages.
6. **Step 6.** Upgrade to the latest Angular major with `ng update`, then add CI (build, test, gitleaks).

---

## 10. Architecture Decision Records (summary)

| ID | Decision | Reason | Trade-off |
|---|---|---|---|
| ADR-001 | Standalone components, no NgModules | Less boilerplate | None significant |
| ADR-002 | Signals in root services as the store | Simple, built-in reactivity | No time-travel debugging without NgRx |
| ADR-003 | Facade `VotingService` for the voting page | Components depend on one object | Extra indirection |
| ADR-004 | Zoneless change detection | Smaller bundle, explicit reactivity | Requires signal-friendly state |
| ADR-005 | Polling every 3 s | Simplest way to see live tallies | Constant load; delayed updates |
| ADR-006 | Bootstrap 5 for UI | Fast, familiar layout | Generic look |
