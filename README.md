# Drinks & Connections

A responsive, browser-based community app for adults to discover nearby people,
make mutual connections, and chat.

## Features

- Welcome page with separate sign-up and login flows (18+).
- Discover people by name, city, bio, and gender.
- Optional nearby search with distance selection and browser location permission.
- Mutual connections, private conversations, profile editing, and photo uploads.
- Location sharing can be disabled from Settings.

## Run locally

Serve this folder over localhost (required for browser geolocation):

```sh
python3 -m http.server 8000
```

Open <http://localhost:8000/Index.html>. The app uses Supabase Auth and the
Supabase JavaScript client loaded from jsDelivr.

## Supabase requirements

The configured Supabase project must have Auth enabled and the `profiles`,
`connections`, and `messages` tables used by `script.js`. The profile photo
storage bucket is `profile-photos`. Nearby search also calls the
`find_nearby_members(search_lat, search_lon, max_distance_km)` database
function. Configure row-level security so members can only update their own
profile, create/read permitted connections and conversations, and upload to
their own storage folder. The browser key is a public publishable key; enforce
access in Supabase policies, never in the client.

Location is only requested after the member taps **Find People Near Me**.
Geolocation works on HTTPS deployments and localhost, not ordinary HTTP hosts.
