# repository-prodi-si

---

## Team GGS/4KA01

| No  | Nama                            | NPM      | Role                     |
| --- | ------------------------------- | ---------| ------------------------ |
| 1   | Ariel Davis Suntoro             | 10123176 | Project Manager          |
| 2   | Abiyyu Rasyiq Muhadzzib         | 10123021 | Programmer               |
| 3   | Liana Liman                     | 10123609 | System Designer          |
| 4   | Aninda Puspita Wandari          | 10123159 | System Analyst           |
| 5   | Laurensita Augustine            | 10123606 | Tester                   |
| 6   | Alysia Shafa Naura              | 10123130 | Technical Writer         |
| 7   | Muhammad Rakan Abiyyu Nasrulloh | 10123880 | Programmer               |


---

## Technical Components

Monorepo dengan arsitektur **Feature-Driven** yang memisahkan `backend/` (Express + TypeScript + PostgreSQL) dan `frontend/` (Next.js App Router + TypeScript + Tailwind CSS).

### Frontend
```text
frontend/                 # Next.js App Router + Tailwind CSS v4
    └── src/
        ├── app/              # Routing ((public), login, admin)
        ├── features/         # Feature-driven (components, services, views, index.ts)
        │   ├── landing/
        │   ├── dashboard/
        │   ├── catalog/
        │   ├── e-catalog/
        │   ├── title-check/
        │   ├── auth/
        │   ├── admin-karya/
        │   └── admin-poster/
        └── shared/           # Layout, UI, config, api-client, shared types
```
---

### Backend

```text
backend/                  # Express + TypeScript + PostgreSQL (pg)
│   └── src/
│       ├── config/           # db.ts, env.ts
│       ├── db/               # init.sql (11 tabel ERD SDD), seed.ts
│       ├── middlewares/      # auth, upload, error handler
│       ├── features/         # Feature-driven (routes -> controller -> service)
│       │   ├── auth/
│       │   ├── dashboard/
│       │   ├── catalog/
│       │   ├── e-catalog/
│       │   ├── title-check/
│       │   ├── admin-karya/
│       │   └── admin-poster/
│       └── server.ts
```

---

### Testing

---
