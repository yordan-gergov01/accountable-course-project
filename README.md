# Accountable

> 🚧 **Work in progress.** This README is a placeholder and will be rewritten when the first version is ready.

Accountable is a business management system: a sales CRM that will grow into a full business OS, including ERP.

The first version is a complete sales CRM for one person, running locally. It has a dashboard, organizations, contacts, deals and a drag-and-drop pipeline, all with realistic sample data.

## Planned features

- **Dashboard:** revenue and deals won month by month, the open pipeline and its expected revenue, a sales funnel, recent activity and upcoming or overdue follow-ups
- **Organizations, Contacts and Deals:** searchable, sortable tables with add, edit and delete
- **Pipeline:** deals as cards on a board, one column per stage, with drag and drop
- **Activity timeline:** notes, calls and emails with follow-up dates on every contact and deal

## Tech stack

- **Frontend:** React, TypeScript and Vite
- **Backend:** Python 3.12, FastAPI and SQLAlchemy Core, managed with uv
- **Database:** SQLite locally (Supabase later)
- **Testing:** Vitest, pytest and Playwright

## Project docs

- [docs/intent.md](docs/intent.md): what's being built and why
- [docs/TECH_STACK.md](docs/TECH_STACK.md): the stack in detail
- [docs/STATUS.md](docs/STATUS.md): current progress and how to run the app

## Getting started

Setup instructions will be added once the app is runnable. The planned commands are:

```bash
npm run dev    # start the backend and frontend together
npm test       # run all tests
npm run seed   # reset the database to the sample data
```
