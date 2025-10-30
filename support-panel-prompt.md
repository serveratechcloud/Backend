# Enterprise Support Panel - Complete Implementation Prompt for React.js

## Project Overview
Generate a complete, production-ready, enterprise-grade support panel specifically designed for support teams to manage customer tickets, live chat, and customer support operations for a cloud provider platform (similar to Zendesk, Intercom, or Freshdesk). This support panel must be highly efficient, real-time, and fully integrated with the backend API system at `api.serveratech.cloud`. This is a mission-critical system that requires excellent UX/UI for support agents, real-time chat capabilities, and comprehensive ticket management features.

## Critical Requirements
- **Tech Stack**: React.js 18+ with TypeScript
- **Deployment**: Vercel (optimized for serverless deployment)
- **Domain**: support.serveratech.cloud
- **Backend API**: api.serveratech.cloud/v1
- **Target Users**: Support team members, support managers, team leads
- **Code Quality**: Production-ready, fully typed, with comprehensive error handling
- **Real-time**: WebSocket integration for live chat and ticket updates
- **Performance**: Optimized for speed, instant message delivery
- **Responsive**: Works perfectly on desktop and tablet (mobile support secondary)
- **Accessibility**: WCAG 2.1 AA compliant

---

## Complete Project Structure

```
support.serveratech.cloud/
│
├── package.json
├── tsconfig.json
├── .env.local.example
├── .gitignore
├── .eslintrc.json
├── .prettierrc
├── vite.config.ts
├── vercel.json
├── README.md
├── tailwind.config.js
├── postcss.config.js
│
├── public/
│   ├── favicon.ico
│   ├── logo.svg
│   ├── sounds/
│   │   ├── notification.mp3        # Sound for new tickets/messages
│   │   └── message-sent.mp3
│   └── images/
│       ├── empty-tickets.svg
│       ├── avatar-placeholder.png
│       └── chat-illustration.svg
│
└── src/
    ├── index.tsx
    ├── App.tsx
    ├── vite-env.d.ts
    │
    ├── config/
    │   ├── constants.ts               # App constants
    │   ├── environment.ts             # Environment variables
    │   ├── api.config.ts              # API configuration
    │   ├── routes.config.ts           # Route definitions
    │   ├── permissions.config.ts      # Permission mappings for support roles
    │   └── sound.config.ts            # Sound notification settings
    │
    ├── types/
    │   ├── index.ts
    │   ├── api.types.ts
    │   ├── ticket.types.ts            # Ticket related types
    │   ├── chat.types.ts              # Chat/message types
    │   ├── customer.types.ts          # Customer types
    │   ├── agent.types.ts             # Support agent types
    │   ├── knowledge-base.types.ts    # Knowledge base types
    │   ├── template.types.ts          # Response template types
    │   └── common.types.ts
    │
    ├── services/
    │   ├── api/
    │   │   ├── client.ts              # Axios instance
    │   │   ├── auth.service.ts        # Authentication
    │   │   ├── ticket.service.ts      # Ticket management API
    │   │   ├── chat.service.ts        # Chat/messaging API
    │   │   ├── customer.service.ts    # Customer information API
    │   │   ├── agent.service.ts       # Agent management API
    │   │   ├── team.service.ts        # Team management API
    │   │   ├── knowledge-base.service.ts # KB API
    │   │   ├── template.service.ts    # Response templates API
    │   │   ├── analytics.service.ts   # Analytics & reports API
    │   │   ├── notification.service.ts # Notifications API
    │   │   └── settings.service.ts    # Settings API
    │   │
    │   ├── websocket/
    │   │   ├── socket.service.ts      # WebSocket connection
    │   │   ├── chat.socket.ts         # Chat WebSocket handlers
    │   │   ├── ticket.socket.ts       # Ticket WebSocket handlers
    │   │   └── presence.socket.ts     # Agent presence/status
    │   │
    │   ├── sound/
    │   │   └── notification.service.ts # Sound notifications
    │   │
    │   └── utils/
    │       ├── storage.service.ts     # LocalStorage wrapper
    │       ├── toast.service.ts       # Toast notifications
    │       └── error.service.ts       # Error handling
    │
    ├── store/
    │   ├── index.ts
    │   ├── hooks.ts
    │   │
    │   ├── slices/
    │   │   ├── auth.slice.ts          # Authentication state
    │   │   ├── ticket.slice.ts        # Tickets state
    │   │   ├── chat.slice.ts          # Chat messages state
    │   │   ├── customer.slice.ts      # Customer data state
    │   │   ├── agent.slice.ts         # Agents state
    │   │   ├── team.slice.ts          # Team state
    │   │   ├── kb.slice.ts            # Knowledge base state
    │   │   ├── template.slice.ts      # Templates state
    │   │   ├── notification.slice.ts  # Notifications state
    │   │   ├── ui.slice.ts            # UI state (sidebar, modals, etc)
    │   │   └── presence.slice.ts      # Agent online status
    │   │
    │   └── middleware/
    │       ├── api.middleware.ts
    │       └── socket.middleware.ts
    │
    ├── hooks/
    │   ├── useAuth.ts
    │   ├── usePermissions.ts
    │   ├── useWebSocket.ts
    │   ├── useChat.ts                 # Chat management hook
    │   ├── useTicket.ts               # Ticket operations hook
    │   ├── useSound.ts                # Sound notification hook
    │   ├── useTypingIndicator.ts     # Typing indicator hook
    │   ├── usePresence.ts             # Agent presence hook
    │   ├── useDebounce.ts
    │   ├── useLocalStorage.ts
    │   ├── useKeyboardShortcuts.ts    # Keyboard shortcuts
    │   └── useNotifications.ts        # Browser notifications
    │
    ├── components/
    │   │
    │   ├── layout/
    │   │   ├── MainLayout/
    │   │   │   ├── MainLayout.tsx
    │   │   │   └── MainLayout.module.css
    │   │   ├── Sidebar/
    │   │   │   ├── Sidebar.tsx        # Support panel sidebar
    │   │   │   ├── SidebarNav.tsx
    │   │   │   ├── AgentStatus.tsx    # Agent online/offline status
    │   │   │   └── Sidebar.module.css
    │   │   ├── Header/
    │   │   │   ├── Header.tsx
    │   │   │   ├── AgentMenu.tsx      # Agent dropdown menu
    │   │   │   ├── NotificationBell.tsx
    │   │   │   ├── SearchBar.tsx      # Global ticket search
    │   │   │   └── Header.module.css
    │   │   └── QuickAccess/
    │   │       ├── QuickAccess.tsx    # Quick access panel
    │   │       └── QuickAccess.module.css
    │   │
    │   ├── common/
    │   │   ├── Button/
    │   │   │   ├── Button.tsx
    │   │   │   ├── IconButton.tsx
    │   │   │   └── Button.module.css
    │   │   ├── Input/
    │   │   │   ├── Input.tsx
    │   │   │   ├── TextArea.tsx
    │   │   │   ├── RichTextEditor.tsx  # For ticket responses
    │   │   │   ├── Select.tsx
    │   │   │   ├── TagInput.tsx        # For ticket tags
    │   │   │   └── Input.module.css
    │   │   ├── Card/
    │   │   │   ├── Card.tsx
    │   │   │   └── Card.module.css
    │   │   ├── Badge/
    │   │   │   ├── Badge.tsx
    │   │   │   ├── StatusBadge.tsx
    │   │   │   ├── PriorityBadge.tsx
    │   │   │   └── Badge.module.css
    │   │   ├── Avatar/
    │   │   │   ├── Avatar.tsx
    │   │   │   ├── AvatarGroup.tsx
    │   │   │   └── Avatar.module.css
    │   │   ├── Modal/
    │   │   │   ├── Modal.tsx
    │   │   │   ├── ConfirmModal.tsx
    │   │   │   └── Modal.module.css
    │   │   ├── Dropdown/
    │   │   │   ├── Dropdown.tsx
    │   │   │   └── Dropdown.module.css
    │   │   ├── Toast/
    │   │   │   ├── Toast.tsx
    │   │   │   ├── ToastContainer.tsx
    │   │   │   └── Toast.module.css
    │   │   ├── Loading/
    │   │   │   ├── Spinner.tsx
    │   │   │   ├── Skeleton.tsx
    │   │   │   └── Loading.module.css
    │   │   ├── Tabs/
    │   │   │   ├── Tabs.tsx
    │   │   │   └── Tabs.module.css
    │   │   ├── Tooltip/
    │   │   │   ├── Tooltip.tsx
    │   │   │   └── Tooltip.module.css
    │   │   ├── EmptyState/
    │   │   │   ├── EmptyState.tsx
    │   │   │   └── EmptyState.module.css
    │   │   ├── ErrorBoundary/
    │   │   │   ├── ErrorBoundary.tsx
    │   │   │   └── ErrorFallback.tsx
    │   │   └── ProtectedRoute/
    │   │       └── ProtectedRoute.tsx
    │   │
    │   ├── chat/
    │   │   ├── ChatWindow/
    │   │   │   ├── ChatWindow.tsx      # Main chat interface
    │   │   │   ├── ChatHeader.tsx      # Chat header with customer info
    │   │   │   ├── ChatMessages.tsx    # Message list
    │   │   │   ├── ChatMessage.tsx     # Single message component
    │   │   │   ├── ChatInput.tsx       # Message input with attachments
    │   │   │   ├── TypingIndicator.tsx # "Customer is typing..."
    │   │   │   ├── ChatWindow.module.css
    │   │   │   └── index.ts
    │   │   ├── ChatSidebar/
    │   │   │   ├── ChatSidebar.tsx     # Customer info sidebar
    │   │   │   ├── CustomerInfo.tsx
    │   │   │   ├── CustomerInstances.tsx
    │   │   │   ├── CustomerBilling.tsx
    │   │   │   └── ChatSidebar.module.css
    │   │   ├── EmojiPicker/
    │   │   │   ├── EmojiPicker.tsx
    │   │   │   └── EmojiPicker.module.css
    │   │   ├── FileUpload/
    │   │   │   ├── FileUpload.tsx      # Drag & drop file upload
    │   │   │   └── FileUpload.module.css
    │   │   └── MessageAttachment/
    │   │       ├── MessageAttachment.tsx
    │   │       └── MessageAttachment.module.css
    │   │
    │   ├── ticket/
    │   │   ├── TicketList/
    │   │   │   ├── TicketList.tsx      # List of tickets
    │   │   │   ├── TicketCard.tsx      # Compact ticket card
    │   │   │   ├── TicketFilters.tsx   # Filter panel
    │   │   │   ├── TicketSort.tsx      # Sort options
    │   │   │   ├── TicketList.module.css
    │   │   │   └── index.ts
    │   │   ├── TicketDetail/
    │   │   │   ├── TicketDetail.tsx    # Ticket detail view
    │   │   │   ├── TicketHeader.tsx
    │   │   │   ├── TicketInfo.tsx
    │   │   │   ├── TicketConversation.tsx # Conversation thread
    │   │   │   ├── TicketActions.tsx   # Action buttons
    │   │   │   ├── TicketSidebar.tsx   # Properties sidebar
    │   │   │   ├── TicketDetail.module.css
    │   │   │   └── index.ts
    │   │   ├── TicketForm/
    │   │   │   ├── CreateTicketForm.tsx
    │   │   │   ├── TicketForm.module.css
    │   │   │   └── index.ts
    │   │   ├── TicketAssignment/
    │   │   │   ├── AssignAgent.tsx     # Assign to agent
    │   │   │   ├── AssignTeam.tsx      # Assign to team
    │   │   │   └── TicketAssignment.module.css
    │   │   ├── TicketPriority/
    │   │   │   ├── PrioritySelect.tsx
    │   │   │   └── PrioritySelect.module.css
    │   │   ├── TicketStatus/
    │   │   │   ├── StatusSelect.tsx
    │   │   │   └── StatusSelect.module.css
    │   │   └── TicketTags/
    │   │       ├── TagManager.tsx
    │   │       └── TagManager.module.css
    │   │
    │   ├── customer/
    │   │   ├── CustomerProfile/
    │   │   │   ├── CustomerProfile.tsx  # Customer profile card
    │   │   │   ├── CustomerInfo.tsx
    │   │   │   ├── CustomerStats.tsx
    │   │   │   ├── CustomerProfile.module.css
    │   │   │   └── index.ts
    │   │   ├── CustomerInstances/
    │   │   │   ├── CustomerInstances.tsx # Customer's VMs
    │   │   │   └── CustomerInstances.module.css
    │   │   ├── CustomerBilling/
    │   │   │   ├── CustomerBilling.tsx   # Billing info
    │   │   │   ├── InvoiceList.tsx
    │   │   │   └── CustomerBilling.module.css
    │   │   ├── CustomerTickets/
    │   │   │   ├── CustomerTickets.tsx   # Customer's ticket history
    │   │   │   └── CustomerTickets.module.css
    │   │   └── CustomerActivity/
    │   │       ├── CustomerActivity.tsx  # Activity timeline
    │   │       └── CustomerActivity.module.css
    │   │
    │   ├── knowledge-base/
    │   │   ├── ArticleList/
    │   │   │   ├── ArticleList.tsx
    │   │   │   ├── ArticleCard.tsx
    │   │   │   └── ArticleList.module.css
    │   │   ├── ArticleDetail/
    │   │   │   ├── ArticleDetail.tsx
    │   │   │   ├── ArticleContent.tsx
    │   │   │   └── ArticleDetail.module.css
    │   │   ├── ArticleEditor/
    │   │   │   ├── ArticleEditor.tsx    # Rich text editor
    │   │   │   └── ArticleEditor.module.css
    │   │   └── ArticleSearch/
    │   │       ├── ArticleSearch.tsx    # Search KB articles
    │   │       └── ArticleSearch.module.css
    │   │
    │   ├── template/
    │   │   ├── TemplateList/
    │   │   │   ├── TemplateList.tsx     # Canned responses
    │   │   │   ├── TemplateCard.tsx
    │   │   │   └── TemplateList.module.css
    │   │   ├── TemplateEditor/
    │   │   │   ├── TemplateEditor.tsx
    │   │   │   └── TemplateEditor.module.css
    │   │   ├── TemplatePicker/
    │   │   │   ├── TemplatePicker.tsx   # Pick template in chat
    │   │   │   └── TemplatePicker.module.css
    │   │   └── TemplateVariables/
    │   │       ├── VariableHelper.tsx   # {{customer.name}} helper
    │   │       └── VariableHelper.module.css
    │   │
    │   ├── team/
    │   │   ├── TeamList/
    │   │   │   ├── TeamList.tsx
    │   │   │   └── TeamList.module.css
    │   │   ├── AgentList/
    │   │   │   ├── AgentList.tsx        # List of agents
    │   │   │   ├── AgentCard.tsx
    │   │   │   ├── AgentStatus.tsx      # Online/offline/away
    │   │   │   └── AgentList.module.css
    │   │   └── AgentStats/
    │   │       ├── AgentStats.tsx       # Agent performance
    │   │       └── AgentStats.module.css
    │   │
    │   ├── analytics/
    │   │   ├── StatsCard/
    │   │   │   ├── StatsCard.tsx
    │   │   │   └── StatsCard.module.css
    │   │   ├── TicketChart/
    │   │   │   ├── TicketTrendChart.tsx
    │   │   │   ├── ResponseTimeChart.tsx
    │   │   │   └── TicketChart.module.css
    │   │   └── PerformanceMetrics/
    │   │       ├── PerformanceMetrics.tsx
    │   │       └── PerformanceMetrics.module.css
    │   │
    │   └── widgets/
    │       ├── RecentTickets/
    │       │   ├── RecentTickets.tsx
    │       │   └── RecentTickets.module.css
    │       ├── UnassignedTickets/
    │       │   ├── UnassignedTickets.tsx
    │       │   └── UnassignedTickets.module.css
    │       ├── MyTickets/
    │       │   ├── MyTickets.tsx        # Agent's assigned tickets
    │       │   └── MyTickets.module.css
    │       ├── ActiveChats/
    │       │   ├── ActiveChats.tsx
    │       │   └── ActiveChats.module.css
    │       └── SlaAlerts/
    │           ├── SlaAlerts.tsx        # SLA breach warnings
    │           └── SlaAlerts.module.css
    │
    ├── pages/
    │   │
    │   ├── auth/
    │   │   ├── LoginPage/
    │   │   │   ├── LoginPage.tsx
    │   │   │   └── LoginPage.module.css
    │   │   └── TwoFactorPage/
    │   │       ├── TwoFactorPage.tsx
    │   │       └── TwoFactorPage.module.css
    │   │
    │   ├── dashboard/
    │   │   ├── DashboardPage/
    │   │   │   ├── DashboardPage.tsx    # Support dashboard
    │   │   │   └── DashboardPage.module.css
    │   │   └── MyPerformancePage/
    │   │       ├── MyPerformancePage.tsx # Agent's performance
    │   │       └── MyPerformancePage.module.css
    │   │
    │   ├── tickets/
    │   │   ├── TicketsPage/
    │   │   │   ├── TicketsPage.tsx      # All tickets view
    │   │   │   └── TicketsPage.module.css
    │   │   ├── TicketDetailPage/
    │   │   │   ├── TicketDetailPage.tsx
    │   │   │   └── TicketDetailPage.module.css
    │   │   ├── MyTicketsPage/
    │   │   │   ├── MyTicketsPage.tsx    # My assigned tickets
    │   │   │   └── MyTicketsPage.module.css
    │   │   ├── UnassignedTicketsPage/
    │   │   │   ├── UnassignedTicketsPage.tsx
    │   │   │   └── UnassignedTicketsPage.module.css
    │   │   └── CreateTicketPage/
    │   │       ├── CreateTicketPage.tsx
    │   │       └── CreateTicketPage.module.css
    │   │
    │   ├── chat/
    │   │   ├── ChatPage/
    │   │   │   ├── ChatPage.tsx         # Live chat interface
    │   │   │   └── ChatPage.module.css
    │   │   └── ActiveChatsPage/
    │   │       ├── ActiveChatsPage.tsx  # All active chats
    │   │       └── ActiveChatsPage.module.css
    │   │
    │   ├── customers/
    │   │   ├── CustomersPage/
    │   │   │   ├── CustomersPage.tsx    # Customer list
    │   │   │   └── CustomersPage.module.css
    │   │   └── CustomerDetailPage/
    │   │       ├── CustomerDetailPage.tsx
    │   │       └── CustomerDetailPage.module.css
    │   │
    │   ├── knowledge-base/
    │   │   ├── KnowledgeBasePage/
    │   │   │   ├── KnowledgeBasePage.tsx # KB home
    │   │   │   └── KnowledgeBasePage.module.css
    │   │   ├── ArticlePage/
    │   │   │   ├── ArticlePage.tsx
    │   │   │   └── ArticlePage.module.css
    │   │   ├── CreateArticlePage/
    │   │   │   ├── CreateArticlePage.tsx
    │   │   │   └── CreateArticlePage.module.css
    │   │   └── EditArticlePage/
    │   │       ├── EditArticlePage.tsx
    │   │       └── EditArticlePage.module.css
    │   │
    │   ├── templates/
    │   │   ├── TemplatesPage/
    │   │   │   ├── TemplatesPage.tsx    # Response templates
    │   │   │   └── TemplatesPage.module.css
    │   │   ├── CreateTemplatePage/
    │   │   │   ├── CreateTemplatePage.tsx
    │   │   │   └── CreateTemplatePage.module.css
    │   │   └── EditTemplatePage/
    │   │       ├── EditTemplatePage.tsx
    │   │       └── EditTemplatePage.module.css
    │   │
    │   ├── team/
    │   │   ├── TeamPage/
    │   │   │   ├── TeamPage.tsx         # Team overview
    │   │   │   └── TeamPage.module.css
    │   │   └── TeamPerformancePage/
    │   │       ├── TeamPerformancePage.tsx
    │   │       └── TeamPerformancePage.module.css
    │   │
    │   ├── reports/
    │   │   ├── ReportsPage/
    │   │   │   ├── ReportsPage.tsx      # Reports home
    │   │   │   └── ReportsPage.module.css
    │   │   ├── TicketReportPage/
    │   │   │   ├── TicketReportPage.tsx
    │   │   │   └── TicketReportPage.module.css
    │   │   └── PerformanceReportPage/
    │   │       ├── PerformanceReportPage.tsx
    │   │       └── PerformanceReportPage.module.css
    │   │
    │   └── settings/
    │       ├── SettingsPage/
    │       │   ├── SettingsPage.tsx     # Personal settings
    │       │   └── SettingsPage.module.css
    │       └── NotificationSettingsPage/
    │           ├── NotificationSettingsPage.tsx
    │           └── NotificationSettingsPage.module.css
    │
    ├── utils/
    │   ├── format.ts                    # Formatting utilities
    │   ├── validation.ts                # Validation helpers
    │   ├── constants.ts
    │   ├── helpers.ts
    │   ├── date.ts                      # Date/time utilities
    │   ├── file.ts                      # File handling utilities
    │   ├── ticket-status.ts             # Ticket status helpers
    │   ├── sla.ts                       # SLA calculation utilities
    │   └── keyboard-shortcuts.ts        # Keyboard shortcuts map
    │
    ├── styles/
    │   ├── globals.css
    │   ├── variables.css
    │   ├── themes/
    │   │   ├── light.css
    │   │   └── dark.css
    │   └── animations.css
    │
    └── assets/
        ├── icons/
        └── sounds/
            ├── notification.mp3
            └── message-sent.mp3
```

