# Features & Epics (MVP)

Listed in implementation-relevant order:

## 1. 📅 Appointment Overview
- **Short View:** Clean calendar overview displaying all scheduled tasks.
- **Detailed View:** Full job context and addresses available upon selection.
- **Completion Tracking:** Mark a job as done directly from the detail view; it is recolored and its calendar block is drawn to the actual end time.

> Status: see [Frontend](EN-Frontend), "Implemented Features" (calendar fully implemented, including the completed status).

## 2. ➕ Appointment Creation
- **Standard Input Form:** Fast manual entry interface (the only creation method in the MVP).
- **Voice/Audio Feature:** Hands-free appointment logging (backlog, not part of the MVP yet).

> Status: create/read/move/delete/complete for appointments is fully implemented (backend `AppointmentController`/`AppointmentService`, frontend `stores/appointments.ts` + overlays).

## 3. 🗺️ Location-Based Planning
- Smart location grouping to **minimize driving time** between service calls.
- Dynamically slots smaller tasks near the previous job site into the daily schedule.

> Status: not yet implemented.

## 4. ⏱️ Time-Based Planning
- Automated scheduling and rescheduling maintaining safe buffer times.
- **Predefined Templates:** Instant creation of standardized services (e.g., basement cleaning, grounds maintenance).

> Status: not yet implemented.

## 5. 📦 Material Planning
- Attach required tools and materials directly to jobs to prevent extra supply runs.

> Status: material input per appointment exists in the form/detail overlay (`AppointmentMaterialInput.vue`, material checklist in `AppointmentDetailDrawer.vue`).

## 6. 🚗 Route Optimization
- Route optimization and map display run exclusively via **Leaflet**, embedded directly in the appointment summary.

> Status: not yet implemented.

## 7. 🔒 Fixed Appointments
- Lock specific appointments so automated AI scheduling leaves them untouched.

> Status: implemented (move-lock guard in the backend, "unverschiebbar" toggle in the frontend form).

## 8. 🔄 Recurring Appointments
- Set up automatic recurring schedules (e.g., maintenance every 3 months) without manual oversight.

> Status: implemented. A recurring appointment eagerly creates a fixed horizon of 12 future occurrences sharing one `seriesId`, each independently movable/lockable/deletable.

---

## 📋 Backlog & Future Features
- Native mobile porting to **Android** & **iOS**
- Voice/audio appointment capture (see Feature 2)

## 🐳 Docker & Deployment

### Local Development with Docker
Both services are planned to run in containers, each with its own multi-stage `Dockerfile` and orchestrated locally via Docker Compose (not yet added to the repository):
- **Frontend:** built with Vite, then served by nginx.
- **Backend:** built with Maven, packaged as an executable jar, run on a slim JRE base image.

PostgreSQL and MongoDB stay hosted (Supabase/Neon.tech, MongoDB Atlas) and are **not** part of the Compose setup.

### Deployment

| Service  | Platform          | Notes                                                                                           |
|----------|-------------------|---------------------------------------------------------------------------------------------------|
| Frontend | **Oracle Cloud**  | Built with Vite (`npm run build`); the resulting `dist` folder is deployed directly, without a Dockerfile |
| Backend  | **Oracle Cloud**  | Built with Maven into an executable jar, run directly on Oracle Cloud Infrastructure (OCI) (`java -jar ...`), without a Dockerfile |

Both services deploy their build output directly (the frontend's `dist` folder, the backend's executable jar) — no Docker image or container registry is used for this deployment.
