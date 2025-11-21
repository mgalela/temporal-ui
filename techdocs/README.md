# Dokumentasi Teknis Temporal UI

Selamat datang di dokumentasi teknis lengkap untuk proyek Temporal UI.

## 📚 Daftar Dokumentasi

### 1. [Arsitektur Code](./01-arsitektur-code.md)
Dokumentasi lengkap tentang arsitektur aplikasi menggunakan C4 Model:
- **Gambaran Umum**: Stack teknologi dan informasi proyek
- **C4 Model**: Visualisasi arsitektur dari level Context, Container, Component, hingga Code
- **Design Patterns**: Observer, Service Layer, Strategy, Factory, Guard, Repository patterns
- **Struktur Direktori**: Organisasi code secara detail
- **Komponen Kritis**: Authentication, Workflow Service, Data Encoder, Event History, State Persistence
- **Data Flow Architecture**: Aliran data dari user interaction hingga rendering
- **State Management**: Svelte stores, persist patterns, derived stores
- **Security Architecture**: Authentication flow, authorization, CSP, input validation

**Gunakan dokumen ini untuk**: Memahami arsitektur keseluruhan, design patterns, dan critical components yang perlu perhatian khusus.

---

### 2. [Cara Kerja Code](./02-cara-kerja-code.md)
Penjelasan detail tentang bagaimana code bekerja secara teknis:
- **Lifecycle Aplikasi**: Bootstrap, SSR, client-side hydration
- **Request-Response Flow**: Complete HTTP request flow dengan contoh code
- **State Management Detail**: Writable, derived, dan persist store implementation
- **Routing dan Navigation**: SvelteKit routing system, load functions, navigation
- **Component Lifecycle**: Svelte 5 runes lifecycle dan communication patterns
- **API Integration**: Service layer pattern, request interceptors
- **Data Transformation Pipeline**: API response → UI model transformations
- **Event History Processing**: Event grouping algorithm dan simplification
- **Form Handling**: SuperForms pattern dengan Zod validation
- **Authentication Flow**: OAuth/OIDC implementation detail
- **Payload Encoding/Decoding**: Codec server integration
- **Pagination Mechanism**: API pagination implementation
- **Error Handling**: Try-catch patterns dan error boundaries
- **Performance Optimization**: Code splitting, lazy loading

**Gunakan dokumen ini untuk**: Memahami secara detail bagaimana setiap bagian code bekerja, dari request hingga rendering.

---

### 3. [Panduan Penggunaan](./03-panduan-penggunaan.md)
Panduan lengkap untuk menggunakan dan mengembangkan aplikasi:
- **Setup dan Instalasi**: Prerequisites, clone, install, environment setup
- **Development Workflow**: Available commands, best practices
- **Menggunakan Aplikasi**: Login, navigasi, namespace selection
- **Mengelola Workflows**: List, search, view detail, start, cancel, terminate, reset, signal, query
- **Mengelola Schedules**: Create, edit, pause/resume, delete schedules
- **Batch Operations**: Execute operations pada multiple workflows
- **Task Queues**: Monitor task queues dan workers
- **Worker Deployments**: Track worker deployment information
- **Search dan Filtering**: Basic dan advanced search dengan contoh queries
- **Codec Server Setup**: Configure codec endpoint untuk payload encoding/decoding
- **Testing**: Unit tests, E2E tests, integration tests, accessibility tests
- **Deployment**: Static build, Docker, Vercel, UI server mode
- **Troubleshooting**: Common issues dan solutions

**Gunakan dokumen ini untuk**: Setup development environment, menggunakan aplikasi sebagai user, dan deployment.

---

## 🎯 Quick Start

Untuk memulai development:

```bash
# 1. Install dependencies
pnpm install

# 2. Start Temporal server
temporal server start-dev

# 3. Start UI development server
pnpm dev

# 4. Akses di browser
open http://localhost:3000
```

Baca [Panduan Penggunaan](./03-panduan-penggunaan.md) untuk detail lengkap.

---

## 🏗️ Arsitektur High-Level

```
┌─────────────────────────────────────────────────────────────┐
│                        Browser                              │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐ │
│  │  Svelte Components (UI Layer)                         │ │
│  └────────────────┬──────────────────────────────────────┘ │
│                   │                                         │
│  ┌────────────────▼──────────────────────────────────────┐ │
│  │  Svelte Stores (State Management)                     │ │
│  └────────────────┬──────────────────────────────────────┘ │
│                   │                                         │
│  ┌────────────────▼──────────────────────────────────────┐ │
│  │  Service Layer (Business Logic)                       │ │
│  └────────────────┬──────────────────────────────────────┘ │
│                   │                                         │
│  ┌────────────────▼──────────────────────────────────────┐ │
│  │  API Client (HTTP Layer)                              │ │
│  └────────────────┬──────────────────────────────────────┘ │
└───────────────────┼──────────────────────────────────────┘
                    │ HTTP/HTTPS
                    ▼
┌─────────────────────────────────────────────────────────────┐
│              Temporal Server API                            │
└─────────────────────────────────────────────────────────────┘
```

