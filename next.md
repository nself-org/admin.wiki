# nself-admin v0.0.8 - Plugin Integration & Database UI

**Target Release**: January 2026
**CLI Alignment**: nself CLI v0.4.8 (Plugin System)
**Focus**: Plugin Management UI + Complete Database Operations

---

## Overview

nself-admin v0.0.8 aligns with the major nself CLI v0.4.8 release which introduces the **Plugin System**. This release adds:

1. **Plugin Management UI** - Install, configure, and monitor plugins
2. **Database Operations** - Complete backup, restore, migration UI
3. **Enhanced CLI Integration** - New commands for plugins and database

---

## Part 1: Plugin Management UI

The nself CLI v0.4.8 introduces a plugin system that syncs external services (Stripe, GitHub, Shopify) into your PostgreSQL database. nself-admin needs UI to manage these plugins.

### 1.1 Plugin Dashboard (`/plugins`)

Main plugin overview page showing:

- [ ] **Installed Plugins Grid**
 - Plugin card for each installed plugin
 - Status indicator (active, syncing, error)
 - Last sync timestamp
 - Quick actions (sync, configure, remove)

- [ ] **Available Plugins Section**
 - Registry browser with categories
 - Search and filter functionality
 - Install button with version selection

- [ ] **Plugin Health Overview**
 - Webhook endpoint status
 - Recent webhook events count
 - Sync statistics (records synced, last sync)

### 1.2 Plugin Installation Flow

- [ ] **Install Modal/Page**
  ```
  1. Select plugin from registry
  2. Configure required environment variables
  3. Review tables to be created
  4. Confirm installation
  5. Show real-time progress from CLI
  ```

- [ ] **Required Environment Variables Form**
 - Dynamic form based on plugin requirements
 - Validation (API keys, secrets)
 - Secure input for sensitive values
 - Link to service documentation

- [ ] **Installation Progress**
 - Stream `nself plugin install <name>` output
 - Show schema creation progress
 - Display Hasura tracking status
 - Success/failure summary

### 1.3 Plugin Detail Page (`/plugins/[name]`)

- [ ] **Plugin Overview**
 - Name, version, description
 - Category and author
 - Installation date
 - Current status

- [ ] **Configuration Tab**
 - Environment variables (masked)
 - Edit configuration
 - Test connection button
 - Webhook URL display with copy button

- [ ] **Schema Tab**
 - List of tables created by plugin
 - Table row counts
 - Quick link to Hasura console
 - Schema visualization

- [ ] **Sync Tab**
 - Manual sync button
 - Sync history timeline
 - Last sync details
 - Sync schedule configuration

- [ ] **Webhooks Tab**
 - Recent webhook events table
 - Event type, timestamp, status
 - Payload preview
 - Retry failed webhooks

- [ ] **Actions Tab**
 - Plugin-specific CLI actions
 - Execute action with output streaming
 - Action history

### 1.4 Plugin CLI Commands to Wrap

```typescript
// API Routes to create
POST /api/plugins/list          → nself plugin list [--installed] [--category <cat>]
POST /api/plugins/install       → nself plugin install <name>[@version]
POST /api/plugins/remove        → nself plugin remove <name> [--keep-data]
POST /api/plugins/update        → nself plugin update <name> [--all]
GET  /api/plugins/[name]/status → nself plugin status <name>
POST /api/plugins/[name]/sync   → nself plugin <name> sync
POST /api/plugins/[name]/action → nself plugin <name> <action> [args]
GET  /api/plugins/updates       → nself plugin updates
POST /api/plugins/refresh       → nself plugin refresh
```

### 1.5 Plugin Types to Define

```typescript
interface Plugin {
  name: string
  version: string
  description: string
  author: string
  category: 'billing' | 'ecommerce' | 'devops' | 'productivity' | 'communication' | 'finance'
  status: 'installed' | 'available' | 'update-available'
  installedAt?: Date
  lastSync?: Date
}

interface PluginConfig {
  name: string
  requires: {
    env: string[]      // Required environment variables
    services: string[] // Required services (postgres, hasura, etc.)
  }
  provides: {
    tables: string[]   // Tables created
    services: string[] // Services added
    routes: PluginRoute[]
  }
}

interface PluginRoute {
  subdomain: string
  target: string
  port: number
}

interface WebhookEvent {
  id: string
  plugin: string
  type: string
  timestamp: Date
  status: 'success' | 'failed' | 'pending'
  payload?: object
}
```

