# Enterprise Admin Panel - Complete Implementation Prompt for React.js

## Project Overview
Generate a complete, production-ready, enterprise-grade admin panel for a cloud provider platform (similar to DigitalOcean, AWS, or Hetzner admin interface). This admin panel must be sophisticated, modern, and fully integrated with the backend API system at `api.serveratech.cloud`. This is a critical system that requires meticulous attention to detail, exceptional UX/UI, real-time monitoring capabilities, and comprehensive management features.

## Critical Requirements
- **Tech Stack**: React.js 18+ with TypeScript
- **Deployment**: Vercel (optimized for serverless deployment)
- **Domain**: admin.serveratech.cloud
- **Backend API**: api.serveratech.cloud/v1
- **Code Quality**: Production-ready, fully typed, with comprehensive error handling
- **Security**: Enterprise-grade security with role-based access control
- **Performance**: Optimized for speed, lazy loading, code splitting
- **Responsive**: Mobile-first design, works on all devices
- **Real-time**: WebSocket integration for live updates
- **Accessibility**: WCAG 2.1 AA compliant

---

## Complete Project Structure

```
admin.serveratech.cloud/
│
├── package.json
├── tsconfig.json
├── .env.local.example
├── .gitignore
├── .eslintrc.json
├── .prettierrc
├── next.config.js (if using Next.js) or vite.config.ts (if using Vite)
├── vercel.json (Vercel deployment configuration)
├── README.md
├── tailwind.config.js
├── postcss.config.js
│
├── public/
│   ├── favicon.ico
│   ├── logo.svg
│   ├── images/
│   │   ├── placeholder-vm.png
│   │   ├── empty-state.svg
│   │   └── error-illustration.svg
│   └── fonts/
│       └── (custom fonts if needed)
│
└── src/
    ├── index.tsx (or main.tsx)
    ├── App.tsx
    ├── vite-env.d.ts (if using Vite)
    │
    ├── config/
    │   ├── constants.ts                    # App constants
    │   ├── environment.ts                  # Environment variables
    │   ├── api.config.ts                   # API configuration
    │   ├── routes.config.ts                # Route definitions
    │   └── permissions.config.ts           # Permission mappings
    │
    ├── types/
    │   ├── index.ts                        # Export all types
    │   ├── api.types.ts                    # API response/request types
    │   ├── user.types.ts                   # User related types
    │   ├── instance.types.ts               # Instance/VM types
    │   ├── billing.types.ts                # Billing types
    │   ├── organization.types.ts           # Organization types
    │   ├── node.types.ts                   # Node types
    │   ├── monitoring.types.ts             # Monitoring types
    │   └── common.types.ts                 # Common/shared types
    │
    ├── services/
    │   ├── api/
    │   │   ├── client.ts                   # Axios instance with interceptors
    │   │   ├── auth.service.ts             # Authentication API calls
    │   │   ├── user.service.ts             # User management API
    │   │   ├── organization.service.ts     # Organization API
    │   │   ├── instance.service.ts         # VM/Instance API
    │   │   ├── billing.service.ts          # Billing API
    │   │   ├── node.service.ts             # Node management API
    │   │   ├── monitoring.service.ts       # Monitoring API
    │   │   ├── network.service.ts          # Network API
    │   │   ├── storage.service.ts          # Storage API
    │   │   ├── backup.service.ts           # Backup API
    │   │   ├── audit.service.ts            # Audit log API
    │   │   ├── support.service.ts          # Support ticket API
    │   │   ├── settings.service.ts         # Settings API
    │   │   └── analytics.service.ts        # Analytics API
    │   │
    │   ├── websocket/
    │   │   ├── socket.service.ts           # WebSocket connection manager
    │   │   ├── events.ts                   # WebSocket event handlers
    │   │   └── types.ts                    # WebSocket types
    │   │
    │   └── utils/
    │       ├── storage.service.ts          # LocalStorage/SessionStorage wrapper
    │       ├── notification.service.ts     # Toast notifications
    │       └── error.service.ts            # Error handling service
    │
    ├── store/
    │   ├── index.ts                        # Store configuration
    │   ├── hooks.ts                        # Typed Redux hooks
    │   │
    │   ├── slices/
    │   │   ├── auth.slice.ts               # Authentication state
    │   │   ├── user.slice.ts               # User state
    │   │   ├── organization.slice.ts       # Organization state
    │   │   ├── instance.slice.ts           # Instance state
    │   │   ├── billing.slice.ts            # Billing state
    │   │   ├── node.slice.ts               # Node state
    │   │   ├── monitoring.slice.ts         # Monitoring state
    │   │   ├── notification.slice.ts       # Notification state
    │   │   ├── ui.slice.ts                 # UI state (sidebar, theme, etc)
    │   │   └── global.slice.ts             # Global app state
    │   │
    │   └── middleware/
    │       ├── api.middleware.ts           # API middleware
    │       └── error.middleware.ts         # Error handling middleware
    │
    ├── hooks/
    │   ├── useAuth.ts                      # Authentication hook
    │   ├── usePermissions.ts               # Permission checking hook
    │   ├── useApi.ts                       # Generic API hook
    │   ├── useWebSocket.ts                 # WebSocket hook
    │   ├── useDebounce.ts                  # Debounce hook
    │   ├── useLocalStorage.ts              # LocalStorage hook
    │   ├── usePagination.ts                # Pagination hook
    │   ├── useTable.ts                     # Table management hook
    │   ├── useModal.ts                     # Modal management hook
    │   ├── useForm.ts                      # Form management hook
    │   ├── useChartData.ts                 # Chart data processing hook
    │   └── useRealtime.ts                  # Real-time updates hook
    │
    ├── components/
    │   │
    │   ├── layout/
    │   │   ├── MainLayout/
    │   │   │   ├── MainLayout.tsx
    │   │   │   ├── MainLayout.module.css
    │   │   │   └── index.ts
    │   │   ├── Sidebar/
    │   │   │   ├── Sidebar.tsx             # Main sidebar with navigation
    │   │   │   ├── SidebarItem.tsx         # Individual sidebar item
    │   │   │   ├── SidebarGroup.tsx        # Grouped sidebar items
    │   │   │   ├── Sidebar.module.css
    │   │   │   └── index.ts
    │   │   ├── Header/
    │   │   │   ├── Header.tsx              # Top header bar
    │   │   │   ├── UserMenu.tsx            # User dropdown menu
    │   │   │   ├── NotificationBell.tsx    # Notification icon with dropdown
    │   │   │   ├── SearchBar.tsx           # Global search
    │   │   │   ├── Header.module.css
    │   │   │   └── index.ts
    │   │   ├── Breadcrumb/
    │   │   │   ├── Breadcrumb.tsx
    │   │   │   ├── Breadcrumb.module.css
    │   │   │   └── index.ts
    │   │   └── Footer/
    │   │       ├── Footer.tsx
    │   │       ├── Footer.module.css
    │   │       └── index.ts
    │   │
    │   ├── common/
    │   │   ├── Button/
    │   │   │   ├── Button.tsx              # Reusable button component
    │   │   │   ├── Button.module.css
    │   │   │   ├── IconButton.tsx
    │   │   │   └── index.ts
    │   │   ├── Input/
    │   │   │   ├── Input.tsx
    │   │   │   ├── TextArea.tsx
    │   │   │   ├── Select.tsx
    │   │   │   ├── Checkbox.tsx
    │   │   │   ├── Radio.tsx
    │   │   │   ├── Switch.tsx
    │   │   │   ├── DatePicker.tsx
    │   │   │   ├── TimePicker.tsx
    │   │   │   ├── Input.module.css
    │   │   │   └── index.ts
    │   │   ├── Card/
    │   │   │   ├── Card.tsx
    │   │   │   ├── CardHeader.tsx
    │   │   │   ├── CardBody.tsx
    │   │   │   ├── CardFooter.tsx
    │   │   │   ├── Card.module.css
    │   │   │   └── index.ts
    │   │   ├── Table/
    │   │   │   ├── Table.tsx               # Advanced data table
    │   │   │   ├── TableHeader.tsx
    │   │   │   ├── TableBody.tsx
    │   │   │   ├── TableRow.tsx
    │   │   │   ├── TableCell.tsx
    │   │   │   ├── TablePagination.tsx
    │   │   │   ├── TableSearch.tsx
    │   │   │   ├── TableFilter.tsx
    │   │   │   ├── Table.module.css
    │   │   │   └── index.ts
    │   │   ├── Modal/
    │   │   │   ├── Modal.tsx
    │   │   │   ├── ConfirmModal.tsx
    │   │   │   ├── Modal.module.css
    │   │   │   └── index.ts
    │   │   ├── Dropdown/
    │   │   │   ├── Dropdown.tsx
    │   │   │   ├── DropdownMenu.tsx
    │   │   │   ├── DropdownItem.tsx
    │   │   │   ├── Dropdown.module.css
    │   │   │   └── index.ts
    │   │   ├── Badge/
    │   │   │   ├── Badge.tsx
    │   │   │   ├── StatusBadge.tsx
    │   │   │   ├── Badge.module.css
    │   │   │   └── index.ts
    │   │   ├── Alert/
    │   │   │   ├── Alert.tsx
    │   │   │   ├── Alert.module.css
    │   │   │   └── index.ts
    │   │   ├── Toast/
    │   │   │   ├── Toast.tsx
    │   │   │   ├── ToastContainer.tsx
    │   │   │   ├── Toast.module.css
    │   │   │   └── index.ts
    │   │   ├── Loading/
    │   │   │   ├── Spinner.tsx
    │   │   │   ├── Skeleton.tsx
    │   │   │   ├── LoadingOverlay.tsx
    │   │   │   ├── Loading.module.css
    │   │   │   └── index.ts
    │   │   ├── Tabs/
    │   │   │   ├── Tabs.tsx
    │   │   │   ├── TabList.tsx
    │   │   │   ├── Tab.tsx
    │   │   │   ├── TabPanel.tsx
    │   │   │   ├── Tabs.module.css
    │   │   │   └── index.ts
    │   │   ├── Tooltip/
    │   │   │   ├── Tooltip.tsx
    │   │   │   ├── Tooltip.module.css
    │   │   │   └── index.ts
    │   │   ├── Pagination/
    │   │   │   ├── Pagination.tsx
    │   │   │   ├── Pagination.module.css
    │   │   │   └── index.ts
    │   │   ├── EmptyState/
    │   │   │   ├── EmptyState.tsx
    │   │   │   ├── EmptyState.module.css
    │   │   │   └── index.ts
    │   │   ├── ErrorBoundary/
    │   │   │   ├── ErrorBoundary.tsx
    │   │   │   ├── ErrorFallback.tsx
    │   │   │   └── index.ts
    │   │   └── ProtectedRoute/
    │   │       ├── ProtectedRoute.tsx
    │   │       └── index.ts
    │   │
    │   ├── charts/
    │   │   ├── LineChart/
    │   │   │   ├── LineChart.tsx           # Line chart component
    │   │   │   └── index.ts
    │   │   ├── BarChart/
    │   │   │   ├── BarChart.tsx
    │   │   │   └── index.ts
    │   │   ├── PieChart/
    │   │   │   ├── PieChart.tsx
    │   │   │   └── index.ts
    │   │   ├── AreaChart/
    │   │   │   ├── AreaChart.tsx
    │   │   │   └── index.ts
    │   │   ├── DonutChart/
    │   │   │   ├── DonutChart.tsx
    │   │   │   └── index.ts
    │   │   ├── SparklineChart/
    │   │   │   ├── SparklineChart.tsx
    │   │   │   └── index.ts
    │   │   └── HeatmapChart/
    │   │       ├── HeatmapChart.tsx
    │   │       └── index.ts
    │   │
    │   ├── widgets/
    │   │   ├── StatCard/
    │   │   │   ├── StatCard.tsx            # Statistics card widget
    │   │   │   ├── StatCard.module.css
    │   │   │   └── index.ts
    │   │   ├── RevenueCard/
    │   │   │   ├── RevenueCard.tsx
    │   │   │   └── index.ts
    │   │   ├── UsageCard/
    │   │   │   ├── UsageCard.tsx
    │   │   │   └── index.ts
    │   │   ├── ActivityFeed/
    │   │   │   ├── ActivityFeed.tsx
    │   │   │   ├── ActivityItem.tsx
    │   │   │   └── index.ts
    │   │   ├── RecentUsers/
    │   │   │   ├── RecentUsers.tsx
    │   │   │   └── index.ts
    │   │   ├── SystemHealth/
    │   │   │   ├── SystemHealth.tsx
    │   │   │   └── index.ts
    │   │   ├── QuickActions/
    │   │   │   ├── QuickActions.tsx
    │   │   │   └── index.ts
    │   │   └── TopProducts/
    │   │       ├── TopProducts.tsx
    │   │       └── index.ts
    │   │
    │   ├── forms/
    │   │   ├── CreateInstanceForm/
    │   │   │   ├── CreateInstanceForm.tsx
    │   │   │   ├── StepOne.tsx             # Multi-step form
    │   │   │   ├── StepTwo.tsx
    │   │   │   ├── StepThree.tsx
    │   │   │   └── index.ts
    │   │   ├── CreateUserForm/
    │   │   │   ├── CreateUserForm.tsx
    │   │   │   └── index.ts
    │   │   ├── CreateOrganizationForm/
    │   │   │   ├── CreateOrganizationForm.tsx
    │   │   │   └── index.ts
    │   │   ├── BillingForm/
    │   │   │   ├── BillingForm.tsx
    │   │   │   └── index.ts
    │   │   ├── NodeConfigForm/
    │   │   │   ├── NodeConfigForm.tsx
    │   │   │   └── index.ts
    │   │   └── SettingsForm/
    │   │       ├── SettingsForm.tsx
    │   │       └── index.ts
    │   │
    │   └── features/
    │       ├── instances/
    │       │   ├── InstanceList/
    │       │   │   ├── InstanceList.tsx
    │       │   │   ├── InstanceCard.tsx
    │       │   │   ├── InstanceTable.tsx
    │       │   │   └── index.ts
    │       │   ├── InstanceDetail/
    │       │   │   ├── InstanceDetail.tsx
    │       │   │   ├── InstanceInfo.tsx
    │       │   │   ├── InstanceMetrics.tsx
    │       │   │   ├── InstanceConsole.tsx
    │       │   │   └── index.ts
    │       │   ├── InstanceActions/
    │       │   │   ├── InstanceActions.tsx
    │       │   │   ├── StartButton.tsx
    │       │   │   ├── StopButton.tsx
    │       │   │   ├── RebootButton.tsx
    │       │   │   └── index.ts
    │       │   └── InstanceMetricsChart/
    │       │       ├── InstanceMetricsChart.tsx
    │       │       └── index.ts
    │       │
    │       ├── users/
    │       │   ├── UserList/
    │       │   │   ├── UserList.tsx
    │       │   │   ├── UserTable.tsx
    │       │   │   └── index.ts
    │       │   ├── UserDetail/
    │       │   │   ├── UserDetail.tsx
    │       │   │   ├── UserInfo.tsx
    │       │   │   ├── UserActivity.tsx
    │       │   │   └── index.ts
    │       │   └── UserRoleManager/
    │       │       ├── UserRoleManager.tsx
    │       │       └── index.ts
    │       │
    │       ├── billing/
    │       │   ├── InvoiceList/
    │       │   │   ├── InvoiceList.tsx
    │       │   │   └── index.ts
    │       │   ├── InvoiceDetail/
    │       │   │   ├── InvoiceDetail.tsx
    │       │   │   └── index.ts
    │       │   ├── PaymentHistory/
    │       │   │   ├── PaymentHistory.tsx
    │       │   │   └── index.ts
    │       │   └── RevenueChart/
    │       │       ├── RevenueChart.tsx
    │       │       └── index.ts
    │       │
    │       ├── nodes/
    │       │   ├── NodeList/
    │       │   │   ├── NodeList.tsx
    │       │   │   ├── NodeCard.tsx
    │       │   │   └── index.ts
    │       │   ├── NodeDetail/
    │       │   │   ├── NodeDetail.tsx
    │       │   │   ├── NodeMetrics.tsx
    │       │   │   └── index.ts
    │       │   └── NodeHealthStatus/
    │       │       ├── NodeHealthStatus.tsx
    │       │       └── index.ts
    │       │
    │       ├── monitoring/
    │       │   ├── MonitoringDashboard/
    │       │   │   ├── MonitoringDashboard.tsx
    │       │   │   └── index.ts
    │       │   ├── MetricsChart/
    │       │   │   ├── MetricsChart.tsx
    │       │   │   └── index.ts
    │       │   ├── AlertList/
    │       │   │   ├── AlertList.tsx
    │       │   │   └── index.ts
    │       │   └── LogViewer/
    │       │       ├── LogViewer.tsx
    │       │       └── index.ts
    │       │
    │       ├── support/
    │       │   ├── TicketList/
    │       │   │   ├── TicketList.tsx
    │       │   │   └── index.ts
    │       │   ├── TicketDetail/
    │       │   │   ├── TicketDetail.tsx
    │       │   │   ├── TicketChat.tsx
    │       │   │   └── index.ts
    │       │   └── TicketStats/
    │       │       ├── TicketStats.tsx
    │       │       └── index.ts
    │       │
    │       └── audit/
    │           ├── AuditLogList/
    │           │   ├── AuditLogList.tsx
    │           │   └── index.ts
    │           └── AuditLogFilter/
    │               ├── AuditLogFilter.tsx
    │               └── index.ts
    │
    ├── pages/
    │   │
    │   ├── auth/
    │   │   ├── LoginPage/
    │   │   │   ├── LoginPage.tsx
    │   │   │   ├── LoginPage.module.css
    │   │   │   └── index.ts
    │   │   ├── TwoFactorPage/
    │   │   │   ├── TwoFactorPage.tsx
    │   │   │   └── index.ts
    │   │   └── ForgotPasswordPage/
    │   │       ├── ForgotPasswordPage.tsx
    │   │       └── index.ts
    │   │
    │   ├── dashboard/
    │   │   ├── DashboardPage/
    │   │   │   ├── DashboardPage.tsx       # Main admin dashboard
    │   │   │   ├── DashboardPage.module.css
    │   │   │   └── index.ts
    │   │   └── AnalyticsPage/
    │   │       ├── AnalyticsPage.tsx
    │   │       └── index.ts
    │   │
    │   ├── instances/
    │   │   ├── InstancesPage/
    │   │   │   ├── InstancesPage.tsx       # List all instances
    │   │   │   └── index.ts
    │   │   ├── InstanceDetailPage/
    │   │   │   ├── InstanceDetailPage.tsx  # Instance detail view
    │   │   │   └── index.ts
    │   │   └── CreateInstancePage/
    │   │       ├── CreateInstancePage.tsx
    │   │       └── index.ts
    │   │
    │   ├── users/
    │   │   ├── UsersPage/
    │   │   │   ├── UsersPage.tsx           # List all users
    │   │   │   └── index.ts
    │   │   ├── UserDetailPage/
    │   │   │   ├── UserDetailPage.tsx      # User detail view
    │   │   │   └── index.ts
    │   │   ├── CreateUserPage/
    │   │   │   ├── CreateUserPage.tsx
    │   │   │   └── index.ts
    │   │   └── RolesPage/
    │   │       ├── RolesPage.tsx           # Manage roles & permissions
    │   │       └── index.ts
    │   │
    │   ├── organizations/
    │   │   ├── OrganizationsPage/
    │   │   │   ├── OrganizationsPage.tsx
    │   │   │   └── index.ts
    │   │   ├── OrganizationDetailPage/
    │   │   │   ├── OrganizationDetailPage.tsx
    │   │   │   └── index.ts
    │   │   └── CreateOrganizationPage/
    │   │       ├── CreateOrganizationPage.tsx
    │   │       └── index.ts
    │   │
    │   ├── billing/
    │   │   ├── BillingOverviewPage/
    │   │   │   ├── BillingOverviewPage.tsx
    │   │   │   └── index.ts
    │   │   ├── InvoicesPage/
    │   │   │   ├── InvoicesPage.tsx
    │   │   │   └── index.ts
    │   │   ├── InvoiceDetailPage/
    │   │   │   ├── InvoiceDetailPage.tsx
    │   │   │   └── index.ts
    │   │   ├── PaymentsPage/
    │   │   │   ├── PaymentsPage.tsx
    │   │   │   └── index.ts
    │   │   ├── PricingPage/
    │   │   │   ├── PricingPage.tsx         # Manage pricing tiers
    │   │   │   └── index.ts
    │   │   └── RevenueReportPage/
    │   │       ├── RevenueReportPage.tsx
    │   │       └── index.ts
    │   │
    │   ├── infrastructure/
    │   │   ├── NodesPage/
    │   │   │   ├── NodesPage.tsx           # Manage physical nodes
    │   │   │   └── index.ts
    │   │   ├── NodeDetailPage/
    │   │   │   ├── NodeDetailPage.tsx
    │   │   │   └── index.ts
    │   │   ├── RegionsPage/
    │   │   │   ├── RegionsPage.tsx         # Manage regions/datacenters
    │   │   │   └── index.ts
    │   │   ├── NetworkPage/
    │   │   │   ├── NetworkPage.tsx         # Network management
    │   │   │   └── index.ts
    │   │   └── StoragePage/
    │   │       ├── StoragePage.tsx         # Storage management
    │   │       └── index.ts
    │   │
    │   ├── monitoring/
    │   │   ├── MonitoringPage/
    │   │   │   ├── MonitoringPage.tsx      # System monitoring dashboard
    │   │   │   └── index.ts
    │   │   ├── MetricsPage/
    │   │   │   ├── MetricsPage.tsx
    │   │   │   └── index.ts
    │   │   ├── AlertsPage/
    │   │   │   ├── AlertsPage.tsx
    │   │   │   └── index.ts
    │   │   ├── LogsPage/
    │   │   │   ├── LogsPage.tsx            # System logs viewer
    │   │   │   └── index.ts
    │   │   └── UptimePage/
    │   │       ├── UptimePage.tsx
    │   │       └── index.ts
    │   │
    │   ├── products/
    │   │   ├── ProductsPage/
    │   │   │   ├── ProductsPage.tsx        # Product catalog management
    │   │   │   └── index.ts
    │   │   ├── CreateProductPage/
    │   │   │   ├── CreateProductPage.tsx
    │   │   │   └── index.ts
    │   │   └── ProductDetailPage/
    │   │       ├── ProductDetailPage.tsx
    │   │       └── index.ts
    │   │
    │   ├── support/
    │   │   ├── TicketsPage/
    │   │   │   ├── TicketsPage.tsx         # Support tickets
    │   │   │   └── index.ts
    │   │   ├── TicketDetailPage/
    │   │   │   ├── TicketDetailPage.tsx
    │   │   │   └── index.ts
    │   │   └── KnowledgeBasePage/
    │   │       ├── KnowledgeBasePage.tsx
    │   │       └── index.ts
    │   │
    │   ├── reports/
    │   │   ├── ReportsPage/
    │   │   │   ├── ReportsPage.tsx         # Various reports
    │   │   │   └── index.ts
    │   │   ├── UsageReportPage/
    │   │   │   ├── UsageReportPage.tsx
    │   │   │   └── index.ts
    │   │   └── CustomReportPage/
    │   │       ├── CustomReportPage.tsx
    │   │       └── index.ts
    │   │
    │   ├── security/
    │   │   ├── AuditLogsPage/
    │   │   │   ├── AuditLogsPage.tsx       # Audit logs
    │   │   │   └── index.ts
    │   │   ├── SecurityPage/
    │   │   │   ├── SecurityPage.tsx        # Security settings
    │   │   │   └── index.ts
    │   │   └── CompliancePage/
    │   │       ├── CompliancePage.tsx      # Compliance reports
    │   │       └── index.ts
    │   │
    │   └── settings/
    │       ├── SettingsPage/
    │       │   ├── SettingsPage.tsx        # General settings
    │       │   └── index.ts
    │       ├── EmailSettingsPage/
    │       │   ├── EmailSettingsPage.tsx
    │       │   └── index.ts
    │       ├── IntegrationSettingsPage/
    │       │   ├── IntegrationSettingsPage.tsx
    │       │   └── index.ts
    │       └── ApiSettingsPage/
    │           ├── ApiSettingsPage.tsx
    │           └── index.ts
    │
    ├── utils/
    │   ├── format.ts                       # Formatting utilities (date, currency, etc)
    │   ├── validation.ts                   # Form validation helpers
    │   ├── constants.ts                    # Constants
    │   ├── helpers.ts                      # Helper functions
    │   ├── permissions.ts                  # Permission checking utilities
    │   ├── api-helpers.ts                  # API helper functions
    │   └── export.ts                       # Export utilities (CSV, PDF)
    │
    ├── styles/
    │   ├── globals.css                     # Global styles
    │   ├── variables.css                   # CSS variables
    │   ├── themes/
    │   │   ├── light.css                   # Light theme
    │   │   └── dark.css                    # Dark theme
    │   └── animations.css                  # CSS animations
    │
    └── assets/
        ├── icons/                          # SVG icons
        └── illustrations/                  # Illustrations for empty states
```

