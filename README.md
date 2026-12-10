# Nabda (نبضة)

Multi-tenant clinic management with an AI medical documentation copilot.

Nabda runs the working day of a clinic: patients, appointments, encounters, prescriptions and lab orders, with a copilot that drafts the clinical note so a doctor can review and sign it. It is Arabic-first, and it is built for clinics that share one platform while never sharing data.

This repository is a showcase. The source is private. What follows is what the product does and how it is put together.

## What it does

- One clinic portal with three views (doctor, assistant, patient) and a separate platform admin panel.
- Appointment booking with conflict detection, plus WhatsApp confirmations.
- Encounters captured by typing or dictation, then structured by the copilot into a SOAP note.
- Prescriptions with drug-safety checks and patient-facing guidance.
- Lab orders with specimen intake and chain of custody.
- Full Arabic and English, laid out right-to-left first.

## How it is built

| Layer | Choice |
| --- | --- |
| Web apps | Next.js 14 App Router, React 18, TypeScript, Tailwind CSS |
| Shared packages | A typed API client and a design-token package used by both apps |
| API | FastAPI on Python 3.11, Pydantic v2, one use case per clinical action |
| Data | PostgreSQL 15 with row-level security, plus Supabase for auth and storage |
| Identity | RS256 signed tokens, strict RBAC, tenant binding checked on every request |
| AI | Model-agnostic (Groq, OpenAI or a local Ollama model), drafting only |
| Tests | An automated pytest suite covering the API and the tenant boundaries |

```mermaid
flowchart TD
    A[Platform admin panel] --> C[API]
    B[Clinic portal - doctor, assistant, patient] --> C
    C --> D[(PostgreSQL with row-level security per tenant)]
    C --> E[AI documentation copilot]
    E --> F[Doctor review and signature]
    F --> D
    C --> G[Messaging and workflow automation]
```

## Design decisions

- Tenant isolation is enforced in the database as well as the API, so a mistake in one query cannot reach another clinic's patients.
- The admin plane cannot see clinical records at all. Both the API and the database reject it.
- The AI never writes to the record and never prescribes or diagnoses. It drafts, a doctor signs, and the signed version is what counts.
- Arabic is the primary layout, not a translation layer over an English product.

## Status

Built and working, source private. Happy to walk through the code and the architecture in a conversation.

Contact: khaledelsharkawy.drive@gmail.com
