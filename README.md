Pebble Mineclock
================

An Analog/Digital Pebble watchface inspired by the Minecraft clock.

![](screenshots/screenshot_v1.2_chalk.gif)

## Features

- Analog dial that rotates throughout the day, just like the Minecraft clock item
- Digital time display overlaid on the dial
- Supports both square and round Pebble displays

## Supported Platforms

- Aplite (Pebble Classic)
- Basalt (Pebble Time)
- Chalk (Pebble Time Round)
- Diorite (Pebble 2)
- Emery (Pebble Time 2)
- Flint (Pebble 2 Duo)
- Gabbro (Pebble Round 2)

## Development

### Prerequisites

- [Pebble SDK](https://developer.rebble.io/) (v4.0 or later)

### Build

```
npm run build
```

### Install on an emulator

```
npm run aplite
npm run basalt
npm run chalk
```

See `package.json` for the full list of available platform scripts (emulator and physical device).