---

## Detailed Implementation Requirements

### 1. Authentication & Authorization

#### 1.1 Login Flow
**Features:**
- Email/password login
- Two-factor authentication (TOTP)
- Remember me functionality
- Forgot password flow
- Auto-logout on token expiration
- Session management

**Implementation:**
```typescript
// src/services/api/auth.service.ts
import { apiClient } from './client';
import { LoginRequest, LoginResponse, User } from '@/types';

export const authService = {
  async login(credentials: LoginRequest): Promise<LoginResponse> {
    const response = await apiClient.post('/auth/login', credentials);
    if (response.data.access_token) {
      localStorage.setItem('access_token', response.data.access_token);
      localStorage.setItem('refresh_token', response.data.refresh_token);
    }
    return response.data;
  },

  async verify2FA(code: string): Promise<LoginResponse> {
    const response = await apiClient.post('/auth/verify-2fa', { code });
    return response.data;
  },

  async logout(): Promise<void> {
    await apiClient.post('/auth/logout');
    localStorage.removeItem('access_token');
    localStorage.removeItem('refresh_token');
  },

  async refreshToken(): Promise<string> {
    const refreshToken = localStorage.getItem('refresh_token');
    const response = await apiClient.post('/auth/refresh', { refreshToken });
    localStorage.setItem('access_token', response.data.access_token);
    return response.data.access_token;
  },

  async getCurrentUser(): Promise<User> {
    const response = await apiClient.get('/auth/me');
    return response.data.data;
  }
};
```

