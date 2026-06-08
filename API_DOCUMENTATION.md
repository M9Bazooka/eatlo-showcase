# Eatlo — API Documentation

A reference for Eatlo's REST surface, grouped by resource/audience. All endpoints are prefixed with `/api`, return JSON in the shape `{ success: boolean, data?: ..., message?: string }`, and are versionless.

This document describes the *interface* — methods, paths, purpose, and the key fields a client sends or receives. It intentionally omits middleware chains, internal validation rules, and anything security-sensitive (token formats, header names, rate-limit thresholds).

---

## Auth — `/api/auth`

Staff-facing authentication. Customers never authenticate — they're identified by an anonymous per-table session token (see **Public** below).

| Method | Path | Description |
|---|---|---|
| `POST` | `/login` | Authenticates a staff member with email + password; returns a JWT and profile |
| `GET` | `/me` | Returns the authenticated staff member's profile (`id`, `name`, `email`, `role`, `restaurantId`) |
| `POST` | `/logout` | Revokes the current session's token |
| `POST` | `/forgot-password` | Sends a password-reset link to the given email if an account exists |
| `POST` | `/reset-password` | Consumes a reset token from the emailed link and sets a new password |
| `GET` | `/verify-email` | Verifies a staff member's email address via a emailed token |
| `POST` | `/resend-verification` | Re-sends the email-verification link |
| `POST` | `/accept-invite` | Lets a staff member invited by an owner/manager set their password and activate their account |

---

## Public / Customer — `/api`

The customer-facing surface. No login is required — a **session token**, created when the customer scans their table's QR code, identifies the customer's table and order history for the duration of their visit.

| Method | Path | Description |
|---|---|---|
| `POST` | `/session/start` | Starts (or resumes) a session for a table; returns a `session_token` and the restaurant/table context |
| `GET` | `/menu/:slug` | Returns the restaurant's live menu — categories, items, modifiers, combo suggestions, and active offers, all filtered by current time-window availability |
| `POST` | `/orders` | Places an order for the session: `{ session_token, items: [{ menu_item_id, quantity, modifiers, customisation_notes }], special_instructions }` — server snapshots prices, applies the best discount, and computes GST |
| `GET` | `/orders/session/:token` | Returns every order placed in the session, for the live order-tracking view |
| `GET` | `/orders/:orderId` | Returns a single order's detail (items, statuses, totals) |
| `POST` | `/help-alert` | Raises a "customer needs assistance" alert for the table, surfaced live to kitchen and admin |
| `POST` | `/bill/request` | Requests the bill for the session, surfaced live to kitchen and admin |
| `POST` | `/menu/combos` | Returns combo/upsell suggestions for a given set of items, mined from order history |
| `POST` | `/orders/:orderId/items/:itemId/cancel` | Instantly cancels an item that hasn't started preparing yet (free, no approval needed) |
| `POST` | `/orders/:orderId/items/:itemId/cancel-request` | Requests cancellation of an item that's already preparing/ready — routed to the kitchen for approval, with `{ reason, note }` |
| `POST` | `/orders/:orderId/items/:itemId/replace` | Requests swapping an item for a different menu item |

---

## Kitchen — `/api/kitchen`

The kitchen display system (KDS). Requires staff authentication; most actions are restricted to `captain` role and above (waiters can view but not action).

| Method | Path | Description |
|---|---|---|
| `GET` | `/orders` | Returns the live order queue for the restaurant, grouped for the kitchen display |
| `PATCH` | `/orders/:orderId/status` | Updates an order's overall status (e.g. moving it to `preparing`, `ready`, `served`) |
| `PATCH` | `/items/:itemId/status` | Updates a single item's prep status independently of the rest of its order |
| `GET` | `/alerts` | Returns active customer alerts (help requests, bill requests) for the restaurant |
| `PATCH` | `/alerts/:alertId/ack` | Acknowledges (dismisses) a customer alert |
| `PATCH` / `POST` | `/bill/:paymentId/complete` | Marks a session's bill as paid and closes the session |
| `GET` | `/tables/running` | Returns tables with active sessions and their running totals |
| `GET` | `/menu-items` | Returns the menu in a kitchen-oriented shape (availability, prep times, 86 status) |
| `PATCH` | `/menu-items/:menuItemId/86` | Marks an item temporarily unavailable ("86'd"), with an optional reason and auto-restore time |
| `GET` | `/tables/merges` | Returns currently active table merges |
| `POST` | `/tables/merge` | Merges two tables (e.g. for a large group) into one running session |
| `DELETE` | `/tables/merge/:mergeId` | Unmerges previously merged tables |
| `PATCH` | `/cancel-requests/:requestId/approve` | Approves a customer's cancellation request, optionally applying or waiving a charge |
| `PATCH` | `/cancel-requests/:requestId/reject` | Rejects a customer's cancellation request |

---

## Admin — `/api/admin`

The owner/manager dashboard. Every route in this group requires staff authentication with `owner` or `manager` role.

### Restaurant & Dashboard
| Method | Path | Description |
|---|---|---|
| `GET` / `PUT` | `/restaurant` | Reads or updates the restaurant's profile (name, address, GST settings, etc.) |
| `PATCH` | `/restaurant/logo-url` | Updates the restaurant's logo URL |
| `PATCH` | `/restaurant/toggle-open` | Toggles the restaurant between open and closed (customers see a "we're closed" screen when closed) |
| `GET` | `/dashboard` | Returns today's stats, a weekly sales chart, and the live alerts feed |
| `GET` | `/onboarding-status` | Returns the new-owner setup checklist's completion state |
| `GET` | `/billing-status` | Returns the restaurant's current billing/subscription status |
| `GET` | `/pending-payments` | Returns payment requests awaiting confirmation |