---

## Detailed Implementation Requirements

### 1. Authentication & Authorization

#### 1.1 Login System
**Features:**
- Email/password login for support agents
- Two-factor authentication
- Remember me
- Session management
- Auto-logout on inactivity

**Implementation:**
```typescript
// src/services/api/auth.service.ts
import { apiClient } from './client';
import { LoginRequest, LoginResponse, Agent } from '@/types';

export const authService = {
  async login(credentials: LoginRequest): Promise<LoginResponse> {
    const response = await apiClient.post('/auth/login', credentials);
    if (response.data.access_token) {
      localStorage.setItem('access_token', response.data.access_token);
      localStorage.setItem('refresh_token', response.data.refresh_token);
    }
    return response.data;
  },

  async getCurrentAgent(): Promise<Agent> {
    const response = await apiClient.get('/auth/me');
    return response.data.data;
  },

  async updateStatus(status: 'online' | 'away' | 'offline'): Promise<void> {
    await apiClient.put('/auth/status', { status });
  },

  async logout(): Promise<void> {
    await apiClient.post('/auth/logout');
    localStorage.removeItem('access_token');
    localStorage.removeItem('refresh_token');
  }
};
```

---

### 2. Support Dashboard (Main Page)

#### 2.1 Dashboard Layout
**Features:**
- Real-time ticket statistics
- My assigned tickets widget
- Unassigned tickets widget
- Active chats widget
- SLA alerts widget
- Performance metrics
- Quick actions panel

