# 📘 Penjelasan Lengkap Support Panel ServeraTech Cloud

## 🎯 Ringkasan Support Panel

Ini adalah **Support Panel Super Canggih** khusus untuk **tim support/customer service** yang menangani ticket dan chat dari customers. Panel ini seperti "command center" untuk customer support - mirip dengan Zendesk, Intercom, atau Freshdesk.

**Domain:** support.serveratech.cloud  
**Target User:** Support agents, support managers, team leads  
**Technology:** React.js 18 + TypeScript  
**Deployment:** Vercel  
**Backend API:** api.serveratech.cloud/v1

---

## 🎭 SIAPA YANG PAKAI SUPPORT PANEL?

**Support Agents:**
- Handle customer tickets
- Chat dengan customers
- Resolve technical issues
- Create knowledge base articles

**Support Managers:**
- Monitor team performance
- Assign tickets
- View analytics & reports
- Manage SLA compliance

**Team Leads:**
- Review agent performance
- Train new agents
- Handle escalations

---

## 📦 APA SAJA YANG ADA DI SUPPORT PANEL?

### **Total Fitur:**
- 📁 **150+ files** React components
- 📊 **25+ pages** lengkap
- 💬 **Live Chat** real-time via WebSocket
- 🎫 **Ticket System** lengkap
- 📚 **Knowledge Base** untuk documentasi
- 📝 **Response Templates** (canned responses)
- 📈 **Analytics & Reports** performa tim
- ⚡ **Real-time notifications** (sound + browser)
- ⌨️ **Keyboard shortcuts** untuk produktivitas

---

## 🏗️ STRUKTUR SUPPORT PANEL (Layer by Layer)

### **LAYER 1: AUTHENTICATION** 🔐

#### **1.1 Login System**
**Halaman login khusus untuk support team**

**Features:**
- ✅ Email & Password login
- ✅ Two-Factor Authentication (2FA)
- ✅ Remember Me
- ✅ Auto-logout setelah 30 menit tidak aktif

**Flow Login:**
1. Agent masukkan email & password
2. Kalau benar, cek 2FA
3. Kalau sukses, set status agent = "online"
4. Redirect ke dashboard
5. Connect WebSocket untuk real-time updates

**Agent Status:**
- 🟢 **Online** - Siap terima ticket/chat
- 🟡 **Away** - Break/lunch/meeting
- 🔴 **Offline** - Sudah logout

---

### **LAYER 2: DASHBOARD (Halaman Utama)** 📊

#### **2.1 Support Dashboard**
**Halaman pertama setelah login - overview semua aktivitas**

**Yang Ditampilkan:**

**1. Statistics Cards:**
```
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│ My Open Tickets │ │   Unassigned    │ │  Active Chats   │ │ Avg Response    │
│       12        │ │        8        │ │        3        │ │    2.5 mins     │
└─────────────────┘ └─────────────────┘ └─────────────────┘ └─────────────────┘
```

**2. My Tickets Widget:**
List ticket yang assigned ke agent ini:
- T-12345 - "Cannot access instance" (High Priority)
- T-12346 - "Billing question" (Medium Priority)
- T-12347 - "Need help with backup" (Low Priority)
- Button: View All My Tickets

**3. Unassigned Tickets Widget:**
List ticket yang belum ada yang ambil:
- T-12348 - "Server down!" (URGENT)
- T-12349 - "How to resize VM?" (Medium)
- Button "Take Ticket" untuk claim ticket

**4. Active Chats Widget:**
Live chats yang sedang berlangsung:
- John Doe (Acme Inc) - "Need help with..."
- Jane Smith (XYZ Corp) - "Question about..."
- Button: View All Active Chats

**5. SLA Alerts Widget:**
⚠️ Warning untuk tickets yang mau breach SLA:
- T-12340 - Response due in 15 minutes
- T-12341 - Resolution due in 2 hours

**6. Recent Activity Feed:**
- 10:30 - New ticket created by John Doe
- 10:31 - Ticket T-12345 assigned to you
- 10:32 - Payment received from Acme Inc
- 10:33 - Chat started with Jane Smith

**Real-time Updates:**
Semua widget update otomatis via WebSocket:
- Ada ticket baru → Card "Unassigned" nambah
- Ticket di-assign ke agent → Masuk "My Tickets"
- Customer bales ticket → Notification
- Chat baru masuk → Badge notification + sound

**File:**
```
pages/dashboard/
├── DashboardPage.tsx          → Main dashboard
└── MyPerformancePage.tsx      → Agent's personal stats

components/widgets/
├── MyTickets.tsx              → My assigned tickets
├── UnassignedTickets.tsx      → Tickets need assignment
├── ActiveChats.tsx            → Active chat sessions
├── SlaAlerts.tsx              → SLA breach warnings
└── RecentTickets.tsx          → Recent activity
```

---

### **LAYER 3: TICKET MANAGEMENT** 🎫

#### **3.1 Tickets List Page**
**Halaman untuk manage semua tickets**

**Views (Multiple Tabs):**

**1. All Tickets Tab:**
Semua tickets di sistem (kalau manager/lead)

**2. My Tickets Tab:**
Hanya tickets assigned ke agent ini

**3. Unassigned Tab:**
Tickets yang belum ada yang ambil

**4. By Status Tabs:**
- Open (15 tickets)
- In Progress (8 tickets)
- Pending Customer (5 tickets)
- Resolved (120 tickets)
- Closed (500 tickets)

**Filters (Sidebar):**
```
Status:
☑ Open
☑ In Progress
☐ Pending
☐ Resolved
☐ Closed

Priority:
☐ Urgent
☑ High
☑ Medium
☐ Low

Assigned To:
☐ Me
☐ John Smith
☐ Jane Doe
☐ Unassigned

Tags:
☐ technical
☐ billing
☐ feature-request
☐ bug

Date Range:
[Last 7 Days ▼]

Customer:
[Search customer...]
```

