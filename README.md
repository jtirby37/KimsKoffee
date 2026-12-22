# Kim’s Koffee — first build

## Preview
Open the standalone preview HTML (provided separately), or serve this folder with `python -m http.server 8000` and visit http://localhost:8000. Local demo data is browser-only; the demo dashboard intentionally has no password. Do not treat demo as a live multi-device service.

## Free hosting / live backend
1. Create a separate GitHub repository, upload the files in this folder, enable GitHub Pages from the main branch root. Keep Sydney’s Sips untouched.
2. Create a separate Firebase project on Spark (no billing upgrade), add a web app and a Realtime Database. Choose locked mode. Enable Email/Password authentication, create Kim’s user, and copy its UID. Add the GitHub Pages hostname to authorized domains if required.
3. In `config.js`, set `firebase` to the web app config (include databaseURL), `adminUid` to Kim’s UID, and `demo` to false. Replace REPLACE_WITH_KIM_UID in database.rules.json with that same UID and publish the rules in Realtime Database > Rules.
4. Visit #admin and sign in. Configure availability, menu options, phone number, seasonal settings, and rewards. The initial espresso/size/hot/iced options are editable examples, not confirmed inventory. Set the shop closed until Kim is ready.
5. Test on two devices: create a name, submit an order, accept, brew, mark ready, complete, rate and save as usual. Test scheduled orders and unavailable items. Enable dashboard sound after opening the page; browsers may suspend background audio. SMS opens the customer's messaging app and requires them to tap Send. No automated SMS service is included.

## Important security limitation
These starter rules are designed only for a trusted small group: names, orders, phone number and profiles are readable by anyone with the database URL; a visitor can impersonate another name, cancel a pending order, set ratings or favorites. Kim’s administrative settings and progression are protected by Firebase Auth. Before a public deployment, use anonymous auth tied to profile ownership, restrict reads, put the SMS number behind a controlled mechanism, and validate order ingredients server-side. No actual Firebase project has been provisioned or live integration tested. Do not enter sensitive information in the demo or deploy publicly with the starter rules unchanged.

## Features / scope
Mobile navigation, free cart, name + emoji, visual SVG coffee builder, scheduling requests, status tracking, favorite orders, half-duck ratings, optional loyalty credits, availability toggles, specialty drink publishing, seasonal emoji accents and admin override. The seasonal accents are preliminary overlays rather than custom holiday-specific illustrations. Home-screen manifest is included; no offline service worker is provided. Ratings apply to an order, with menu averages for single-specialty orders. No payments, automatic SMS or paid service.