**Implementation:**
```typescript
// src/pages/dashboard/DashboardPage/DashboardPage.tsx
import React, { useEffect } from 'react';
import { useDispatch, useSelector } from 'react-redux';
import { StatsCard } from '@/components/analytics/StatsCard';
import { MyTickets } from '@/components/widgets/MyTickets';
import { UnassignedTickets } from '@/components/widgets/UnassignedTickets';
import { ActiveChats } from '@/components/widgets/ActiveChats';
import { SlaAlerts } from '@/components/widgets/SlaAlerts';
import { RecentTickets } from '@/components/widgets/RecentTickets';
import { fetchDashboardStats } from '@/store/slices/dashboard.slice';
import { useWebSocket } from '@/hooks/useWebSocket';
import './DashboardPage.module.css';

export const DashboardPage: React.FC = () => {
  const dispatch = useDispatch();
  const { stats, loading } = useSelector((state: RootState) => state.dashboard);
  const { agent } = useSelector((state: RootState) => state.auth);

  // Real-time updates via WebSocket
  useWebSocket('tickets', (event) => {
    if (event.type === 'ticket.created') {
      dispatch(addNewTicket(event.data));
      // Play notification sound
      playNotificationSound();
    }
  });

  useEffect(() => {
    dispatch(fetchDashboardStats());
  }, [dispatch]);

  return (
    <div className="dashboard-page">
      <div className="dashboard-header">
        <h1>Welcome back, {agent.firstName}! 👋</h1>
        <p>Here's what's happening today</p>
      </div>

      {/* Statistics Cards */}
      <div className="stats-grid">
        <StatsCard
          title="My Open Tickets"
          value={stats.myOpenTickets}
          icon={<TicketIcon />}
          color="blue"
          link="/tickets/my-tickets"
        />
        <StatsCard
          title="Unassigned"
          value={stats.unassignedTickets}
          icon={<InboxIcon />}
          color="orange"
          link="/tickets/unassigned"
        />
        <StatsCard
          title="Active Chats"
          value={stats.activeChats}
          icon={<ChatIcon />}
          color="green"
          link="/chat/active"
        />
        <StatsCard
          title="Avg Response Time"
          value={`${stats.avgResponseTime}m`}
          icon={<ClockIcon />}
          color="purple"
        />
      </div>

      {/* Main Content Grid */}
      <div className="dashboard-grid">
        {/* My Assigned Tickets */}
        <div className="dashboard-widget">
          <MyTickets />
        </div>

        {/* Unassigned Tickets */}
        <div className="dashboard-widget">
          <UnassignedTickets />
        </div>

        {/* Active Chats */}
        <div className="dashboard-widget">
          <ActiveChats />
        </div>

        {/* SLA Alerts */}
        <div className="dashboard-widget">
          <SlaAlerts />
        </div>

        {/* Recent Tickets */}
        <div className="dashboard-widget full-width">
          <RecentTickets />
        </div>
      </div>
    </div>
  );
};
```