---

## Part 2: Stripe Plugin UI (Priority)

Stripe is the primary plugin for monetization. Full UI support is essential.

### 2.1 Stripe Dashboard (`/plugins/stripe`)

- [ ] **Revenue Overview**
 - MRR (Monthly Recurring Revenue)
 - Active subscriptions count
 - Recent transactions
 - Revenue chart (7/30/90 days)

- [ ] **Customer List**
 - Paginated customer table
 - Search by email/name
 - Customer details modal
 - Link to Stripe dashboard

- [ ] **Subscription Management**
 - Active subscriptions list
 - Subscription details
 - Status filters (active, canceled, past_due)
 - Revenue by plan

- [ ] **Webhook Monitor**
 - Recent Stripe events
 - Event type breakdown
 - Failed events with retry
 - Webhook health indicator

### 2.2 Stripe CLI Commands

```bash
nself plugin stripe sync               # Full sync
nself plugin stripe customers list     # List customers
nself plugin stripe subscriptions list # View subscriptions
nself plugin stripe invoices list      # View invoices
nself plugin stripe webhook list       # View webhook events
nself plugin stripe stats              # Revenue statistics
```

---

## Part 3: GitHub Plugin UI

DevOps plugin for syncing repository data.

### 3.1 GitHub Dashboard (`/plugins/github`)

- [ ] **Repository Overview**
 - Synced repositories grid
 - Repo health indicators
 - Recent activity

- [ ] **Issues & PRs**
 - Open issues count
 - Open PRs count
 - Recent activity feed

- [ ] **CI/CD Status**
 - GitHub Actions runs
 - Deployment status
 - Build success rate

### 3.2 GitHub CLI Commands

```bash
nself plugin github sync               # Sync repository data
nself plugin github repos list         # List repositories
nself plugin github issues list        # View issues
nself plugin github prs list           # View pull requests
nself plugin github actions list       # View workflow runs
nself plugin github stats              # Repository statistics
```

---

## Part 4: Shopify Plugin UI

E-commerce plugin for syncing store data.

### 4.1 Shopify Dashboard (`/plugins/shopify`)

- [ ] **Store Overview**
 - Total products
 - Active orders
 - Inventory alerts
 - Revenue summary

- [ ] **Product Catalog**
 - Product list with images
 - Inventory levels
 - Variant management

- [ ] **Order Management**
 - Recent orders table
 - Order status filters
 - Order details modal

### 4.2 Shopify CLI Commands

```bash
nself plugin shopify sync              # Sync store data
nself plugin shopify products list     # List products
nself plugin shopify orders list       # View orders
nself plugin shopify customers list    # View customers
nself plugin shopify stats             # Sales statistics
```

---

## Part 5: Complete Database UI

### 5.1 Backup Management (`/database/backups`)

- [ ] **Backup List**
 - All backups with timestamps
 - Size and type indicators
 - Environment labels
 - Download/delete actions

- [ ] **Create Backup**
 - Backup type selection:
 - Full (database + files)
 - Database only
 - Files only
 - Naming/tagging
 - Progress indicator
 - Verification status

- [ ] **Scheduled Backups**
 - Visual cron editor
 - Retention policy
 - Email notifications
 - Per-environment schedules

- [ ] **Backup Settings**
 - Storage location (local, S3, etc.)
 - Compression options
 - Encryption toggle
 - Cloud provider config

### 5.2 Restore Operations (`/database/restore`)

- [ ] **Restore Flow**
 - Select backup source
 - Target environment selector
 - Pre-restore warnings
 - Confirmation modal
 - Progress with steps
 - Post-restore health check

### 5.3 Migration Management (`/database/migrations`)

- [ ] **Migration Status**
 - Applied migrations list
 - Pending migrations indicator
 - Failed migrations with errors
 - Rollback options

- [ ] **Migration Actions**
 - Run all pending
 - Run specific migration
 - Create new migration
 - Migration diff preview

### 5.4 Schema Browser (`/database/schema`)

