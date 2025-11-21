# Cara Kerja Code Temporal UI - Detail Teknis

## Daftar Isi
- [1. Lifecycle Aplikasi](#1-lifecycle-aplikasi)
- [2. Request-Response Flow](#2-request-response-flow)
- [3. State Management Detail](#3-state-management-detail)
- [4. Routing dan Navigation](#4-routing-dan-navigation)
- [5. Component Lifecycle](#5-component-lifecycle)
- [6. API Integration](#6-api-integration)
- [7. Data Transformation Pipeline](#7-data-transformation-pipeline)
- [8. Event History Processing](#8-event-history-processing)
- [9. Form Handling](#9-form-handling)
- [10. Authentication Flow](#10-authentication-flow)
- [11. Payload Encoding/Decoding](#11-payload-encodingdecoding)
- [12. Pagination Mechanism](#12-pagination-mechanism)
- [13. Error Handling](#13-error-handling)
- [14. Performance Optimization](#14-performance-optimization)

---

## 1. Lifecycle Aplikasi

### 1.1 Application Bootstrap

**File**: `src/app.html`, `src/hooks.client.ts`, `src/hooks.server.ts`

```
[Browser loads app.html]
        │
        ▼
[Vite injects compiled JavaScript]
        │
        ▼
[SvelteKit initialization]
        │
        ├─→ [Client hooks (hooks.client.ts)]
        │   └─→ Polyfill crypto untuk Web Crypto API
        │
        └─→ [Server hooks (hooks.server.ts)]
            └─→ Setup request handling
        │
        ▼
[Root layout (+layout.svelte) mounted]
        │
        ├─→ [Load function (+layout.ts) executes]
        │   ├─→ Fetch settings dari server
        │   ├─→ Check authentication status
        │   └─→ Load initial data (namespaces, cluster info)
        │
        ▼
[App layout renders]
        │
        ├─→ [Initialize stores]
        │   ├─→ Load persisted stores dari localStorage
        │   ├─→ Setup BroadcastChannel untuk tab sync
        │   └─→ Subscribe to reactive updates
        │
        ▼
[Page component renders]
        │
        └─→ Application ready
```

### 1.2 Server-Side Rendering (SSR)

SvelteKit melakukan SSR untuk initial page load:

```typescript
// src/routes/(app)/+layout.ts
export async function load({ fetch, url }) {
  // 1. Server-side fetch (saat SSR)
  const settings = await getSettings(fetch);

  // 2. Check auth requirement
  if (settings.auth.enabled && !isAuthenticated()) {
    throw redirect(302, '/login');
  }

  // 3. Load initial data
  const [namespaces, cluster] = await Promise.all([
    getNamespaces(fetch),
    getClusterInfo(fetch)
  ]);

  // 4. Return data to component
  return {
    settings,
    namespaces,
    cluster
  };
}
```

**Keuntungan SSR**:
- Faster First Contentful Paint (FCP)
- SEO-friendly (jika diperlukan)
- Data tersedia saat component mount
- No loading spinner untuk initial data

### 1.3 Client-Side Hydration

Setelah SSR, client-side code "hydrates" HTML:

```
[Server sends rendered HTML + data]
        │
        ▼
[Browser displays HTML (fast)]
        │
        ▼
[JavaScript downloads dan executes]
        │
        ▼
[Svelte attaches event listeners]
        │
        ▼
[Application becomes interactive]
```

---

## 2. Request-Response Flow

### 2.1 Complete HTTP Request Flow

```typescript
// 1. USER ACTION - Component
async function handleCancelWorkflow() {
  try {
    // 2. Call service
    await cancelWorkflow(namespace, workflowId, runId);

    // 3. Show success notification
    toaster.push({
      message: 'Workflow canceled successfully',
      variant: 'success'
    });
  } catch (error) {
    // 4. Handle error
    handleError(error);
  }
}

// 2. SERVICE LAYER - src/lib/services/workflow-service.ts
export async function cancelWorkflow(
  namespace: string,
  workflowId: string,
  runId: string
): Promise<void> {
  // 3. Build API route
  const route = routeForApi('workflow.cancel', {
    namespace,
    workflowId,
    runId
  });

  // 4. Execute HTTP request
  await requestFromAPI(route, {
    method: 'POST',
    body: {
      namespace,
      execution: {
        workflowId,
        runId
      }
    }
  });

  // 5. Update local state
  workflows.update(list =>
    list.map(w =>
      w.workflowId === workflowId && w.runId === runId
        ? { ...w, status: 'Canceled' }
        : w
    )
  );
}

// 3. HTTP CLIENT - src/lib/utilities/request-from-api.ts
export async function requestFromAPI<T>(
  route: string,
  options: RequestOptions = {}
): Promise<T> {
  // 1. Get auth token
  const token = get(authUser)?.accessToken;

  // 2. Build headers
  const headers = {
    'Content-Type': 'application/json',
    ...(token && { Authorization: `Bearer ${token}` })
  };

  // 3. Execute fetch
  const response = await fetch(route, {
    ...options,
    headers: {
      ...headers,
      ...options.headers
    },
    body: options.body ? stringifyWithBigInt(options.body) : undefined
  });

  // 4. Handle HTTP errors
  if (!response.ok) {
    throw new ApiError(response.status, await response.text());
  }

  // 5. Parse response (dengan BigInt support)
  const text = await response.text();
  return parseWithBigInt<T>(text);
}
```

### 2.2 Route Building Process

```typescript
// src/lib/utilities/route-for-api.ts
export function routeForApi(
  routeName: string,
  params: Record<string, string>
): string {
  // 1. Get base URL
  const baseUrl = getApiUrl(); // dari settings atau env

  // 2. Build path berdasarkan route name
  const routes = {
    'workflows': '/api/v1/namespaces/{namespace}/workflows',
    'workflow.cancel': '/api/v1/namespaces/{namespace}/workflows/{workflowId}/runs/{runId}/cancel',
    'workflow.terminate': '/api/v1/namespaces/{namespace}/workflows/{workflowId}/runs/{runId}/terminate',
    // ... etc
  };

  let path = routes[routeName];

  // 3. Replace path parameters
  for (const [key, value] of Object.entries(params)) {
    path = path.replace(`{${key}}`, encodeURIComponent(value));
  }

  // 4. Return full URL
  return `${baseUrl}${path}`;
}
```

### 2.3 Error Response Handling

```typescript
// src/lib/utilities/handle-error.ts
export function handleError(error: unknown): void {
  // 1. Type check error
  if (error instanceof ApiError) {
    // 2. Handle berdasarkan status code
    switch (error.status) {
      case 401:
        // Unauthorized - redirect to login
        authUser.set(null);
        goto('/login');
        break;

      case 403:
        // Forbidden - show permission error
        toaster.push({
          message: 'You do not have permission to perform this action',
          variant: 'error'
        });
        break;

      case 404:
        // Not found
        toaster.push({
          message: 'Resource not found',
          variant: 'error'
        });
        break;

      case 500:
        // Server error
        toaster.push({
          message: error.message || 'Server error occurred',
          variant: 'error'
        });
        break;

      default:
        // Generic error
        toaster.push({
          message: 'An unexpected error occurred',
          variant: 'error'
        });
    }
  } else if (error instanceof Error) {
    // 3. Handle JavaScript errors
    console.error('Error:', error);
    toaster.push({
      message: error.message,
      variant: 'error'
    });
  } else {
    // 4. Unknown error
    console.error('Unknown error:', error);
    toaster.push({
      message: 'An unexpected error occurred',
      variant: 'error'
    });
  }
}
```

---

## 3. State Management Detail

### 3.1 Writable Store Implementation

```typescript
// src/lib/stores/workflows.ts
import { writable, derived } from 'svelte/store';

export const workflows = writable<WorkflowExecution[]>([]);

// Update store dari service
export function updateWorkflowList(newWorkflows: WorkflowExecution[]) {
  workflows.set(newWorkflows);
}

// Append workflows (pagination)
export function appendWorkflows(moreWorkflows: WorkflowExecution[]) {
  workflows.update(current => [...current, ...moreWorkflows]);
}

// Update single workflow
export function updateWorkflow(
  workflowId: string,
  runId: string,
  updates: Partial<WorkflowExecution>
) {
  workflows.update(list =>
    list.map(w =>
      w.workflowId === workflowId && w.runId === runId
        ? { ...w, ...updates }
        : w
    )
  );
}
```

### 3.2 Derived Store Implementation

```typescript
// Derived store - computed values
export const filteredWorkflows = derived(
  [workflows, searchQuery, statusFilter, timeRangeFilter],
  ([$workflows, $query, $status, $timeRange]) => {
    return $workflows.filter(workflow => {
      // 1. Search query filter
      if ($query) {
        const matchesQuery =
          workflow.workflowId.toLowerCase().includes($query.toLowerCase()) ||
          workflow.workflowType.toLowerCase().includes($query.toLowerCase());

        if (!matchesQuery) return false;
      }

      // 2. Status filter
      if ($status && workflow.status !== $status) {
        return false;
      }

      // 3. Time range filter
      if ($timeRange) {
        const startTime = new Date(workflow.startTime);
        if (startTime < $timeRange.start || startTime > $timeRange.end) {
          return false;
        }
      }

      return true;
    });
  }
);

// Usage di component
$: visibleWorkflows = $filteredWorkflows;
```

### 3.3 Persist Store Implementation Detail

```typescript
// src/lib/stores/persist-store.ts
export function persistStore<T>(
  key: string,
  initialValue: T,
  options: PersistOptions = {}
): Writable<T> {
  const {
    syncTabs = true,
    storage = localStorage,
    serializer = JSON
  } = options;

  // 1. Load dari storage
  function loadFromStorage(): T {
    try {
      const stored = storage.getItem(key);
      return stored ? serializer.parse(stored) : initialValue;
    } catch (error) {
      console.error(`Error loading ${key} from storage:`, error);
      return initialValue;
    }
  }

  // 2. Create base store
  const store = writable<T>(loadFromStorage());

  // 3. Subscribe to changes → save to storage
  store.subscribe(value => {
    try {
      storage.setItem(key, serializer.stringify(value));
    } catch (error) {
      // Handle quota exceeded
      if (error.name === 'QuotaExceededError') {
        console.error('Storage quota exceeded');
        // Fallback: hapus old data atau notify user
      }
    }
  });

  // 4. Setup tab sync via BroadcastChannel
  if (syncTabs && typeof BroadcastChannel !== 'undefined') {
    const channel = new BroadcastChannel(`persist-store:${key}`);

    // Listen for updates dari tabs lain
    channel.addEventListener('message', (event) => {
      store.set(event.data);
    });

    // Broadcast updates ke tabs lain
    store.subscribe(value => {
      channel.postMessage(value);
    });

    // Cleanup on page unload
    window.addEventListener('beforeunload', () => {
      channel.close();
    });
  }

  // 5. Listen for storage events (fallback untuk browsers tanpa BroadcastChannel)
  if (typeof window !== 'undefined') {
    window.addEventListener('storage', (event) => {
      if (event.key === key && event.newValue) {
        try {
          const newValue = serializer.parse(event.newValue);
          store.set(newValue);
        } catch (error) {
          console.error('Error parsing storage event:', error);
        }
      }
    });
  }

  return store;
}
```

### 3.4 Store Subscription di Component

```svelte
<!-- src/lib/components/workflow-list.svelte -->
<script lang="ts">
  import { workflows, filteredWorkflows } from '$lib/stores/workflows';
  import { searchQuery } from '$lib/stores/search';

  // Method 1: Auto-subscription dengan $
  $: console.log('Workflows updated:', $workflows.length);

  // Method 2: Manual subscription (lebih kontrol)
  let unsubscribe: () => void;

  $effect(() => {
    unsubscribe = workflows.subscribe(value => {
      console.log('Workflows changed:', value);
    });

    return () => {
      unsubscribe?.(); // Cleanup
    };
  });

  // Method 3: Derived value
  $: visibleWorkflows = $filteredWorkflows;
</script>

{#each visibleWorkflows as workflow}
  <WorkflowCard {workflow} />
{/each}
```

---

## 4. Routing dan Navigation

### 4.1 SvelteKit Routing System

**File Structure → Routes**:
```
src/routes/
├── (app)/
│   └── namespaces/
│       └── [namespace]/
│           └── workflows/
│               └── +page.svelte

Maps to: /namespaces/:namespace/workflows
```

### 4.2 Load Function Execution

```typescript
// src/routes/(app)/namespaces/[namespace]/workflows/+page.ts
export async function load({ params, url, fetch }) {
  const { namespace } = params;

  // 1. Extract query parameters
  const query = url.searchParams.get('query') || '';
  const pageSize = parseInt(url.searchParams.get('pageSize') || '50');
  const nextPageToken = url.searchParams.get('nextPageToken');

  // 2. Fetch data server-side
  const response = await requestFromAPI<ListWorkflowExecutionsResponse>(
    'workflows',
    {
      params: {
        namespace,
        query,
        pageSize: pageSize.toString(),
        ...(nextPageToken && { nextPageToken })
      }
    },
    fetch // Use SvelteKit's fetch for SSR
  );

  // 3. Transform data
  const workflows = response.executions.map(toWorkflowExecution);

  // 4. Return data to component
  return {
    namespace,
    workflows,
    nextPageToken: response.nextPageToken,
    query
  };
}
```

```svelte
<!-- src/routes/(app)/namespaces/[namespace]/workflows/+page.svelte -->
<script lang="ts">
  import type { PageData } from './$types';

  // Data dari load function tersedia di props
  let { data }: { data: PageData } = $props();

  // Access loaded data
  $: ({ namespace, workflows, nextPageToken } = data);
</script>

<h1>Workflows in {namespace}</h1>

{#each workflows as workflow}
  <WorkflowCard {workflow} />
{/each}

{#if nextPageToken}
  <Button href="?nextPageToken={nextPageToken}">Load More</Button>
{/if}
```

### 4.3 Programmatic Navigation

```typescript
import { goto } from '$app/navigation';
import { routeForWorkflow } from '$lib/utilities/route-for';

// Navigate to workflow detail
async function handleWorkflowClick(workflow: WorkflowExecution) {
  const route = routeForWorkflow({
    namespace: workflow.namespace,
    workflow: workflow.workflowId,
    run: workflow.runId
  });

  await goto(route);
}

// Navigate dengan query params
async function handleSearch(query: string) {
  const url = new URL(window.location.href);
  url.searchParams.set('query', query);

  await goto(url.toString());
}

// Navigate dengan state
await goto('/workflows', {
  state: { selectedWorkflow: workflow }
});
```

### 4.4 Route Guards (Protection)

```typescript
// src/routes/(app)/+layout.ts
export async function load({ fetch, url }) {
  const settings = await getSettings(fetch);

  // 1. Check authentication
  if (settings.auth.enabled) {
    const user = get(authUser);

    if (!user) {
      // Not authenticated → redirect to login
      throw redirect(302, `/login?redirect=${encodeURIComponent(url.pathname)}`);
    }
  }

  // 2. Check authorization
  if (url.pathname.includes('/schedules') && !settings.scheduleActions) {
    // Feature disabled → redirect to home
    throw redirect(302, '/');
  }

  return { settings };
}
```

---

## 5. Component Lifecycle

### 5.1 Svelte 5 Runes Lifecycle

```svelte
<script lang="ts">
  import { onMount } from 'svelte';

  // Props (reactive)
  let { workflow, namespace }: Props = $props();

  // State (reactive)
  let isExpanded = $state(false);
  let eventHistory = $state<Event[]>([]);

  // Derived (computed)
  const formattedStartTime = $derived(
    formatTime(workflow.startTime, $timeFormat)
  );

  // Effect (side effects)
  $effect(() => {
    console.log('Workflow updated:', workflow.workflowId);

    // Cleanup function
    return () => {
      console.log('Component unmounting');
    };
  });

  // Effect with dependencies
  $effect(() => {
    if (isExpanded) {
      loadEventHistory();
    }
  });

  // OnMount (legacy, masih supported)
  onMount(() => {
    console.log('Component mounted');

    return () => {
      console.log('Component will unmount');
    };
  });

  async function loadEventHistory() {
    const events = await getWorkflowHistory(namespace, workflow.workflowId, workflow.runId);
    eventHistory = events;
  }
</script>

<div>
  <h2>{workflow.workflowId}</h2>
  <p>Started: {formattedStartTime}</p>

  <button onclick={() => isExpanded = !isExpanded}>
    {isExpanded ? 'Hide' : 'Show'} History
  </button>

  {#if isExpanded}
    {#each eventHistory as event}
      <EventCard {event} />
    {/each}
  {/if}
</div>
```

### 5.2 Component Communication

**Parent → Child (Props)**:
```svelte
<!-- Parent.svelte -->
<script>
  let workflow = $state({ id: '123', status: 'Running' });
</script>

<WorkflowCard {workflow} />

<!-- WorkflowCard.svelte -->
<script>
  let { workflow }: { workflow: Workflow } = $props();
</script>
```

**Child → Parent (Callbacks)**:
```svelte
<!-- Parent.svelte -->
<script>
  function handleWorkflowSelected(workflow: Workflow) {
    console.log('Selected:', workflow);
  }
</script>

<WorkflowList onSelect={handleWorkflowSelected} />

<!-- WorkflowList.svelte -->
<script>
  let { onSelect }: { onSelect: (w: Workflow) => void } = $props();
</script>

<button onclick={() => onSelect(workflow)}>Select</button>
```

**Sibling → Sibling (Store)**:
```svelte
<!-- Component A -->
<script>
  import { selectedWorkflow } from '$lib/stores/workflows';

  function selectWorkflow(workflow: Workflow) {
    selectedWorkflow.set(workflow);
  }
</script>

<!-- Component B -->
<script>
  import { selectedWorkflow } from '$lib/stores/workflows';

  $: console.log('Selected workflow:', $selectedWorkflow);
</script>
```

---

## 6. API Integration

### 6.1 Service Layer Pattern

```typescript
// src/lib/services/workflow-service.ts

export class WorkflowService {
  constructor(
    private apiClient: ApiClient,
    private transformer: WorkflowTransformer
  ) {}

  async listWorkflows(params: ListWorkflowParams): Promise<WorkflowListResponse> {
    // 1. Build query
    const query = toListWorkflowQuery(params);

    // 2. Execute API request
    const response = await this.apiClient.request<ApiListResponse>(
      'workflows',
      { params: { query } }
    );

    // 3. Transform response
    const workflows = response.executions.map(this.transformer.toWorkflowExecution);

    // 4. Return structured response
    return {
      workflows,
      nextPageToken: response.nextPageToken,
      totalCount: workflows.length
    };
  }

  async cancelWorkflow(
    namespace: string,
    workflowId: string,
    runId: string,
    reason?: string
  ): Promise<void> {
    // 1. Validate inputs
    if (!workflowId || !runId) {
      throw new Error('workflowId and runId are required');
    }

    // 2. Execute API request
    await this.apiClient.request('workflow.cancel', {
      method: 'POST',
      params: { namespace, workflowId, runId },
      body: { reason }
    });

    // 3. Update local state
    workflows.update(list =>
      list.map(w =>
        w.workflowId === workflowId && w.runId === runId
          ? { ...w, status: 'Canceled', closeTime: new Date().toISOString() }
          : w
      )
    );

    // 4. Show notification
    toaster.push({
      message: `Workflow ${workflowId} canceled`,
      variant: 'success'
    });
  }
}

// Factory function
export function createWorkflowService(): WorkflowService {
  return new WorkflowService(
    new ApiClient(),
    new WorkflowTransformer()
  );
}
```

### 6.2 Request Interceptor Pattern

```typescript
// src/lib/utilities/request-from-api.ts

interface RequestInterceptor {
  onRequest?: (config: RequestConfig) => RequestConfig | Promise<RequestConfig>;
  onResponse?: <T>(response: Response, data: T) => T | Promise<T>;
  onError?: (error: Error) => Error | Promise<Error>;
}

export class ApiClient {
  private interceptors: RequestInterceptor[] = [];

  addInterceptor(interceptor: RequestInterceptor) {
    this.interceptors.push(interceptor);
  }

  async request<T>(route: string, options: RequestOptions): Promise<T> {
    let config = { route, ...options };

    // 1. Apply request interceptors
    for (const interceptor of this.interceptors) {
      if (interceptor.onRequest) {
        config = await interceptor.onRequest(config);
      }
    }

    try {
      // 2. Execute request
      const response = await fetch(config.route, config);

      // 3. Parse response
      let data = await response.json();

      // 4. Apply response interceptors
      for (const interceptor of this.interceptors) {
        if (interceptor.onResponse) {
          data = await interceptor.onResponse(response, data);
        }
      }

      return data;
    } catch (error) {
      // 5. Apply error interceptors
      let finalError = error;
      for (const interceptor of this.interceptors) {
        if (interceptor.onError) {
          finalError = await interceptor.onError(finalError);
        }
      }
      throw finalError;
    }
  }
}

// Setup interceptors
const apiClient = new ApiClient();

// Auth interceptor
apiClient.addInterceptor({
  onRequest: (config) => {
    const token = get(authUser)?.accessToken;
    if (token) {
      config.headers = {
        ...config.headers,
        Authorization: `Bearer ${token}`
      };
    }
    return config;
  }
});

// Logging interceptor
apiClient.addInterceptor({
  onRequest: (config) => {
    console.log('API Request:', config.route);
    return config;
  },
  onResponse: (response, data) => {
    console.log('API Response:', response.status, data);
    return data;
  }
});
```

---

## 7. Data Transformation Pipeline

### 7.1 API Response → UI Model

```typescript
// src/lib/models/workflow-execution.ts

export function toWorkflowExecution(
  apiExecution: ApiWorkflowExecution
): WorkflowExecution {
  // 1. Extract basic fields
  const execution: WorkflowExecution = {
    namespace: apiExecution.execution.namespace,
    workflowId: apiExecution.execution.workflowId,
    runId: apiExecution.execution.runId,

    // 2. Transform status enum
    status: toWorkflowStatus(apiExecution.status),

    // 3. Transform timestamps
    startTime: apiExecution.startTime
      ? new Date(apiExecution.startTime).toISOString()
      : null,
    closeTime: apiExecution.closeTime
      ? new Date(apiExecution.closeTime).toISOString()
      : null,

    // 4. Extract workflow type
    workflowType: apiExecution.type?.name || 'Unknown',

    // 5. Transform search attributes
    searchAttributes: transformSearchAttributes(
      apiExecution.searchAttributes
    ),

    // 6. Decode memo
    memo: apiExecution.memo
      ? decodeMemo(apiExecution.memo)
      : {},

    // 7. Calculate execution time
    executionTime: calculateExecutionTime(
      apiExecution.startTime,
      apiExecution.closeTime
    ),

    // 8. Transform parent execution
    parentExecution: apiExecution.parentExecution
      ? {
          namespace: apiExecution.parentExecution.namespace,
          workflowId: apiExecution.parentExecution.workflowId,
          runId: apiExecution.parentExecution.runId
        }
      : null
  };

  return execution;
}

// Helper: Status enum transformation
function toWorkflowStatus(status: number): WorkflowStatus {
  const statusMap: Record<number, WorkflowStatus> = {
    0: 'Unspecified',
    1: 'Running',
    2: 'Completed',
    3: 'Failed',
    4: 'Canceled',
    5: 'Terminated',
    6: 'ContinuedAsNew',
    7: 'TimedOut'
  };

  return statusMap[status] || 'Unspecified';
}

// Helper: Search attributes transformation
function transformSearchAttributes(
  attributes: ApiSearchAttributes | undefined
): Record<string, unknown> {
  if (!attributes) return {};

  const transformed: Record<string, unknown> = {};

  for (const [key, value] of Object.entries(attributes.indexedFields || {})) {
    // Decode payload
    const decoded = decodePayload(value);
    transformed[key] = decoded;
  }

  return transformed;
}

// Helper: Execution time calculation
function calculateExecutionTime(
  startTime: string | undefined,
  closeTime: string | undefined
): number | null {
  if (!startTime) return null;

  const start = new Date(startTime).getTime();
  const end = closeTime ? new Date(closeTime).getTime() : Date.now();

  return end - start; // milliseconds
}
```

### 7.2 Form Data → API Request

```typescript
// src/lib/models/workflow-input.ts

export function toStartWorkflowRequest(
  formData: WorkflowFormData
): StartWorkflowRequest {
  return {
    namespace: formData.namespace,

    workflowId: formData.workflowId || generateWorkflowId(),

    workflowType: {
      name: formData.workflowType
    },

    taskQueue: {
      name: formData.taskQueue
    },

    // Encode input
    input: formData.input
      ? {
          payloads: [encodePayload(formData.input)]
        }
      : undefined,

    // Transform memo
    memo: formData.memo
      ? {
          fields: Object.entries(formData.memo).reduce((acc, [key, value]) => {
            acc[key] = encodePayload(value);
            return acc;
          }, {})
        }
      : undefined,

    // Transform search attributes
    searchAttributes: formData.searchAttributes
      ? {
          indexedFields: Object.entries(formData.searchAttributes).reduce(
            (acc, [key, value]) => {
              acc[key] = encodeSearchAttribute(key, value);
              return acc;
            },
            {}
          )
        }
      : undefined,

    // Workflow options
    workflowExecutionTimeout: formData.executionTimeout
      ? `${formData.executionTimeout}s`
      : undefined,

    workflowRunTimeout: formData.runTimeout
      ? `${formData.runTimeout}s`
      : undefined,

    workflowTaskTimeout: formData.taskTimeout
      ? `${formData.taskTimeout}s`
      : undefined
  };
}
```

---

## 8. Event History Processing

### 8.1 Event Grouping Algorithm

```typescript
// src/lib/models/event-history/get-event-categorization.ts

export function categorizeEvents(
  events: HistoryEvent[]
): CategorizedEventHistory {
  // 1. Initialize groups
  const groups: EventGroup[] = [];
  let currentGroup: EventGroup | null = null;

  // 2. Iterate through events
  for (const event of events) {
    const eventType = event.eventType;

    // 3. Check if event starts new group
    if (isGroupStartEvent(eventType)) {
      // Close previous group
      if (currentGroup) {
        groups.push(currentGroup);
      }

      // Start new group
      currentGroup = {
        id: event.eventId,
        eventType,
        events: [event],
        timestamp: event.eventTime,
        level: calculateNestingLevel(event)
      };
    }
    // 4. Add to current group
    else if (currentGroup) {
      currentGroup.events.push(event);

      // Check if event closes group
      if (isGroupEndEvent(eventType, currentGroup.eventType)) {
        currentGroup.closedAt = event.eventTime;
        groups.push(currentGroup);
        currentGroup = null;
      }
    }
    // 5. Standalone event
    else {
      groups.push({
        id: event.eventId,
        eventType,
        events: [event],
        timestamp: event.eventTime,
        level: 0
      });
    }
  }

  // 6. Close final group if open
  if (currentGroup) {
    groups.push(currentGroup);
  }

  return {
    groups,
    totalEvents: events.length
  };
}

// Helper: Check if event starts a group
function isGroupStartEvent(eventType: EventType): boolean {
  const groupStartEvents: EventType[] = [
    'WorkflowTaskScheduled',
    'ActivityTaskScheduled',
    'TimerStarted',
    'SignalExternalWorkflowExecutionInitiated',
    'ChildWorkflowExecutionStarted'
  ];

  return groupStartEvents.includes(eventType);
}

// Helper: Check if event closes a group
function isGroupEndEvent(
  eventType: EventType,
  groupStartType: EventType
): boolean {
  const eventPairs: Record<EventType, EventType> = {
    'WorkflowTaskScheduled': 'WorkflowTaskCompleted',
    'ActivityTaskScheduled': 'ActivityTaskCompleted',
    'TimerStarted': 'TimerFired',
    'SignalExternalWorkflowExecutionInitiated': 'SignalExternalWorkflowExecutionFailed',
    'ChildWorkflowExecutionStarted': 'ChildWorkflowExecutionCompleted'
  };

  return eventPairs[groupStartType] === eventType;
}

// Helper: Calculate nesting level untuk indentation
function calculateNestingLevel(event: HistoryEvent): number {
  let level = 0;

  // Check if event is part of child workflow
  if (event.childWorkflowExecutionStartedEventAttributes) {
    level++;
  }

  // Check if event is part of activity
  if (event.activityTaskScheduledEventAttributes) {
    level++;
  }

  return level;
}
```

### 8.2 Event Simplification

```typescript
// src/lib/utilities/simplify-attributes.ts

export function simplifyEventAttributes(
  event: HistoryEvent
): SimplifiedEvent {
  const eventType = event.eventType;

  // Base simplified event
  const simplified: SimplifiedEvent = {
    eventId: event.eventId,
    eventType,
    timestamp: event.eventTime
  };

  // Extract relevant attributes berdasarkan event type
  switch (eventType) {
    case 'WorkflowExecutionStarted':
      simplified.details = {
        workflowType: event.workflowExecutionStartedEventAttributes.workflowType.name,
        taskQueue: event.workflowExecutionStartedEventAttributes.taskQueue.name,
        input: simplifyPayload(event.workflowExecutionStartedEventAttributes.input)
      };
      break;

    case 'WorkflowExecutionCompleted':
      simplified.details = {
        result: simplifyPayload(event.workflowExecutionCompletedEventAttributes.result)
      };
      break;

    case 'ActivityTaskScheduled':
      simplified.details = {
        activityId: event.activityTaskScheduledEventAttributes.activityId,
        activityType: event.activityTaskScheduledEventAttributes.activityType.name,
        input: simplifyPayload(event.activityTaskScheduledEventAttributes.input)
      };
      break;

    case 'ActivityTaskCompleted':
      simplified.details = {
        result: simplifyPayload(event.activityTaskCompletedEventAttributes.result)
      };
      break;

    case 'TimerStarted':
      simplified.details = {
        timerId: event.timerStartedEventAttributes.timerId,
        startToFireTimeout: event.timerStartedEventAttributes.startToFireTimeout
      };
      break;

    // ... handle other event types
  }

  return simplified;
}

// Helper: Simplify payload (tanpa decode penuh)
function simplifyPayload(payload: Payload | undefined): string {
  if (!payload) return '';

  // Just show metadata, not actual data
  return `[${payload.metadata?.encoding || 'unknown'}]`;
}
```

---

## 9. Form Handling

### 9.1 SuperForms Pattern

```svelte
<!-- src/routes/(app)/namespaces/[namespace]/workflows/start-workflow/+page.svelte -->
<script lang="ts">
  import { superForm } from 'sveltekit-superforms/client';
  import { zodClient } from 'sveltekit-superforms/adapters';
  import { startWorkflowSchema } from '$lib/schemas/workflow';
  import type { PageData } from './$types';

  let { data }: { data: PageData } = $props();

  // Initialize SuperForm
  const { form, errors, enhance, delayed, message } = $derived(
    superForm(data.form, {
      SPA: true, // Client-side only
      validators: zodClient(startWorkflowSchema), // Zod validation
      onUpdate: async ({ form }) => {
        if (form.valid) {
          // Submit form data
          try {
            const result = await startWorkflow(form.data);

            // Navigate to workflow detail
            await goto(routeForWorkflow({
              namespace: form.data.namespace,
              workflow: result.workflowId,
              run: result.runId
            }));
          } catch (error) {
            // Show error
            handleError(error);
          }
        }
      }
    })
  );
</script>

<form method="POST" use:enhance>
  <!-- Workflow ID -->
  <Input
    label="Workflow ID"
    name="workflowId"
    bind:value={$form.workflowId}
    error={$errors.workflowId}
  />

  <!-- Workflow Type -->
  <Input
    label="Workflow Type"
    name="workflowType"
    bind:value={$form.workflowType}
    error={$errors.workflowType}
    required
  />

  <!-- Task Queue -->
  <Input
    label="Task Queue"
    name="taskQueue"
    bind:value={$form.taskQueue}
    error={$errors.taskQueue}
    required
  />

  <!-- Workflow Input (JSON) -->
  <Textarea
    label="Input (JSON)"
    name="input"
    bind:value={$form.input}
    error={$errors.input}
    placeholder='{"key": "value"}'
  />

  <!-- Submit Button -->
  <Button type="submit" disabled={$delayed}>
    {$delayed ? 'Starting...' : 'Start Workflow'}
  </Button>

  <!-- Error Message -->
  {#if $message}
    <Alert variant="error">{$message}</Alert>
  {/if}
</form>
```

### 9.2 Zod Schema Validation

```typescript
// src/lib/schemas/workflow.ts
import { z } from 'zod';

export const startWorkflowSchema = z.object({
  namespace: z.string().min(1, 'Namespace is required'),

  workflowId: z.string().optional(),

  workflowType: z.string().min(1, 'Workflow type is required'),

  taskQueue: z.string().min(1, 'Task queue is required'),

  input: z
    .string()
    .optional()
    .refine(
      (val) => {
        if (!val) return true;
        try {
          JSON.parse(val);
          return true;
        } catch {
          return false;
        }
      },
      { message: 'Input must be valid JSON' }
    ),

  searchAttributes: z.record(z.unknown()).optional(),

  memo: z.record(z.unknown()).optional(),

  executionTimeout: z.number().positive().optional(),

  runTimeout: z.number().positive().optional(),

  taskTimeout: z.number().positive().optional()
});

export type StartWorkflowFormData = z.infer<typeof startWorkflowSchema>;
```

---

## 10. Authentication Flow

### 10.1 OAuth/OIDC Implementation

```typescript
// src/routes/(login)/+page.svelte
<script lang="ts">
  import { goto } from '$app/navigation';
  import { page } from '$app/stores';
  import { authUser } from '$lib/stores/auth-user';

  async function handleLogin() {
    // 1. Get auth settings
    const settings = await getSettings();

    if (!settings.auth.enabled) {
      console.error('Authentication not enabled');
      return;
    }

    // 2. Build OAuth URL
    const authUrl = buildOAuthUrl(settings.auth, {
      redirectUri: `${window.location.origin}/auth/callback`,
      state: $page.url.searchParams.get('redirect') || '/'
    });

    // 3. Redirect to OAuth provider
    window.location.href = authUrl;
  }

  function buildOAuthUrl(
    authConfig: AuthConfig,
    options: { redirectUri: string; state: string }
  ): string {
    const params = new URLSearchParams({
      client_id: authConfig.clientId,
      redirect_uri: options.redirectUri,
      response_type: 'code',
      scope: authConfig.scopes.join(' '),
      state: options.state
    });

    return `${authConfig.authorizeUrl}?${params.toString()}`;
  }
</script>

<button onclick={handleLogin}>Sign in with SSO</button>
```

```typescript
// src/routes/auth/callback/+page.ts
export async function load({ url, fetch }) {
  // 1. Extract auth code
  const code = url.searchParams.get('code');
  const state = url.searchParams.get('state') || '/';

  if (!code) {
    throw error(400, 'No authorization code');
  }

  try {
    // 2. Exchange code for token
    const tokenResponse = await exchangeCodeForToken(code, fetch);

    // 3. Fetch user info
    const userInfo = await fetchUserInfo(tokenResponse.access_token, fetch);

    // 4. Store auth data
    authUser.set({
      email: userInfo.email,
      name: userInfo.name,
      accessToken: tokenResponse.access_token,
      refreshToken: tokenResponse.refresh_token,
      expiresAt: Date.now() + tokenResponse.expires_in * 1000,
      permissions: userInfo.permissions || []
    });

    // 5. Redirect to original destination
    throw redirect(302, state);
  } catch (err) {
    console.error('Authentication failed:', err);
    throw redirect(302, '/login?error=auth_failed');
  }
}

async function exchangeCodeForToken(
  code: string,
  fetch: typeof globalThis.fetch
): Promise<TokenResponse> {
  const settings = await getSettings(fetch);

  const response = await fetch(settings.auth.tokenUrl, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded'
    },
    body: new URLSearchParams({
      grant_type: 'authorization_code',
      code,
      client_id: settings.auth.clientId,
      client_secret: settings.auth.clientSecret,
      redirect_uri: `${window.location.origin}/auth/callback`
    })
  });

  if (!response.ok) {
    throw new Error('Failed to exchange code for token');
  }

  return response.json();
}
```

---

## 11. Payload Encoding/Decoding

### 11.1 Codec Server Integration

```typescript
// src/lib/services/data-encoder.ts

export class DataEncoderService {
  constructor(
    private codecEndpoint: string | null,
    private includeCredentials: boolean
  ) {}

  async decodePayloads(payloads: Payload[]): Promise<unknown[]> {
    // 1. Check if codec endpoint configured
    if (!this.codecEndpoint) {
      return this.fallbackDecode(payloads);
    }

    try {
      // 2. Build request
      const response = await fetch(`${this.codecEndpoint}/decode`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          ...(this.includeCredentials && {
            'X-Namespace': getCurrentNamespace()
          })
        },
        credentials: this.includeCredentials ? 'include' : 'omit',
        body: JSON.stringify({ payloads })
      });

      // 3. Handle response
      if (!response.ok) {
        console.error('Codec decode failed:', response.status);
        return this.fallbackDecode(payloads);
      }

      const result = await response.json();
      return result.payloads;
    } catch (error) {
      console.error('Codec decode error:', error);
      return this.fallbackDecode(payloads);
    }
  }

  private fallbackDecode(payloads: Payload[]): unknown[] {
    return payloads.map(payload => {
      // 1. Get encoding from metadata
      const encoding = payload.metadata?.encoding;

      // 2. Base64 decode
      if (encoding === 'binary/plain' || !encoding) {
        try {
          const decoded = atob(payload.data);
          return JSON.parse(decoded);
        } catch {
          return payload.data;
        }
      }

      // 3. JSON encoding
      if (encoding === 'json/plain') {
        return JSON.parse(payload.data);
      }

      // 4. Unknown encoding
      return `[${encoding}]`;
    });
  }

  async encodePayloads(data: unknown[]): Promise<Payload[]> {
    if (!this.codecEndpoint) {
      return this.fallbackEncode(data);
    }

    try {
      const response = await fetch(`${this.codecEndpoint}/encode`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        credentials: this.includeCredentials ? 'include' : 'omit',
        body: JSON.stringify({ payloads: data })
      });

      if (!response.ok) {
        return this.fallbackEncode(data);
      }

      const result = await response.json();
      return result.payloads;
    } catch (error) {
      console.error('Codec encode error:', error);
      return this.fallbackEncode(data);
    }
  }

  private fallbackEncode(data: unknown[]): Payload[] {
    return data.map(item => ({
      metadata: { encoding: 'json/plain' },
      data: btoa(JSON.stringify(item))
    }));
  }
}
```

---

## 12. Pagination Mechanism

### 12.1 API Pagination Implementation

```typescript
// src/lib/stores/api-pagination.ts

export function createPaginatedStore<T>(
  fetchFunction: (token?: string) => Promise<PaginatedResponse<T>>
) {
  const items = writable<T[]>([]);
  const nextPageToken = writable<string | null>(null);
  const loading = writable(false);
  const hasMore = derived(nextPageToken, token => token !== null);

  async function loadPage(reset = false) {
    loading.set(true);

    try {
      const token = reset ? undefined : get(nextPageToken);
      const response = await fetchFunction(token);

      if (reset) {
        items.set(response.items);
      } else {
        items.update(current => [...current, ...response.items]);
      }

      nextPageToken.set(response.nextPageToken || null);
    } catch (error) {
      handleError(error);
    } finally {
      loading.set(false);
    }
  }

  async function reset() {
    nextPageToken.set(null);
    await loadPage(true);
  }

  return {
    items: { subscribe: items.subscribe },
    loading: { subscribe: loading.subscribe },
    hasMore: { subscribe: hasMore.subscribe },
    loadNextPage: () => loadPage(false),
    reset
  };
}

// Usage
const workflowsPagination = createPaginatedStore<WorkflowExecution>(
  async (token) => {
    const response = await requestFromAPI<ListWorkflowExecutionsResponse>(
      'workflows',
      {
        params: {
          namespace: 'default',
          pageSize: '50',
          ...(token && { nextPageToken: token })
        }
      }
    );

    return {
      items: response.executions.map(toWorkflowExecution),
      nextPageToken: response.nextPageToken
    };
  }
);

// Load first page
await workflowsPagination.reset();

// Load more
await workflowsPagination.loadNextPage();
```

---

## 13. Error Handling

### 13.1 Try-Catch Pattern

```typescript
async function handleWorkflowAction(
  action: 'cancel' | 'terminate' | 'signal',
  workflow: WorkflowExecution
) {
  try {
    // Show loading state
    loading.set(true);

    // Execute action
    switch (action) {
      case 'cancel':
        await cancelWorkflow(workflow.namespace, workflow.workflowId, workflow.runId);
        break;
      case 'terminate':
        await terminateWorkflow(workflow.namespace, workflow.workflowId, workflow.runId);
        break;
      case 'signal':
        await signalWorkflow(workflow.namespace, workflow.workflowId, workflow.runId, signalData);
        break;
    }

    // Show success
    toaster.push({
      message: `Workflow ${action}ed successfully`,
      variant: 'success'
    });
  } catch (error) {
    // Handle error
    if (error instanceof ApiError) {
      if (error.status === 404) {
        toaster.push({
          message: 'Workflow not found',
          variant: 'error'
        });
      } else if (error.status === 403) {
        toaster.push({
          message: 'Permission denied',
          variant: 'error'
        });
      } else {
        toaster.push({
          message: error.message || 'Action failed',
          variant: 'error'
        });
      }
    } else {
      toaster.push({
        message: 'An unexpected error occurred',
        variant: 'error'
      });
    }
  } finally {
    // Hide loading state
    loading.set(false);
  }
}
```

---

## 14. Performance Optimization

### 14.1 Code Splitting

SvelteKit automatically splits code berdasarkan routes:

```
build/
├── _app/
│   ├── immutable/
│   │   ├── chunks/        # Shared chunks
│   │   ├── entry/         # Entry points
│   │   └── nodes/         # Route nodes
│   │       ├── 0.js       # Root layout
│   │       ├── 1.js       # Error page
│   │       ├── 2.js       # Login page
│   │       └── 3.js       # Workflows page
```

### 14.2 Lazy Loading Components

```svelte
<script lang="ts">
  import { onMount } from 'svelte';

  let CodeEditor;

  onMount(async () => {
    // Lazy load CodeMirror only when needed
    CodeEditor = (await import('$lib/components/code-editor.svelte')).default;
  });
</script>

{#if CodeEditor}
  <svelte:component this={CodeEditor} {value} {language} />
{:else}
  <Loading />
{/if}
```

### 14.3 Virtual Scrolling (Planned)

```svelte
<script lang="ts">
  import { VirtualList } from 'svelte-virtual-list';

  let { events }: { events: HistoryEvent[] } = $props();
</script>

<VirtualList items={events} let:item>
  <EventCard event={item} />
</VirtualList>
```

---

## Kesimpulan

Temporal UI bekerja dengan prinsip:

1. **Server-Side Rendering** untuk initial load yang cepat
2. **Client-Side Hydration** untuk interaktivitas
3. **Reactive State Management** dengan Svelte stores
4. **Service Layer** untuk business logic
5. **Type-Safe API** dengan TypeScript
6. **Form Validation** dengan Zod + SuperForms
7. **Error Handling** yang robust di setiap layer
8. **Performance Optimization** dengan code splitting dan lazy loading

Semua flow di-design untuk:
- **User experience** yang smooth
- **Developer experience** yang baik (type safety, clear patterns)
- **Performance** yang optimal (lazy loading, pagination)
- **Maintainability** (clear separation of concerns)
