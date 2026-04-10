<p align="center">
  <img src="https://img.shields.io/badge/One%20Health-Platform-6366f1?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI0OCIgaGVpZ2h0PSI0OCIgdmlld0JveD0iMCAwIDI0IDI0IiBmaWxsPSJ3aGl0ZSI+PHBhdGggZD0iTTEyIDIxLjM1bC0xLjQ1LTEuMzJDNS40IDE1LjM2IDIgMTIuMjggMiA4LjVjMC0yLjQ5IDIuMDEtNC41IDQuNS00LjUgMS43NCAwIDMuNDEuODEgNC40OSAyLjA5QzEyLjA5IDQuODEgMTMuNzYgNCAxNS41IDQgMTcuOTkgNCAyMCA2LjAxIDIwIDguNWMwIDMuNzgtMy40IDYuODYtOC41NSAxMS41NEwxMiAyMS4zNXoiLz48L3N2Zz4=&logoColor=white" alt="One Health Platform">
</p>

<h1 align="center">🏥 One Health — Unified Healthcare for Humans & Pets</h1>

<p align="center">
  <strong>India's first integrated healthcare platform bridging human medicine and veterinary care under a single, intelligent ecosystem.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16.2-000000?style=flat-square&logo=next.js" alt="Next.js">
  <img src="https://img.shields.io/badge/React-19.2-61DAFB?style=flat-square&logo=react" alt="React">
  <img src="https://img.shields.io/badge/MongoDB-9.4-47A248?style=flat-square&logo=mongodb" alt="MongoDB">
  <img src="https://img.shields.io/badge/Mongoose-ODM-880000?style=flat-square&logo=mongoose" alt="Mongoose">
  <img src="https://img.shields.io/badge/Recharts-3.8-FF6384?style=flat-square" alt="Recharts">
  <img src="https://img.shields.io/badge/Vercel-Deployed-000000?style=flat-square&logo=vercel" alt="Vercel">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License">
</p>

<p align="center">
  <a href="#-live-demo">Live Demo</a> •
  <a href="#-key-features">Key Features</a> •
  <a href="#️-tech-stack">Tech Stack</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-getting-started">Getting Started</a> •
  <a href="#-deployment">Deployment</a> •
  <a href="#-contributors">Contributors</a>
</p>

---

## 🌐 Live Demo

> **🔗 Production URL:** https://one-health-steel.vercel.app/

| Role | Email | Password |
|------|-------|----------|
| 🧑‍⚕️ Doctor | `doctor@onehealth.com` | `doctor123` |
| 🏥 Patient | `patient@onehealth.com` | `patient123` |
| 🔐 Admin | `admin@onehealth.com` | `admin123` |

---

## 🎯 The Problem We Solve

Healthcare in India operates in silos — human medicine and veterinary care exist as completely disconnected systems. **67% of emerging infectious diseases are zoonotic** (transmitted between animals and humans), yet no platform exists that treats health as a unified concern.

### Real-World Challenges Addressed

| Challenge | Our Solution |
|-----------|-------------|
| 🏥 Fragmented healthcare systems | Unified platform for both human and animal healthcare |
| 📍 Difficulty finding nearby doctors/vets | Real-time GPS-based live doctor discovery with map integration |
| 💊 Paper prescriptions getting lost | Digital prescription management with e-delivery tracking |
| 💳 Payment trust issues with home visits | Secure 50-50 split payment system (advance + post-treatment) |
| 🔑 Treatment verification gaps | OTP-based dual authentication for treatment completion |
| 📊 No real-time healthcare analytics | Live admin dashboards powered by MongoDB |
| 🗣️ Manual note-taking during consultations | Voice-to-Text AI dictation for hands-free prescription writing |
| 🤖 Delayed symptom assessment | AI-powered instant symptom triage and urgency classification |

---

## ✨ Key Features

### 🎮 Interactive Live Demo Engine
A **20-phase state machine** that simulates the complete healthcare lifecycle in real-time — from finding a doctor to medicine delivery — fully interactive across patient, doctor, and admin portals simultaneously.

### 🗺️ Real-Time GPS Tracking
Live doctor location tracking on an interactive SVG-based map with animated route visualization, ETA calculations, and multi-waypoint support.

### 💳 Split Payment Architecture
Patented 50-50 payment system: patients pay 50% advance to confirm booking, remaining 50% after OTP-verified treatment completion. Supports UPI, Cards, Net Banking, and Wallet.

### 🔑 OTP-Based Treatment Verification
Cryptographic 6-digit OTP generation with 5-minute expiry windows, ensuring both doctor and patient mutually verify treatment completion.

