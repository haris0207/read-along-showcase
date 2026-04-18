<p align="center">
  <h1 align="center">📖 ReadAlong</h1>
  <p align="center">
    <strong>A native Android pronunciation trainer built with Kotlin & Jetpack Compose</strong>
  </p>
  <p align="center">
    <img src="https://img.shields.io/badge/Platform-Android-34A853?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
    <img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin" />
    <img src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
    <img src="https://img.shields.io/badge/Architecture-MVVM-FF6B5B?style=for-the-badge" alt="MVVM" />
    <img src="https://img.shields.io/badge/Status-In%20Development-FFC857?style=for-the-badge" alt="In Development" />
  </p>
</p>

---

## 🎯 What is ReadAlong?

**ReadAlong** is a personal Android app designed to help users improve their English pronunciation through interactive reading sessions. Paste any text, choose between **Listen Mode** (hear the text read aloud with synchronized word highlighting) or **Speak Mode** (read aloud yourself and get real-time pronunciation feedback), and review your progress over time.

> _Built as a hands-on learning project to master native Android development with Kotlin and Jetpack Compose, transitioning from a React Native background._

---

## ✨ Key Features

### 🔊 Listen Mode — Text-to-Speech with Word Tracking
- Android TTS engine reads your text aloud
- **Real-time word-by-word highlighting** — the current word is visually tracked as TTS speaks
- Adjustable playback speed (0.5x → 2.0x)
- Pause/resume controls
- Session auto-completes when TTS finishes

### 🎤 Speak Mode — Pronunciation Practice
- Uses Android `SpeechRecognizer` to capture live speech
- **Real-time word matching** — words light up green (correct) or red (mispronounced) as you speak
- Manual mic control — tap to start recording, tap again to stop
- Error-tolerant matching with fuzzy comparison logic
- No auto-retry loops; clean, user-controlled UX

### 📊 Review & Progress
- Post-session review screen with accuracy breakdown
- Mispronounced words tracked across sessions with attempt counts
- "Hear it" button — tap any mispronounced word to hear the correct pronunciation
- Persistent review list that builds over time

### 🎨 Premium Dark UI — "Nocturnal Echo" Design
- Deep midnight navy color palette (`#1A1F3C`) with layered surfaces
- Accent colors: Electric Indigo, Vivid Coral, Emerald Green, Warm Amber
- Material 3 theming with both dark and light mode support
- Branded wordmark landing screen
- Clean, distraction-free reading experience

---

## 🏗️ Architecture & Design

```
com.readalong.app/
├── data/
│   ├── model/          # Data classes (ReadingSession, WordResult, etc.)
│   └── MispronounceStore.kt  # Tracks mispronounced words across sessions
├── navigation/
│   └── NavGraph.kt     # Jetpack Navigation Compose setup
├── speech/
│   ├── TtsManager.kt               # Text-to-Speech engine wrapper
│   ├── SpeechRecognizerManager.kt   # Speech recognition engine wrapper
│   └── WordMatcher.kt              # Fuzzy word matching algorithm
├── ui/
│   ├── components/     # Reusable UI components
│   │   ├── HighlightedTextDisplay.kt  # Color-coded word display
│   │   ├── PlaybackControls.kt        # TTS/Mic control bar
│   │   ├── FeedbackPanel.kt           # Post-recognition feedback
│   │   ├── TextInputSection.kt        # Text entry card
│   │   └── TextDisplaySection.kt      # Read-only text view
│   ├── screens/        # Full-screen composables
│   │   ├── HomeScreen.kt      # Landing / text input
│   │   ├── SessionScreen.kt   # Active listen/speak session
│   │   └── ReviewScreen.kt    # Post-session review
│   └── theme/          # Material 3 design tokens
│       ├── Color.kt    # Full brand color palette
│       ├── Theme.kt    # Dark/Light theme configuration
│       └── Type.kt     # Typography scale
├── util/
│   └── PermissionHelper.kt  # Runtime mic permission handling
├── viewmodel/
│   └── ReadAlongViewModel.kt  # Central state management (MVVM)
└── MainActivity.kt     # App entry point
```

### Architecture Pattern: **MVVM**
- **Single shared ViewModel** scoped at the navigation graph level — all screens observe the same state
- **StateFlow** for reactive state management (Kotlin coroutines)
- **Unidirectional data flow** — UI observes state, dispatches actions to ViewModel
- Clean separation between speech engines, business logic, and UI

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Kotlin 2.1 |
| **UI Framework** | Jetpack Compose (Material 3) |
| **Architecture** | MVVM with AndroidViewModel |
| **State Management** | Kotlin StateFlow + Coroutines |
| **Navigation** | Jetpack Navigation Compose |
| **Text-to-Speech** | Android TTS Engine (`TextToSpeech`) |
| **Speech Recognition** | Android `SpeechRecognizer` API |
| **Build System** | Gradle (Kotlin DSL) |
| **Min SDK** | 24 (Android 7.0) |
| **Target SDK** | 35 |

---

## 🧠 Technical Highlights

### Real-Time Word Matching
The `WordMatcher` uses a custom fuzzy matching algorithm that tolerates minor pronunciation differences while still catching genuine mispronunciations. It processes both partial (streaming) and final speech results for responsive feedback.

### Speech Recognition Error Handling
`SpeechRecognizerManager` dynamically handles language settings with fallback to the device's default locale, ensuring compatibility across different Android OEMs (Samsung, Pixel, etc.) where TTS/ASR language support varies.

### Word-Level TTS Tracking
`TtsManager` hooks into the TTS engine's `UtteranceProgressListener` to receive character-range callbacks, mapping them back to word indices for precise visual highlighting during playback.

### Mic State Machine
Speak Mode uses a clean three-state model (`IDLE → RECORDING → PROCESSING`) with manual user control, avoiding the fragile auto-retry patterns common in speech recognition UIs.

---

## 📱 App Flow

```mermaid
graph TD
    A[Home Screen] -->|Enter text| B{Choose Mode}
    B -->|Listen| C[Session: TTS Playback]
    B -->|Speak| D[Session: Speech Recognition]
    C -->|TTS Complete| E[Review Screen]
    D -->|User Stops| E
    E -->|New Session| A
    E -->|View History| F[Mispronounced Words List]
```

---

## 🚀 Future Plans

- [ ] Sentence-by-sentence mode for longer passages
- [ ] Persistent storage for reading history (Room DB)
- [ ] Pre-loaded reading passages (graded by difficulty)
- [ ] Pronunciation score / accuracy percentage
- [ ] Export session results
- [ ] Widget for daily practice reminders

---

## 📬 Contact

**Haris Khan**

This is a personal learning project — feel free to reach out if you'd like to discuss the architecture, Android development, or anything else!

---

<p align="center">
  <sub>Built with ❤️ using Kotlin, Jetpack Compose, and late-night debugging sessions</sub>
</p>
