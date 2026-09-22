# Frontend

## Purpose
Contains the complete Vue.js 3 application of the Real-Estate-Maintenance-Optimizer (calendar view, appointment creation, route optimization).

## Technologies
Vue.js 3, PrimeVue 4, Vue.cal (calendar view), Vue Router, Axios, Leaflet (appointment map on the overview page, and later the basis for the planned route optimization)

## Folder Structure

### `public/`
Static files copied as-is by the build process (e.g. `favicon.ico`, `index.html`, static images). Assets that are imported or reused in code do not belong here; they belong in an assets folder under `src/`.

### `src/`
- **`components/`** – Reusable UI building blocks, one component per file, filename in PascalCase (e.g. `AppointmentFormDialog.vue`). No business logic or direct API calls inside components; use `composables/` or `services/` instead. Split into `components/layout/` (`AppHeader.vue`, `AppFooter.vue`, `NavigationMenu.vue`), `components/calendar/` (`AppCalendar.vue` wraps `vue-cal`, alongside `CalendarToolbar.vue`, `CalendarDayHeader.vue`, `CalendarEventCard.vue`), `components/appointments/` (`AppointmentFormDialog.vue`, `AppointmentDetailDrawer.vue`, `AppointmentPropertySelect.vue`, `AppointmentMaterialInput.vue`, `AppointmentAiSuggestionBanner.vue`), `components/properties/` (`PropertyList.vue`, `PropertyCard.vue`, `PropertyCreateCard.vue` for the pinned "add property" card, `PropertyFormDialog.vue` for its creation dialog, `PropertyLocationPreviewMap.vue` for the dialog's Leaflet location preview), `components/overview/` (`DailyAppointmentList.vue`, `DailyAppointmentCard.vue`), and `components/map/` (`AppointmentMapCard.vue` for the card frame, `AppointmentMap.vue` wraps Leaflet).
- **`views/`** – Pages / route targets, one view per route, filename usually suffixed with `View` (e.g. `CalendarView.vue`). Views orchestrate components and should contain as little own logic as possible.
- **`router/`** – Central Vue Router configuration: route definitions, mapping to views, navigation guards, lazy-loading.
- **`services/`** – Axios-based API clients for communicating with the Spring Boot backend as well as with external services, one service per business domain (e.g. `versionService.ts`, `appointmentService.ts`, `propertyService.ts`, `geocodingService.ts` for address resolution via the OpenStreetMap Nominatim API).
- **`stores/`** – Global state management (Pinia). `stores/appointments.ts` is the first real use of Pinia in this app — needed because the header's "+Termin" button and the calendar overlay must act on the same state. `stores/properties.ts` holds the loaded properties plus the property create-dialog state, shared between the "Immobilien" list, its pinned create card, and the appointment form's "Objekt" dropdown. No direct API access inside a store, use `services/` instead.
- **`composables/`** – Reusable Vue Composition functions, naming convention `useXxx` (e.g. `useCalendarNavigation`, `useCalendarAppointments`, `useAppointmentDeleteConfirmation`, `usePropertyAppointmentSummaries`, `useTodaysAppointments`, `useAppointmentMapMarkers`).
- **`types/`** – Hand-written TypeScript types plus ambient shims for untyped packages (e.g. `vue-cal-shims.d.ts`).
- **`utils/`** – Small, reusable, framework-agnostic helper functions (e.g. locale-aware date formatting, `appointmentSchedulingOptions.ts`).
- **`i18n/`** – Central `vue-i18n` setup, merging all locale message bundles from `locales/`.
- **`locales/`** – Translation message files for static UI text, split into `de/` (active default locale) and `en/` (fallback locale), one JSON file per feature namespace.
- **`styles/`** – Component styles extracted from `.vue` files, mirroring the `components/` folder structure.
- **`__tests__/`** – Vitest unit tests (component, composable, service and store tests) plus a shared `setup.ts`.

### `e2e/`
Playwright end-to-end tests (e.g. `navigation.spec.ts`, `calendar.spec.ts`, `appointments.spec.ts`, `overview-map.spec.ts`, `properties.spec.ts`), run via `npm run test:e2e`. The appointment and property flows need the backend running locally (`mvn spring-boot:run`), since Playwright's `webServer` config only starts the frontend dev server; `overview-map.spec.ts` additionally mocks the Nominatim requests via route interception, and `properties.spec.ts` deletes the JSON file it creates under `backend/ExampleObjects/` directly, since there is no delete endpoint yet.

### `package.json`
Dependencies and build/start scripts.

## Implemented Features

- **Layout:** the application header and footer. The footer shows a copyright notice and the backend-reported version.
- **Navigation:** four main navigation entries (Overview, Calendar, Statistics, Properties) each route to a dedicated view. `OverviewView` renders the daily appointment overview (see below), `StatisticsView` currently renders only a localized placeholder sentence, `CalendarView` renders the calendar, and `PropertiesView` renders the property list (see below).
- **Daily appointment overview (overview page):** `OverviewView.vue` renders `DailyAppointmentList.vue`, a list of only today's appointments from `stores/appointments.ts` (via `useTodaysAppointments`, filtered by calendar day and sorted ascending by start time, so the first entry is next upcoming and the last is the day's final appointment). Each appointment is a numbered `DailyAppointmentCard.vue` with time, title, property/address, materials, and distance/duration (`travelDistanceKm` and `end - start` — no real travel-time figure yet, that needs the still-unimplemented route optimization). Clicking a card opens the same `AppointmentDetailDrawer.vue` used elsewhere. Ends with the existing `AppointmentAiSuggestionBanner.vue`, shown purely for decoration.
- **Appointment map (overview page):** `OverviewView.vue` renders `AppointmentMapCard.vue` to the left of `DailyAppointmentList.vue`, a Leaflet map (`AppointmentMap.vue`) showing today's appointments as numbered markers connected by a line in chronological order. Addresses are geocoded at runtime via `geocodingService.ts` (OpenStreetMap Nominatim API, cached per address and throttled to one request per second); `useAppointmentMapMarkers` ties this into `useTodaysAppointments`. The map auto-zooms to fit every marker (`fitBounds`) while still allowing manual zoom via Leaflet's built-in controls; unresolved addresses are skipped and flagged with a subtle hint.
- **Calendar:** a `vue-cal`-based day/week/month/year calendar with a dark theme, custom toolbar with a localized date-range title, navigation, plus per-day appointment-count/travel-distance headers and colored per-category event cards.
- **Appointments (create/read/move/delete/complete):** fully implemented via the shared `stores/appointments.ts` Pinia store and two overlays: `AppointmentFormDialog.vue` (title/property/description/day/time/duration fields, "unverschiebbar" toggle, "Dauerauftrag" toggle with repeat-interval selector, material tag input, static AI-suggestion banner) and `AppointmentDetailDrawer.vue` (badges, description, material checklist, history log, inline reschedule form, delete action asking whether to remove a whole recurring series). A "Mark as completed" button sets `actualEnd` to the current time; a completed appointment gets a badge, a revert button, and its calendar block is drawn (and muted-grey colored) up to its actual end instead of the originally planned one — shorter if finished early, longer if it ran over. The "Objekt" dropdown reads from the shared `stores/properties.ts` Pinia store.
- **Objects Overview ("Objekte Auflisten"):** `PropertiesView.vue` renders `PropertyList.vue`, a responsive card grid fetched from the backend-backed `stores/properties.ts`, pinned first behind a `PropertyCreateCard.vue` (a card-styled button with a large plus icon). Each `PropertyCard.vue` shows the property's icon, name, address, and its open/completed appointment counts plus next upcoming appointment — all derived from `stores/appointments.ts` via `usePropertyAppointmentSummaries` rather than stored on the property itself. Clicking the next-appointment link opens the same `AppointmentDetailDrawer.vue` used by the calendar. Editing/deleting properties is not yet implemented.
- **Creating a property:** clicking `PropertyCreateCard.vue` opens the globally-mounted `PropertyFormDialog.vue` (mounted once at `App.vue` level, mirroring `AppointmentFormDialog.vue`) — name/address/postal-code/city fields, requiring a 5-digit postal code. As the address changes, a 500 ms debounce geocodes it and shows the resolved position as a marker in `PropertyLocationPreviewMap.vue`, a small, non-interactive Leaflet map. Submitting posts to the backend and appends the result to the shared property list; coordinates are only sent if the preview already resolved them, otherwise the backend stores `null` and the appointment map's existing geocoding fallback resolves them later.
- **Not yet implemented:** account management (only a non-functional placeholder), editing/deleting properties, route/distance calculation, and location-based automatic scheduling.

## Conventions
See [Coding Conventions](EN-Coding-Conventions): variable names in English, comments only as JSDoc/TSDoc (one sentence, English), functions always designed to be reusable.
