# Patient-Centered Health Platform for Indonesia

## Executive Summary

This proposal describes a patient-centered health platform combining a **Personal Health Record (PHR)** with an **AI-powered Care Agent** to transform how Indonesians manage chronic conditions, maternal health, and preventive care. The system puts patients in control of their health data while enabling proactive, AI-assisted care coordination across Indonesia's health system—and provides **privacy-preserving population health analytics** to support ministry dashboards and program monitoring.

Building on pioneering work using AI to generate clinical recommendations, this platform formalizes those capabilities into standards-based FHIR CarePlans—enabling systematic monitoring, automated follow-up, and seamless integration with Satusehat and facility-based EMRs. Critically, the architecture enables population-level insights (ANC coverage, disease surveillance, vaccination rates) without compromising individual privacy—patients can contribute anonymous statistics while maintaining full control over their identifiable health data.

---

## The Challenge: Healthcare in Indonesia

Indonesia's health system serves over 270 million people across 17,000 islands through a mix of public Puskesmas (community health centers), private clinics, and hospitals. While the country has made significant strides in digital health—including the national Satusehat health information exchange—several challenges remain:

### Fragmented Patient Records

A patient with hypertension might receive care at their local Puskesmas, visit a private clinic when traveling, and see a specialist at a district hospital. Each facility maintains its own records with limited sharing. When the patient presents at a new facility, clinicians lack visibility into their full history—previous diagnoses, current medications, recent lab results, and ongoing care plans.

### Patients Lack Control Over Their Data

In traditional health IT architectures, patient data is controlled by institutions, not patients. A mother cannot easily share her pregnancy records with a new midwife, review her child's immunization history, or ensure her elderly parent's medication list is accurate across providers. Privacy concerns about centralized databases further erode trust.

### Care Plans Without Follow-Through

Clinical guidelines exist for managing conditions like hypertension, diabetes, tuberculosis, and pregnancy. Facilities may initiate care plans, but systematic follow-through is difficult:
- Did the patient take their TB medication today?
- Is the pregnant woman's blood pressure trending dangerously high?
- Has the child received their scheduled vaccinations?

Without proactive monitoring, patients fall through the cracks. Missed appointments go unnoticed. Warning signs accumulate until a crisis occurs.

### Population Health Data Gaps

Ministries of health need aggregate data to manage programs effectively: How many pregnant women in District X received four ANC visits? What is the TB treatment completion rate? Which areas have low vaccination coverage?

Traditional approaches require either:
- **Centralized databases** where all patient data flows to a ministry system—raising privacy concerns and creating single points of failure
- **Facility-based reporting** where aggregate numbers are manually compiled—often incomplete, delayed, and difficult to verify

A patient-centered architecture creates a new challenge: if each patient controls their own encrypted data, how can population health statistics be computed?

### Building on AI Innovation

Recent work with Indonesian partners has demonstrated that AI can analyze patient data and generate meaningful clinical recommendations. This platform builds on that foundation to create an integrated system that can:
- Track whether recommendations were reviewed and acted upon
- Monitor patient progress against goals
- Trigger automated follow-up when patients deviate from care plans
- Maintain audit trails for clinical decision support

---

## The Vision: Patient-Centered, AI-Enhanced Care

We propose a platform built on four core principles:

### 1. The Patient Controls Their Health Record

Each patient gets their own encrypted health "vault"—a complete, longitudinal record that follows them across facilities and over time. Unlike traditional EHRs where the institution controls the data, the patient holds the encryption key. They decide who can access their record and what data to share.

This is not just a philosophical stance—it's a practical architecture. When patient data is siloed in facility databases, interoperability requires complex point-to-point integrations. When the patient's vault is the source of truth, any authorized system can read from and write to a single, consistent record.

### 2. AI Monitors and Supports Care Plans

The platform includes a Care Agent—an AI system that continuously monitors patient CarePlans and takes action when needed. This builds on existing AI recommendation work, structuring it within FHIR's CarePlan framework:

- **PlanDefinitions** encode clinical protocols (WHO SMART Guidelines, Indonesian national protocols)
- **CarePlans** are generated per-patient, tracking their specific goals, activities, and care team
- **The Care Agent** evaluates each patient's progress daily, comparing observations against goals
- **Actions** range from automated reminders to flagging cases for clinician review

Critically, the AI operates within guardrails. Routine monitoring and reminders are automated. But recommendations that affect treatment—medication changes, referrals, escalations—are queued for human review. The AI augments clinical decision-making; it does not replace it.

### 3. Standards-Based Interoperability

The platform speaks FHIR and implements SMART on FHIR for authorization. This means:
- Facility EMRs can push encounter summaries to the patient's vault after visits
- Clinicians can pull patient history before appointments
- The platform can submit required data to Satusehat
- Third-party apps (medication reminders, fitness trackers) can integrate with patient consent

Indonesia's investment in Satusehat creates a foundation for national interoperability. This platform complements Satusehat by providing the patient-controlled aggregation layer that makes longitudinal records possible.

### 4. Population Health Without Compromising Privacy

The platform enables ministry dashboards and program monitoring through a privacy-preserving **compute-at-write** architecture:

- When a patient interacts with the system (while their vault is decrypted), anonymous statistics are computed and stored separately
- These statistics contain no patient identifiers—only aggregate facts like district, age band, and condition codes
- Patients opt-in to sharing categories of their choosing (maternal health, immunizations, NCDs)
- The host never needs standing access to decrypt vaults for analytics—zero-knowledge is preserved

This enables questions like:
- "How many pregnant women in Jakarta Selatan have completed 4 ANC visits?"
- "What is the malaria case count in East Java this quarter?"
- "Which districts have the lowest DTP3 coverage?"

...without requiring a centralized database of identifiable patient records.

---

