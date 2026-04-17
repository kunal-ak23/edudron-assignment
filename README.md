# EduDron Take-Home Assignment — Full-Stack Feature Implementation

**Role:** Full-Stack Engineer (Spring Boot + Next.js + Flutter)  
**Time:** 2–3 days  
**Submission:** GitHub repo + short Loom walkthrough (5–10 min)

---

## Context

EduDron is a multi-tenant educational platform. It has:

- **Backend:** Spring Boot microservices (API gateway + core services)
- **Admin Dashboard:** Next.js app (port 3000) — used by tenant admins
- **Student Portal:** Next.js app (port 3001) — used by students
- **Mobile App:** Flutter app — student-facing (optional, see below)

You will implement a **Notice Board** feature end-to-end across the backend and both web frontends. Flutter mobile is optional but earns bonus points.

---

## Feature: Tenant Notice Board

Tenant admins post notices (announcements). Students can view them on the portal and optionally on the mobile app.

---

## Requirements

### Backend (Spring Boot)

- `POST /api/notices` — create a notice (`title`, `body`, `pinned: bool`, `expiresAt: date`)
- `GET /api/notices` — list active notices for the current tenant (filter out expired)
- `DELETE /api/notices/{id}` — soft delete
- **Multi-tenancy:** notices must be scoped to the tenant — never leak across tenants
- **Auth:**
  - `POST` / `DELETE` require `TENANT_ADMIN` or `CONTENT_MANAGER` role
  - `GET` is accessible to any authenticated user
- Liquibase migration for the `notices` table

### Admin Dashboard (Next.js)

- `/notices` page: list notices with a "New Notice" button
- Create form: title, body, expiry date, pin toggle
- Pinned notices sort to the top
- Delete with a confirmation dialog

### Student Portal (Next.js)

- Notices widget on the home/dashboard page
- Pinned notices appear first with a visual indicator
- Expired notices are hidden
- Empty state if no notices exist

### Flutter Mobile App (Optional — Bonus)

- Notices screen accessible from the home screen
- Pull-to-refresh
- Pinned notices visually distinct (e.g., highlighted card)

---

## What We're Evaluating

| Area | What We Look For |
|------|-----------------|
| Backend | Correct tenant scoping, clean layering (controller → service → repository), proper Liquibase migration |
| Admin Dashboard | Follows existing API client and component patterns, minimal new dependencies |
| Student Portal | Consistent UI patterns, correct empty/loading/error states |
| Mobile (bonus) | Flutter best practices, consistent with existing app patterns |
| Judgment | What did you cut vs keep? Can you explain the trade-offs? |

---

## Explicit Non-Requirements

- No tests required (bonus if you add a couple)
- No deployment — localhost is fine
- No real-time updates — polling is acceptable
- No file attachments on notices

---

## Deliverables

1. **GitHub repo** with your implementation
2. **`SOLUTION.md`** explaining:
   - What you built
   - What you skipped and why
   - Any assumptions you made
   - Anything you'd do differently with more time
3. **Loom video** (5–10 min) walking through the running feature across all surfaces you implemented

---

## Submission

Send your GitHub repo link and Loom URL to the hiring contact.

---

## Tips

- Read the existing codebase patterns before writing new code — the multi-tenancy and auth conventions are well-established and must be followed
- Simpler is better; this feature doesn't need to be complex
- The `SOLUTION.md` matters as much as the code — we want to understand how you think
