# Panduan Penggunaan Temporal UI

## Daftar Isi
- [1. Pengenalan](#1-pengenalan)
- [2. Setup dan Instalasi](#2-setup-dan-instalasi)
- [3. Development Workflow](#3-development-workflow)
- [4. Menggunakan Aplikasi](#4-menggunakan-aplikasi)
- [5. Mengelola Workflows](#5-mengelola-workflows)
- [6. Mengelola Schedules](#6-mengelola-schedules)
- [7. Batch Operations](#7-batch-operations)
- [8. Task Queues](#8-task-queues)
- [9. Worker Deployments](#9-worker-deployments)
- [10. Search dan Filtering](#10-search-dan-filtering)
- [11. Codec Server Setup](#11-codec-server-setup)
- [12. Testing](#12-testing)
- [13. Deployment](#13-deployment)
- [14. Troubleshooting](#14-troubleshooting)

---

## 1. Pengenalan

Temporal UI adalah web application untuk mengelola dan memonitor Temporal workflows. Aplikasi ini menyediakan interface untuk:

- **Workflow Management**: List, search, start, cancel, terminate, dan reset workflows
- **Event History**: Melihat detail event history dari workflow execution
- **Schedules**: Membuat dan mengelola workflow schedules
- **Batch Operations**: Execute batch operations pada multiple workflows
- **Task Queues**: Monitor task queue status dan workers
- **Worker Deployments**: Track worker deployment information

---

## 2. Setup dan Instalasi

### 2.1 Prerequisites

```bash
# Required versions
node --version    # >= 18.15.0
pnpm --version    # >= 8.6.0
```

### 2.2 Clone Repository

```bash
git clone https://github.com/temporalio/ui.git
cd ui
```

### 2.3 Install Dependencies

```bash
pnpm install
```

### 2.4 Environment Setup

Buat file `.env` untuk konfigurasi lokal:

```bash
# .env
VITE_TEMPORAL_PORT=7233
VITE_API=http://localhost:8233
```

### 2.5 Start Development Server

**Option 1: Local Temporal Server**
```bash
# Start Temporal server terlebih dahulu (di terminal terpisah)
temporal server start-dev

# Start UI development server
pnpm dev
```

Akses aplikasi di `http://localhost:3000`

**Option 2: Docker Temporal Server**
```bash
# Start Temporal dengan Docker
docker-compose up -d

# Start UI development server
pnpm dev:docker
```

**Option 3: Remote Temporal Server**
```bash
# Edit .env dengan remote server URL
echo "VITE_API=https://your-temporal-server.com:8233" > .env

pnpm dev
```

---

## 3. Development Workflow

### 3.1 Available Commands

```bash
# Development
pnpm dev              # Start dev server (port 3000)
pnpm dev:docker       # Start dengan Docker backend
pnpm dev:server       # Start UI server mode

# Building
pnpm build            # Production build
pnpm build:local      # Local build (static)
pnpm build:server     # Build untuk UI server
pnpm build:docker     # Build untuk Docker

# Code Quality
pnpm lint             # Run all linters
pnpm format           # Format code dengan Prettier
pnpm check            # TypeScript type checking

# Testing
pnpm test             # Run unit tests
pnpm test:ui          # Open Vitest UI
pnpm test:e2e         # Run E2E tests dengan Playwright
pnpm test:integration # Run integration tests

# Storybook
pnpm storybook        # Start Storybook (component documentation)
```

### 3.2 Development Workflow Best Practices

**1. Sebelum Coding**:
```bash
# Pull latest changes
git pull origin main

# Install dependencies
pnpm install

# Check TypeScript errors
pnpm check
```

**2. Saat Coding**:
```bash
# Start dev server dengan auto-reload
pnpm dev

# Di terminal terpisah, watch tests
pnpm test -- --watch
```

**3. Sebelum Commit**:
```bash
# Run linters
pnpm lint

# Run tests
pnpm test -- --run

# Type check
pnpm check
```

Husky akan otomatis run pre-commit hooks untuk lint dan format code.

**4. Commit Changes**:
```bash
git add .
git commit -m "feat: add new feature"
git push
```

---

## 4. Menggunakan Aplikasi

### 4.1 Login (jika authentication enabled)

1. Buka browser ke `http://localhost:3000`
2. Jika auth enabled, akan redirect ke login page
3. Click "Sign in with SSO"
4. Authenticate dengan identity provider
5. Redirect kembali ke aplikasi

### 4.2 Navigasi Utama

**Top Navigation Bar**:
- Logo Temporal (klik untuk home)
- Namespace selector
- Dark mode toggle
- User menu (jika authenticated)

**Side Navigation**:
- **Workflows**: List dan manage workflows
- **Schedules**: Manage workflow schedules
- **Task Queues**: Monitor task queues
- **Worker Deployments**: View worker info
- **Batch Operations**: Execute batch operations
- **Archival**: View archived workflows
- **Settings**: Application settings

### 4.3 Namespace Selection

Di top navigation, click namespace dropdown untuk:
- Switch antar namespaces
- View namespace details
- (Cloud only) Limited ke assigned namespaces

---

## 5. Mengelola Workflows

### 5.1 List Workflows

**Mengakses Workflow List**:
1. Navigate ke `/namespaces/{namespace}/workflows`
2. Default view menampilkan running workflows

**Table Columns**:
- **Workflow ID**: Unique identifier
- **Run ID**: Execution run identifier
- **Type**: Workflow type name
- **Status**: Running, Completed, Failed, Canceled, Terminated, TimedOut
- **Start Time**: Execution start timestamp
- **End Time**: Execution end timestamp (jika completed)

**Actions**:
- Click row untuk view workflow detail
- Filter workflows dengan search bar
- Pagination controls di bottom

### 5.2 Search dan Filter Workflows

**Basic Search**:
```
WorkflowType = "MyWorkflow"
```

**Advanced Search** (Advanced Visibility required):
```
WorkflowType = "MyWorkflow" AND Status = "Running"
WorkflowType = "OrderWorkflow" AND StartTime > "2024-01-01T00:00:00Z"
CustomSearchAttribute = "value"
```

**Search Operators**:
- `=`, `!=`: Equality
- `>`, `>=`, `<`, `<=`: Comparison
- `AND`, `OR`: Logical operators
- `()`: Grouping

**Predefined Filters**:
- Status filter (Running, Completed, Failed, etc.)
- Time range filter
- Workflow type filter

### 5.3 View Workflow Detail

Click workflow dari list untuk view detail:

**Tabs**:
- **History**: Event history timeline
- **Metadata**: Workflow metadata (type, task queue, timeouts)
- **Memo**: Workflow memo data
- **Search Attributes**: Indexed search attributes
- **Pending Activities**: Currently running activities
- **Workers**: Active workers processing workflow
- **Relationships**: Parent/child workflow relationships
- **Nexus Links**: Nexus operation links
- **Call Stack**: Workflow call stack (jika available)
- **Query**: Execute custom queries
- **User Metadata**: User-defined metadata

### 5.4 Event History

**Event Groups**:
Events dikelompokkan berdasarkan workflow tasks untuk readability.

**Event Types**:
- **Workflow Events**: WorkflowExecutionStarted, WorkflowExecutionCompleted, etc.
- **Activity Events**: ActivityTaskScheduled, ActivityTaskCompleted, etc.
- **Timer Events**: TimerStarted, TimerFired
- **Signal Events**: WorkflowExecutionSignaled
- **Child Workflow Events**: ChildWorkflowExecutionStarted, etc.

**Actions**:
- Click event group untuk expand/collapse
- View event details dan attributes
- Copy event JSON
- Download event history

**Payload Decoding**:
- Payloads decoded dengan configured codec server
- Fallback ke base64 decoding jika codec unavailable
- Sensitive data dapat hidden/encrypted

### 5.5 Start New Workflow

1. Navigate ke `/namespaces/{namespace}/workflows/start-workflow`
2. Fill form:
   - **Workflow ID** (optional, auto-generated jika kosong)
   - **Workflow Type** (required)
   - **Task Queue** (required)
   - **Input** (JSON, optional)
   - **Search Attributes** (optional)
   - **Memo** (optional)
   - **Timeouts** (optional)
3. Click "Start Workflow"
4. Redirect ke workflow detail page

**Example Input**:
```json
{
  "orderId": "12345",
  "customerId": "user@example.com",
  "items": [
    { "productId": "ABC", "quantity": 2 }
  ]
}
```

### 5.6 Cancel Workflow

**Requirements**:
- Workflow status = Running
- Write permissions enabled
- User has cancel permission

**Steps**:
1. Open workflow detail
2. Click "Cancel" button di top actions
3. (Optional) Enter cancellation reason
4. Confirm cancellation
5. Workflow status updated to "Canceled"

**Note**: Cancel adalah graceful shutdown. Workflow dapat execute cleanup logic.

### 5.7 Terminate Workflow

**Requirements**:
- Workflow not already terminated
- Write permissions enabled
- User has terminate permission

**Steps**:
1. Open workflow detail
2. Click "Terminate" button
3. (Optional) Enter termination reason
4. Confirm termination (destructive action!)
5. Workflow immediately stopped

**Warning**: Terminate adalah forced shutdown tanpa cleanup.

### 5.8 Reset Workflow

Reset workflow ke specific event untuk re-execution.

**Steps**:
1. Open workflow detail
2. Navigate ke History tab
3. Find event untuk reset point
4. Click "Reset" pada event
5. Select reset type:
   - **First Workflow Task**: Reset ke first decision
   - **Last Workflow Task**: Reset ke last decision
   - **Specific Event**: Reset ke selected event
6. Confirm reset
7. New run created dengan same workflow ID

**Use Cases**:
- Replay workflow dengan bug fixes
- Recover dari bad state
- Re-run dengan different data

### 5.9 Signal Workflow

Send signal ke running workflow.

**Steps**:
1. Open workflow detail
2. Click "Signal" button
3. Fill form:
   - **Signal Name** (required)
   - **Signal Input** (JSON, optional)
4. Click "Send Signal"

**Example Signal Input**:
```json
{
  "action": "approve",
  "approver": "manager@example.com"
}
```

### 5.10 Query Workflow

Execute read-only query pada running workflow.

**Steps**:
1. Open workflow detail
2. Navigate ke "Query" tab
3. Enter query name
4. (Optional) Enter query input (JSON)
5. Click "Execute Query"
6. View query result

**Example Query**:
```
Query Name: getStatus
Query Input: {}

Result:
{
  "status": "processing",
  "progress": 75
}
```

---

## 6. Mengelola Schedules

### 6.1 List Schedules

Navigate ke `/namespaces/{namespace}/schedules`

**Table Shows**:
- Schedule ID
- Workflow Type
- Schedule Spec (cron, interval, etc.)
- Next Run Time
- Status (Paused/Running)
- Actions

### 6.2 Create Schedule

1. Click "Create Schedule" button
2. Fill form:

**Basic Info**:
- **Schedule ID** (required)
- **Workflow Type** (required)
- **Task Queue** (required)

**Schedule Spec**:
- **Cron**: Cron expression (e.g., `0 0 * * *` untuk daily at midnight)
- **Interval**: Interval duration (e.g., `1h`, `30m`)
- **Calendar**: Specific dates and times

**Workflow Configuration**:
- **Input**: Default workflow input
- **Search Attributes**: Default search attributes
- **Memo**: Default memo

**Schedule Policies**:
- **Overlap Policy**: Skip, BufferOne, BufferAll, AllowAll
- **Catchup Window**: Time window untuk catchup missed runs
- **Pause on Failure**: Pause schedule jika workflow fails

3. Click "Create Schedule"

**Example Cron Expressions**:
```
0 * * * *        # Every hour
0 0 * * *        # Daily at midnight
0 0 * * 1        # Weekly on Monday
0 0 1 * *        # Monthly on 1st day
*/15 * * * *     # Every 15 minutes
```

### 6.3 Edit Schedule

1. Open schedule detail
2. Click "Edit" button
3. Modify configuration
4. Click "Save"

**Can Edit**:
- Schedule spec (cron, interval)
- Workflow configuration
- Policies

**Cannot Edit**:
- Schedule ID
- Workflow Type

### 6.4 Pause/Resume Schedule

**Pause**:
1. Open schedule detail
2. Click "Pause" button
3. No new runs akan scheduled
4. Existing runs continue

**Resume**:
1. Click "Resume" button
2. Scheduling resumes
3. Catchup runs executed jika dalam catchup window

### 6.5 Delete Schedule

1. Open schedule detail
2. Click "Delete" button
3. Confirm deletion
4. Schedule permanently deleted
5. Existing workflow runs continue

---

## 7. Batch Operations

Execute operations pada multiple workflows sekaligus.

### 7.1 Start Batch Operation

1. Navigate ke `/namespaces/{namespace}/batch-operations`
2. Click "Start Batch Operation"
3. Fill form:

**Query**:
```
WorkflowType = "MyWorkflow" AND Status = "Running"
```

**Operation Type**:
- **Cancel**: Cancel all matching workflows
- **Terminate**: Terminate all matching workflows
- **Signal**: Send signal ke all matching workflows

**Operation Params** (untuk Signal):
```json
{
  "signalName": "updateConfig",
  "signalInput": {
    "config": "new-value"
  }
}
```

4. Click "Start Batch Operation"

### 7.2 Monitor Batch Operation

**Operation Detail menampilkan**:
- **Job ID**: Unique identifier
- **Status**: Running, Completed, Failed
- **Total**: Total workflows targeted
- **Success Count**: Successfully processed
- **Failure Count**: Failed to process
- **Progress**: Percentage complete
- **Start Time**: Operation start time
- **End Time**: Operation completion time (jika completed)

**Actions**:
- View detailed progress
- Cancel running operation
- View error details untuk failures

---

## 8. Task Queues

Monitor task queue status dan active workers.

### 8.1 List Task Queues

Navigate ke `/namespaces/{namespace}/task-queues`

**Shows**:
- Task Queue name
- Tasks in backlog
- Active pollers (workers)
- Task age

### 8.2 Task Queue Detail

Click task queue untuk view detail:

**Tabs**:
- **Overview**: Basic info
- **Pollers**: Active worker pollers
- **Backlog**: Tasks waiting untuk processing

**Poller Information**:
- Worker identity
- Last access time
- Rate limit

---

## 9. Worker Deployments

Track worker deployment information (jika configured).

### 9.1 List Deployments

Navigate ke `/namespaces/{namespace}/worker-deployments`

**Shows**:
- Deployment ID
- Build ID
- Worker count
- Task queue
- Status

### 9.2 Deployment Detail

View detail informasi tentang worker deployment:
- Deployment metadata
- Active workers
- Associated workflows
- Build information

---

## 10. Search dan Filtering

### 10.1 Basic Search

Di workflow list, gunakan search bar:

**Workflow ID Search**:
```
my-workflow-id
```

**Workflow Type Search**:
```
WorkflowType = "MyWorkflow"
```

### 10.2 Advanced Search (Advanced Visibility)

**Time Range**:
```
StartTime > "2024-01-01T00:00:00Z"
StartTime BETWEEN "2024-01-01" AND "2024-01-31"
```

**Status Filter**:
```
Status = "Running"
Status IN ("Completed", "Failed")
```

**Custom Search Attributes**:
```
CustomIntField > 100
CustomStringField = "value"
CustomBoolField = true
```

**Complex Queries**:
```
WorkflowType = "OrderWorkflow"
  AND Status = "Running"
  AND CustomerId = "user@example.com"
  AND StartTime > "2024-01-01T00:00:00Z"
```

### 10.3 Saved Searches

1. Execute search dengan complex query
2. Click "Save Search" button
3. Enter name untuk search
4. Search disimpan di localStorage
5. Access saved searches dari dropdown

---

## 11. Codec Server Setup

Codec server digunakan untuk encode/decode sensitive payloads.

### 11.1 Configure Codec Endpoint

1. Navigate ke Settings (gear icon di navbar)
2. Find "Data Encoder" section
3. Enter codec server URL:
   ```
   https://your-codec-server.com
   ```
4. (Optional) Toggle "Include credentials" untuk authentication
5. Click "Save"

**Security Notes**:
- HTTPS required jika "Include credentials" enabled
- Credentials = cookies included di codec requests
- Codec server harus implement `/encode` dan `/decode` endpoints

### 11.2 Codec Server Endpoints

**Decode Endpoint**: `POST /decode`

Request:
```json
{
  "payloads": [
    {
      "metadata": { "encoding": "json/plain" },
      "data": "base64-encoded-data"
    }
  ]
}
```

Response:
```json
{
  "payloads": [
    {
      "userId": 12345,
      "email": "user@example.com"
    }
  ]
}
```

**Encode Endpoint**: `POST /encode`

Request:
```json
{
  "payloads": [
    {
      "userId": 12345,
      "email": "user@example.com"
    }
  ]
}
```

Response:
```json
{
  "payloads": [
    {
      "metadata": { "encoding": "json/encrypted" },
      "data": "encrypted-base64-data"
    }
  ]
}
```

### 11.3 Test Codec Configuration

1. Navigate ke workflow dengan payloads
2. Open workflow detail → History tab
3. Expand event dengan payload (e.g., WorkflowExecutionStarted)
4. Verify payload decoded correctly
5. Jika error, check:
   - Codec server URL correct
   - Codec server accessible
   - HTTPS jika credentials enabled
   - Codec endpoints implement correctly

---

## 12. Testing

### 12.1 Unit Tests

**Run Tests**:
```bash
pnpm test
```

**Run Specific Test**:
```bash
pnpm test workflow-service
```

**Watch Mode**:
```bash
pnpm test -- --watch
```

**Coverage**:
```bash
pnpm test -- --coverage
```

**Test UI**:
```bash
pnpm test:ui
```

### 12.2 E2E Tests

**Run E2E Tests**:
```bash
# Start Temporal server first
temporal server start-dev

# In separate terminal, run E2E tests
pnpm test:e2e
```

**Run Specific Browser**:
```bash
pnpm test:e2e -- --project=chromium
pnpm test:e2e -- --project=firefox
pnpm test:e2e -- --project=webkit
```

**Debug Mode**:
```bash
pnpm test:e2e -- --debug
```

**UI Mode**:
```bash
pnpm test:e2e -- --ui
```

### 12.3 Integration Tests

```bash
pnpm test:integration
```

### 12.4 Accessibility Tests

E2E tests include automatic accessibility checks dengan Axe:

```bash
pnpm test:e2e -- --grep "accessibility"
```

---

## 13. Deployment

### 13.1 Static Build (Local/CDN)

```bash
# Build
pnpm build:local

# Output di ./build directory
# Serve dengan static file server:
npx serve build
```

### 13.2 Docker Deployment

```bash
# Build Docker image
docker build -t temporal-ui .

# Run container
docker run -p 8080:8080 \
  -e TEMPORAL_ADDRESS=temporal:7233 \
  temporal-ui
```

### 13.3 Vercel Deployment

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

**Environment Variables**:
```
VITE_API=https://temporal-api.example.com
```

### 13.4 UI Server Mode

Untuk integration dengan Temporal Server:

```bash
# Build
pnpm build:server

# Output: server/ui/assets/local/
# Copy ke Temporal server ui directory
```

### 13.5 Environment Variables

**Build-time variables** (`.env`):
```bash
VITE_TEMPORAL_UI_BUILD_TARGET=local|docker|server
VITE_API=http://localhost:8233
VITE_TEMPORAL_PORT=7233
```

**Runtime variables** (via server config):
```javascript
window.AppConfig = {
  apiUrl: 'https://api.temporal.io',
  auth: {
    enabled: true,
    provider: 'oauth'
  }
};
```

---

## 14. Troubleshooting

### 14.1 Common Issues

**Issue**: Cannot connect to Temporal server

**Solution**:
1. Check Temporal server running:
   ```bash
   temporal server start-dev
   ```
2. Verify API URL di `.env`:
   ```bash
   echo $VITE_API
   ```
3. Check firewall/network tidak blocking port 8233

---

**Issue**: Authentication fails

**Solution**:
1. Check auth settings correct
2. Verify OAuth callback URL configured
3. Check browser tidak blocking cookies
4. Clear localStorage dan retry:
   ```javascript
   localStorage.clear()
   ```

---

**Issue**: Payload tidak decoded

**Solution**:
1. Check codec server running
2. Verify codec endpoint URL correct di Settings
3. Test codec endpoint manual:
   ```bash
   curl -X POST https://codec-server.com/decode \
     -H "Content-Type: application/json" \
     -d '{"payloads": [...]}'
   ```
4. Check HTTPS jika credentials enabled

---

**Issue**: Workflows tidak muncul di list

**Solution**:
1. Check namespace correct
2. Verify Advanced Visibility enabled untuk search
3. Try basic search:
   ```
   WorkflowType = "*"
   ```
4. Check workflows exist:
   ```bash
   temporal workflow list
   ```

---

**Issue**: TypeScript errors

**Solution**:
```bash
# Clean dan rebuild
rm -rf node_modules .svelte-kit
pnpm install
pnpm check
```

---

**Issue**: Tests failing

**Solution**:
1. Clear test cache:
   ```bash
   pnpm test -- --clearCache
   ```
2. Check Temporal server running untuk E2E tests
3. Update snapshots jika intentional changes:
   ```bash
   pnpm test -- -u
   ```

---

**Issue**: Build errors

**Solution**:
1. Check Node.js version >= 18.15.0:
   ```bash
   node --version
   ```
2. Clear build cache:
   ```bash
   rm -rf .svelte-kit build
   pnpm build
   ```
3. Check for TypeScript errors:
   ```bash
   pnpm check
   ```

---

### 14.2 Debug Mode

**Enable verbose logging**:
```javascript
// Browser console
localStorage.setItem('debug', 'temporal:*');
```

**View network requests**:
1. Open browser DevTools
2. Network tab
3. Filter by "temporal" atau API domain
4. Inspect request/response

**View store state**:
```javascript
// Browser console
import { get } from 'svelte/store';
import { workflows } from '$lib/stores/workflows';

console.log('Workflows:', get(workflows));
```

---

### 14.3 Getting Help

**Documentation**:
- Temporal Docs: https://docs.temporal.io
- UI Repository: https://github.com/temporalio/ui
- SvelteKit Docs: https://kit.svelte.dev

**Community**:
- Temporal Slack: https://temporal.io/slack
- GitHub Discussions: https://github.com/temporalio/ui/discussions
- Stack Overflow: Tag `temporal-workflow`

**Reporting Bugs**:
1. Check existing issues: https://github.com/temporalio/ui/issues
2. Create new issue dengan:
   - Steps to reproduce
   - Expected behavior
   - Actual behavior
   - Browser/OS version
   - UI version
   - Screenshots jika applicable

---

## Kesimpulan

Temporal UI menyediakan comprehensive interface untuk:

- ✅ Mengelola workflow executions
- ✅ Monitoring event history
- ✅ Membuat dan manage schedules
- ✅ Execute batch operations
- ✅ Monitor task queues dan workers
- ✅ Advanced search dan filtering
- ✅ Codec integration untuk sensitive data

**Best Practices**:
1. Use Advanced Visibility untuk complex queries
2. Setup codec server untuk sensitive data
3. Enable authentication untuk production
4. Monitor task queue backlogs
5. Use schedules untuk recurring workflows
6. Test search queries sebelum batch operations
7. Regular backup workflow metadata

**Performance Tips**:
1. Use pagination untuk large workflow lists
2. Limit event history time range
3. Use specific search queries (avoid `*`)
4. Configure codec timeouts appropriately
5. Enable dark mode untuk reduced eye strain 😊

Happy workflow managing! 🎉
