# 잔소리 (Jansori) — Digital Detox by Doing

**An Android app that turns screen-time limits into small real-world missions: when you exceed your limit on an app, a voice "nag" reminds you, and you prove you put the phone down with a photo.**

*Slogan: 행동으로 인증하고, 동기로 극복하자 — verify with action, overcome with motivation.*

> 2-person team project, July 2025 · 은주연 (Korea University) & 나현호 (KAIST School of Computing)
<!-- TODO: add the event/program name (e.g. hackathon or camp) and any award, and describe your own part -->

**APK:** [download (Google Drive)](https://drive.google.com/file/d/1JuDiz5hhWONxCf3P3O9nT-ScKSBllgMK/view?usp=sharing)

<p>
<img src="https://github.com/user-attachments/assets/268ba3f5-a02f-4bd4-9e78-c943f411e426" width="180">
<img src="https://github.com/user-attachments/assets/b7bd5eb3-0b1b-454a-a780-f5fba1b2049d" width="180">
<img src="https://github.com/user-attachments/assets/498bc4c1-8344-4b08-932b-33430c437b2c" width="180">
<img src="https://github.com/user-attachments/assets/57c59c3d-04ec-457c-9d3c-bd88fd269af0" width="180">
<img src="https://github.com/user-attachments/assets/a8b790f3-e5ed-43a9-b5bf-497fe87b1dfd" width="180">
</p>

---

## Features

| Screen | What it does |
|---|---|
| **Home** | Weekly success rate, average screen time, per-day usage chart, live per-app usage with visual warnings |
| **Calendar** | Daily success/failure, photo verification saved to the calendar, cover photo per day, image download |
| **App detail** | Per-app usage statistics, set or remove a time limit, achievement calendar and report |
| **Alert settings** | Sound / vibration / message style — default lines, K-pop "editions", or your own text, read aloud with an AI voice |

## How it works

- A **Kotlin native module** (`UsageMonitorModule`) exposes Android `UsageStatsManager` data and per-app time limits to React Native.
- A **foreground service** (`MonitoringService`) keeps checking usage in the background and fires a notification + voice alert once a limit is exceeded.
- Verification photos are taken in-app (Vision Camera) and registered with the media scanner so they appear in the gallery.

## Tech stack

React Native 0.80 (CLI) · TypeScript · Kotlin native modules · Android UsageStatsManager · Zustand · TanStack Query · Notifee · react-native-vision-camera · react-native-calendars · AsyncStorage

## Run (Android)

```bash
npm install
npm start          # Metro
npm run android    # requires Android SDK; grant "Usage access" permission on first launch
```

## Future work

- Voice alerts in collaboration with real artists
- Sharing verifications between friends
- Automatic daily reports exported as PDF
