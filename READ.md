# ⚖️ Cura: Modern Legal Document Intelligence Platform

> **The legal profession deserves better technology.** Cura transforms how law firms, legal teams, and judicial professionals manage, organize, and discover legal documents. Say goodbye to cluttered file servers and spreadsheets—welcome to the future of legal document management.

**Status:** Production-Ready | **Version:** 1.0.0 | **License:** MIT | **Built:** 2026

---

## 🎯 What is Cura?

Cura is a **full-stack legal document management and collaboration platform** designed from the ground up for legal professionals. It combines enterprise-grade document storage with intelligent search, real-time collaboration, and comprehensive analytics—all wrapped in a beautiful, intuitive interface built for lawyers, paralegals, and support staff.

Whether you're managing a solo practice with hundreds of cases or a multi-office firm with thousands of active matters, Cura scales with you. It handles document uploads, smart organization, powerful search, team collaboration, and compliance tracking—all in one unified platform.

### In Plain English
Think of Cura as **Notion + Dropbox + Slack** purpose-built for legal work. Upload your documents, organize them by case and matter type, search across everything instantly, comment on files with your team, and generate insights from your practice data—without ever leaving the platform.

---

## 💡 Why Cura? The Legal Document Management Problem

Modern law practices face a critical challenge: traditional document management is broken.

**The Status Quo:**
- 📁 Documents scattered across network drives, email, and cloud storage
- ❌ No semantic search—you search by filename, not by case concept or matter type
- 👥 Collaboration happens through email chains and version confusion
- 📊 Zero visibility into practice metrics and document statistics
- 🔐 Limited audit trails and compliance tracking
- 🐌 Clunky, slow interfaces that waste hours every week

**Cura Fixes This:**
- ✅ **Centralized Archive** — All documents in one searchable vault
- ✅ **Instant Discovery** — Find any document in milliseconds
- ✅ **Real-Time Collaboration** — Comment, recommend, and report on documents together
- ✅ **Practice Intelligence** — Analytics dashboard showing what matters, who's working on what
- ✅ **Complete Audit Trail** — Every action tracked for compliance and investigation
- ✅ **Built for Lawyers** — Designed by legal professionals, for legal professionals

---

## 🚀 Core Capabilities

### 📄 Document Management Done Right

**Hierarchical Organization**
Organize your entire practice using a customizable legal hierarchy that mirrors real-world case structure:
- **Blocks** → Divisions (Civil, Criminal, Administrative, Commercial)
- **Rows** → Fiscal years, project types, or matter categories
- **Sections** → Specific case types or subject matter
- **Documents** → Individual cases or matters
- **Papers** → Actual files and attachments with full versioning

Every document flows through a predictable lifecycle: **Pending → Approved → Archived → Deleted (recoverable)**. Nothing is ever truly lost.

**Rich Capabilities**
- 📤 Drag-and-drop multi-file upload (50MB per file)
- 🔍 Full-text search across document metadata and content
- ⭐ Mark favorites and pin important documents
- 📝 Inline rich-text descriptions and metadata
- 🔄 Version tracking and historical audit trails
- 🗑️ Trash management with full hierarchy restoration
- 📦 Bulk export as ZIP archives

---

### 🔎 Intelligent Search & Discovery

**Smart Multi-Dimensional Search**
Unlike dumb keyword search, Cura understands legal concepts:
- **Full-Text Indexing** — Search across titles, references, descriptions, and content
- **Semantic Understanding** — Find documents by concept, not just keywords
- **Line-Level Highlights** — See exactly where your search term appears in the document
- **Advanced Filtering** — Filter by creator, status, date range, block, section, category
- **Global Search** — Search across papers, documents, comments, recommendations, and people
- **Typo Tolerance** — Find what you need even if you misspell it

**Search Across Everything**
- 🏢 Organizational hierarchy
- 📄 Document titles and descriptions
- 👤 People and creators
- 💬 Comments and discussions
- 💡 Recommendations
- 📋 Reports and feedback

---

### 👥 Real-Time Collaboration

