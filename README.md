## Contributor to Telegram's open source

My code is merged into [**Loom**](https://github.com/TelegramMessenger/Loom), Telegram's declarative UI engine written in Swift and Rust, and into [**Telegram for macOS**](https://github.com/TelegramMessenger/telegram-macos).

| Merged | Repository | Pull request | What it does |
| --- | --- | --- | --- |
| Dec 2026 | [TelegramMessenger/Loom](https://github.com/TelegramMessenger/Loom) | [#2313](https://github.com/TelegramMessenger/Loom/pull/2313) | Fixes 7 SVG rendering bugs: gradients, clip paths, group opacity and stretched strokes |
| Dec 2026 | [TelegramMessenger/Loom](https://github.com/TelegramMessenger/Loom) | [#2539](https://github.com/TelegramMessenger/Loom/pull/2539) | Makes the GPUI renderer work out animations itself: up to 24% fewer CPU instructions per frame, and one crash fixed |
| Dec 2026 | [TelegramMessenger/Loom](https://github.com/TelegramMessenger/Loom) | [#2741](https://github.com/TelegramMessenger/Loom/pull/2741) | Lays out tabs, underlines and strikethroughs on Linux and Windows as on macOS, for text in both directions |
| Dec 2026 | [TelegramMessenger/Loom](https://github.com/TelegramMessenger/Loom) | [#3060](https://github.com/TelegramMessenger/Loom/pull/3060) | Moves the text layout system of the app to shared code that runs on macOS, Linux and Windows |
| Dec 2026 | [TelegramMessenger/telegram-macos](https://github.com/TelegramMessenger/telegram-macos) | [#3147](https://github.com/TelegramMessenger/telegram-macos/pull/3147) | Records voice messages with real Opus on Linux, using the app's own recorder code |
| Dec 2026 | [TelegramMessenger/telegram-macos](https://github.com/TelegramMessenger/telegram-macos) | [#3194](https://github.com/TelegramMessenger/telegram-macos/pull/3194) | Lays out photo captions, live story comments and profile descriptions in code that also builds on Linux |
| Dec 2026 | [TelegramMessenger/telegram-macos](https://github.com/TelegramMessenger/telegram-macos) | [#3205](https://github.com/TelegramMessenger/telegram-macos/pull/3205) | Selects message text in code that also builds on Linux |
| Dec 2026 | [TelegramMessenger/telegram-macos](https://github.com/TelegramMessenger/telegram-macos) | [#3214](https://github.com/TelegramMessenger/telegram-macos/pull/3214) | Lays out message reactions in code that also builds on Linux |
| Dec 2026 | [TelegramMessenger/telegram-macos](https://github.com/TelegramMessenger/telegram-macos) | [#3343](https://github.com/TelegramMessenger/telegram-macos/pull/3343) | Lays out bubble text, link previews, rich messages and media captions in code that also builds on Linux |
| Dec 2026 | [TelegramMessenger/telegram-macos](https://github.com/TelegramMessenger/telegram-macos) | [#3387](https://github.com/TelegramMessenger/telegram-macos/pull/3387) | Builds and tests on Linux the part of the app that reads the data for its screens from Telegram's engine |
| Dec 2026 | [TelegramMessenger/telegram-macos](https://github.com/TelegramMessenger/telegram-macos) | [#3400](https://github.com/TelegramMessenger/telegram-macos/pull/3400) | Runs the 282 tests of the package behind the app's screens on Linux and Windows |
| Dec 2026 | [TelegramMessenger/telegram-macos](https://github.com/TelegramMessenger/telegram-macos) | [#3413](https://github.com/TelegramMessenger/telegram-macos/pull/3413) | Tests the wallet engine on Linux and builds the same library on every machine |
| Dec 2026 | [TelegramMessenger/Loom](https://github.com/TelegramMessenger/Loom) | [#3206](https://github.com/TelegramMessenger/Loom/pull/3206) | Writes numbers, durations and file sizes with 66 to 98% fewer CPU instructions, with the same text |
| Dec 2026 | [TelegramMessenger/telegram-macos](https://github.com/TelegramMessenger/telegram-macos) | [#3455](https://github.com/TelegramMessenger/telegram-macos/pull/3455) | Runs the first 78 interface tests of the app on Linux and Windows |
| Dec 2026 | [TelegramMessenger/Loom](https://github.com/TelegramMessenger/Loom) | [#3313](https://github.com/TelegramMessenger/Loom/pull/3313) | Brings the text editor of the message field to Linux and Windows, with its editing code shared with macOS |
| Dec 2026 | [TelegramMessenger/Loom](https://github.com/TelegramMessenger/Loom) | [3ca7993](https://github.com/TelegramMessenger/Loom/commit/3ca79935) | Brings text in containers and pictures, protected documents and layout direction of hosted views to Linux and Windows |
| Dec 2026 | [TelegramMessenger/Loom](https://github.com/TelegramMessenger/Loom) | [2c4a5fe](https://github.com/TelegramMessenger/Loom/commit/2c4a5feb) | Brings the app's text menu and copying with formatting to Linux and Windows |
| Dec 2026 | [TelegramMessenger/Loom](https://github.com/TelegramMessenger/Loom) | [add175b](https://github.com/TelegramMessenger/Loom/commit/add175bc) | Brings pointer state, glyph masks and accessibility hooks to Linux and Windows, and fixes seven faults the app's tests found |
| Dec 2026 | [TelegramMessenger/Loom](https://github.com/TelegramMessenger/Loom) | [#3379](https://github.com/TelegramMessenger/Loom/pull/3379) | Brings window overlays, the app's effects and the hand-off of native views to Linux and Windows |
| Dec 2026 | [TelegramMessenger/telegram-macos](https://github.com/TelegramMessenger/telegram-macos) | [#3480](https://github.com/TelegramMessenger/telegram-macos/pull/3480) | Brings the passcode lock and its encrypted key storage to Linux and Windows |
| Dec 2026 | [TelegramMessenger/telegram-macos](https://github.com/TelegramMessenger/telegram-macos) | [#3695](https://github.com/TelegramMessenger/telegram-macos/pull/3695) | Builds the wallet core, with its encrypted secrets, for Linux |
| Dec 2026 | [TelegramMessenger/gpui](https://github.com/TelegramMessenger/gpui) | [#2528](https://github.com/TelegramMessenger/gpui/pull/2528) | Draws large photos from their decoded pixels on Apple GPUs, without a second copy in memory |
| Dec 2026 | [TelegramMessenger/telegram-macos](https://github.com/TelegramMessenger/telegram-macos) | [#3719](https://github.com/TelegramMessenger/telegram-macos/pull/3719) | First tests on Linux for the screens of a chat, a channel and Saved Messages |
| Dec 2026 | [TelegramMessenger/Loom](https://github.com/TelegramMessenger/Loom) | [#3473](https://github.com/TelegramMessenger/Loom/pull/3473) | Lets a chat lift one element out of its document, with its live views, on Linux and Windows as on macOS |
| Dec 2026 | [TelegramMessenger/telegram-macos](https://github.com/TelegramMessenger/telegram-macos) | [#3696](https://github.com/TelegramMessenger/telegram-macos/pull/3696) | Keeps the Swift compiler for Windows from crashing on the backend of the app |
| Dec 2026 | [TelegramMessenger/Loom](https://github.com/TelegramMessenger/Loom) | [#3426](https://github.com/TelegramMessenger/Loom/pull/3426) | Tests and checks Telegram's screens with 37 to 41% fewer CPU instructions, with the same results |
| Dec 2026 | [TelegramMessenger/telegram-macos](https://github.com/TelegramMessenger/telegram-macos) | [#3784](https://github.com/TelegramMessenger/telegram-macos/pull/3784) | Builds the wallet's data for its screens on Linux, with its first tests |
| Dec 2026 | [TelegramMessenger/Loom](https://github.com/TelegramMessenger/Loom) | [#3516](https://github.com/TelegramMessenger/Loom/pull/3516) | Keeps animations, timers, media, particles and 3D scenes going in elements that the app draws in a layer of its own on Linux and Windows |
| Dec 2026 | [TelegramMessenger/Loom](https://github.com/TelegramMessenger/Loom) | [#3538](https://github.com/TelegramMessenger/Loom/pull/3538) | Opens a chat with a shorter first frame: 27% fewer CPU instructions when it slides in over the chat list, with the same pictures |
<!-- Add a new merged pull request as a row above this line. -->

<a href="https://github.com/TelegramMessenger/Loom/pull/2313"><img src="images/loom-2313.png" width="600" alt="SVG drawings in LoomDesktop before and after pull request 2313"></a>

[All my merged pull requests in Telegram's repositories →](https://github.com/search?q=org%3ATelegramMessenger+is%3Apr+is%3Amerged+author%3Aadirov&type=pullrequests)