- [ ] **Table Explorer**
 - Visual table list
 - Row counts
 - Size information
 - Quick actions

- [ ] **Table Details**
 - Column definitions
 - Types and constraints
 - Indexes
 - Foreign keys
 - Relationships

### 5.5 SQL Console Enhancement (`/database/console`)

- [ ] **Monaco Editor** with syntax highlighting
- [ ] **Query History** (persisted)
- [ ] **Saved Queries** library
- [ ] **Results Export** (CSV, JSON)
- [ ] **Query Explain/Analyze**
- [ ] **Multiple Databases** support

### 5.6 Database CLI Commands

```bash
# Migrations
nself db migrate up [N]        # Run migrations
nself db migrate down [N]      # Rollback
nself db migrate create <name> # Create migration
nself db migrate status        # Show status

# Seeding
nself db seed                  # Run seeds
nself db seed create <name>    # Create seed file

# Backup/Restore
nself db backup create         # Create backup
nself db backup list           # List backups
nself db restore <file>        # Restore backup

# Schema
nself db schema scaffold <tpl> # Create from template
nself db schema diagram        # Export to DBML
nself db types                 # Generate TypeScript

# Analysis
nself db inspect               # Overview
nself db inspect size          # Table sizes
nself db inspect slow          # Slow queries
```

---

## Part 6: API Routes to Create

### Plugin Routes

```typescript
// Plugin Management
GET  /api/plugins                         // List all plugins
GET  /api/plugins/available               // List available from registry
GET  /api/plugins/installed               // List installed only
POST /api/plugins/install                 // Install plugin
POST /api/plugins/remove                  // Remove plugin
GET  /api/plugins/updates                 // Check for updates
POST /api/plugins/update                  // Update plugin(s)

// Plugin Details
GET  /api/plugins/[name]                  // Plugin details
GET  /api/plugins/[name]/status           // Plugin status
GET  /api/plugins/[name]/config           // Plugin configuration
PUT  /api/plugins/[name]/config           // Update configuration
GET  /api/plugins/[name]/schema           // Tables created
GET  /api/plugins/[name]/webhooks         // Webhook events

// Plugin Actions
POST /api/plugins/[name]/sync             // Trigger sync
POST /api/plugins/[name]/action           // Execute action
GET  /api/plugins/[name]/stats            // Get statistics
```

### Database Routes

```typescript
// Backup Management
GET  /api/database/backups                // List all backups
POST /api/database/backups/create         // Create backup
POST /api/database/backups/restore        // Restore backup
GET  /api/database/backups/download/[id]  // Download backup
DELETE /api/database/backups/[id]         // Delete backup
GET  /api/database/backups/schedule       // Get schedule
PUT  /api/database/backups/schedule       // Update schedule

// Migrations
GET  /api/database/migrations             // List migrations
POST /api/database/migrations/run         // Run migrations
POST /api/database/migrations/rollback    // Rollback
POST /api/database/migrations/create      // Create new

// Schema
GET  /api/database/schema                 // Full schema info
GET  /api/database/schema/tables          // List tables
GET  /api/database/schema/tables/[name]   // Table details
POST /api/database/schema/scaffold        // Create from template

// Query
POST /api/database/query                  // Execute SQL
GET  /api/database/query/history          // Query history
POST /api/database/query/save             // Save query
GET  /api/database/query/saved            // List saved queries

// Analysis
GET  /api/database/inspect                // Overview
GET  /api/database/inspect/size           // Table sizes
GET  /api/database/inspect/slow           // Slow queries
GET  /api/database/inspect/indexes        // Index usage
```

---

## Part 7: UI Components to Build

### New Components

