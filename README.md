<div align="center">

# ✨ EduPdfs

**EduPdfs — A clean, native Android application.**

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

[Overview](#-overview) • [Details](#-app-specifications) • [Tech Stack](#-tech-stack) • [Structure](#-project-structure) • [Build](#-getting-started) • [Security](#-security--configuration)

</div>

---

## 📖 Overview

> EduPdfs — A clean, native Android application.

## 📋 App Specifications

| Property | Value |
| :--- | :--- |
| **Build System** | `Gradle (Groovy DSL)` |

## 🧰 Tech Stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)

- **Java** — Primary application language

## 🗂️ Project Structure

```text
EduPdfs/
├── books/
├── chapter_quizzes/
├── computer/
├── current/
├── ENGLISH/
├── general_science/
├── MATHS/
├── pyq_tests/
├── quiz/
├── railway/
├── REASONING/
├── SSC/
└── Static/
```

## 🚀 Getting Started

### Prerequisites
- **Android Studio** (latest) or **AndroidIDE**
- JDK 17+ and Android SDK configured

### Setup & Build

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd EduPdfs
   ```
2. **Open** the project in Android Studio or AndroidIDE and sync Gradle.
3. **Configure signing** (optional, for release builds) in `local.properties`:
   ```properties
   KEY_ALIAS=your_alias
   KEY_PASSWORD=your_key_password
   STORE_PASSWORD=your_store_password
   STORE_FILE=/path/to/your_keystore.jks
   ```
4. **Build debug APK**
   ```bash
   ./gradlew assembleDebug
   ```

## 🔐 Security & Configuration

> [!IMPORTANT]
> Keystores (`*.jks`, `*.keystore`, `*.p12`, `*.pfx`), private keys (`*.pem`, `*.key`, `*.p8`), `.env` files, and service credentials are excluded via `.gitignore` and never committed to the repository.

<details>
<summary><b>⚡ Quick Commands Cheatsheet</b></summary>

```bash
./gradlew clean            # Clean build outputs
./gradlew assembleDebug    # Build debug APK
./gradlew assembleRelease  # Build release APK
./gradlew test             # Run unit tests
```

</details>

---

<div align="center">
<sub>Built with care &bull; Published with <b>CodXFuse</b></sub>
</div>
