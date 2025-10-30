# 📘 Penjelasan Lengkap Customer Panel (Area) - ServeraTech Cloud
## ✅ REVISI - Sesuai Sistem & Alur yang Benar

## 🎯 Ringkasan Customer Panel

Ini adalah **Customer Panel** yang user-friendly untuk **end-user/customer** yang menggunakan layanan cloud ServeraTech. Panel ini adalah interface sederhana dimana customer bisa mengelola **HANYA resource milik mereka sendiri**.

**Domain:** area.serveratech.cloud  
**Target User:** End customers yang membeli layanan cloud  
**Technology:** React.js 18 + TypeScript  
**Deployment:** Vercel  
**Backend API:** api.serveratech.cloud/v1

**🔑 PRINSIP PENTING:**
- Customer **HANYA** bisa akses **OWN RESOURCES** (instance, network, storage milik sendiri)
- Semua fitur platform **DIKELOLA** oleh **admin.serveratech.cloud** (full control)
- Support diberikan lewat **support.serveratech.cloud** (customer service)
- Permission diatur lewat **IAM/RBAC** di backend API
- Customer **TIDAK BISA** view/manage resources customer lain
- Customer **TIDAK BISA** akses platform settings/admin features

---

## 📦 SCOPE CUSTOMER PANEL

### **Total Fitur:**
- 📁 **100+ files** React components (lebih simple dari admin panel)
- 📊 **20+ pages** focused on customer needs
- 💻 **Own Instance Management** (create, manage, monitor)
- 🌐 **Own Networking** (floating IPs, firewall)
- 💾 **Own Storage** (volumes, snapshots, backups)
- 💰 **Own Billing** (invoices, payments, balance)
- 👥 **Own Organization** (team, projects)
- 📊 **Own Monitoring** (metrics for own instances)
- 🔑 **Own SSH/API Keys**
- 🎫 **Support** (tickets, chat)
- ⚙️ **Own Account** (profile, security, settings)

---

## 🏗️ STRUKTUR CUSTOMER PANEL (Layer by Layer)

### **LAYER 1: AUTHENTICATION** 🔐

#### **1.1 Signup/Registration**
**Halaman pendaftaran customer baru**

**Flow Signup:**
1. Customer buka area.serveratech.cloud
2. Click "Sign Up"
3. Form: Name, Email, Password
4. Submit → API: POST /v1/auth/register
5. Email verification dikirim
6. Click link → Account activated
7. Redirect ke onboarding (opsional)

**Validation:**
- Email unique (belum terdaftar)
- Password strong (min 8 char, uppercase, lowercase, number)
- reCAPTCHA (anti-bot)

**API Endpoint:**
```
POST /v1/auth/register
Body: { name, email, password }
Response: { user, message: "Verification email sent" }
```

#### **1.2 Login**
**Halaman login customer**

**Flow Login:**
1. Customer input email & password
2. Submit → API: POST /v1/auth/login
3. If 2FA enabled → minta kode 6 digit
4. Success → dapat JWT token
5. Token saved to localStorage
6. Redirect ke dashboard

**Security:**
- Rate limiting: max 5 attempts
- Auto lock after 5 failed attempts
- Session timeout: 30 minutes inactivity

**API Endpoint:**
```
POST /v1/auth/login
Body: { email, password }
Response: { access_token, refresh_token, user }
```

#### **1.3 Two-Factor Authentication (2FA)**
**Optional security layer**

**Setup 2FA:**
1. Generate QR code (Google Authenticator)
2. Customer scan QR
3. Verify dengan kode 6 digit
4. Save backup codes

**Login dengan 2FA:**
1. Login normal → minta 2FA code
2. Enter code → validate
3. Success → login

**File:**
```
pages/auth/
├── SignupPage.tsx
├── LoginPage.tsx
├── TwoFactorPage.tsx
├── ForgotPasswordPage.tsx
└── ResetPasswordPage.tsx
```

---

### **LAYER 2: DASHBOARD** 📊

#### **2.1 Customer Dashboard**
**Halaman utama setelah login - overview own resources**

**Yang Ditampilkan:**

**1. Quick Stats (4 cards):**
```
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│ My Instances    │ │ Balance         │ │ This Month Cost │ │ Support Tickets │
│       5         │ │   $127.50       │ │    $45.30       │ │       2         │
│   2 running     │ │   ⚠️ Low balance │ │   ↓ 12% vs last │ │   1 unread      │
└─────────────────┘ └─────────────────┘ └─────────────────┘ └─────────────────┘
```

**2. My Instances Widget:**
```
┌────────────────────────────────────────┐
│ My Instances                  [View All]│
├────────────────────────────────────────┤
│ 🟢 web-server-prod                     │
│    Singapore | 2 vCPU, 4GB RAM        │
│    CPU: 45% | RAM: 60%                 │
│                                        │
│ 🟢 db-server-prod                      │
│    New York | 4 vCPU, 8GB RAM         │
│    CPU: 30% | RAM: 75%                 │
│                                        │
│ 🔴 test-server (Stopped)               │
│    Frankfurt | 1 vCPU, 2GB RAM        │
│                                        │
│ [+ Create New Instance]                │
└────────────────────────────────────────┘
```

