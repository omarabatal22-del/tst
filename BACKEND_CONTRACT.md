# Backend Contract Spec — Antigravity Build Brief

> **Purpose.** This document is the authoritative spec for bringing the C# backend (`src/Healthcare.*`) into alignment with the already-built Next.js frontend (`src/app`, `src/lib`). The **frontend TypeScript interfaces in `src/lib/*.ts` are the source of truth.** Every endpoint must return JSON that deserializes cleanly into the matching interface.
>
> **Do not modify any frontend code.** Build/reshape the backend only. The frontend will be wired up afterwards.

---

## 0. Ground rules

1. **Architecture.** .NET 10, Clean Architecture, CQRS + MediatR. Five projects:
   - `Healthcare.Domain` — entities (`BaseEntity`/`AuditableEntity`, `ISoftDelete`, domain events). No outward dependencies.
   - `Healthcare.Application` — `Features/<Module>/{Commands,Queries,EventHandlers}`, `*Dto.cs`, `Common/Interfaces`, FluentValidation validators, MediatR handlers, `ValidationBehavior`/`LoggingBehavior` pipeline.
   - `Healthcare.Persistence` — EF Core, `ApplicationDbContext`, `Configurations/*Configuration.cs` (one `IEntityTypeConfiguration` per entity), `Migrations`, `DatabaseSeeder`, audit/soft-delete/outbox interceptors. **Provider: Neon PostgreSQL (Npgsql).**
   - `Healthcare.Infrastructure` — services (email, sms, files, ML/triage, jobs).
   - `Healthcare.API` — controllers inherit `ApiControllerBase` (exposes `Mediator`), JWT auth, Serilog, CORS, Scalar/OpenAPI.
2. **JSON casing.** Serialize **camelCase**. Field names must match the TS interfaces exactly (`nextAvailable`, `availableToday`, `feeUsd`, `reviewCount`, `specialtySlug`, `aiScore`, …).
3. **Slugs.** Where the frontend routes by `slug` (doctors, clinics, branches), the API must accept and return `slug` in addition to the DB `Guid` id.
4. **Lists.** Use the existing `PaginatedList<T>` for paginated list endpoints. Where the frontend loads a fixed full set (specialties, services, amenities, insurers, clinics), a plain array response is fine.
5. **Conventions.** One command/query per folder: `*Command.cs` / `*CommandHandler.cs` / `*CommandValidator.cs`, DTOs as `*Dto.cs`, one `IEntityTypeConfiguration` per entity, and **a migration for every schema change**. Mirror `DoctorsController.cs` / `ListDoctorsQuery`.
6. **Seeding.** Extend `DatabaseSeeder` so the DB is populated with data equivalent to the frontend mock (`src/lib/*.ts`) — same slugs, same lookup ids — so every page renders against real endpoints.
7. **Auth.** Patient-scoped data requires the owning patient; provider/admin endpoints require those roles (`[Authorize(Roles = ...)]`). Public marketing reads (doctor list, clinic list) may be `[AllowAnonymous]`.
8. **Status legend below:** ✅ exists · ♻️ exists, reshape to match · 🆕 build new.

---

## 1. Module → endpoint → DTO → TS interface map

