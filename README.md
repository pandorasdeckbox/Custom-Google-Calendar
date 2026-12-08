# Custom Google Calendar

Branded Google Calendar embed for Pandora's Deck Box.

This project keeps Google Calendar as the source of truth, but replaces the stock iframe with a custom front end that you can embed on your site.

## What this app does

- Fetches upcoming events from the Google Calendar API on the server.
- Revalidates every 5 minutes so Railway can serve cached, fresh-enough event data.
- Normalizes Google events into game categories like Magic, Pokemon, Lorcana, and more.
- Exposes a styled embed page at `/embed`.
- Exposes a JSON feed at `/api/events` for debugging or future integrations.
- Falls back to sample events when credentials are missing so the UI can be built safely before production setup.

## Local development

1. Install dependencies:
# Custom Google Calendar

Branded Google Calendar embed for Pandora's Deck Box.

This project keeps Google Calendar as the source of truth, but replaces the stock iframe with a custom event board that can be embedded on your site.

## What the app does now

- Fetches event data from one or more public Google Calendars on the server.
- Revalidates every 5 minutes so Railway can serve cached event data without redeploys.
- Normalizes live Google events into store categories like Magic, Pokemon, Lorcana, Cyberpunk, UniVersus, Palworld, My Little Pony, Marvel, Riftbound, and more.
- Renders a compact month grid showing event categories and start times, with a detailed daily schedule organized by play space.
- Renders a dedicated one-row weekly view for the upcoming Thursday through Sunday store window, including cross-month weeks.
- Supports previous/next-day navigation across displayed calendar days with on-screen arrows or keyboard left/right arrows; hidden weekdays are skipped.
- Supports month navigation with `?month=YYYY-MM` on both `/` and `/embed`.
- Supports week navigation with `?week=YYYY-MM-DD` on `/week` and `/week/image`.
- Exposes a JSON feed at `/api/events` for debugging or future integrations.
- Exposes a Discord-ready monthly image at `/month/image`.
- Exposes a Discord-ready weekly image at `/week/image` and a webhook trigger at `/api/discord/weekly`.
- Exposes a Discord-ready monthly webhook trigger at `/api/discord/monthly`.
- Falls back to sample events when credentials are missing.
- Returns HTTP `503` from `/api/events` when live Google credentials exist but the live fetch fails, so deployment health checks can catch real feed problems.

## Local development

1. Install dependencies:

```bash
npm install
```

2. Copy the env template:

```bash
cp .env.example .env.local
```

3. Add at minimum:

```bash
GOOGLE_CALENDAR_API_KEY=your-public-calendar-api-key
GOOGLE_CALENDAR_ID=your-calendar-id@group.calendar.google.com
CALENDAR_TIME_ZONE=America/New_York
```

4. Start the app:

```bash
npm run dev
```

Then open `http://localhost:3000` for the operator preview or `http://localhost:3000/embed` for the iframe target.

## Configuration

This build assumes public Google Calendars.

- Create or use a Google Cloud API key with Calendar API access.
- Make the calendar public in Google Calendar settings.
- Copy the calendar ID from Google Calendar "Integrate calendar" settings.

If you split your schedule across multiple Google calendars, use `GOOGLE_CALENDAR_SOURCES_JSON` instead of a single calendar ID.

Example:

```json
[
  {
    "id": "magic-events@group.calendar.google.com",
    "label": "Magic",
    "category": "magic"
  },
  {
    "id": "pokemon-events@group.calendar.google.com",
    "label": "Pokemon",
    "category": "pokemon"
  }
]
```

Other useful settings:

- `CALENDAR_TIME_ZONE`: forces the store display timezone used for day bucketing and time formatting.
- `CALENDAR_DISPLAY_DAYS`: comma-separated weekday list for the event grid. Default is `thu,fri,sat,sun`.
- `CALENDAR_LOOKAHEAD_DAYS`: how far ahead the live fetch should look. Default is `90`.
- `NEXT_PUBLIC_EMBED_TITLE`: header title shown above the event grid.
- `NEXT_PUBLIC_EMBED_SUBTITLE`: supporting copy shown below the month heading.
- `NEXT_PUBLIC_CALENDAR_URL`: outbound link target for the "Open Google Calendar" action.
- Event descriptions may include machine-readable metadata lines. The
  calendar feed parses `GAME`, `ROOM`, `PRICE`, `CODE`, `CAPACITY`, and `TICKETS`;
  those lines are removed from the public description while their normalized
  values remain available in `/api/events`. Set `ROOM: space_a`, `ROOM:
  space_b`, or `ROOM: both` in each Google Calendar event description to assign
  its play space. `ROOM: a`, `ROOM: A`, `ROOM: space_a`, `ROOM: b`, `ROOM: B`,
  `ROOM: space_b`, and `ROOM: both` are accepted and normalized to `space_a`,
  `space_b`, or `both`. When no valid `ROOM:` override is present, capacity 8
  defaults to `space_b`; capacity 24 defaults to `both`; capacity 16 and all
  other or missing capacities default to `space_a`. An explicit `ROOM:` value
  always takes precedence. Metadata keys are case-insensitive, so `Capacity: 8`
  is accepted. The Google Calendar `location` field remains reserved for the
  event's physical venue.
