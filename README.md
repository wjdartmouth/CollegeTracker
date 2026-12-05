# 🎓 College Tracker

An iOS college application app for students in Hong Kong and Japan. Track schools, deadlines, and documents, with local reminders. Counselor sharing and essay AI are not in this version.

**Ship status:** see [SHIP_STATUS.md](SHIP_STATUS.md). The app is a student-first client for the bundled Hong Kong + Japan catalog (839 schools: 21 Hong Kong SAR + 818 Japan) with searchable add, catalog facts, and JUPAS / EJU (and related) pathway screens. Counselor CloudKit sharing and essay AI are deferred.

> Bundle ID and CloudKit container follow the existing Xcode project: `edu.asu.jwang875.CollegeTracker` / `iCloud.edu.asu.jwang875.CollegeTracker`. Confirm before App Store Connect whether to keep this ASU-era identifier or migrate to `com.jianwang.CollegeTracker`.

---

## ✨ Features

### For Students
- **Application dashboard** — Greeting, overdue and upcoming deadline carousels, college status board, and Schools / In Progress / Upcoming stats
- **College catalog** — Search and add from 839 bundled Hong Kong + Japan schools (college-data: 21 Hong Kong SAR + 818 Japan). Custom entry remains as a fallback.
- **9 application statuses** — Researching → In Progress → Submitted → Interviewing → Accepted / Waitlisted / Deferred / Rejected → Enrolled
- **Deadline tracking** — Region-aware types: JUPAS and Non-JUPAS for Hong Kong; EJU, Common Test, Comprehensive (AO), and School Recommendation for Japan; plus scholarship, financial aid, interview, custom, and US ED/EA/RD. Urgency color-coding (red < 7 days, amber < 30 days, green otherwise).
- **Smart notifications** — Local reminders at 9:00, 30 days / 1 week / 1 day / day-of, titled with the deadline type (JUPAS, EJU, etc.). Regular notifications only — no Critical Alerts entitlement. Tapping a reminder opens that school’s deadlines. Reminders reschedule when the student tabs appear and cancel when a deadline is completed or deleted. Settings shows whether they are on.
- **Document vault** — Region-aware types including JUPAS applications, personal statements, school reports, EJU scores, transcripts, recommendations, and (still available) Common App / supplemental essays.
- **Essay editor** — Full-screen editor with live word count progress bar and word limit tracking
- **Essay feedback** — Coming soon. The editor shows that label and does not send essay text off the iPhone. The request code remains in the tree with the network call disabled.
- **College comparison** — Side-by-side table for up to 3 schools
- **Progress charts** — Donut chart of application statuses, chronological deadlines-by-month, document progress (JUPAS / personal statement / EJU), quick stats grid
- **Settings** — Reminder permission and status, an in-app privacy policy, and the app version

### For Counselors
- **Coming soon** — Onboarding offers a Counselor chip marked Coming soon. Existing counselor profiles see a gate screen and can continue as a student. CloudKit student-sharing is deferred; there is no fake local-UUID "iCloud sharing".

---

## 🏗️ Architecture

Pattern: **MVVM** with SwiftData persistence. CloudKit sync is not available until the iCloud capability and entitlements are configured in Xcode and verified on a signed device.

```
CollegeTracker/
├── App/
│   └── CollegeTrackerApp.swift        @main, SwiftData + CloudKit ModelContainer,
│                                       UNUserNotificationCenterDelegate setup
│
├── Models/
│   ├── Models.swift                   All SwiftData models and enums:
│   ├── CatalogCollege.swift           Bundled HK + Japan catalog row (Codable)
│   └── AdmissionPathway.swift         JUPAS / EJU / other pathway rows + region helper
│
├── Resources/
│   ├── universities_hk_japan_v1.json  839-school HK + Japan catalog (incl. majors + notes)
│   └── admissions_pathways_v1.json    HK + Japan admissions pathways (official HK CSV + Japan join table)
│
├── Services/
│   ├── CollegeCatalogStore.swift      Loads and searches the bundled catalog
│   ├── AdmissionsStore.swift          Looks up pathways by catalog id
│   ├── AIFeedbackService.swift        Anthropic API integration — structured essay
│                                       feedback with score parsing (deferred)
│   ├── CloudKitService.swift          iCloud container `iCloud.edu.asu.jwang875.CollegeTracker`
│   ├── NotificationService.swift      Local (non-critical) deadline reminders (30d/7d/1d/0d at 9:00)
│   ├── DeadlineReminderPlan.swift     Reminder identifiers, titles, and lead-time policy
│   └── StudentCRMMetrics.swift        Chronological month buckets and document progress stats
│
├── Views/
│   ├── RootView.swift                 Onboarding flow, role selection, MainTabView
│   ├── Dashboard/
│   │   └── DashboardView.swift        Greeting, stat cards, deadline timeline
│   │                                   carousel, college list
│   ├── Colleges/
│   │   ├── CollegeListView.swift      Searchable list, status filter chips,
│   │   │                              compare mode, catalog add-college sheet
│   │   ├── CatalogCollegePicker.swift Search + region chips for the bundled catalog
│   │   ├── PathwaySection.swift       Catalog facts + JUPAS / EJU pathway cards
│   │   └── CollegeDetailView.swift    Segmented tabs: pathways, deadlines, documents, notes
│   ├── Documents/
│   │   ├── DocumentVaultView.swift    Cross-college document vault with type filters
│   │   └── EssayEditorView.swift      Full-screen editor, word count progress bar.
│   │                                  Essay AI shows Coming soon and is not tappable.
│   ├── Settings/
│   │   └── SettingsView.swift         Reminder status, privacy policy, version
│   ├── AIFeedback/
│   │   └── EssayFeedbackView.swift    Kept in the tree. Not presented in v1.
│   └── Charts/
│       └── ProgressDashboardView.swift  Overall progress ring, status donut chart,
│                                         deadlines-by-month bar chart, document progress,
│                                         quick stats grid
│
└── Shared/
    └── Extensions.swift               Color(hex:), date formatting, cardStyle()
```

