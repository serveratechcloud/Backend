# 📘 Penjelasan Lengkap Admin Panel ServeraTech Cloud

## 🎯 Ringkasan Admin Panel

Ini adalah **Admin Panel Super Canggih** untuk mengelola seluruh platform cloud provider ServeraTech. Admin panel ini seperti "control center" atau "cockpit" pesawat terbang - dari sini admin bisa mengontrol SEMUA yang ada di sistem!

**Domain:** admin.serveratech.cloud  
**Technology:** React.js 18 + TypeScript  
**Deployment:** Vercel  
**Backend API:** api.serveratech.cloud/v1

---

## 📦 Apa Saja yang Ada di Admin Panel?

### **Total Komponen:**
- 📁 **200+ files** React components
- 📊 **30+ pages** lengkap dengan UI
- 🔌 **50+ API integrations** ke backend
- 📈 **10+ jenis charts** untuk analytics
- 🎨 **Design system** lengkap
- ⚡ **Real-time updates** via WebSocket
- 🔒 **Security features** tingkat enterprise

---

## 🏗️ STRUKTUR ADMIN PANEL (Layer by Layer)

### **LAYER 1: AUTHENTICATION & SECURITY** 🔐

#### **1.1 Login System**
**Halaman Login yang Super Aman:**
- ✅ Email & Password login
- ✅ Two-Factor Authentication (2FA) - kode 6 digit
- ✅ Remember Me (ingat saya)
- ✅ Forgot Password (lupa password)
- ✅ Auto-logout kalau token expired
- ✅ Session management

**File yang Dibuat:**
```
pages/auth/
├── LoginPage.tsx          → Halaman login
├── TwoFactorPage.tsx      → Halaman verifikasi 2FA
└── ForgotPasswordPage.tsx → Halaman lupa password
```

**Flow Login:**
1. User masukkan email & password
2. Kalau benar, cek apakah user enable 2FA
3. Kalau enable 2FA, minta kode 6 digit
4. Kalau sukses, dapat access token & refresh token
5. Token disimpan di localStorage
6. Redirect ke dashboard

**Protected Routes:**
Setiap halaman dicek dulu:
- Apakah user sudah login?
- Apakah user punya permission?
- Kalau tidak, redirect ke login

---

### **LAYER 2: DASHBOARD (Halaman Utama)** 📊

#### **2.1 Main Dashboard**
**Ini halaman pertama yang dilihat admin setelah login!**

**Yang Ditampilkan:**

**1. Statistics Cards (4 cards besar):**
- 👥 **Total Users** - Jumlah user terdaftar + growth %
- 💻 **Active Instances** - VM yang sedang running + growth %
- 💰 **Monthly Revenue** - Pendapatan bulan ini + growth %
- 🎫 **Open Tickets** - Ticket support yang belum diselesaikan

**2. Revenue Chart:**
- Line chart pendapatan 12 bulan terakhir
- Bisa switch: daily, weekly, monthly, yearly
- Show revenue target vs actual
- Interactive tooltip saat hover

**3. System Health Widget:**
- Status semua nodes/servers
- CPU, RAM, Disk usage per node
- Node yang down ditandai merah
- Total capacity vs used

**4. Activity Feed:**
- Log aktivitas terbaru (real-time)
- "User X created instance Y"
- "Payment received from Organization Z"
- "Node A went offline"
- Max 20 activities, auto refresh

**5. Quick Actions Panel:**
- Button: Create Instance
- Button: Add User
- Button: Generate Report
- Button: Send Announcement

**6. Top Products:**
- 5 produk paling laku
- Jumlah sales per produk
- Revenue per produk

**File:**
```
pages/dashboard/
├── DashboardPage.tsx      → Main dashboard
└── AnalyticsPage.tsx      → Advanced analytics

components/widgets/
├── StatCard.tsx           → Card statistik
├── RevenueCard.tsx        → Card revenue dengan chart
├── SystemHealth.tsx       → Widget health monitoring
├── ActivityFeed.tsx       → Feed aktivitas
├── QuickActions.tsx       → Panel quick actions
└── TopProducts.tsx        → Widget produk terlaris
```

---

### **LAYER 3: INSTANCE MANAGEMENT (Kelola VM/VPS)** 💻

#### **3.1 Instance List Page**
**Halaman untuk melihat SEMUA VM/VPS yang ada di sistem**

**Features:**
- ✅ **Data Table** dengan 1000+ VMs
- ✅ **Pagination** - 20 VMs per halaman
- ✅ **Search** - cari berdasarkan nama, IP, organization
- ✅ **Filter** - filter by status, region, organization
- ✅ **Sort** - sort by name, created_at, status
- ✅ **Bulk Actions** - pilih banyak VM sekaligus
  - Start All
  - Stop All
  - Delete All