### Tables
| Method | Path | Description |
|---|---|---|
| `GET` / `POST` | `/tables` | Lists or creates restaurant tables |
| `PUT` / `PATCH` | `/tables/:tableId` | Updates a table (number, label, capacity, section) |
| `DELETE` | `/tables/:tableId` | Removes a table |
| `POST` / `PATCH` | `/tables/:tableId/reset` | Clears a table's active session (e.g. after walk-out or manual cleanup) |
| `GET` | `/tables/:tableId/session` | Returns the active session details for a table |

### Menu — Categories, Items, Modifiers, Import
| Method | Path | Description |
|---|---|---|
| `GET` | `/menu` | Returns the full menu (categories + items) in one combined response |
| `POST` | `/menu/import/parse` | Sends a photo or pasted text of a menu to GPT-4o-mini and returns extracted, structured items for review |
| `POST` | `/menu/import/save` | Persists a reviewed/edited AI-imported menu in bulk |
| `GET` / `POST` | `/menu/categories` | Lists or creates menu categories |
| `PUT` / `PATCH` / `DELETE` | `/menu/categories/:categoryId` | Updates or deletes a category |
| `GET` / `POST` | `/menu/items` | Lists or creates menu items |
| `PUT` | `/menu/items/:itemId` | Replaces a menu item's full record |
| `PATCH` | `/menu/items/:itemId` | Partially updates a menu item (e.g. toggling availability or bestseller status) |
| `DELETE` | `/menu/items/:itemId` | Removes a menu item |
| `GET` / `POST` | `/menu/items/:itemId/modifiers` | Lists or creates add-ons/modifiers for a menu item |
| `PATCH` / `DELETE` | `/menu/modifiers/:modifierId` | Updates or deletes a modifier |

### Staff
| Method | Path | Description |
|---|---|---|
| `GET` / `POST` | `/staff` | Lists staff or creates a new staff member (triggers an email invite) |
| `PUT` / `PATCH` | `/staff/:staffId` | Updates a staff member's details or role |
| `DELETE` | `/staff/:staffId` | Removes a staff member |
| `PATCH` | `/staff/:staffId/toggle-active` | Activates or deactivates a staff account |

### Orders & Reports
| Method | Path | Description |
|---|---|---|
| `GET` | `/orders` | Lists orders with filtering, for the admin order history view |
| `GET` | `/orders/:orderId` | Returns a single order's full detail |
| `GET` | `/reports/gst` | Returns a GST breakdown report (CGST/SGST/total) for a date range |
| `GET` | `/reports/daily` (alias `/reports/daily-sales`) | Returns daily sales summaries for a date range |

### Offers — Discounts & Announcements
| Method | Path | Description |
|---|---|---|
| `GET` / `POST` | `/discounts` | Lists or creates discounts (`percentage`, `flat`, or `bxgy` — buy-X-get-Y), with optional schedules and target scoping |
| `PATCH` | `/discounts/:id` | Updates a discount |
| `PATCH` | `/discounts/:id/toggle` | Activates or deactivates a discount |
| `DELETE` | `/discounts/:id` | Removes a discount |
| `GET` | `/discounts/analytics` | Returns usage/impact analytics for discounts |
| `GET` / `POST` | `/announcements` | Lists or creates scrolling announcement banners (with emoji, color, and scheduling) |
| `PATCH` | `/announcements/:id` / `/announcements/:id/toggle` | Updates or toggles an announcement |
| `DELETE` | `/announcements/:id` | Removes an announcement |

### Media
| Method | Path | Description |
|---|---|---|
| `POST` | `/upload-image` | Uploads an image (e.g. menu item photo) to Cloudinary |
| `POST` | `/upload-logo` | Uploads and sets the restaurant's logo |

---

## Ratings — `/api/ratings`

| Method | Path | Description |
|---|---|---|
| `POST` | `/` | Submits one or more post-meal dish ratings for a session; feeds the automatic bestseller computation |

---

## Superadmin — `/api/superadmin`

The platform-operator console — used to provision and manage tenant restaurants. Authenticated separately from staff (a secret-header scheme, not the staff JWT/RBAC system), and not linked from any public navigation.

| Method | Path | Description |
|---|---|---|
| `GET` | `/ping` | Validates operator credentials (used by the superadmin login screen) |
| `GET` | `/check-slug` | Checks whether a restaurant slug is available, during onboarding |
| `POST` | `/test-email` | Sends a test email to verify SMTP/email configuration |
| `POST` | `/provision` | Creates a new tenant restaurant (name, slug, initial owner account, settings) |
| `GET` | `/clients` | Lists all tenant restaurants with their status and billing summary |
| `PATCH` | `/clients/:restaurantId` | Updates a tenant's settings or billing configuration |
| `POST` | `/clients/:restaurantId/reset-password` | Resets a tenant owner's password (operator-assisted recovery) |
| `DELETE` | `/clients/:restaurantId` | Deactivates a tenant restaurant |
| `PATCH` | `/clients/:restaurantId/reactivate` | Reactivates a previously deactivated tenant |
| `DELETE` | `/clients/:restaurantId/hard-delete` | Permanently removes a tenant and its data |
| `GET` | `/commission` | Lists commission-billing records across all tenants |
| `POST` | `/commission/:id/mark-paid` / `/unmark-paid` | Marks (or unmarks) a commission record as paid |
| `DELETE` | `/commission/:id` | Removes a commission record |
| `POST` | `/provision-token` | Generates a one-time token handing off menu setup to a restaurant owner |
| `GET` | `/backup/download` | Downloads a database backup |
| `GET` | `/backup/last` | Returns the timestamp of the most recent backup |