| Frontend page / consumer | Status | Endpoint (suggested) | DTO | TS interface (`src/lib/*`) |
|---|---|---|---|---|
| `(auth)/login`, `signup`, `verification-pending` | ♻️ | `POST /api/auth/login`, `/register-patient`, `/refresh-token`, `/verify-email`, `/forgot-password`, `/reset-password`, `/logout` | `AuthResponseDto` | login/signup forms |
| `(marketing)/doctors` (list + filters) | ♻️ | `GET /api/doctors?specialtySlug=&availableToday=&videoVisit=&q=&pageNumber=&pageSize=` | `DoctorDto` | `Doctor`, `Specialty` (`doctors.ts`) |
| `(marketing)/doctors/[slug]` | ♻️ | `GET /api/doctors/{slug}` | `DoctorDto` (with `reviews`) | `Doctor`, `Review` |
| Specialties filter chips | 🆕 | `GET /api/specialties` | `SpecialtyDto` | `Specialty` (`SPECIALTIES`) |
| `(marketing)/clinics` (list + filters) | 🆕 | `GET /api/clinics?type=&specialtySlug=&governorate=&pageNumber=&pageSize=` | `MedicalFacilityDto` | `MedicalFacility` (`clinics.ts`) |
| `(marketing)/clinics/[clinicSlug]` | 🆕 | `GET /api/clinics/{clinicSlug}` | `MedicalFacilityDto` (with `branchIds`, `reviews`) | `MedicalFacility` |
| `(marketing)/clinics/[clinicSlug]/branches/[branchSlug]` | 🆕 | `GET /api/clinics/{clinicSlug}/branches/{branchSlug}` | `BranchDto` | `Branch`, `WeeklyHours` |
| Branch → doctors + schedule | 🆕 | `GET /api/branches/{branchId}/doctors`, `GET /api/schedules?doctorSlug=&branchId=` | `DoctorDto[]`, `DoctorBranchScheduleDto` | `DoctorBranchSchedule` |
| Clinic lookups (services/amenities/insurers) | 🆕 | `GET /api/services`, `/api/amenities`, `/api/insurers` | `ServiceDto`/`AmenityDto`/`InsuranceDto` | `Service`,`Amenity`,`Insurance` |
| `(marketing)/book` + `book/[slug]` | ♻️ | `POST /api/appointments`, `GET /api/doctors/{slug}/availability` | `AppointmentDto`, `DaySlotDto` | `Appointment`, `DaySlot`, `TIME_SLOTS` |
| `(marketing)/assistant`, `ai-chat` | ♻️🆕 | `POST /api/assistant/messages`, `GET /api/assistant/conversation` | `ChatMessageDto` | `ChatMessage` (`assistant-data.ts`) |
| `(auth)/welcome` onboarding | 🆕 | `GET /api/onboarding/questions`, `PUT /api/onboarding` | `OnboardingDto`, `OnboardingQuestionDto` | `OnboardingData`, `OnboardingQuestion` |
| `(app)/dashboard` (home) | ♻️🆕 | `GET /api/dashboard/summary` | `DashboardSummaryDto` | `HealthStat`,`Goal`,`Appointment`,`Medication`,`QuickAction` |
| `(app)/dashboard/appointments` | ♻️ | `GET /api/appointments/mine?status=upcoming\|past` | `AppointmentDto` | `Appointment` |
| `(app)/dashboard/medications` | 🆕 | `GET /api/medications`, `POST /api/medications/{id}/refill`, `PATCH /api/medications/{id}/taken` | `MedicationDto` | `Medication` |
| `(app)/dashboard/records` | 🆕 | `GET /api/records` | `RecordEntryDto` | `RecordEntry` |
| `(app)/dashboard/settings` | ♻️ | `GET/PUT /api/patients/me` | `PatientDto` | patient profile |
| Health metrics / vitals tiles | 🆕 | `GET /api/health-metrics` | `HealthMetricDto` | `HealthStat`, `Goal` |
| `provider/dashboard` | 🆕 | `GET /api/provider/dashboard` | `ProviderDashboardDto` | `PROVIDER_STATS`,`ProviderTask` |
| `provider/patients` + `[slug]` | 🆕 | `GET /api/provider/patients`, `GET /api/provider/patients/{id}` | `RosterPatientDto` | `RosterPatient`,`RosterVital` |
| `provider/schedule` | 🆕 | `GET /api/provider/schedule?range=today\|upcoming\|past` | `ScheduleVisitDto` | `ScheduleVisit` |
| `provider/messages` | ♻️ | `GET /api/provider/messages`, `GET /api/provider/messages/{patientId}`, `POST .../{patientId}` | `MessageThreadDto`,`MessageDto` | `MessageThread`,`Message` |
| `provider/settings` | ♻️ | `GET/PUT /api/doctors/me` | `DoctorDto` | provider profile |

---

## 2. Field-level contracts (exact shapes the JSON must satisfy)

### 2.1 Doctor — `♻️ reshape` (`src/lib/doctors.ts`)
The existing `DoctorDto` is missing most of these. Add them.
```ts
Doctor {
  slug: string; name: string;
  specialty: string;        // label, e.g. "Cardiology"
  specialtySlug: string;    // FK → specialty.slug
  title: string; location: string;
  distanceMi: number; rating: number; reviewCount: number;
  experienceYears: number; feeUsd: number;
  nextAvailable: string;    // label, e.g. "Today, 4:30 PM"
  availableToday: boolean; videoVisit: boolean;
  bio: string;
  languages: string[]; education: string[]; focusAreas: string[];
  reviews: Review[];        // { author, rating, date, body }
  primaryClinicId?: string; // facility slug
  clinicIds?: string[];     // facility slugs
}
```
Notes: `reviews` embedded on the detail response. `primaryClinicId`/`clinicIds` reference `MedicalFacility.slug`. List filters used by the UI: `specialtySlug`, `availableToday`, `videoVisit`, free-text `q`.

