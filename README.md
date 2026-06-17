Story Buddy
An AI-powered storytelling companion for kids. Reads aloud a story, then quizzes the listener with a fun question — complete with a bouncy robot avatar, confetti celebrations, and kid-friendly interactions.

What's Inside
This repo contains two implementations of the same Story Buddy experience:

Folder	Tech	Purpose
/ (root)	React + Vite + TanStack Start	Web preview — runs in the browser
/flutter	Flutter + Dart	Native mobile app (iOS/Android)
Both share the same story content, quiz logic, TTS integration, and kid-friendly UI.

Web Version (React/Vite)
Quick Start
bun install
bun dev
Open http://localhost:3000 — you'll see the Story Buddy screen with Pip the robot.

How It Works
Tap "Read Story" — Pip starts narrating using the browser's speechSynthesis API.
Quiz prefetches in parallel — while the audio plays, a simulated 2-second fetch runs so the quiz is ready instantly when the story ends.
Answer the question — choose from 4 colorful options. Wrong answers shake the card; correct answers trigger confetti and show a celebration message.
Hear another story — resets everything for a fresh round.
Key Files
File	Purpose
src/components/story-buddy/StoryBuddyScreen.tsx	Main screen layout
src/components/story-buddy/useStoryController.ts	State machine (narration + quiz lifecycle)
src/components/story-buddy/ttsService.ts	Web Speech API wrapper
src/components/story-buddy/QuizPanel.tsx	Quiz UI with confetti + shake animations
src/components/story-buddy/BuddyAvatar.tsx	Pip avatar with mood states
Architecture Highlights
Playback ID invalidation: Every play() call increments a ref-based ID so stale TTS callbacks never corrupt the current state.
Prefetch with supersede logic: The quiz fetch starts alongside TTS. If the user hits Stop mid-story, the prefetch is cancelled and its result is safely ignored.
Loading state guard: If the prefetch hasn't finished by the time TTS completes, a friendly "Pip is cooking up a fun question…" card appears with animated dots.
Flutter Version
Quick Start
cd flutter
flutter pub get
flutter run
Key Files
File	Purpose
flutter/lib/screens/story_buddy_screen.dart	Main screen
flutter/lib/state/story_controller.dart	Full state machine (mirrors React version)
flutter/lib/services/tts_service.dart	flutter_tts wrapper with cancel-safe completers
flutter/lib/widgets/quiz_panel.dart	Quiz UI
flutter/lib/widgets/buddy_avatar.dart	Animated robot avatar
Architecture Highlights
Completer-based TTS: Each speak() call owns exactly one Completer<SpeakResult>, preventing orphaned futures when stop() is called.
Same prefetch pattern: _startQuizPrefetch() runs in parallel with _tts.speak(), giving instant quiz reveals.
Pause → resume as restart: Android TTS pause support is inconsistent across engines, so resumeStory() safely replays from the start.
Shared Concepts
Concept	React	Flutter
Narration state machine	"idle" | "preparing" | "playing" | "finished" | "error"	NarrationStatus enum
Quiz state machine	"hidden" | "loading" | "visible" | "wrong" | "correct"	QuizStatus enum
Mock story + quiz	mockPayload.ts	_mockPayload const
Prefetch delay	2000ms (QUIZ_FETCH_MS)	2000ms (_fetchQuiz)
Playback invalidation	playbackIdRef.current++	_playbackId++
Scripts
# Web dev server
bun dev

# Web production build
bun run build

# Flutter run
cd flutter && flutter run

# Flutter build release
cd flutter && flutter build apk
Tech Stack
Web: React 19 · TanStack Start · TypeScript · Tailwind CSS · Web Speech API · canvas-confetti

Mobile: Flutter · Dart · flutter_tts

License
MIT
