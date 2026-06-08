# Eatlo — Architecture

This document describes how Eatlo is put together: the system as a whole, how a request and an event move through it, how it's deployed, and how its major pieces relate to each other. It's written so an engineer can understand the *shape* of the system without reading the code.

## 1. System Overview

Eatlo is a **modular monolith**: a single Express application serves four distinct front-end surfaces (customer, kitchen, admin, superadmin) plus a marketing site, and hosts the real-time layer (Socket.io) in the same process. All of them share one PostgreSQL connection pool.

```mermaid
flowchart LR
    subgraph Browser["Browsers / Devices"]
        direction TB
        QR["Customer<br/>(QR scan → mobile browser)"]
        KDS["Kitchen Display<br/>(tablet / monitor)"]
        Owner["Admin / Owner<br/>(desktop / mobile)"]
        Ops["Superadmin<br/>(operator console)"]
    end

    subgraph Frontend["Frontend — React 18 + Vite + Tailwind (Vercel)"]
        Router["React Router v6<br/>route-based code split per surface"]
        Ctx["Context layer<br/>AuthContext · CartContext · SessionContext"]
        SocketClient["socket.io-client<br/>useSocket / useOrders hooks"]
    end

    subgraph Backend["Backend — Node.js + Express (Railway)"]
        direction TB
        MW["Security middleware chain<br/>Helmet · CORS · HPP · rate limiting"]
        Auth["Auth layer<br/>JWT verify · RBAC (authorise) · ownership checks"]
        Routes["Route layer<br/>auth / public / kitchen / admin / ratings / superadmin"]
        Ctrl["Controllers<br/>business logic, transactions, validation"]
        SocketSrv["Socket.io server<br/>room-scoped broadcast"]
        BgJobs["Interval jobs<br/>86-restore · combo recompute · overdue sweep"]
    end

    DB[("PostgreSQL<br/>raw SQL via pg.Pool<br/>multi-tenant: restaurant_id everywhere")]

    subgraph Ext["External Services"]
        AI["OpenAI gpt-4o-mini"]
        CDN["Cloudinary"]
        Mail["Resend / Nodemailer"]
        Err["Sentry"]
    end

    QR & KDS & Owner --> Router
    Ops -.->|secret-header auth, no UI nav link| Router
    Router --> Ctx --> SocketClient
    SocketClient <-->|WebSocket| SocketSrv

    Router -->|HTTPS / REST| MW --> Auth --> Routes --> Ctrl
    Ctrl --> DB
    Ctrl --> SocketSrv
    Ctrl --> AI
    Ctrl --> CDN
    Ctrl --> Mail
    Backend --> Err
    BgJobs --> DB
    BgJobs --> SocketSrv
```

**Why a monolith, not microservices?** A single restaurant order touches the database, triggers a socket broadcast to three different audiences, and may recalculate totals — all in the same logical operation. Keeping that in one process with one transaction boundary makes "the kitchen, the customer, and the admin all agree on the order's state" a property of the architecture rather than something to be reconciled across service boundaries. For a solo-operated system serving a still-growing tenant base, the operational simplicity of one deployable unit outweighs the theoretical scalability benefits of splitting it up — a split that would mostly add network calls and consistency problems at this stage.

## 2. Request & Data Flow

A representative end-to-end flow — placing an order — touches almost every layer of the system:

```mermaid
flowchart TD
    A["Customer scans table QR"] --> B["POST /api/session/start<br/>(creates/resumes session, returns session_token)"]
    B --> C["GET /api/menu/:slug<br/>(schedule-aware menu: items, modifiers, combos, active offers)"]
    C --> D["Customer builds cart client-side<br/>(CartContext)"]
    D --> E["POST /api/orders<br/>{ session_token, items, modifiers }"]

    E --> F{"standardLimiter<br/>rate check"}
    F -->|pass| G["Validate session + restaurant"]
    G --> H["BEGIN transaction"]
    H --> I["Re-fetch item & modifier prices from DB<br/>(never trust client-supplied prices)"]
    I --> J["Compute subtotal → resolve best discount → calculate GST (CGST/SGST split)"]
    J --> K["INSERT order + order_items + order_item_modifiers"]
    K --> L["COMMIT"]
    L --> M["Respond 201 to customer"]
    L --> N["emit order:new → kitchen room + admin room"]

    N --> O["Kitchen updates item status via PATCH /kitchen/items/:id/status"]
    O --> P["Recalculate order totals transactionally"]
    P --> Q["emit item:updated / order:updated → session room + admin room"]
    Q --> R["Customer's live tracker updates instantly"]
```

Every state-changing write follows the same shape: **validate → transact → commit → broadcast**. Nothing is ever broadcast before the database commit succeeds, which means a client can never observe state that the system itself doesn't durably have.

## 3. Component Relationships