### 2.2 MedicalFacility + Branch — `🆕 new module` (`src/lib/clinics.ts`)
```ts
FacilityType = "clinic"|"medical_center"|"hospital"|"diagnostic_center"
  |"laboratory"|"radiology_center"|"dental_center"|"eye_center"|"physiotherapy_clinic";

MedicalFacility {
  id: string; slug: string; name: string; type: FacilityType;
  tagline: string; description: string;
  rating: number; reviewCount: number;
  specialtySlugs: string[]; serviceIds: string[]; amenityIds: string[];
  insuranceIds: string[]; branchIds: string[];
  featured: boolean; aiScore: number;  // 0..100, drives "AI Recommended" sort
  reviews: Review[];
}

Branch {
  id: string; slug: string; facilityId: string; name: string;
  address: { governorate: string; city: string; area: string; street: string };
  geo: { lat: number; lng: number };
  phone: string;
  workingHours: WeeklyHours;   // see below
  parking: boolean; wheelchair: boolean;
  doctorIds: string[];         // doctor slugs practicing at this branch
}

// WeeklyHours: keys mon..sun, each value is {open,close} OR the string "closed"
WeeklyHours = Record<"mon"|"tue"|"wed"|"thu"|"fri"|"sat"|"sun", {open:string;close:string} | "closed">;

DoctorBranchSchedule { doctorId: string; branchId: string; feeUsd: number; slots: string[] }
```
**WeeklyHours serialization is the trickiest part:** each day is a union of an object or the literal string `"closed"`. Model it so the JSON emits either `{"open":"09:00 AM","close":"09:00 PM"}` or `"closed"` per day. Store as `jsonb` in Postgres (owned type / value converter) rather than 7 column pairs. `address` and `geo` are also nested objects → `jsonb` owned types.

Seed lookups that MUST match exactly (ids are FKs the frontend already references):
- **Services:** `consultation, lab-tests, x-ray, ultrasound, ecg, physiotherapy, vaccination, minor-surgery`
- **Amenities:** `parking, pharmacy, lab, wheelchair, wifi, cafe, kids-area`
- **Insurers:** `axa, allianz, metlife, bupa, misr-insurance, self-pay`
- **Specialties:** `cardiology, neurology, pediatrics, orthopedics, dermatology, ophthalmology, general, internal`

Endpoints need server-side equivalents of these selector functions: filter by `specialtySlug`/`type`/`governorate`, sort by `aiScore` (recommended) or `rating` (related), `getBranch(clinicSlug, branchSlug)`, `getDoctorsForBranch`, `getScheduleForDoctorAtBranch`.

### 2.3 Appointment — `♻️ reshape` (`src/lib/dashboard-data.ts`)
```ts
Appointment {
  doctorSlug: string; doctorName: string; specialty: string;
  date: string; time: string;            // display strings ("Jun 30, 2026", "4:30 PM")
  mode: "In-person" | "Video visit";
  status: "Confirmed" | "Pending";
  facilityId?: string; branchId?: string;
}
```
The patient dashboard splits into `upcoming` / `past`. Provide both via `GET /api/appointments/mine?status=`.

### 2.4 Patient dashboard widgets — `🆕` (`src/lib/dashboard-data.ts`)
```ts
HealthStat { label; value; unit; trend; trendUp: boolean; icon; tile }   // icon/tile are UI hints — see note
Goal       { label; current: number; target: number; unit; icon; color }
Medication { name; dose; schedule; refillIn: string; taken: boolean }
RecordEntry{ date; title; doctor; type: "Visit"|"Lab"|"Imaging"|"Prescription"|"Vaccine"; summary }
```
**Icon/tile/color note:** fields like `icon`, `tile`, `color`, `tone` are presentation hints the frontend maps from Lucide icons & Tailwind classes. The backend should NOT send React components. Two acceptable options — pick one and document it:
- (a) omit them from the DTO and let the frontend derive them from a stable key (e.g. `label`); or
- (b) return them as plain strings (`tile: "bg-coral"`, `icon: "HeartPulse"`).
Recommend **(a)** for medications/records (pure data) and **(b)** for the fixed metric tiles where the mapping is 1:1.

### 2.5 AI Assistant — `♻️ map onto Triage/AI infra` (`src/lib/assistant-data.ts`)
```ts
ChatMessage {
  id: string; role: "user"|"assistant"; content: string;
  suggestions?: string[];
  recommendations?: { doctorSlugs?: string[]; clinicSlugs?: string[] };
}
```
Persist a per-user conversation. `POST /api/assistant/messages` takes the user's text, returns the assistant `ChatMessage` (reuse existing Triage / symptom-extraction / AI services — do **not** duplicate the ML pipeline). `recommendations` returns doctor/clinic **slugs** so the UI can link out.