- ✅ **Export to CSV** - download data ke Excel
- ✅ **Real-time Status** - status update otomatis via WebSocket

**Kolom Table:**
1. **Checkbox** - untuk bulk action
2. **Instance Name** - nama VM + icon
3. **Status Badge** - running (hijau), stopped (merah), pending (kuning)
4. **IP Address** - IP public VM
5. **Plan** - 2 vCPU, 4GB RAM, 80GB SSD
6. **Organization** - pemilik VM
7. **Created** - tanggal dibuat
8. **Actions** - 3 dots menu:
   - Start
   - Stop
   - Reboot
   - Resize
   - Delete
   - View Details

**Real-time Updates:**
Kalau ada VM yang status berubah:
- WebSocket kirim event `instance.status_changed`
- Table auto-update tanpa refresh
- Badge berubah warna otomatis

#### **3.2 Instance Detail Page**
**Halaman detail 1 VM - seperti control panel VM**

**Sections:**

**1. Instance Info Card:**
- Name, Status, IP Address
- Flavor (CPU, RAM, Disk)
- Region & Node
- Created date
- Uptime

**2. Action Buttons:**
- 🟢 Start (kalau stopped)
- 🔴 Stop (kalau running)
- 🔄 Reboot
- 📸 Create Snapshot
- 🔧 Resize
- 🗑️ Delete

**3. Real-time Metrics Charts:**
- **CPU Usage** - Line chart CPU % (update tiap 10 detik)
- **RAM Usage** - Line chart RAM usage
- **Network I/O** - Area chart bandwidth in/out
- **Disk I/O** - Line chart read/write speed

**4. Console Tab:**
- VNC Console - remote desktop ke VM
- Full keyboard & mouse support
- Copy/paste text

**5. Networking Tab:**
- IP addresses (public & private)
- Firewall rules
- Floating IPs
- Reverse DNS

**6. Storage Tab:**
- Attached volumes
- Snapshots
- Backups

**7. Activity Log:**
- Semua aktivitas VM
- "Started by admin@example.com at 10:30 AM"
- "Stopped by system (auto-suspend) at 11:00 PM"

**8. Billing Info:**
- Current month cost
- Hourly rate
- Estimated monthly cost

#### **3.3 Create Instance Page**
**Wizard untuk buat VM baru (Multi-step form)**

**Step 1: Choose Plan**
- List semua plans: 1GB, 2GB, 4GB, 8GB, dst
- Show: vCPU, RAM, SSD, Bandwidth, Price

**Step 2: Choose Image**
- Ubuntu 20.04, 22.04, 24.04
- Debian 10, 11, 12
- CentOS 7, 8
- Windows Server 2019, 2022

**Step 3: Choose Region**
- Singapore (SGP1)
- New York (NYC3)
- Frankfurt (FRA1)

**Step 4: Additional Options**
- Enable backups
- Add SSH keys
- Add startup script (cloud-init)
- Add to project

**Step 5: Review & Create**
- Summary semua pilihan
- Show estimated cost
- Button: Create Instance

**File:**
```
pages/instances/
├── InstancesPage.tsx        → List all VMs
├── InstanceDetailPage.tsx   → Detail 1 VM
└── CreateInstancePage.tsx   → Create new VM

components/features/instances/
├── InstanceList/
│   ├── InstanceTable.tsx    → Table component
│   └── InstanceCard.tsx     → Card view
├── InstanceDetail/
│   ├── InstanceInfo.tsx     → Info section
│   ├── InstanceMetrics.tsx  → Charts section
│   └── InstanceConsole.tsx  → VNC console
├── InstanceActions/
│   ├── StartButton.tsx      → Start button
│   ├── StopButton.tsx       → Stop button
│   └── RebootButton.tsx     → Reboot button
└── InstanceMetricsChart/    → Metrics charts
```

---

### **LAYER 4: USER MANAGEMENT (Kelola User)** 👥

#### **4.1 Users List Page**
**Kelola semua user yang terdaftar**

**Features:**
- Table semua users (email, name, status, role)
- Search users
- Filter by:
  - Status (active, suspended, pending)
  - Role (admin, user, support)
  - Organization
- Actions per user:
  - Edit user info
  - Change role
  - Suspend account
  - Delete account
  - Login as user (impersonate)
  - Reset password

**Kolom Table:**
1. User Avatar + Name
2. Email
3. Organization
4. Role (badge: admin, user, support)
5. Status (badge: active, suspended)
6. Last Login
7. Created Date
8. Actions (dropdown)

#### **4.2 User Detail Page**
**Detail lengkap 1 user**

**Tabs:**

**1. Profile Tab:**
- Personal info: name, email, phone
- Avatar
- Status
- Email verified?
- 2FA enabled?
- Edit profile button

