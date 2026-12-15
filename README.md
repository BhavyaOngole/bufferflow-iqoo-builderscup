# KinetiScribe — Surface-Vibration & Acoustic On-Device AI Notepad

> **iQOO Builders Cup – India Edition (Round 1 Idea Submission)**  
> **Track:** Productivity | **Format:** Solo Android Builder (Kotlin + Jetpack Compose + On-Device AI)

## One-Line Pitch
Turn any desk or table into a screen-off, hands-free AI notepad using Android's motion sensors, microphone, and a local quantized LLM—100% offline.

## Problem Statement
In lectures, meetings, labs, and workshops, unlocking a phone to type notes breaks focus, looks intrusive, or is difficult with wet or gloved hands. Cloud-dependent voice assistants require screen interaction or wake words, send sensitive conversations off-device, and often fail to turn messy spoken notes into structured tasks without network access.

## Proposed Solution
When placed flat on a desk (even with the screen off), **KinetiScribe** uses Android's linear accelerometer and microphone to detect physical table-tap rhythms and surface vibrations near the device.
- **Tap & Vibration Triggers:** Distinct tap patterns (e.g., double-tap to start a note, triple-tap to mark urgent) wake capture without touching the screen.
- **On-Device AI Structuring:** A local quantized Small Language Model (SLM) turns raw spoken/shorthand captures into structured meeting notes, action items, and native Android Calendar events offline.
- **Low Thermal & Battery Footprint:** Event-driven sensor wake-ups keep idle overhead low and work smoothly with on-device execution profiles.

## Planned Architecture (Built During Hackathon Window)
- **App & UI:** Kotlin, Jetpack Compose, Material 3, Room Database
- **Sensing & Triggers:** Android `SensorManager` (`TYPE_LINEAR_ACCELERATION` Z-axis spike detection) + transient acoustic gating (`AudioRecord`)
- **On-Device AI:** Quantized local SLM via MediaPipe Tasks GenAI / LiteRT + native Android intents (`CalendarContract`)
- **Hybrid Fallback:** Optional cloud model escalation if enabled by the user during complex multi-step tasks

## Development Roadmap
- **Round 1 (Dec 15, 2026):** Idea & system architecture specification
- **Round 2 (Dec 16–20, 2026):** Native Android APK prototype, on-device model integration, and demo video
- **Finale (Dec 26–27, 2026):** Live build, profiling, and pitch on the iQOO 16

## Originality & Attribution Notice
All code and project artifacts will be written during the hackathon window in accordance with the iQOO Builders Cup rules. Any third-party models, SDKs, or open-source libraries used will follow their respective licenses and be explicitly attributed.
