# Error Handling & Robustness

Binding error-handling and robustness conventions for the Real-Estate-Maintenance-Optimizer repository.

## Fail Fast vs. Graceful Degradation

- **Fail fast**: invalid state must stop the request, not continue silently. Missing required configuration or a required dependency fails at application startup, not via a silent fallback default. Invalid input is rejected at the boundary (the `@RestController`, Bean Validation) with a clear 4xx, not "corrected" silently.
- **Graceful degradation** is acceptable only for genuinely optional features — e.g. an appointment map marker falling back from a property's stored coordinates to the `GET /api/geocode` proxy only when those are missing (see [Frontend](EN-Frontend), "Daily appointment map"). Ask: *if this fails, is the response the caller receives still correct?* If not, propagate the error instead of logging and continuing.
- A deliberate degradation must be documented in the enclosing method's JavaDoc/TSDoc (per the comment rule in [Coding Conventions](EN-Coding-Conventions) — no inline comments) and must log the failure, not fail silently. `GeocodingService.fetchStructured` is the reference example: it logs a failed Nominatim request via `log.warn` before falling back to an empty result.

## External Calls

- Every outgoing HTTP call must have a timeout; Spring's default `RestClient`/`RestTemplate` request factories have none. The timeout is configured once on the shared `RestClient.Builder` bean (`config/RestClientConfig.java`), never per call site.
- A failure from an external call is caught at the service boundary (see `GeocodingService`) and turned into a domain exception or an explicit fallback — never left to propagate as a raw `RestClientException`/Axios error to the controller or component. A request that failed must never be cached as if it had genuinely found nothing — `GeocodingService.geocode()` only caches a result once the underlying lookup actually succeeded.

## Exceptions (Backend)

- Exceptions are mapped to HTTP responses exclusively through `GlobalExceptionHandler`; controllers and services throw domain exceptions from `exception/`, they don't build error `ResponseEntity`s inline.
- A caught exception is either rethrown (optionally wrapped with added context) or handled with a logged, deliberate fallback per the section above — never swallowed by an empty `catch` block or a bare log line with no further action.
- When wrapping an exception, the original is passed as the cause (`throw new XyzException("...", originalException)`) so the root cause stays visible in logs and stack traces.

## Resources

- Anything that opens a resource (HTTP response body, file handle, a JDBC connection acquired outside Spring-managed transactions) is closed via try-with-resources or an equivalent Spring-managed abstraction, never left to the garbage collector.

## Frontend (Axios/Pinia)

- A store action or service call that can fail must surface the failure to the calling component (a thrown/rejected error, or an explicit error state on the store) — not swallow it in a bare `.catch(console.error)`.
- `services/httpClient.ts` already centralizes session-expiry handling (a 401 outside the session-independent auth endpoints triggers a session-expired callback); new cross-cutting Axios error handling extends that interceptor instead of duplicating ad hoc handling per call site.