#### 1.2 Protected Routes
```typescript
// src/components/common/ProtectedRoute/ProtectedRoute.tsx
import React from 'react';
import { Navigate, Outlet } from 'react-router-dom';
import { useAuth } from '@/hooks/useAuth';
import { LoadingOverlay } from '@/components/common/Loading';

interface ProtectedRouteProps {
  requiredPermissions?: string[];
  requiredRole?: string;
}

export const ProtectedRoute: React.FC<ProtectedRouteProps> = ({
  requiredPermissions = [],
  requiredRole
}) => {
  const { isAuthenticated, isLoading, user, hasPermission, hasRole } = useAuth();

  if (isLoading) {
    return <LoadingOverlay />;
  }

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  // Check role
  if (requiredRole && !hasRole(requiredRole)) {
    return <Navigate to="/unauthorized" replace />;
  }

  // Check permissions
  if (requiredPermissions.length > 0 && !hasPermission(requiredPermissions)) {
    return <Navigate to="/unauthorized" replace />;
  }

  return <Outlet />;
};
```

---

### 2. Dashboard Page (Main Admin Dashboard)

#### 2.1 Dashboard Layout
**Features:**
- Real-time statistics cards (total users, instances, revenue, active tickets)
- Revenue chart (monthly, yearly)
- Recent activity feed
- System health status
- Quick actions panel
- Top products/services
- Server capacity overview
- Alerts and notifications