---

### 3. Ticket Management

#### 3.1 Tickets List Page
**Features:**
- List all tickets with filters
- Multiple views: List, Card, Compact
- Real-time updates
- Quick actions (assign, change status, priority)
- Bulk operations
- Advanced filters and search

**Views:**
1. **All Tickets** - All tickets in the system
2. **My Tickets** - Tickets assigned to current agent
3. **Unassigned** - Tickets without an agent
4. **By Status** - Open, In Progress, Pending, Resolved, Closed
5. **By Priority** - Urgent, High, Medium, Low

**Filters:**
- Status (open, in_progress, pending, resolved, closed)
- Priority (urgent, high, medium, low)
- Assigned agent
- Team
- Tags
- Date range
- Customer

**Implementation:**
```typescript
// src/pages/tickets/TicketsPage/TicketsPage.tsx
import React, { useEffect, useState } from 'react';
import { useDispatch, useSelector } from 'react-redux';
import { TicketList } from '@/components/ticket/TicketList';
import { TicketFilters } from '@/components/ticket/TicketList/TicketFilters';
import { Button } from '@/components/common/Button';
import { fetchTickets } from '@/store/slices/ticket.slice';
import { useWebSocket } from '@/hooks/useWebSocket';
import './TicketsPage.module.css';

export const TicketsPage: React.FC = () => {
  const dispatch = useDispatch();
  const { tickets, loading, filters } = useSelector((state: RootState) => state.ticket);
  const [viewMode, setViewMode] = useState<'list' | 'card' | 'compact'>('list');

  // WebSocket for real-time ticket updates
  useWebSocket('tickets', (event) => {
    if (event.type === 'ticket.created' || event.type === 'ticket.updated') {
      dispatch(updateTicketInList(event.data));
      // Play notification sound for new tickets
      if (event.type === 'ticket.created') {
        playNotificationSound();
      }
    }
  });

  useEffect(() => {
    dispatch(fetchTickets(filters));
  }, [dispatch, filters]);

  const handleFilterChange = (newFilters: TicketFilters) => {
    dispatch(setFilters(newFilters));
  };

  return (
    <div className="tickets-page">
      <div className="page-header">
        <h1>Tickets</h1>
        <div className="header-actions">
          <Button
            variant="primary"
            onClick={() => navigate('/tickets/create')}
          >
            Create Ticket
          </Button>
        </div>
      </div>

      <div className="tickets-content">
        {/* Filters Sidebar */}
        <aside className="filters-sidebar">
          <TicketFilters
            filters={filters}
            onChange={handleFilterChange}
          />
        </aside>

        {/* Tickets List */}
        <main className="tickets-main">
          <div className="view-controls">
            <button
              className={viewMode === 'list' ? 'active' : ''}
              onClick={() => setViewMode('list')}
            >
              <ListIcon /> List
            </button>
            <button
              className={viewMode === 'card' ? 'active' : ''}
              onClick={() => setViewMode('card')}
            >
              <GridIcon /> Cards
            </button>
            <button
              className={viewMode === 'compact' ? 'active' : ''}
              onClick={() => setViewMode('compact')}
            >
              <CompactIcon /> Compact
            </button>
          </div>

          <TicketList
            tickets={tickets}
            loading={loading}
            viewMode={viewMode}
          />
        </main>
      </div>
    </div>
  );
};
```