**3. Quick Actions:**
```
┌────────────────────────────────────────┐
│ Quick Actions                          │
├────────────────────────────────────────┤
│ [+ Create Instance]                    │
│ [💳 Add Funds]                         │
│ [🎫 Open Support Ticket]               │
│ [📸 Create Snapshot]                   │
└────────────────────────────────────────┘
```

**4. Resource Usage Chart:**
- CPU usage (my instances) - last 7 days
- Network traffic (my instances)
- Storage usage

**5. Cost Overview:**
```
┌────────────────────────────────────────┐
│ This Month's Cost                      │
├────────────────────────────────────────┤
│ Compute:      $28.50                   │
│ Storage:      $12.00                   │
│ Network:       $4.80                   │
│ ────────────────────                   │
│ Total:        $45.30                   │
│                                        │
│ Estimated end of month: $52.00         │
│ [View Detailed Breakdown]              │
└────────────────────────────────────────┘
```

**6. Recent Activities (Own):**
- Instance web-server-prod started (2 mins ago)
- Snapshot created (15 mins ago)
- Payment $50 received (1 hour ago)
- Firewall rule added (2 hours ago)

**API Endpoints:**
```
GET /v1/dashboard/stats        # Own stats only
GET /v1/instances?own=true     # Own instances
GET /v1/billing/balance        # Own balance
GET /v1/billing/usage/current  # Own usage
GET /v1/activities?own=true    # Own activities
```

**Real-time via WebSocket:**
- instance.status_changed (own instances)
- payment.received (own)
- balance.updated (own)

**File:**
```
pages/dashboard/
└── DashboardPage.tsx          → Main customer dashboard

components/widgets/
├── MyInstancesWidget.tsx      → Own instances overview
├── QuickActionsWidget.tsx     → Quick actions
├── CostOverviewWidget.tsx     → Own cost summary
├── BalanceWidget.tsx          → Own balance
└── ActivityFeedWidget.tsx     → Own activities
```

---

### **LAYER 3: INSTANCE MANAGEMENT (Own Instances Only)** 💻

#### **3.1 My Instances Page**
**Melihat HANYA instances milik sendiri**

**Features:**
- ✅ List/Grid view (own instances only)
- ✅ Real-time status updates
- ✅ Search own instances
- ✅ Filter: status, region, project
- ✅ Sort: name, created, cost
- ✅ Bulk actions (own instances)

