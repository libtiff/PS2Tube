# PS2Tube

**Native video playback and experimental online video browsing for the Sony PlayStation 2.**

PS2Tube is a homebrew project exploring how far the PlayStation 2 can be pushed as a modern multimedia device. Its goal is to bring a controller-friendly video browsing and playback experience to a console released in 2000, with media decoding, rendering and audio playback running on the PS2 itself.

The project is written primarily in C and C++ and developed with the PS2 homebrew toolchain. It includes an experimental integration with YouTube, but it is not an official YouTube application.

## ❤️ Support the project

PS2Tube is a passion project. Bringing video playback to hardware from the early 2000s takes a considerable amount of time, patience and experimentation. Behind every successful playback are many hours of low-level programming, debugging, memory optimization, testing and fixing unexpected platform-specific issues.

If you enjoy the project, appreciate the work behind it, or simply want to see more modern homebrew on the PlayStation 2, a donation would be greatly appreciated. Your support helps make it possible to dedicate more time to development, test on real hardware, maintain the native playback engine and document the project for the community.

**Support PS2Tube:**

<!-- Replace the placeholder URL below with your own donation page before publishing. -->
[☕ Make a donation](https://buymeacoffee.com/libtiff)

Donations are entirely optional. You can also support the project by starring the repository, sharing constructive feedback, reporting reproducible bugs or contributing improvements.

Thank you to everyone who helps keep PS2 homebrew alive. Every contribution, big or small, means a lot.

> **Development status:** Experimental / work in progress. Native playback has been demonstrated in PCSX2. Compatibility with every video and with physical PS2 hardware is not yet established.

<!-- Optional: add a screenshot by saving it as docs/screenshot.png and inserting:
![PS2Tube running on PlayStation 2](docs/screenshot.png)
-->

## Features

- Native H.264 (AVC) video decoding using OpenH264.
- Native AAC-LC audio decoding using Helix AAC.
- MP4 container parsing, including progressive files with both audio and video tracks.
- Audio playback through the PS2's audio subsystem, with audio/video synchronization.
- HTTP/HTTPS media reading and buffered streaming.
- PS2 controller navigation, video search, thumbnails and a TV-friendly interface.
- Return to search results after playback or supported media-open failures, without restarting the application.
- Embedded QuickJS runtime, adapted for the PS2's Emotion Engine.

## What currently works

| Feature | Development status |
| --- | --- |
| Native video and audio decoding | Demonstrated |
| Local progressive MP4 playback | Demonstrated |
| Buffered HTTP media reads | Demonstrated on a controlled test server |
| Search and thumbnail rendering | Demonstrated |
| Repeated playback and return to results | Demonstrated |
| Online video playback | Experimental; selected videos have played successfully |
| Physical PS2 compatibility | Pending broader verification |
| Universal format and resolution support | Not established |

### Confirmed test configuration

| Component | Configuration |
| --- | --- |
| Video resolution | 320 × 240 (240p) |
| Video codec | H.264 / AVC |
| Audio codec | AAC-LC |
| Audio format | 44.1 kHz, stereo |
| Development test environment | PCSX2 |

These are tested configurations, not maximum supported specifications. Higher resolutions and other formats remain subject to testing and the PS2's performance and memory constraints.

## Under the hood

The playback engine is designed around the PS2's limited memory and processing resources. Media data is read through buffered random-access readers, MP4 sample metadata is parsed separately from compressed media data, and native decoders feed the video renderer and audio subsystem.

The project combines:

- **PS2SDK** — platform and homebrew support.
- **OpenH264** — H.264 decoding.
- **Helix AAC** — AAC decoding.
- **wolfSSL** — TLS networking.
- **QuickJS** — embedded JavaScript runtime.
- **PCSX2** — emulator-based development and regression testing.

The engineering challenge goes beyond simply displaying a video: CPU time, memory, audio clocks, network latency, buffering, controller input and resource cleanup all need to coexist on hardware with only 32 MiB of main RAM.

## Building and testing

Development currently uses a Linux/WSL environment with the PS2 homebrew cross-compilation toolchain. PCSX2 is used for testing the ELF executable.

Build documentation, dependency setup and reproducible release instructions are still being prepared. For development testing, use local media that you own or are authorized to use. Do not include private credentials, session data or service-specific secrets in a public checkout or bug report.

## Roadmap

- [x] Native H.264 and AAC decoding
- [x] Progressive MP4 parsing and playback
- [x] Buffered media reading
- [x] Controller-driven video browsing interface
- [x] Thumbnail rendering
- [x] Repeated playback and return to results
- [ ] Broader native playback and stability tests
- [ ] Physical PS2 testing across different console models
- [ ] Performance profiling and additional resolution tests
- [ ] Improved error messages and recovery
- [ ] Reproducible builds and dependency documentation
- [ ] Public release preparation and third-party compliance review

## Contributing

Constructive issue reports and contributions to the native media engine, UI, accessibility, performance and platform compatibility are welcome.

For bug reports, please include the build version, whether you used PCSX2 or a physical console, the steps to reproduce the issue and any relevant sanitized diagnostic output.

## Disclaimer and third-party services

PS2Tube is an independent homebrew research and development project. It is not affiliated with, endorsed by or an official product of Sony Interactive Entertainment, Google or YouTube.

Online playback is experimental and may change or become unavailable. Use the project only with media and interfaces you are authorized to access, subject to applicable service terms and content rights. Service integration is subject to review before public distribution. No universal playback or future service compatibility is promised.

## Acknowledgments and licensing

Thank you to the PS2 homebrew community and the developers behind PS2SDK, OpenH264, Helix AAC, wolfSSL, QuickJS and PCSX2. Their work makes projects like this possible.

Third-party components retain their respective licenses and copyright notices. The project's own license and a complete third-party notices file should be finalized before a public source release.

---

**Keeping the PlayStation 2 alive, one frame at a time.**
