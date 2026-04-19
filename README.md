# OpenClaw

An AI-powered Android automation agent built with Jetpack Compose.

## Features

- **Dashboard** — Live agent status card with animated states, active task tracking, quick action grid
- **Chat** — Command interface with typing indicator and suggestion chips
- **Tasks** — Full task history log
- **Memory** — Agent context viewer
- **Plugins** — Toggle automation plugins (AutoReply, ScreenCapture, Scheduler, OCR, GitHub)
- **Settings** — System and advanced configuration
- **Accessibility Service** — UI automation via gestures and node inspection

## Setup

### Prerequisites
- Android Studio Arctic Fox or newer
- JDK 17
- Android SDK 34

### Steps

1. Open this folder in Android Studio
2. **Generate the Gradle wrapper** (required — the `.jar` is not included):
   ```bash
   gradle wrapper --gradle-version 8.4
   ```
   Or copy `gradle/wrapper/gradle-wrapper.jar` from any existing Android project.
3. Sync Gradle (`File → Sync Project with Gradle Files`)
4. Build and run on a device or emulator (minSdk 26 / Android 8.0+)

### Accessibility Service
After installing, go to **Settings → Accessibility → OpenClaw** and enable the service to allow UI automation.

## CI/CD

GitHub Actions workflow at `.github/workflows/build.yml` triggers on every push to `main` or `develop`, building a debug APK and uploading it as an artifact.

## Project Structure

```
app/src/main/java/com/openclaw/
├── MainActivity.kt
├── OpenClawApplication.kt
├── data/
│   ├── model/          # AgentModels, ChatModels
│   └── repository/     # AgentRepository
├── service/            # ClawAccessibilityService
├── ui/
│   ├── AgentApp.kt     # Nav host + scaffold
│   ├── chat/           # ChatScreen
│   ├── dashboard/      # DashboardScreen + cards
│   ├── memory/         # MemoryScreen
│   ├── plugins/        # PluginsScreen
│   ├── settings/       # SettingsScreen
│   ├── tasks/          # TasksScreen
│   ├── components/     # Shared UI (BottomNav, CommonUi, AmbientGlow)
│   ├── theme/          # OpenClawTheme
│   └── viewmodel/      # AgentViewModel
└── util/               # Extensions
```
