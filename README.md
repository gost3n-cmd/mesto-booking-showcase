# MestoBot — appointment booking in Telegram

A Telegram Mini App designed for independent service providers. Clients select a service and appointment time; providers manage availability, services and bookings. The backend handles retries and overlapping appointments.

## Interface

![Mesto Studio's six existing screens: service list, availability, booking details, confirmation, provider dashboard and day-off confirmation. Synthetic data.](media/studio-ui.png)

*Existing Studio UI rendered locally with synthetic names and contact data; separate from the backend test.*

## Architecture

![Architecture: Telegram and React interface, Express API, PostgreSQL, notification adapter and offline verification path.](docs/architecture.svg)

**Stack:** React, TypeScript, Vite, TanStack Query, Express, PostgreSQL, Telegram Bot API.

## Booking lifecycle verification

An independent local test applied five original migrations and used the actual controllers and repositories against an isolated PostgreSQL database.

| Scenario | Observed result |
|---|---|
| Check availability | 5 slots |
| Create a booking | 201; confirmed |
| Retry the same request | 200; same booking, no duplicate |
| Try the overlapping interval | 409; rejected |
| List and cancel the booking | 200; cancelled |
| Check availability again | 5 slots |

[Verification details](docs/backend-verification.md)

The test used synthetic records and authenticated request fixtures; Telegram notifications were stubbed. It did not test the live deployment, Telegram authentication or integrated browser flow.

This is a project showcase, not a release of the original application or a production-service claim.