**List View:**
```
┌──────────────────────────────────────────────────────────────────┐
│ My Instances                             [+ Create Instance]     │
├──────────────────────────────────────────────────────────────────┤
│ [List View] [Grid View]  [Search...]  [Filters ▼]               │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│ 🟢 web-server-prod                      [Actions ▼]             │
│    123.45.67.89 | 2 vCPU, 4GB RAM, 80GB SSD                     │
│    Singapore | Ubuntu 22.04 | Running                           │
│    Created: Oct 15, 2025 | Cost: $20/month                      │
│    CPU: 45% | RAM: 60%                                          │
│                                                                  │
├──────────────────────────────────────────────────────────────────┤
│ 🟢 db-server-prod                       [Actions ▼]             │
│    123.45.67.90 | 4 vCPU, 8GB RAM, 160GB SSD                    │
│    New York | Ubuntu 22.04 | Running                            │
│    Created: Oct 10, 2025 | Cost: $40/month                      │
│    CPU: 30% | RAM: 75%                                          │
│                                                                  │
├──────────────────────────────────────────────────────────────────┤
│ 🔴 test-server                          [Actions ▼]             │
│    123.45.67.91 | 1 vCPU, 2GB RAM, 40GB SSD                     │
│    Frankfurt | Debian 11 | Stopped                              │
│    Created: Oct 5, 2025 | Cost: $0 (stopped)                    │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

**Per-Instance Actions:**
- 🟢 Start (if stopped)
- 🔴 Stop (if running)
- 🔄 Reboot
- 🖥️ Console (VNC)
- 📸 Snapshot
- 🔧 Resize
- 🔄 Rebuild
- ⚙️ Settings
- 🗑️ Delete

**Bulk Actions:**
- Start selected
- Stop selected
- Delete selected

**API Endpoints:**
```
GET /v1/instances?owner=me       # List own instances
POST /v1/instances/:id/start     # Start own instance
POST /v1/instances/:id/stop      # Stop own instance
POST /v1/instances/:id/reboot    # Reboot own instance
DELETE /v1/instances/:id         # Delete own instance
```

**Permission Check:**
Backend akan cek apakah instance milik user yang login:
```javascript
// Backend middleware
if (instance.user_id !== req.user.id) {
  return res.status(403).json({ error: 'Forbidden' });
}
```

#### **3.2 Create Instance Wizard**
**Multi-step wizard untuk create instance baru**

**Step 1: Choose Region**
```
┌────────────────────────────────────────────────────────────┐
│ Select Region                                              │
├────────────────────────────────────────────────────────────┤
│ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐       │
│ │  Singapore   │ │   New York   │ │  Frankfurt   │       │
│ │  SGP1        │ │   NYC3       │ │   FRA1       │       │
│ │  Latency:    │ │  Latency:    │ │  Latency:    │       │
│ │  12ms ✅     │ │  185ms       │ │  145ms       │       │
│ │  [Selected]  │ │   [Select]   │ │   [Select]   │       │
│ └──────────────┘ └──────────────┘ └──────────────┘       │
└────────────────────────────────────────────────────────────┘
```

**Step 2: Choose Plan**
```
┌────────────────────────────────────────────────────────────┐
│ Select Plan                                                │
├────────────────────────────────────────────────────────────┤
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐         │
│ │  Basic      │ │  Standard   │ │  Premium    │ 🔥      │
│ │  1 vCPU     │ │  2 vCPU     │ │  4 vCPU     │         │
│ │  2GB RAM    │ │  4GB RAM    │ │  8GB RAM    │         │
│ │  50GB SSD   │ │  80GB SSD   │ │  160GB SSD  │         │
│ │  $10/month  │ │  $20/month  │ │  $40/month  │         │
│ │  [Select]   │ │  [Selected] │ │  [Select]   │         │
│ └─────────────┘ └─────────────┘ └─────────────┘         │
└────────────────────────────────────────────────────────────┘
```

**Step 3: Choose Operating System**
```
┌────────────────────────────────────────────────────────────┐
│ Select Operating System                                    │
├────────────────────────────────────────────────────────────┤
│ [Distributions] [One-Click Apps] [My Snapshots]            │
├────────────────────────────────────────────────────────────┤
│ ● Ubuntu 22.04 LTS (Recommended) ✅                        │
│ ○ Ubuntu 24.04 LTS                                        │
│ ○ Debian 12                                               │
│ ○ CentOS Stream 9                                         │
│ ○ Windows Server 2022 (+$15/month)                        │
└────────────────────────────────────────────────────────────┘
```

**Step 4: SSH Keys**
```
┌────────────────────────────────────────────────────────────┐
│ Authentication                                             │
├────────────────────────────────────────────────────────────┤
│ SSH Keys (Recommended)                                     │
│ ☑ my-laptop-key                                           │
│ ☑ work-desktop-key                                        │
│ [+ Add New SSH Key]                                       │
│                                                            │
│ Or set root password:                                      │
│ Password: [••••••••] [Generate]                           │
└────────────────────────────────────────────────────────────┘
```

**Step 5: Additional Options**
```
┌────────────────────────────────────────────────────────────┐
│ Additional Options                                         │
├────────────────────────────────────────────────────────────┤
│ Hostname: [web-server-prod-3                          ]   │
│ Project: [Production ▼]                                   │
│ Tags: [web, nginx                                     ]   │
│                                                            │
│ Backups:                                                   │
│ ☑ Enable automatic backups (+$4/month)                    │
│   Frequency: [Weekly ▼]                                   │
│                                                            │
│ IPv6:                                                      │
│ ☑ Enable IPv6                                             │
└────────────────────────────────────────────────────────────┘
```

**Step 6: Review & Create**
```
┌────────────────────────────────────────────────────────────┐
│ Review Your Configuration                                  │
├────────────────────────────────────────────────────────────┤
│ Region: Singapore (SGP1)                                   │
│ Plan: 2 vCPU, 4GB RAM, 80GB SSD                           │
│ Image: Ubuntu 22.04 LTS                                    │
│ SSH Keys: 2 keys                                           │
│ Backups: Enabled (+$4/month)                               │
│                                                            │
│ ────────────────────────────────────────────               │
│ Monthly Cost: $24.00                                       │
│ Current Balance: $127.50 ✅                                │
│                                                            │
│ [← Back]                         [Create Instance →]      │
└────────────────────────────────────────────────────────────┘
```

**API Endpoint:**
```
POST /v1/instances
Body: {
  region: "sgp1",
  plan_id: "standard-2",
  image_id: "ubuntu-22.04",
  ssh_key_ids: [1, 2],
  hostname: "web-server-prod-3",
  project_id: 5,
  tags: ["web", "nginx"],
  enable_backups: true,
  enable_ipv6: true
}
Response: { instance, message: "Instance is being created" }
```

**Permission Check:**
- Check user quota (max instances)
- Check balance (sufficient funds)
- Check permission: `instances.create`

#### **3.3 Instance Detail Page**
**Detail lengkap 1 instance - control panel own instance**

**Tabs:**
1. Overview
2. Monitoring
3. Networking
4. Storage
5. Snapshots
6. Console
7. Settings
8. Activity

**TAB 1: Overview**
```
┌────────────────────────────────────────────────────────────┐
│ web-server-prod-1                      [⚙️ Actions ▼]     │
│ 🟢 Running | Singapore                                     │
├────────────────────────────────────────────────────────────┤
│ [Start] [Stop] [Reboot] [Console] [Snapshot] [Resize]     │
├────────────────────────────────────────────────────────────┤
│                                                            │
│ Instance Information                                       │
│ Status:       🟢 Running                                   │
│ Uptime:       15 days, 4 hours                             │
│ IP Address:   123.45.67.89      [Copy]                     │
│ Private IP:   10.0.1.5          [Copy]                     │
│ Hostname:     web-server-prod-1                            │
│ Created:      Oct 15, 2025                                 │
│                                                            │
│ Compute                                                    │
│ vCPU:         2 cores                                      │
│ RAM:          4GB                                          │
│ Disk:         80GB SSD                                     │
│                                                            │
│ Current Usage                                              │
│ CPU:    45%  ▓▓▓▓▓░░░░░                                   │
│ RAM:    60%  ▓▓▓▓▓▓░░░░                                   │
│ Disk:   35%  ▓▓▓░░░░░░░                                   │
│                                                            │
│ Cost This Month: $18.50 / $20.00                           │
└────────────────────────────────────────────────────────────┘
```

**TAB 2: Monitoring**
```
┌────────────────────────────────────────────────────────────┐
│ Resource Monitoring              [1h] [6h] [24h] [7d] [30d]│
├────────────────────────────────────────────────────────────┤
│                                                            │
│ CPU Usage (%)                                              │
│ [Interactive Line Chart]                                   │
│ Current: 45% | Avg: 38% | Peak: 82%                        │
│                                                            │
│ Memory Usage (GB)                                          │
│ [Interactive Line Chart]                                   │
│ Current: 2.4GB | Avg: 2.1GB | Peak: 3.2GB                  │
│                                                            │
│ Network Traffic (Mbps)                                     │
│ [Interactive Line Chart]                                   │
│ In: 12.5 Mbps | Out: 8.3 Mbps                              │
│                                                            │
│ Disk I/O (MB/s)                                            │
│ [Interactive Line Chart]                                   │
│ Read: 25 MB/s | Write: 18 MB/s                             │
└────────────────────────────────────────────────────────────┘
```

**API Endpoints:**
```
GET /v1/instances/:id              # Get own instance
GET /v1/instances/:id/metrics      # Get metrics
POST /v1/instances/:id/start       # Start instance
POST /v1/instances/:id/stop        # Stop instance
POST /v1/instances/:id/reboot      # Reboot instance
```

**Permission:** Backend verify `instance.user_id === req.user.id`

**File:**
```
pages/instances/
├── InstancesPage.tsx              → List own instances
├── InstanceDetailPage.tsx         → Instance detail with tabs
└── CreateInstanceWizard.tsx       → Multi-step create