**2. Organizations Tab:**
- List semua organization yang user ikuti
- Role di masing-masing organization
- Add to organization button

**3. Instances Tab:**
- List semua VM milik user
- Total VM count
- Total monthly cost

**4. Billing Tab:**
- Current balance
- Payment methods
- Invoice history
- Payment history

**5. Activity Tab:**
- Login history (IP, location, device)
- Activity log (created VM, deleted VM, etc)
- API usage

**6. Permissions Tab:**
- List semua permissions
- Grant/revoke permissions

#### **4.3 Roles & Permissions Page**
**Kelola roles dan permissions**

**Roles:**
- Super Admin - full access
- Admin - manage everything except settings
- Support - only tickets & users
- Developer - only instances & API
- Viewer - read-only access

**Permissions:**
Checklist permissions per role:
- ✅ instances.create
- ✅ instances.delete
- ✅ users.manage
- ✅ billing.view
- ✅ settings.edit
- ... 50+ permissions

**File:**
```
pages/users/
├── UsersPage.tsx           → List users
├── UserDetailPage.tsx      → User detail
├── CreateUserPage.tsx      → Create user
└── RolesPage.tsx           → Manage roles

components/features/users/
├── UserList/
│   └── UserTable.tsx       → Users table
├── UserDetail/
│   ├── UserInfo.tsx        → Info section
│   └── UserActivity.tsx    → Activity log
└── UserRoleManager/        → Role management
```

---

### **LAYER 5: ORGANIZATION MANAGEMENT** 🏢

#### **5.1 Organizations Page**
**Kelola semua organisasi**

**Features:**
- Table semua organizations
- Info per organization:
  - Name
  - Total members
  - Total instances
  - Monthly spending
  - Balance
  - Status
- Actions:
  - View details
  - Edit info
  - Suspend
  - Delete

#### **5.2 Organization Detail Page**
**Detail lengkap 1 organization**

**Tabs:**

**1. Overview Tab:**
- Organization info
- Statistics cards:
  - Total members
  - Total instances
  - Total monthly cost
  - Balance

**2. Members Tab:**
- List semua member
- Roles per member
- Invite new member
- Remove member

**3. Projects Tab:**
- List semua projects
- Resources per project

**4. Instances Tab:**
- All VMs in this organization

**5. Billing Tab:**
- Balance
- Invoices
- Payments
- Spending chart

**6. Quota Tab:**
- Resource limits:
  - Max instances: 50
  - Max CPU: 100 vCPU
  - Max RAM: 200 GB
  - Max storage: 5 TB
- Current usage vs limit

---

### **LAYER 6: BILLING MANAGEMENT** 💰

#### **6.1 Billing Overview Page**
**Dashboard khusus billing**

**Widgets:**

**1. Revenue Statistics:**
- Today's revenue
- This week revenue
- This month revenue
- This year revenue
- Growth percentage

**2. Revenue Trend Chart:**
- Line chart revenue 12 bulan
- Compare dengan tahun lalu
- Target vs actual

**3. Top Customers:**
- 10 customer dengan revenue terbesar
- Name, monthly spending, growth

**4. Payment Stats:**
- Total payments this month
- Success rate
- Failed payments count
- Average transaction value

**5. Pending Payments:**
- List invoices yang belum dibayar
- Total amount pending
- Overdue count

#### **6.2 Invoices Page**
**Kelola semua invoice**

**Features:**
- Table semua invoices
- Search & filter:
  - By status (paid, pending, overdue)
  - By organization
  - By date range
- Invoice info:
  - Invoice number
  - Organization
  - Amount
  - Status
  - Due date
  - Paid date
- Actions:
  - View invoice
  - Download PDF
  - Send via email
  - Mark as paid (manual)
  - Void invoice

#### **6.3 Invoice Detail Page**
**Detail 1 invoice**

**Sections:**

**1. Invoice Header:**
- Invoice number
- Issue date
- Due date
- Status badge

**2. Organization Info:**
- Bill to: organization name & address
- Tax ID

**3. Invoice Items:**
Table semua items:
- Description (VM-12345 - 2vCPU 4GB RAM)
- Quantity (720 hours)
- Unit Price ($0.015/hour)
- Amount ($10.80)

**4. Invoice Summary:**
- Subtotal
- Tax (10%)
- Total
- Amount paid
- Balance due

**5. Actions:**
- Download PDF
- Send email
- Record payment
- Void invoice

#### **6.4 Payments Page**
**History semua payment**

**Table Columns:**
- Payment ID
- Organization
- Invoice
- Amount
- Payment method (Visa ****1234)
- Status (success, failed, pending)
- Date
- Actions (view, refund)

#### **6.5 Pricing Management Page**
**Kelola harga produk**

**Features:**