### 🤖 AI Symptom Triage System
Intelligent keyword-based symptom analysis engine providing instant urgency classification (Low / Medium / High) with preliminary diagnosis suggestions for both human and veterinary conditions.

### 🎤 Voice-to-Text Prescription Dictation
Native Web Speech API integration enabling doctors to dictate prescriptions hands-free with real-time transcription, Start/Stop controls, and visual recording indicators.

### 📹 Secure Telemedicine Video Interface
Full-screen video consultation UI with picture-in-picture mode, call state management (ringing → connected), mute/camera toggle, encrypted call timers, and responsive mobile layout.

### 📊 Real-Time Admin Analytics Dashboard
MongoDB-powered analytics with dynamic Recharts visualizations — live revenue tracking, consultation volume trends, and automated data refresh from database operations.

### 💊 Medicine Delivery Tracking
Real-time medicine delivery tracking with animated route visualization, dispatch status updates, and delivery confirmation — mimicking a food delivery experience for medicines.

### 💬 AI Chatbot Assistant
Context-aware chatbot with categorized response trees covering appointments, prescriptions, billing, subscriptions, and platform information.

---

## 🏗️ Tech Stack

### Frontend
| Technology | Version | Purpose |
|-----------|---------|---------|
| **Next.js** | 16.2.1 | React framework with App Router, SSR, and API Routes |
| **React** | 19.2.4 | UI library with Hooks, Context API, and Concurrent features |
| **Recharts** | 3.8.1 | Composable charting library for admin analytics |
| **CSS** | Custom | Hardware-accelerated Glassmorphism design system |

### Backend
| Technology | Version | Purpose |
|-----------|---------|---------|
| **Next.js API Routes** | 16.2.1 | Serverless REST API endpoints |
| **Mongoose** | 9.4.1 | MongoDB Object Document Mapper (ODM) |
| **MongoDB** | Atlas | Cloud-hosted NoSQL database |

### DevOps & Deployment
| Technology | Purpose |
|-----------|---------|
| **Vercel** | Serverless deployment with edge functions |
| **GitHub** | Version control and CI/CD integration |
| **Turbopack** | Next.js bundler for fast builds |

### Browser APIs
| API | Purpose |
|-----|---------|
| **Web Speech API** | Voice-to-text dictation for prescriptions |
| **LocalStorage** | Client-side session persistence and state sync |
| **CSS Animations** | Hardware-accelerated micro-interactions |

---

## 📐 Architecture

```
One-Health/
├── src/
│   ├── app/                          # Next.js App Router
│   │   ├── page.js                   # Landing page (public)
│   │   ├── login/page.js             # Authentication portal
│   │   ├── register/page.js          # Multi-role registration
│   │   ├── api/
│   │   │   └── consultations/        # REST API endpoints
│   │   │       └── route.js          # GET/POST consultation data
│   │   └── dashboard/
│   │       ├── patient/              # Patient portal (8 sub-routes)
│   │       │   ├── page.js           # Dashboard + AI Triage
│   │       │   ├── live-demo/        # Interactive demo engine
│   │       │   ├── appointments/     # Booking management
│   │       │   ├── doctors/          # Doctor search + map
│   │       │   ├── medicines/        # E-pharmacy
│   │       │   ├── prescriptions/    # Digital Rx viewer
│   │       │   ├── records/          # Health records vault
│   │       │   └── ...
│   │       ├── doctor/               # Doctor portal (9 sub-routes)
│   │       │   ├── page.js           # Doctor dashboard
│   │       │   ├── live-demo/        # Treatment + Voice Rx
│   │       │   ├── queue/            # Smart queue management
│   │       │   ├── patients/         # Patient directory
│   │       │   ├── prescriptions/    # Prescription writer
│   │       │   └── ...
│   │       └── admin/                # Admin portal (11 sub-routes)
│   │           ├── page.js           # Analytics dashboard
│   │           ├── live-demo/        # System monitoring
│   │           ├── users/            # User management
│   │           ├── revenue/          # Financial analytics
│   │           └── ...
│   ├── components/                   # Reusable UI components
│   │   ├── AITriageCard.js           # AI symptom analyzer
│   │   ├── AdminAnalyticsDashboard.js# Recharts analytics
│   │   ├── Chatbot.js                # AI assistant
│   │   ├── DashboardLayout.js        # Responsive shell
│   │   ├── LiveMap.js                # GPS tracking map
│   │   ├── LiveTracker.js            # Step-by-step tracker
│   │   ├── OTPVerification.js        # OTP display/input
│   │   ├── PaymentModal.js           # Split payment UI
│   │   ├── TelemedicineRoom.js       # Video call interface
│   │   ├── TreatmentSummary.js       # Treatment report
│   │   └── TreatmentTimeline.js      # Phase progress
│   ├── context/                      # State management
│   │   ├── AuthContext.js            # Authentication state
│   │   └── LiveDemoContext.js        # 20-phase state machine
│   ├── lib/
│   │   └── db.js                     # Mongoose connection utility
│   ├── models/
│   │   └── Consultation.js           # MongoDB schema
│   └── data/
│       └── mockData.js               # Seed data (users, meds, etc.)
├── public/                           # Static assets
├── package.json
├── next.config.mjs
└── jsconfig.json
```

