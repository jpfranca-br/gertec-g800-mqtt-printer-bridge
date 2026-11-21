# How we built the G800 print bridge

A build log: how a Gertec Smart G800 payment terminal (Android 8.1, 58 mm thermal printer) became a
receipt printer that Home Assistant, scripts and voice assistants can print to over MQTT.

It was built over a few sessions by the terminal's owner and [Claude Code](https://claude.com/claude-code).
The owner did the physical parts: tapping prompts on the terminal, photographing test prints, typing
passwords. Claude read the device, wrote the code, ran the builds and checked each result.

```
Home Assistant · scripts · voice  →  MQTT broker (TLS)  →  app on the G800  →  built-in printer service  →  paper
```

| | |
|---|---|
| Paper | 58 mm, 384 dots wide |
| Terminals | 2 |
| Releases | v0.3.0 → v0.5.1 |
| Vendor SDK used | none |

Private details (broker address, network, serial numbers, credentials) are left out on purpose.

---

## 1. Choosing the shape

The terminal sat on USB with debugging on and its Wi-Fi on the home network. Its printer isn't a normal
Android printer: no USB printer, no network port. Only an app running on the terminal can reach it.
So something had to be installed on the G800, and the question was how the outside world would talk
to that app.

The first idea was a small web server on the terminal. The owner preferred **MQTT**, through an
existing broker on a VPS that Home Assistant already uses. That turned out better: the terminal only
makes an outgoing connection, so nothing listens on it, it works from anywhere, and Home Assistant
speaks MQTT natively.

| Topic under `pos/<serial>/` | Direction | What it carries |
|---|---|---|
| `status` | from POS | `online` / `offline` (retained; the broker publishes `offline` if the terminal drops) |
| `state` | from POS | paper, battery, Wi-Fi, counters, versions (retained) |
| `cmd/print` | to POS | a JSON job, or plain text |
| `evt/print` | from POS | the result of each job |

## 2. No SDK, so read the terminal

Gertec's SDK had moved behind a login on a support portal. Before going there, we listed what was
installed on the terminal and found a system app, `com.xcheng.printerservice` (the hardware maker's
printer service), offering a binder interface that other apps can call.

The app's code wasn't inside its APK: Android had pre-compiled it into a `.vdex` file. We pulled that
file, cut the embedded DEX out of it, and ran Android's `dexdump` with checksum checking off (the
device rewrites some bytecode, which breaks the checksum). That gave the full interface: 17 methods
with their exact transaction numbers, the callback interface, and the formatting keys.

```
1  upgradePrinter()          ← never called by the app
4  printerInit(cb)
7  printText(text, cb)
8  printTextWithAttributes(text, map, cb)
10 printBitmap(bitmap, cb)
12 printBarCode(data, a, b, c, flag, cb)
13 printQRCode(data, a, b, cb)
15 sendRAWData(bytes, cb)
17 printerPaper(cb) → boolean
… 17 in total
```

> In Android's interface (AIDL) files, the order of the methods *is* the numbering. Writing them in
> the recovered order reproduces the exact codes, which was checked against the generated code before
> anything ran on the device. Getting it wrong could have called method 1, the firmware upgrade.

The result is [`IPrinterService.aidl`](../app/src/main/aidl/com/xcheng/printerservice/IPrinterService.aidl).

## 3. A toolchain on a bare PC

The PC had no Java or Android tools. JDK 17, the Android command-line tools and Gradle were downloaded
as portable zips onto a spare drive, each download approved by the owner and checked against the
publisher's checksum. One surprise: Google had replaced `sdkmanager` with a new `android`
command-line tool that uses different package names.

## 4. Learning the printer by printing

The interface gives names and types, not meanings. What does the integer in
`printQRCode(data, a, b)` mean? The answer came from **probe sheets**: receipts where every variant is
labelled, photographed by the owner and read back.

```
            PROBE 1
-- bold (key_attributes_weight) --
weight 0: Recibo ABC 123
weight 1: Recibo ABC 123
weight 700: Recibo ABC 123         ← no difference: "weight" is ignored
- - - - - - - - - - - - - - - - - -
QR A=4 B=200: a proper QR code     ← B is the size in pixels
QR A=2 B=2:   tiny, on the right   ← A is the alignment
```

| Setting | What it turned out to mean |
|---|---|
| alignment | 0 = center, 1 = left, 2 = right (not the usual order) |
| bold | `typeface` 1 (2 = italic, 3 = sans-serif); `weight` does nothing |
| QR code | `(data, alignment, size in pixels)` |
| barcode | `(data, alignment, width px, height px, flag)`; the flag had no visible effect |
| callbacks | `printerInit` never answers; the others report start, complete, length |

The first test print also showed that the ROM hides Android's debug-level log lines, which made a
working job look stuck. Logging moved to info level.

## 5. The broker and its certificate

The broker (Mosquitto 2, so MQTT 5) uses a Let's Encrypt certificate from the newer ECDSA chain.
Android 8.1 trusts the older root that chain ends in, but not the newer ones, and can't use TLS 1.3.
The app therefore bundles Let's Encrypt's two roots next to Android's own list, and the broker was
checked to accept TLS 1.2.

The terminal got its own MQTT user, restricted to its own topics. Turning on per-user rules in
Mosquitto means *every* user needs a rule, so the existing Home Assistant and Zigbee users were given
full access in the same change, with an automatic rollback if the broker failed to restart.

> Passwords never went through the chat: the owner typed them into a hidden prompt or a terminal tab,
> scripts read them from a git-ignored file, and Claude only ever saw that they were set.