### 2.6 Onboarding — `🆕` (`src/lib/onboarding-data.ts`)
`GET /api/onboarding/questions` → `PATIENT_ONBOARDING_QUESTIONS` shape `{ id, question, options[] }`.
`PUT /api/onboarding` persists the `OnboardingData` shape (role, basic, personal, patient-medical, preferences, and doctor professional/verification/links fields) per user. Reference enums: `GENDERS`, `BLOOD_TYPES`, `EXPERIENCE_RANGES`.

### 2.7 Provider portal — `🆕` (`src/lib/dashboard-data.ts`, PROVIDER section)
```ts
RosterPatient {
  id: string;            // slug used in URL
  name; age: number; gender: "Female"|"Male"|"Other";
  primaryCondition; status: "Active"|"Needs review"|"Stable"|"New";
  lastVisit; nextVisit; mode: "In-person"|"Video visit";
  phone; email; notes;
  vitals: RosterVital[];      // { label, value, unit, icon, tile }
  medications: Medication[];  // reuse 2.4
  records: RecordEntry[];     // reuse 2.4
}
ScheduleVisit {
  patientId; patientName; time; date; reason;
  mode: "In-person"|"Video visit";
  status: "Confirmed"|"Pending"|"Checked in"|"Completed";
}
MessageThread { patientId; patientName; preview; time; unread: number; messages: Message[] }
Message       { from: "patient"|"provider"; body; time }
ProviderTask  { label; patientName; due; done: boolean; icon }
```
`provider/schedule` needs `today` / `upcoming` / `past` buckets. `provider/dashboard` needs the 4 stat tiles (active patients, today's visits, unread messages, pending tasks) + tasks list. Provider endpoints are scoped to the signed-in doctor and require the Doctor/Provider role.

---

## 3. Work checklist for Antigravity

**A. Reshape existing (♻️) — align DTO field names/types to §2, add migrations:**
- [ ] `DoctorDto` → full §2.1 shape (+ `slug`, reviews, clinic links, availability flags). Add list filters.
- [ ] `AppointmentDto` → §2.3 (display strings, `mode`/`status` enums, facility/branch ids, mine?status filter).
- [ ] `MessageDto`/conversation → provider thread shape §2.7.
- [ ] `PatientDto`/`DoctorDto` self endpoints for settings pages.
- [ ] Confirm Auth endpoints cover login/register/refresh/verify/forgot/reset/logout.

**B. New modules (🆕) — entity + config + migration + CQRS + validators + seed:**
- [ ] Clinics: `MedicalFacility`, `Branch` (+ `jsonb` owned types for address/geo/workingHours), `DoctorBranchSchedule`.
- [ ] Lookups: Specialty, Service, Amenity, Insurance (seed exact ids from §2.2).
- [ ] Medications, MedicalRecords, HealthMetrics/Vitals, Goals.
- [ ] Onboarding persistence + questions endpoint.
- [ ] AI Assistant conversation/message persistence (reuse Triage/AI infra).
- [ ] Provider portal: roster, schedule buckets, dashboard stats, tasks.

**C. Cross-cutting:**
- [ ] `System.Text.Json` camelCase global config; verify enum string serialization (`JsonStringEnumConverter`) for `mode`/`status`/`type` unions.
- [ ] FluentValidation validator for every new command.
- [ ] Soft-delete + audit via existing interceptors on all new entities.
- [ ] Role-based authorization on patient-scoped vs provider/admin endpoints.
- [ ] Read connection string from `ConnectionStrings:DefaultConnection` — never hardcode.
- [ ] Extend `DatabaseSeeder` to mirror `src/lib/*.ts` (same slugs/ids) — 6 doctors, 5 clinics, 8 branches, 14 schedules, 8 roster patients, etc.

**D. Acceptance:**
- [ ] `dotnet build` clean; `dotnet ef database update` applies all migrations.
- [ ] Existing `Healthcare.Tests` pass; new handlers have tests in the same style.
- [ ] Every `src/lib/*.ts` interface is satisfied by at least one endpoint's JSON (camelCase, slugs present, enum strings exact).
- [ ] This file kept up to date as the contract evolves.

**Constraints:** modify only `src/Healthcare.*`, `Healthcare.sln`, and this file. Do **not** touch `src/app`, `src/lib`, `src/components`, or any `.tsx`/`.ts` frontend file. Do not change target framework or DB provider.