```mermaid
flowchart TB
    subgraph FE["Frontend structure"]
        Pages["Pages<br/>customer/ · kitchen/ · admin/ · superadmin"]
        Comps["Shared components<br/>ui/ (Button, Card, Modal, FoodTypeDot…)<br/>layout/ (AdminSidebar, PageLayout)<br/>domain/ (OrderTimer, ModifierSheet, OnboardingChecklist…)"]
        Hooks["Hooks<br/>useSocket · useOrders"]
        Context["Context providers<br/>AuthContext · CartContext · SessionContext"]
        Utils["Utils<br/>api.js (axios + interceptors) · socket.js · format.js · billPrinter.js · qrUtils.js"]
    end

    subgraph BE["Backend structure"]
        RouteLayer["Routes<br/>thin — wire paths to controllers + middleware"]
        ControllerLayer["Controllers<br/>auth · public · kitchen · admin · ratings · superAdmin · cancel · discounts · menuImport · upload"]
        MiddlewareLayer["Middleware<br/>authenticate · authorise · ownership · rateLimiter · validate · errorHandler"]
        UtilLayer["Domain utils<br/>discountUtils · waitTimeUtils · comboUtils · scheduleUtils · menuImportUtils · emailUtils · tokenBlacklist"]
        DataLayer["Data access<br/>db/pool.js (pg.Pool) · db/queries.js (named, parameterised SQL)"]
    end

    Pages --> Comps
    Pages --> Hooks --> Utils
    Pages --> Context
    Context --> Utils

    Utils -->|HTTPS| RouteLayer
    RouteLayer --> MiddlewareLayer --> ControllerLayer
    ControllerLayer --> UtilLayer
    ControllerLayer --> DataLayer
    UtilLayer --> DataLayer
```

The backend follows a conventional **routes → middleware → controllers → data** layering, with cross-cutting domain logic (discount evaluation, wait-time estimation, combo mining, schedule checks) factored into standalone utility modules that controllers compose rather than duplicate. The frontend mirrors the backend's audience split — customer, kitchen, admin, superadmin pages are fully separate route trees — while sharing a common UI kit, context layer, and API/socket utilities.

## 4. Deployment Architecture

```mermaid
flowchart LR
    Dev["git push to main"] --> GH["GitHub repository"]

    GH -->|auto-deploy| Railway["Railway<br/>Express API + Socket.io server<br/>runs inline migrations on boot"]
    GH -->|auto-deploy| Vercel["Vercel<br/>React SPA (customer/kitchen/admin/superadmin)<br/>+ static marketing site"]

    Railway --> PG[("Managed PostgreSQL<br/>(Railway)")]
    Railway --> Backup["Scheduled DB backups<br/>(superadmin-triggered + scripted)"]

    Vercel -->|HTTPS + WSS| Railway

    Railway -.-> Sentry["Sentry<br/>error tracking"]
    Railway -.-> Cloudinary["Cloudinary<br/>media CDN"]
    Railway -.-> Resend["Resend<br/>transactional email"]
    Railway -.-> OpenAI["OpenAI API<br/>menu import"]
```

Both the API and the frontend deploy automatically on push to `main` — Railway for the stateful backend (which also runs the idempotent SQL migrations as part of its boot sequence) and Vercel for the static, CDN-distributed frontend. This push-to-deploy setup is deliberately low-ceremony: for a system maintained by one person who needs to ship fixes the same day they're found, the deployment pipeline has to be invisible when it works and obvious when it doesn't (hence Sentry sitting in the loop from day one).

## 5. Multi-Tenancy Model

```mermaid
flowchart TB
    subgraph Tenant1["Restaurant A (e.g. Spice Garden)"]
        T1Tables["tables, menu, staff"]
        T1Orders["sessions, orders, payments"]
    end
    subgraph Tenant2["Restaurant B"]
        T2Tables["tables, menu, staff"]
        T2Orders["sessions, orders, payments"]
    end

    subgraph SharedDB["Single shared PostgreSQL schema"]
        Note["Every tenant-owned row carries restaurant_id<br/>(FK with ON DELETE CASCADE)"]
    end

    T1Tables & T1Orders & T2Tables & T2Orders -.->|all rows scoped by restaurant_id| SharedDB

    JWT["Staff JWT payload<br/>{ staffId, role, restaurantId, jti }"] --> Scope["Every query filtered by<br/>req.staff.restaurant_id"]
    Scope --> Guard["requireOwnership middleware<br/>(allow-listed tables, defense-in-depth re-check)"]
    Guard --> SharedDB
```

Eatlo uses **shared-schema, row-level multi-tenancy**: one database, one set of tables, with `restaurant_id` as the tenant boundary on every owned row. The tenant ID is read from the authenticated staff member's JWT — never from request parameters or body — and an additional `requireOwnership` middleware re-verifies, on an allow-listed set of tables, that the specific resource being acted on actually belongs to the caller's restaurant. This two-layer approach (scope-by-default *and* explicitly re-check) is the system's main defense against the most damaging class of bug a multi-tenant SaaS can ship: one customer seeing another customer's data.