```
components/
├── plugins/
│   ├── PluginCard.tsx           # Plugin display card
│   ├── PluginGrid.tsx           # Grid of plugin cards
│   ├── PluginInstallModal.tsx   # Installation wizard
│   ├── PluginConfigForm.tsx     # Configuration form
│   ├── PluginStatusBadge.tsx    # Status indicator
│   ├── PluginActionButton.tsx   # Execute action
│   ├── WebhookEventTable.tsx    # Webhook events list
│   ├── SyncHistoryTimeline.tsx  # Sync history
│   └── PluginSchemaViewer.tsx   # Schema visualization
├── database/
│   ├── BackupCard.tsx           # Backup display
│   ├── BackupList.tsx           # List of backups
│   ├── BackupCreateModal.tsx    # Create backup wizard
│   ├── RestoreConfirmModal.tsx  # Restore confirmation
│   ├── MigrationTable.tsx       # Migration list
│   ├── SchemaExplorer.tsx       # Schema browser
│   ├── TableDetails.tsx         # Table information
│   ├── SQLEditor.tsx            # Monaco-based editor
│   ├── QueryResults.tsx         # Results display
│   ├── QueryHistory.tsx         # History panel
│   └── CronScheduleEditor.tsx   # Visual cron editor
└── stripe/
    ├── RevenueChart.tsx         # Revenue visualization
    ├── CustomerTable.tsx        # Customer list
    ├── SubscriptionList.tsx     # Subscriptions
    └── StripeWebhookLog.tsx     # Webhook events
```

---

## Part 8: New Pages

```
app/
├── plugins/
│   ├── page.tsx                 # Plugin dashboard
│   ├── [name]/
│   │   └── page.tsx             # Plugin detail page
│   └── install/
│       └── page.tsx             # Install wizard
├── database/
│   ├── page.tsx                 # Database overview
│   ├── backups/
│   │   └── page.tsx             # Backup management
│   ├── restore/
│   │   └── page.tsx             # Restore operations
│   ├── migrations/
│   │   └── page.tsx             # Migration management
│   ├── schema/
│   │   └── page.tsx             # Schema browser
│   └── console/
│       └── page.tsx             # SQL console
```

---

## Part 9: Navigation Updates

### Add to Sidebar

```typescript
{
  section: 'Plugins',
  icon: 'puzzle-piece',
  items: [
    { name: 'Overview', href: '/plugins' },
    { name: 'Stripe', href: '/plugins/stripe', conditional: 'plugin:stripe' },
    { name: 'GitHub', href: '/plugins/github', conditional: 'plugin:github' },
    { name: 'Shopify', href: '/plugins/shopify', conditional: 'plugin:shopify' },
    { name: 'Install', href: '/plugins/install' },
  ]
},
{
  section: 'Database',
  icon: 'database',
  items: [
    { name: 'Overview', href: '/database' },
    { name: 'Backups', href: '/database/backups' },
    { name: 'Restore', href: '/database/restore' },
    { name: 'Migrations', href: '/database/migrations' },
    { name: 'Schema', href: '/database/schema' },
    { name: 'Console', href: '/database/console' },
  ]
}
```

---

## Part 10: Testing Checklist

### Plugin Tests

- [ ] Plugin registry loads correctly
- [ ] Plugin installation completes
- [ ] Plugin configuration saves
- [ ] Plugin sync executes
- [ ] Webhook events display
- [ ] Plugin removal works
- [ ] Plugin updates work

### Database Tests

- [ ] Backup creation works
- [ ] Backup list displays
- [ ] Backup download works
- [ ] Restore completes
- [ ] Migrations run correctly
- [ ] Schema browser loads
- [ ] SQL console executes queries
- [ ] Query history saves

---

## Part 11: Dependencies

### NPM Packages to Add

```json
{
  "@monaco-editor/react": "^4.6.0",    // SQL editor
  "cronstrue": "^2.0.0",               // Cron to human readable
  "react-cron-generator": "^2.0.0",   // Visual cron editor
  "recharts": "^2.10.0"                // Charts for Stripe dashboard
}
```

---

## Part 12: Success Metrics

### v0.0.8 Complete When:

- [ ] All 3 launch plugins have dedicated UI
- [ ] Plugin install/remove/update flows work
- [ ] Backup/restore fully functional
- [ ] SQL console with Monaco editor works
- [ ] Migration management complete
- [ ] Schema browser displays all tables
- [ ] Webhook event monitoring works
- [ ] All API routes documented
- [ ] Tests pass

---

## Timeline

| Week | Focus |
|------|-------|
| 1 | Plugin infrastructure (routes, types, base components) |
| 2 | Plugin dashboard and install flow |
| 3 | Stripe plugin UI |
| 4 | Database backup/restore UI |
| 5 | SQL console and schema browser |
| 6 | Testing and polish |

