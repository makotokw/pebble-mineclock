# Agent Development Guide - Pebble Mineclock

This project is a Pebble native watchface that mimics the Minecraft clock.

## Build/Configuration Instructions

### Prerequisites
- Pebble SDK (v4.0 or later)

### Setup & Build
1. **Build the project**:
   ```bash
   pebble build
   ```
   Or using npm:
   ```bash
   npm run build
   ```
2. **Clean build artifacts**:
   ```bash
   pebble clean
   ```

### Emulator / Installation
The `package.json` contains scripts for various Pebble platforms:
- `npm run aplite`: Install on Aplite (Pebble Classic)
- `npm run basalt`: Install on Basalt (Pebble Time)
- `npm run chalk`: Install on Chalk (Pebble Time Round)
- `npm run diorite`: Install on Diorite (Pebble 2)
- `npm run emery`: Install on Emery (Pebble Time 2)
- `npm run flint`: Install on Flint (Pebble 2 Duo)
- `npm run gabbro`: Install on Gabbro (Pebble Round 2)
- `npm run iphone`: Install on physical iPhone
- `npm run android`: Install on physical Android

## Additional Development Information

### Code Style
- **Indentation**: 2 spaces.
- **Naming**: `snake_case` for functions and variables. Static variables often prefixed with `s_`.
- **Platform Handling**: Extensive use of `PBL_IF_ROUND_ELSE` and `#if PBL_PLATFORM_...` to handle different screen shapes and capabilities.

### Key Features
- **Demo Mode**: `src/mineclock.c` contains a `USE_DEMO_MODE` macro. When enabled, the watchface cycles through times quickly, which is useful for taking screenshots or debugging animations.
- **Unobstructed Area**: Supports Pebble's Unobstructed Area API (for system overlays like heart rate or battery), with layout adjustments in `digital.c` and `analog.c`.
- **Resources**: Fonts and images are defined in `package.json` under the `pebble` section.

### Debugging
Use `APP_LOG(APP_LOG_LEVEL_DEBUG, "message")` for logging. To see logs in the emulator:
```bash
pebble install --emulator basalt --logs
```