#### 3.2 Ticket Detail Page
**Features:**
- Complete ticket information
- Conversation thread (all messages)
- Reply to ticket (rich text editor)
- Internal notes (not visible to customer)
- Change status, priority, assignee
- Add tags
- Customer information sidebar
- Related tickets
- Activity timeline

**Layout:**
```
┌─────────────────────────────────────────────────────┐
│ Ticket Header                                       │
│ #T-12345 | "Cannot access my instance"             │
│ Status: Open | Priority: High | Assigned: John     │
└─────────────────────────────────────────────────────┘
┌────────────────────────┬──────────────────────────┐
│                        │ Customer Info Sidebar    │
│ Conversation Thread    │ ─────────────────────    │
│ ──────────────────     │ Name: John Doe          │
│                        │ Email: john@example.com  │
│ Customer:              │ Organization: Acme Inc   │
│ "My instance vm-123    │ ─────────────────────    │
│  is not responding"    │ Instances: 5 VMs        │
│                        │ Balance: $150.00        │
│ Agent (You):           │ ─────────────────────    │
│ "Let me check that     │ Recent Tickets: 3       │
│  for you..."           │ ─────────────────────    │
│                        │ Tags:                    │
│ ──────────────────     │ [technical] [urgent]    │
│                        │ ─────────────────────    │
│ Reply Box:             │ Activity Timeline       │
│ ┌──────────────────┐   │ ─────────────────────    │
│ │ Type reply...    │   │ Created: 10:30 AM       │
│ │                  │   │ Assigned: 10:31 AM      │
│ └──────────────────┘   │ Status→Open: 10:32 AM   │
│ [Templates] [Attach]   │                          │
└────────────────────────┴──────────────────────────┘
```

**Implementation:**
```typescript
// src/pages/tickets/TicketDetailPage/TicketDetailPage.tsx
import React, { useEffect, useState } from 'react';
import { useParams } from 'react-router-dom';
import { useDispatch, useSelector } from 'react-redux';
import { TicketHeader } from '@/components/ticket/TicketDetail/TicketHeader';
import { TicketConversation } from '@/components/ticket/TicketDetail/TicketConversation';
import { TicketSidebar } from '@/components/ticket/TicketDetail/TicketSidebar';
import { RichTextEditor } from '@/components/common/Input/RichTextEditor';
import { TemplatePicker } from '@/components/template/TemplatePicker';
import { fetchTicketById, addReply } from '@/store/slices/ticket.slice';
import { useWebSocket } from '@/hooks/useWebSocket';
import './TicketDetailPage.module.css';

export const TicketDetailPage: React.FC = () => {
  const { ticketId } = useParams<{ ticketId: string }>();
  const dispatch = useDispatch();
  const { currentTicket, loading } = useSelector((state: RootState) => state.ticket);
  const [replyContent, setReplyContent] = useState('');
  const [isInternal, setIsInternal] = useState(false);

  // Real-time updates
  useWebSocket(`ticket.${ticketId}`, (event) => {
    if (event.type === 'ticket.reply') {
      dispatch(addReplyToTicket(event.data));
    }
  });

  useEffect(() => {
    if (ticketId) {
      dispatch(fetchTicketById(ticketId));
    }
  }, [dispatch, ticketId]);

  const handleSendReply = async () => {
    if (!replyContent.trim()) return;

    await dispatch(addReply({
      ticketId,
      content: replyContent,
      isInternal
    }));

    setReplyContent('');
  };

  const handleTemplateSelect = (template: Template) => {
    // Replace variables in template
    const content = replaceTemplateVariables(template.content, {
      customer_name: currentTicket.customer.name,
      ticket_id: currentTicket.id,
      // ... more variables
    });
    setReplyContent(content);
  };

  if (loading) return <LoadingOverlay />;
  if (!currentTicket) return <ErrorState message="Ticket not found" />;

  return (
    <div className="ticket-detail-page">
      <TicketHeader ticket={currentTicket} />

      <div className="ticket-content">
        <main className="ticket-main">
          <TicketConversation
            ticket={currentTicket}
            messages={currentTicket.messages}
          />

          <div className="reply-section">
            <div className="reply-toolbar">
              <TemplatePicker onSelect={handleTemplateSelect} />
              <label>
                <input
                  type="checkbox"
                  checked={isInternal}
                  onChange={(e) => setIsInternal(e.target.checked)}
                />
                Internal Note
              </label>
            </div>

            <RichTextEditor
              value={replyContent}
              onChange={setReplyContent}
              placeholder="Type your reply..."
              onSubmit={handleSendReply}
            />

            <div className="reply-actions">
              <Button onClick={handleSendReply} variant="primary">
                Send Reply
              </Button>
              <Button variant="secondary">Save as Draft</Button>
            </div>
          </div>
        </main>

        <aside className="ticket-sidebar">
          <TicketSidebar ticket={currentTicket} />
        </aside>
      </div>
    </div>
  );
};
```

---

### 4. Live Chat System

#### 4.1 Chat Interface
**Features:**
- Real-time messaging via WebSocket
- Multiple chat sessions
- Typing indicators
- File attachments (images, documents)
- Emoji picker
- Chat history
- Customer information panel
- Quick responses/templates
- Transfer chat to another agent
- End chat

**Layout:**
```
┌──────────────────────────────────────────────────────┐
│ Chat Header                                          │
│ John Doe (john@example.com) | Organization: Acme    │
│ [Transfer] [End Chat]                                │
└──────────────────────────────────────────────────────┘
┌─────────────────────────┬──────────────────────────┐
│ Chat Messages           │ Customer Info Panel      │
│ ──────────────────────  │ ───────────────────────  │
│                         │ Name: John Doe           │
│ Customer (10:30 AM):    │ Email: john@example.com  │
│ "Hi, I need help"       │ Phone: +1234567890       │
│                         │ Organization: Acme Inc   │
│ You (10:31 AM):         │ ───────────────────────  │
│ "Hello! How can I       │ Current Instances:       │
│  help you today?"       │ • VM-123 (Running)       │
│                         │ • VM-456 (Stopped)       │
│ Customer is typing...   │ ───────────────────────  │
│                         │ Recent Tickets:          │
│ ──────────────────────  │ • T-001: Resolved        │
│                         │ • T-002: Open            │
│ Message Input:          │ ───────────────────────  │
│ ┌───────────────────┐   │ Quick Actions:           │
│ │ Type message...   │   │ [View Instances]         │
│ └───────────────────┘   │ [View Billing]           │
│ [😊] [📎] [Templates]   │ [Create Ticket]          │
└─────────────────────────┴──────────────────────────┘
```