---

## CLI Version Alignment

| nself CLI | nself-admin | Focus |
|-----------|-------------|-------|
| v0.4.7 | v0.0.7 | Deployment features |
| **v0.4.8** | **v0.0.8** | **Plugin system + Database UI** |
| v0.4.9 | v0.0.9 | QA, polish, scale |
| v0.5.0 | v0.1.0 | Production-ready |

---

## Part 13: Post-v0.0.8 Documentation Overhaul

**CRITICAL**: Once v0.0.8 implementation is complete, the `/docs` folder requires a full, exhaustive documentation upgrade. This is NOT optional - the docs must become the single source of truth for absolutely everything about nself-admin.

### Documentation Philosophy

The documentation must be:
- **Exhaustive** - Every feature, page, tab, button, API route documented
- **Technical** - Include code examples, TypeScript interfaces, implementation details
- **Visual** - Screenshots, diagrams, flowcharts for complex workflows
- **Searchable** - Proper headings, anchors, cross-references
- **Versioned** - Clear version alignment with nself CLI

### Required Documentation Structure

```
docs/
├── Home.md                          # Landing page with full feature overview
├── README.md                        # Complete getting started guide
│
├── installation/
│   ├── Quick-Start.md               # 5-minute setup (Docker one-liner)
│   ├── Docker-Installation.md       # Complete Docker setup guide
│   │   ├── Prerequisites
│   │   ├── Pull and run commands
│   │   ├── Environment variables (every single one)
│   │   ├── Volume mounts explained
│   │   ├── Network configuration
│   │   ├── Resource requirements
│   │   └── Troubleshooting startup issues
│   ├── Docker-Compose.md            # docker-compose.yml integration
│   ├── Standalone-Installation.md   # Running without Docker
│   ├── Development-Setup.md         # Local development environment
│   └── Upgrading.md                 # Version upgrade procedures
│
├── authentication/
│   ├── Overview.md                  # Auth system explanation
│   ├── First-Time-Setup.md          # Initial password configuration
│   ├── Login-Flow.md                # Login page, sessions, cookies
│   ├── Session-Management.md        # LokiJS sessions, TTL, expiry
│   ├── Password-Requirements.md     # Dev vs prod password rules
│   └── Security-Headers.md          # CSRF, XSS protection
│
├── dashboard/
│   ├── Overview.md                  # Dashboard layout and purpose
│   ├── Service-Cards.md             # Each service card explained
│   ├── Health-Indicators.md         # Status colors, meanings
│   ├── Quick-Actions.md             # Start/stop/restart buttons
│   ├── Metrics-Display.md           # CPU, memory, disk stats
│   └── Notifications.md             # Alerts and warnings
│
├── services/
│   ├── Overview.md                  # Service management concepts
│   ├── Core-Services.md             # PostgreSQL, Hasura, Auth, Nginx
│   │   ├── PostgreSQL page details
│   │   ├── Hasura page details
│   │   ├── Auth page details
│   │   └── Nginx page details
│   ├── Optional-Services.md         # Redis, MinIO, Mailpit, etc.
│   │   ├── Each service page documented
│   │   ├── Enable/disable flow
│   │   └── Configuration options
│   ├── Custom-Services.md           # CS_1, CS_2, etc.
│   ├── Service-Logs.md              # Log viewer functionality
│   ├── Service-Actions.md           # Start, stop, restart, exec
│   └── Health-Checks.md             # Health check configuration
│
├── plugins/
│   ├── Overview.md                  # Plugin system introduction
│   ├── Plugin-Dashboard.md          # /plugins page documentation
│   │   ├── Installed plugins grid
│   │   ├── Available plugins section
│   │   ├── Health overview panel
│   │   └── Every button and action
│   ├── Installing-Plugins.md        # Installation wizard flow
│   │   ├── Step 1: Browse registry
│   │   ├── Step 2: Configure env vars
│   │   ├── Step 3: Review tables
│   │   ├── Step 4: Installation progress
│   │   └── Step 5: Post-install options
│   ├── Plugin-Detail-Page.md        # /plugins/[name] documentation
│   │   ├── Overview tab
│   │   ├── Configuration tab
│   │   ├── Schema tab
│   │   ├── Sync tab
│   │   ├── Webhooks tab
│   │   └── Actions tab
│   ├── Stripe-Dashboard.md          # /plugins/stripe specifics
│   │   ├── Revenue metrics panel
│   │   ├── Customer list
│   │   ├── Subscription viewer
│   │   ├── Invoice list
│   │   └── Webhook monitor
│   ├── GitHub-Dashboard.md          # /plugins/github specifics
│   ├── Shopify-Dashboard.md         # /plugins/shopify specifics
│   ├── Webhook-Monitoring.md        # Webhook event viewer
│   ├── Sync-Management.md           # Manual and scheduled syncs
│   └── Plugin-Removal.md            # Remove plugin flow
│
├── database/
│   ├── Overview.md                  # Database management intro
│   ├── Backups.md                   # /database/backups page
│   │   ├── Backup list view
│   │   ├── Create backup wizard
│   │   ├── Backup types (full, db-only, files-only)
│   │   ├── Download backups
│   │   ├── Delete backups
│   │   └── Scheduled backups (cron editor)
│   ├── Restore.md                   # /database/restore page
│   │   ├── Select backup source
│   │   ├── Target environment
│   │   ├── Confirmation flow
│   │   ├── Progress display
│   │   └── Post-restore verification
│   ├── Migrations.md                # /database/migrations page
│   │   ├── Migration list
│   │   ├── Run migrations
│   │   ├── Rollback migrations
│   │   ├── Create new migration
│   │   └── Migration status
│   ├── Schema-Browser.md            # /database/schema page
│   │   ├── Table list
│   │   ├── Table details view
│   │   ├── Column information
│   │   ├── Indexes and constraints
│   │   └── Relationships
│   ├── SQL-Console.md               # /database/console page
│   │   ├── Monaco editor features
│   │   ├── Query execution
│   │   ├── Results display
│   │   ├── Query history
│   │   ├── Saved queries
│   │   ├── Export options (CSV, JSON)
│   │   └── Explain/analyze
│   └── Seeding.md                   # Seed management
│
├── configuration/
│   ├── Overview.md                  # Configuration management
│   ├── Environment-Tabs.md          # Local, Dev, Stage, Prod, Secrets tabs
│   ├── Environment-Variables.md     # Complete variable reference
│   │   ├── Core configuration
│   │   ├── Service enable flags
│   │   ├── Database configuration
│   │   ├── Hasura configuration
│   │   ├── Auth configuration
│   │   ├── Storage configuration
│   │   ├── Custom services
│   │   ├── Frontend apps
│   │   ├── Backup configuration
│   │   └── Monitoring configuration
│   ├── SSL-Configuration.md         # /config/ssl page
│   │   ├── Certificate status
│   │   ├── Local cert generation (mkcert)
│   │   ├── Let's Encrypt setup
│   │   └── Trust store installation
│   └── Access-Levels.md             # Dev, Sr Dev, Lead Dev permissions
│
├── deployment/
│   ├── Overview.md                  # Deployment concepts
│   ├── Environments-Page.md         # /deployment/environments
│   ├── Staging-Deployment.md        # /deployment/staging
│   ├── Production-Deployment.md     # /deployment/prod
│   ├── Deployment-Flow.md           # Step-by-step deployment
│   └── Rollback.md                  # Rollback procedures
│
├── monitoring/
│   ├── Overview.md                  # Monitoring capabilities
│   ├── Service-Health.md            # Health check display
│   ├── Logs-Viewer.md               # Real-time log streaming
│   ├── Resource-Usage.md            # CPU, memory, disk monitoring
│   └── Alerts.md                    # Alert configuration
│
├── api/
│   ├── Overview.md                  # API introduction
│   ├── Authentication.md            # API authentication
│   ├── Health-Endpoints.md          # /api/health, /api/version
│   ├── Project-Endpoints.md         # /api/project/*
│   ├── Docker-Endpoints.md          # /api/docker/*
│   ├── Services-Endpoints.md        # /api/services/*
│   ├── Database-Endpoints.md        # /api/database/*
│   ├── Config-Endpoints.md          # /api/config/*
│   ├── Plugin-Endpoints.md          # /api/plugins/*
│   ├── CLI-Endpoints.md             # /api/cli/*
│   ├── Deploy-Endpoints.md          # /api/deploy/*
│   └── Error-Handling.md            # Error response format
│
├── architecture/
│   ├── Overview.md                  # System architecture
│   ├── Tech-Stack.md                # Next.js, React, TypeScript, etc.
│   ├── Database-Design.md           # LokiJS schema, collections
│   ├── Authentication-Flow.md       # Auth system internals
│   ├── CLI-Integration.md           # How admin wraps CLI commands
│   ├── Docker-Integration.md        # Dockerode, socket access
│   └── File-Structure.md            # Complete source tree explanation
│
├── development/
│   ├── Setup.md                     # Development environment
│   ├── Running-Locally.md           # npm run dev
│   ├── Testing.md                   # Jest tests
│   ├── Building.md                  # Production build
│   ├── Docker-Build.md              # Building Docker image
│   ├── Contributing.md              # Contribution guidelines
│   └── Code-Style.md                # ESLint, Prettier, conventions
│
├── troubleshooting/
│   ├── Common-Issues.md             # Frequently encountered problems
│   ├── Docker-Issues.md             # Container won't start, etc.
│   ├── Authentication-Issues.md     # Login problems
│   ├── Database-Issues.md           # Connection problems
│   ├── CLI-Issues.md                # CLI not found, path issues
│   └── Debug-Mode.md                # Enabling debug logging
│
├── reference/
│   ├── CLI-Commands.md              # All CLI commands admin wraps
│   ├── Keyboard-Shortcuts.md        # Any keyboard shortcuts
│   ├── Ports-Reference.md           # All ports used
│   ├── TypeScript-Interfaces.md     # All TypeScript types
│   └── Changelog.md                 # Version history
│
└── wiki/
    ├── _Sidebar.md                  # Wiki navigation
    ├── _Footer.md                   # Wiki footer
    └── _Header.md                   # Wiki header (if needed)
```

