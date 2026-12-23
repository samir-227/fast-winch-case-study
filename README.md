# Fast Winch — Case Study

**Roadside assistance, reinvented.** Fast Winch instantly connects drivers in the UAE with nearby winch owners — real-time tracking, one-tap contact and a network of verified operators.

- **Role:** Flutter Developer
- **Period:** April – July 2026
- **Platforms:** Android and iOS (customer app + partner app)
- **Coverage:** UAE-wide coverage, 24/7 availability, live GPS tracking
- **Website:** https://sites.google.com/view/fast-winch/home
- **Download:** [Google Play](https://play.google.com/store/apps/details?id=com.fast.winch.fast_winch_customer) · [App Store](https://apps.apple.com/app/id6749838138)
- **Support:** +971 50 776 6866

> Note: the source code is private client work. This repository is a case study describing the product, my role and the technical decisions — it contains no client code or confidential details.

## Overview

When a car breaks down, the driver needs a winch fast — and needs to know where it is and when it will arrive. Fast Winch connects drivers across the UAE with nearby verified winch owners.

The platform has two sides that must stay in sync in real time:

- **Customer app** — share your location, browse nearby verified winch owners, contact one with a single tap and track them live on the map.
- **Partner (winch owner) app** — receive nearby assistance requests, manage availability and follow trip statistics from an integrated control panel.

## My role

I worked as the Flutter Developer on the mobile apps, building the customer and partner experiences in Flutter/Dart and integrating them with the Supabase backend, Google Maps and push notifications.

## Key features

### For Users

- Smart Location Detection: automatically detects your location and finds nearby operators, with Google Maps integration for precise positioning
- Secure Authentication: email verification with instant access to the platform
- Instant Connectivity: one-tap contact with nearby winch operators
- Real-Time Tracking: watch your winch operator's journey live on the map with GPS updates
- Rate & Review: rate the service after the trip

### For Winch Owners

- Integrated Control Panel: manage availability status and view detailed trip statistics from one dashboard
- Strict Approval System: accounts are reviewed and activated by administration, keeping the network trustworthy
- Instant Alerts: nearby assistance requests arrive with audio notifications
- Account Management: edit data, change password or delete the account at any time

## How it works

1. **Share Your Location** — open the app and it automatically detects where your vehicle broke down.
2. **Get Matched Instantly** — browse nearby verified winch owners and contact one directly with a single tap.
3. **Track & Rate** — watch them arrive live on the map, then rate the service once you're back on the road.

## Coverage

UAE-wide coverage with 24/7 availability and live GPS tracking, including Sharjah and Ajman.

## Tech stack

- **Mobile:** Flutter, Dart
- **State management & architecture:** Cubit / BLoC, Clean Architecture
- **Backend:** Supabase (Auth, Database, Realtime, Storage, Row Level Security)
- **Maps & location:** Google Maps
- **Notifications:** Firebase Cloud Messaging (FCM)

## Architecture decisions

- **Real-time order state as the core model.** A request moves through a defined lifecycle, and both apps render from that shared state via Supabase Realtime instead of polling. Keeping one source of truth for order status avoided the two apps drifting out of sync.
- **Security in the database, not just the UI.** Supabase Row Level Security protects every user's data: customers can only access their own requests, and new winch owner accounts are reviewed and activated by administration before they can operate.
- **Clean Architecture layering.** Data, domain and presentation layers kept Supabase and Maps integrations behind repositories, so the two apps could share patterns and the UI stayed testable as features grew.
- **Handling imperfect connectivity.** Roadside use means weak signal at exactly the wrong moment, so flows were designed to recover gracefully — re-syncing order state on reconnect and avoiding actions that assume a permanently live connection.

## Challenges & lessons

The hardest part was not the maps — it was real-time state. Two apps, one shared request, and many ways for events to arrive late, twice or out of order. Designing the request lifecycle first, and treating every status change as a state transition that both sides must agree on, mattered more than any single screen.

Lessons I took from this project:

- Model the shared state machine before building screens around it.
- Enforce access rules in the backend (RLS) and verify operators before activation.
- Assume the network will drop at the worst moment and design recovery into the flow.

## About this repository

This is a public case study only. The production source code is private client work and is not included here.

---

Samir Medhat Elnawawy — Flutter Developer · https://github.com/samir-227 · https://www.linkedin.com/in/samir-medhat-elnawawy/