**View Modes:**

**List View:**
```
┌────────────────────────────────────────────────────────────────┐
│ #T-12345 | ⚠️ HIGH | John Doe (Acme Inc)                       │
│ Subject: Cannot access my instance VM-123                      │
│ Status: Open | Created: 2 hours ago | Assigned: You           │
│ [View] [Assign] [Change Status] [...]                         │
├────────────────────────────────────────────────────────────────┤
│ #T-12344 | 🔴 URGENT | Jane Smith (XYZ Corp)                  │
│ Subject: Server is down, urgent help needed!                  │
│ Status: In Progress | Created: 10 mins ago | Assigned: John   │
│ [View] [Assign] [Change Status] [...]                         │
└────────────────────────────────────────────────────────────────┘
```

**Card View:**
```
┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
│ T-12345          │ │ T-12344          │ │ T-12343          │
│ ⚠️ HIGH          │ │ 🔴 URGENT        │ │ 🟢 LOW           │
│                  │ │                  │ │                  │
│ Cannot access... │ │ Server down...   │ │ How to resize... │
│                  │ │                  │ │                  │
│ John Doe         │ │ Jane Smith       │ │ Bob Wilson       │
│ Acme Inc         │ │ XYZ Corp         │ │ ABC Ltd          │
│                  │ │                  │ │                  │
│ Created: 2h ago  │ │ Created: 10m ago │ │ Created: 1d ago  │
│ Assigned: You    │ │ Assigned: John   │ │ Assigned: Jane   │
└──────────────────┘ └──────────────────┘ └──────────────────┘
```

**Actions:**
- **Take Ticket** - Assign ticket ke diri sendiri
- **Assign** - Assign ke agent lain
- **Change Status** - Open → In Progress → Resolved
- **Change Priority** - Low/Medium/High/Urgent
- **Add Tags** - technical, billing, bug, dll
- **Merge Tickets** - Gabung duplicate tickets

**Real-time Updates:**
- Ada ticket baru → Muncul di top list + notification sound
- Status berubah → Badge update otomatis
- Agent lain ambil ticket → Hilang dari "Unassigned"

#### **3.2 Ticket Detail Page**
**Halaman detail untuk handle 1 ticket**

**Layout:**
```
┌─────────────────────────────────────────────────────────────────┐
│ Ticket Header                                                   │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ #T-12345 | "Cannot access my instance VM-123"             │ │
│ │ Status: Open | Priority: High | Created: 2 hours ago      │ │
│ │ Assigned: You | Customer: John Doe (john@acme.com)        │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────┬─────────────────────────────┐
│ Conversation Thread              │ Customer Info Sidebar       │
│ ──────────────────────────────  │ ──────────────────────────  │
│                                  │ 👤 Customer Profile         │
│ 📝 Customer (2 hours ago):       │ Name: John Doe              │
│ ┌────────────────────────────┐   │ Email: john@acme.com        │
│ │ Hi, I cannot access my     │   │ Phone: +1234567890          │
│ │ instance VM-123. When I    │   │ Organization: Acme Inc      │
│ │ try to connect via SSH,    │   │ ──────────────────────────  │
│ │ it times out. Please help! │   │ 💻 Instances (5):           │
│ └────────────────────────────┘   │ • VM-123 (Running) ←        │
│                                  │ • VM-124 (Stopped)          │
│ 💬 You (1 hour ago):             │ • VM-125 (Running)          │
│ ┌────────────────────────────┐   │ ──────────────────────────  │
│ │ Hello John! Let me check   │   │ 💰 Billing:                 │
│ │ that for you. I can see    │   │ Balance: $150.50            │
│ │ VM-123 is running but      │   │ Last Payment: Oct 25        │
│ │ firewall rules might be    │   │ ──────────────────────────  │
│ │ blocking SSH.              │   │ 🎫 Recent Tickets:          │
│ └────────────────────────────┘   │ • T-12340 (Resolved)        │
│                                  │ • T-12335 (Closed)          │
│ 📝 Customer (30 mins ago):       │ • T-12320 (Closed)          │
│ ┌────────────────────────────┐   │ ──────────────────────────  │
│ │ Yes! That fixed it. Thank  │   │ 🏷️ Tags:                    │
│ │ you so much!               │   │ [technical] [ssh] [urgent]  │
│ └────────────────────────────┘   │ ──────────────────────────  │
│                                  │ 📊 Activity Timeline:        │
│ ──────────────────────────────  │ • Created: 10:30 AM         │
│                                  │ • Assigned to You: 10:31    │
│ Reply Box:                       │ • Status → In Progress:     │
│ ┌────────────────────────────┐   │   10:32 AM                  │
│ │ [Templates ▼] [Attach 📎]  │   │ • You replied: 11:00 AM     │
│ │                            │   │ • Customer replied: 11:30   │
│ │ Type your reply here...    │   │                             │
│ │                            │   │                             │
│ │                            │   │                             │
│ └────────────────────────────┘   │                             │
│ ☐ Internal Note (not visible    │                             │
│    to customer)                  │                             │
│                                  │                             │
│ [Send Reply] [Save Draft]        │                             │
└──────────────────────────────────┴─────────────────────────────┘
```

**Features:**

**1. Conversation Thread:**
- Semua messages antara agent & customer
- Scroll to bottom untuk message terbaru
- Auto-scroll saat ada message baru
- Timestamps untuk setiap message
- Avatar customer & agent
- Different styling untuk customer vs agent message