**Implementation:**
```typescript
// src/pages/dashboard/DashboardPage/DashboardPage.tsx
import React, { useEffect } from 'react';
import { useDispatch, useSelector } from 'react-redux';
import { StatCard } from '@/components/widgets/StatCard';
import { RevenueCard } from '@/components/widgets/RevenueCard';
import { ActivityFeed } from '@/components/widgets/ActivityFeed';
import { SystemHealth } from '@/components/widgets/SystemHealth';
import { QuickActions } from '@/components/widgets/QuickActions';
import { LineChart } from '@/components/charts/LineChart';
import { fetchDashboardStats } from '@/store/slices/dashboard.slice';
import { RootState } from '@/store';
import './DashboardPage.module.css';

export const DashboardPage: React.FC = () => {
  const dispatch = useDispatch();
  const { stats, loading } = useSelector((state: RootState) => state.dashboard);

  useEffect(() => {
    dispatch(fetchDashboardStats());
  }, [dispatch]);

  if (loading) return <LoadingOverlay />;

  return (
    <div className="dashboard-page">
      <div className="dashboard-header">
        <h1>Dashboard</h1>
        <p>Welcome back, {user.name}!</p>
      </div>

      {/* Statistics Cards */}
      <div className="stats-grid">
        <StatCard
          title="Total Users"
          value={stats.totalUsers}
          change={stats.usersGrowth}
          icon={<UsersIcon />}
          trend="up"
        />
        <StatCard
          title="Active Instances"
          value={stats.activeInstances}
          change={stats.instancesGrowth}
          icon={<ServerIcon />}
          trend="up"
        />
        <StatCard
          title="Monthly Revenue"
          value={`$${stats.monthlyRevenue.toLocaleString()}`}
          change={stats.revenueGrowth}
          icon={<DollarIcon />}
          trend="up"
        />
        <StatCard
          title="Open Tickets"
          value={stats.openTickets}
          change={stats.ticketsChange}
          icon={<TicketIcon />}
          trend="down"
        />
      </div>

      {/* Charts and Widgets */}
      <div className="dashboard-grid">
        <div className="dashboard-item revenue-chart">
          <RevenueCard data={stats.revenueData} />
        </div>

        <div className="dashboard-item system-health">
          <SystemHealth nodes={stats.nodes} />
        </div>

        <div className="dashboard-item activity-feed">
          <ActivityFeed activities={stats.recentActivities} />
        </div>

        <div className="dashboard-item quick-actions">
          <QuickActions />
        </div>
      </div>
    </div>
  );
};
```