## How the Pieces Fit Together

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                                    THE PLATFORM                                          │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                          │
│   ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│   │                        PERSONAL HEALTH RECORD (PHR)                              │   │
│   │                                                                                  │   │
│   │   • Patient's encrypted vault (database-per-patient)                            │   │
│   │   • Complete longitudinal record (conditions, meds, labs, care plans)           │   │
│   │   • Patient controls encryption key                                             │   │
│   │   • SMART on FHIR API for authorized access                                     │   │
│   │   • Computes anonymous stats on write (for opted-in patients)                   │   │
│   └─────────────────────────────────────────────────────────────────────────────────┘   │
│                                          ▲                                               │
│                                          │                                               │
│                    ┌─────────────────────┴─────────────────────┐                        │
│                    │                                           │                        │
│              Reads/Writes                              Anonymous Stats                   │
│                    │                                     (no patient ID)                 │
│                    ▼                                           ▼                        │
│   ┌─────────────────────────────────────┐   ┌─────────────────────────────────────┐    │
│   │          CARE AGENT (AI)            │   │      POPULATION STATS DB            │    │
│   │                                     │   │                                     │    │
│   │ • Monitors active CarePlans daily   │   │ • Anonymous aggregate data          │    │
│   │ • Protocol + AI dual-engine         │   │ • No patient identifiers            │    │
│   │ • Triggers actions and escalations  │   │ • Ministry dashboards               │    │
│   │ • Human-in-the-loop for treatment   │   │ • Program monitoring (ANC, TB, EPI) │    │
│   └─────────────────────────────────────┘   └─────────────────────────────────────┘    │
│                                                                                          │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                   INTEGRATIONS                                           │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                          │
│   ┌───────────────┐  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐           │
│   │   Facility    │  │   Satusehat   │  │  Notification │  │   Community   │           │
│   │   EMRs        │  │  (Nat'l HIE)  │  │   Channels    │  │  Health Apps  │           │
│   │               │  │               │  │               │  │               │           │
│   │ • Puskesmas   │  │ • Patient ID  │  │ • WhatsApp    │  │ • OpenSRP     │           │
│   │ • Hospitals   │  │ • Care record │  │ • SMS         │  │ • CommCare    │           │
│   │ • Private     │  │ • Reporting   │  │ • Push        │  │ • CHW tools   │           │
│   └───────────────┘  └───────────────┘  └───────────────┘  └───────────────┘           │
│                                                                                          │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

### The Patient Journey

Consider Ibu Sari, a 32-year-old woman in Jakarta recently diagnosed with hypertension during pregnancy:

1. **Registration**: Sari creates her PHR vault at Puskesmas Menteng. She sets a passphrase that encrypts her data—the system cannot access her records without it.

2. **Encounter**: The doctor records her diagnosis, BP readings, and prescribes medication. This data is pushed to her vault and to Satusehat.

3. **CarePlan Created**: A CarePlan is generated from the "Hypertension in Pregnancy" PlanDefinition, with goals (BP < 140/90), scheduled activities (weekly BP checks, monthly visits), and her care team.

4. **AI Monitoring Begins**: Sari enables Care Agent monitoring. The AI now has standing access to her vault (with her consent) and will check her CarePlan daily.

5. **Self-Reporting**: Sari measures her BP at home and reports it via WhatsApp. The reading is added to her vault.

6. **AI Intervention**: After three elevated readings, the Care Agent flags her case for doctor review and sends her a message: "Your blood pressure readings have been high. Dr. Adi will review your case."

7. **Continuity**: When Sari travels to Surabaya and visits a clinic there, the clinician can pull her complete record (with her authorization), see the hypertension history, current medication, and active CarePlan.

8. **Population Health**: With Sari's consent, anonymous statistics about her pregnancy and hypertension contribute to district-level dashboards—without revealing her identity.

---

## Building on AI-Driven Clinical Recommendations

Existing work in Indonesia has demonstrated that AI can analyze patient data and generate actionable clinical recommendations. This platform builds on that foundation to create an integrated care management system with the following goals:

- **Formalize recommendations as CarePlan activities and Tasks** within the FHIR standard
- **Track the full lifecycle** of each recommendation (requested → in-progress → completed)
- **Enable continuous monitoring** with trigger-based re-evaluation as new data arrives
- **Automate patient and provider notifications** via WhatsApp, SMS, and push
- **Integrate with facility EMRs** via SMART on FHIR for seamless clinical workflows

The Care Agent uses a **dual-engine architecture**:

- **Protocol Engine**: Deterministic rules from PlanDefinitions (WHO SMART Guidelines, Indonesian protocols). When a pregnant woman reaches 28 weeks, schedule a glucose test. When BP exceeds threshold, flag for review.

- **AI Reasoning Layer**: Handles ambiguity, synthesizes across multiple conditions, generates personalized messaging, identifies patterns not captured in protocols. Powered by Claude via the Agent SDK.

This separation ensures that guideline-based care is systematic and auditable, while AI adds value in the spaces between protocols.

---

## Key Design Principles

| Principle | Implementation |
|-----------|----------------|
| **Patient data sovereignty** | Patient holds encryption key; host cannot access data without patient's consent |
| **Privacy by default** | Zero-knowledge architecture; data sharing is opt-in per use case |
| **AI with guardrails** | Routine monitoring automated; treatment decisions require human approval |
| **Standards-based** | FHIR R4 data model; SMART on FHIR authorization; WHO SMART Guidelines |
| **Deployable anywhere** | Runs on single server in-country or scales to cloud for millions of patients |
| **Population health enabled** | Anonymous statistics computed without compromising individual privacy |

---

## Document Structure

The remainder of this document covers:

1. **Architecture**: PHR vault model, encryption, storage
2. **SMART on FHIR**: Authorization, scopes, access patterns
3. **Care Agent**: Dual-engine design, scheduling, actions
4. **PHR-Agent Integration**: How they communicate, pre-authorization model
5. **Example Workflows**: Hypertension, ANC, TB, immunization
6. **Integration Interfaces**: EMRs, Satusehat, notification channels
7. **EMR and HIE Integration**: Data flows with facilities and national systems
8. **Population Health Analytics**: Privacy-preserving aggregate statistics

---

## Architecture

### Core "Vault" Model

Each patient gets their own encrypted SQLite database file - a "Vault". The vault contains all FHIR resources for that patient: Patient, Conditions, Observations, CarePlans, Tasks, etc.

```
┌─────────────────────────────────────────────────────────┐
│                    PHR Service                          │
├─────────────────────────────────────────────────────────┤
│  SMART on FHIR API Layer                                │
│  ├── Authorization Server (OAuth2)                      │
│  ├── FHIR REST API                                      │
│  └── Scope-based access control                         │
├─────────────────────────────────────────────────────────┤
│  Vault Manager                                          │
│  ├── Load vault on-demand from storage                  │
│  ├── Decrypt with user-provided session key             │
│  ├── Execute FHIR operations against SQLite             │
│  └── Re-encrypt and persist changes                     │
├─────────────────────────────────────────────────────────┤
│  Storage Backend (pluggable)                            │
│  ├── Local: /data/vaults/{uuid}.vault                   │
│  └── Cloud: s3://bucket/vaults/{uuid}.vault             │
└─────────────────────────────────────────────────────────┘
```

**Key insight**: The server never stores decryption keys. When a user authenticates, they provide (or derive) a session key that decrypts their vault for that session only.

### Dual-Mode Storage

The architecture supports both single-server and cloud deployments through a storage abstraction:

```
┌─────────────────────────────────────────────────────────┐
│                    Vault Storage Interface              │
├─────────────────────────────────────────────────────────┤
│  load(patient_id) → encrypted_bytes                     │
│  save(patient_id, encrypted_bytes)                      │
│  exists(patient_id) → bool                              │
└─────────────────────────────────────────────────────────┘
          │                              │
          ▼                              ▼
┌──────────────────┐          ┌──────────────────────────┐
│  LocalStorage    │          │  ObjectStorage           │
│  /data/vaults/   │          │  s3://bucket/vaults/     │
│  {uuid}.vault    │          │  {uuid}.vault            │
└──────────────────┘          └──────────────────────────┘
```

**Single-server mode:**
- Vaults stored as files in a directory
- SQLite files opened directly with encryption layer
- Connection pooling for concurrent access
- Handles thousands of patients on modest hardware

**Cloud scale mode:**
- Swap LocalStorage for ObjectStorage implementation
- Add caching layer (hot vaults in memory/local SSD)
- Stateless workers behind load balancer
- Handles hundreds of thousands of patients

---

## Encryption & Key Management

### Key Derivation Flow

When a patient registers, they create a passphrase. This derives their vault encryption key:

```
User Passphrase
    ↓
Argon2id(passphrase, salt)
    ↓
Vault Master Key (VMK) - encrypts SQLite file (AES-256-GCM)
```

**The host never sees the passphrase or VMK.** Key derivation happens client-side. The server only receives the derived key for the duration of a session.

### Session Flow

1. User authenticates (OAuth2 flow)
2. Client-side: user enters passphrase → derives VMK
3. Client sends VMK in encrypted channel (TLS) as session header
4. Server decrypts vault, processes requests, re-encrypts on write
5. Session ends → VMK discarded from server memory

### Key Recovery (Third-Party Escrow)

```
┌──────────────┐     ┌─────────────────┐     ┌──────────────┐
│   Patient    │────▶│  Escrow Service │────▶│  Recovery    │
│              │     │  (dedicated     │     │  Code stored │
│  VMK backup  │     │   service)      │     │  encrypted   │
└──────────────┘     └─────────────────┘     └──────────────┘
```

Patient exports their VMK (or recovery seed), encrypts it with the escrow service's public key, and stores it there. The PHR host and escrow service are intentionally separate - neither alone can access patient data.

---

## SMART on FHIR Implementation

### Authorization Server

The PHR acts as both FHIR resource server AND OAuth2 authorization server:

```
1. External app discovers endpoints:
   GET /.well-known/smart-configuration

2. App redirects patient to authorization:
   /authorize?scope=patient/Observation.read patient/CarePlan.read

3. Patient authenticates + provides vault key + consents to scopes

4. App receives authorization code → exchanges for access token

5. App calls FHIR API with token:
   GET /fhir/Patient/{id}/Observation
   Authorization: Bearer {token}
```

### Scope Mapping

| Scope | Access |
|-------|--------|
| `patient/Patient.read` | Demographics |
| `patient/Observation.read` | Vitals, lab results |
| `patient/CarePlan.read` | Care plans, goals |
| `patient/CarePlan.write` | Update care plan progress |
| `patient/*.read` | Full record read |

### Access Model for External Systems

| Scenario | Flow |
|----------|------|
| Trusted EMR (existing relationship) | Pre-authorized: patient grants once, EMR has persistent access token + stored VMK |
| New app/provider | Notification: request triggers message prompt, patient approves |
| Care Agent (AI) | Pre-authorized: patient enables monitoring, agent has standing access |

---

## Care Agent Architecture

The Care Agent monitors patient CarePlans and triggers actions using a dual-engine approach.

### Dual Engine Model

```
┌─────────────────────────────────────────────────────────────────┐
│                         Care Agent                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │           Protocol Engine (Deterministic)                │    │
│  │                                                          │    │
│  │  PlanDefinition $apply                                   │    │
│  │  ├── WHO SMART Guidelines (ANC, Immunization, HIV, TB)   │    │
│  │  ├── National protocols (Indonesia formulary, Satusehat) │    │
│  │  └── Facility-specific protocols                         │    │
│  │                                                          │    │
│  │  Evaluates:                                              │    │
│  │  ├── Timing rules (vaccine at 6wks, BP check weekly)     │    │
│  │  ├── Trigger conditions (if A1C > 7, then action X)      │    │
│  │  ├── Contraindication checks                             │    │
│  │  └── Generates: Tasks, ServiceRequests, Appointments     │    │
│  └─────────────────────────────────────────────────────────┘    │
│                            │                                     │
│                            ▼                                     │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │           AI Reasoning Layer (Adaptive)                  │    │
│  │                                                          │    │
│  │  Claude Agent SDK                                        │    │
│  │  ├── Interprets ambiguous situations                     │    │
│  │  ├── Synthesizes across multiple CarePlans               │    │
│  │  ├── Generates personalized messaging                    │    │
│  │  ├── Identifies patterns not in protocols                │    │
│  │  └── Recommends protocol adjustments for doctor review   │    │
│  └─────────────────────────────────────────────────────────┘    │
│                            │                                     │
│                            ▼                                     │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │           Action Dispatcher                              │    │
│  │  ├── Auto-execute (protocol-generated, low-risk)         │    │
│  │  ├── Human review (AI-generated, treatment changes)      │    │
│  │  └── Notifications, Tasks, ServiceRequests, Referrals    │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

### Engine Responsibilities

| Scenario | Engine | Example |
|----------|--------|---------|
| Child turns 6 weeks old | Protocol | $apply generates DTP1 vaccine Task per WHO schedule |
| BP reading entered | Protocol | Triggers "elevated BP" action if > threshold in PlanDefinition |
| Patient missed 3 appointments | AI | Analyzes history, crafts personalized re-engagement message |
| Conflicting medications across CarePlans | AI | Flags interaction, recommends consolidation for doctor |
| New WHO guideline released | Protocol | Update PlanDefinition, all active CarePlans pick up changes |
| "I'm feeling dizzy" via messaging | AI | Interprets symptom, cross-references meds/vitals, escalates appropriately |

### PlanDefinition as Source of Truth

```
Patient enrolled in Hypertension program
            │
            ▼
$apply(PlanDefinition/hypertension-who-2023, Patient/123)
            │
            ▼
CarePlan created with:
├── Goal: BP < 140/90
├── Activity: Weekly BP measurement (ServiceRequest)
├── Activity: Monthly follow-up (Appointment)
├── Activity: Medication review quarterly (Task)
└── Triggers: escalation rules encoded in PlanDefinition
```

### AI Adds Value When:

- Patient has multiple overlapping CarePlans (diabetes + hypertension + pregnancy)
- Unstructured input (chat messages, voice notes)
- Personalization beyond protocol ("this patient responds better to morning reminders")
- Edge cases the protocol doesn't cover
- Explaining clinical concepts to patients in accessible language

---

## PHR and Care Agent Integration

### System Overview

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                              COMPLETE SYSTEM ARCHITECTURE                               │
└────────────────────────────────────────────────────────────────────────────────────────┘

     ┌─────────────┐      ┌─────────────┐      ┌─────────────┐      ┌─────────────┐
     │   Patient   │      │   Provider  │      │  External   │      │ Government  │
     │   (Mobile/  │      │    (EMR)    │      │    Apps     │      │  Registry   │
     │    Web)     │      │             │      │             │      │ (Satusehat) │
     └──────┬──────┘      └──────┬──────┘      └──────┬──────┘      └──────┬──────┘
            │                    │                    │                    │
            │ SMART on FHIR      │ SMART on FHIR      │ SMART on FHIR      │ FHIR API
            │ + VMK              │ + Pre-auth VMK     │ + Pre-auth VMK     │
            ▼                    ▼                    ▼                    ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                   PHR SERVICE                                          │
├────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                        │
│  ┌──────────────────────────────────────────────────────────────────────────────────┐ │
│  │                         SMART on FHIR API Layer                                   │ │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐                   │ │
│  │  │  Authorization  │  │   FHIR REST     │  │  Scope-based    │                   │ │
│  │  │  Server (OAuth2)│  │   Endpoints     │  │  Access Control │                   │ │
│  │  │                 │  │                 │  │                 │                   │ │
│  │  │ /authorize      │  │ /fhir/Patient   │  │ patient/*.read  │                   │ │
│  │  │ /token          │  │ /fhir/CarePlan  │  │ patient/*.write │                   │ │
│  │  │ /.well-known/   │  │ /fhir/Task      │  │ user/*.read     │                   │ │
│  │  └─────────────────┘  └─────────────────┘  └─────────────────┘                   │ │
│  └──────────────────────────────────────────────────────────────────────────────────┘ │
│                                         │                                              │
│                                         ▼                                              │
│  ┌──────────────────────────────────────────────────────────────────────────────────┐ │
│  │                              Vault Manager                                        │ │
│  │                                                                                   │ │
│  │   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │ │
│  │   │ Key Cache   │    │   Decrypt   │    │   FHIR      │    │  Re-encrypt │      │ │
│  │   │ (in-memory, │───▶│   Vault     │───▶│   Query     │───▶│  & Persist  │      │ │
│  │   │ session-    │    │   (VMK)     │    │   Engine    │    │             │      │ │
│  │   │ scoped)     │    │             │    │   (SQLite)  │    │             │      │ │
│  │   └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘      │ │
│  │                                                                                   │ │
│  │   Pre-authorized VMKs stored encrypted with service key for:                      │ │
│  │   - Care Agent access (patient consented)                                         │ │
│  │   - Trusted EMR access (patient consented)                                        │ │
│  └──────────────────────────────────────────────────────────────────────────────────┘ │
│                                         │                                              │
│                                         ▼                                              │
│  ┌──────────────────────────────────────────────────────────────────────────────────┐ │
│  │                           Storage Backend                                         │ │
│  │   ┌─────────────────────────────┐    ┌─────────────────────────────┐             │ │
│  │   │  Single Server Mode         │    │  Cloud Mode                  │             │ │
│  │   │  /data/vaults/              │    │  s3://phr-vaults/            │             │ │
│  │   │    ├── {uuid-1}.vault.enc   │    │    ├── {uuid-1}.vault.enc    │             │ │
│  │   │    ├── {uuid-2}.vault.enc   │    │    ├── {uuid-2}.vault.enc    │             │ │
│  │   │    └── ...                  │    │    └── ...                   │             │ │
│  │   └─────────────────────────────┘    └─────────────────────────────┘             │ │
│  └──────────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                        │
├────────────────────────────────────────────────────────────────────────────────────────┤
│                              INTERNAL SERVICE BUS                                      │
│                    (Events: VaultUpdated, ObservationCreated, TaskDue)                 │
└───────────────────────────────────┬────────────────────────────────────────────────────┘
                                    │
                                    │ Events + FHIR API
                                    ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                  CARE AGENT SERVICE                                    │
├────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                        │
│  ┌──────────────────────────────────────────────────────────────────────────────────┐ │
│  │                              Scheduler                                            │ │
│  │   ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐                  │ │
│  │   │  Cron Jobs      │  │  Event Triggers │  │  Patient Queue  │                  │ │
│  │   │                 │  │                 │  │                 │                  │ │
│  │   │ Daily: scan all │  │ On: new         │  │ Prioritized by: │                  │ │
│  │   │ active CarePlans│  │ Observation     │  │ - CarePlan type │                  │ │
│  │   │                 │  │                 │  │ - Last checked  │                  │ │
│  │   │ Hourly: urgent  │  │ On: Task        │  │ - Risk level    │                  │ │
│  │   │ flags           │  │ completed       │  │                 │                  │ │
│  │   └─────────────────┘  └─────────────────┘  └─────────────────┘                  │ │
│  └──────────────────────────────────────────────────────────────────────────────────┘ │
│                                         │                                              │
│                                         ▼                                              │
│  ┌──────────────────────────────────────────────────────────────────────────────────┐ │
│  │                         Patient Context Loader                                    │ │
│  │                                                                                   │ │
│  │   1. Retrieve pre-authorized VMK for patient                                      │ │
│  │   2. Call PHR FHIR API to load:                                                   │ │
│  │      - Active CarePlans + Goals                                                   │ │
│  │      - Recent Observations (vitals, labs)                                         │ │
│  │      - Pending Tasks + ServiceRequests                                            │ │
│  │      - Upcoming Appointments                                                      │ │
│  │   3. Load relevant PlanDefinitions from library                                   │ │
│  │   4. Build patient context object                                                 │ │
│  └──────────────────────────────────────────────────────────────────────────────────┘ │
│                                         │                                              │
│                          ┌──────────────┴──────────────┐                              │
│                          ▼                              ▼                              │
│  ┌────────────────────────────────┐  ┌────────────────────────────────┐              │
│  │   Protocol Engine              │  │   AI Reasoning Layer           │              │
│  │   (Deterministic)              │  │   (Adaptive)                   │              │
│  │                                │  │                                │              │
│  │   PlanDefinition $apply        │  │   Claude Agent SDK             │              │
│  │                                │  │                                │              │
│  │   Input:                       │  │   Input:                       │              │
│  │   - Patient context            │  │   - Patient context            │              │
│  │   - PlanDefinition rules       │  │   - Protocol engine output     │              │
│  │   - Current date/time          │  │   - Historical patterns        │              │
│  │                                │  │   - Unstructured data          │              │
│  │   Output:                      │  │                                │              │
│  │   - Due Tasks                  │  │   Output:                      │              │
│  │   - Due ServiceRequests        │  │   - Personalized messages      │              │
│  │   - Trigger flags              │  │   - Risk assessments           │              │
│  │   - Standard notifications     │  │   - Recommendations            │              │
│  │                                │  │   - Edge case handling         │              │
│  └────────────────────────────────┘  └────────────────────────────────┘              │
│                          │                              │                              │
│                          └──────────────┬───────────────┘                              │
│                                         ▼                                              │
│  ┌──────────────────────────────────────────────────────────────────────────────────┐ │
│  │                           Action Queue                                            │ │
│  │                                                                                   │ │
│  │   ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐                  │ │
│  │   │  Auto-Execute   │  │  Human Review   │  │  Audit Log      │                  │ │
│  │   │                 │  │  Queue          │  │                 │                  │ │
│  │   │ - Reminders     │  │                 │  │ All actions     │                  │ │
│  │   │ - Routine tasks │  │ - Treatment Δ   │  │ logged with:    │                  │ │
│  │   │ - Low-risk      │  │ - AI-generated  │  │ - Timestamp     │                  │ │
│  │   │   notifications │  │ - Prescriptions │  │ - Trigger       │                  │ │
│  │   │                 │  │ - Referrals     │  │ - Engine used   │                  │ │
│  │   └─────────────────┘  └─────────────────┘  └─────────────────┘                  │ │
│  └──────────────────────────────────────────────────────────────────────────────────┘ │
│                                         │                                              │
└─────────────────────────────────────────┼──────────────────────────────────────────────┘
                                          │
                                          ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                              INTEGRATION LAYER                                         │
├────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                        │
│   ┌───────────────┐  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐          │
│   │ Notification  │  │ Task          │  │ EMR           │  │ Government    │          │
│   │ Channel       │  │ Dispatcher    │  │ Connector     │  │ Registry      │          │
│   │               │  │               │  │               │  │               │          │
│   │ - WhatsApp    │  │ - OpenSRP     │  │ - OpenMRS     │  │ - Satusehat   │          │
│   │ - SMS         │  │ - CommCare    │  │ - HAPI FHIR   │  │ - ABDM        │          │
│   │ - Email       │  │ - DHIS2       │  │ - Custom      │  │ - Custom      │          │
│   │ - Push        │  │ - Webhook     │  │               │  │               │          │
│   └───────┬───────┘  └───────┬───────┘  └───────┬───────┘  └───────┬───────┘          │
│           │                  │                  │                  │                   │
└───────────┼──────────────────┼──────────────────┼──────────────────┼───────────────────┘
            ▼                  ▼                  ▼                  ▼
     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
     │   Patient   │    │   Health    │    │   Provider  │    │ Government  │
     │   Phone     │    │   Worker    │    │    EMR      │    │   System    │
     └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

### Agent-PHR Communication Flow

The Care Agent accesses patient vaults through the same SMART on FHIR API as external clients, but with pre-authorized credentials:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CARE AGENT EVALUATION CYCLE                               │
└─────────────────────────────────────────────────────────────────────────────┘

Step 1: Scheduler triggers evaluation
─────────────────────────────────────
    Scheduler                          Patient Queue
        │                                   │
        │  "Time for daily CarePlan scan"   │
        ├──────────────────────────────────▶│
        │                                   │
        │◀──────────────────────────────────┤
        │   [patient-123, patient-456, ...] │
        │       (prioritized by risk)       │


Step 2: Load patient context via FHIR API
─────────────────────────────────────────
    Care Agent                           PHR Service
        │                                     │
        │  GET /fhir/CarePlan?patient=123     │
        │  Authorization: Bearer {agent-token}│
        │  X-Vault-Key: {pre-auth-vmk}        │
        ├────────────────────────────────────▶│
        │                                     │  ┌─────────────────┐
        │                                     │  │ 1. Validate tok │
        │                                     │  │ 2. Decrypt vault│
        │                                     │  │ 3. Query SQLite │
        │                                     │  │ 4. Return FHIR  │
        │                                     │  └─────────────────┘
        │◀────────────────────────────────────┤
        │   CarePlan Bundle (JSON)            │
        │                                     │
        │  GET /fhir/Observation?patient=123  │
        │       &date=gt2024-01-01            │
        ├────────────────────────────────────▶│
        │◀────────────────────────────────────┤
        │   Observation Bundle                │


Step 3: Evaluate with Protocol + AI engines
───────────────────────────────────────────
                    Care Agent
                        │
        ┌───────────────┴───────────────┐
        ▼                               ▼
┌───────────────────┐         ┌───────────────────┐
│  Protocol Engine  │         │  AI Layer         │
│                   │         │                   │
│  $apply(          │         │  "Patient has     │
│    PlanDef/htn,   │         │   missed 3 BP     │
│    patient-ctx    │         │   readings.       │
│  )                │         │   Suggest:        │
│                   │         │   personalized    │
│  → Task due:      │         │   re-engagement"  │
│    "Weekly BP"    │         │                   │
└─────────┬─────────┘         └─────────┬─────────┘
          │                             │
          └───────────────┬─────────────┘
                          ▼
              ┌───────────────────┐
              │  Combined Actions │
              │                   │
              │  1. Create Task   │
              │  2. Send message  │
              │  3. Flag CarePlan │
              └─────────┬─────────┘
                        │


Step 4: Write results back to PHR
─────────────────────────────────
    Care Agent                           PHR Service
        │                                     │
        │  POST /fhir/Task                    │
        │  {                                  │
        │    "resourceType": "Task",          │
        │    "status": "requested",           │
        │    "for": {"reference": "Patient/123"},
        │    "basedOn": [{"reference": "CarePlan/cp-1"}]
        │  }                                  │
        ├────────────────────────────────────▶│
        │                                     │  ┌─────────────────┐
        │                                     │  │ Write to vault  │
        │                                     │  │ Re-encrypt      │
        │                                     │  │ Persist         │
        │                                     │  └─────────────────┘
        │◀────────────────────────────────────┤
        │   Task/task-789 created             │


Step 5: Dispatch external actions
─────────────────────────────────
    Care Agent                        Integration Layer
        │                                     │
        │  notification.send(                 │
        │    patient_id=123,                  │
        │    message="Time to check BP",      │
        │    channel="whatsapp"               │
        │  )                                  │
        ├────────────────────────────────────▶│
        │                                     │  ┌─────────────────┐
        │                                     │  │ Route to        │
        │                                     │  │ WhatsApp        │
        │                                     │  │ provider        │
        │                                     │  └─────────────────┘
        │◀────────────────────────────────────┤
        │   delivery_id: msg-abc              │
```

### Pre-Authorization Model

When a patient enables Care Agent monitoring, a delegated access grant is created:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PRE-AUTHORIZATION SETUP                                   │
└─────────────────────────────────────────────────────────────────────────────┘

Patient enables "AI Health Monitoring" in their PHR settings:

    Patient App                          PHR Service
        │                                     │
        │  1. Patient authenticates           │
        │     (provides passphrase → VMK)     │
        ├────────────────────────────────────▶│
        │                                     │
        │  2. Patient consents to scopes:     │
        │     - patient/CarePlan.read         │
        │     - patient/CarePlan.write        │
        │     - patient/Observation.read      │
        │     - patient/Task.write            │
        │                                     │
        │  3. PHR creates delegated grant:    │
        │     - Wraps VMK with service key    │
        │     - Stores: {                     │
        │         patient_id,                 │
        │         delegate: "care-agent",     │
        │         scopes: [...],              │
        │         encrypted_vmk,              │
        │         expires: null (until revoked)
        │       }                             │
        │                                     │
        │◀────────────────────────────────────┤
        │   "AI Monitoring enabled"           │


Later, Care Agent accesses vault:

    Care Agent                           PHR Service
        │                                     │
        │  1. Request with service credentials│
        │     GET /fhir/CarePlan?patient=123  │
        │     Authorization: Bearer {svc-tok} │
        ├────────────────────────────────────▶│
        │                                     │
        │                                     │  2. PHR checks:
        │                                     │     - Valid service token?
        │                                     │     - Delegation exists for
        │                                     │       patient-123 → care-agent?
        │                                     │     - Requested scopes allowed?
        │                                     │
        │                                     │  3. PHR decrypts VMK using
        │                                     │     service key, loads vault
        │                                     │
        │◀────────────────────────────────────┤
        │   FHIR Bundle response              │


Patient can revoke at any time:

    Patient App                          PHR Service
        │                                     │
        │  DELETE /delegations/care-agent     │
        ├────────────────────────────────────▶│
        │                                     │  (deletes encrypted VMK grant)
        │◀────────────────────────────────────┤
        │   "AI Monitoring disabled"          │
```

### Event-Driven vs Scheduled Processing

The Care Agent supports both modes:

| Mode | Trigger | Use Case |
|------|---------|----------|
| **Scheduled** | Cron (daily, hourly) | Routine CarePlan reviews, appointment reminders |
| **Event-driven** | PHR emits event | Immediate response to new vitals, completed tasks |

```
Event-driven flow:

    Patient App              PHR Service              Event Bus              Care Agent
        │                         │                       │                       │
        │  POST Observation       │                       │                       │
        │  (new BP reading)       │                       │                       │
        ├────────────────────────▶│                       │                       │
        │                         │                       │                       │
        │                         │  Emit: ObservationCreated                     │
        │                         │  {patient: 123,       │                       │
        │                         │   type: "BP",         │                       │
        │                         │   value: "150/95"}    │                       │
        │                         ├──────────────────────▶│                       │
        │                         │                       │                       │
        │                         │                       │  Route to Care Agent  │
        │                         │                       ├──────────────────────▶│
        │                         │                       │                       │
        │                         │                       │   Agent evaluates:    │
        │                         │                       │   "BP > threshold,    │
        │                         │                       │    check CarePlan"    │
        │                         │                       │                       │
        │                         │◀──────────────────────┼───────────────────────┤
        │                         │   GET CarePlan        │                       │
        │                         │                       │                       │
        │                         ├──────────────────────▶│                       │
        │                         │   CarePlan data       │──────────────────────▶│
        │                         │                       │                       │
        │                         │                       │   "3rd high reading   │
        │                         │                       │    → escalate"        │
        │                         │                       │                       │
        │                         │◀──────────────────────┼───────────────────────┤
        │                         │   POST Task (urgent)  │                       │
        │                         │                       │                       │
        │◀────────────────────────┤                       │                       │
        │   Push notification:    │                       │                       │
        │   "Doctor will review"  │                       │                       │
```

---

## Example Care Agent Workflows

### Workflow 1: Hypertension Monitoring

```
Trigger: Daily check for patients with active Hypertension CarePlan

Agent evaluates:
├── Any BP readings this week?
├── Are readings in target range (per Goal)?
├── Medication adherence
└── Upcoming appointments

Actions:
├── No BP reading in 7 days?
│   └── Send reminder: "Time to check your blood pressure"
│
├── BP elevated (>140/90) single reading?
│   └── Send guidance: lifestyle tips, medication reminder
│
├── BP elevated 3+ consecutive readings?
│   └── Create Task for doctor review
│   └── Flag CarePlan as needs attention
│   └── Send message: "Your readings are high - doctor will review"
│
└── Monthly follow-up approaching?
    └── Send appointment reminder
```

### Workflow 2: Antenatal Care (ANC) - Pregnancy Follow-up

```
Trigger: Weekly check for patients with active ANC CarePlan

Agent evaluates:
├── Gestational age (from CarePlan start date)
├── Completed vs scheduled ANC visits
├── Recent vitals (weight, BP, fundal height)
├── Lab results (hemoglobin, HIV, urine protein)
└── Danger sign reports (bleeding, headache, swelling)

Actions:
├── Approaching visit milestone (e.g., 20 weeks)?
│   └── Send message: "Your next ANC visit is due. Tap to book appointment"
│
├── Missed scheduled visit by >7 days?
│   └── Create Task for community health worker: home visit
│   └── Send reminder with clinic hours
│
├── Danger sign reported or abnormal vitals?
│   └── Flag CarePlan as HIGH PRIORITY
│   └── Create urgent Task for doctor review
│   └── Send message: "Please visit the clinic today - [reason]"
│
├── Approaching delivery (36+ weeks)?
│   └── Send birth preparedness checklist
│   └── Ensure delivery facility is documented in CarePlan
│
└── Educational content triggers:
    └── Week 12: nutrition guidance
    └── Week 28: birth planning
    └── Week 36: newborn care prep
```

### Workflow 3: TB Treatment Adherence

```
Trigger: Daily check for patients on active TB CarePlan

Agent evaluates:
├── Treatment phase (intensive vs continuation)
├── Medication doses logged (self-reported or DOTS)
├── Days since last dose confirmation
├── Side effect reports
└── Sputum test schedule and results

Actions:
├── No dose logged today by 10am?
│   └── Send reminder: "Time to take your TB medication"
│
├── 2+ consecutive days missed?
│   └── Create urgent Task for health worker: contact patient
│   └── Send message: "We noticed you missed doses. Need help?"
│
├── Side effects reported (nausea, rash, vision changes)?
│   └── Flag for clinical review
│   └── Send acknowledgment: "Doctor will contact you"
│
├── Approaching sputum test milestone (month 2, 5, 6)?
│   └── Send message: "Lab test due this week" + location
│   └── Create ServiceRequest for sputum smear
│
├── Treatment completion approaching?
│   └── Schedule final evaluation appointment
│   └── Prepare treatment outcome documentation
│
└── CRITICAL: 2+ weeks non-adherent?
    └── Flag as "Lost to Follow-up Risk"
    └── Escalate to TB program coordinator
    └── Trigger home visit protocol
```

### Workflow 4: Child Immunization Schedule

```
Trigger: Weekly scan of patients with Immunization CarePlan (age 0-5)

Agent evaluates:
├── Child's current age
├── Immunizations received (from Immunization resources)
├── Immunizations due per national schedule
├── Catch-up vaccines needed (if any missed)
└── Contraindications documented

Actions:
├── Vaccine due within 2 weeks?
│   └── Send to caregiver: "Baby's [vaccine name] is due"
│   └── Include: what it prevents, clinic locations
│
├── Vaccine overdue by >4 weeks?
│   └── Create Task for health worker: follow-up call
│   └── Send message: "Your child is behind on vaccines - let's catch up"
│
├── Multiple vaccines due (catch-up scenario)?
│   └── Generate catch-up schedule
│   └── Flag for nurse review (co-administration rules)
│
├── Approaching age milestones?
│   └── 6 months: nutrition/complementary feeding guidance
│   └── 9 months: developmental milestone checklist
│   └── 12 months: summary of first-year immunizations
│
└── All vaccines complete for age?
    └── Send congratulations + next milestone date
    └── Update CarePlan status
```

---

## Integration Interfaces

The platform uses abstract interfaces for external integrations, making it vendor-agnostic:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Integration Layer                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌───────────────────┐  ┌───────────────────┐                   │
│  │ NotificationChannel│  │ TaskDispatcher    │                   │
│  ├───────────────────┤  ├───────────────────┤                   │
│  │ send(patient,     │  │ createTask(       │                   │
│  │      message,     │  │   assignee,       │                   │
│  │      priority)    │  │   description,    │                   │
│  │                   │  │   dueDate)        │                   │
│  │ Implementations:  │  │                   │                   │
│  │ ├─ WhatsApp       │  │ Implementations:  │                   │
│  │ ├─ SMS            │  │ ├─ OpenSRP        │                   │
│  │ ├─ Email          │  │ ├─ CommCare       │                   │
│  │ ├─ Push (mobile)  │  │ ├─ DHIS2          │                   │
│  │ └─ Webhook        │  │ └─ Custom webhook │                   │
│  └───────────────────┘  └───────────────────┘                   │
│                                                                  │
│  ┌───────────────────┐  ┌───────────────────┐                   │
│  │ EMRConnector      │  │ GovernmentRegistry│                   │
│  ├───────────────────┤  ├───────────────────┤                   │
│  │ pushEncounter()   │  │ submitBundle()    │                   │
│  │ pullPatient()     │  │ queryPatient()    │                   │
│  │ syncObservations()│  │                   │                   │
│  │                   │  │ Implementations:  │                   │
│  │ Implementations:  │  │ ├─ Satusehat (ID) │                   │
│  │ ├─ OpenMRS        │  │ ├─ NHDD (Kenya)   │                   │
│  │ ├─ HAPI FHIR      │  │ ├─ ABDM (India)   │                   │
│  │ └─ Custom FHIR    │  │ └─ Custom FHIR    │                   │
│  └───────────────────┘  └───────────────────┘                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Configuration Example

```yaml
integrations:
  notification:
    primary: whatsapp
    whatsapp:
      provider: turn  # or: twilio, meta, vonage
      api_key: ${WHATSAPP_API_KEY}
      fallback: sms
    sms:
      provider: africas_talking

  task_dispatch:
    provider: opensrp
    endpoint: https://opensrp.example.org/fhir

  government:
    provider: satusehat
    endpoint: https://api.satusehat.kemkes.go.id
    client_id: ${SATUSEHAT_CLIENT_ID}
```

---

## EMR and National HIE Integration

The PHR is designed to interoperate with provider EMRs and national health information exchanges. The patient's vault serves as their longitudinal record, receiving data from clinical encounters and sharing it with authorized systems.

### Complete Integration Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                         HEALTH INFORMATION ECOSYSTEM                                     │
└─────────────────────────────────────────────────────────────────────────────────────────┘

                           ┌─────────────────────────────────┐
                           │     National HIE / Registry     │
                           │         (e.g., Satusehat)       │
                           │                                 │
                           │  - Master Patient Index         │
                           │  - National ID linking          │
                           │  - Aggregate reporting          │
                           │  - Care continuity across       │
                           │    facilities                   │
                           └───────────────┬─────────────────┘
                                           │
                          ┌────────────────┼────────────────┐
                          │                │                │
                          ▼                ▼                ▼
              ┌───────────────────┐ ┌───────────────┐ ┌───────────────┐
              │   Hospital EMR    │ │  Clinic EMR   │ │  CHW App      │
              │   (OpenMRS)       │ │  (Puskesmas)      │ │  (OpenSRP)    │
              │                   │ │               │ │               │
              │ - Inpatient care  │ │ - Outpatient  │ │ - Community   │
              │ - Surgery         │ │ - Primary care│ │ - Home visits │
              │ - Diagnostics     │ │ - Pharmacy    │ │ - Screening   │
              └─────────┬─────────┘ └───────┬───────┘ └───────┬───────┘
                        │                   │                 │
                        │    SMART on FHIR  │                 │
                        │    (with consent) │                 │
                        │                   │                 │
                        └───────────────────┼─────────────────┘
                                            │
                                            ▼
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                                    PHR SERVICE                                           │
│                                                                                          │
│  ┌───────────────────────────────────────────────────────────────────────────────────┐  │
│  │                           SMART on FHIR Gateway                                    │  │
│  │                                                                                    │  │
│  │   Inbound (EMR → PHR):              Outbound (PHR → EMR/HIE):                     │  │
│  │   - Receive encounter summaries     - Share patient summary on request            │  │
│  │   - Receive lab results             - Push care plan updates                      │  │
│  │   - Receive prescriptions           - Submit to national registry                 │  │
│  │   - Receive diagnoses               - Respond to clinical queries                 │  │
│  └───────────────────────────────────────────────────────────────────────────────────┘  │
│                                            │                                             │
│                                            ▼                                             │
│  ┌───────────────────────────────────────────────────────────────────────────────────┐  │
│  │                              Patient Vaults                                        │  │
│  │                                                                                    │  │
│  │   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐                         │  │
│  │   │ Vault A  │  │ Vault B  │  │ Vault C  │  │ Vault D  │  ...                    │  │
│  │   │          │  │          │  │          │  │          │                         │  │
│  │   │ Patient's│  │ Patient's│  │ Patient's│  │ Patient's│                         │  │
│  │   │ complete │  │ complete │  │ complete │  │ complete │                         │  │
│  │   │ record   │  │ record   │  │ record   │  │ record   │                         │  │
│  │   └──────────┘  └──────────┘  └──────────┘  └──────────┘                         │  │
│  └───────────────────────────────────────────────────────────────────────────────────┘  │
│                                            │                                             │
│                                            ▼                                             │
│                                     Care Agent                                           │
│                                    (monitors plans)                                      │
│                                                                                          │
└─────────────────────────────────────────────────────────────────────────────────────────┘
                                            │
                                            ▼
                                    ┌───────────────┐
                                    │    Patient    │
                                    │               │
                                    │ - Views data  │
                                    │ - Grants access│
                                    │ - Self-reports│
                                    └───────────────┘
```

### EMR Integration Patterns

#### Pattern 1: Post-Encounter Push (EMR → PHR)

After a clinical encounter, the EMR pushes a summary to the patient's PHR:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EMR → PHR: POST-ENCOUNTER PUSH                            │
└─────────────────────────────────────────────────────────────────────────────┘

    Clinic EMR                                    PHR Service
        │                                              │
        │  Patient visit completed                     │
        │  EMR has pre-authorized SMART access         │
        │                                              │
        │  POST /fhir                                  │
        │  Bundle (type: transaction)                  │
        │  {                                           │
        │    entry: [                                  │
        │      Encounter (visit summary),              │
        │      Condition (new diagnosis),              │
        │      Observation (vitals, labs),             │
        │      MedicationRequest (prescriptions),      │
        │      DocumentReference (clinical notes)      │
        │    ]                                         │
        │  }                                           │
        │  Authorization: Bearer {emr-token}           │
        ├─────────────────────────────────────────────▶│
        │                                              │
        │                                              │  1. Validate token + scopes
        │                                              │  2. Load vault (pre-auth VMK)
        │                                              │  3. Merge resources into vault
        │                                              │  4. Update CarePlans if relevant
        │                                              │  5. Re-encrypt and persist
        │                                              │  6. Trigger Care Agent evaluation
        │                                              │
        │◀─────────────────────────────────────────────┤
        │  201 Created                                 │
        │  {                                           │
        │    entry: [                                  │
        │      {response: {status: "201", location: "Encounter/enc-123"}},
        │      {response: {status: "201", location: "Condition/cond-456"}},
        │      ...                                     │
        │    ]                                         │
        │  }                                           │


What gets stored in vault:

┌─────────────────────────────────────────────────────────────────────────────┐
│  Patient Vault (after EMR push)                                              │
│                                                                              │
│  Encounters:                                                                 │
│  ├── 2025-01-15: Puskesmas Menteng - Hypertension follow-up                      │
│  ├── 2024-12-01: District Hospital - Lab work                               │
│  └── 2024-11-20: Puskesmas Menteng - Initial diagnosis                           │
│                                                                              │
│  Conditions:                                                                 │
│  ├── Hypertension (active, diagnosed 2024-11-20)                            │
│  └── Pregnancy (active, EDD 2025-06-15)                                     │
│                                                                              │
│  Observations:                                                               │
│  ├── BP: 145/92 (2025-01-15)                                                │
│  ├── BP: 138/88 (2024-12-15)                                                │
│  └── Weight: 68kg (2025-01-15)                                              │
│                                                                              │
│  MedicationRequests:                                                         │
│  └── Amlodipine 5mg daily (active)                                          │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Pattern 2: Pre-Visit Pull (EMR ← PHR)

Before a visit, the EMR pulls the patient's history from the PHR:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EMR ← PHR: PRE-VISIT PULL                                 │
└─────────────────────────────────────────────────────────────────────────────┘

    Clinic EMR                                    PHR Service
        │                                              │
        │  Patient arrives for appointment             │
        │  EMR queries PHR for current record          │
        │                                              │
        │  GET /fhir/Patient/{id}/$everything          │
        │  ?_since=2024-01-01                          │
        │  Authorization: Bearer {emr-token}           │
        ├─────────────────────────────────────────────▶│
        │                                              │
        │                                              │  1. Validate token + scopes
        │                                              │  2. Load vault (pre-auth VMK)
        │                                              │  3. Query all resources
        │                                              │  4. Filter by scopes granted
        │                                              │
        │◀─────────────────────────────────────────────┤
        │  Bundle (searchset)                          │
        │  {                                           │
        │    entry: [                                  │
        │      Patient (demographics),                 │
        │      Condition[] (active problems),          │
        │      MedicationRequest[] (current meds),     │
        │      Observation[] (recent vitals/labs),     │
        │      CarePlan[] (active care plans),         │
        │      Immunization[] (vaccine history),       │
        │      AllergyIntolerance[] (allergies)        │
        │    ]                                         │
        │  }                                           │


EMR displays to clinician:

┌─────────────────────────────────────────────────────────────────────────────┐
│  Patient Summary (from PHR)                                                  │
│                                                                              │
│  Name: [From Patient resource]                                               │
│  DOB: 1990-03-15 | Gender: F | ID: 123456789                                │
│                                                                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐              │
│  │ Active Problems │  │ Current Meds    │  │ Allergies       │              │
│  │                 │  │                 │  │                 │              │
│  │ • Hypertension  │  │ • Amlodipine    │  │ • Penicillin    │              │
│  │ • Pregnancy     │  │   5mg daily     │  │                 │              │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘              │
│                                                                              │
│  Recent Vitals:                    Active Care Plans:                        │
│  • BP: 145/92 (Jan 15)             • Hypertension Management                 │
│  • Weight: 68kg (Jan 15)           • ANC Follow-up                           │
│                                                                              │
│  ⚠ Care Agent Flag: BP elevated 3 consecutive readings                      │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Pattern 3: Bidirectional Sync (Ongoing)

For tightly integrated EMRs, continuous sync keeps both systems current:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    BIDIRECTIONAL SYNC                                        │
└─────────────────────────────────────────────────────────────────────────────┘

         EMR                           PHR                           Patient App
          │                             │                                 │
          │                             │    Patient self-reports BP      │
          │                             │◀────────────────────────────────┤
          │                             │    Observation: BP 142/90       │
          │                             │                                 │
          │   Webhook: new Observation  │                                 │
          │◀────────────────────────────┤                                 │
          │   (or polling _since)       │                                 │
          │                             │                                 │
          │   EMR updates patient chart │                                 │
          │                             │                                 │
    ──────┼─────────────────────────────┼─────────────────────────────────┼──────
          │                             │                                 │
          │   Doctor adjusts medication │                                 │
          │   during telemedicine visit │                                 │
          │                             │                                 │
          │   POST MedicationRequest    │                                 │
          ├────────────────────────────▶│                                 │
          │                             │                                 │
          │                             │   Push notification:            │
          │                             │   "New prescription available"  │
          │                             ├────────────────────────────────▶│
          │                             │                                 │
```

### National HIE Integration (Satusehat Example)

The PHR can submit required data to national health registries while maintaining patient control:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PHR → NATIONAL HIE FLOW                                   │
└─────────────────────────────────────────────────────────────────────────────┘

                                                     ┌─────────────────────────┐
                                                     │       Satusehat         │
                                                     │   (National HIE - ID)   │
                                                     │                         │
                                                     │ • Master Patient Index  │
                                                     │ • Care continuity       │
                                                     │ • Public health reporting│
                                                     │ • Insurance claims      │
                                                     └────────────┬────────────┘
                                                                  │
                                                                  │ FHIR API
                                                                  │
┌─────────────────────────────────────────────────────────────────────────────┐
│                              PHR Service                                     │
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                    National HIE Connector                              │  │
│  │                                                                        │  │
│  │  Triggers for submission:                                              │  │
│  │  • New patient registration (demographics)                             │  │
│  │  • Notifiable disease diagnosed (TB, COVID, etc.)                      │  │
│  │  • Pregnancy registered (ANC enrollment)                               │  │
│  │  • Immunization administered                                           │  │
│  │  • Death recorded                                                      │  │
│  │                                                                        │  │
│  │  Process:                                                              │  │
│  │  1. Event triggers submission                                          │  │
│  │  2. Check patient consent for HIE sharing                              │  │
│  │  3. Build FHIR Bundle per HIE spec                                     │  │
│  │  4. Authenticate with HIE (OAuth2 client credentials)                  │  │
│  │  5. Submit Bundle                                                      │  │
│  │  6. Store HIE reference ID in vault                                    │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘


Submission flow:

    PHR Service                                  Satusehat
        │                                             │
        │  Patient diagnosed with TB                  │
        │  (notifiable disease)                       │
        │                                             │
        │  1. Check consent: HIE_SHARING = true       │
        │                                             │
        │  POST /fhir                                 │
        │  Bundle {                                   │
        │    Patient (with national ID),              │
        │    Condition (TB diagnosis),                │
        │    Encounter (where diagnosed),             │
        │    Organization (reporting facility)        │
        │  }                                          │
        │  Authorization: Bearer {service-token}      │
        ├────────────────────────────────────────────▶│
        │                                             │
        │                                             │  Validates, stores,
        │                                             │  assigns Satusehat IDs
        │                                             │
        │◀────────────────────────────────────────────┤
        │  Bundle (response)                          │
        │  {                                          │
        │    Patient: satusehat-id-123,               │
        │    Condition: satusehat-id-456              │
        │  }                                          │
        │                                             │
        │  2. Store Satusehat IDs in vault            │
        │     (for future reference/queries)          │
```

### Consent Model for External Systems

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PATIENT CONSENT SETTINGS                                  │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│  Data Sharing Preferences                                                    │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  Healthcare Providers                                                │    │
│  │                                                                      │    │
│  │  ☑ Puskesmas Menteng                                              │    │
│  │    └── Full access (read/write) - Pre-authorized                    │    │
│  │    └── Last access: Jan 15, 2025                                    │    │
│  │    └── [Revoke Access]                                              │    │
│  │                                                                      │    │
│  │  ☑ District Hospital                                                │    │
│  │    └── Read-only access - Pre-authorized                            │    │
│  │    └── Last access: Dec 1, 2024                                     │    │
│  │    └── [Revoke Access]                                              │    │
│  │                                                                      │    │
│  │  [+ Add New Provider]                                               │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  National Health Systems                                             │    │
│  │                                                                      │    │
│  │  ☑ Satusehat (Indonesia National HIE)                               │    │
│  │    └── Required for: insurance claims, care continuity              │    │
│  │    └── Shares: demographics, diagnoses, encounters                  │    │
│  │    └── Does NOT share: mental health notes, HIV status (unless req) │    │
│  │                                                                      │    │
│  │  ☐ Research Registry (optional)                                     │    │
│  │    └── De-identified data for approved studies                      │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │  AI Services                                                         │    │
│  │                                                                      │    │
│  │  ☑ Care Agent (AI Health Monitoring)                                │    │
│  │    └── Monitors: CarePlans, Observations, Tasks                     │    │
│  │    └── Can: send reminders, create tasks, flag for review           │    │
│  │    └── Cannot: prescribe, refer without doctor approval             │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Data Flow Summary

| Source | Direction | Destination | Data | Trigger |
|--------|-----------|-------------|------|---------|
| EMR | → | PHR | Encounter, Observations, Conditions, Medications | Post-encounter |
| PHR | → | EMR | Patient summary, CarePlan status | Pre-visit query |
| Patient App | → | PHR | Self-reported vitals, symptoms | Patient action |
| PHR | → | National HIE | Demographics, notifiable conditions | Registration, diagnosis |
| National HIE | → | PHR | Verified ID, records from other facilities | Patient consent + query |
| Care Agent | ↔ | PHR | CarePlan evaluation, Task creation | Scheduled + event-driven |
| PHR | → | CHW App | Tasks for follow-up | Care Agent action |

### Security Considerations

| Concern | Mitigation |
|---------|------------|
| EMR compromised | EMR only has scoped access per patient consent; can revoke |
| Data in transit | All connections TLS 1.3; FHIR payloads can be additionally signed |
| Credential theft | Short-lived tokens; refresh tokens rotated; anomaly detection |
| Over-sharing | Scope-based access; patient can restrict sensitive categories |
| National HIE breach | PHR is source of truth; HIE has subset; patient notified of access |

---

## Population Health Analytics

The PHR supports opt-in anonymous population health statistics while preserving zero-knowledge encryption. Patients can contribute to public health dashboards without compromising their privacy.

### Privacy Model

```
┌─────────────────────────────────────────────────────────────────┐
│                    DATA SHARING TIERS                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Tier 0: Private (Default)                                      │
│  └── Zero-knowledge, only patient decrypts                      │
│  └── No data leaves the vault                                   │
│                                                                 │
│  Tier 1: Anonymous Population Stats                             │
│  └── Zero-knowledge PRESERVED                                   │
│  └── Anonymous facts computed during patient sessions           │
│  └── No standing decrypt access, no patient identifiers         │
│                                                                 │
│  Tier 2: Program Enrollment (SMART pre-auth)                    │
│  └── Patient knowingly grants standing access                   │
│  └── Pre-authorized VMK for specific scopes                     │
│  └── Identifiable, for care coordination                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Tier 1: Compute-at-Write Architecture

When a patient interacts with their PHR (while vault is decrypted), anonymous statistics are computed and stored separately. This preserves zero-knowledge because no standing decryption access is needed.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         COMPUTE-AT-WRITE FLOW                                │
└─────────────────────────────────────────────────────────────────────────────┘

Patient submits data (e.g., Observation, Condition update)
                    │
                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           PHR Service                                        │
│                                                                              │
│   1. Decrypt vault with VMK (patient is authenticated)                       │
│                                                                              │
│   2. Write FHIR resource to vault                                            │
│                                                                              │
│   3. IF patient has Tier 1 enabled:                                          │
│      ┌────────────────────────────────────────────────────────────────┐     │
│      │  Compute Anonymous Contribution                                 │     │
│      │                                                                 │     │
│      │  Extract from vault:              Anonymize:                    │     │
│      │  - Patient.address.district  →    district (cleartext or hash) │     │
│      │  - Patient.birthDate          →    age_band: "25-34"           │     │
│      │  - Patient.gender             →    gender: "F"                  │     │
│      │  - Condition.code             →    conditions: ["pregnancy"]    │     │
│      │  - Observation (latest)       →    has_anemia: true             │     │
│      │  - CarePlan outcomes          →    outcomes: ["live_birth"]     │     │
│      │                                                                 │     │
│      │  Result (no patient ID, no name, no exact dates):               │     │
│      │  {                                                              │     │
│      │    "district": "Jakarta Selatan",                               │     │
│      │    "age_band": "25-34",                                         │     │
│      │    "gender": "F",                                               │     │
│      │    "conditions": ["pregnancy", "anemia"],                       │     │
│      │    "outcomes": ["live_birth"],                                  │     │
│      │    "period": "2025-Q1"                                          │     │
│      │  }                                                              │     │
│      └────────────────────────────────────────────────────────────────┘     │
│                                                                              │
│   4. Write contribution to Population Stats DB                               │
│                                                                              │
│   5. Re-encrypt vault and persist                                            │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
┌───────────────────┐   ┌───────────────────────────────────────────┐
│  Encrypted Vault  │   │  Population Stats DB                      │
│                   │   │                                           │
│  Patient's data   │   │  Anonymous contributions                  │
│  Only patient     │   │  - No patient IDs                         │
│  can decrypt      │   │  - No names or exact dates                │
│                   │   │  - Aggregatable for dashboards            │
│                   │   │                                           │
│                   │   │  Example queries:                         │
│                   │   │  - Pregnant women by district             │
│                   │   │  - Malaria cases this quarter             │
│                   │   │  - Vaccination coverage by age            │
└───────────────────┘   └───────────────────────────────────────────┘
```

### What Gets Contributed

Patients choose which categories of data to contribute:

| Category | Example Facts | Use Case |
|----------|---------------|----------|
| Demographics | District, age band, gender | Population pyramids, geographic distribution |
| Maternal Health | Pregnant, ANC visits completed, delivery outcome | ANC coverage, maternal mortality indicators |
| Infectious Disease | Malaria diagnosis, TB treatment status | Disease surveillance, outbreak detection |
| Immunization | Vaccines received by child's age | Coverage rates, catch-up needs |
| NCD | Hypertension, diabetes, on treatment | Chronic disease burden |

### Privacy Safeguards

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         PRIVACY CONTROLS                                     │
└─────────────────────────────────────────────────────────────────────────────┘

1. NO PATIENT IDENTIFIERS
   - No patient ID, name, phone, exact address
   - Only coarse location (district, not village)
   - Age bands, not exact birthdate
   - Quarter/month, not exact dates

2. PATIENT CONTROLS
   ┌─────────────────────────────────────────┐
   │  Settings: Anonymous Health Stats       │
   │                                         │
   │  ☑ Share demographic info               │
   │  ☑ Share maternal health status         │
   │  ☐ Share infectious disease status      │
   │  ☑ Share immunization status            │
   │  ☐ Share NCD status                     │
   │                                         │
   │  [Disable All]  [Save]                  │
   └─────────────────────────────────────────┘

3. k-ANONYMITY (optional enhancement)
   - Only submit contribution if ≥k patients match same profile
   - Prevents rare combinations from being identifiable
   - e.g., "pregnant woman in small village" might be unique

4. CONTRIBUTION IS ONE-WAY
   - Stats DB has no link back to vault
   - Cannot query "which patient contributed this"
   - No join key exists

5. DIFFERENTIAL PRIVACY (future enhancement)
   - Add statistical noise to aggregates
   - Provides mathematical privacy guarantees
```

### System Architecture with Population Stats

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    COMPLETE SYSTEM WITH ANALYTICS                            │
└─────────────────────────────────────────────────────────────────────────────┘

                              ┌─────────────────────┐
                              │   Population Health │
                              │   Dashboard         │
                              │                     │
                              │   - District maps   │
                              │   - Trend charts    │
                              │   - Program KPIs    │
                              └──────────┬──────────┘
                                         │ Read-only
                                         │ aggregates
                                         ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Population Stats DB                                  │
│                                                                              │
│   No patient IDs, only anonymous contributions                               │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ district        │ age_band │ gender │ conditions      │ period     │   │
│   ├─────────────────────────────────────────────────────────────────────┤   │
│   │ Jakarta Selatan │ 25-34    │ F      │ [pregnancy]     │ 2025-Q1    │   │
│   │ Bandung         │ 0-1      │ M      │ [immunized_dtp] │ 2025-Q1    │   │
│   │ Surabaya        │ 35-44    │ M      │ [hypertension]  │ 2025-Q1    │   │
│   │ ...             │ ...      │ ...    │ ...             │ ...        │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                                         ▲
                                         │ Anonymous
                                         │ contributions
                                         │ (no patient link)
┌─────────────────────────────────────────────────────────────────────────────┐
│                              PHR Service                                     │
│                                                                              │
│   On each patient write (while vault decrypted):                             │
│   - Compute anonymous contribution                                           │
│   - Store in Stats DB (separate from vault)                                  │
│                                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐                     │
│  │ Vault A  │  │ Vault B  │  │ Vault C  │  │ Vault D  │  ...                │
│  │(encrypted)│ │(encrypted)│ │(encrypted)│ │(encrypted)│                     │
│  │          │  │          │  │          │  │          │                     │
│  │ Tier1: ✓ │  │ Tier1: ✗ │  │ Tier1: ✓ │  │ Tier1: ✓ │                     │
│  │ (opted in)│ │(opted out)│ │(opted in)│  │(opted in)│                      │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘                     │
│       │                            │             │                           │
│       └────────────────────────────┼─────────────┘                           │
│                                    │                                         │
│                            Contributions                                     │
│                            (A, C, D only)                                    │
│                                    │                                         │
│                                    ▼                                         │
│                          Stats DB (above)                                    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Example Queries on Population Stats

| Query | SQL-like | Result |
|-------|----------|--------|
| Pregnant women by district | `SELECT district, COUNT(*) WHERE 'pregnancy' IN conditions GROUP BY district` | Jakarta Selatan: 1,247 |
| ANC coverage | `SELECT COUNT(*) WHERE 'anc_4_visits' IN outcomes / COUNT(*) WHERE 'pregnancy' IN conditions` | 78% |
| Malaria this quarter | `SELECT COUNT(*) WHERE 'malaria' IN conditions AND period = '2025-Q1'` | 3,421 |
| Child immunization by age | `SELECT age_band, vaccine, COUNT(*) WHERE age_band IN ('0-1', '1-2') GROUP BY age_band, vaccine` | DTP coverage by age |

### Key Properties

| Property | How It's Achieved |
|----------|-------------------|
| **Zero-knowledge preserved** | Stats computed only when patient provides VMK during normal use |
| **No backdoor access** | No standing decryption key for analytics |
| **Patient control** | Opt-in per category, can disable anytime |
| **No re-identification** | No patient ID in stats, coarse demographics only |
| **Real-time freshness** | Stats update as patients interact with PHR |
| **Ministry-friendly** | Standard SQL queries on aggregated data |

---

## Future Scope (Not in Initial Release)

- **Patient self-reporting via WhatsApp**: Conversational agent updating PHR
- **"Talk to your data"**: AI chat interface over health record
- **HealthPass / Shared Health Link**: Web-based record viewing
- **Multi-device sync**: Patient accessing vault from multiple devices
- **Offline support**: Care Agent functioning during connectivity gaps

---

## Open Questions

1. **FHIR version**: R4 vs R4B vs R5?
2. **SQLite encryption library**: SQLCipher vs custom AES wrapper?
3. **PlanDefinition authoring**: How are WHO SMART Guidelines loaded/updated?
4. **Audit logging**: How to log access without exposing PHI?
5. **Multi-language support**: How are notifications localized?