Baca [Arsitektur Code](./01-arsitektur-code.md) untuk detail lengkap dengan C4 Model.

---

## 🔑 Konsep Penting

### Design Patterns
- **Observer Pattern**: Svelte stores untuk reactive state management
- **Service Layer**: Encapsulate business logic dan API calls
- **Strategy Pattern**: Multiple encoding strategies (codec, base64)
- **Factory Pattern**: Route generation, store creation
- **Guard Pattern**: Permission checks, feature gates

### Critical Components
1. **Authentication System**: OAuth/OIDC, token management, permissions
2. **Workflow Service**: Core workflow operations (2500+ lines)
3. **Data Encoder**: Payload encoding/decoding via codec server
4. **Event History Processing**: Grouping, categorization, simplification
5. **State Persistence**: localStorage dengan BroadcastChannel sync

### State Management
- **Writable Stores**: Mutable state
- **Derived Stores**: Computed values
- **Persist Stores**: localStorage persistence dengan tab sync

Baca [Cara Kerja Code](./02-cara-kerja-code.md) untuk implementasi detail.

---

## 🧪 Testing

```bash
# Unit tests
pnpm test

# E2E tests
pnpm test:e2e

# Integration tests
pnpm test:integration

# Accessibility tests
pnpm test:e2e -- --grep "accessibility"
```

Baca [Testing section](./03-panduan-penggunaan.md#12-testing) untuk detail lengkap.

---

## 🚀 Deployment Options

- **Static Build**: CDN deployment
- **Docker**: Containerized deployment
- **Vercel**: Serverless deployment
- **UI Server**: Integrated dengan Temporal Server

Baca [Deployment section](./03-panduan-penggunaan.md#13-deployment) untuk detail lengkap.

---

## 📖 Teknologi Stack

### Frontend
- **Framework**: SvelteKit 2.20.6 + Svelte 5.25.5
- **Build Tool**: Vite 6.2.4
- **Type System**: TypeScript 5.2.2
- **Styling**: TailwindCSS 3.4.1

### State & Forms
- **State**: Svelte Stores (writable, derived, readable)
- **Forms**: SvelteKit SuperForms 2.27.4
- **Validation**: Zod 4.1.12

### Testing
- **Unit**: Vitest 3.1.1
- **E2E**: Playwright 1.49.1
- **Accessibility**: Axe-core

### Design System
- **Holocene**: Custom component library
- **Icons**: Built-in icon system

---

## 🤝 Contributing

Development workflow:

```bash
# 1. Create branch
git checkout -b feature/my-feature

# 2. Make changes
# ... edit files ...

# 3. Lint dan test
pnpm lint
pnpm test -- --run
pnpm check

# 4. Commit (husky akan auto-run pre-commit hooks)
git add .
git commit -m "feat: add new feature"

# 5. Push
git push origin feature/my-feature
```

---

## 📝 Konvensi

### File Naming
- **Components**: kebab-case (`workflow-card.svelte`)
- **Utilities**: kebab-case (`format-time.ts`)
- **Types**: kebab-case (`workflow-types.ts`)

### Code Style
- **No comments**: Kecuali explicitly requested
- **Type safety**: Selalu provide TypeScript types
- **Import order**: Built-ins → External → SvelteKit → Internal → Components → Relative

### Import Order
```typescript
// 1. Node.js built-ins
import path from 'path';

// 2. External libraries (svelte/* first)
import { writable } from 'svelte/store';
import { z } from 'zod';

// 3. SvelteKit imports
import { goto } from '$app/navigation';
import type { PageData } from './$types';

// 4. Internal imports
import { routeForWorkflow } from '$lib/utilities/route-for';
import { workflows } from '$lib/stores/workflows';

// 5. Component imports
import WorkflowCard from '$lib/components/workflow-card.svelte';

// 6. Relative imports
import { helper } from './helper';
```

---

## 🐛 Troubleshooting

Common issues dan solutions tersedia di [Troubleshooting section](./03-panduan-penggunaan.md#14-troubleshooting).

Quick fixes:
```bash
# Clear cache
rm -rf node_modules .svelte-kit
pnpm install

# Type check
pnpm check

# Run linters
pnpm lint
```

---

## 📞 Support

- **Documentation**: https://docs.temporal.io
- **Repository**: https://github.com/temporalio/ui
- **Slack**: https://temporal.io/slack
- **Issues**: https://github.com/temporalio/ui/issues

---

## 📄 Lisensi

MIT License - Lihat file LICENSE di root repository.

---

**Dibuat dengan ❤️ untuk Temporal Community**