**2. Reply Box:**
- Rich text editor (bold, italic, list, link)
- Attach files (screenshots, logs)
- Insert templates/canned responses
- Emoji picker 😊
- Mention agent lain @john
- Internal notes (checkbox)

**3. Internal Notes:**
Kalau centang "Internal Note":
- Message tidak terlihat customer
- Hanya team support yang bisa lihat
- Useful untuk komunikasi antar agent
- Example: "@john can you help check the firewall?"

**4. Response Templates:**
Button "Templates" → Modal dengan list templates:
```
┌─────────────────────────────────┐
│ Choose Template                 │
├─────────────────────────────────┤
│ [Search templates...]           │
├─────────────────────────────────┤
│ > SSH Connection Issue          │
│   "I can see your instance..."  │
│                                 │
│ > Billing Question              │
│   "Regarding your billing..."   │
│                                 │
│ > How to Resize VM              │
│   "To resize your VM..."        │
└─────────────────────────────────┘
```

Click template → Auto-fill reply box dengan template content

**Variables di Template:**
```
Template: "Hello {{customer.name}}, regarding your instance {{instance.name}}..."

Hasil: "Hello John Doe, regarding your instance VM-123..."
```

**5. Customer Info Sidebar:**
Show semua info customer:
- Profile (nama, email, phone, org)
- Instances (list VMs customer)
- Billing info (balance, last payment)
- Recent tickets (history tickets)
- Tags (technical, billing, urgent)
- Activity timeline

**Quick Actions di Sidebar:**
- [View All Instances] → Redirect ke admin panel
- [View Billing] → Lihat invoice, payments
- [Create New Ticket] → Buat ticket baru untuk customer ini
- [Start Chat] → Mulai live chat

**6. Ticket Actions (Header):**
- **Change Status:**
  - Open → In Progress
  - In Progress → Pending Customer
  - Pending Customer → Resolved
  - Resolved → Closed

- **Change Priority:**
  - Low / Medium / High / Urgent

- **Assign To:**
  - Dropdown list agents
  - Search agent by name

- **Add Tags:**
  - technical, billing, feature-request, bug
  - Custom tags

- **Merge Ticket:**
  - Gabung dengan ticket lain (duplicate)

- **Delete Ticket:**
  - Permanent delete (careful!)

**Real-time Updates:**
Kalau customer reply ticket:
- WebSocket event: `ticket.reply`
- Message muncul di conversation thread
- Notification sound 🔔
- Badge "New Reply" di sidebar
- Browser notification

#### **3.3 Create Ticket Page**
**Form untuk create ticket baru (on behalf of customer)**

**Fields:**
```
Customer: [Search customer by email/name...]

Subject: [Enter ticket subject...]

Priority: [ Low ▼ ]

Category: [ General Support ▼ ]

Description:
┌─────────────────────────────────────┐
│ Describe the issue in detail...    │
│                                     │
│                                     │
│                                     │
└─────────────────────────────────────┘

Tags: [technical] [Add tag...]

Assign To: [ Me ▼ ]

[Create Ticket]
```

**Use Case:**
- Customer call via phone
- Agent create ticket on behalf
- Customer email ke support@
- Agent convert email → ticket

---

### **LAYER 4: LIVE CHAT SYSTEM** 💬

#### **4.1 Chat Interface**
**Real-time chat dengan customers**

**Features:**
- ✅ Live messaging (instant delivery)
- ✅ Typing indicator ("Customer is typing...")
- ✅ File attachments (screenshots, logs)
- ✅ Emoji picker
- ✅ Chat history
- ✅ Multiple simultaneous chats
- ✅ Transfer chat to another agent
- ✅ End chat
- ✅ Auto-save draft messages

**Layout:**
```
┌──────────────────────────────────────────────────────────────────┐
│ Chat Header                                                      │
│ 💬 John Doe (john@acme.com) | Organization: Acme Inc           │
│ Status: Online 🟢 | Started: 10 minutes ago                     │
│ [Transfer to...] [End Chat]                                     │
└──────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────┬────────────────────────────┐
│ Chat Messages                      │ Customer Info Panel        │
│ ────────────────────────────────  │ ──────────────────────────  │
│                                    │ 👤 John Doe                │
│ 👤 Customer (10:30 AM):            │ john@acme.com              │
│ ┌──────────────────────────────┐   │ Acme Inc                   │
│ │ Hi! I need help with my VM   │   │ ──────────────────────────  │
│ └──────────────────────────────┘   │ 💻 Active Instances:       │
│                                    │ • VM-123 (Running)         │
│ 👨‍💼 You (10:31 AM):                │ • VM-124 (Stopped)         │
│ ┌──────────────────────────────┐   │ ──────────────────────────  │
│ │ Hello John! I'd be happy to  │   │ 💰 Balance: $150.50        │
│ │ help. What seems to be the   │   │ Last Payment: Oct 25       │
│ │ issue?                       │   │ ──────────────────────────  │
│ └──────────────────────────────┘   │ 🎫 Recent Tickets:         │
│                                    │ • T-12345 (Open)           │
│ 👤 Customer (10:32 AM):            │ • T-12340 (Resolved)       │
│ ┌──────────────────────────────┐   │ ──────────────────────────  │
│ │ I can't connect to VM-123    │   │ Quick Actions:             │
│ │ via SSH. It keeps timing out │   │ [View Instances]           │
│ └──────────────────────────────┘   │ [View Billing]             │
│                                    │ [Create Ticket]            │
│ 💭 Customer is typing...           │                            │
│                                    │                            │
│ ────────────────────────────────  │                            │
│                                    │                            │
│ Message Input:                     │                            │
│ ┌──────────────────────────────┐   │                            │
│ │ Type your message...         │   │                            │
│ └──────────────────────────────┘   │                            │
│ [😊] [📎] [Templates]   [Send]     │                            │
└────────────────────────────────────┴────────────────────────────┘
```