---

### 3. Instance Management

#### 3.1 Instance List Page
**Features:**
- Data table with pagination, search, and filters
- Status badges (running, stopped, suspended)
- Bulk actions (start, stop, delete)
- Export to CSV
- Real-time status updates via WebSocket

**Implementation:**
```typescript
// src/pages/instances/InstancesPage/InstancesPage.tsx
import React, { useEffect, useState } from 'react';
import { useDispatch, useSelector } from 'react-redux';
import { Table } from '@/components/common/Table';
import { Button } from '@/components/common/Button';
import { StatusBadge } from '@/components/common/Badge';
import { InstanceActions } from '@/components/features/instances/InstanceActions';
import { fetchInstances, deleteInstance } from '@/store/slices/instance.slice';
import { useWebSocket } from '@/hooks/useWebSocket';
import { RootState } from '@/store';

export const InstancesPage: React.FC = () => {
  const dispatch = useDispatch();
  const { instances, loading, pagination } = useSelector((state: RootState) => state.instance);
  const [selectedInstances, setSelectedInstances] = useState<string[]>([]);
  
  // WebSocket for real-time updates
  useWebSocket('instances', (event) => {
    if (event.type === 'instance.status_changed') {
      dispatch(updateInstanceStatus(event.data));
    }
  });

  useEffect(() => {
    dispatch(fetchInstances({ page: 1, limit: 20 }));
  }, [dispatch]);

  const columns = [
    {
      key: 'name',
      header: 'Instance Name',
      sortable: true,
      render: (instance) => (
        <div className="instance-name">
          <ServerIcon />
          <span>{instance.name}</span>
        </div>
      )
    },
    {
      key: 'status',
      header: 'Status',
      sortable: true,
      render: (instance) => (
        <StatusBadge status={instance.status} />
      )
    },
    {
      key: 'ip_address',
      header: 'IP Address',
      render: (instance) => instance.ip_address
    },
    {
      key: 'flavor',
      header: 'Plan',
      render: (instance) => `${instance.flavor.vcpu} vCPU, ${instance.flavor.ram_mb / 1024}GB RAM`
    },
    {
      key: 'organization',
      header: 'Organization',
      render: (instance) => instance.organization.name
    },
    {
      key: 'created_at',
      header: 'Created',
      sortable: true,
      render: (instance) => formatDate(instance.created_at)
    },
    {
      key: 'actions',
      header: 'Actions',
      render: (instance) => (
        <InstanceActions
          instance={instance}
          onStart={() => handleStart(instance.id)}
          onStop={() => handleStop(instance.id)}
          onDelete={() => handleDelete(instance.id)}
        />
      )
    }
  ];

  const handleStart = (id: string) => {
    dispatch(startInstance(id));
  };

  const handleStop = (id: string) => {
    dispatch(stopInstance(id));
  };

  const handleDelete = (id: string) => {
    if (confirm('Are you sure you want to delete this instance?')) {
      dispatch(deleteInstance(id));
    }
  };

  return (
    <div className="instances-page">
      <div className="page-header">
        <h1>Instances</h1>
        <Button onClick={() => navigate('/instances/create')}>
          Create Instance
        </Button>
      </div>

      <Table
        data={instances}
        columns={columns}
        loading={loading}
        pagination={pagination}
        onPageChange={(page) => dispatch(fetchInstances({ page }))}
        searchable
        searchPlaceholder="Search instances..."
        onSearch={(query) => dispatch(searchInstances(query))}
        selectable
        selectedRows={selectedInstances}
        onSelectionChange={setSelectedInstances}
      />

      {selectedInstances.length > 0 && (
        <div className="bulk-actions">
          <Button onClick={handleBulkStart}>Start Selected</Button>
          <Button onClick={handleBulkStop}>Stop Selected</Button>
          <Button variant="danger" onClick={handleBulkDelete}>Delete Selected</Button>
        </div>
      )}
    </div>
  );
};
```

#### 3.2 Instance Detail Page
**Features:**
- Instance information (name, status, IP, flavor, etc.)
- Real-time metrics chart (CPU, RAM, Network, Disk I/O)
- Console access (VNC)
- Action buttons (start, stop, reboot, resize, snapshot)
- Activity log
- Billing information

---

### 4. User Management

#### 4.1 User List Page
**Features:**
- Searchable user table
- Filter by status, role, organization
- User actions (edit, suspend, delete)
- Export users to CSV
- Invite new users

#### 4.2 User Detail Page
**Features:**
- User profile information
- Activity history
- Assigned roles and permissions
- Organizations membership
- Resource usage
- Billing history

---

### 5. Billing Management

#### 5.1 Billing Overview
**Features:**
- Revenue statistics
- Revenue trend chart
- Top customers by revenue
- Payment success rate
- Pending payments
- Failed payment alerts

#### 5.2 Invoice Management
**Features:**
- Invoice list with filters
- Invoice detail view
- Download PDF invoice
- Send invoice via email
- Mark as paid/unpaid
- Create manual invoice

#### 5.3 Pricing Management
**Features:**
- Manage pricing tiers
- Create promotional discounts
- Volume discount configuration
- Currency exchange rates
- Tax rate configuration

---

### 6. Infrastructure Management

#### 6.1 Node Management
**Features:**
- Node list with capacity metrics
- Real-time health monitoring
- Node detail page with:
  - Resource utilization chart
  - Hosted instances
  - Network metrics
  - Maintenance mode toggle
- Add/remove nodes
- Node evacuation

#### 6.2 Region Management
**Features:**
- List all regions/datacenters
- Add new region
- Configure availability zones
- Set region capacity limits
- Region statistics

---

### 7. Monitoring & Analytics

#### 7.1 Monitoring Dashboard
**Features:**
- System-wide metrics overview
- CPU, RAM, Disk, Network usage charts
- Alert dashboard
- Service uptime monitoring
- Node health status
- Real-time event stream

#### 7.2 Log Viewer
**Features:**
- System logs with filtering
- Search logs by keyword
- Filter by log level (error, warn, info, debug)
- Export logs
- Real-time log streaming

---

### 8. Support Ticket Management

**Features:**
- Ticket list with status filters
- Create new ticket
- Ticket detail with chat interface
- Assign ticket to support team
- Ticket priority management
- SLA tracking
- Ticket statistics

---

### 9. Audit Logs

**Features:**
- Comprehensive audit trail
- Filter by user, action, resource, date range
- Export audit logs
- Compliance reports
- User activity timeline

---

### 10. Settings

