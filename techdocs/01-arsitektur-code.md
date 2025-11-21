# Arsitektur Code Temporal UI

## Daftar Isi
- [1. Gambaran Umum](#1-gambaran-umum)
- [2. Arsitektur C4 Model](#2-arsitektur-c4-model)
- [3. Design Pattern yang Digunakan](#3-design-pattern-yang-digunakan)
- [4. Struktur Direktori](#4-struktur-direktori)
- [5. Komponen Kritis](#5-komponen-kritis)
- [6. Data Flow Architecture](#6-data-flow-architecture)
- [7. State Management](#7-state-management)
- [8. Security Architecture](#8-security-architecture)

---

## 1. Gambaran Umum

**Temporal UI** adalah aplikasi web modern untuk mengelola dan memonitor workflow Temporal, activities, schedules, dan task queues. Aplikasi ini dibangun dengan teknologi terkini untuk menyediakan interface yang responsif dan accessible.

### Informasi Dasar
- **Versi**: 2.43.3
- **Runtime**: Node.js >= 18.15.0, pnpm >= 8.6.0
- **Lisensi**: MIT
- **Repository**: https://github.com/temporalio/ui

### Stack Teknologi Utama
- **Frontend Framework**: SvelteKit 2.20.6 + Svelte 5.25.5
- **Build Tool**: Vite 6.2.4
- **Type System**: TypeScript 5.2.2
- **Styling**: TailwindCSS 3.4.1
- **State Management**: Svelte Stores
- **Form Handling**: SvelteKit SuperForms 2.27.4
- **Validation**: Zod 4.1.12
- **Testing**: Vitest 3.1.1 + Playwright 1.49.1
- **i18n**: i18next 22.4.15

---

## 2. Arsitektur C4 Model

### Level 1: Context Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│                         USERS                                   │
│                                                                 │
│  - Developers           - DevOps Engineers                      │
│  - System Administrators - Workflow Managers                    │
│                                                                 │
└─────────────────────┬───────────────────────────────────────────┘
                      │
                      │ Mengakses UI melalui Browser
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│                    TEMPORAL UI                                  │
│                                                                 │
│  Web Application untuk mengelola dan memonitor                 │
│  Temporal Workflows, Schedules, dan Task Queues                │
│                                                                 │
└─────────────┬───────────────────────────┬───────────────────────┘
              │                           │
              │                           │
              ▼                           ▼
┌─────────────────────────┐  ┌──────────────────────────────────┐
│                         │  │                                  │
│   TEMPORAL SERVER       │  │   CODEC SERVER (Optional)        │
│   (Backend API)         │  │   untuk decode sensitive data    │
│                         │  │                                  │
│  - Workflow Engine      │  │  - Decode payloads               │
│  - History Store        │  │  - Encode payloads               │
│  - Search Attributes    │  │  - Custom transformations        │
│                         │  │                                  │
└─────────────────────────┘  └──────────────────────────────────┘
```

### Level 2: Container Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                        TEMPORAL UI                               │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │                                                            │ │
│  │                   WEB BROWSER                              │ │
│  │                                                            │ │
│  │  ┌──────────────────────────────────────────────────────┐ │ │
│  │  │                                                      │ │ │
│  │  │  SVELTE COMPONENTS (UI Layer)                        │ │ │
│  │  │  - Workflow Views      - Schedule Management        │ │ │
│  │  │  - Event History       - Batch Operations            │ │ │
│  │  │  - Task Queues         - Worker Deployments          │ │ │
│  │  │                                                      │ │ │
│  │  └────────────────┬─────────────────────────────────────┘ │ │
│  │                   │                                        │ │
│  │  ┌────────────────▼─────────────────────────────────────┐ │ │
│  │  │                                                      │ │ │
│  │  │  SVELTE STORES (State Management)                   │ │ │
│  │  │  - auth-user.ts      - workflows.ts                 │ │ │
│  │  │  - settings.ts       - schedules.ts                 │ │ │
│  │  │  - namespaces.ts     - pagination.ts                │ │ │
│  │  │                                                      │ │ │
│  │  └────────────────┬─────────────────────────────────────┘ │ │
│  │                   │                                        │ │
│  │  ┌────────────────▼─────────────────────────────────────┐ │ │
│  │  │                                                      │ │ │
│  │  │  SERVICE LAYER (Business Logic)                     │ │ │
│  │  │  - workflow-service.ts                              │ │ │
│  │  │  - schedule-service.ts                              │ │ │
│  │  │  - data-encoder.ts                                  │ │ │
│  │  │  - events-service.ts                                │ │ │
│  │  │                                                      │ │ │
│  │  └────────────────┬─────────────────────────────────────┘ │ │
│  │                   │                                        │ │
│  │  ┌────────────────▼─────────────────────────────────────┐ │ │
│  │  │                                                      │ │ │
│  │  │  API CLIENT (HTTP Layer)                            │ │ │
│  │  │  - requestFromAPI()                                 │ │ │
│  │  │  - route-for-api.ts                                 │ │ │
│  │  │                                                      │ │ │
│  │  └──────────────────────────────────────────────────────┘ │ │
│  │                                                            │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
└─────────────────┬──────────────────────────┬─────────────────────┘
                  │                          │
                  │ HTTP/HTTPS              │ HTTP/HTTPS
                  ▼                          ▼
┌──────────────────────────────┐  ┌─────────────────────────────┐
│                              │  │                             │
│   TEMPORAL SERVER API        │  │   CODEC SERVER              │
│                              │  │   (Port 8888)               │
│  - REST/gRPC Endpoints       │  │                             │
│  - Authentication            │  │  - POST /decode             │
│  - Workflow Operations       │  │  - POST /encode             │
│                              │  │                             │
└──────────────────────────────┘  └─────────────────────────────┘
```

### Level 3: Component Diagram - Core Application

```
┌──────────────────────────────────────────────────────────────────┐
│                      SvelteKit Application                       │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │                      ROUTING LAYER                         │ │
│  │                                                            │ │
│  │  src/routes/                                               │ │
│  │  ├── (app)/                  # Main application routes     │ │
│  │  │   ├── namespaces/         # Namespace-scoped routes    │ │
│  │  │   ├── schedules/          # Schedule management        │ │
│  │  │   ├── batch-operations/   # Batch operations           │ │
│  │  │   └── worker-deployments/ # Worker deployments         │ │
│  │  └── (login)/                # Authentication routes      │ │
│  │                                                            │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │                   COMPONENT LIBRARY                        │ │
│  │                                                            │ │
│  │  src/lib/                                                  │ │
│  │  ├── components/           # Feature components           │ │
│  │  │   ├── workflow/         # Workflow-specific            │ │
│  │  │   ├── schedules/        # Schedule components          │ │
│  │  │   └── batch-operations/ # Batch operation UI           │ │
│  │  │                                                         │ │
│  │  ├── holocene/             # Design System                │ │
│  │  │   ├── button.svelte     # Button component             │ │
│  │  │   ├── input.svelte      # Input component              │ │
│  │  │   ├── table.svelte      # Table component              │ │
│  │  │   └── modal.svelte      # Modal component              │ │
│  │  │                                                         │ │
│  │  ├── stores/               # State Management             │ │
│  │  │   ├── auth-user.ts      # Authentication state         │ │
│  │  │   ├── workflows.ts      # Workflow state               │ │
│  │  │   ├── settings.ts       # Application settings         │ │
│  │  │   └── persist-store.ts  # localStorage abstraction     │ │
│  │  │                                                         │ │
│  │  ├── services/             # API Services                 │ │
│  │  │   ├── workflow-service.ts  # Workflow CRUD             │ │
│  │  │   ├── schedule-service.ts  # Schedule CRUD             │ │
│  │  │   └── data-encoder.ts     # Codec integration          │ │
│  │  │                                                         │ │
│  │  ├── models/               # Data Transformations         │ │
│  │  │   ├── workflow-execution.ts                            │ │
│  │  │   ├── event-history/                                   │ │
│  │  │   └── filters.ts                                       │ │
│  │  │                                                         │ │
│  │  ├── utilities/            # Helper Functions             │ │
│  │  │   ├── request-from-api.ts  # HTTP client               │ │
│  │  │   ├── route-for.ts         # Route generation          │ │
│  │  │   ├── decode-payload.ts    # Payload decoding          │ │
│  │  │   └── format-time.ts       # Time formatting           │ │
│  │  │                                                         │ │
│  │  └── types/                # TypeScript Types             │ │
│  │      ├── api.ts            # API types                    │ │
│  │      ├── workflows.ts      # Workflow types               │ │
│  │      └── global.ts         # Global types                 │ │
│  │                                                            │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### Level 4: Code Level - Service Layer Detail

```
┌──────────────────────────────────────────────────────────────────┐
│                      Service Layer Architecture                  │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  workflow-service.ts (2500+ lines)                         │ │
│  │                                                            │ │
│  │  Fungsi Utama:                                             │ │
│  │  - listWorkflows()           # List workflow executions   │ │
│  │  - getWorkflowExecution()    # Get workflow details       │ │
│  │  - getWorkflowHistory()      # Get event history          │ │
│  │  - cancelWorkflow()          # Cancel workflow            │ │
│  │  - terminateWorkflow()       # Terminate workflow         │ │
│  │  - signalWorkflow()          # Send signal               │ │
│  │  - resetWorkflow()           # Reset workflow             │ │
│  │  - describeWorkflow()        # Get workflow metadata      │ │
│  │                                                            │ │
│  │  Dependencies:                                             │ │
│  │  ├── requestFromAPI()        # HTTP client                │ │
│  │  ├── toWorkflowExecution()   # Model transformer          │ │
│  │  ├── routeForApi()           # URL builder                │ │
│  │  └── handleError()           # Error handler              │ │
│  │                                                            │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  data-encoder.ts                                           │ │
│  │                                                            │ │
│  │  Fungsi Utama:                                             │ │
│  │  - decodePayloads()          # Decode via codec server    │ │
│  │  - encodePayloads()          # Encode via codec server    │ │
│  │  - createPayloadConverter()  # Factory method             │ │
│  │                                                            │ │
│  │  Security Features:                                        │ │
│  │  - HTTPS validation for credentials                       │ │
│  │  - Token-based authentication                             │ │
│  │  - Fallback to base64 decoding                            │ │
│  │                                                            │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  requestFromAPI() - HTTP Client                            │ │
│  │                                                            │ │
│  │  Features:                                                 │ │
│  │  - Native fetch() wrapper                                 │ │
│  │  - Authentication token management                        │ │
│  │  - Error handling with custom callbacks                   │ │
│  │  - Pagination token support                               │ │
│  │  - Request/response logging                               │ │
│  │  - BigInt JSON serialization                              │ │
│  │                                                            │ │
│  │  Flow:                                                     │ │
│  │  1. Build URL with route-for-api                          │ │
│  │  2. Add authentication headers                            │ │
│  │  3. Execute fetch request                                 │ │
│  │  4. Parse response with BigInt support                    │ │
│  │  5. Handle errors with toaster notifications              │ │
│  │  6. Return typed response                                 │ │
│  │                                                            │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 3. Design Pattern yang Digunakan

### 3.1 Observer Pattern (Svelte Stores)

**Lokasi**: `src/lib/stores/*`

**Implementasi**:
```typescript
// Writable store - mutable state
export const workflows = writable<WorkflowExecution[]>([]);

// Derived store - computed values
export const filteredWorkflows = derived(
  [workflows, searchQuery],
  ([$workflows, $query]) => {
    return $workflows.filter(w => w.workflowId.includes($query));
  }
);

// Subscribe di component
$: workflows.subscribe(value => {
  console.log('Workflows updated:', value);
});
```

**Keuntungan**:
- Reactive updates otomatis
- Decoupling antara data dan UI
- Easy to test
- Type-safe subscriptions

**Critical Files**:
- `src/lib/stores/workflows.ts` - Workflow state
- `src/lib/stores/auth-user.ts` - Authentication
- `src/lib/stores/persist-store.ts` - Persistence abstraction

### 3.2 Service Layer Pattern

**Lokasi**: `src/lib/services/*`

**Tujuan**: Encapsulate business logic dan API communication

**Struktur**:
```typescript
// Service definition
export class WorkflowService {
  async listWorkflows(params: ListParams): Promise<WorkflowExecution[]> {
    const response = await requestFromAPI<ApiResponse>('workflows', params);
    return response.executions.map(toWorkflowExecution);
  }

  async cancelWorkflow(workflow: string, run: string): Promise<void> {
    await requestFromAPI('workflow/cancel', {
      method: 'POST',
      body: { workflowId: workflow, runId: run }
    });
  }
}
```

**Benefits**:
- Single responsibility
- Testable in isolation
- Reusable across components
- Clear API boundaries

**Critical Services**:
- `workflow-service.ts` (2500+ lines) - Core workflow operations
- `data-encoder.ts` - Payload encoding/decoding
- `schedule-service.ts` - Schedule management
- `events-service.ts` - Event history fetching

### 3.3 Strategy Pattern (Codec Encoding)

**Lokasi**: `src/lib/services/data-encoder.ts`

**Implementasi**:
```typescript
interface PayloadEncoder {
  encode(payload: unknown): Promise<Payload>;
  decode(payload: Payload): Promise<unknown>;
}

class RemoteCodecEncoder implements PayloadEncoder {
  async encode(payload: unknown): Promise<Payload> {
    const response = await fetch(codecEndpoint, {
      method: 'POST',
      body: JSON.stringify(payload)
    });
    return response.json();
  }
}

class Base64Encoder implements PayloadEncoder {
  decode(payload: Payload): Promise<unknown> {
    return Promise.resolve(atob(payload.data));
  }
}

// Strategy selection
const encoder: PayloadEncoder = codecEndpoint
  ? new RemoteCodecEncoder(codecEndpoint)
  : new Base64Encoder();
```

**Use Cases**:
- Multiple encoding strategies (remote codec, base64, passthrough)
- Runtime strategy selection based on configuration
- Extensible for new encoding types

### 3.4 Factory Pattern

**Lokasi**: `src/lib/utilities/route-for.ts`, `src/lib/stores/persist-store.ts`

**Route Factory**:
```typescript
export function routeForWorkflow(params: {
  namespace: string;
  workflow: string;
  run: string;
}): string {
  return `/namespaces/${params.namespace}/workflows/${params.workflow}/${params.run}`;
}

export function routeForSchedule(params: {
  namespace: string;
  schedule: string;
}): string {
  return `/namespaces/${params.namespace}/schedules/${params.schedule}`;
}
```

**Store Factory**:
```typescript
export function persistStore<T>(
  key: string,
  initialValue: T,
  options?: PersistOptions
): Writable<T> {
  const store = writable(initialValue);

  // Setup localStorage sync
  // Setup BroadcastChannel sync

  return store;
}
```

### 3.5 Adapter Pattern

**Lokasi**: `svelte.config.js`

**Implementasi**:
```javascript
import adapter from '@sveltejs/adapter-static';
// or
import adapter from '@sveltejs/adapter-vercel';

const config = {
  kit: {
    adapter: adapter({
      pages: 'build',
      assets: 'build'
    })
  }
};
```

**Purpose**: Adapt SvelteKit app to different deployment targets (static, Vercel, Node)

### 3.6 Guard Pattern (Permission Checks)

**Lokasi**: `src/lib/utilities/is-authorized.ts`, `src/lib/utilities/workflow-actions.ts`

**Implementasi**:
```typescript
export function workflowCancelEnabled(
  settings: Settings,
  workflow: WorkflowExecution
): boolean {
  if (!settings.writeActions) return false;
  if (workflow.status !== 'Running') return false;
  if (!hasPermission('workflow:cancel')) return false;
  return true;
}

export function workflowTerminateEnabled(
  settings: Settings,
  workflow: WorkflowExecution
): boolean {
  if (!settings.writeActions) return false;
  if (workflow.status === 'Terminated') return false;
  return true;
}
```

**Benefits**:
- Centralized permission logic
- Reusable across components
- Type-safe checks
- Easy to test

### 3.7 Repository Pattern (API Abstraction)

**Lokasi**: `src/lib/utilities/request-from-api.ts`

**Implementasi**:
```typescript
export async function requestFromAPI<T>(
  route: string,
  options?: RequestOptions
): Promise<T> {
  const url = routeForApi(route, options.params);

  const response = await fetch(url, {
    headers: {
      'Authorization': `Bearer ${getAuthToken()}`,
      'Content-Type': 'application/json'
    },
    ...options
  });

  if (!response.ok) {
    throw new ApiError(response);
  }

  return parseWithBigInt<T>(await response.text());
}
```

**Benefits**:
- Single point of API access
- Consistent error handling
- Authentication management
- Request/response transformation

---

## 4. Struktur Direktori

### 4.1 Top-Level Structure

```
temporal-ui/
├── src/                    # Source code
├── tests/                  # Test suites
├── plugins/                # Vite plugins
├── .storybook/             # Component documentation
├── .husky/                 # Git hooks
├── .vscode/                # Editor settings
├── package.json            # Dependencies
├── svelte.config.js        # SvelteKit config
├── vite.config.ts          # Build config
├── vitest.config.ts        # Test config
├── playwright.config.ts    # E2E test config
├── tsconfig.json           # TypeScript config
└── tailwind.config.ts      # Styling config
```

### 4.2 Source Directory (`src/`)

```
src/
├── app.html                # HTML entry point
├── app.css                 # Global styles
├── app.d.ts                # Global types
├── hooks.client.ts         # Client hooks
├── hooks.server.ts         # Server hooks
│
├── lib/                    # Library code
│   ├── components/         # Feature components
│   ├── holocene/           # Design system
│   ├── services/           # Business logic
│   ├── stores/             # State management
│   ├── utilities/          # Helpers
│   ├── models/             # Data models
│   ├── types/              # TypeScript types
│   ├── i18n/               # Translations
│   ├── theme/              # Tailwind theme
│   ├── layouts/            # Layout components
│   ├── pages/              # Page components
│   └── runes/              # Svelte runes
│
├── routes/                 # SvelteKit routes
│   ├── (app)/              # Main app routes
│   └── (login)/            # Auth routes
│
└── fixtures/               # Test data
```

### 4.3 Routes Directory (`src/routes/`)

```
routes/
├── (app)/                              # Main application
│   ├── +layout.svelte                  # App layout
│   ├── +layout.ts                      # Data loader
│   │
│   ├── namespaces/                     # Namespace routes
│   │   └── [namespace]/
│   │       ├── +page.svelte            # Namespace home
│   │       │
│   │       ├── workflows/              # Workflow management
│   │       │   ├── +page.svelte        # Workflow list
│   │       │   ├── [workflow]/
│   │       │   │   └── [run]/
│   │       │   │       ├── +layout.ts  # Workflow loader
│   │       │   │       ├── history/    # Event history
│   │       │   │       ├── metadata/   # Metadata view
│   │       │   │       ├── query/      # Custom queries
│   │       │   │       └── ...
│   │       │   └── start-workflow/     # Create workflow
│   │       │
│   │       ├── schedules/              # Schedule management
│   │       │   ├── +page.svelte        # Schedule list
│   │       │   ├── create/             # Create schedule
│   │       │   └── [schedule]/
│   │       │       ├── +page.svelte    # Schedule detail
│   │       │       └── edit/           # Edit schedule
│   │       │
│   │       ├── task-queues/            # Task queue views
│   │       ├── batch-operations/       # Batch operations
│   │       └── worker-deployments/     # Worker info
│   │
│   └── import/                         # Import features
│       └── events/                     # Event import
│
└── (login)/                            # Authentication
    └── +page.svelte                    # Login page
```

### 4.4 Library Organization (`src/lib/`)

#### Components (`src/lib/components/`)
```
components/
├── workflow/                   # Workflow-specific
│   ├── workflow-actions.svelte
│   ├── workflow-history.svelte
│   ├── workflow-metadata.svelte
│   └── pending-activities.svelte
│
├── schedules/                  # Schedule components
│   ├── schedule-list.svelte
│   └── schedule-form.svelte
│
├── batch-operations/           # Batch UI
├── search-attribute-filter/    # Filtering
├── event/                      # Event display
└── ...                         # Other features
```

#### Stores (`src/lib/stores/`)
```
stores/
├── Core State
│   ├── auth-user.ts            # Authentication (persisted)
│   ├── settings.ts             # App settings
│   ├── namespaces.ts           # Namespaces
│   └── cluster.ts              # Cluster info
│
├── Feature Stores
│   ├── workflows.ts            # Workflow state
│   ├── schedules.ts            # Schedule state
│   ├── pagination.ts           # Pagination
│   └── search-attributes.ts    # Search state
│
├── UI State
│   ├── toaster.ts              # Notifications
│   ├── dark-mode.ts            # Theme (persisted)
│   └── time-format.ts          # Time preferences
│
└── Infrastructure
    └── persist-store.ts        # Persistence helper
```

#### Services (`src/lib/services/`)
```
services/
├── workflow-service.ts         # Workflow CRUD (2500+ lines)
├── schedule-service.ts         # Schedule operations
├── data-encoder.ts             # Payload encoding
├── events-service.ts           # Event history
├── namespaces-service.ts       # Namespace info
├── batch-service.ts            # Batch operations
└── settings-service.ts         # Settings fetch
```

#### Utilities (`src/lib/utilities/`)
```
utilities/
├── API & Data
│   ├── request-from-api.ts     # HTTP client
│   ├── route-for-api.ts        # API URLs
│   ├── decode-payload.ts       # Payload decoding
│   └── parse-with-big-int.ts   # BigInt JSON
│
├── Routing
│   ├── route-for.ts            # App routes
│   └── navigate-to-url.ts      # Navigation
│
├── Domain Logic
│   ├── query/                  # Query building
│   ├── workflow-actions.ts     # Action utilities
│   └── is-authorized.ts        # Permissions
│
└── Formatting
    ├── format-time.ts          # Time formatting
    └── screaming-enums.ts      # Enum display
```

---

## 5. Komponen Kritis

### 5.1 Authentication System

**Kritikalitas**: VERY HIGH

**Lokasi**:
- `src/lib/stores/auth-user.ts` - Auth state
- `src/routes/(app)/+layout.ts` - Auth check
- `src/lib/utilities/is-authorized.ts` - Permission checks

**Alur Kerja**:
1. User mengakses aplikasi
2. Server check auth settings via `+layout.ts`
3. Jika auth required, redirect ke login
4. Login page initiate OAuth/OIDC flow
5. Callback menyimpan token ke auth-user store
6. Token persisted ke localStorage + BroadcastChannel sync
7. Setiap API request include Authorization header

**Perhatian Khusus**:
- Token harus secure (HTTPS only)
- Logout harus clear semua stored tokens
- BroadcastChannel untuk sync antar tabs
- Handle token expiration gracefully

### 5.2 Workflow Service

**Kritikalitas**: VERY HIGH

**Lokasi**: `src/lib/services/workflow-service.ts` (2500+ lines)

**Fungsi Kritis**:
- `listWorkflows()` - List dengan pagination dan filtering
- `getWorkflowExecution()` - Detail workflow
- `getWorkflowHistory()` - Event history (bisa sangat besar)
- `cancelWorkflow()` - Cancel execution (destructive)
- `terminateWorkflow()` - Force stop (destructive)
- `resetWorkflow()` - Reset to event (destructive)
- `signalWorkflow()` - Send signal to running workflow

**Perhatian Khusus**:
- Event history bisa sangat besar (jutaan events) - perlu pagination
- Destructive actions harus ada confirmation
- Error handling harus robust (retry logic)
- BigInt support untuk large event IDs
- Pagination token management

**Error Scenarios**:
- Network timeout untuk large history
- Workflow already completed saat action
- Permission denied
- Invalid event ID untuk reset

### 5.3 Data Encoder Service

**Kritikalitas**: HIGH

**Lokasi**: `src/lib/services/data-encoder.ts`

**Fungsi**:
- Decode payloads via remote codec server
- Encode payloads untuk signal/query
- Fallback ke base64 decoding

**Security Considerations**:
- HTTPS required untuk credentials
- Token-based auth untuk codec endpoint
- Validate codec response format
- Handle codec server unavailable

**Flow**:
```
1. Check if codec endpoint configured
2. Validate HTTPS for credentials
3. POST payload to codec /decode
4. Include auth token if configured
5. Parse response
6. Fallback to base64 if codec fails
```

**Perhatian Khusus**:
- Codec server bisa lambat (timeout 30s)
- Payload bisa sangat besar (limit 4MB)
- Error di codec tidak boleh crash UI
- Cache decoded payloads untuk performance

### 5.4 Event History Processing

**Kritikalitas**: HIGH

**Lokasi**:
- `src/lib/models/event-history/to-event-history.ts`
- `src/lib/models/event-history/get-event-categorization.ts`

**Fungsi**:
- Group events by workflow tasks
- Categorize event types
- Calculate event relationships
- Simplify event attributes

**Challenge**:
- Event history bisa jutaan events
- Complex grouping logic
- Event dependencies (parent-child)
- Performance critical untuk large histories

**Perhatian Khusus**:
- Virtual scrolling untuk large lists
- Lazy loading event details
- Efficient grouping algorithm
- Memory management untuk large datasets

### 5.5 State Persistence (persist-store.ts)

**Kritikalitas**: MEDIUM-HIGH

**Lokasi**: `src/lib/stores/persist-store.ts`

**Fungsi**:
- Persist store ke localStorage
- Sync state antar browser tabs via BroadcastChannel
- Handle storage quota exceeded
- Migration untuk schema changes

**Stores yang Persisted**:
- `auth-user` - Authentication
- `dark-mode` - Theme preference
- `time-format` - Time preferences
- `data-encoder-config` - Codec settings
- `configurable-table-columns` - Table layout
- Recent searches

**Perhatian Khusus**:
- Storage quota (5-10MB)
- Handle corrupted localStorage data
- Version migration strategy
- BroadcastChannel browser compatibility

### 5.6 Request Client (request-from-api.ts)

**Kritikalitas**: VERY HIGH

**Lokasi**: `src/lib/utilities/request-from-api.ts`

**Fungsi**:
- Wrap fetch() untuk Temporal API
- Handle authentication
- Error handling & retry
- BigInt JSON parsing
- Pagination support

**Features**:
```typescript
requestFromAPI<T>(route, {
  params: { query: 'WorkflowType="MyType"' },
  token: nextPageToken,
  onError: (error) => handleError(error),
  timeout: 30000
})
```

**Error Handling**:
- Network errors → Retry dengan backoff
- 401 Unauthorized → Redirect to login
- 403 Forbidden → Show permission error
- 500 Server Error → Show error message
- Timeout → Show timeout message

**Perhatian Khusus**:
- Timeout untuk long-running requests
- Abort controller untuk cancel requests
- Request deduplication
- Rate limiting handling

### 5.7 Routing System

**Kritikalitas**: MEDIUM

**Lokasi**:
- `src/lib/utilities/route-for.ts` - App routes
- `src/lib/utilities/route-for-api.ts` - API routes
- `src/routes/` - Route definitions

**Type-Safe Routes**:
```typescript
routeForWorkflow({
  namespace: 'production',
  workflow: 'my-workflow-id',
  run: 'my-run-id'
})
// Returns: /namespaces/production/workflows/my-workflow-id/my-run-id
```

**Perhatian Khusus**:
- URL encoding untuk special characters
- Namespace validation
- Route parameter validation
- Handle missing parameters gracefully

---

## 6. Data Flow Architecture

### 6.1 Complete Data Flow Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                         USER INTERACTION                         │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                     SVELTE COMPONENT                             │
│                                                                  │
│  - User clicks button                                            │
│  - Form submission                                               │
│  - Search query                                                  │
│                                                                  │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                      EVENT HANDLER                               │
│                                                                  │
│  async function handleAction() {                                 │
│    await workflowService.cancelWorkflow(workflow, run);          │
│  }                                                               │
│                                                                  │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                      SERVICE LAYER                               │
│                                                                  │
│  export async function cancelWorkflow(                           │
│    workflow: string,                                             │
│    run: string                                                   │
│  ): Promise<void> {                                              │
│    const response = await requestFromAPI(...);                   │
│    workflows.update(list => ...);  // Update store               │
│  }                                                               │
│                                                                  │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                      API CLIENT                                  │
│                                                                  │
│  export async function requestFromAPI<T>(                        │
│    route: string,                                                │
│    options: RequestOptions                                       │
│  ): Promise<T> {                                                 │
│    const url = routeForApi(route, options.params);               │
│    const response = await fetch(url, {                           │
│      headers: { Authorization: `Bearer ${token}` }               │
│    });                                                           │
│    return parseWithBigInt(await response.text());                │
│  }                                                               │
│                                                                  │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             │ HTTP Request
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                      TEMPORAL SERVER API                         │
│                                                                  │
│  POST /api/v1/namespaces/{namespace}/workflows/{id}/{run}/cancel │
│                                                                  │
│  Response: { }                                                   │
│                                                                  │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             │ Response
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                      MODEL TRANSFORMATION                        │
│                                                                  │
│  const execution = toWorkflowExecution(apiResponse);             │
│                                                                  │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                      SVELTE STORE UPDATE                         │
│                                                                  │
│  workflows.update(list => {                                      │
│    return list.map(w =>                                          │
│      w.id === workflow ? { ...w, status: 'Canceled' } : w        │
│    );                                                            │
│  });                                                             │
│                                                                  │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             │ Reactive Update
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                      COMPONENT RE-RENDER                         │
│                                                                  │
│  {#each $workflows as workflow}                                  │
│    <WorkflowCard {workflow} />                                   │
│  {/each}                                                         │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 6.2 Workflow List Flow (dengan Pagination)

```
[User visits /namespaces/default/workflows]
           │
           ▼
[+page.ts load() function]
           │
           ├─→ [Load settings from settings-service]
           ├─→ [Load namespaces from namespaces-service]
           └─→ [Load workflows from workflow-service]
                     │
                     ▼
           [requestFromAPI('workflows', {
              params: { pageSize: 50 }
            })]
                     │
                     ▼
           [Temporal API returns:
              - executions[]
              - nextPageToken
           ]
                     │
                     ▼
           [Transform dengan toWorkflowExecution()]
                     │
                     ▼
           [Update workflows store]
                     │
                     ▼
           [Component subscribes dengan $workflows]
                     │
                     ▼
           [Render workflow table]
                     │
                     ▼
           [User clicks "Next Page"]
                     │
                     ▼
           [Load more dengan nextPageToken]
                     │
                     └─→ [Repeat cycle]
```

### 6.3 Event History Flow (Complex)

```
[Load workflow detail page]
           │
           ▼
[+layout.ts untuk workflow/[run]]
           │
           ├─→ [getWorkflowExecution()] → Basic info
           └─→ [getWorkflowHistory()] → Full event history
                     │
                     ▼
           [Temporal API returns events[]]
                     │
                     ▼
           [Process dengan toEventHistory()]
                     │
                     ├─→ [Categorize events]
                     ├─→ [Group by workflow task]
                     ├─→ [Calculate relationships]
                     └─→ [Simplify attributes]
                           │
                           ▼
                  [Store processed events]
                           │
                           ▼
                  [Render grouped events]
                           │
                           ▼
                  [User expands event group]
                           │
                           ▼
                  [Lazy decode payloads]
                           │
                           ├─→ [Check codec endpoint]
                           ├─→ [POST to /decode]
                           └─→ [Display decoded data]
```

---

## 7. State Management

### 7.1 Store Hierarchy

```
Global Application State
├── Authentication & User
│   └── auth-user.ts (persisted)
│       - user profile
│       - access token
│       - permissions
│
├── Application Settings
│   ├── settings.ts
│   │   - feature flags
│   │   - capabilities
│   │   - API endpoints
│   ├── namespaces.ts
│   │   - available namespaces
│   │   - current namespace
│   └── cluster.ts
│       - cluster information
│       - server version
│
├── Feature State
│   ├── workflows.ts
│   │   - workflow list
│   │   - filters
│   │   - selected workflow
│   ├── schedules.ts
│   │   - schedule list
│   │   - current schedule
│   └── batch-operations.ts
│       - operation list
│       - operation status
│
├── UI State
│   ├── pagination.ts
│   │   - current page
│   │   - page size
│   │   - total items
│   ├── toaster.ts
│   │   - notifications
│   │   - toast queue
│   ├── dark-mode.ts (persisted)
│   │   - theme preference
│   └── time-format.ts (persisted)
│       - timezone
│       - format preference
│
└── Configuration (Persisted)
    ├── data-encoder-config.ts
    │   - codec endpoint
    │   - include credentials
    ├── configurable-table-columns.ts
    │   - visible columns
    │   - column order
    └── recent-searches.ts (planned)
        - search history
```

### 7.2 Persist Store Pattern

**Implementation**: `src/lib/stores/persist-store.ts`

```typescript
export function persistStore<T>(
  key: string,
  initialValue: T,
  options?: {
    syncTabs?: boolean;
    storage?: Storage;
  }
): Writable<T> {
  // 1. Load dari localStorage
  const stored = localStorage.getItem(key);
  const initial = stored ? JSON.parse(stored) : initialValue;

  // 2. Create writable store
  const store = writable<T>(initial);

  // 3. Subscribe to changes → save to localStorage
  store.subscribe(value => {
    localStorage.setItem(key, JSON.stringify(value));
  });

  // 4. Setup BroadcastChannel untuk sync antar tabs
  if (options?.syncTabs) {
    const channel = new BroadcastChannel(key);

    channel.onmessage = (event) => {
      store.set(event.data);
    };

    store.subscribe(value => {
      channel.postMessage(value);
    });
  }

  return store;
}
```

**Usage**:
```typescript
export const authUser = persistStore<AuthUser | null>(
  'temporal-ui:auth-user',
  null,
  { syncTabs: true }
);
```

### 7.3 Derived Store Pattern

```typescript
// Base stores
export const workflows = writable<WorkflowExecution[]>([]);
export const searchQuery = writable<string>('');
export const statusFilter = writable<WorkflowStatus | null>(null);

// Derived store - auto-updates saat dependencies berubah
export const filteredWorkflows = derived(
  [workflows, searchQuery, statusFilter],
  ([$workflows, $query, $status]) => {
    return $workflows
      .filter(w => {
        if ($query && !w.workflowId.includes($query)) return false;
        if ($status && w.status !== $status) return false;
        return true;
      });
  }
);

// Usage di component
$: visibleWorkflows = $filteredWorkflows;
```

---

## 8. Security Architecture

### 8.1 Authentication Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    User Access Application                  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│           Server Checks Auth Settings (+layout.ts)          │
│                                                             │
│  const settings = await getSettings();                      │
│  if (settings.auth.enabled) {                               │
│    // Redirect to login                                     │
│  }                                                           │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼ (if auth required)
┌─────────────────────────────────────────────────────────────┐
│                    Redirect to Login Page                   │
│                                                             │
│  /login?redirect=/original-url                              │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                  OAuth/OIDC Flow Initiated                  │
│                                                             │
│  1. User clicks "Sign in with SSO"                          │
│  2. Redirect to identity provider                           │
│  3. User authenticates                                      │
│  4. Provider redirects to callback URL                      │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                  Callback Handler                           │
│                                                             │
│  1. Extract auth code from URL                              │
│  2. Exchange code for access token                          │
│  3. Validate token                                          │
│  4. Store in authUser store                                 │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│              Token Stored (localStorage + memory)           │
│                                                             │
│  authUser.set({                                             │
│    email: 'user@example.com',                               │
│    accessToken: 'eyJhbGc...',                               │
│    permissions: ['workflow:read', 'workflow:write']         │
│  });                                                        │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│            All API Requests Include Token                   │
│                                                             │
│  fetch(url, {                                               │
│    headers: {                                               │
│      'Authorization': `Bearer ${$authUser.accessToken}`     │
│    }                                                        │
│  })                                                         │
└─────────────────────────────────────────────────────────────┘
```

### 8.2 Authorization Checks

**Location**: `src/lib/utilities/is-authorized.ts`

```typescript
export function isAuthorized(
  permission: Permission,
  user: AuthUser | null,
  settings: Settings
): boolean {
  // 1. Check if auth is enabled
  if (!settings.auth.enabled) return true;

  // 2. Check if user is logged in
  if (!user) return false;

  // 3. Check if user has permission
  if (!user.permissions.includes(permission)) {
    return false;
  }

  // 4. Check namespace-specific permissions (Cloud)
  if (settings.cloud && permission.includes('write')) {
    return user.namespaces.includes(currentNamespace);
  }

  return true;
}
```

### 8.3 Content Security Policy (CSP)

**Location**: `src/routes/(app)/render/+server.ts`

```typescript
export async function POST({ request }) {
  const { markdown } = await request.json();

  // Generate unique nonce
  const nonce = crypto.randomUUID();

  const html = markdownToHtml(markdown);

  return new Response(html, {
    headers: {
      'Content-Type': 'text/html',
      'Content-Security-Policy': [
        `default-src 'none'`,
        `script-src 'strict-dynamic' 'nonce-${nonce}'`,
        `style-src 'unsafe-inline'`,
        `img-src data: https:`,
        `frame-ancestors 'none'`
      ].join('; ')
    }
  });
}
```

**Protection Against**:
- XSS attacks
- Clickjacking
- Data injection
- Unauthorized scripts

### 8.4 Input Validation

**Runtime Validation dengan Zod**:

```typescript
import { z } from 'zod';

const WorkflowInputSchema = z.object({
  workflowId: z.string().min(1).max(255),
  taskQueue: z.string().min(1),
  input: z.unknown(),
  searchAttributes: z.record(z.unknown()).optional(),
  memo: z.record(z.unknown()).optional()
});

export async function startWorkflow(data: unknown) {
  // Validate input
  const validated = WorkflowInputSchema.parse(data);

  // Safe to use
  return requestFromAPI('workflows', {
    method: 'POST',
    body: validated
  });
}
```

### 8.5 Data Encoding Security

**Codec Endpoint Validation**:

```typescript
export function validateCodecEndpoint(
  endpoint: string,
  includeCredentials: boolean
): boolean {
  // 1. Must be valid URL
  const url = new URL(endpoint);

  // 2. HTTPS required if credentials included
  if (includeCredentials && url.protocol !== 'https:') {
    throw new Error('HTTPS required when including credentials');
  }

  // 3. Validate hostname (prevent SSRF)
  if (url.hostname === 'localhost' && includeCredentials) {
    throw new Error('Cannot include credentials for localhost');
  }

  return true;
}
```

### 8.6 XSS Prevention

**Svelte Built-in Escaping**:
```svelte
<!-- Safe - automatically escaped -->
<div>{userInput}</div>

<!-- Dangerous - only use with trusted data -->
<div>{@html trustedHtml}</div>
```

**Payload Display**:
```typescript
export function displayPayload(payload: Payload): string {
  // 1. Decode base64
  const decoded = atob(payload.data);

  // 2. Parse JSON safely
  let parsed;
  try {
    parsed = JSON.parse(decoded);
  } catch {
    return '[Invalid JSON]';
  }

  // 3. Sanitize for display
  return JSON.stringify(parsed, null, 2);
}
```

---

## Kesimpulan

Arsitektur Temporal UI dibangun dengan prinsip:

1. **Separation of Concerns**: Jelas pemisahan antara UI, business logic, dan data access
2. **Type Safety**: TypeScript di semua layer untuk prevent runtime errors
3. **Reactive Architecture**: Svelte stores untuk state management yang reaktif
4. **Security First**: Authentication, authorization, CSP, input validation
5. **Scalability**: Service layer, pagination, lazy loading untuk handle large datasets
6. **Maintainability**: Clear patterns, reusable components, comprehensive typing
7. **Performance**: Code splitting, lazy loading, efficient rendering
8. **Testability**: Unit tests, integration tests, E2E tests dengan Playwright

Design patterns yang digunakan (Observer, Service Layer, Strategy, Factory, Guard) membuat codebase mudah dipahami, di-maintain, dan di-extend untuk fitur baru.