**Real-time Features:**

**1. Typing Indicator:**
```
Customer starts typing
→ WebSocket event: typing_start
→ Show: "Customer is typing..." (animated dots)

Customer stops typing (5 seconds no input)
→ WebSocket event: typing_stop
→ Hide typing indicator
```

**2. Message Delivery:**
```
Agent types message → Click Send
→ POST /chat/:id/messages
→ WebSocket broadcast ke customer
→ Message appear di chat window
→ Play "message sent" sound 📤
```

**3. Incoming Messages:**
```
Customer sends message
→ WebSocket event: chat.message
→ Message appear di agent screen
→ Play notification sound 🔔
→ If browser tab not active:
  → Show browser notification
  → Badge count ++
```

**4. File Upload:**
```
Agent click 📎 → Choose file
→ Upload ke server
→ Show upload progress bar
→ File appear in chat as attachment
→ Customer can download
```

**Supported Files:**
- Images: jpg, png, gif (preview in chat)
- Documents: pdf, doc, docx, txt
- Logs: .log, .txt
- Max size: 10MB per file

**5. Emoji Picker:**
Click 😊 button → Modal:
```
┌─────────────────────────────┐
│ Emoji Picker                │
│ [Search emoji...]           │
├─────────────────────────────┤
│ 😀 😃 😄 😁 😆 😅 😂 🤣      │
│ 😊 😇 🙂 🙃 😉 😌 😍 🥰     │
│ 😘 😗 😙 😚 😋 😛 😝 😜     │
│ ... more emojis ...         │
└─────────────────────────────┘
```

**6. Templates in Chat:**
Click "Templates" → Quick responses:
```
┌─────────────────────────────┐
│ Quick Responses             │
├─────────────────────────────┤
│ > Greeting                  │
│   "Hello! How can I help?"  │
│                             │
│ > Checking                  │
│   "Let me check that..."    │
│                             │
│ > Thank You                 │
│   "Thank you for waiting!"  │
└─────────────────────────────┘
```

**7. Transfer Chat:**
```
Click "Transfer to..." → Modal:

┌─────────────────────────────┐
│ Transfer Chat to Agent      │
├─────────────────────────────┤
│ Search: [agent name...]     │
│                             │
│ Available Agents:           │
│ 🟢 John Smith (3 chats)     │
│ 🟢 Jane Doe (1 chat)        │
│ 🟡 Bob Wilson (Away)        │
│ 🔴 Alice Brown (Offline)    │
│                             │
│ [Cancel] [Transfer]         │
└─────────────────────────────┘

Transfer success:
→ Customer notification: "You've been transferred to John Smith"
→ Chat move ke John's active chats
→ John gets notification + sound
```

**8. End Chat:**
```
Click "End Chat" → Confirm modal:

"Are you sure you want to end this chat?"
[Cancel] [End Chat]

End chat:
→ Customer notification: "Chat ended. Thank you!"
→ Chat archived
→ Transcript saved
→ Survey link sent to customer (optional)
```

#### **4.2 Active Chats Page**
**View semua active chats**

**Layout:**
```
┌──────────────────────────────────────────────────────┐
│ Active Chats (5)                                     │
├──────────────────────────────────────────────────────┤
│ ┌────────────────────────────────────────────────┐   │
│ │ 💬 John Doe | Acme Inc                         │   │
│ │ Last message: "I can't connect..." (2m ago)    │   │
│ │ [Open Chat]                                    │   │
│ ├────────────────────────────────────────────────┤   │
│ │ 💬 Jane Smith | XYZ Corp                       │   │
│ │ Last message: "Thank you!" (5m ago)            │   │
│ │ [Open Chat]                                    │   │
│ └────────────────────────────────────────────────┘   │
│                                                      │
│ My Active Chats (2) | Team Active Chats (3)         │
└──────────────────────────────────────────────────────┘
```

**Real-time Updates:**
- New chat request → Card muncul di top
- Chat ended → Card hilang
- New message → "Last message" update
- Badge notification untuk unread messages

---

### **LAYER 5: CUSTOMER MANAGEMENT** 👥

#### **5.1 Customers List Page**
**View all customers**

**Table Columns:**
- Customer Name
- Email
- Organization
- Total Instances
- Open Tickets
- Total Spent
- Last Active
- Actions

**Search & Filter:**
- Search by name/email/organization
- Filter by: has open tickets, high spenders

#### **5.2 Customer Detail Page**
**Complete customer profile**

**Tabs:**

**1. Overview Tab:**
```
┌─────────────────────────────────────┐
│ Customer Profile                    │
├─────────────────────────────────────┤
│ Name: John Doe                      │
│ Email: john@acme.com                │
│ Phone: +1234567890                  │
│ Organization: Acme Inc              │
│ Member Since: Jan 2024              │
│                                     │
│ Statistics:                         │
│ • Total Tickets: 25                 │
│ • Open Tickets: 2                   │
│ • Satisfaction Score: 4.8/5.0       │
│ • Total Spent: $5,450               │
│ • Average Response: 5 minutes       │
└─────────────────────────────────────┘
```

**2. Instances Tab:**
List all customer's VMs:
```
┌─────────────────────────────────────┐
│ VM-123 | Running | 2 vCPU, 4GB RAM │
│ VM-124 | Stopped | 4 vCPU, 8GB RAM │
│ VM-125 | Running | 1 vCPU, 2GB RAM │
└─────────────────────────────────────┘

[Quick Action: View in Admin Panel]
```