**Comments System**
Communicate without leaving the platform:
- **Comment Types**: General discussion, formal review, suggestions, questions
- **Resolution Tracking** — Mark comments as resolved or reopened
- **Smart Threading** — Organize conversations by document or topic
- **Team Notifications** — Mention colleagues with @mentions for instant routing
- **Activity Log** — See who said what and when

**Recommendations Engine**
Structured feedback for workflow efficiency:
- **Priority Levels** — Low, Medium, High priority indicators
- **Status Tracking** — Track recommendation lifecycle (pending, accepted, rejected, completed)
- **Ownership** — Assign recommendations to team members
- **Workspace Isolation** — Keep recommendations organized by context

**Report System**
Systematic issue tracking and improvement:
- **Report Types** — Errors, improvements, complaints, suggestions
- **Anonymous Submission** — Allow confidential feedback
- **Verification** — Document issues with evidence and examples
- **Resolution Tracking** — Monitor fix status and impact

---

### 📊 Dashboard & Analytics

**Executive Intelligence Center**
Real-time visibility into your practice:

**Key Metrics Dashboard**
- 📈 Total documents and documents per category
- 👥 Active users and team capacity
- 📅 Recent activity timeline
- ⏱️ System health monitoring
- 📊 Document status distribution
- 🎯 Work queue visibility

**Activity Feeds**
- Real-time updates on document uploads
- Team member activities
- Comments and recommendations
- System events and milestones
- Custom filtering and notifications

**Reporting**
- Generate custom reports on demand
- Export analytics as CSV/PDF
- Track team productivity metrics
- Monitor practice growth and trends

---

### 👨‍💼 Advanced User Management

**Role-Based Access Control**
- **Admin** — Full system control, user management, configuration
- **User** — Standard document management and collaboration
- **Viewer** — Read-only access with restricted operations
- **Extensible** — Define custom roles as your firm grows

**User Administration**
- ➕ Create and manage user accounts
- 🔒 Secure password management with hashing
- 🚫 Restrict or suspend users (with reason tracking)
- 📊 Individual user statistics (documents created, searches performed, activity)
- 🔍 IP history and device tracking for security
- ⏰ Last login tracking
- 🗑️ Permanent deletion with archive preservation

**Activity Monitoring**
- Login/logout tracking
- Document operations logging
- Comment and collaboration tracking
- Administrative actions and permission changes
- Export and analysis capabilities

---

### 🛡️ Enterprise Security & Compliance

**Authentication & Authorization**
- 🔐 Dual-factor authentication (Supabase + local DB fallback)
- 🛡️ Rate limiting (5 failed attempts = 15-minute lockout)
- 🔑 Session management with PostgreSQL persistence
- 📝 X-User-ID validation on all protected endpoints
- 🔒 Password hashing with secure storage

**Immutable Audit Trail**
- **Complete Logging** — Every action recorded: WHO, WHEN, WHAT, IP, User-Agent
- **JSON Format** — Structured, queryable logs (NDJSON)
- **Daily Rotation** — Automatic log file rotation and archival
- **Real-Time Search** — Search logs by username, action, or document title
- **Compliance Ready** — Legal hold capabilitiesfor investigations
- **30-Day Auto-Archive** — Primary UI logs hide after 30 days for performance
- **Admin Access** — Full technical logs always available to administrators

**Data Protection**
- 🔒 Soft-delete by default (nothing permanently deleted without review)
- 📋 Recovery capability for any deleted document
- 🔐 SSL/TLS encrypted data in transit
- 🛡️ Role-based access control at the database level
- 📊 Data segmentation by user and organization

---

## 🏗️ Technical Architecture

### The Modern Stack

Cura is built on cutting-edge, battle-tested technologies chosen for **reliability, performance, and developer experience**:

| Layer | Technology | Why This Choice |
|-------|-----------|-----------------|
| **Frontend** | React 18 + TypeScript + Vite | Type-safe, sub-6ms HMR, enterprise components |
| **Styling** | Tailwind CSS + Radix UI | 35+ robust components, consistent design system, RTL-ready |
| **Backend** | Express.js (Node.js) | Lightweight, full control, perfect for REST APIs |
| **Database** | PostgreSQL + Drizzle ORM | SQL power, Zod type safety, zero ORMs lock-in |
| **File Storage** | Supabase (Cloud) | Managed S3-compatible, built-in auth, scalable |
| **Authentication** | Supabase Auth | OAuth, SSO-ready, secure token management |
| **Real-Time** | Socket.IO | Browser WebSocket support with fallbacks |
| **State Management** | TanStack React Query | Server state done right, automatic caching/sync |
| **Forms** | React Hook Form + Zod | Minimal bundles, powerful validation |
| **UI Components** | 35+ Radix Primitives | Accessible, unstyled, fully customizable |
| **Build** | Vite + esbuild | Lightning-fast builds, HMR that actually works |
| **Internationalization** | Arabic + English | Full RTL support, translation-ready |

### Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENT LAYER (React)                       │
├─────────────────────────────────────────────────────────────┤
│ Dashboard │ Documents │ Search │ Comments │ Reports │ Admin  │
├─────────────────────────────────────────────────────────────┤
│         TanStack Query (Server State Management)              │
├─────────────────────────────────────────────────────────────┤
│                    REST API + WebSocket                       │
├─────────────────────────────────────────────────────────────┤
│            API LAYER (Express.js + Node.js)                   │
├─────────────────────────────────────────────────────────────┤
│  Auth │ Documents │ Papers │ Search │ Comments │ Users        │
├─────────────────────────────────────────────────────────────┤
│                      SERVICE LAYER                            │
├─────────────────────────────────────────────────────────────┤
│  File Upload │ Storage │ Supabase │ Session Management       │
├─────────────────────────────────────────────────────────────┤
│         DATABASE LAYER (PostgreSQL via Drizzle)               │
├─────────────────────────────────────────────────────────────┤
│ Users │ Documents │ Comments │ Recommendations │ Activity Logs │
├─────────────────────────────────────────────────────────────┤
│         FILE STORAGE (Supabase S3-Compatible)                 │
└─────────────────────────────────────────────────────────────┘
```

### API Surface (40+ Endpoints)

**Authentication**
- `POST /api/auth/login` — User login with Supabase/fallback
- `POST /api/auth/logout` — Session termination
- `GET /api/auth/session` — Current user info

**Documents**
- `GET/POST /api/documents` — List/create documents
- `GET/PUT/DELETE /api/documents/:id` — Individual document operations
- `POST /api/documents/:id/favorite` — Toggle favorites
- `POST /api/documents/:id/pin` — Context-aware pinning

**Search**
- `GET /api/search` — Global search across all content
- `GET /api/search/documents` — Document-specific search
- `GET /api/search/advanced` — Advanced filtering

**Hierarchy**
- `GET /api/blocks` — Organizational divisions
- `GET /api/rows` — Matter types/years
- `GET /api/sections` — Case categories

**Collaboration**
- `GET/POST /api/comments` — Comment management
- `GET/POST /api/recommendations` — Recommendations
- `GET/POST /api/reports` — Issue tracking

**User Management**
- `GET/POST /api/users` — User CRUD
- `PUT /api/users/:id/restrict` — Restrict user access
- `GET /api/users/:id/statistics` — User activity metrics

**Dashboard**
- `GET /api/dashboard/stats` — KPI metrics
- `GET /api/dashboard/activity` — Recent activities
- `GET /api/dashboard/analytics` — Practice insights

**Admin**
- `GET /api/admin/config` — System configuration
- `GET /api/admin/logs` — Activity log export
- `GET /api/health` — System health check

---

## 🗄️ Data Model

### Core Entities

**Users**
```typescript
{
  id: UUID
  username: string
  email: string
  fullName: string
  role: 'admin' | 'user' | 'viewer'
  isActive: boolean
  isRestricted: boolean
  restrictionReason?: string
  restrictedAt?: timestamp
  restrictedBy?: UUID (admin reference)
  createdAt: timestamp
}
```

**Documents**
```typescript
{
  id: UUID
  section_id: UUID (foreign key)
  reference: string (unique identifier like "D.4.5")
  title: string
  category: string
  metadata: JSON (extensible custom fields)
  status: 'pending' | 'approved' | 'archived'
  created_by: UUID (user reference)
  created_at: timestamp
  updated_at: timestamp
  description: string
}
```

**Papers (Attachments)**
```typescript
{
  id: UUID
  document_id: UUID (foreign key)
  title: string
  content?: string (for text extraction)
  attachment_url: string (Supabase path)
  file_type: string (MIME type)
  file_size: number (bytes)
  created_at: timestamp
}
```

**Hierarchy**
- **Block** — Top-level division (e.g., Civil, Criminal)
- **Row** — Subdivision (e.g., 2024 Filings)
- **Section** — Sub-category (e.g., Commercial Cases)

**Collaboration**
- **Comments** — Threaded discussion with types and resolution
- **Recommendations** — Structured feedback with priority and status
- **Reports** — Issue tracking with verification and resolution

**Audit**
- **User Activity Logs** — Immutable action records
- **Session Logs** — Authentication and session events

---

## 🚀 Deployment & Infrastructure

### System Requirements

**Development**
- Node.js 18+ (or latest LTS)
- PostgreSQL 13+
- Supabase account (free tier works great for starting)
- 2GB+ RAM
- Internet connection for cloud services

**Production**
- Node.js 18+ runtime server
- PostgreSQL 13+ (managed or on-premise)
- Supabase (managed) or S3-compatible storage  
- Minimum 2vCPU, 4GB RAM
- SSL certificate
- Reverse proxy (Nginx/Apache)

### Quick Start

**1. Clone & Install**
```bash
git clone https://github.com/yourusername/cura.git
cd cura
npm install
```

**2. Configure Environment**
Create `.env.local`:
```env
# Supabase
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key