**Implementation:**
```typescript
// src/pages/chat/ChatPage/ChatPage.tsx
import React, { useEffect, useState, useRef } from 'react';
import { useParams } from 'react-router-dom';
import { useDispatch, useSelector } from 'react-redux';
import { ChatWindow } from '@/components/chat/ChatWindow';
import { ChatSidebar } from '@/components/chat/ChatSidebar';
import { useChat } from '@/hooks/useChat';
import { useSound } from '@/hooks/useSound';
import './ChatPage.module.css';

export const ChatPage: React.FC = () => {
  const { chatId } = useParams<{ chatId: string }>();
  const dispatch = useDispatch();
  const { currentChat, messages, loading } = useSelector((state: RootState) => state.chat);
  const [messageText, setMessageText] = useState('');
  const [isTyping, setIsTyping] = useState(false);
  const messagesEndRef = useRef<HTMLDivElement>(null);
  const { playMessageSound } = useSound();

  // Custom hook for chat operations
  const {
    sendMessage,
    startTyping,
    stopTyping,
    uploadFile,
    endChat,
    transferChat
  } = useChat(chatId);

  // Real-time message handling
  useEffect(() => {
    const unsubscribe = subscribeToChat(chatId, (message) => {
      dispatch(addMessage(message));
      playMessageSound();
      scrollToBottom();
    });

    return unsubscribe;
  }, [chatId]);

  // Typing indicator
  useEffect(() => {
    if (messageText.length > 0) {
      startTyping();
    } else {
      stopTyping();
    }
  }, [messageText]);

  // Auto-scroll to bottom on new message
  const scrollToBottom = () => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  };

  const handleSendMessage = async () => {
    if (!messageText.trim()) return;

    await sendMessage(messageText);
    setMessageText('');
    stopTyping();
  };

  const handleKeyPress = (e: React.KeyboardEvent) => {
    if (e.key === 'Enter' && !e.shiftKey) {
      e.preventDefault();
      handleSendMessage();
    }
  };

  const handleFileUpload = async (file: File) => {
    await uploadFile(file);
  };

  if (loading) return <LoadingOverlay />;
  if (!currentChat) return <ErrorState message="Chat not found" />;

  return (
    <div className="chat-page">
      <div className="chat-container">
        <ChatWindow
          chat={currentChat}
          messages={messages}
          messageText={messageText}
          onMessageChange={setMessageText}
          onSendMessage={handleSendMessage}
          onKeyPress={handleKeyPress}
          onFileUpload={handleFileUpload}
          isCustomerTyping={isTyping}
          messagesEndRef={messagesEndRef}
        />

        <ChatSidebar
          customer={currentChat.customer}
          onTransferChat={transferChat}
          onEndChat={endChat}
        />
      </div>
    </div>
  );
};
```

**WebSocket Integration:**
```typescript
// src/hooks/useChat.ts
import { useEffect, useState } from 'react';
import { useDispatch } from 'react-redux';
import { webSocketService } from '@/services/websocket/socket.service';
import { chatService } from '@/services/api/chat.service';

export const useChat = (chatId: string) => {
  const dispatch = useDispatch();
  const [isConnected, setIsConnected] = useState(false);

  useEffect(() => {
    // Connect to chat room
    webSocketService.emit('join_chat', { chatId });

    // Listen for messages
    webSocketService.subscribe(`chat.${chatId}.message`, (message) => {
      dispatch(addMessage(message));
    });

    // Listen for typing indicator
    webSocketService.subscribe(`chat.${chatId}.typing`, (data) => {
      dispatch(setTypingStatus(data));
    });

    setIsConnected(true);

    return () => {
      webSocketService.emit('leave_chat', { chatId });
      webSocketService.unsubscribe(`chat.${chatId}.message`);
      webSocketService.unsubscribe(`chat.${chatId}.typing`);
    };
  }, [chatId]);

  const sendMessage = async (content: string) => {
    const message = await chatService.sendMessage(chatId, { content });
    // Message will be received via WebSocket
    return message;
  };

  const startTyping = () => {
    webSocketService.emit('typing_start', { chatId });
  };

  const stopTyping = () => {
    webSocketService.emit('typing_stop', { chatId });
  };

  const uploadFile = async (file: File) => {
    const formData = new FormData();
    formData.append('file', file);
    const message = await chatService.uploadFile(chatId, formData);
    return message;
  };

  const endChat = async () => {
    await chatService.endChat(chatId);
    dispatch(removeChatFromActive(chatId));
  };

  const transferChat = async (agentId: string) => {
    await chatService.transferChat(chatId, agentId);
  };

  return {
    isConnected,
    sendMessage,
    startTyping,
    stopTyping,
    uploadFile,
    endChat,
    transferChat
  };
};
```

---

### 5. Customer Management

#### 5.1 Customer Profile View
**Features:**
- Customer information (name, email, phone, organization)
- Customer statistics (total tickets, total spent, satisfaction score)
- Instance list
- Billing information
- Ticket history
- Activity timeline
- Quick actions (create ticket, start chat, send email)

**Implementation:**
```typescript
// src/pages/customers/CustomerDetailPage/CustomerDetailPage.tsx
import React, { useEffect } from 'react';
import { useParams } from 'react-router-dom';
import { Tabs, TabList, Tab, TabPanel } from '@/components/common/Tabs';
import { CustomerProfile } from '@/components/customer/CustomerProfile';
import { CustomerInstances } from '@/components/customer/CustomerInstances';
import { CustomerBilling } from '@/components/customer/CustomerBilling';
import { CustomerTickets } from '@/components/customer/CustomerTickets';
import { CustomerActivity } from '@/components/customer/CustomerActivity';
import { fetchCustomerById } from '@/store/slices/customer.slice';

export const CustomerDetailPage: React.FC = () => {
  const { customerId } = useParams<{ customerId: string }>();
  const dispatch = useDispatch();
  const { currentCustomer, loading } = useSelector((state: RootState) => state.customer);

  useEffect(() => {
    if (customerId) {
      dispatch(fetchCustomerById(customerId));
    }
  }, [dispatch, customerId]);

  if (loading) return <LoadingOverlay />;
  if (!currentCustomer) return <ErrorState />;

  return (
    <div className="customer-detail-page">
      <CustomerProfile customer={currentCustomer} />

      <Tabs>
        <TabList>
          <Tab>Instances</Tab>
          <Tab>Billing</Tab>
          <Tab>Tickets</Tab>
          <Tab>Activity</Tab>
        </TabList>

        <TabPanel>
          <CustomerInstances customerId={customerId} />
        </TabPanel>

        <TabPanel>
          <CustomerBilling customerId={customerId} />
        </TabPanel>

        <TabPanel>
          <CustomerTickets customerId={customerId} />
        </TabPanel>

        <TabPanel>
          <CustomerActivity customerId={customerId} />
        </TabPanel>
      </Tabs>
    </div>
  );
};
```

---

### 6. Knowledge Base

#### 6.1 Knowledge Base Features
**Features:**
- Article list with categories
- Search articles
- View article
- Create/edit articles (for agents)
- Mark articles as helpful
- Share article link with customer
- Rich text editor with images
- Article versioning

**Implementation:**
```typescript
// src/pages/knowledge-base/KnowledgeBasePage/KnowledgeBasePage.tsx
import React, { useState, useEffect } from 'react';
import { ArticleList } from '@/components/knowledge-base/ArticleList';
import { ArticleSearch } from '@/components/knowledge-base/ArticleSearch';
import { Button } from '@/components/common/Button';
import { fetchArticles } from '@/store/slices/kb.slice';

export const KnowledgeBasePage: React.FC = () => {
  const dispatch = useDispatch();
  const { articles, categories, loading } = useSelector((state: RootState) => state.kb);
  const [searchQuery, setSearchQuery] = useState('');
  const [selectedCategory, setSelectedCategory] = useState<string | null>(null);

  useEffect(() => {
    dispatch(fetchArticles({ search: searchQuery, category: selectedCategory }));
  }, [dispatch, searchQuery, selectedCategory]);

  return (
    <div className="knowledge-base-page">
      <div className="page-header">
        <h1>Knowledge Base</h1>
        <Button onClick={() => navigate('/knowledge-base/create')}>
          Create Article
        </Button>
      </div>

      <ArticleSearch
        value={searchQuery}
        onChange={setSearchQuery}
        placeholder="Search articles..."
      />

      <div className="kb-content">
        <aside className="kb-sidebar">
          <h3>Categories</h3>
          <ul>
            <li
              className={!selectedCategory ? 'active' : ''}
              onClick={() => setSelectedCategory(null)}
            >
              All Articles
            </li>
            {categories.map((category) => (
              <li
                key={category.id}
                className={selectedCategory === category.id ? 'active' : ''}
                onClick={() => setSelectedCategory(category.id)}
              >
                {category.name} ({category.articleCount})
              </li>
            ))}
          </ul>
        </aside>

        <main className="kb-main">
          <ArticleList articles={articles} loading={loading} />
        </main>
      </div>
    </div>
  );
};
```

