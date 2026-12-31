# Manakeer

macOS menu bar reminder for today’s Calendar events, from [Zahra](https://github.com/velora-app). It reads the Calendar app and, when a meeting has a link, offers Join.

Bundle id: `com.zahra.manakeer`

Manakeer runs on macOS only.

## What it is for

Manakeer keeps today’s agenda in the menu bar. The tray label shows the current event, or the next one with its start time. Click the icon to open the Today panel.

When a timed event has a meeting link, Manakeer notifies you from one minute before start until five minutes after. The notification offers Join or Decline. Join opens the link. Decline only dismisses that reminder.

## Features

- Read today’s events from macOS Calendar
- Show time, title, and calendar name in the panel
- Put a Join button on events that have a link
- Find meeting links in the event URL, location, or notes
- Prefer Zoom, Google Meet, Teams, Webex, Around, Whereby, Discord, and Slack when several links are present
- Refresh every 30 seconds
- Ask for Calendar access on first read

## Requirements

- macOS
- Node.js 20 or newer
- npm
- Xcode Command Line Tools, so `swiftc` can build the Calendar helper
- Calendar permission for Manakeer

## Run

```bash
npm install
npm run dev
```

On first launch, allow Calendar access, then refresh if the panel asks.

Preview with a regular window:

```bash
npm run preview
```

## Build

```bash
npm run pack
```

The `.app` is written to `release`. The build compiles `scripts/calendar-today.swift` into `Manakeer Calendar.app`.

## Tests

```bash
npm test
```

## Project layout

```
application/    Agenda labels and reminder timing
electron/       Menu bar app, tray, and notifications
lib/            Calendar read, meeting links, and time format
renderer/       Today panel
scripts/        Icon, renderer bundle, and Calendar helper
tests/          Unit tests
types/          Shared TypeScript types
```

## License

MIT

## Related

- House: [Zahra](https://github.com/velora-app)
- [Velora](https://github.com/velora-app/velora) for databases
- [Yasmeen](https://github.com/velora-app/yasmeen) for local ports