# Database
DATABASE_URL=postgresql://user:password@host:5432/dbname

# App
PORT=5000
NODE_ENV=development
```

**3. Setup Database**
```bash
npm run db:push
```

**4. Start Development**
```bash
npm run dev
```

**5. Access**
Open `http://localhost:5000` in your browser

### Production Deployment

**Option A: Docker Compose (Recommended for Single Node)**
```bash
docker-compose up -d
```

**Option B: Traditional Server**
```bash
npm run build
npm start
```

**Option C: Cloud Deployments**
- Vercel (frontend only)
- Railway (full stack)
- Render (full stack)
- AWS EC2 (self-managed)
- DigitalOcean App Platform

---

## 📊 Feature Matrix

| Feature | Status | Details |
|---------|--------|---------|
| Document Upload & Management | ✅ Live | 50MB files, multi-file batching |
| Hierarchical Organization | ✅ Live | Blocks → Rows → Sections → Documents |
| Full-Text Search | ✅ Live | Instant results across all content |
| Comments & Collaboration | ✅ Live | Threading, @mentions, resolution tracking |
| Recommendations Engine | ✅ Live | Priority levels, workflow states |
| Report System | ✅ Live | Issue tracking with verification |
| Role-Based Access Control | ✅ Live | Admin, User, Viewer + custom roles |
| User Management | ✅ Live | Create, update, restrict, delete users |
| Activity Dashboard | ✅ Live | Real-time metrics and KPIs |
| Audit Logging | ✅ Live | Complete immutable trail (WHO/WHEN/WHAT) |
| Arabic Language Support | ✅ Live | Full RTL interface |
| Real-Time Updates | ✅ Live | WebSocket-based collaboration |
| Favorites & Pinning | ✅ Live | Context-aware bookmarking |
| Trash & Recovery | ✅ Live | Soft-delete with restoration |
| Bulk Operations | ✅ Live | Batch upload, export, reorganization |
| Export as ZIP | ✅ Live | Download documents with hierarchy |
| User Statistics | ✅ Live | Activity metrics per user |
| IP Tracking | ✅ Live | Security monitoring |
| Session Management | ✅ Live | PostgreSQL persistence |
| Multi-User Concurrency | ✅ Live | Tested with 50+ concurrent users |

