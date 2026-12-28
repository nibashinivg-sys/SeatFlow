# SeatFlow – Smart Restaurant Queue & Occupancy Management System

SeatFlow is an interactive web prototype inspired by a real-world experience at a busy restaurant in Coimbatore, Tamil Nadu. It aims to replace manual waiting lists and noisy walkie-talkie coordination with a quieter, centralized digital workflow.

## Problem

High-traffic walk-in restaurants often need staff to coordinate customer entry, party sizes and available tables manually. This adds workload, can create confusion and can disturb guests who are eating.

## Solution

SeatFlow brings the entrance desk, dining floor and guest token display together in one dashboard.

- Register waiting parties and issue digital tokens.
- Monitor the number of people inside the restaurant and remaining occupancy capacity.
- Track tables as ready, occupied, reserved or cleaning.
- Recommend a ready table that fits the waiting party size.
- Call a guest token silently, reserve its table and confirm seating.
- Simulate anonymous doorway entry and exit events.
- View a dedicated guest display and export a recent activity log.

## How to run

No dependencies or installation are required. Open `index.html` in a modern browser. For a local web server, run the following in the project folder:

```bash
python -m http.server 8000
```

Then open http://localhost:8000 in your browser.

## Try the demo

1. Add a party or use one of the example parties.
2. Call a token to reserve a suitable ready table.
3. Open Guest display to see the called token.
4. Seat the party and watch the occupancy counter update.
5. Simulate an exit, then mark the vacated table as cleaning and ready when staff confirm it.
6. Reset the demo in Settings if needed.

## Technology

HTML, CSS and JavaScript, using browser local storage for the prototype's records and synchronization between tabs on the same origin.

## Current limitations and future scope

This is a prototype, not a deployed restaurant-grade system. Entry and exit counts are simulated; the optional browser camera preview does not detect people automatically. Data is currently browser-local, not synchronized between separate staff devices. A production implementation would integrate anonymous directional computer vision (without facial recognition), a shared backend, staff permissions, and privacy-preserving camera processing. Tables should be confirmed by floor staff before assigning new parties.

## Project origin and AI assistance

The problem and solution concept were identified by the project creator through personal observation. ChatGPT assisted in creating the interface, implementation and interactive prototype.