- `DISCORD_MONTHLY_WEBHOOK_URL`: optional monthly Discord webhook used by `/api/discord/monthly`; falls back to the weekly webhook if unset.
- `DISCORD_MONTHLY_TEST_WEBHOOK_URL`: optional monthly test webhook used by `/api/discord/monthly?target=test`; falls back to the weekly test webhook if unset.
- `DISCORD_MONTHLY_POST_SECRET`: optional monthly bearer or `x-calendar-post-secret` value required by the monthly Discord route; falls back to the weekly secret if unset.
- `MONTHLY_DISCORD_BASE_URL`: optional deployed app base URL used by the monthly local helper scripts; falls back to `WEEKLY_DISCORD_BASE_URL` if unset.
- `DISCORD_WEEKLY_WEBHOOK_URL`: Discord webhook used by `/api/discord/weekly` to post the weekly image.
- `DISCORD_WEEKLY_TEST_WEBHOOK_URL`: optional Discord webhook used by `/api/discord/weekly?target=test` for safe test sends.
- `DISCORD_WEEKLY_POST_SECRET`: optional bearer or `x-calendar-post-secret` value required by the weekly Discord route.
- `WEEKLY_DISCORD_BASE_URL`: deployed app base URL used by the local helper scripts, for example `https://your-app.up.railway.app`.

## Routes

- `/`: operator preview page with live status cards and the full calendar preview.
- `/embed`: iframe-safe calendar surface for the main website.
- `/week`: single-row weekly preview tuned for the Thursday-through-Sunday store week.
- `/month/image`: PNG rendering of the monthly view in the Discord card style, clipped to current-month days only.
- `/week/image`: PNG rendering of the weekly view for Discord uploads.
- `/api/events`: raw event feed with month and week query support.
- `/api/discord/monthly`: GET preview payload and POST trigger for monthly Discord uploads.
- `/api/discord/weekly`: GET preview payload and POST trigger for weekly Discord uploads.

The live `/api/events` response is also the source for the calendar ESL
automation. Consumers should require `status: "live"` and
`sourceMode: "google-api"` before writing to a physical label; mock and error
fallback events are intended only for the calendar UI.

Examples:

- `/embed?month=2026-07`
- `/api/events?month=2026-07`
- `/week?week=2026-07-27`
- `/api/events?view=week&week=2026-07-27`

## Local trigger scripts

If you want to trigger the deployed monthly or weekly Discord flow from your Mac without typing `curl`, use the included npm scripts.

Set this locally:

```bash
MONTHLY_DISCORD_BASE_URL=https://your-app.up.railway.app
WEEKLY_DISCORD_BASE_URL=https://your-app.up.railway.app
```

If your deployed route is protected, also set:

```bash
DISCORD_MONTHLY_POST_SECRET=your-shared-secret
DISCORD_WEEKLY_POST_SECRET=your-shared-secret
```

Examples:

```bash
npm run discord:monthly -- --month=2026-07
npm run discord:monthly:preview
npm run discord:monthly:post
npm run discord:monthly:test
npm run discord:monthly:preview -- --month=2026-07
npm run discord:monthly:test -- --month=2026-07
npm run discord:weekly:preview
npm run discord:weekly:post
npm run discord:weekly:test
npm run discord:weekly:preview -- --week=2026-07-27
npm run discord:weekly:post -- --week=2026-07-27
npm run discord:weekly:preview -- --test --week=2026-07-27
```

You can also override the target URL for a one-off run:

```bash
npm run discord:weekly:post -- --base-url=https://your-app.up.railway.app --week=2026-07-27
```

## Local Monday automation on macOS

This repo also includes a native `launchd` job so your Mac can run the weekly Discord post automatically every Monday at `10:30 AM` local time.

Install it:

```bash
npm run discord:weekly:install-agent
```

Remove it:

```bash
npm run discord:weekly:uninstall-agent
```

The installed job writes logs to:

```text
~/Library/Logs/custom-google-calendar-weekly-discord.log
~/Library/Logs/custom-google-calendar-weekly-discord.error.log
```

The job uses the same local `.env` values as the CLI, so make sure `WEEKLY_DISCORD_BASE_URL` and any optional `DISCORD_WEEKLY_POST_SECRET` are set there before installing it.
The installed `~/bin` launcher runs the npm task directly from this project.

## Railway notes

- `railway.json` is included with a simple `npm run start` deploy target.
- Set the same environment variables in Railway.
- Use `/embed` as the route you iframe into the main website.
- Use `/api/events` as the health/data check route.
- Schedule a Monday POST to `/api/discord/weekly` once `DISCORD_WEEKLY_WEBHOOK_URL` is configured.
- If Google Calendar credentials are configured but the live fetch breaks, `/api/events` now returns `503` instead of quietly looking healthy.

## What is still worth improving

- Swap the current text monograms for final brand-approved icon artwork.
- Tune category keyword matching to your exact live naming conventions.
- If you want the pasted calendar look even closer, add bespoke per-game art treatments or source-specific icon assets.