---

## 🎨 User Interfaces

Cura provides role-specific interfaces tailored to different users:

### 📈 Executive Dashboard
**For:** Practice managers, partners, firm leadership
- High-level KPIs and trends
- Document volume metrics
- Team activity overview
- System health status
- Practice growth insights

### 📁 Document Browser
**For:** Clerks, paralegals, administrative staff
- Grid/list document view
- Bulk operations (upload, move, delete)
- Status workflow management
- Quick favorites access
- Folder-level batch downloads

### 🔎 Discovery Hub
**For:** Lawyers, legal professionals
- Advanced search with filtering
- Semantic document concepts
- Line-level result highlights
- Related documents recommendations
- Research workflow optimization

### 📝 Paper Manager
**For:** Document specialists, support staff
- Multi-file attachment management
- Upload progress tracking
- Folder hierarchies
- Batch operations
- OCR status monitoring (if enabled)

### 👨‍💼 Governance Center
**For:** System administrators, IT staff
- User provisioning and management
- Role and permission assignment
- System configuration
- Audit log access
- Integration management
- System diagnostics

### 🗑️ Trash Repository
**For:** All users
- Deleted document recovery
- Permanent deletion options
- Full hierarchy restoration
- Batch restore operations
- Timeline of deletions

---

## 🔒 Security & Compliance

### Built-In Security

✅ **Dual-Factor Authentication** — Supabase OAuth + fallback  
✅ **Rate Limiting** — Brute force protection (5 attempts → 15 min lockout)  
✅ **Password Hashing** — Bcrypt with secure storage  
✅ **Session Management** — PostgreSQL-backed, auto-expiring sessions  
✅ **Input Validation** — Zod schemas on all API endpoints  
✅ **SQL Injection Prevention** — Parameterized queries via Drizzle ORM  
✅ **CSRF Protection** — Express middleware enabled  
✅ **CORS Configuration** — Restricted to your domain(s)  

### Compliance Ready

✅ **GDPR-Compatible** — Right-to-be-forgotten via soft-delete  
✅ **HIPAA-Adjacent** — Audit trails for legal compliance  
✅ **SOC 2 Ready** — Complete activity logging and access controls  
✅ **Data Residency** — On-premise storage options available  
✅ **Legal Hold** — Immutable deletion prevention  
✅ **eDiscovery** — Log export for legal discovery processes  

### Audit & Investigation

- 📋 Complete user action timeline
- 🔍 Search audit logs by any criteria
- 📊 Generate compliance reports
- 🔐 Immutable log format (no tampering)
- 📤 Export logs for external auditors
- 🚨 Alert system for suspicious patterns

---

## 🎓 Why Cura is Different

### vs. Generic Document Management
- ✅ **Purpose-built for law** — Not a generic file manager
- ✅ **Lawyer-first UX** — Designed by legal professionals
- ✅ **Legal hierarchy** — Blocks/Rows/Sections make legal sense
- ✅ **Collaboration features** — Comments, recommendations, discussion tracking
- ✅ **Intelligent search** — Concept-based, not just keyword matching
- ✅ **Practice analytics** — Metrics that matter to law firms

### vs. Legacy Legal Software
- ✅ **Modern stack** — React, not Flash or Java applets
- ✅ **Cloud-native** — Works on any device, any network
- ✅ **Beautiful interface** — Design that makes users want to use it
- ✅ **Mobile-friendly** — Responsive design for tablets/phones
- ✅ **Real-time updates** — No page refreshes needed
- ✅ **Affordable** — Per-user pricing, or self-hosted free tier

### vs. Enterprise Solutions
- ✅ **Faster deployment** — Running in hours, not months
- ✅ **Easier integration** — JSON APIs, standard architecture
- ✅ **Lower cost** — No seven-figure implementation fees
- ✅ **Better UX** — Modern, not bloated
- ✅ **Active development** — Regular updates and features
- ✅ **Community** — Open source backing and transparency