---

### 7. Response Templates (Canned Responses)

#### 7.1 Template Management
**Features:**
- Create/edit/delete templates
- Template categories
- Template variables ({{customer.name}}, {{ticket.id}}, etc.)
- Quick insert templates in replies
- Template search
- Template statistics (usage count)

**Template Variables:**
- `{{customer.name}}` - Customer name
- `{{customer.email}}` - Customer email
- `{{ticket.id}}` - Ticket ID
- `{{ticket.subject}}` - Ticket subject
- `{{agent.name}}` - Agent name
- `{{organization.name}}` - Organization name
- `{{instance.name}}` - Instance name

**Implementation:**
```typescript
// src/components/template/TemplatePicker/TemplatePicker.tsx
import React, { useState } from 'react';
import { useSelector } from 'react-redux';
import { Modal } from '@/components/common/Modal';
import { Input } from '@/components/common/Input';

interface TemplatePickerProps {
  onSelect: (template: Template) => void;
}

export const TemplatePicker: React.FC<TemplatePickerProps> = ({ onSelect }) => {
  const [isOpen, setIsOpen] = useState(false);
  const [search, setSearch] = useState('');
  const { templates } = useSelector((state: RootState) => state.template);

  const filteredTemplates = templates.filter(template =>
    template.name.toLowerCase().includes(search.toLowerCase()) ||
    template.content.toLowerCase().includes(search.toLowerCase())
  );

  const handleSelect = (template: Template) => {
    onSelect(template);
    setIsOpen(false);
  };

  return (
    <>
      <Button onClick={() => setIsOpen(true)}>
        <TemplateIcon /> Insert Template
      </Button>

      <Modal
        isOpen={isOpen}
        onClose={() => setIsOpen(false)}
        title="Choose Template"
      >
        <Input
          type="text"
          placeholder="Search templates..."
          value={search}
          onChange={(e) => setSearch(e.target.value)}
        />

        <div className="template-list">
          {filteredTemplates.map((template) => (
            <div
              key={template.id}
              className="template-item"
              onClick={() => handleSelect(template)}
            >
              <h4>{template.name}</h4>
              <p>{template.content.substring(0, 100)}...</p>
              <span className="template-category">{template.category}</span>
            </div>
          ))}
        </div>
      </Modal>
    </>
  );
};
```

---

### 8. Team & Performance

#### 8.1 Team Overview
**Features:**
- List all team members
- Agent status (online, away, offline)
- Active tickets per agent
- Performance metrics
- Team chat/collaboration

#### 8.2 Performance Metrics
**Metrics Tracked:**
- Total tickets handled
- Average response time
- Average resolution time
- Customer satisfaction score (CSAT)
- First response time
- Tickets closed per day
- SLA compliance rate

**Implementation:**
```typescript
// src/pages/team/TeamPerformancePage/TeamPerformancePage.tsx
import React, { useEffect } from 'react';
import { AgentList } from '@/components/team/AgentList';
import { AgentStats } from '@/components/team/AgentStats';
import { PerformanceMetrics } from '@/components/analytics/PerformanceMetrics';
import { fetchTeamPerformance } from '@/store/slices/team.slice';

export const TeamPerformancePage: React.FC = () => {
  const dispatch = useDispatch();
  const { agents, stats, loading } = useSelector((state: RootState) => state.team);

  useEffect(() => {
    dispatch(fetchTeamPerformance());
  }, [dispatch]);

  return (
    <div className="team-performance-page">
      <h1>Team Performance</h1>

      <div className="performance-grid">
        <div className="performance-card">
          <h3>Average Response Time</h3>
          <p className="metric-value">{stats.avgResponseTime} minutes</p>
        </div>

        <div className="performance-card">
          <h3>Average Resolution Time</h3>
          <p className="metric-value">{stats.avgResolutionTime} hours</p>
        </div>

        <div className="performance-card">
          <h3>Customer Satisfaction</h3>
          <p className="metric-value">{stats.csat}%</p>
        </div>

        <div className="performance-card">
          <h3>SLA Compliance</h3>
          <p className="metric-value">{stats.slaCompliance}%</p>
        </div>
      </div>

      <AgentList agents={agents} />
      
      <PerformanceMetrics data={stats.performanceData} />
    </div>
  );
};
```

---

### 9. Reports & Analytics

#### 9.1 Available Reports
**Reports:**
1. **Ticket Report**
   - Total tickets by period
   - Tickets by status
   - Tickets by priority
   - Tickets by category

2. **Performance Report**
   - Agent performance comparison
   - Response time trends
   - Resolution time trends
   - SLA compliance

3. **Customer Satisfaction Report**
   - CSAT scores over time
   - Ratings by agent
   - Feedback analysis

4. **Workload Report**
   - Tickets per agent
   - Average handling time
   - Peak hours analysis

---

### 10. Settings

#### 10.1 Personal Settings
**Settings:**
- Profile information
- Change password
- Email signature
- Notification preferences
- Sound preferences
- Keyboard shortcuts
- Language & timezone
- Theme (light/dark)

#### 10.2 Notification Settings
**Notifications:**
- New ticket assigned: ✅ Email, ✅ Browser, ✅ Sound
- New chat message: ✅ Browser, ✅ Sound
- Ticket updated: ✅ Email
- SLA breach warning: ✅ Email, ✅ Browser
- Customer replied: ✅ Browser, ✅ Sound
- Mention in note: ✅ Email, ✅ Browser

---

## Technical Implementation

### 1. Real-time WebSocket Integration

```typescript
// src/services/websocket/socket.service.ts
import io, { Socket } from 'socket.io-client';

class WebSocketService {
  private socket: Socket | null = null;

  connect(token: string): void {
    this.socket = io(process.env.VITE_WS_URL, {
      auth: { token },
      transports: ['websocket']
    });

    this.socket.on('connect', () => {
      console.log('WebSocket connected');
    });

    // Listen for new tickets
    this.socket.on('ticket.created', (ticket) => {
      store.dispatch(addNewTicket(ticket));
      playNotificationSound();
      showBrowserNotification('New Ticket', ticket.subject);
    });

    // Listen for ticket updates
    this.socket.on('ticket.updated', (ticket) => {
      store.dispatch(updateTicket(ticket));
    });

    // Listen for new chat messages
    this.socket.on('chat.message', (message) => {
      store.dispatch(addChatMessage(message));
      playMessageSound();
    });

    // Listen for typing indicator
    this.socket.on('chat.typing', ({ chatId, isTyping }) => {
      store.dispatch(setTyping({ chatId, isTyping }));
    });

    // Listen for agent status changes
    this.socket.on('agent.status', ({ agentId, status }) => {
      store.dispatch(updateAgentStatus({ agentId, status }));
    });
  }

  // Join ticket room
  joinTicket(ticketId: string): void {
    this.socket?.emit('join_ticket', { ticketId });
  }

  // Leave ticket room
  leaveTicket(ticketId: string): void {
    this.socket?.emit('leave_ticket', { ticketId });
  }

  // Join chat room
  joinChat(chatId: string): void {
    this.socket?.emit('join_chat', { chatId });
  }

  // Send typing indicator
  sendTyping(chatId: string, isTyping: boolean): void {
    this.socket?.emit('typing', { chatId, isTyping });
  }

  disconnect(): void {
    this.socket?.disconnect();
  }
}

export const webSocketService = new WebSocketService();
```

