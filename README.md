# 💚 AyushLink
### Healthcare for Rural India — Even Without Internet.

<div align="center">

<img src="https://img.shields.io/badge/AYUSHLINK-Healthcare%20Innovation-00BFA6?style=for-the-badge&logo=heart&logoColor=white" />
<img src="https://img.shields.io/badge/Offline-First-2563EB?style=for-the-badge" />
<img src="https://img.shields.io/badge/LoRa-SOS%20Technology-7C3AED?style=for-the-badge" />
<img src="https://img.shields.io/badge/Avishkar-Project-F59E0B?style=for-the-badge" />

<br/>

**Connecting Patients. Empowering ASHA Workers. Saving Critical Time.**

*An offline-first emergency telemedicine and rural healthcare platform integrating digital health records, LoRa-based emergency communication and doctor support.*

</div>

---

## 🌐 The Vision

<div align="center">

### Healthcare should never stop because the internet does.

</div>

AyushLink is a rural healthcare innovation designed to bridge the digital healthcare gap in underserved communities across India.

It connects rural patients, ASHA workers, doctors and Primary Health Centres (PHCs) through a unified ecosystem that supports routine healthcare operations offline and emergency distress communication without cellular connectivity.

Unlike conventional telemedicine systems that depend heavily on internet connectivity, AyushLink combines two independent communication pipelines:

- **Offline Healthcare Pipeline:** Digital health records, patient screening and follow-ups.
- **Emergency Communication Pipeline:** LoRa-based SOS alerts using radio frequency communication.

---

## 💎 What Makes AyushLink Different?

<div align="center">

| 🏥 OFFLINE CARE | 🚨 EMERGENCY SOS |
|:---:|:---:|
| Patient records without continuous internet | LoRa-based distress alerts |
| ASHA worker workflows | No SIM or internet required for the LoRa link |
| Local data storage | PHC receiver and local siren |

| 📡 SMART SYNC | 👩‍⚕️ DOCTOR SUPPORT |
|:---:|:---:|
| Synchronization on reconnection | Remote consultation |
| FastAPI + MongoDB | Digital prescriptions and follow-ups |

</div>

---

## 🚀 Core Features

### 01 — Digital Healthcare Records
- Patient registration and digital health records.
- Longitudinal health vitals: BP, SpO2, heart rate and temperature.
- Access to saved patient information.
- Symptom recording and consultation support.

### 02 — Offline-First Architecture
- Progressive Web Application (PWA).
- IndexedDB local storage.
- Dexie.js for local database management.
- Service Worker support.
- Opportunistic synchronization when internet connectivity returns.

### 03 — LoRa Emergency SOS
- Semtech SX1278 communication module.
- 433 MHz point-to-point radio communication.
- Emergency SOS packet transmission.
- PHC receiver node.
- Local siren-based emergency alert workflow.

**The key innovation:** Emergency distress communication operates independently of the mobile internet connection.

### 04 — ASHA Worker Support
- Patient screening and follow-ups.
- Maternal and child healthcare cards.
- Vaccination tracking.
- Medicine inventory management.
- Improved patient coordination.

### 05 — ABHA QR Workflow
- Camera-based QR scanning.
- Patient identification workflow.
- Faster patient information entry.

*Note: Official ABDM gateway integration is planned, not yet implemented.*

### 06 — Telemedicine & Doctor Support
- Doctor consultation workflow.
- Remote healthcare support when internet is available.
- Digital prescription information.
- Patient follow-up support.

### 07 — Multilingual Accessibility
Designed with accessibility in mind for:
- English
- Hindi
- Marathi

---

## 🧊 System Architecture — Three Independent Pipelines

<div align="center">

```mermaid
flowchart TD
    A["👩‍⚕️ ASHA Worker / Patient"]
    B["📱 AyushLink PWA"]

    A --> B

    B --> C["📦 IndexedDB + Dexie.js"]
    C --> D["Offline Patient Records"]

    B --> E["🚨 SOS Trigger"]
    E --> F["📡 SX1278 LoRa 433 MHz"]
    F --> G["🏥 PHC Receiver Node"]
    G --> H["🔔 Local Siren + Alert"]

    C --> I["🌐 Internet Reconnected"]
    I --> J["⚙️ FastAPI Backend"]
    J --> K[("MongoDB")]
    K --> L["👨‍⚕️ Doctor View"]

    L --> M["🎥 Telemedicine"]
    L --> N["💊 Prescription & Follow-up"]
```

</div>

### The Three Pipelines

| Pipeline | Workflow | Connectivity |
|---|---|---|
| Records | Phone → IndexedDB | Offline |
| Emergency | SOS → LoRa → PHC Siren | No internet required for LoRa link |
| Synchronization | IndexedDB → FastAPI → MongoDB | Online |

