# 🛡️ Kharcha Kavach

**An on-device AI guardian that stops UPI fraud at the exact moment of payment.**

> Your phone already knows you're on a suspicious call, sharing your screen, and opening a payment app. Kharcha Kavach connects the dots on the device itself and stops the fraud before the money moves.

**Track:** FinTech and Commerce
**Platform:** Android (Kotlin)

---

## 📌 Table of Contents
- [The Problem](#-the-problem)
- [Who Has It](#-who-has-it)
- [Our Solution](#-our-solution)
- [What the Phone Does](#-what-the-phone-does)
- [Panic Score](#-panic-score)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Demo Flow](#-demo-flow)
- [Privacy and Permissions](#-privacy-and-permissions)
- [Known Limitations](#-known-limitations)
- [Roadmap](#-roadmap)
- [Business Model](#-business-model)
- [Getting Started](#-getting-started)
- [Team](#-team)

---

## 🚨 The Problem

UPI fraud in India is rising fast. Scammers call a victim, create panic or false trust ("your account will be blocked", "scan this QR to receive your refund") and coach them live into approving a payment, sharing an OTP, or installing a remote-access app.

Existing protections only warn **after** the money is gone, or show generic pop-ups that people ignore.

## 👥 Who Has It

| Group | Pain |
|---|---|
| **First-time digital users and elders** | Trust a confident voice on the phone and can't spot a scam in the moment |
| **Small shopkeepers** | Get fake "payment successful" screenshots and spoofed confirmation SMS |
| **Families** | Can't help a parent in the moment because they don't know it's happening |

## ✅ Our Solution

Kharcha Kavach sits **between intent and payment**. It watches for danger signs around a payment and steps in before the money moves.

- **Mid-call scam warning:** detects scam phrases ("share OTP", "scan to receive money") and warns by voice and visual alert
- **QR and collect-request decoder:** explains any payment in plain language, e.g. *"You will PAY ₹9,999 to a new merchant created 2 days ago."*
- **Live Panic Score:** fuses multiple phone signals and freezes the payment screen for a 30-second cool-off when risk is high
- **Regret-proof spending nudges:** flags payments that break your normal pattern
- **Family Guardian mode (opt-in):** a trusted family member gets a one-tap approve/block alert for large payments to unknown receivers
- **Shopkeeper mode:** flags fake payment screenshots and spoofed confirmation SMS

All warnings are **voice-first and vernacular-first** (Hindi, Marathi, Tamil and more) for the users who actually get scammed.

## 📱 What the Phone Does

Only the phone sees the call, the screen, the camera and the user's behavior at the same moment. No bank backend or web app can connect these dots.

| Phone capability | Role in the app |
|---|---|
| **Voice / mic** | Offline speech model listens (on speakerphone) for scam phrases |
| **Camera** | Scans the QR and decodes the `upi://` payload to reveal PAY vs RECEIVE traps |
| **Sensors / touch behavior** | Detects hesitation, rapid taps and shaky input that suggest the user is being coached |
| **Call state** | Notices an unknown or VoIP caller on a live call while a UPI app opens |
| **System signals** | Detects screen-share or remote-access apps (AnyDesk, TeamViewer) running during payment |
| **Notifications / SMS** | Spots spoofed "payment received" messages and phishing links |
| **Clipboard** | Flags an OTP or UPI ID copied right after a call starts |
| **On-device AI (NPU / SLM)** | Fuses all signals into the Panic Score, privately and offline |
| **Speaker, haptics, overlay** | Vibrates and speaks the warning in the user's language on top of the payment screen |

## 🔥 Panic Score

A live risk meter built from combined signals. Example:

```
Unknown caller              +30
Screen-share app running    +40
UPI app opened mid-call     +20
Coached-touch pattern       +10
-----------------------------
Panic Score                 100  →  Payment screen frozen, 30-second cool-off starts
```

Weights above are illustrative and tunable. The final version learns thresholds from the on-device classifier.

## 🏗️ Architecture

```
 ┌──────────────────────── Android Device ────────────────────────┐
 │                                                                 │
 │  Signal Collectors                                              │
 │  ├─ Call state / Call Screening API                             │
 │  ├─ Mic (speakerphone) → Offline ASR (Whisper-tiny / Vosk)      │
 │  ├─ Camera → ML Kit QR scanner → UPI deep-link parser           │
 │  ├─ Accessibility service → foreground app + screen-share check │
 │  ├─ Touch / motion sensors → behavior features                  │
 │  └─ Notification listener / SMS / clipboard                     │
 │                         │                                       │
 │                         ▼                                       │
 │            Context Fusion Engine (on-device)                    │
 │      Scam-intent classifier + anomaly model → Panic Score       │
 │                         │                                       │
 │                         ▼                                       │
 │   Intervention Layer: overlay, haptics, TTS, cool-off lock      │
 │                         │                                       │
 └─────────────────────────┼───────────────────────────────────────┘
                           ▼
              Firebase push → Family Guardian (approve / block)
```

## 🧰 Tech Stack

| Layer | Choice |
|---|---|
| App | Android, Kotlin, Jetpack Compose |
| On-device speech | Whisper-tiny / Vosk (offline) |
| Scam-intent classifier | Quantized TFLite / ONNX model or Gemma-class SLM |
| QR parsing | ML Kit + UPI deep-link parser (`upi://pay?...`) |
| Anomaly detection | Lightweight local model on transaction SMS history |
| Voice output | Android TTS (multi-language) |
| Intervention | Accessibility service + system overlay + haptics |
| Family alerts | Firebase Cloud Messaging |

## 🎬 Demo Flow

1. A "scammer" calls the phone: *"Sir, scan this QR to receive your refund."*
2. The phone **warns by voice mid-call** in the user's language.
3. The user scans the QR anyway. The app decodes it: **"This will DEBIT ₹9,999."**
4. The Panic Score crosses the threshold and the payment screen freezes for 30 seconds.
5. A parent's phone buzzes with a Guardian alert. One tap blocks the payment.
6. The dashboard shows: *Scams stopped: 3 | Money saved: ₹21,000.*

## 🔒 Privacy and Permissions

- **100% on-device inference.** Call audio, SMS and screen content never leave the phone.
- Only a minimal, opt-in alert (amount, receiver ID, risk level) is sent to a Family Guardian.
- Accessibility, overlay, notification and mic permissions are requested with clear, plain-language consent.
- Nothing is stored in the cloud by default.

## ⚠️ Known Limitations

- Android restricts direct call-audio capture, so the demo uses **speakerphone mic capture** and the **Call Screening API** for caller metadata.
- Accessibility and overlay permissions require explicit user consent and may be flagged by some OEM battery managers.
- Whisper-tiny / Vosk accuracy on noisy, accented regional speech needs more fine-tuning.
- iOS is far more locked down and is not supported in this version.

## 🗺️ Roadmap

- [ ] Fine-tuned scam-phrase models for more Indian languages and dialects
- [ ] Partnership-ready SDK for UPI apps, banks and telcos
- [ ] Deeper integration with the Call Screening and Play Protect ecosystem
- [ ] iOS companion with the features Apple allows
- [ ] Federated learning to improve models without collecting raw data

## 💼 Business Model

- **B2B2C:** embeddable fraud-safety SDK for banks, UPI apps and telcos
- **Family plan:** premium subscription for Guardian mode and multi-device protection
- Aligned with RBI's push on fraud prevention and digital trust

## 🚀 Getting Started

```bash
# Clone the repo
git clone https://github.com/<your-username>/kharcha-kavach.git
cd kharcha-kavach

# Open in Android Studio, sync Gradle, then run on a physical device
# (emulators can't fully simulate call state, mic and sensors)
```

**Requirements:** Android 10+ (API 29+), Android Studio, a physical device with mic and camera.

**First run:** grant the Accessibility, Overlay, Notification and Microphone permissions when prompted.

## 👨‍💻 Team

| Name | Role |
|---|---|
| _Your Name_ | _Role_ |
| _Teammate_ | _Role_ |

---

## 📄 License

MIT. See [LICENSE](LICENSE).

> *India does a billion UPI transactions a day, but trust is the real currency. Kharcha Kavach makes every payment safe for the person who can least afford a mistake.*