### Documentation Requirements Per Page

For EVERY page in nself-admin, documentation must include:

1. **Purpose** - What this page is for
2. **URL** - The route (e.g., `/plugins/stripe`)
3. **Access** - Who can access (auth requirements)
4. **Screenshot** - Visual of the page
5. **Layout** - Description of UI sections
6. **Features** - Every feature on the page
7. **Actions** - Every button, link, interaction
8. **API Routes** - Backend routes this page uses
9. **CLI Commands** - What CLI commands are executed
10. **Related Pages** - Links to related documentation

### Documentation Requirements Per API Route

For EVERY API route, documentation must include:

1. **Endpoint** - Full URL path
2. **Method** - GET, POST, PUT, DELETE
3. **Authentication** - Required or not
4. **Request Body** - Full TypeScript interface
5. **Query Parameters** - All supported params
6. **Response Format** - Success and error responses
7. **CLI Command** - What CLI command is executed (if any)
8. **Example** - curl or fetch example
9. **Errors** - Possible error codes and meanings

### Documentation Requirements Per Component

For significant React components, document:

1. **Purpose** - What the component does
2. **Props** - All props with types
3. **State** - Internal state management
4. **Events** - Event handlers
5. **Styling** - Tailwind classes used
6. **Example** - Usage example

### Quality Checklist

Before docs are considered complete:

- [ ] Every page in the app is documented
- [ ] Every API route is documented
- [ ] Every environment variable is documented
- [ ] Every CLI command mapping is documented
- [ ] All screenshots are current
- [ ] All code examples work
- [ ] All links are valid
- [ ] Search/navigation works in Wiki
- [ ] Mobile-friendly formatting
- [ ] No placeholder text
- [ ] No TODO comments
- [ ] Version numbers are correct
- [ ] CLI version alignment is documented

### Timeline for Documentation

After v0.0.8 implementation:
- Week 1: Installation and authentication docs
- Week 2: Dashboard and services docs
- Week 3: Plugins documentation (all pages)
- Week 4: Database documentation (all pages)
- Week 5: Configuration and deployment docs
- Week 6: API reference (all routes)
- Week 7: Architecture and development docs
- Week 8: Review, screenshots, final polish

---

*Last Updated: January 2026*
*Aligned with: nself CLI v0.4.8 Plugin System*