### Key Patterns

| Pattern | Where Used | Why |
|---|---|---|
| `SwiftData` | All 5 models | Local persistence; intended iOS 17.0 minimum |
| `@Query` | All list views | Live model fetching that auto-refreshes UI on changes |
| `@Bindable` | Detail views | Direct two-way binding to SwiftData model objects |
| `CloudKit (.automatic)` | `ModelContainer` | Sync is conditional on Xcode iCloud capability, entitlements, and device verification |
| `Anthropic API` | `AIFeedbackService` | Present, disabled in v1 (`networkEnabled == false`) |
| `UNUserNotificationCenter` | `NotificationService` | Multi-interval deadline reminders |
| `Charts` framework | `ProgressDashboardView` | Donut + bar charts from native iOS 16 Charts |

---

## 📦 Data Models

### `UserProfile`
The top-level user record. Owns all colleges via a cascade-delete relationship.
- `role: UserRole` — `.student` or `.counselor`
- `managedStudentIDs: [String]` — counselor-only: CloudKit record IDs of students being managed

### `College`
One school in the student's list.
- `status: ApplicationStatus` — one of 9 statuses from Researching to Enrolled
- `acceptanceRate: Double?` — for comparison and charts
- `ranking: Int?` / `qsRankText` — QS World rank from the bundled catalog
- `portalURL: String?` — opens in Safari from the detail view
- Cascades to `[Deadline]` and `[Document]` on delete

### `Deadline`
A specific due date tied to a college.
- `type: DeadlineType` — Region-aware list (JUPAS, Non-JUPAS, EJU, Common Test, Comprehensive (AO), School Recommendation, plus scholarship / interview / custom and US ED/EA/RD)
- `daysRemaining` — computed from today, drives urgency color
- `urgencyColor` — red (≤7 days), amber (≤30 days), green (>30 days)

### `Document`
An essay, transcript, or other file attached to a college.
- `wordLimit: Int?` — if set, shows a live progress bar in the editor
- `wordCountStatus` — `.ok`, `.nearLimit` (>90%), `.over` (>100%)
- `feedbackHistory: [EssayFeedback]` — full AI review history, cascade-deleted

### `EssayFeedback`
One AI review session.
- `focusArea: String` — which aspect Claude was asked to evaluate
- `score: Int?` — parsed X/10 from the response
- `wordCountAtTime: Int` — word count when feedback was requested

---

## 🤖 AI Essay Feedback

Not in v1. The student UI does not present `EssayFeedbackView`. `AIFeedbackService.networkEnabled` is `false`, so `getFeedback` returns before any network call. Do not add an API key for this release.

The disabled request path still targets the Anthropic API (`claude-sonnet-4-20250514`) with a structured system prompt that forces a consistent response format:

```
SCORE: X/10
STRENGTHS:
- ...
IMPROVEMENTS:
- ...
SUGGESTIONS:
- ...
ENCOURAGEMENT: ...
```

The service then parses that format using regex and string extraction into a `ParsedFeedback` struct, which drives the structured UI in `EssayFeedbackView` — score badge, strengths list, improvements list, suggestions list, and encouragement quote.

**Available focus areas:**
Overall Review · Structure & Flow · Authentic Voice · Prompt Alignment · Grammar & Style · Conciseness

> ⚠️ Do not add an Anthropic API key for the Hong Kong / Japan v1 ship. Turning the network call back on also means putting Other User Content back in `PrivacyInfo.xcprivacy` and the App Privacy answers.

---

## Bundled catalog and pathways