**3. Billing Tab:**
```
Current Balance: $150.50
Last Payment: $50.00 on Oct 25, 2024

Recent Invoices:
• INV-2024-10 | $50.00 | Paid
• INV-2024-09 | $48.50 | Paid
• INV-2024-08 | $52.00 | Paid
```

**4. Tickets Tab:**
```
All Tickets (25)
┌─────────────────────────────────────┐
│ T-12345 | Open | High | "Cannot..." │
│ T-12340 | Resolved | Medium         │
│ T-12335 | Closed | Low              │
└─────────────────────────────────────┘

Filter: [All] [Open] [Resolved] [Closed]
```

**5. Activity Tab:**
Timeline semua aktivitas:
```
Oct 30, 10:30 AM - Created ticket T-12345
Oct 30, 09:15 AM - Started chat session
Oct 29, 03:45 PM - Logged in
Oct 29, 02:30 PM - Created instance VM-125
Oct 28, 11:20 AM - Payment received: $50.00
```

---

### **LAYER 6: KNOWLEDGE BASE** 📚

#### **6.1 Knowledge Base (KB) Features**
**Internal documentation untuk agents**

**Purpose:**
- Store solutions untuk common issues
- Training materials untuk new agents
- How-to guides
- Troubleshooting steps

**KB Structure:**
```
Categories:
├── Getting Started
│   ├── How to Create an Instance
│   ├── How to Add SSH Keys
│   └── How to Configure Firewall
├── Billing & Payments
│   ├── Understanding Invoices
│   ├── Payment Methods
│   └── Refund Policy
├── Technical Support
│   ├── SSH Connection Issues
│   ├── VM Not Starting
│   └── Disk Full Solutions
└── Network Issues
    ├── Floating IP Configuration
    └── VPN Setup Guide
```

**KB Home Page:**
```
┌────────────────────────────────────────┐
│ Knowledge Base                         │
│ [Search articles...]                   │
├────────────────────────────────────────┤
│ Categories:                            │
│                                        │
│ 📁 Getting Started (12 articles)      │
│ 💰 Billing & Payments (8 articles)    │
│ 🔧 Technical Support (25 articles)    │
│ 🌐 Network Issues (10 articles)       │
│                                        │
│ Popular Articles:                      │
│ 1. How to Reset Password              │
│ 2. SSH Connection Troubleshooting     │
│ 3. Understanding Billing Cycles       │
└────────────────────────────────────────┘
```

**Article Page:**
```
┌────────────────────────────────────────┐
│ SSH Connection Issues                  │
│ Category: Technical Support            │
│ Last Updated: Oct 25, 2024             │
│ Views: 156 | Helpful: 142 (91%)       │
├────────────────────────────────────────┤
│                                        │
│ Problem:                               │
│ Customer cannot connect to instance    │
│ via SSH. Connection times out.         │
│                                        │
│ Common Causes:                         │
│ 1. Firewall blocking port 22          │
│ 2. SSH service not running             │
│ 3. Wrong SSH key                       │
│ 4. Network issues                      │
│                                        │
│ Solution Steps:                        │
│                                        │
│ Step 1: Check Firewall Rules          │
│ - Login to admin panel                 │
│ - Navigate to Instances → Firewall     │
│ - Ensure port 22 is open               │
│ - Add rule: TCP 22 from 0.0.0.0/0     │
│                                        │
│ Step 2: Check SSH Service              │
│ - Login via console                    │
│ - Run: sudo systemctl status ssh       │
│ - If not running: sudo systemctl       │
│   start ssh                            │
│                                        │
│ [More steps...]                        │
│                                        │
│ Related Articles:                      │
│ • Firewall Configuration Guide         │
│ • How to Use VNC Console               │
│                                        │
│ Was this helpful? [👍 Yes] [👎 No]    │
│                                        │
│ [Share Link] [Edit Article]           │
└────────────────────────────────────────┘
```

**Create/Edit Article:**
```
Title: [Enter article title...]

Category: [ Technical Support ▼ ]

Tags: [ssh] [firewall] [connection]

Content:
┌─────────────────────────────────────┐
│ [Bold] [Italic] [List] [Link] [Image] │
├─────────────────────────────────────┤
│ Rich text editor...                 │
│                                     │
│ Type article content here...        │
│                                     │
└─────────────────────────────────────┘

[Save] [Preview] [Publish]
```

**Use in Ticket/Chat:**
Saat reply ticket/chat, agent bisa:
```
Click [📚 KB Articles] button
→ Search KB
→ Select article
→ Insert link ke article di reply
→ Customer dapat link untuk baca

Example reply:
"Please check this guide for SSH troubleshooting:
https://kb.serveratech.cloud/articles/ssh-connection-issues"
```

---

### **LAYER 7: RESPONSE TEMPLATES** 📝

#### **7.1 Canned Responses**
**Pre-written responses untuk hemat waktu**

**Categories:**
```
Greetings
├── Initial Response
├── Follow-up
└── Closing

Technical Support
├── SSH Issues
├── VM Not Starting
├── Disk Full
└── Network Issues

Billing
├── Invoice Questions
├── Payment Confirmation
└── Refund Request

General
├── Thank You
├── Apology
└── Escalation
```

**Template Example:**
```
Name: SSH Connection Issue - Initial Response

Category: Technical Support

Content:
Hello {{customer.name}},

Thank you for contacting ServeraTech Support.

I understand you're experiencing SSH connection 
issues with your instance {{instance.name}}. 

Let me check your instance configuration and 
firewall settings right away.

Could you please confirm:
1. What error message are you seeing?
2. Are you using the correct SSH key?
3. Is this a new instance or was it working before?

I'll investigate and get back to you shortly.

Best regards,
{{agent.name}}
ServeraTech Support Team

──────────────
Used: 45 times
Last Used: 2 hours ago
```