---

## 🛠️ Technology Stack

<div align="center">

| Category | Technology |
|---|---|
| Frontend | React + Vite |
| Application | Progressive Web App |
| Offline Database | IndexedDB |
| Local Database Layer | Dexie.js |
| Background Support | Service Workers |
| Backend | Python + FastAPI |
| Database | MongoDB |
| Emergency Hardware | Semtech SX1278 |
| Communication | LoRa 433 MHz |
| Doctor Communication | Telemedicine / WebRTC workflow |
| QR Workflow | Camera-based ABHA QR scanning |

</div>

---

## 🔬 Hardware Innovation

<div align="center">

### LoRa-Based Emergency Communication

**433 MHz · SX1278 · Point-to-Point Prototype**

</div>

```text
┌──────────────────┐
│   AyushLink App  │
│    SOS Trigger   │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ LoRa Transmitter │
│   SX1278 Module  │
└────────┬─────────┘
         │
         │  Radio Frequency
         │  No Internet / SIM
         ▼
┌──────────────────┐
│  LoRa Receiver   │
│    PHC Node      │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│   Local Siren    │
│  Emergency Alert │
└──────────────────┘
```

The prototype demonstrates point-to-point SOS packet communication between transmitter and receiver nodes.

---

## 📊 Implementation Status

We believe in transparent project documentation.

| Component | Current Status |
|---|---|
| Patient Registration | Implemented |
| Digital Health Records | Implemented |
| Offline-First PWA | Implemented |
| IndexedDB + Dexie.js | Implemented |
| Symptom Recording | Implemented |
| ASHA Worker Dashboard | Implemented |
| ABHA QR Workflow | Implemented |
| LoRa SOS Hardware | Demonstrated |
| Telemedicine / Doctor Workflow | Prototype |
| Backend Synchronization | Partially implemented |
| Official ABDM Integration | Planned |
| LoRa Mesh Network | Planned |
| AI Symptom Analysis | Planned |
| Wearable Sensor Integration | Planned |
| Rural PHC Pilot Trials | Planned |

---

## 🔮 Future Scope

AyushLink aims to expand into a more connected and intelligent rural healthcare ecosystem.

- **LoRa Mesh Network:** Multi-hop communication across remote areas.
- **AI Health Assistance:** Symptom analysis and health support.
- **Wearable Integration:** Pulse oximeters, ECG patches and BP monitors.
- **Solar-Powered Nodes:** Sustainable emergency communication infrastructure.
- **Ambulance CAD Integration:** Emergency dispatch coordination.
- **Multi-PHC Deployment:** Controlled field testing and regional scaling.
- **Regional Voice AI:** Marathi and Hindi dialect recognition.

---

## 🌍 Social Impact

AyushLink is designed around five intended impact areas:

1. Improved healthcare accessibility in rural communities.
2. Better support for ASHA workers.
3. Faster emergency communication through LoRa.
4. Improved continuity of patient health records.
5. Healthcare support in low-connectivity environments.

---

## 📂 Repository Structure

```text
AyushLink/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── android/
│
├── backend/
│   ├── main.py
│   └── requirements.txt
│
├── README.md
└── .gitignore
```

*Illustrative structure — update according to the actual repository folders.*

---

## ⚡ Getting Started

### Prerequisites
- Node.js and npm
- Python 3
- MongoDB
- Git

### Clone Repository

```bash
git clone YOUR_REPOSITORY_URL
cd AyushLink
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Backend

```bash
cd backend
python -m venv venv
```

Activate the environment and install dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables and start the FastAPI application using the project's configured entry point.

---

## 👩‍💻 Project Team

<div align="center">

### Team AyushLink

**Department of Computer Engineering**

| Team Member | PRN |
|---|---|
| Shreya Kachan | 124A1052 |
| Vaishnavi Kedar | 124A1057 |
| Khushboo Kumari | 124A1063 |

**Project Guide:** Varsha Patil

</div>

---

## 📚 Research & References

1. J. Höchst et al., "LoRa-based Device-to-Device Smartphone Communication for Crisis Scenarios," ISCRAM, 2020.
2. C. S. Boparai, "Rural healthcare in India: An assessment," International Journal of Finance and Commerce, 2025.
3. Census of India, 2011.
4. E. C. Araujo et al., "An Overview of the Indian Health Labor Markets," World Bank, 2025.
5. Ministry of Health & Family Welfare, Health Dynamics of India 2023–24.

---

<div align="center">

## 💚 AYUSHLINK

### No Network? No Problem.

**Healthcare for Everyone. Everywhere.**

*Built with technology, driven by compassion.*

⭐ If you believe in accessible healthcare, give this project a star!

</div>
