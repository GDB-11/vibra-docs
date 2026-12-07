# 019 — App Intents as the 4th native iOS tool

**Status:** Decided (2026-12-06). Extends the 3 tools confirmed on 2026-11-23; it does not replace them.

## Context
The course requires implementing and researching native iOS tools. Three were confirmed (StoreKit 2, AVFoundation + MediaPlayer, WidgetKit + ActivityKit; see [ios-native-tools.md](../ios-native-tools.md)). App Intents was kept as a reserve, an *Idea, not a decision*. The user asked for a 4th tool, which also covers the case where the course counts WidgetKit and ActivityKit as one.

## Options considered
- **App Intents (chosen):** exposes app actions and content to Siri, Shortcuts and Spotlight. No paid account or special permission (same filter as [R03](r03-apns-push.md), [R04](r04-sign-in-with-apple.md), [R05](r05-carplay.md)). Reuses `PlaybackService` and the entitlement result from [009](009-entitlements-backend.md); no new backend work.
- Another tool: not chosen; none was proposed.

## Choice
- Intents: play, pause, play a specific track.
- `AppShortcutsProvider` with Spanish phrases.
- `TrackEntity` (`AppEntity`) with a query, so tracks can be chosen in Shortcuts and found in Spotlight.
- An intent on a locked track follows the backend's entitlement result; the app applies no access rules of its own.
- Research document in Spanish: `research/app-intents.md` (`AppIntent`, `AppEntity`, `AppShortcutsProvider`, Siri/Shortcuts/Spotlight integration, Simulator limitations).

## Consequences
- Planned in Sprint 3 ([sprints/sprint-3.md](../sprints/sprint-3.md)): one backlog item (intents, entity, Simulator tests) plus the research item.
- Adds scope to an already heavy sprint, accepted by the user ("all in").
- If time runs short, App Intents is the first of the native-tool work that could be cut, but then the course would still have its 3 confirmed tools.

## Open items
- **To verify:** which Siri voice and Spotlight features work in the Xcode Simulator.
- **To verify:** how a play intent reaches the player when the app is not running (process relaunch in the background).
- **To verify:** that a locked-track intent can show the preview or a clear message without opening the paywall.
