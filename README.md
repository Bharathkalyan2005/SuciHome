# Suci Home

![Project showcase: Suci Home](docs/portfolio-cover.svg)


Full-stack service-booking application for home-cleaning workflows, with a customer interface, booking and tracking pages, cleaner workflows and admin operations.

## What this project demonstrates

- Responsive booking experience: select services, property details and scheduling options.
- Customer authentication, profiles, booking status and feedback.
- Separate booking, service, location, payment and administrative API modules.
- Admin and cleaner interfaces for operational workflows.
- Service data and operational reporting.

## Architecture

| Layer | Technologies | Location |
|---|---|---|
| Frontend | React, TypeScript, Tailwind CSS, React Router, Recharts | [frontend/](frontend/) |
| Backend | Node.js, Express, TypeScript, Zod, Socket.IO | [backend/](backend/) |
| Database model | Prisma | [Prisma schema](backend/prisma/schema.prisma) |
| API organization | Booking, authentication, service, payment and feedback routes | [Backend routes](backend/src/routes/) |

## Explore the implementation

- [Booking interface](frontend/src/pages/BookingPage.tsx)
- [Tracking interface](frontend/src/pages/TrackingPage.tsx)
- [Admin interface](frontend/src/pages/AdminPage.tsx)
- [Booking route](backend/src/routes/booking.route.ts)
- [Booking validation](backend/src/validators/booking.validator.ts)

## Local development

The frontend and backend are separate Node projects. Install dependencies in each directory using the committed lockfiles.

```bash
# Terminal 1: backend
cd backend
npm ci
# Configure a local/test environment using .env.example; never commit credentials.
npm run dev
```

```bash
# Terminal 2: frontend
cd frontend
npm ci
npm start
```

Database and integration configuration must point to authorized development resources. Use test credentials and test payment mode locally; never use production data or credentials in a public demo.

```bash
# Frontend build/tests
cd frontend
npm run build
npm test
```

```bash
# Backend compilation
cd backend
npm run build
```

## Contribution

I worked on service-selection, property-type and time-slot booking workflows, tested application changes, investigated issues, and used SQL and Excel to organize operational information.
