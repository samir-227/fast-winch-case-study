# Fast Winch — Case Study

A towing and roadside assistance platform for the UAE (Sharjah / Ajman), with separate customer and partner apps. Live on Google Play and App Store.

- **Role:** Flutter Developer
- **Period:** April – July 2026
- **Platforms:** Android and iOS (customer app + partner app)

> Note: the source code is private client work. This repository is a case study describing the product, my role and the technical decisions — it contains no client code or confidential details.

## Overview

When a car breaks down, the driver needs a tow truck fast — and needs to know where it is and when it will arrive. Fast Winch connects customers who need towing or roadside assistance with partner drivers who can accept and fulfil the request.

The platform has two sides that must stay in sync in real time:

- **Customer app** — request assistance, share live location and follow the order status.
- **Partner app** — receive requests, accept jobs and update the order through its lifecycle.

## My role

I worked as the Flutter Developer on the mobile apps, building the customer and partner experiences in Flutter/Dart and integrating them with the Supabase backend, Google Maps and push notifications.

## Key features

- Request towing / roadside assistance from the customer app
- Live location and maps for pickup points and partner positioning
- Real-time order status updates shared between customer and partner
- Partner flow for receiving, accepting and progressing jobs
- Push notifications for order events (Firebase Cloud Messaging)

## Tech stack

- **Mobile:** Flutter, Dart
- **State management & architecture:** Cubit / BLoC, Clean Architecture
- **Backend:** Supabase (Auth, Database, Realtime, Storage, Row Level Security)
- **Maps & location:** Google Maps
- **Notifications:** Firebase Cloud Messaging (FCM)

## Architecture decisions

- **Real-time order state as the core model.** An order moves through a defined lifecycle (requested, accepted, on the way, arrived, completed, cancelled), and both apps render from that shared state via Supabase Realtime instead of polling. Keeping one source of truth for order status avoided the two apps drifting out of sync.
- **Security in the database, not just the UI.** Supabase Row Level Security policies control which rows each user can read or change, so a customer can only see their own orders and a partner only the jobs relevant to them — enforced server-side, not by hiding buttons.
- **Clean Architecture layering.** Data, domain and presentation layers kept Supabase and Maps integrations behind repositories, so the two apps could share patterns and the UI stayed testable as features grew.
- **Handling imperfect connectivity.** Roadside use means weak signal at exactly the wrong moment, so flows were designed to recover gracefully — re-syncing order state on reconnect and avoiding actions that assume a permanently live connection.

## Challenges & lessons

The hardest part was not the maps — it was real-time state. Two apps, one shared order, and many ways for events to arrive late, twice or out of order. Designing the order lifecycle first, and treating every status change as a state transition that both sides must agree on, mattered more than any single screen.

Lessons I took from this project:

- Model the shared state machine before building screens around it.
- Enforce access rules in the backend (RLS), not only in the client.
- Assume the network will drop at the worst moment and design recovery into the flow.

## About this repository

This is a public case study only. The production source code is private client work and is not included here.

---

Samir Medhat Elnawawy — Flutter Developer · https://github.com/samir-227 · https://www.linkedin.com/in/samir-medhat-elnawawy/