**Variables Available:**
- `{{customer.name}}` - John Doe
- `{{customer.email}}` - john@acme.com
- `{{customer.organization}}` - Acme Inc
- `{{ticket.id}}` - T-12345
- `{{ticket.subject}}` - Cannot access instance
- `{{instance.name}}` - VM-123
- `{{agent.name}}` - Your Name
- `{{date}}` - Oct 30, 2024
- `{{time}}` - 10:30 AM

**Using Templates:**

**In Ticket Reply:**
```
1. Click [Templates] button in reply box
2. Search or browse templates
3. Click template to select
4. Template inserted with variables replaced
5. Edit if needed
6. Send reply
```

**In Live Chat:**
```
1. Click [Templates] button
2. Quick responses appear
3. Click to insert
4. Send immediately or edit first
```

**Creating New Template:**
```
Templates Page → [Create Template]

Name: [Template name...]

Category: [ Technical Support ▼ ]

Shortcut: /ssh-issue
(Type /ssh-issue to quick insert)

Content:
┌─────────────────────────────────────┐
│ Write template content...           │
│                                     │
│ Use {{variables}} for dynamic data  │
└─────────────────────────────────────┘

[Save Template]
```

---

### **LAYER 8: TEAM & PERFORMANCE** 👨‍💼

#### **8.1 Team Page**
**View semua support agents**

**Agent List:**
```
┌────────────────────────────────────────┐
│ 🟢 John Smith                          │
│ Status: Online | Active Tickets: 8     │
│ Active Chats: 2 | Avg Response: 3m     │
│ Today: 15 tickets, 12 chats            │
├────────────────────────────────────────┤
│ 🟢 Jane Doe                            │
│ Status: Online | Active Tickets: 5     │
│ Active Chats: 1 | Avg Response: 2m     │
│ Today: 12 tickets, 8 chats             │
├────────────────────────────────────────┤
│ 🟡 Bob Wilson                          │
│ Status: Away | Active Tickets: 3       │
│ Active Chats: 0 | Last seen: 15m ago   │
│ Today: 8 tickets, 5 chats              │
└────────────────────────────────────────┘
```

**Real-time Status:**
- 🟢 Online - Aktif, siap handle tickets
- 🟡 Away - Break/lunch/meeting
- 🔴 Offline - Sudah logout
- Status update otomatis via WebSocket

#### **8.2 Performance Metrics**
**KPI untuk support team**

**Individual Metrics:**
```
Agent: You
Period: Last 30 Days

┌────────────────────────────────────┐
│ Tickets Handled: 125               │
│ Tickets Closed: 118 (94%)          │
│ Avg Response Time: 2.5 minutes     │
│ Avg Resolution Time: 4.2 hours     │
│ Customer Satisfaction: 4.8/5.0     │
│ SLA Compliance: 96%                │
└────────────────────────────────────┘
```

**Charts:**
- Line chart: Tickets handled per day
- Bar chart: Response time trend
- Pie chart: Tickets by priority
- Area chart: Customer satisfaction trend

**Team Comparison:**
```
Leaderboard (This Month)

1. 🥇 Jane Doe
   - 145 tickets closed
   - 4.9 CSAT
   - 98% SLA compliance

2. 🥈 You
   - 125 tickets closed
   - 4.8 CSAT
   - 96% SLA compliance

3. 🥉 John Smith
   - 115 tickets closed
   - 4.7 CSAT
   - 95% SLA compliance
```

**Performance Goals:**
```
Your Goals vs Actual

Avg Response Time:
Goal: < 5 minutes
Actual: 2.5 minutes ✅ +50%

Tickets Closed/Day:
Goal: 4 tickets
Actual: 4.2 tickets ✅ +5%

Customer Satisfaction:
Goal: > 4.5
Actual: 4.8 ✅ +7%

SLA Compliance:
Goal: > 95%
Actual: 96% ✅ +1%
```

---

### **LAYER 9: REPORTS & ANALYTICS** 📊

#### **9.1 Ticket Reports**
**Analytics tentang tickets**

**Report Options:**
```
Period: [Last 30 Days ▼]

Metrics:
☑ Total Tickets Created
☑ Tickets by Status
☑ Tickets by Priority
☑ Tickets by Category
☑ Average Response Time
☑ Average Resolution Time
☑ First Contact Resolution Rate

Group By: [Day ▼]

[Generate Report]
```

**Report Output:**
```
Ticket Report - October 2024

Summary:
• Total Tickets: 450
• Open: 25 (5.6%)
• In Progress: 18 (4.0%)
• Pending: 12 (2.7%)
• Resolved: 285 (63.3%)
• Closed: 110 (24.4%)

By Priority:
• Urgent: 15 (3.3%)
• High: 85 (18.9%)
• Medium: 245 (54.4%)
• Low: 105 (23.3%)

Performance:
• Avg Response Time: 3.2 minutes
• Avg Resolution Time: 5.8 hours
• First Contact Resolution: 68%
• SLA Compliance: 94%

Charts:
[Line Chart: Tickets Created per Day]
[Pie Chart: Tickets by Status]
[Bar Chart: Response Time Trend]

[Export as PDF] [Export as Excel]
```

#### **9.2 Performance Report**
**Team & individual performance**

**Metrics:**
```
Team Performance - October 2024

Team Size: 5 agents

Overall Metrics:
• Total Tickets Handled: 450
• Avg Response Time: 3.5 minutes
• Avg Resolution Time: 6.2 hours
• Customer Satisfaction: 4.7/5.0
• SLA Compliance: 94%

Top Performers:
1. Jane Doe - 145 tickets, 4.9 CSAT
2. John Smith - 125 tickets, 4.8 CSAT
3. Bob Wilson - 95 tickets, 4.6 CSAT

Areas for Improvement:
• Response time > 5m: 18% of tickets
• SLA breaches: 27 tickets (6%)
• CSAT < 4.0: 35 tickets (7.8%)
```