**1. Manage Plans:**
Table semua plans:
- Plan name (1GB RAM)
- vCPU, RAM, SSD
- Bandwidth
- Hourly price
- Monthly price
- Actions (edit, delete)

**2. Volume Discounts:**
- Buy 5 VMs → 5% discount
- Buy 10 VMs → 10% discount
- Buy 50 VMs → 20% discount

**3. Promotional Codes:**
- Create promo codes
- Discount percentage
- Expiry date
- Usage limit

**4. Tax Configuration:**
- Tax rates per country
- Indonesia (11% VAT)
- USA (varies by state)
- EU (varies by country)

#### **6.6 Revenue Report Page**
**Report keuangan lengkap**

**Sections:**

**1. Summary Cards:**
- Total revenue (all time)
- Average monthly revenue
- Revenue growth rate
- Customer lifetime value

**2. Revenue by Product:**
- Pie chart: VPS (60%), Storage (20%), Bandwidth (15%), Other (5%)

**3. Revenue by Region:**
- Bar chart per region
- Singapore: $50,000
- USA: $120,000
- Europe: $80,000

**4. Revenue by Customer Segment:**
- Startups: 40%
- SMEs: 35%
- Enterprises: 25%

**5. Export Options:**
- Export to Excel
- Export to PDF
- Email report

---

### **LAYER 7: INFRASTRUCTURE MANAGEMENT** 🏗️

#### **7.1 Nodes Management Page**
**Kelola server fisik yang jalankan VMs**

**Features:**

**1. Node Cards/Table:**
Setiap node show:
- Node name (node-sgp1-01)
- Status (online, offline, maintenance)
- Region (Singapore)
- Total capacity:
  - 64 vCPU (48 used, 16 free)
  - 256 GB RAM (192 used, 64 free)
  - 2 TB SSD (1.5 TB used, 500 GB free)
- Hosted VMs: 45
- Load: 75%
- Health status (good, warning, critical)

**2. Actions per Node:**
- View details
- Enable/disable scheduling (jangan assign VM baru)
- Maintenance mode (evacuate all VMs)
- Reboot node
- Remove node

**3. Real-time Monitoring:**
- CPU usage chart (last 24 hours)
- RAM usage chart
- Network traffic chart
- Disk I/O chart

#### **7.2 Node Detail Page**
**Detail 1 server fisik**

**Tabs:**

**1. Overview:**
- Node specs (CPU model, RAM, disk)
- Status
- Uptime
- Last health check

**2. Capacity:**
- CPU: 64 total, 48 used, 16 free (progress bar)
- RAM: 256GB total, 192GB used, 64GB free
- Disk: 2TB total, 1.5TB used, 500GB free
- Network: 10 Gbps

**3. Hosted VMs:**
- Table semua VMs di node ini
- Total: 45 VMs

**4. Metrics:**
- Real-time charts:
  - CPU usage (per core)
  - RAM usage
  - Disk I/O
  - Network I/O
  - Temperature

**5. Events:**
- Node started at 10:00 AM
- VM-123 migrated from this node at 11:00 AM
- Health check failed at 2:00 PM

#### **7.3 Regions Page**
**Kelola region/datacenter**

**Regions:**
- 🇸🇬 Singapore (SGP1)
  - 5 nodes
  - 200 VMs
  - Status: Operational
- 🇺🇸 New York (NYC3)
  - 8 nodes
  - 350 VMs
  - Status: Operational
- 🇩🇪 Frankfurt (FRA1)
  - 3 nodes
  - 120 VMs
  - Status: Maintenance

**Actions:**
- Add new region
- Edit region info
- Set capacity limits
- View region stats

#### **7.4 Network Page**
**Kelola network resources**

**Tabs:**

**1. Floating IPs:**
- Table semua floating IPs
- IP, assigned to VM, region, status

**2. VLANs:**
- Private networks
- Network ID, CIDR, VMs in network

**3. Firewall Rules:**
- Global firewall rules
- Per-instance rules

**4. Load Balancers:**
- Active load balancers
- Backend instances
- Health checks

#### **7.5 Storage Page**
**Kelola storage resources**

**Tabs:**

**1. Volumes:**
- Block storage volumes
- Size, attached to VM, region

**2. Snapshots:**
- All snapshots
- Size, source VM, date

**3. Backups:**
- Scheduled backups
- Backup policies
- Retention settings

**4. Object Storage:**
- S3-compatible buckets
- Size, objects count, region

---

### **LAYER 8: MONITORING & ANALYTICS** 📊

#### **8.1 Monitoring Dashboard**
**Real-time system monitoring**

**Sections:**

**1. System Overview:**
- Total nodes: 16
- Nodes online: 15 ✅
- Nodes offline: 1 ❌
- Total VMs: 670
- VMs running: 580
- VMs stopped: 90