components/features/instances/
├── InstanceList/
│   ├── InstanceTable.tsx          → Table view
│   ├── InstanceCard.tsx           → Card view
│   └── InstanceFilters.tsx        → Filters
├── InstanceDetail/
│   ├── OverviewTab.tsx
│   ├── MonitoringTab.tsx
│   ├── NetworkingTab.tsx
│   ├── StorageTab.tsx
│   ├── SnapshotsTab.tsx
│   ├── ConsoleTab.tsx             → VNC console
│   ├── SettingsTab.tsx
│   └── ActivityTab.tsx
└── CreateWizard/
    ├── RegionStep.tsx
    ├── PlanStep.tsx
    ├── ImageStep.tsx
    ├── AuthStep.tsx
    ├── OptionsStep.tsx
    └── ReviewStep.tsx
```

---

### **LAYER 4: NETWORKING (Own Networks Only)** 🌐

#### **4.1 Floating IPs**
**Manage own floating IPs**

**List View:**
```
┌────────────────────────────────────────────────────────────┐
│ My Floating IPs                   [+ Reserve IP]           │
├────────────────────────────────────────────────────────────┤
│ 🌐 45.67.89.123                                            │
│    Assigned: web-server-prod                               │
│    Region: Singapore                                       │
│    Cost: $4/month                                          │
│    [Unassign] [Delete]                                     │
│                                                            │
│ 🌐 45.67.89.124                                            │
│    Unassigned                                              │
│    Region: Singapore                                       │
│    [Assign to Instance ▼] [Delete]                         │
└────────────────────────────────────────────────────────────┘
```

**API Endpoints:**
```
GET /v1/floating-ips?owner=me          # Own floating IPs
POST /v1/floating-ips                  # Reserve new IP
POST /v1/floating-ips/:id/assign       # Assign to own instance
DELETE /v1/floating-ips/:id            # Delete own IP
```

#### **4.2 Firewalls**
**Manage own firewall rules**

**List View:**
```
┌────────────────────────────────────────────────────────────┐
│ My Firewalls                      [+ Create Firewall]      │
├────────────────────────────────────────────────────────────┤
│ 🔥 web-servers                                             │
│    Applied to: 2 instances                                 │
│    Rules: 4 inbound, 1 outbound                            │
│    • Allow TCP 22, 80, 443                                 │
│    • Deny all other                                        │
│    [Edit Rules] [Apply to Instances] [Delete]              │
└────────────────────────────────────────────────────────────┘
```

---

### **LAYER 5: STORAGE (Own Storage Only)** 💾

#### **5.1 Volumes**
**Own block storage volumes**

```
┌────────────────────────────────────────────────────────────┐
│ My Volumes                        [+ Create Volume]        │
├────────────────────────────────────────────────────────────┤
│ 📦 data-volume-1                                           │
│    Size: 500GB SSD                                         │
│    Attached: web-server-prod                               │
│    Used: 180GB (36%)                                       │
│    Cost: $50/month                                         │
│    [Detach] [Resize] [Snapshot] [Delete]                   │
└────────────────────────────────────────────────────────────┘
```

#### **5.2 Snapshots**
**Own snapshots**

```
┌────────────────────────────────────────────────────────────┐
│ My Snapshots                      [+ Create Snapshot]      │
├────────────────────────────────────────────────────────────┤
│ 📸 backup-before-update                                    │
│    Source: web-server-prod                                 │
│    Size: 28GB                                              │
│    Created: Oct 28, 2025                                   │
│    Cost: $2.80/month                                       │
│    [Restore] [Create Instance] [Delete]                    │
└────────────────────────────────────────────────────────────┘
```

**API Endpoints:**
```
GET /v1/volumes?owner=me               # Own volumes
GET /v1/snapshots?owner=me             # Own snapshots
POST /v1/snapshots                     # Create snapshot (own instance)
```

---

### **LAYER 6: BILLING (Own Billing Only)** 💰

#### **6.1 Billing Overview**
**Own billing information**

**Sections:**

**1. Balance Card:**
```
┌────────────────────────────────────────┐
│ Current Balance                        │
│ $127.50                                │
│ ⚠️ Running low                         │
│ [Add Funds]                            │
└────────────────────────────────────────┘
```

**2. This Month Usage:**
```
┌────────────────────────────────────────┐
│ October 2025                           │
│ Current: $45.30                        │
│ Estimated: $52.00                      │
│                                        │
│ Breakdown:                             │
│ • Compute:  $28.50                     │
│ • Storage:  $12.00                     │
│ • Network:   $4.80                     │
│                                        │
│ [View Details]                         │
└────────────────────────────────────────┘
```

**3. Cost by Resource:**
```
┌────────────────────────────────────────┐
│ Top Resources                          │
├────────────────────────────────────────┤
│ web-server-prod      $20.00            │
│ db-server-prod       $40.00            │
│ data-volume-1        $50.00            │
│ Floating IP           $4.00            │
└────────────────────────────────────────┘
```

#### **6.2 Invoices**
**Own invoices only**

```
┌────────────────────────────────────────────────────────────┐
│ My Invoices                                                │
├────────────────────────────────────────────────────────────┤
│ #INV-2025-10-001                         ✅ Paid           │
│ Oct 1 - Oct 31, 2025                                      │
│ Amount: $52.30                                            │
│ Paid: Oct 2, 2025                                         │
│ [View] [Download PDF]                                     │
│                                                            │
│ #INV-2025-09-001                         ✅ Paid           │
│ Sep 1 - Sep 30, 2025                                      │
│ Amount: $48.75                                            │
│ [View] [Download PDF]                                     │
└────────────────────────────────────────────────────────────┘
```

#### **6.3 Payment Methods**
**Manage own payment methods**

```
┌────────────────────────────────────────────────────────────┐
│ Payment Methods                  [+ Add Payment Method]    │
├────────────────────────────────────────────────────────────┤
│ 💳 •••• •••• •••• 4242              ✅ Default             │
│    Visa | Expires: 12/2027                                │
│    [Set Default] [Remove]                                 │
│                                                            │
│ 💳 •••• •••• •••• 1234                                     │
│    Mastercard | Expires: 06/2026                          │
│    [Set Default] [Remove]                                 │
└────────────────────────────────────────────────────────────┘
```

**API Endpoints:**
```
GET /v1/billing/balance                # Own balance
GET /v1/billing/invoices               # Own invoices
GET /v1/billing/usage                  # Own usage
GET /v1/billing/payment-methods        # Own payment methods
POST /v1/billing/payment-methods       # Add payment method
POST /v1/billing/top-up                # Add funds
```

**Permission:** All billing endpoints automatically filtered by `user_id`

---

### **LAYER 7: ORGANIZATION (Own Organization Only)** 👥

#### **7.1 My Organization**
**Manage own organization**

```
┌────────────────────────────────────────────────────────────┐
│ Organization Settings                                      │
├────────────────────────────────────────────────────────────┤
│ Name:         [Acme Inc.                              ]   │
│ Type:         [Business ▼]                                │
│ Email:        [billing@acme.com                       ]   │
│                                                            │
│ [Save Changes]                                            │
└────────────────────────────────────────────────────────────┘
```

#### **7.2 Team Members**
**Manage own team (if owner/admin of organization)**

```
┌────────────────────────────────────────────────────────────┐
│ Team Members                           [+ Invite Member]   │
├────────────────────────────────────────────────────────────┤
│ 👤 John Doe (You)                            Owner         │
│    john@acme.com                                          │
│                                                            │
│ 👤 Jane Smith                                Member        │
│    jane@acme.com                                          │
│    [Change Role] [Remove]                                 │
└────────────────────────────────────────────────────────────┘
```

#### **7.3 Projects**
**Organize own resources into projects**

```
┌────────────────────────────────────────────────────────────┐
│ My Projects                       [+ Create Project]       │
├────────────────────────────────────────────────────────────┤
│ 📁 Production                                              │
│    Resources: 3 instances, 2 volumes                       │
│    Cost: $38.50/month                                      │
│    [View] [Settings]                                       │
│                                                            │
│ 📁 Development                                             │
│    Resources: 2 instances                                  │
│    Cost: $6.80/month                                       │
│    [View] [Settings]                                       │
└────────────────────────────────────────────────────────────┘
```

**API Endpoints:**
```
GET /v1/organizations/me               # Own organization
GET /v1/organizations/me/members       # Own team members
POST /v1/organizations/me/invite       # Invite to own org
GET /v1/projects?owner=me              # Own projects
```

---

### **LAYER 8: MONITORING (Own Resources Only)** 📊

#### **8.1 Monitoring Dashboard**
**Monitor own resources**

```
┌────────────────────────────────────────────────────────────┐
│ My Resources Monitoring                                    │
├────────────────────────────────────────────────────────────┤
│ Total CPU (All instances): 42%                             │
│ Total RAM (All instances): 58%                             │
│                                                            │
│ [Chart: Aggregate CPU]                                     │
│ [Chart: Aggregate RAM]                                     │
│ [Chart: Network Traffic]                                   │
└────────────────────────────────────────────────────────────┘
```

#### **8.2 Alerts**
**Create alerts for own resources**

```
┌────────────────────────────────────────────────────────────┐
│ My Alerts                         [+ Create Alert]         │
├────────────────────────────────────────────────────────────┤
│ ⚠️ High CPU on web-server-prod                             │
│    Triggered: Oct 30, 11:30 AM                             │
│    CPU > 80% for 5 minutes                                 │
│    [View] [Acknowledge]                                    │
└────────────────────────────────────────────────────────────┘
```

**API Endpoints:**
```
GET /v1/monitoring/metrics?resources=own   # Own metrics
GET /v1/alerts?owner=me                    # Own alerts
POST /v1/alerts                            # Create alert (own resources)
```

---

### **LAYER 9: SSH KEYS & API ACCESS** 🔑

#### **9.1 SSH Keys**
**Manage own SSH keys**

```
┌────────────────────────────────────────────────────────────┐
│ My SSH Keys                        [+ Add SSH Key]         │
├────────────────────────────────────────────────────────────┤
│ 🔑 my-laptop-key                                           │
│    Type: RSA 4096                                          │
│    Fingerprint: d3:9b:15:...                               │
│    Added: Oct 15, 2025                                     │
│    Used by: 3 instances                                    │
│    [Delete]                                                │
└────────────────────────────────────────────────────────────┘
```

#### **9.2 API Keys**
**Generate own API keys**

```
┌────────────────────────────────────────────────────────────┐
│ My API Keys                        [+ Create API Key]      │
├────────────────────────────────────────────────────────────┤
│ 🔐 production-automation                                   │
│    Key: sk_**********************... [Reveal]              │
│    Scopes: instances:*, volumes:*                          │
│    Created: Oct 15, 2025                                   │
│    Last Used: Oct 30, 11:00 AM                             │
│    [Regenerate] [Revoke]                                   │
└────────────────────────────────────────────────────────────┘
```

**API Endpoints:**
```
GET /v1/ssh-keys                       # Own SSH keys
POST /v1/ssh-keys                      # Add SSH key
GET /v1/api-keys                       # Own API keys
POST /v1/api-keys                      # Generate API key
```

---

### **LAYER 10: SUPPORT** 🎫

#### **10.1 Support Tickets**
**Create and view own tickets**

```
┌────────────────────────────────────────────────────────────┐
│ My Support Tickets                [+ Create Ticket]        │
├────────────────────────────────────────────────────────────┤
│ #T-12345  ⚠️ High                    Open                  │
│ Cannot SSH into instance                                   │
│ Created: Oct 30, 09:30 AM                                  │
│ Last reply: Oct 30, 11:15 AM                               │
│ 🔴 2 new replies from support                              │
│ [View & Reply]                                             │
│                                                            │
│ #T-12340  🟢 Normal                  Resolved              │
│ Question about billing                                     │
│ Created: Oct 28, 03:00 PM                                  │
│ Resolved: Oct 29, 10:00 AM                                 │
│ [View]                                                     │
└────────────────────────────────────────────────────────────┘
```

#### **10.2 Live Chat**
**Chat dengan support team**

```
┌────────────────────────────────────────┐
│ 💬 Live Chat                  [━] [×]  │
├────────────────────────────────────────┤
│ [Support Agent] 11:30 AM               │
│ Hi! How can I help?                    │
│                                        │
│                    [You] 11:31 AM      │
│           Can't SSH to my instance     │
│                                        │
│ [Support Agent] 11:32 AM               │
│ Let me check...                        │
│                                        │
│ 💬 Agent is typing...                  │
├────────────────────────────────────────┤
│ Type message...             [📎] [➤]   │
└────────────────────────────────────────┘
```

**API Endpoints:**
```
GET /v1/support/tickets?owner=me       # Own tickets
POST /v1/support/tickets               # Create ticket
GET /v1/support/tickets/:id            # Own ticket detail
POST /v1/support/tickets/:id/reply     # Reply to own ticket
```

**Permission:** Customer hanya bisa lihat/reply ticket sendiri

---

### **LAYER 11: ACCOUNT SETTINGS** ⚙️

#### **11.1 Profile Settings**
**Own profile**

```
┌────────────────────────────────────────────────────────────┐
│ Profile Settings                                           │
├────────────────────────────────────────────────────────────┤
│ Name:     [John Doe                                   ]   │
│ Email:    [john@example.com                           ]   │
│           ✅ Verified                                      │
│ Phone:    [+1 234 567 8900                            ]   │
│ Timezone: [UTC-8 (Pacific Time) ▼]                        │
│                                                            │
│ [Save Changes]                                            │
└────────────────────────────────────────────────────────────┘
```

#### **11.2 Security Settings**
**Own security**

```
┌────────────────────────────────────────────────────────────┐
│ Security Settings                                          │
├────────────────────────────────────────────────────────────┤
│ Password                                                   │
│ Last changed: Oct 1, 2025                                  │
│ [Change Password]                                          │
│                                                            │
│ Two-Factor Authentication                                  │
│ Status: ✅ Enabled                                         │
│ Method: Authenticator App                                  │
│ [Disable 2FA] [View Backup Codes]                         │
│                                                            │
│ Active Sessions                                            │
│ 💻 Chrome on MacOS (Current)                              │
│    IP: 123.45.67.89 | Just now                            │
│                                                            │
│ 📱 Mobile App on iOS                                       │
│    IP: 123.45.67.90 | 2 hours ago                         │
│    [Revoke]                                                │
│                                                            │
│ [Revoke All Other Sessions]                               │
└────────────────────────────────────────────────────────────┘
```

#### **11.3 Notification Preferences**
**Own notification settings**

```
┌────────────────────────────────────────────────────────────┐
│ Notification Preferences                                   │
├────────────────────────────────────────────────────────────┤
│ Email Notifications:                                       │
│ ☑ Instance status changes                                  │
│ ☑ Billing updates                                          │
│ ☑ Security alerts                                          │
│ ☑ Support ticket updates                                   │
│ ☐ Product announcements                                    │
│                                                            │
│ SMS Notifications:                                         │
│ ☑ Critical alerts only                                     │
│                                                            │
│ [Save Preferences]                                         │
└────────────────────────────────────────────────────────────┘
```

**API Endpoints:**
```
GET /v1/users/me                       # Own profile
PUT /v1/users/me                       # Update profile
PUT /v1/users/me/password              # Change password
POST /v1/users/me/2fa/enable           # Enable 2FA
GET /v1/users/me/sessions              # Own sessions
```

---

## 🔄 INTEGRASI DENGAN SISTEM YANG ADA

### **1. Integrasi dengan Backend API**

**Authentication:**
```javascript
// Customer login
POST /v1/auth/login
Body: { email, password }
Response: { access_token, refresh_token, user }