#### 10.1 General Settings
- System name and logo
- Timezone configuration
- Default currency
- Language settings

#### 10.2 Email Settings
- SMTP configuration
- Email templates
- Test email functionality

#### 10.3 Integration Settings
- Payment gateway configuration (Stripe, PayPal)
- DNS provider settings
- Backup provider settings
- Webhook configuration

#### 10.4 API Settings
- API key management
- Rate limit configuration
- API documentation

---

## Technical Implementation Details

### 1. State Management (Redux Toolkit)

```typescript
// src/store/slices/instance.slice.ts
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';
import { instanceService } from '@/services/api/instance.service';
import { Instance, PaginationResponse } from '@/types';

interface InstanceState {
  instances: Instance[];
  currentInstance: Instance | null;
  loading: boolean;
  error: string | null;
  pagination: PaginationResponse;
}

const initialState: InstanceState = {
  instances: [],
  currentInstance: null,
  loading: false,
  error: null,
  pagination: {
    page: 1,
    limit: 20,
    total: 0,
    totalPages: 0
  }
};

export const fetchInstances = createAsyncThunk(
  'instances/fetchInstances',
  async (params: { page?: number; limit?: number; search?: string }) => {
    const response = await instanceService.getAll(params);
    return response;
  }
);

export const fetchInstanceById = createAsyncThunk(
  'instances/fetchInstanceById',
  async (id: string) => {
    const response = await instanceService.getById(id);
    return response;
  }
);

export const createInstance = createAsyncThunk(
  'instances/createInstance',
  async (data: CreateInstanceRequest) => {
    const response = await instanceService.create(data);
    return response;
  }
);

export const startInstance = createAsyncThunk(
  'instances/startInstance',
  async (id: string) => {
    const response = await instanceService.start(id);
    return response;
  }
);

export const stopInstance = createAsyncThunk(
  'instances/stopInstance',
  async (id: string) => {
    const response = await instanceService.stop(id);
    return response;
  }
);

const instanceSlice = createSlice({
  name: 'instance',
  initialState,
  reducers: {
    clearCurrentInstance: (state) => {
      state.currentInstance = null;
    },
    updateInstanceStatus: (state, action) => {
      const instance = state.instances.find(i => i.id === action.payload.id);
      if (instance) {
        instance.status = action.payload.status;
      }
    }
  },
  extraReducers: (builder) => {
    builder
      // Fetch instances
      .addCase(fetchInstances.pending, (state) => {
        state.loading = true;
        state.error = null;
      })
      .addCase(fetchInstances.fulfilled, (state, action) => {
        state.loading = false;
        state.instances = action.payload.data;
        state.pagination = action.payload.pagination;
      })
      .addCase(fetchInstances.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message || 'Failed to fetch instances';
      })
      // Fetch instance by ID
      .addCase(fetchInstanceById.fulfilled, (state, action) => {
        state.currentInstance = action.payload.data;
      })
      // Create instance
      .addCase(createInstance.fulfilled, (state, action) => {
        state.instances.unshift(action.payload.data);
      });
  }
});

export const { clearCurrentInstance, updateInstanceStatus } = instanceSlice.actions;
export default instanceSlice.reducer;
```

---

### 2. API Client Configuration

```typescript
// src/services/api/client.ts
import axios, { AxiosInstance, AxiosError, InternalAxiosRequestConfig } from 'axios';
import { authService } from './auth.service';
import { notificationService } from '../utils/notification.service';

const API_BASE_URL = import.meta.env.VITE_API_BASE_URL || 'https://api.serveratech.cloud/v1';

export const apiClient: AxiosInstance = axios.create({
  baseURL: API_BASE_URL,
  timeout: 30000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request interceptor
apiClient.interceptors.request.use(
  (config: InternalAxiosRequestConfig) => {
    const token = localStorage.getItem('access_token');
    if (token && config.headers) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error: AxiosError) => {
    return Promise.reject(error);
  }
);

// Response interceptor
apiClient.interceptors.response.use(
  (response) => {
    return response;
  },
  async (error: AxiosError) => {
    const originalRequest = error.config as InternalAxiosRequestConfig & { _retry?: boolean };

    // Handle token expiration
    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;

      try {
        const newToken = await authService.refreshToken();
        if (originalRequest.headers) {
          originalRequest.headers.Authorization = `Bearer ${newToken}`;
        }
        return apiClient(originalRequest);
      } catch (refreshError) {
        // Refresh token failed, redirect to login
        localStorage.removeItem('access_token');
        localStorage.removeItem('refresh_token');
        window.location.href = '/login';
        return Promise.reject(refreshError);
      }
    }

    // Handle other errors
    if (error.response) {
      const errorMessage = error.response.data?.error?.message || 'An error occurred';
      notificationService.error(errorMessage);
    } else if (error.request) {
      notificationService.error('Network error. Please check your connection.');
    } else {
      notificationService.error('An unexpected error occurred.');
    }

    return Promise.reject(error);
  }
);

export default apiClient;
```

---

### 3. WebSocket Integration

```typescript
// src/services/websocket/socket.service.ts
import io, { Socket } from 'socket.io-client';

const WS_URL = import.meta.env.VITE_WS_URL || 'wss://api.serveratech.cloud';

class WebSocketService {
  private socket: Socket | null = null;
  private reconnectAttempts = 0;
  private maxReconnectAttempts = 5;

  connect(token: string): void {
    if (this.socket?.connected) return;

    this.socket = io(WS_URL, {
      auth: {
        token
      },
      transports: ['websocket'],
      reconnection: true,
      reconnectionDelay: 1000,
      reconnectionDelayMax: 5000,
      reconnectionAttempts: this.maxReconnectAttempts
    });

    this.socket.on('connect', () => {
      console.log('WebSocket connected');
      this.reconnectAttempts = 0;
    });

    this.socket.on('disconnect', () => {
      console.log('WebSocket disconnected');
    });

    this.socket.on('error', (error) => {
      console.error('WebSocket error:', error);
    });
  }

  disconnect(): void {
    if (this.socket) {
      this.socket.disconnect();
      this.socket = null;
    }
  }

  subscribe(channel: string, callback: (data: any) => void): void {
    if (!this.socket) return;
    
    this.socket.on(channel, callback);
  }

  unsubscribe(channel: string): void {
    if (!this.socket) return;
    
    this.socket.off(channel);
  }

  emit(event: string, data: any): void {
    if (!this.socket) return;
    
    this.socket.emit(event, data);
  }
}

export const webSocketService = new WebSocketService();
```

```typescript
// src/hooks/useWebSocket.ts
import { useEffect } from 'react';
import { webSocketService } from '@/services/websocket/socket.service';

export const useWebSocket = (channel: string, callback: (data: any) => void) => {
  useEffect(() => {
    webSocketService.subscribe(channel, callback);

    return () => {
      webSocketService.unsubscribe(channel);
    };
  }, [channel, callback]);
};
```

---

### 4. Chart Components (using Recharts)

