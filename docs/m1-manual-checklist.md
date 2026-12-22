# M1 manual checklist for #2862

The macOS app on Apple Silicon (M1) must keep Background and Dry-run usable
when Input Monitoring is off, report Input Monitoring clearly, and only let
the missing tap block Drive (and Live running in Drive mode).

CI covers this on the `macos-14` arm64 runner; run these steps on a real M1
Mac before releasing a change to the brain connection or permissions.

## Setup

1. Build and install Freefall on the M1 Mac (`make app` or the release DMG).
2. Start the brain from the app (Settings > Brain: **Start the brain
   automatically** on) and confirm `brain.log` has `listening on` and no
   traceback.
3. Open `~/Library/Application Support/Freefall/readiness.json` after the app
   launches. It includes `"input_monitoring": true|false`, and `problems`
   lists `"input-monitoring"` only when that grant is actually off.
4. Run `freefall doctor`. Its **Freefall.app's own permissions** section
   includes an **Input Monitoring** row and, when it is off, names
   `System Settings > Privacy & Security > Input Monitoring`. The terminal's
   own permissions are not substituted for Freefall.app's.

## Permissions: Input Monitoring off

Turn Input Monitoring off for Freefall in System Settings, quit and reopen
Freefall, leaving Accessibility, Screen Recording and Microphone on.

1. **Background:** send a typed request and a push-to-talk request. Neither
   is blocked by `Allow Input Monitoring for Freefall`; the overlay reaches
   the brain and acts in the target app.
2. **Dry-run:** send a request. It plans and shows the steps without the
   Input Monitoring block.
3. **Drive:** send a request. The answer card says `Allow Input Monitoring for
   Freefall` and names `System Settings > Privacy & Security > Input
   Monitoring`; the status is **Not reachable** with the Input Monitoring
   reason rather than a generic network failure. Turn it on, relaunch, and
   Drive connects and takes over as before.
4. **Live in Drive mode:** turn Live on while Drive is the effective mode.
   With Input Monitoring off it is refused/stopped with the Input Monitoring
   reason; in Background or Dry-run, Live still works.

## Brain connection failures

Use a temporary `Settings > Brain` address or stop the brain for each case;
the popover and Settings must name the right kind of failure, never a bare
"Not reachable":

| Condition | Expected reason |
|---|---|
| Brain stopped / nothing listening | refused (nothing is listening) |
| Plain HTTP response, e.g. HTTP 426 instead of 101, or non-WebSocket page | protocol/handshake (mentions 426/101) |
| HTTP 401/403, or the brain closes with 1008 ("only the app that started it") | unauthorized (401/403 or owner token) |
| Brain accepts the socket but never sends `session.created` | timed out (`The brain did not answer in time...`) |

Check the popover's card and Settings > Brain both show the same full reason.

## Auth and origin sanity

1. Start a brain by hand (`freefall serve`) and use `freefall-client connect`
   or a WebSocket client with the wrong owner proof: the brain closes with
   1008 `"this brain serves only the app that started it"` and the app does
   not send frames, state or input.
2. Send a WebSocket handshake with a browser `Origin` header to the brain:
   the brain rejects it (403), while the app's handshake succeeds (101) and
   `session.create`/`session.created` round-trips without a 426.
