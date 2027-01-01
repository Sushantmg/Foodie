# Changelog

All notable changes to FoodiePOS are documented here.

## [Unreleased]

### Fixed
- **Render-time clock reads** - Order, table, and KDS timers no longer call `Date.now()` during render, and no longer set state synchronously inside effects (removes unstable values and cascading renders); live clock, dashboard, reports, and staff schedule now snapshot the current date instead of constructing `Date` during render (clears all remaining oxlint purity warnings)
- **POS table guard** - The occupied-table effect now declares all dependencies, removing a stale-closure risk during checkout setup
- **KDS auto-refresh** - The Auto-Refresh toggle now actually controls the average-wait refresh instead of being cosmetic
- **Backup restore** - Restoring an invalid or future-schema backup now shows an error instead of silently doing nothing; imports are validated before any data is written

### Changed
- **Single version source** - `package.json` is now the only place the version is defined; the sidebar, login screen, and README badge all follow it
- **Storage schema** - Persisted backups carry a `__schema` version and are rejected if they come from a newer app version
- **Context split** - `useApp` moved to its own module so hot reload works correctly for `AppContext.jsx`

## [2.12.0] - 2026-09-10

### Added
- **Refund Orders** - Completed orders can now be refunded with a required reason; refunds are tracked with timestamp and staff audit trail
- **Void Orders** - Active orders can be voided with a reason, returning items to inventory and freeing the table automatically
- **Refund & Void Overview** - Orders page shows a combined Refunded & Voided section with reason, staff, and time for each closed order, plus new filters and stats
- **Loyalty Reversal** - Refunding/voiding a member order reverses the loyalty points, total spent, and visit count for the customer
- **Reporting** - Dashboard (Refunds card) and Reports (exclude refunded/voided from revenue and add Total Refunds metric) now reflect post-sale adjustments

## [2.11.0] - 2026-09-10

### Added
- **Expense Tracking** - New Expenses page to log operational costs (ingredients, utilities, rent, wages, marketing, etc.) with category filters, search, and daily/weekly/monthly/all-time summaries
- **Net Profit** - Dashboard and Reports now show Net Profit (gross profit minus expenses) and Operating Expenses alongside revenue
- **Expense Helpers** - `addExpense` / `deleteExpense` context actions with localStorage persistence and expiry of seed data

## [2.10.0] - 2026-09-10

### Added
- **Manual Table Management** - Occupy/Release tables directly from the Tables page (grid and list views), for walk-ins and table holds
- **Data Backup & Restore** - Export all data (orders, menu, customers, staff, settings, tables) to a JSON file and import it back from Settings
- **Storage Export Helpers** - `storage.exportAll()` / `storage.importAll()` utilities backing the new backup feature

## [2.9.0] - 2026-09-09

### Security
- **Hashed Passwords** - Login credentials are now salted SHA-256 hashed via Web Crypto; plaintext passwords are no longer stored (legacy plaintext accounts are auto-migrated on first login)
- **Brute-Force Lockout** - After 5 failed login attempts the account is locked for 30 minutes with a countdown message
- **Session Idle Timeout** - Users are automatically logged out after 30 minutes of inactivity
- **Safe Receipt Printing** - Receipts print in an isolated iframe instead of rewriting the live document body (removes an HTML-injection vector and page reload)

## [2.8.0] - 2026-09-09

### Added
- **Configurable Currency** - Currency symbol setting is now applied everywhere (POS, receipts, dashboard, reports, inventory, customers, chatbot)
- **Service Charge** - Optional % service charge now applied to dine-in orders, shown in cart summary and receipts
- **Configurable Daily Revenue Target** - Dashboard revenue-progress bar now uses the target set in Settings instead of a hardcoded $1000
- **Duplicate Menu Item** - One-click "Copy" on Menu Management to clone an item for quick variations

## [2.7.0] - 2026-08-22

> Previously published as `3.0.0`; renumbered to keep the changelog in release order.

### Added
- **Staff Schedule View** - Weekly shift scheduling with Morning/Afternoon/Off toggles
- **On Duty Today Tab** - See who is working today at a glance
- **Order Timer** - Live elapsed time on active orders (pulses red after 15min)
- **Receipt Preview** - Full printable receipt modal for any order
- **Quick Reorder** - Repeat completed orders with one click
- **Order Notes** - Attach special instructions to orders
- **Keyboard Shortcuts** - F1/F2/F3/F4 navigation, Ctrl+Enter checkout
- **Table Status Mini-View** - 20-table grid in POS sidebar
- **Custom Restock** - Type any quantity for inventory restock
- **Bulk Restock** - One-click restock all low stock items
- **Data Reset** - Settings page data management with confirmation
- **Staff Search** - Filter team members by name
- **Confirmation Dialogs** - Confirm before deleting staff
- **Sidebar Shortcuts** - Keyboard shortcut hints in navigation
- **Enterprise Architecture Blueprint** - Complete technical specification document

## [2.0.0] - 2026-08-21

### Added
- Complete POS terminal with 24 menu items
- 3-role authentication (Admin, Manager, Staff)
- Order lifecycle (Preparing -> Ready -> Completed)
- Table management (20 tables with status tracking)
- Dashboard with hourly sales chart, popular items, category breakdown
- Reports with CSV export and payment breakdown
- Menu CRUD with emoji picker and stock tracking
- Inventory management with low stock alerts
- Staff management with role assignment
- Customer loyalty system (Bronze/Silver/Gold/Platinum tiers)
- AI chatbot with 10+ topic handlers
- Settings page with tax, hours, receipt config
- Dark mode toggle
- Toast notification system
- Responsive design

## [1.0.0] - 2026-08-20

### Added
- Initial project setup with React + Vite
- Basic POS functionality
- Menu display and cart