```typescript
// src/components/charts/LineChart/LineChart.tsx
import React from 'react';
import {
  LineChart as RechartsLineChart,
  Line,
  XAxis,
  YAxis,
  CartesianGrid,
  Tooltip,
  Legend,
  ResponsiveContainer
} from 'recharts';

interface LineChartProps {
  data: any[];
  xKey: string;
  yKey: string | string[];
  height?: number;
  colors?: string[];
}

export const LineChart: React.FC<LineChartProps> = ({
  data,
  xKey,
  yKey,
  height = 300,
  colors = ['#8884d8', '#82ca9d', '#ffc658']
}) => {
  const yKeys = Array.isArray(yKey) ? yKey : [yKey];

  return (
    <ResponsiveContainer width="100%" height={height}>
      <RechartsLineChart data={data}>
        <CartesianGrid strokeDasharray="3 3" />
        <XAxis dataKey={xKey} />
        <YAxis />
        <Tooltip />
        <Legend />
        {yKeys.map((key, index) => (
          <Line
            key={key}
            type="monotone"
            dataKey={key}
            stroke={colors[index % colors.length]}
            activeDot={{ r: 8 }}
          />
        ))}
      </RechartsLineChart>
    </ResponsiveContainer>
  );
};
```

---

### 5. Reusable Table Component

```typescript
// src/components/common/Table/Table.tsx
import React, { useState } from 'react';
import { TablePagination } from './TablePagination';
import { TableSearch } from './TableSearch';
import { Checkbox } from '../Input/Checkbox';
import { Spinner } from '../Loading/Spinner';
import './Table.module.css';

interface Column<T> {
  key: string;
  header: string;
  sortable?: boolean;
  render?: (item: T) => React.ReactNode;
}

interface TableProps<T> {
  data: T[];
  columns: Column<T>[];
  loading?: boolean;
  pagination?: {
    page: number;
    limit: number;
    total: number;
    totalPages: number;
  };
  onPageChange?: (page: number) => void;
  searchable?: boolean;
  searchPlaceholder?: string;
  onSearch?: (query: string) => void;
  selectable?: boolean;
  selectedRows?: string[];
  onSelectionChange?: (selected: string[]) => void;
  rowKey?: string;
}

export function Table<T extends Record<string, any>>({
  data,
  columns,
  loading = false,
  pagination,
  onPageChange,
  searchable = false,
  searchPlaceholder = 'Search...',
  onSearch,
  selectable = false,
  selectedRows = [],
  onSelectionChange,
  rowKey = 'id'
}: TableProps<T>) {
  const [sortColumn, setSortColumn] = useState<string | null>(null);
  const [sortDirection, setSortDirection] = useState<'asc' | 'desc'>('asc');

  const handleSort = (columnKey: string) => {
    if (sortColumn === columnKey) {
      setSortDirection(sortDirection === 'asc' ? 'desc' : 'asc');
    } else {
      setSortColumn(columnKey);
      setSortDirection('asc');
    }
  };

  const handleSelectAll = () => {
    if (selectedRows.length === data.length) {
      onSelectionChange?.([]);
    } else {
      onSelectionChange?.(data.map(item => item[rowKey]));
    }
  };

  const handleSelectRow = (id: string) => {
    if (selectedRows.includes(id)) {
      onSelectionChange?.(selectedRows.filter(rowId => rowId !== id));
    } else {
      onSelectionChange?.([...selectedRows, id]);
    }
  };

  if (loading) {
    return (
      <div className="table-loading">
        <Spinner />
      </div>
    );
  }

  return (
    <div className="table-container">
      {searchable && (
        <TableSearch
          placeholder={searchPlaceholder}
          onSearch={onSearch}
        />
      )}

      <table className="table">
        <thead>
          <tr>
            {selectable && (
              <th className="table-checkbox">
                <Checkbox
                  checked={selectedRows.length === data.length && data.length > 0}
                  onChange={handleSelectAll}
                />
              </th>
            )}
            {columns.map((column) => (
              <th
                key={column.key}
                className={column.sortable ? 'sortable' : ''}
                onClick={() => column.sortable && handleSort(column.key)}
              >
                {column.header}
                {column.sortable && sortColumn === column.key && (
                  <span className="sort-icon">
                    {sortDirection === 'asc' ? '↑' : '↓'}
                  </span>
                )}
              </th>
            ))}
          </tr>
        </thead>
        <tbody>
          {data.map((item) => (
            <tr key={item[rowKey]}>
              {selectable && (
                <td className="table-checkbox">
                  <Checkbox
                    checked={selectedRows.includes(item[rowKey])}
                    onChange={() => handleSelectRow(item[rowKey])}
                  />
                </td>
              )}
              {columns.map((column) => (
                <td key={column.key}>
                  {column.render ? column.render(item) : item[column.key]}
                </td>
              ))}
            </tr>
          ))}
        </tbody>
      </table>

      {pagination && onPageChange && (
        <TablePagination
          currentPage={pagination.page}
          totalPages={pagination.totalPages}
          onPageChange={onPageChange}
        />
      )}
    </div>
  );
}
```

---

## Design System & UI Guidelines

### 1. Color Palette

```css
/* src/styles/variables.css */
:root {
  /* Primary Colors */
  --color-primary: #3b82f6;
  --color-primary-dark: #2563eb;
  --color-primary-light: #60a5fa;

  /* Semantic Colors */
  --color-success: #10b981;
  --color-warning: #f59e0b;
  --color-error: #ef4444;
  --color-info: #3b82f6;

  /* Neutral Colors */
  --color-gray-50: #f9fafb;
  --color-gray-100: #f3f4f6;
  --color-gray-200: #e5e7eb;
  --color-gray-300: #d1d5db;
  --color-gray-400: #9ca3af;
  --color-gray-500: #6b7280;
  --color-gray-600: #4b5563;
  --color-gray-700: #374151;
  --color-gray-800: #1f2937;
  --color-gray-900: #111827;

  /* Background */
  --bg-primary: #ffffff;
  --bg-secondary: #f9fafb;
  --bg-tertiary: #f3f4f6;

  /* Text */
  --text-primary: #111827;
  --text-secondary: #6b7280;
  --text-tertiary: #9ca3af;

  /* Border */
  --border-color: #e5e7eb;
  --border-radius: 8px;

  /* Shadows */
  --shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1);

  /* Spacing */
  --spacing-xs: 0.25rem;
  --spacing-sm: 0.5rem;
  --spacing-md: 1rem;
  --spacing-lg: 1.5rem;
  --spacing-xl: 2rem;
}

/* Dark theme */
[data-theme='dark'] {
  --bg-primary: #111827;
  --bg-secondary: #1f2937;
  --bg-tertiary: #374151;
  
  --text-primary: #f9fafb;
  --text-secondary: #d1d5db;
  --text-tertiary: #9ca3af;
  
  --border-color: #374151;
}
```

### 2. Typography

```css
/* src/styles/globals.css */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  font-size: 14px;
  line-height: 1.5;
  color: var(--text-primary);
  background-color: var(--bg-primary);
}

h1, h2, h3, h4, h5, h6 {
  font-weight: 600;
  line-height: 1.2;
  margin: 0;
}

h1 { font-size: 2rem; }
h2 { font-size: 1.5rem; }
h3 { font-size: 1.25rem; }
h4 { font-size: 1rem; }
```

---

## Environment Configuration

```env
# .env.local.example

# API Configuration
VITE_API_BASE_URL=https://api.serveratech.cloud/v1
VITE_WS_URL=wss://api.serveratech.cloud

# App Configuration
VITE_APP_NAME=ServeraTech Admin
VITE_APP_URL=https://admin.serveratech.cloud

# Feature Flags
VITE_ENABLE_ANALYTICS=true
VITE_ENABLE_WEBSOCKET=true
VITE_ENABLE_DARK_MODE=true

# External Services
VITE_STRIPE_PUBLIC_KEY=pk_test_...
VITE_SENTRY_DSN=https://...

# Build Configuration
VITE_BUILD_TARGET=production
```

---