// Setiap request harus include token
Headers: { Authorization: "Bearer <access_token>" }
```

**Authorization via IAM:**
```javascript
// Backend middleware check permission
async function checkPermission(req, res, next) {
  const user = req.user; // from JWT
  const resource = await getResource(req.params.id);
  
  // Check if resource belongs to user
  if (resource.user_id !== user.id) {
    return res.status(403).json({ error: 'Forbidden' });
  }
  
  // Check permission
  if (!user.hasPermission('instances.manage')) {
    return res.status(403).json({ error: 'No permission' });
  }
  
  next();
}
```

### **2. Integrasi dengan Admin Panel**

Customer panel **TIDAK** direct integration dengan admin panel.
Admin panel bisa:
- View ALL customer data
- Manage customer accounts
- Suspend customer
- Adjust customer balance
- View customer instances

Customer panel **TIDAK BISA** akses admin features.

### **3. Integrasi dengan Support Panel**

**Flow Ticket:**
```
Customer (area.serveratech.cloud)
  → Create ticket
  → API: POST /v1/support/tickets
  
Support Agent (support.serveratech.cloud)
  → Receive notification
  → View ticket
  → Can view customer context (read-only)
  → Reply to customer
  
Customer (area.serveratech.cloud)
  → Receive notification
  → View reply
  → Can reply back