#### **9.3 Customer Satisfaction Report**
**CSAT scores & feedback**

**Report:**
```
Customer Satisfaction - October 2024

Overall CSAT: 4.7/5.0

Rating Distribution:
⭐⭐⭐⭐⭐ (5 stars): 280 (62.2%)
⭐⭐⭐⭐   (4 stars): 120 (26.7%)
⭐⭐⭐     (3 stars): 35 (7.8%)
⭐⭐       (2 stars): 10 (2.2%)
⭐         (1 star): 5 (1.1%)

By Agent:
• Jane Doe: 4.9 (145 ratings)
• John Smith: 4.8 (125 ratings)
• Bob Wilson: 4.6 (95 ratings)

Positive Feedback Themes:
• "Quick response time"
• "Very helpful"
• "Problem solved"

Negative Feedback Themes:
• "Took too long"
• "Issue not resolved"
• "Had to follow up multiple times"
```

---

### **LAYER 10: SETTINGS** ⚙️

#### **10.1 Personal Settings**
**Agent's personal preferences**

**Profile:**
```
Avatar: [Upload photo]

Name: John Smith
Email: john@serveratech.cloud
Phone: +1234567890
Role: Support Agent
Team: Technical Support

[Update Profile]
```

**Email Signature:**
```
┌─────────────────────────────────────┐
│ Best regards,                       │
│ {{agent.name}}                      │
│ {{agent.role}}                      │
│ ServeraTech Support Team            │
│ support@serveratech.cloud           │
└─────────────────────────────────────┘

[Save Signature]
```

**Status:**
```
Current Status: 🟢 Online

Quick Status Change:
[🟢 Online] [🟡 Away] [🔴 Offline]

Auto-Status:
☑ Set to Away after 10 minutes inactive
☑ Set to Offline when closing browser
```

#### **10.2 Notification Settings**
**Customize notifications**

```
Browser Notifications:
☑ New ticket assigned to me
☑ New chat message
☑ Customer replied to my ticket
☑ Ticket updated
☑ Mention in internal note
☐ Ticket created (unassigned)

Sound Notifications:
☑ New ticket assigned (notification.mp3)
☑ New chat message (message.mp3)
☑ Message sent (sent.mp3)
☐ All notifications

Email Notifications:
☑ Daily summary report
☑ New ticket assigned
☐ Every ticket update
☐ Team announcements

Desktop:
☑ Show browser notifications
   even when tab is not active
☑ Play sound notifications
☑ Badge count on tab title
```

**Sound Preview:**
```
🔔 Notification Sound:
[▶️ Play] [ notification.mp3 ▼]

💬 Message Sound:
[▶️ Play] [ message.mp3 ▼]

📤 Sent Sound:
[▶️ Play] [ sent.mp3 ▼]
```

#### **10.3 Keyboard Shortcuts**
**Productivity shortcuts**

```
Navigation:
g + d → Go to Dashboard
g + t → Go to Tickets
g + c → Go to Chat
g + k → Go to Knowledge Base

Actions:
c → Create new ticket
r → Focus on reply box
a → Assign ticket to me
s → Change status
p → Change priority
/ → Focus on search

Modifiers:
Ctrl+Enter → Send message/reply
Esc → Close modal
Tab → Next field
Shift+Tab → Previous field

[Customize Shortcuts]
```

---

## ⚡ TECHNICAL FEATURES

### **1. Real-time via WebSocket**
**Semua update instant tanpa refresh**

**WebSocket Events:**
```typescript
// New ticket created
socket.on('ticket.created', (ticket) => {
  // Add to unassigned list
  // Play notification sound
  // Show browser notification
});

// Ticket assigned to agent
socket.on('ticket.assigned', (ticket) => {
  // Add to my tickets
  // Notification: "Ticket T-12345 assigned to you"
});

// Customer replied to ticket
socket.on('ticket.reply', (reply) => {
  // Update conversation thread
  // Badge notification
  // Sound notification
});

// New chat message
socket.on('chat.message', (message) => {
  // Add message to chat window
  // Sound notification
  // Badge count++
});

// Typing indicator
socket.on('chat.typing', ({ chatId, isTyping }) => {
  // Show/hide "Customer is typing..."
});

// Agent status changed
socket.on('agent.status', ({ agentId, status }) => {
  // Update agent status badge
});
```

### **2. Sound Notifications**
**Audio alerts untuk events**

**Sounds:**
- 🔔 **New Ticket Sound** - Saat ticket baru masuk
- 💬 **New Message Sound** - Saat chat message masuk
- 📤 **Message Sent Sound** - Konfirmasi message terkirim

**Control:**
- Volume control slider
- Mute/unmute button
- Test sound button
- Custom sound upload (optional)

### **3. Browser Notifications**
**Notifications di desktop**

**Permission Request:**
```
First time load page:
→ Request notification permission
→ "Allow" or "Block"
```

**Notification Types:**
```
🎫 New Ticket Assigned
Title: "New Ticket Assigned"
Body: "T-12345: Cannot access instance"
Click → Open ticket detail

💬 New Chat Message
Title: "New Message from John Doe"
Body: "I can't connect to my VM..."
Click → Open chat window

⚠️ SLA Breach Warning
Title: "SLA Breach Warning"
Body: "Ticket T-12340 due in 15 minutes"
Click → Open ticket
```

**Settings:**
- Enable/disable per event type
- Badge count on browser tab
- Sound on/off