**2. Resource Utilization:**
- Global CPU usage: 68%
- Global RAM usage: 72%
- Global disk usage: 55%
- Global bandwidth: 1.2 TB/day

**3. Real-time Charts:**
- CPU usage (all nodes combined)
- RAM usage
- Network traffic
- Disk I/O
- Update every 10 seconds

**4. Top Resource Consumers:**
- Top 10 VMs by CPU usage
- Top 10 VMs by RAM usage
- Top 10 VMs by disk I/O

**5. Service Health:**
- API Server: ✅ Healthy
- Database: ✅ Healthy
- Redis: ✅ Healthy
- Kafka: ✅ Healthy
- WebSocket: ✅ Healthy

#### **8.2 Alerts Page**
**Kelola alerts & notifications**

**Active Alerts:**
- 🔴 Node NYC3-05 is offline (Critical)
- 🟡 CPU usage high on node SGP1-03 (Warning)
- 🟡 Disk almost full on VM-445 (Warning)

**Alert Rules:**
- CPU > 90% for 5 minutes → Send alert
- RAM > 95% for 5 minutes → Send alert
- Disk > 90% → Send alert
- Node offline → Send alert immediately

**Notification Channels:**
- Email: admin@serveratech.cloud
- Telegram: @serveratech_alerts
- Slack: #alerts
- Webhook: https://hooks.slack.com/...

#### **8.3 Logs Page**
**View system logs**

**Features:**
- Real-time log streaming
- Search logs by keyword
- Filter by:
  - Log level (error, warn, info, debug)
  - Service (API, database, worker)
  - Time range
- Export logs to file

**Log Example:**
```
[2025-10-30 10:30:45] [ERROR] [API] Failed to create instance: Node capacity exceeded
[2025-10-30 10:31:12] [INFO] [Worker] Instance VM-123 created successfully
[2025-10-30 10:31:45] [WARN] [Database] Slow query detected: 3.5 seconds
```

#### **8.4 Uptime Page**
**Service uptime monitoring**

**Services:**
- API Server: 99.95% uptime (last 30 days)
- Database: 99.99% uptime
- WebSocket: 99.90% uptime

**Uptime Chart:**
- Green bars: service up
- Red bars: service down
- Show last 90 days

**Incidents:**
- Oct 15, 2025 - Database outage (15 minutes)
- Oct 20, 2025 - API slow response (30 minutes)

---

### **LAYER 9: PRODUCT MANAGEMENT** 📦

#### **9.1 Products Page**
**Kelola product catalog**

**Products:**
- VPS Plans (1GB, 2GB, 4GB, 8GB, 16GB, 32GB)
- Block Storage (per GB)
- Object Storage (per GB)
- Floating IP (per IP)
- Load Balancer (per instance)
- Backup (per GB)
- Bandwidth (per GB)

**Actions:**
- Create new product
- Edit product
- Set pricing
- Enable/disable product
- Set availability per region

#### **9.2 Create/Edit Product**
**Form untuk create/edit product**

**Fields:**
- Product name
- Category (Compute, Storage, Network)
- Description
- Features (multi-line)
- Pricing:
  - Hourly rate
  - Monthly rate
  - Annual rate (with discount)
- Available regions (checkbox)
- Status (active, disabled)

---

### **LAYER 10: SUPPORT MANAGEMENT** 🎫

#### **10.1 Tickets Page**
**Kelola support tickets**