The app ships Hong Kong + Japan data from [college-data](https://github.com/wjdartmouth/college-data) as two JSON files under `CollegeTracker/Resources/`:

- `universities_hk_japan_v1.json` — 839 schools (21 Hong Kong SAR + 818 Japan), including majors and admissions notes
- `admissions_pathways_v1.json` — Japan join table (EJU / domestic / international qualifications / returnee, plus `JP_SYSTEM`) and official `universities_hk_admissions_v1.csv` rows for 21 Hong Kong schools (JUPAS / local non-JUPAS / international non-JUPAS, plus `HK_SYSTEM`)

The Xcode project uses a file-system synchronized group, so new files in `Resources/` are picked up automatically. To regenerate after a college-data update:

```bash
python3 scripts/generate_bundled_data.py
```

The script looks for a sibling `college-data` or `college-data-git` checkout, or `COLLEGE_DATA_DIR`. It requires the official Hong Kong admissions CSV (`universities_hk_admissions_v1.csv`) as well as the catalog and Japan admissions CSVs. Pathway timelines are descriptive; they are not turned into deadline records automatically.

---

## 🚀 Getting Started

### Requirements

- Xcode 26.3 or later (the checked-in project was last upgraded with Xcode 26.3)
- iOS 17.0+ deployment target (matches all app and test targets in the checked-in Xcode project)
- Apple Developer account for signed device testing and any future CloudKit configuration

---

### 1. Open the checked-in project

1. Clone or download this repository.
2. Open `CollegeTracker.xcodeproj` in Xcode.
3. Select the `CollegeTracker` scheme and choose an iOS 17+ Simulator or connected device.
4. For a device build, select your Development Team under **Signing & Capabilities**.

The project and synchronized source groups are already included. Do not create a new Xcode project or add the source files manually.

---

### 2. CloudKit availability

CloudKit sync is **not available in the current project configuration**. Until the iCloud capability, entitlements, and container are configured and verified on a signed device, treat the app as local SwiftData storage.

When enabling CloudKit, configure the iCloud capability and the container `iCloud.edu.asu.jwang875.CollegeTracker` in Xcode. The bundle identifier is `edu.asu.jwang875.CollegeTracker`; confirm both identifiers and team access before creating the App Store Connect record. Do not describe sync as available until a signed-device test confirms it.

---

### 3. Local notifications

Deadline reminders use the local UserNotifications framework. The app requests notification permission and schedules reminders on-device; Push Notifications capability is not required for these local reminders. Test both denied permission and later enabling permission in iOS Settings.

---

### 5. Set Deployment Target

The checked-in app, unit-test, and UI-test targets use **iOS 17.0**. Keep this minimum consistent across targets and this README; change it only after checking API availability and building against the chosen deployment target.

Required for SwiftData, `@Bindable`, `@Query`, and the Charts framework.

---

## ⚙️ Configuration Checklist

- [ ] CloudKit sync is unavailable until iCloud capability and entitlements are configured, the container is selected, and sync is verified on a signed device. Until then, describe storage as local.
- [ ] Bundle ID — confirm `edu.asu.jwang875.CollegeTracker` (or migrate to `com.jianwang.CollegeTracker` before creating the App Store record)
- [ ] Development Team — set in both Signing & Capabilities
- [ ] Essay AI — leave `AIFeedbackService.networkEnabled` false for v1. Do not add an API key.
- [ ] App icon — add to `Assets.xcassets`

---

## 📐 Data Flow

```
User adds a college
    ↓
AddCollegeView saves College + optional Deadline to SwiftData
    ↓
SwiftData syncs to iCloud CloudKit container (automatic)
    ↓
NotificationService.scheduleReminders() — 4 notifications per deadline
    ↓
DashboardView @Query refreshes automatically

Essay feedback (not in v1)
    ↓
Editor shows Coming soon. getFeedback throws before URLSession.
```

---

## 🗺️ Roadmap

- [ ] Common App essay prompt library
- [ ] Acceptance odds calculator based on GPA / test scores
- [ ] Counselor dashboard — view all managed students in one place
- [ ] Document file attachments (PDF upload for transcripts)
- [ ] Calendar view of all deadlines across schools
- [ ] App Store submission checklist per school
- [ ] Export to PDF — full application summary
- [ ] Widgets — upcoming deadline on home screen
- [ ] Siri Shortcuts — "When is my Harvard deadline?"

---

## 🛠 Tech Stack

| Technology | Version | Purpose |
|---|---|---|
| Swift | 5.9+ | Language |
| SwiftUI | iOS 17 | UI framework |
| SwiftData | iOS 17 | Persistence |
| CloudKit | iOS 17 | iCloud sync (via SwiftData `.automatic`) |
| Charts | iOS 16+ | Donut + bar charts |
| UserNotifications | iOS 10+ | Multi-interval deadline reminders |
| Anthropic API | not called in v1 | Essay feedback code is present and disabled |

---

## 📄 License

MIT License. Free to use, modify, and distribute.