### **4. Keyboard Shortcuts**
**Shortcuts untuk produktivitas**

**Examples:**
```
g+t → Go to Tickets page
g+c → Go to Chat page
c → Create new ticket
r → Focus reply box
Ctrl+Enter → Send message
/ → Focus search bar
Esc → Close modal
```

**Custom Shortcuts:**
Agent bisa customize shortcuts sesuai preference

### **5. Rich Text Editor**
**Editor untuk ticket replies**

**Features:**
- Bold, Italic, Underline
- Bulleted list, Numbered list
- Insert link
- Insert image
- Code block
- Mentions (@john)
- Emoji picker

**Implementation:**
Use library: TinyMCE, Quill, or Draft.js

### **6. File Upload**
**Upload attachments**

**Features:**
- Drag & drop support
- Multiple files
- Image preview
- Upload progress bar
- File type validation
- Size limit: 10MB

**Supported Files:**
- Images: jpg, png, gif
- Documents: pdf, doc, docx, txt
- Logs: .log
- Compressed: zip, tar.gz

---

## 🎨 DESIGN SYSTEM

### **Color Palette:**

**Status Colors:**
```css
--status-open: #3b82f6 (blue)
--status-in-progress: #f59e0b (orange)
--status-pending: #8b5cf6 (purple)
--status-resolved: #10b981 (green)
--status-closed: #6b7280 (gray)
```

**Priority Colors:**
```css
--priority-urgent: #ef4444 (red)
--priority-high: #f59e0b (orange)
--priority-medium: #3b82f6 (blue)
--priority-low: #6b7280 (gray)
```

**Agent Status Colors:**
```css
--agent-online: #10b981 (green)
--agent-away: #f59e0b (orange)
--agent-offline: #6b7280 (gray)
```

### **Typography:**
```
Font: Inter (Google Fonts)
Base size: 14px
Line height: 1.5

Headings:
h1: 24px, 600 weight
h2: 20px, 600 weight
h3: 16px, 600 weight
```

### **Components:**

**Badges:**
```
Status Badge:
• Open → Blue badge
• In Progress → Orange badge
• Resolved → Green badge

Priority Badge:
• Urgent → Red badge with ⚠️ icon
• High → Orange badge
• Medium → Blue badge
• Low → Gray badge
```

**Avatars:**
```
Agent avatar: Circle, 32px diameter
Customer avatar: Circle, 32px diameter
Show initials if no photo
Online indicator: Green dot (8px)
```

---

## 📊 METRICS & KPIs

### **Support Metrics:**

**1. Response Time:**
- **First Response Time** - Waktu dari ticket created sampai first reply
- **Average Response Time** - Rata-rata response time
- **Target:** < 5 minutes

**2. Resolution Time:**
- **Average Resolution Time** - Rata-rata waktu close ticket
- **Target:** < 24 hours

**3. Customer Satisfaction (CSAT):**
- **Rating:** 1-5 stars
- **Target:** > 4.5/5.0

**4. SLA Compliance:**
- **Percentage** tickets yang meet SLA
- **Target:** > 95%

**5. First Contact Resolution (FCR):**
- **Percentage** tickets resolved di first contact
- **Target:** > 60%

**6. Ticket Volume:**
- Total tickets per day/week/month
- Tickets by priority
- Tickets by category

---

## ✅ SUCCESS CRITERIA

Support panel berhasil kalau:

1. ✅ Agents bisa handle tickets dengan efisien
2. ✅ Real-time chat works flawlessly
3. ✅ Notifications (sound + browser) bekerja
4. ✅ Response time cepat (< 100ms UI)
5. ✅ WebSocket connection stable
6. ✅ Templates increase productivity
7. ✅ Knowledge base mudah dicari
8. ✅ Performance metrics akurat
9. ✅ No message loss di chat
10. ✅ Keyboard shortcuts works
11. ✅ File upload/download works
12. ✅ Team collaboration smooth

---

## 💪 WHY THIS SUPPORT PANEL IS POWERFUL?

**1. Real-time Everything:**
- Tickets update instant
- Chat messages delivered immediately
- Notifications real-time
- Status updates live

**2. Productive Features:**
- Templates save time
- Keyboard shortcuts
- Quick actions
- Multi-tab support

**3. Complete Context:**
- Customer info always visible
- Instance details
- Billing information
- Ticket history
- Activity timeline

**4. Team Collaboration:**
- Transfer tickets/chats
- Internal notes
- Mention agents
- Team chat

**5. Smart Features:**
- SLA tracking
- Auto-assignment
- Smart routing
- Performance analytics

**6. Knowledge Base:**
- Internal documentation
- Quick search
- Share with customers
- Easy to update

---

## 🎯 KESIMPULAN

Support panel ini adalah **COMMAND CENTER** lengkap untuk support team. Dengan panel ini, tim support bisa:

✅ Handle tickets efisien  
✅ Chat real-time dengan customers  
✅ Access customer information instantly  
✅ Use templates untuk quick responses  
✅ Search knowledge base  
✅ Track performance metrics  
✅ Collaborate dengan team  
✅ Meet SLA targets  

**INI ADALAH SUPPORT PANEL TINGKAT ENTERPRISE** setara dengan Zendesk, Intercom, atau Freshdesk! 🚀

**Total Estimasi:**
- **Development Time:** 3-4 bulan (dengan team)
- **Complexity:** High
- **Lines of Code:** 40,000+ lines
- **Components:** 80+ components
- **Pages:** 25+ pages

**Technologies:**
- React 18 + TypeScript
- WebSocket (Socket.io)
- Redux Toolkit
- Rich Text Editor
- Sound notifications
- Browser notifications
- File upload
- Real-time chat