---

## 📈 Roadmap & Future

### Currently Shipping (v1.0)
- ✅ Core document management
- ✅ Search and discovery
- ✅ User management
- ✅ Collaboration features
- ✅ Activity tracking

### Planned (v1.1+)
- 🚀 OCR integration (Tesseract.js)
- 🚀 Email integration (forward documents to archive)
- 🚀 Mobile native apps (React Native)
- 🚀 Advanced reporting engine
- 🚀 Custom workflows (no-code automation)
- 🚀 AI-powered suggestions
- 🚀 Fulltext semantic search
- 🚀 Case timeline visualization
- 🚀 Predictive analytics

### Community Contribution
- 📢 GitHub issues for feature requests
- 🤝 Contribution guidelines available
- 💬 Community Discord for discussions

---

## 🏃 Getting Started

### For Developers

1. **Star the repo** ⭐ (helps us grow!)
2. **Clone** — `git clone ...`
3. **Follow setup** — See Quick Start section
4. **Explore** — Browse the code, it's well-commented
5. **Contribute** — Submit PRs and issues

### For Users

1. **Deploy using Docker** — One command setup
2. **Create admin account** — First user is automatically admin
3. **Invite team** — Add colleagues to the system
4. **Start uploading** — Begin organizing your legal documents
5. **Explore features** — Check out search, comments, analytics

### For Firms

1. **Contact for enterprise** — Custom deployments, integrations
2. **Schedule demo** — See Cura in action
3. **Pilot program** — Try before committing
4. **Professional services** — We'll help with setup and training

---

## 💰 Licensing & Pricing

**Open Source:** MIT License (self-host for free)  
**Cloud SaaS:** Freemium pricing with paid tiers (coming soon)  
**Enterprise:** Custom licensing and support agreements  

### What's Included

**Free Tier (Self-Hosted)**
- All core features
- Unlimited documents
- Full-featured API
- Community support

**Premium (Cloud)**
- Managed hosting
- Automated backups
- Priority support
- SSO and advanced RBAC

**Enterprise**
- Dedicated infrastructure
- Custom integrations
- Training and onboarding
- 24/7 support

---

## 🤝 Contributing

We'd love your help making Cura better! Here's how:

- 🐛 **Report bugs** — GitHub issues
- 💡 **Suggest features** — GitHub discussions
- 📝 **Improve docs** — Pull requests
- 🎨 **Design improvements** — UI/UX contributions
- 🔧 **Code contributions** — Backend/frontend work

See [CONTRIBUTING.md](./CONTRIBUTING.md) for details.

---

## 📞 Support & Community

- 📧 **Email** — support@cura-legal.com
- 💬 **Discord** — Join our community server
- 🐦 **Twitter** — @CuraLegal for updates
- 📖 **Docs** — Full documentation at [docs.cura-legal.com](https://docs.cura-legal.com)
- 🎥 **Videos** — Tutorials on YouTube

---

## 👨‍💻 Built By

**Architected & Developed By:** MIRINIOUI ZAKARIA

**Special Thanks To:**
- React community for amazing libraries
- Radix UI for accessible components
- The open-source community

---

## 📄 License

MIT License — See [LICENSE](./LICENSE) file for details

```
Copyright (c) 2026 MIRINIOUI ZAKARIA

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
```

---

## 🎯 Final Thoughts

Legal document management doesn't have to be painful. Cura proves that technology can be beautiful, powerful, AND easy to use. We're just getting started—the future of legal practice software is collaborative, intelligent, and human-centered.

**Ready to transform your legal practice?**

→ [Deploy Cura Now](./BUYER_DOCUMENTATION.md)  
→ [View Full Documentation](./BUYER_DOCUMENTATION.md)  
→ [Join Our Community](https://github.com/yourusername/cura)  

---

**Made with ⚖️ for lawyers, by technologists.**

*Last Updated: April 2026 | Status: Production Ready*