**Ticket List:**
- Table semua tickets
- Columns:
  - Ticket ID (#T-12345)
  - Subject
  - Customer
  - Priority (low, medium, high, urgent)
  - Status (open, in progress, resolved, closed)
  - Assigned to (support team member)
  - Created date
  - Last update

**Filters:**
- Status
- Priority
- Assigned to
- Date range

**Statistics:**
- Open tickets: 23
- In progress: 12
- Resolved today: 45
- Average response time: 2.5 hours
- Average resolution time: 6.8 hours

#### **10.2 Ticket Detail Page**
**Detail 1 ticket**

**Sections:**

**1. Ticket Header:**
- Subject
- Status badge
- Priority badge
- Ticket ID
- Created date

**2. Customer Info:**
- Name
- Email
- Organization
- All instances

**3. Conversation/Chat:**
- Chat interface dengan customer
- Show semua messages
- Attach files
- Internal notes (tidak terlihat customer)

**4. Actions:**
- Change status
- Change priority
- Assign to team member
- Add tags
- Close ticket

**5. Ticket History:**
- Created by customer at 10:00 AM
- Assigned to John at 10:05 AM
- Status changed to "In Progress" at 10:10 AM
- Message sent by John at 10:15 AM

---

### **LAYER 11: REPORTS** 📑

#### **11.1 Reports Page**
**Generate berbagai reports**

**Available Reports:**

**1. Usage Report:**
- Resource usage per organization
- Top 10 resource consumers
- Idle resources
- Export to Excel/PDF

**2. Revenue Report:**
- Revenue breakdown
- By product, region, customer
- Growth trends
- Export to Excel/PDF

**3. User Activity Report:**
- Active users
- Login frequency
- API usage
- Export to CSV

**4. System Performance Report:**
- Average response time
- Error rates
- Uptime percentage
- Export to PDF

**5. Custom Report Builder:**
- Select metrics
- Select date range
- Select filters
- Generate report

---

### **LAYER 12: SECURITY & AUDIT** 🔒

#### **12.1 Audit Logs Page**
**Complete audit trail**

**Features:**
- Table semua audit logs
- Columns:
  - Timestamp
  - User (who did it)
  - Action (created instance, deleted user, etc)
  - Resource (instance ID, user ID, etc)
  - IP Address
  - Status (success, failed)

**Filters:**
- User
- Action type
- Resource type
- Date range
- IP address

**Example Logs:**
```
2025-10-30 10:30:00 | admin@example.com | Created Instance | VM-123 | 192.168.1.1 | Success
2025-10-30 10:31:00 | john@example.com | Deleted User | user-456 | 10.0.0.5 | Success
2025-10-30 10:32:00 | support@example.com | Updated Invoice | INV-789 | 172.16.0.3 | Success
```

**Export:**
- Export audit logs for compliance
- Date range selection
- Format: CSV, JSON

#### **12.2 Security Page**
**Security settings & monitoring**

**Sections:**

**1. Security Events:**
- Failed login attempts
- Suspicious activities
- Brute force attacks
- DDoS attempts

**2. IP Blacklist:**
- Blocked IP addresses
- Reason for blocking
- Add/remove IPs

**3. Security Settings:**
- Password policy:
  - Minimum length: 12 characters
  - Require uppercase, lowercase, numbers, symbols
  - Password expiry: 90 days
- Session timeout: 30 minutes
- 2FA enforcement (mandatory for admins)
- API rate limiting: 1000 requests/hour

#### **12.3 Compliance Page**
**Compliance reports**

**Reports:**
- GDPR Compliance Report
- ISO 27001 Compliance
- SOC 2 Compliance
- Data retention policies
- Privacy policy compliance

---

### **LAYER 13: SETTINGS** ⚙️

#### **13.1 General Settings**
**System-wide settings**

**Settings:**
- System name: ServeraTech Cloud
- Logo upload
- Favicon upload
- Default timezone: Asia/Jakarta
- Default currency: USD
- Default language: English
- Date format: YYYY-MM-DD
- Time format: 24-hour

#### **13.2 Email Settings**
**Email configuration**

**SMTP Settings:**
- SMTP Host: smtp.gmail.com
- SMTP Port: 587
- SMTP User: noreply@serveratech.cloud
- SMTP Password: ********
- From Name: ServeraTech Cloud
- From Email: noreply@serveratech.cloud

**Email Templates:**
- Welcome email
- Invoice email
- Payment confirmation
- Password reset
- 2FA code
- Instance created notification
- Edit template (HTML editor)

**Test Email:**
- Send test email button
- Verify SMTP configuration

#### **13.3 Integration Settings**
**Third-party integrations**

**Payment Gateways:**
- Stripe:
  - API Key: ****************
  - Webhook Secret: ****************
  - Status: ✅ Connected
- PayPal:
  - Client ID: ****************
  - Secret: ****************
  - Status: ✅ Connected

**DNS Providers:**
- Cloudflare:
  - API Token: ****************
  - Status: ✅ Connected

**Backup Providers:**
- Backblaze B2:
  - Key ID: ****************
  - App Key: ****************
  - Status: ✅ Connected

**Monitoring:**
- Sentry:
  - DSN: ****************
  - Status: ✅ Connected

#### **13.4 API Settings**
**API configuration**

**API Keys:**
- Table admin API keys
- Generate new API key
- Set permissions per key
- Revoke keys

**Rate Limiting:**
- Default: 1000 requests/hour
- Per endpoint limits
- IP whitelist

**Webhooks:**
- Webhook URLs
- Events to subscribe
- Retry settings

---

## 🎨 DESIGN SYSTEM (UI/UX)

### **Color Palette:**

**Primary Colors:**
- Primary: #3b82f6 (biru)
- Primary Dark: #2563eb
- Primary Light: #60a5fa

**Semantic Colors:**
- Success: #10b981 (hijau)
- Warning: #f59e0b (kuning)
- Error: #ef4444 (merah)
- Info: #3b82f6 (biru)

**Status Colors:**
- Running: hijau
- Stopped: merah
- Pending: kuning
- Suspended: orange

**Theme:**
- Light mode (default)
- Dark mode (toggle)

### **Typography:**
- Font: Inter (Google Fonts)
- Headings: 600 weight
- Body: 400 weight
- Small text: 300 weight

### **Components:**

**1. Buttons:**
- Primary button (biru)
- Secondary button (abu-abu)
- Danger button (merah)
- Success button (hijau)
- Sizes: small, medium, large
- With icon support

**2. Cards:**
- White background
- Shadow: 0 1px 3px rgba(0,0,0,0.1)
- Rounded corners: 8px
- Padding: 16px

**3. Tables:**
- Striped rows
- Hover effect
- Sortable columns
- Fixed header saat scroll
- Responsive (horizontal scroll di mobile)

**4. Forms:**
- Input fields with validation
- Error messages below field
- Success checkmark
- Disabled state
- Placeholder text

**5. Modals:**
- Centered on screen
- Backdrop overlay
- Close button (X)
- Actions: Cancel, Confirm

**6. Status Badges:**
- Pills dengan warna semantic
- Running (hijau)
- Stopped (merah)
- Pending (kuning)

**7. Charts:**
- Line charts (revenue, metrics)
- Bar charts (comparison)
- Pie charts (distribution)
- Area charts (usage)
- Donut charts (percentage)

---

## ⚡ TECHNICAL FEATURES

### **1. State Management (Redux Toolkit)**
**Centralized state untuk seluruh app**

**Slices:**
- auth.slice → login, logout, user info
- instance.slice → VMs data
- user.slice → users data
- billing.slice → invoices, payments
- node.slice → nodes data
- monitoring.slice → metrics data
- notification.slice → toast notifications
- ui.slice → sidebar open/close, theme

**Cara Kerja:**
```
User click "Start VM" 
→ Dispatch action startInstance(id)
→ Call API: POST /instances/:id/start
→ API return success
→ Update state: instance.status = "starting"
→ UI auto re-render
→ WebSocket event: instance.status_changed
→ Update state: instance.status = "running"
→ UI show green badge
```

### **2. API Integration**
**Semua API calls ke backend**

**Axios Client:**
- Base URL: https://api.serveratech.cloud/v1
- Auto add Authorization header
- Auto refresh token kalau expired
- Error handling
- Request/response logging

**Interceptors:**
- Request: add JWT token
- Response: handle 401 (refresh token), 403 (forbidden), 500 (server error)

### **3. WebSocket Real-time Updates**
**Live updates tanpa refresh**

**Events:**
- `instance.created` → Notification + update list
- `instance.status_changed` → Update badge
- `instance.deleted` → Remove from list
- `payment.success` → Notification
- `node.down` → Alert

**Cara Kerja:**
```
1. User login
2. Connect WebSocket: wss://api.serveratech.cloud
3. Subscribe ke channels: ["instances", "payments", "nodes"]
4. Listen events
5. Update UI real-time
```

### **4. Performance Optimization**

**Code Splitting:**
- Lazy load pages (hanya load halaman yang dibuka)
- Dynamic imports
- Reduce initial bundle size

**Memoization:**
- React.memo untuk components yang jarang berubah
- useMemo untuk calculations
- useCallback untuk functions

**Virtual Scrolling:**
- Untuk table dengan 1000+ rows
- Hanya render rows yang visible
- Scroll smooth

**Image Optimization:**
- Lazy load images
- WebP format
- Responsive images

### **5. Security**

**XSS Prevention:**
- Sanitize user input
- Escape HTML
- Content Security Policy

**CSRF Protection:**
- CSRF token di setiap request

**Authentication:**
- JWT token (short-lived: 15 minutes)
- Refresh token (long-lived: 7 days)
- Auto logout kalau token expired

**Authorization:**
- Check permissions setiap action
- Protected routes
- Role-based access

---

## 📊 CHARTS & VISUALIZATION

### **Chart Libraries:**
- Recharts (primary)
- Chart.js (alternative)
- D3.js (untuk custom charts)

### **Chart Types:**

**1. Line Chart:**
- Revenue trend
- CPU usage over time
- RAM usage over time
- Network traffic

**2. Bar Chart:**
- Revenue by product
- Resource usage by organization
- Instances per region

**3. Pie Chart:**
- Resource distribution
- Revenue by product category
- Instances by status

**4. Area Chart:**
- Cumulative revenue
- Bandwidth usage
- Disk usage

**5. Donut Chart:**
- User distribution by role
- Instances by status
- Revenue by region

**6. Heatmap:**
- Server load per hour
- User activity patterns

**7. Sparkline:**
- Mini charts di cards
- Quick overview

---

## 🔔 NOTIFICATIONS

### **Toast Notifications:**
- Success: "Instance created successfully" (hijau)
- Error: "Failed to delete instance" (merah)
- Warning: "Instance will be suspended soon" (kuning)
- Info: "New update available" (biru)

**Position:** Top right corner  
**Duration:** 5 seconds  
**Dismissable:** Yes (X button)

### **In-app Notifications:**
- Bell icon di header
- Badge dengan count (unread)
- Dropdown list notifications
- Mark as read
- Mark all as read
- View all notifications page

### **Real-time Alerts:**
Via WebSocket:
- Node down → Alert + sound
- Payment failed → Alert
- Ticket assigned → Notification

---

## 📱 RESPONSIVE DESIGN

**Breakpoints:**
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

**Mobile:**
- Sidebar jadi hamburger menu
- Table jadi cards
- Charts tetap responsive
- Stack columns vertically

**Tablet:**
- 2-column layout
- Sidebar collapse
- Touch-friendly

**Desktop:**
- Full layout
- Sidebar always visible
- More data per screen

---

## 🚀 DEPLOYMENT (VERCEL)

### **Vercel Configuration:**

**Build Settings:**
- Framework: Vite / Create React App
- Build Command: `npm run build`
- Output Directory: `dist` or `build`
- Install Command: `npm install`

**Environment Variables:**
- VITE_API_BASE_URL
- VITE_WS_URL
- VITE_STRIPE_KEY
- VITE_SENTRY_DSN

**Features:**
- Auto deploy on git push
- Preview deployments per PR
- Custom domain: admin.serveratech.cloud
- SSL certificate auto
- CDN global
- Serverless functions

---

## ✅ SUMMARY

### **Total Features Admin Panel:**

📊 **30+ Pages:**
1. Dashboard (2 pages)
2. Instances (3 pages)
3. Users (4 pages)
4. Organizations (3 pages)
5. Billing (6 pages)
6. Infrastructure (5 pages)
7. Monitoring (4 pages)
8. Products (3 pages)
9. Support (3 pages)
10. Reports (3 pages)
11. Security (3 pages)
12. Settings (4 pages)

🧩 **100+ Components:**
- Layout components (sidebar, header, footer)
- Common components (button, input, table, modal, etc)
- Chart components (line, bar, pie, etc)
- Widget components (stat card, activity feed, etc)
- Feature components (instance list, user table, etc)

🔌 **50+ API Endpoints Integration:**
- Auth APIs
- Instance APIs
- User APIs
- Billing APIs
- Node APIs
- Monitoring APIs
- dan masih banyak lagi...

📈 **10+ Chart Types:**
- Line, Bar, Pie, Area, Donut, Sparkline, Heatmap

⚡ **Real-time Features:**
- WebSocket integration
- Live metrics
- Live status updates
- Live notifications

🔒 **Security Features:**
- JWT authentication
- Role-based access control
- 2FA support
- Audit logging
- XSS & CSRF protection

🎨 **Modern UI/UX:**
- Clean & professional design
- Dark mode support
- Responsive (mobile, tablet, desktop)
- Smooth animations
- Loading states
- Empty states
- Error states

---

## 💪 WHY THIS ADMIN PANEL IS POWERFUL?

**1. Complete Management:**
Bisa manage SEMUA aspek platform:
- Users, Organizations, VMs
- Billing, Invoices, Payments
- Nodes, Regions, Network
- Monitoring, Logs, Alerts
- Support Tickets
- Settings & Configuration

**2. Real-time Everything:**
- Metrics update tiap 10 detik
- Status changes instant
- Notifications real-time
- No need refresh page

**3. Beautiful & Intuitive:**
- Modern design
- Easy to use
- Professional look
- Smooth experience

**4. Performance:**
- Fast load time
- Optimized code
- Lazy loading
- Code splitting

**5. Secure:**
- Enterprise-grade security
- Role-based access
- Audit trail
- Compliance ready

**6. Scalable:**
- Handle 1000+ VMs
- 10000+ users
- Large datasets
- Virtual scrolling

---

## 🎯 FINAL CONCLUSION

Admin panel ini adalah **COMMAND CENTER** lengkap untuk mengelola cloud provider platform. Dengan admin panel ini, tim admin bisa:

✅ Monitor seluruh sistem real-time  
✅ Manage semua resources (VMs, users, billing)  
✅ Respond cepat ke issues  
✅ Generate reports & analytics  
✅ Configure settings  
✅ Handle support tickets  
✅ Track audit logs  

**INI ADALAH ADMIN PANEL TINGKAT ENTERPRISE** yang setara dengan admin panel DigitalOcean, AWS Console, atau Google Cloud Console! 🚀

Total estimasi:
- **Development Time:** 3-6 bulan (dengan team)
- **Complexity:** Very High
- **Lines of Code:** 50,000+ lines
- **Components:** 100+ components
- **Pages:** 30+ pages
- **API Integrations:** 50+ endpoints