## 6. Making it generic

- **Nothing compiled in.** Broker, user and topics live in a config file pushed over ADB. The app moves
  it into private storage and deletes the pushed copy, because shared storage is readable by other
  apps on Android 8.1.
- **Serial number as the device ID**, so one APK serves any number of terminals.
- **Configure without a PC:** a Settings screen (PIN-protected) that can scan a config QR code with the
  terminal's camera.
- **Any broker:** `mqtts://` or `mqtt://`; Android's CAs plus Let's Encrypt plus an optional custom CA.

## 7. What a job can be

A job is a list of blocks. Plain text works too: anything that isn't JSON prints as-is.

```json
{ "blocks": [
  { "type": "text", "value": "SHOPPING LIST", "align": "center", "size": 32, "bold": true },
  { "type": "line" },
  { "type": "columns", "cols": ["[ ]", "Milk"], "widths": [1, 6] },
  { "type": "qrcode", "value": "https://example.com", "size": 240 },
  { "type": "feed", "lines": 3 }
]}
```

- **Columns and lines** are drawn by the app as images, because the printer's own column function was
  never decoded.
- **Templates** are stored on the terminal, with `{{placeholders}}` and loops for item lists.
- **ESC/POS** (the byte language most receipt software speaks) is translated into blocks.
- **Images** get Floyd–Steinberg dithering, so photos and coloured logos print as dot patterns instead
  of black blobs. A generated grey test card ([`examples/dither-test.png`](../examples/dither-test.png))
  proved it.
- **Files:** PDFs are rendered on the terminal with Android's own PDF renderer, white margins trimmed
  and fitted to 384 dots; images and text files work too. Tall images go to the printer in 256-row
  strips.

## 8. Home Assistant

The app announces itself through MQTT discovery, so each terminal appears as a device with sensors
(online, paper out, battery, Wi-Fi, jobs printed) and a `notify` entity that prints whatever message
it gets.

- **A dashboard tab** with both terminals side by side.
- **An upload card:** a small custom card (plain JavaScript, no build step) to pick a PDF, photo or text
  file, choose the terminal and pages, and see the result.
- **A shopping-list script**, built in a separate session: it asks the terminal for a fresh paper
  reading, groups items by supermarket section with an AI model, prints, and returns one sentence for
  the voice assistant to say. It answers within 15 seconds because the voice assistant gives up after
  about 30.

Generic copies of the dashboard, card, script and automation examples are in [`ha/`](../ha/README.md).

## 9. A second terminal

The second G800 came with older firmware. Before installing anything, we pulled its printer service
and compared the interface with the one already recovered: same 17 methods, same numbers. Then it was
the same app, the same broker user, and its own serial-number topics, with no broker change needed.

## 10. Releases and updating from the terminal

Pushing a version tag makes GitHub Actions build and sign the APK and publish it with checksums. Each
release was downloaded again and checked: checksum, signing key, version, and the presence of the new
code.

Since v0.5.0, **Settings → Check for updates** on the terminal finds the latest release, downloads it,
checks the SHA-256 and the signing key, and opens Android's installer. Android 8.1 doesn't allow silent
installs, so someone taps Install. Development builds are signed with a different key and can't take
release updates, so each terminal was switched to the release build once. After that, v0.5.1
installed on both terminals from their own screens.

## 11. Running out of paper

The most interesting bug was quiet. Without paper the printer doesn't refuse a job; it stops answering
and keeps the data. When paper goes back in, it prints the rest: half a receipt on the new roll.
Meanwhile the app had reported the job as printed.

- The app now checks for paper before each job and fails at once if there is none.
- If the paper runs out mid-job, it stops and calls the printer's reset, which turned out to throw away
  the held data.
- The job is held and **reprinted from the start** once paper is back, checked every 3 seconds, in
  order, for up to an hour.

Two tests with the owner at the terminal confirmed it: a job sent without paper printed complete when
paper was loaded, and a 60-line receipt interrupted by opening the lid came out once, whole, with no
fragment.

## 12. Things that went wrong

| What | Why, and the fix |
|---|---|
| The QR scanner crashed | The scanner library calls an Android support class but doesn't ship it. Opening the camera crashed until the app added that library itself. |
| A logo reached the public repo | A local test file with a third-party logo embedded slipped into a commit. It was removed, and files are now staged by name only. |
| The first release said version 1 | The build used GitHub's run number as the version code. Versions now come from the tag: v1.2.3 becomes 10203. |
| `\n` became a line break | Generated Kotlin got a real newline inside a string. The compiler caught it at once. |
| The test client got dropped | The small MQTT tool never sent keep-alive pings, so the broker closed long listens after 90 seconds. |
| An SSH session dropped at the sudo prompt | The broker change silently didn't happen. Checking the access file afterwards caught it, and the step was run again. |

## 13. How the work was split

- **Claude** read the device, wrote and built the code, drove ADB and the broker over SSH, published
  releases, and checked each result.
- **The owner** approved downloads, typed passwords into prompts Claude couldn't see, tapped through
  permission screens, swapped paper rolls, and photographed probe sheets.
- **Two kinds of notes:** a public [`CLAUDE.md`](../CLAUDE.md) in the repo for anyone working on the
  code, and a private, git-ignored notes file with machine-specific details, both loaded automatically
  in later sessions.
- **Side work** such as the shopping-list skill ran in its own session from a short brief, so the main
  one stayed focused.

---

Gertec Smart G800, printer firmware V3.0.2, app v0.5.1. Setup and usage: [README](../README.md).
