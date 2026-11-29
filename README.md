# CareHub Telehealth

Project ID: PST_PD_158 (Product development, Level 3 stretch, 4 weeks, 2-student team)

CareHub Telehealth is a role-based web portal for doctors and patients. It combines WebRTC video consultations, e-prescriptions with file attachments, live call transcription, and a tamper-evident audit log of every record access.

> HIPAA-style controls are a conceptual demonstration only. This project makes no legal compliance claim.

## Features

| Area | What it does |
|---|---|
| Sign-in | Choose Doctor or Patient, pick a seeded profile. "Remember me" pre-selects your last profile. The session survives reloads. |
| Landing and dashboard | Landing page with sign-in, then a role-specific dashboard (access counts, pending approvals, blocked attempts). |
| Profiles | Separate doctor and patient profiles (specialty and patients, or medical history and doctors with access). |
| Access control | Doctors can open a record only with an approved grant. Others get a 403 message and the attempt is logged. |
| Delegation | Doctors request access, patients approve or revoke. |
| Video call | Peer-to-peer WebRTC with short peer IDs (`DR201`, `PT101`), quick-dial buttons, chat, and a remembered last-called ID. |
| Transcription | Live speech-to-text (Web Speech API) shared between both people. Save the transcript to the patient record. |
| Prescriptions | Doctors write prescriptions for patients who granted access, with an optional PDF/PNG/JPG attachment (up to 400 KB). |
| Audit log | Records sign-ins, reads, denied attempts, requests, grants, revocations, calls, prescriptions and transcript saves. Each entry stores a fingerprint of the previous one, and the page shows whether the chain is intact. |
| Persistence | `localStorage`, with automatic re-seed if the schema version changes. |

## Files

```
index.html        Page shell
style.css         Styles (responsive, light and dark)
app.js            Data layer, access rules, audit log, views, WebRTC
sample-data.json  Seed data reference (the same data is built into app.js)
README.md
```

## Run locally

Camera, microphone and speech recognition need `localhost` or HTTPS, so do not open the file with `file://`.

```bash
cd carehub
python3 -m http.server 8000
```

Open http://localhost:8000.

## Deploy

Upload the folder to GitHub Pages or Vercel (static site, no build step). Both give you HTTPS, which video calls require.

## Demo accounts

| Role | Name | Peer ID |
|---|---|---|
| Doctor | Dr. Anjali Mehta (Cardiology) | DR201 |
| Doctor | Dr. Sharma (General medicine) | DR202 |
| Patient | Ramesh Kumar | PT101 |
| Patient | Priya Nair | PT102 |

Dr. Anjali Mehta already has access to Ramesh Kumar. There are no passwords in this demo.

## Test walkthrough

1. **Role persistence (FR01):** sign in as Dr. Sharma and reload. You stay signed in.
2. **Access block (FR02):** as Dr. Sharma, open Records, then Open record for Ramesh Kumar. You see the 403 message.
3. **Delegation (FR03):** as Dr. Sharma, open Access and click Request access for Ramesh. In another tab, sign in as Ramesh and approve it on the dashboard. Dr. Sharma can now open the record.
4. **Audit log (FR04):** open Audit log. Each step above appears, including the denied attempt, and the chain check shows Intact.
5. **Prescription (FR06):** as Dr. Anjali Mehta, open Prescriptions, fill in medication and dosage, optionally attach a file, and save. An empty form shows "Medication name and dosage required."
6. **Video (FR05):** see below.

## Video calls

Both people sign in on different profiles and open Video call.

- The status line shows **Online** when the PeerJS signaling service is reachable. Calls then work between devices.
- It shows **Local mode** when it is not reachable. Calls then work only between tabs of the same browser.
- One person types the other's ID and clicks Call. The other clicks Join call.
- If the camera is blocked, a placeholder picture is sent and chat and transcript still work.

Limits: peers behind strict firewalls may fail to connect. That needs a TURN server, which is out of scope. PeerJS IDs are shared on the public PeerJS cloud, so if two people use the same profile at once the second sees an "already signed in" message.

## Business rules

- BR-01: doctors see a record only with an approved grant.
- BR-02: every read attempt writes an audit entry with actor, action, patient and result.
- BR-03: patients see only their own record, prescriptions and audit history.
- BR-04: only doctors with an approved grant can write a prescription.

All access checks run in the service functions in `app.js` (`getRec`, `reqAccess`, `setGrant`, `addRx`) on every call. Text is escaped before it is shown.

## Data model

See `sample-data.json`: `users`, `accessGrants`, `auditLogs`, `prescriptions`, `consults`. Audit entries also carry a `hash` field.

## Known limits

- Demo sign-in only; this is not real authentication.
- Data lives in the browser. Clearing site data resets the portal (Profile, then Reset demo data does this too).
- Not included: CSV/PDF export, search and filters, React/Vite migration, Chart.js analytics.

## Team

- Student lead: Amarvadi Kaushal
- Student: Vetukuri Suraj Varma
- Mentor: Bandaru Venkata Mahathi

## References

MDN Web Docs (HTML, CSS, JS, localStorage, WebRTC, Web Speech API), PeerJS docs, GitHub Pages and Vercel getting started.