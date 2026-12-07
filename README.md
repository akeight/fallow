
<div align="center">

# Fallow

**A creative pause companion.**

macOS · iOS

*Honorable Mention — Silicon Valley School of Design Competition 2026*

<img src="docs/hero.jpg" alt="Fallow — three orbs resting in an open sky" width="100%">

<br>

### What if technology protected the empty space that creatives need?

Designers and other creatives have many tools for making ideas.<br>
Almost none protect the empty space the work needs.

Fallow is not another place to produce.<br>
It is a place to set a thought down.

</div>

<br>

## Meet Fallow

https://github.com/user-attachments/assets/2698699d-7a4b-485f-97c0-828f27ac7d23

<br>

## The experience

### Beside your work.

*Fallow for macOS.*

Fallow stays beside the work. Say what you are carrying, or type it. Choose how far away you need to get. Press and hold the orb until the thought rests.

The desktop stays yours.

<p align="center">
  <img src="docs/mac-carrying.png" alt="Capturing a creative thought on macOS" width="50%">
</p>

<p align="center">
  <img src="docs/mac-resting.png" alt="A thought resting beside the work on macOS" width="100%">
</p>

<br>

### Away from your desk.

*Fallow for iPhone.*

The same quiet space, wherever you are. Capture what you are carrying, let a thought rest, or return to it when you are ready.

<p align="center">
  <img src="docs/ios-home.png" alt="Fallow iOS home screen" width="34%">
  &nbsp;&nbsp;&nbsp;
  <img src="docs/ios-resting.png" alt="A resting thought on iOS" width="34%">
</p>

<br>

### Coming back, when you're ready.

When a return was chosen, Fallow sends one gentle nudge. A breath, an open-ended rest, or a night you are running on empty stays quiet.

You can let it be for now.

<br>

## Designed with intention

Fallow explores a different relationship between technology and creative work. Rather than helping people produce more, it creates space to disengage, recover perspective, and return on their own terms.

| Design principle | Expression |
| :--- | :--- |
| **Intentional friction** | Press-and-hold interactions create a deliberate moment of release. |
| **Ambient presence** | A quiet desktop companion that exists beside the work rather than interrupting it. |
| **Sensory continuity** | Organic motion, atmospheric landscapes, sound, and haptic feedback make the pause feel tangible. |
| **Permission to disconnect** | Open-ended rest without productivity scores, streaks, or pressure to return. |
| **Gentle reentry** | Thoughtful transitions and optional reminders instead of demanding notifications. |

<br>

## Under the hood

Fallow is designed and developed natively for Apple's platforms, with a shared application core and distinct experiences for macOS and iOS.

### Technologies

| Technology | Purpose |
| :--- | :--- |
| Swift | Core application logic and shared services |
| SwiftUI | Declarative interfaces and custom animations |
| AppKit | Native floating macOS companion panels |
| Swift Observation | Reactive application and session state |
| Speech & AVFoundation | Voice capture, transcription, and audio |
| UserNotifications | Gentle, session-aware return reminders |
| OpenAI API | Structured thought distillation and creative-state interpretation |
| UserDefaults | Local session persistence |

### Architecture

    Fallow
    ├── Shared
    │   ├── Session lifecycle and state
    │   ├── Thought interpretation
    │   ├── Voice capture
    │   ├── Return policies and notifications
    │   └── Persistence and synchronization interface
    │
    ├── macOS
    │   ├── Floating companion panel
    │   ├── Orb interactions and motion
    │   └── Desktop softening and return experience
    │
    ├── iOS
    │   ├── Home and pause experiences
    │   ├── Atmospheric environments
    │   └── Rest, reflection, and reentry
    │
    └── Tests
        └── Session lifecycle tests

### AI with boundaries

Fallow uses AI to help distill an unresolved thought and identify patterns of creative stuckness.

The interpreter is constrained by a structured response schema and recognizes four creative states:

- Looping
- Too much input
- Lost perspective
- Running on empty

It is intentionally not a creative assistant. It does not solve the creative problem, generate ideas, or prescribe what someone should do next.

The decision to pause remains with the person.

### Development status

Fallow currently supports native experiences on both macOS and iOS, with local session persistence and staged cross-device continuity for demonstration.

The shared synchronization interface is designed to support a future production synchronization service.

<br>

## Recognition

**Honorable Mention — Silicon Valley School of Design, 2026**

Fallow was independently conceptualized, designed, and developed for the Silicon Valley School of Design competition.

From product strategy and interaction design to native application engineering, Fallow explores how technology can support the creative process without asking more of it.

<br>

---

<div align="center">

### A little space changes things.

Coming soon to macOS and iOS.

<img src="docs/app-store-badge.png" alt="Coming soon to the App Store" width="120">

<br><br>

Designed and developed by [Allyson Keightley](https://github.com/akeight).

*Made for the space between ideas.*

</div>