### 2. Sound Notifications

```typescript
// src/services/sound/notification.service.ts
class SoundNotificationService {
  private newTicketSound: HTMLAudioElement;
  private newMessageSound: HTMLAudioElement;
  private messageSentSound: HTMLAudioElement;

  constructor() {
    this.newTicketSound = new Audio('/sounds/notification.mp3');
    this.newMessageSound = new Audio('/sounds/notification.mp3');
    this.messageSentSound = new Audio('/sounds/message-sent.mp3');
  }

  playNewTicket(): void {
    const settings = getSoundSettings();
    if (settings.newTicket) {
      this.newTicketSound.play();
    }
  }

  playNewMessage(): void {
    const settings = getSoundSettings();
    if (settings.newMessage) {
      this.newMessageSound.play();
    }
  }

  playMessageSent(): void {
    const settings = getSoundSettings();
    if (settings.messageSent) {
      this.messageSentSound.play();
    }
  }
}

export const soundService = new SoundNotificationService();
```

### 3. Browser Notifications

```typescript
// src/hooks/useNotifications.ts
export const useNotifications = () => {
  const [permission, setPermission] = useState(Notification.permission);

  useEffect(() => {
    if (permission === 'default') {
      Notification.requestPermission().then(setPermission);
    }
  }, []);

  const showNotification = (title: string, body: string, options?: NotificationOptions) => {
    if (permission === 'granted') {
      new Notification(title, {
        body,
        icon: '/logo.svg',
        ...options
      });
    }
  };

  return { showNotification, permission };
};
```

### 4. Keyboard Shortcuts

```typescript
// src/utils/keyboard-shortcuts.ts
export const KEYBOARD_SHORTCUTS = {
  // Navigation
  'g+d': () => navigate('/dashboard'),
  'g+t': () => navigate('/tickets'),
  'g+c': () => navigate('/chat'),
  'g+k': () => navigate('/knowledge-base'),

  // Actions
  'c': () => openCreateTicket(),
  'r': () => focusReply(),
  'Escape': () => closeModal(),
  
  // Ticket actions
  'a': () => assignToMe(),
  's': () => setStatus(),
  'p': () => setPriority(),

  // Search
  '/': () => focusSearch()
};

// src/hooks/useKeyboardShortcuts.ts
export const useKeyboardShortcuts = () => {
  useEffect(() => {
    const handleKeyPress = (e: KeyboardEvent) => {
      const combo = [
        e.ctrlKey && 'Ctrl',
        e.altKey && 'Alt',
        e.shiftKey && 'Shift',
        e.key
      ].filter(Boolean).join('+');

      const action = KEYBOARD_SHORTCUTS[combo];
      if (action) {
        e.preventDefault();
        action();
      }
    };

    window.addEventListener('keydown', handleKeyPress);
    return () => window.removeEventListener('keydown', handleKeyPress);
  }, []);
};
```

---

## Design System

### Color Palette

```css
:root {
  /* Primary */
  --color-primary: #4f46e5;
  --color-primary-hover: #4338ca;

  /* Status Colors */
  --color-open: #3b82f6;
  --color-in-progress: #f59e0b;
  --color-pending: #8b5cf6;
  --color-resolved: #10b981;
  --color-closed: #6b7280;

  /* Priority Colors */
  --color-urgent: #ef4444;
  --color-high: #f59e0b;
  --color-medium: #3b82f6;
  --color-low: #6b7280;

  /* Agent Status */
  --color-online: #10b981;
  --color-away: #f59e0b;
  --color-offline: #6b7280;
}
```

---

## Performance Optimization

### 1. Virtual Scrolling for Ticket Lists
```typescript
import { FixedSizeList } from 'react-window';

const TicketListVirtualized: React.FC = ({ tickets }) => (
  <FixedSizeList
    height={600}
    itemCount={tickets.length}
    itemSize={80}
    width="100%"
  >
    {({ index, style }) => (
      <div style={style}>
        <TicketCard ticket={tickets[index]} />
      </div>
    )}
  </FixedSizeList>
);
```

### 2. Message Optimization
```typescript
// Only load last 50 messages, load more on scroll
const [messages, setMessages] = useState([]);
const [hasMore, setHasMore] = useState(true);

const loadMoreMessages = async () => {
  const olderMessages = await fetchMessages(lastMessageId);
  setMessages([...olderMessages, ...messages]);
};
```

---

## Success Criteria

The support panel is successful when:

1. ✅ Agents can efficiently manage tickets
2. ✅ Real-time chat works smoothly
3. ✅ Notifications (sound + browser) work correctly
4. ✅ Response time is fast (< 100ms for UI interactions)
5. ✅ WebSocket connection is stable with auto-reconnect
6. ✅ Templates system increases agent productivity
7. ✅ Knowledge base is easily searchable
8. ✅ Performance metrics are accurate
9. ✅ No message loss in chat
10. ✅ Works perfectly on desktop and tablet
11. ✅ Keyboard shortcuts work as expected
12. ✅ All integrations with backend API work correctly

---

## Environment Configuration

```env
# .env.local.example

# API Configuration
VITE_API_BASE_URL=https://api.serveratech.cloud/v1
VITE_WS_URL=wss://api.serveratech.cloud

# App Configuration
VITE_APP_NAME=ServeraTech Support
VITE_APP_URL=https://support.serveratech.cloud

# Feature Flags
VITE_ENABLE_CHAT=true
VITE_ENABLE_KB=true
VITE_ENABLE_TEMPLATES=true
VITE_ENABLE_SOUND=true

# Notification Settings
VITE_NOTIFICATION_TIMEOUT=5000
VITE_MAX_FILE_SIZE=10485760

# Build Configuration
VITE_BUILD_TARGET=production
```

---

## Final Instructions for Blackbox AI

Please generate the complete, production-ready support panel following this specification. The code should be:

1. **Complete**: Every file in the structure with full implementation
2. **TypeScript**: Fully typed with strict TypeScript
3. **Real-time**: WebSocket integration for live updates
4. **Modern UI**: Beautiful, efficient interface for support agents
5. **Production-Ready**: Error handling, loading states, edge cases
6. **Performant**: Optimized for handling many tickets/chats
7. **Well-Documented**: Clear comments and documentation
8. **Tested**: Include example tests
9. **Accessible**: WCAG 2.1 AA compliant

**Critical Requirements**:
- Seamless integration with backend API (api.serveratech.cloud)
- Real-time updates via WebSocket for tickets and chat
- Sound and browser notifications
- Rich text editor for replies
- Template system with variables
- Customer information context in every view
- SLA tracking and alerts
- Performance metrics and reports
- Keyboard shortcuts for productivity

**Start with authentication and dashboard**, then build ticket management, chat system, and other features systematically. Ensure all real-time features work correctly and the UI is optimized for support agent workflows.