## Vercel Deployment Configuration

```json
// vercel.json
{
  "version": 2,
  "builds": [
    {
      "src": "package.json",
      "use": "@vercel/static-build",
      "config": {
        "distDir": "dist"
      }
    }
  ],
  "routes": [
    {
      "src": "/assets/(.*)",
      "headers": {
        "cache-control": "public, max-age=31536000, immutable"
      }
    },
    {
      "src": "/(.*)",
      "dest": "/index.html"
    }
  ],
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "Referrer-Policy",
          "value": "strict-origin-when-cross-origin"
        }
      ]
    }
  ]
}
```

---

## Package.json Configuration

```json
{
  "name": "admin.serveratech.cloud",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview",
    "lint": "eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0",
    "type-check": "tsc --noEmit"
  },
  "dependencies": {
    "react": "^18.3.0",
    "react-dom": "^18.3.0",
    "react-router-dom": "^6.22.0",
    "@reduxjs/toolkit": "^2.2.0",
    "react-redux": "^9.1.0",
    "axios": "^1.6.7",
    "socket.io-client": "^4.7.0",
    "recharts": "^2.12.0",
    "date-fns": "^3.3.0",
    "clsx": "^2.1.0",
    "react-hot-toast": "^2.4.1",
    "react-hook-form": "^7.50.0",
    "zod": "^3.22.0",
    "@hookform/resolvers": "^3.3.0",
    "lucide-react": "^0.344.0"
  },
  "devDependencies": {
    "@types/react": "^18.3.0",
    "@types/react-dom": "^18.3.0",
    "@typescript-eslint/eslint-plugin": "^7.0.0",
    "@typescript-eslint/parser": "^7.0.0",
    "@vitejs/plugin-react": "^4.2.0",
    "autoprefixer": "^10.4.17",
    "eslint": "^8.56.0",
    "eslint-plugin-react-hooks": "^4.6.0",
    "eslint-plugin-react-refresh": "^0.4.5",
    "postcss": "^8.4.35",
    "tailwindcss": "^3.4.1",
    "typescript": "^5.3.0",
    "vite": "^5.1.0"
  }
}
```

---

## Performance Optimization

### 1. Code Splitting
```typescript
// Lazy load pages
const DashboardPage = lazy(() => import('@/pages/dashboard/DashboardPage'));
const InstancesPage = lazy(() => import('@/pages/instances/InstancesPage'));
const UsersPage = lazy(() => import('@/pages/users/UsersPage'));
// ... more pages

// Use with Suspense
<Suspense fallback={<LoadingOverlay />}>
  <Routes>
    <Route path="/dashboard" element={<DashboardPage />} />
    <Route path="/instances" element={<InstancesPage />} />
    // ...
  </Routes>
</Suspense>
```

### 2. Memoization
```typescript
// Use React.memo for expensive components
export const ExpensiveComponent = React.memo(({ data }) => {
  // ... component logic
});

// Use useMemo for expensive calculations
const sortedData = useMemo(() => {
  return data.sort((a, b) => a.value - b.value);
}, [data]);

// Use useCallback for event handlers
const handleClick = useCallback(() => {
  // ... handler logic
}, [dependencies]);
```

### 3. Virtual Scrolling for Large Lists
```typescript
// Use react-window or react-virtualized for large data tables
import { FixedSizeList } from 'react-window';

const VirtualList = ({ items }) => (
  <FixedSizeList
    height={600}
    itemCount={items.length}
    itemSize={50}
    width="100%"
  >
    {({ index, style }) => (
      <div style={style}>
        {items[index].name}
      </div>
    )}
  </FixedSizeList>
);
```

---

## Security Best Practices

### 1. XSS Prevention
```typescript
// Always sanitize user input
import DOMPurify from 'dompurify';

const sanitizedHTML = DOMPurify.sanitize(userInput);
```

### 2. CSRF Protection
```typescript
// Include CSRF token in requests
apiClient.defaults.headers.common['X-CSRF-Token'] = csrfToken;
```

### 3. Secure Storage
```typescript
// Never store sensitive data in localStorage
// Use httpOnly cookies for tokens when possible
// Encrypt sensitive data before storing
```

---

## Testing Requirements

### 1. Unit Tests
```typescript
// Example: Button component test
import { render, screen, fireEvent } from '@testing-library/react';
import { Button } from './Button';

describe('Button', () => {
  it('renders correctly', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });

  it('calls onClick when clicked', () => {
    const handleClick = jest.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    fireEvent.click(screen.getByText('Click me'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});
```

### 2. Integration Tests
```typescript
// Test complete user flows
describe('User Login Flow', () => {
  it('allows user to login successfully', async () => {
    render(<App />);
    
    fireEvent.change(screen.getByLabelText('Email'), {
      target: { value: 'admin@example.com' }
    });
    fireEvent.change(screen.getByLabelText('Password'), {
      target: { value: 'password123' }
    });
    fireEvent.click(screen.getByText('Login'));
    
    await waitFor(() => {
      expect(screen.getByText('Dashboard')).toBeInTheDocument();
    });
  });
});
```

---

## Accessibility Requirements

1. **Keyboard Navigation**: All interactive elements must be keyboard accessible
2. **ARIA Labels**: Use proper ARIA labels for screen readers
3. **Color Contrast**: Maintain WCAG AA color contrast ratios (4.5:1)
4. **Focus Indicators**: Visible focus indicators for all interactive elements
5. **Semantic HTML**: Use semantic HTML elements (button, nav, main, etc.)

---

## Success Criteria

The admin panel implementation is successful when:

1. ✅ All pages render correctly without errors
2. ✅ Authentication flow works properly (login, logout, token refresh)
3. ✅ All CRUD operations function correctly
4. ✅ Real-time updates work via WebSocket
5. ✅ Charts and visualizations display data accurately
6. ✅ Table pagination, sorting, and filtering work
7. ✅ Form validation provides clear error messages
8. ✅ API error handling shows user-friendly messages
9. ✅ Loading states display during async operations
10. ✅ Responsive design works on mobile, tablet, and desktop
11. ✅ Dark mode toggle works correctly
12. ✅ Performance metrics: FCP < 1.8s, LCP < 2.5s, TTI < 3.8s
13. ✅ Lighthouse score: Performance > 90, Accessibility > 95
14. ✅ No console errors or warnings
15. ✅ Successfully deployed to Vercel

---

## Final Instructions for Blackbox AI

Please generate the complete, production-ready admin panel following this specification. The code should be:

1. **Complete**: Every file in the structure should be created with full implementation
2. **TypeScript**: Use TypeScript for type safety throughout
3. **Modern React**: Use React 18+ features (hooks, concurrent features)
4. **Production-Ready**: Include error handling, loading states, empty states
5. **Well-Designed**: Beautiful, modern UI with consistent design system
6. **Responsive**: Mobile-first approach, works on all screen sizes
7. **Accessible**: Follow WCAG 2.1 AA guidelines
8. **Performant**: Optimized for speed with code splitting and lazy loading
9. **Tested**: Include example tests for critical components
10. **Documented**: Add comments explaining complex logic

**Critical Requirements**:
- Integrate seamlessly with the backend API at api.serveratech.cloud
- Use environment variables for configuration
- Implement proper error handling and user feedback
- Include real-time updates via WebSocket
- Create reusable, modular components
- Follow React and TypeScript best practices
- Optimize for Vercel deployment

**Start by creating the foundation** (routing, state management, API client, auth), then build out each page systematically. Ensure all components are properly typed and all API integrations work correctly.
