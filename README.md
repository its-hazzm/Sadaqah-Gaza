# Sadaqah (صدقة) — Offline-First Mobile Islamic Engine 📱

[![React Native](https://img.shields.io/badge/React%20Native-0.72-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactnative.dev/)
[![Expo](https://img.shields.io/badge/Expo-SDK%2049-000020?style=for-the-badge&logo=expo&logoColor=white)](https://expo.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Architecture](https://img.shields.io/badge/Architecture-Offline--First%20%7C%20Zero--API-success?style=for-the-badge)](#-system-architecture--technical-decisions)
[![Google Play](https://img.shields.io/badge/Google%20Play-Under%20Review-414141?style=for-the-badge&logo=googleplay&logoColor=white)](#-release--deployment-pipeline)
[![Platform](https://img.shields.io/badge/Platform-Android%20(AAB%20%2F%20APK)-green?style=for-the-badge&logo=android&logoColor=white)](#-download--installation)

A resilient, standalone mobile utility and Quran reader engineered in **React Native** and **Expo**. Architected from the ground up with an **offline-first paradigm** to guarantee uninterrupted access during severe telecommunication and electrical blackouts in Gaza, operating completely free from external cloud dependencies or remote API calls.

---

## 🏛️ Engineering Motivation & Background

In regions subjected to continuous electrical grid failures, infrastructure destruction, and prolonged telecommunication blackouts, standard mobile applications that rely on cloud backends, remote databases, or streaming endpoints become non-functional.

**Sadaqah** was engineered as an engineering response to these constraints:
1. **Zero External Latency:** 100% of data assets (604 pages of the canonical Quran, multi-volume Tafsir, Hadith collections, and daily Azkar) are packaged and indexed locally on the client.
2. **Deterministic Availability:** The application executes identically whether connected to high-speed internet or completely severed in airplane mode.
3. **Hardware Efficiency:** Designed to run smoothly on resource-constrained, low-spec Android devices without memory exhaustion.

---

## ⚙️ System Architecture & Technical Decisions

```
+---------------------------------------------------------------------------------+
|                                 Sadaqah Engine                                  |
+---------------------------------------------------------------------------------+
|  Presentation Layer (React Native / Safe Area / Linear Gradient)               |
|  - Mushaf Screen (604 Page Virtualized Viewer)                                  |
|  - Quran Search Screen (Instant Fuzzy Retrieval)                                |
|  - Hadith & Tafsir Browser | Prayer Times Engine | Digital Subha                |
+---------------------------------------------------------------------------------+
                                      |
                                      v
+---------------------------------------------------------------------------------+
|                           Core Logic & Utilities                                |
|  - Dual-Pass Arabic Text Normaliser (normUthmani & normModern)                  |
|  - Astronomical Solar Calculations (Offline Adhan Trigonometry)                |
|  - Haptic Engine & State Persistence                                            |
+---------------------------------------------------------------------------------+
                                      |
                                      v
+---------------------------------------------------------------------------------+
|                       Embedded Local Storage & Datasets                         |
|  - Quranic Data Structure (604 Pages, 6,236 Ayahs, Surah Metadata)              |
|  - Full Offline Tafsir Index                                                    |
|  - Canonical Hadith Collections & Azkar                                         |
|  - AsyncStorage Client State (Bookmarks, Counter Records, Settings)             |
+---------------------------------------------------------------------------------+
```

### 1. Dual-Pass Arabic Text Normalisation Algorithm
Searching classical Arabic (Uthmanic script) using modern keyboard input presents significant orthographic challenges:
* Quranic typography incorporates complex diacritics (tashkeel), dagger alifs (`\u0670`), tatweel (`\u0640`), and archaic phonetic marks (`[\u064B-\u065F\u06D6-\u06DC\u06DF-\u06E8\u06EA-\u06ED]`).
* Users type queries using modern standard keyboards with unvocalized characters and differing hamza variants (`أ`, `إ`, `آ`, `ٱ`).

To achieve sub-second search across all 6,236 verses without sending search queries over a network or relying on external NLP services, Sadaqah implements a custom dual-pass normalisation pipeline:

```javascript
// 1. Classical Uthmanic Normalisation (diacritic stripping & orthographic standardisation)
const normUthmani = (text) => {
  if (!text) return '';
  return text
    .replace(/[\u064B-\u065F\u06D6-\u06DC\u06DF-\u06E8\u06EA-\u06ED\u0670]/g, '')
    .replace(/[أإآٱ]/g, 'ا')
    .replace(/ة/g, 'ه')
    .replace(/ى/g, 'ي')
    .trim()
    .replace(/\s+/g, ' ');
};

// 2. Modern Morphological Normalisation (resolving archaic dagger-alif combinations)
const normModern = (text) => {
  if (!text) return '';
  return text
    .replace(/\u0670\u0648/g, 'ا') // Converts archaic forms (الصلوة -> الصلاة -> الصلاه)
    .replace(/\u0670/g, 'ا')       // Converts standalone dagger alifs
    .replace(/[\u064B-\u065F\u06D6-\u06DC\u06DF-\u06E8\u06EA-\u06ED]/g, '')
    .replace(/[أإآٱ]/g, 'ا')
    .replace(/ة/g, 'ه')
    .replace(/ى/g, 'ي')
    .trim()
    .replace(/\s+/g, ' ');
};
```
This algorithm reconciles archaic spellings with contemporary queries entirely in memory in under 80 milliseconds.

### 2. Memory & Virtualization Strategy
* Bundling entire religious libraries into client bundles can lead to significant memory overhead.
* The application utilizes `largeHeap: true` within Android's `app.json` configuration, alongside custom `FlatList` windowing and initial rendering batch parameters to prevent heap fragmentation and frame rate drops during continuous scrolling.
* Reading positions and bookmarks are committed atomically to `@react-native-async-storage/async-storage` to ensure zero state loss during sudden device power cuts.

### 3. Local Astronomical Calculations
* Prayer times are calculated dynamically on-device using astronomical trigonometry via the `adhan` mathematical library.
* Times are calculated strictly from device GPS coordinates or cached geographical presets without invoking third-party prayer APIs.

---

## 🛠️ Tech Stack & Dependencies

| Category | Technology / Library | Role |
| :--- | :--- | :--- |
| **Framework** | React Native `0.72.10` / Expo `49.0.0` | Cross-platform core framework |
| **Language** | JavaScript (ES6+) | Application and algorithm logic |
| **Navigation** | `@react-navigation/native-stack` `^6.9.17` | Native navigation transitions |
| **Local Persistence** | `@react-native-async-storage/async-storage` `1.18.2` | Client state, bookmarks, settings |
| **Mathematics** | `adhan` `^4.4.6` | Offline solar calculation engine |
| **Typography** | `@expo-google-fonts/cairo`, `amiri` | High-fidelity Arabic & Quranic typography |
| **Notifications** | `expo-notifications` `~0.20.1` | Local scheduled adhan and azkar alerts |
| **Build & Release** | EAS (Expo Application Services) | Cloud compilation for AAB/APK artifacts |

---

## 📁 Repository Structure

```
Sadaqah-Gaza/
├── assets/                  # High-resolution icons, splash screens, and audio alerts
│   ├── adaptive-icon.png
│   ├── splash.png
│   └── sounds/              # Offline adhan takbeer audio files
├── data/                    # Pre-compiled canonical datasets
│   ├── quran_offline.js     # 604 pages of Uthmanic Quranic text
│   ├── tafsir_offline.js    # Comprehensive offline tafsir records
│   ├── surahs.js            # Surah indexing metadata
│   ├── ahadithCategories.js # Categorised Hadith collections
│   └── azkar.js             # Categorised morning, evening, and daily Azkar
├── screens/                 # Native UI screens
│   ├── HomeScreen.js        # Main dashboard and navigation hub
│   ├── MushafScreen.js      # 604-page Quranic reading experience
│   ├── QuranSearchScreen.js # Dual-pass regex search engine
│   ├── PrayerTimesScreen.js # Astronomical offline calculations
│   ├── SubhaScreen.js       # Digital Tasbih with haptic feedback
│   └── HadithListScreen.js  # Categorised Hadith reader
├── app.json                 # Expo native configuration (Android manifest, permissions)
├── eas.json                 # Expo Application Services build profiles
├── package.json             # Dependencies and lifecycle scripts
└── README.md                # Technical documentation
```

---

## 🚀 Release & Deployment Pipeline

* **Build Automation:** Configured with EAS Build for multi-stage targets (`developmentClient`, `preview` APK, and `production` AAB).
* **Package Identifier:** `com.amirnofal.azkar`
* **Version:** `1.0.1` (VersionCode: `7`)
* **Google Play Console Status:** Production Android App Bundle (AAB) submitted to Google Play Console and actively under review in the Closed Testing track.
* **Direct APK Download:** Standalone test builds are accessible via the [Releases](https://github.com/its-hazzm/Sadaqah-Gaza/releases) tab.

---

## 💻 Local Development Setup

To inspect or run the application locally:

### Prerequisites
* [Node.js](https://nodejs.org/) (v16 or v18 LTS recommended)
* [Expo CLI](https://docs.expo.dev/get-started/installation/) (`npm install -g expo-cli`)
* Android Studio (optional, for emulator testing) or physical Android device with Expo Go / custom dev build

### Installation
```bash
# 1. Clone the repository
git clone https://github.com/its-hazzm/Sadaqah-Gaza.git
cd Sadaqah-Gaza

# 2. Install project dependencies
npm install

# 3. Start Expo development server
npx expo start
```

---

## 🇵🇸 نبذة عن المشروع (بالعربية)

**تطبيق صدقة (Sadaqah App)** هو تطبيق إسلامي شامل صُمم ليكون صدقة جارية، ومهندس بالكامل ليعمل **بدون الحاجة لأي اتصال بالإنترنت (100% Offline)**. تم تطوير التطبيق استجابةً لظروف انقطاع الكهرباء والاتصالات المستمرة في قطاع غزة، لتوفير وصول موثوق وسريع للقرآن الكريم، التفسير، الأحاديث النبوية، الأذكار، ومواقيت الصلاة دون الاعتماد على خوادم أو واجهات برمجية خارجية.

### أبرز المميزات:
* **المصحف الشريف كاملاً (604 صفحات):** بالرسم العثماني المعتمد مع حفظ موضع القراءة تلقائياً.
* **محرك بحث قرآني فوري:** خوارزمية تسوية نصوص عربية ذكية لتجاوز التشكيل والألف الخنجرية والهمزات بدون إنترنت.
* **مواقيت الصلاة:** حساب فلكي دقيق بالمعادلات الرياضية اعتماداً على إحداثيات الجهاز محلياً.
* **الأذكار والأحاديث والسبحة:** سبحة إلكترونية مزودة باهتزاز حركي (Haptics) ومجموعات أذكار وأحاديث مصنفة.

---

## 👤 Author & Contact

**Hazem Nofal**  
*Computer Science & Information Security Undergraduate*  
* 📍 Gaza, Palestine
* 🌐 GitHub: [@its-hazzm](https://github.com/its-hazzm)
* 💼 LinkedIn: [hazem-nofal-](https://www.linkedin.com/in/hazem-nofal-)
* ✉️ Email: [hazeim1368@gmail.com](mailto:hazeim1368@gmail.com)
