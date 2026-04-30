# Brief

- Software: internal operations desktop tool
- Platform: Windows desktop
- Primary users: back-office operations staff
- Current goal: understand structure before rebuild planning

# Evidence

- Screenshots: 8
- Recordings: 1 create-order flow clip
- Docs or notes: forbidden actions list only
- Direct exploration: not required for first pass

# Surface Map

- Main surfaces: dashboard, search results, order detail, edit form, settings
- Persistent regions: left navigation, top search, status footer
- Contextual regions: right-side detail panel, edit modal, confirmation dialog

# Navigation and IA

- Primary entry points: dashboard and global search
- Global navigation: operations categories in the left rail
- Local navigation: tabs inside order detail
- Drill-down paths: search result -> order detail -> edit or related records

# Object Model

- Core nouns: order, customer, queue, assignee, sync state
- Relationships: orders belong to customers and move through queue-based states
- Important states: draft, pending sync, synced, exception

# Core Workflows

1. Find an order and inspect its current state.
2. Edit order details and review validation.
3. Resolve exceptions before syncing downstream.

# Action and Risk Map

- Safe actions: browse navigation, filter, open detail views, switch tabs
- Reversible actions: draft edits before save
- Destructive or sensitive actions: save, delete, submit, sync
- Role or permission dependencies: settings and sync actions likely require elevated permissions

# Unknowns and Assumptions

- Confirmed: queue-based navigation and order-centric detail pages
- Inferred: customer is a parent object rather than only a lookup field
- Still unclear: exception resolution ownership and cross-team permission rules

# Next Observation Plan

1. Request one screenshot of the exception-resolution view.
2. Confirm whether customer has its own detail page and lifecycle.
3. Validate save-versus-submit behavior with the user before direct exploration.

# Refactor or Rebuild Readiness

- Ready now: initial IA map, object candidates, workflow skeleton
- Needs confirmation first: permissions, state transitions, and downstream sync side effects