```

**Live Chat:**
```
Customer → Connect WebSocket
Support Agent → Receive chat notification
Support Agent → Reply
Customer → Receive message real-time
```

### **4. Real-time via WebSocket**

**Customer-specific events:**
```javascript
// Connect WebSocket with JWT
const socket = io('wss://api.serveratech.cloud', {
  auth: { token: accessToken }
});

// Subscribe to own events
socket.on('instance.status_changed', (data) => {
  if (data.user_id === currentUser.id) {
    // Update UI for own instance
  }
});

socket.on('payment.received', (data) => {
  if (data.user_id === currentUser.id) {
    // Update balance
  }
});

socket.on('ticket.reply', (data) => {
  if (data.user_id === currentUser.id) {
    // Show new reply notification
  }
});
```

---

## 📊 FITUR COMPARISON

| Fitur | Admin Panel | Support Panel | Customer Panel |
|-------|-------------|---------------|----------------|
| **Login** | Admin credentials | Support credentials | Customer signup/login |
| **Dashboard** | Platform-wide stats | Support team stats | Own resources stats |
| **Instances** | View ALL instances | View for support | View/manage OWN only |
| **Create Instance** | For any user | NO | For self only |
| **Users** | Manage ALL users | View for support | View own profile |
| **Organizations** | Manage ALL orgs | View for support | Manage own org |
| **Billing** | View ALL billing | View for support | View/manage own |
| **Nodes** | Full management | NO ACCESS | NO ACCESS |
| **Products** | Create/edit | NO ACCESS | View/purchase |
| **Settings** | Platform settings | Team settings | Account settings |
| **Support** | View all tickets | Manage tickets | Create own tickets |
| **Analytics** | Platform-wide | Team performance | Own usage |
| **Permissions** | Full control | Limited | Own resources |

---

## ✅ SUCCESS CRITERIA

Customer panel berhasil kalau:

1. ✅ Customer bisa signup/login dengan mudah
2. ✅ Customer bisa create & manage OWN instances
3. ✅ Customer bisa monitor OWN resources real-time
4. ✅ Customer bisa manage OWN billing
5. ✅ Customer bisa get support via tickets/chat
6. ✅ Semua actions ter-authorize dengan benar (own resources only)
7. ✅ UI simple, intuitive, user-friendly
8. ✅ Real-time updates work untuk own resources
9. ✅ Integrasi seamless dengan backend API
10. ✅ Permission system work correctly (tidak bisa akses resources orang lain)
11. ✅ Support integration work (tickets, chat)
12. ✅ Billing transparent dan accurate

---

## 🎯 KESIMPULAN

Customer Panel adalah interface yang **SIMPLE** dan **USER-FRIENDLY** untuk customer menggunakan layanan cloud. Panel ini:

✅ **Fokus pada UX** - Mudah digunakan, intuitive  
✅ **Own Resources Only** - Hanya akses resources sendiri  
✅ **Permission-Based** - Semua actions di-authorize via IAM  
✅ **Terintegrasi** - Seamless dengan backend, support panel  
✅ **Secure** - Customer tidak bisa akses data customer lain  
✅ **Scalable** - Bisa handle banyak customer  

**Bukan:**
❌ Admin panel (no platform management)  
❌ Support panel (no customer service features)  
❌ Monitoring platform (hanya own resources)  

**Total Estimasi:**
- **Development Time:** 2-3 bulan (lebih simple dari admin/support)
- **Complexity:** Medium (fokus pada UX)
- **Lines of Code:** 30,000+ lines (lebih sedikit dari admin)
- **Components:** 60-80 components
- **Pages:** 15-20 pages

**Technologies:**
- React 18 + TypeScript
- Redux Toolkit
- WebSocket (Socket.io)
- Recharts (charts)
- Tailwind CSS
- Vite
- Vercel

---

🎉 **Dokumentasi Customer Panel yang TEPAT dan SESUAI SISTEM** SELESAI!