### State Machine Flow (Live Demo)

```
IDLE → SEARCHING → DOCTOR_SELECTED → PAYMENT_INITIATED → PAYMENT_50_COMPLETE
  → DOCTOR_NOTIFIED → DOCTOR_ACCEPTED → DOCTOR_EN_ROUTE → DOCTOR_ARRIVED
  → TREATMENT_IN_PROGRESS → COMPLETION_REQUESTED → OTP_GENERATED
  → OTP_VERIFIED → FINAL_PAYMENT → PRESCRIPTION_CREATED
  → MEDICINE_DISPATCHED → MEDICINE_IN_TRANSIT → MEDICINE_DELIVERED → COMPLETED
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** >= 18.x
- **npm** >= 9.x
- **MongoDB** (local instance or Atlas cluster)
- **Git**

### Installation

```bash
# Clone the repository
git clone https://github.com/mithun-1318/One-Health.git
cd One-Health

# Install dependencies
npm install

# Configure environment variables
echo "MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/onehealth" > .env.local

# Start development server
npm run dev
```

The application will be available at **http://localhost:3000**

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `MONGODB_URI` | MongoDB connection string | `mongodb://localhost:27017/onehealth` |

---

## 📈 Scalability & Future Roadmap

| Feature | Status | Description |
|---------|--------|-------------|
| Multi-language Support | 🔜 Planned | Hindi, Tamil, Telugu, Bengali support |
| Push Notifications | 🔜 Planned | Real-time appointment reminders |
| Video Consultations (WebRTC) | 🔜 Planned | Peer-to-peer encrypted video calls |
| Payment Gateway Integration | 🔜 Planned | Razorpay/Stripe integration |
| ML-Based Diagnosis | 🔜 Planned | TensorFlow.js powered symptom analysis |
| Mobile App (React Native) | 🔜 Planned | Cross-platform iOS/Android app |
| Government Health ID (ABHA) | 🔜 Planned | Ayushman Bharat integration |
| IoT Wearable Data | 🔜 Planned | Heart rate, SpO2 from smartwatches |

---

## 🔒 Security Features

- **Role-Based Access Control (RBAC):** Strict route-level access separation for Patient, Doctor, and Admin portals
- **OTP-Based Verification:** Cryptographic 6-digit OTP with time-bound expiry for treatment validation
- **Encrypted Data Transfer:** All API routes implement server-side validation
- **Session Management:** Secure client-side authentication with automatic session expiration
- **Split Payment Security:** Two-phase payment ensures financial trust between patients and doctors

---

## 🏆 What Makes One Health Unique

1. **First Unified Human + Veterinary Platform** — No existing platform bridges both domains under "One Health" approach
2. **20-Phase Live Demo State Machine** — A fully interactive, synchronized multi-portal demo that runs across 3 dashboards simultaneously
3. **Split Payment Innovation** — 50-50 advance payment model builds trust in home-visit healthcare
4. **Voice-Powered Prescriptions** — Hands-free prescription writing using native browser APIs
5. **AI Triage Without External APIs** — Intelligent symptom analysis running entirely client-side
6. **Real-Time GPS Tracking** — Uber-like doctor tracking with animated SVG maps
7. **Zero External UI Libraries** — Entire glassmorphism design system built with vanilla CSS

---

## 👥 Contributors

<table>
  <tr>
    <td align="center">
      <strong>Apurav Manhas</strong><br>
      <sub>Full-Stack Developer</sub>
    </td>
    <td align="center">
      <strong>Mithun</strong><br>
      <sub>Backend & Database</sub>
    </td>
    <td align="center">
      <strong>Shivansh Kapoor</strong><br>
      <sub>Frontend & UI/UX</sub>
    </td>
    <td align="center">
      <strong>Dhiraj Ahlawat</strong><br>
      <sub>DevOps & Deployment</sub>
    </td>
  </tr>
</table>

---

<p align="center">
  <strong>Made with ❤️ for the future of healthcare</strong><br>
  <sub>One Health — Because health is universal 🐾🏥</sub>
</p>
