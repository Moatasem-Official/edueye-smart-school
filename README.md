# EduEye — Smart School IoT & Management Flutter App (2026 B.Sc. Graduation Project)

[![Mansoura University](https://img.shields.io/badge/Mansoura%20University-2026%20B.Sc.%20Graduation%20Project-1E3A8A?style=for-the-badge)](#project-overview)
[![Flutter](https://img.shields.io/badge/Flutter-30%2B%20Feature%20Modules-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Architecture](https://img.shields.io/badge/Architecture-Multi--Role%20Clean%20%2B%20BLoC-0F766E?style=for-the-badge)](#architecture-breakdown)

> **Public Graduation Project Showcase:** Complete codebase remains private. This showcase presents the mobile system architecture, 30+ feature modules, and IoT/AI capabilities built for **EduEye** (Mansoura University — Faculty of Engineering, B.Sc. in Electronics & Communications Engineering, Class of 2026).

---

## Project Overview

**EduEye** is a smart school IoT and academic management Flutter platform connecting **parents**, **teachers**, and **school gate/bus hardware** in real time.

- **University:** Mansoura University — Faculty of Engineering (2026)
- **Mobile Release Baseline:** `v1.2.4+6` (`com.education.edu_eye`)
- **Scale:** **30+ Clean Architecture feature modules** split across `modules/general`, `modules/parent`, and `modules/teacher`.

<div align="center">
  <img src="./assets/chatbot.gif" alt="EduEye AI Voice Assistant Mascot" width="140" />
</div>

---

## Architecture Breakdown

EduEye uses a **three-module Clean Architecture** layout (`data/`, `domain/`, `presentation/` per feature) backed by shared `core/` infrastructure (`DI`, `error`, `network`, `routing`, `shared_cubits`, `theme`, `locale`), background scheduling (`workmanager`), and real-time notifications.

<div align="center">
  <img src="./assets/architecture-tree.jpg" alt="EduEye Feature-First Clean Architecture Tree" width="760" />
</div>

### Module Inventory

| Role Module | Implemented Feature Modules |
| :--- | :--- |
| **`modules/general`** | `splash`, `on_boarding`, `login`, `forget_password` |
| **`modules/parent`** | `home`, `child_selection`, `attendance`, `grades`, `exams_schedule`, `schedule_of_day`, `academic_year_details`, `reports`, `events`, `holidays`, `location`, `notifications`, `payments`, `chat_bot`, `settings` |
| **`modules/teacher`** | `home`, `classes`, `teacher_classes_info`, `teacher_students_list`, `teacher_schedule`, `teacher_overview`, `teacher_info`, `grades`, `reports`, `settings` |

---

## Key Engineering Features

- **NFC Gate Check-In & Absence Alerts:** Real-time push notifications (`firebase_messaging` + `flutter_local_notifications`) and `workmanager` background sync notify parents the moment a student scans at the school gate or misses a class.
- **Bilingual AI Voice & Chat Assistant:** Combines `speech_to_text`, `flutter_tts`, `record`, and `audioplayers` so parents can ask natural voice questions about schedules, grades, and attendance.
- **Live School Bus / Student Location Tracking:** Integrates `google_maps_flutter`, `geolocator`, `geocoding`, and `location` for real-time route visibility.
- **Tuition & Fee Checkout (`flutter_stripe`):** Built-in Stripe payment flow with PDF report/receipt viewing (`syncfusion_flutter_pdfviewer`, `pdf`).
- **Biometric Security & Offline Resilience:** `local_auth` biometric lock, `flutter_secure_storage` token protection, `hive` local persistence, and `shorebird` OTA support.

---

## Tech Stack

| Domain | Packages Used |
| :--- | :--- |
| **Architecture & State** | `flutter_bloc`, `get_it`, `dartz`, `freezed`, `equatable` |
| **Networking & Real-Time** | `dio`, `retrofit`, `web_socket_channel`, `pretty_dio_logger`, `internet_connection_checker_plus` |
| **AI Voice & Media** | `speech_to_text`, `flutter_tts`, `record`, `audioplayers`, `just_audio`, `lottie` |
| **Maps & IoT Alerts** | `google_maps_flutter`, `location`, `geolocator`, `firebase_messaging`, `workmanager` |
| **Payments, Auth & UI** | `flutter_stripe`, `local_auth`, `flutter_secure_storage`, `hive`, `fl_chart`, `table_calendar`, `easy_localization` |
| **Testing** | `flutter_test`, `bloc_test`, `mocktail` |

---

## Author

**Moatasem Nagy** — Mobile Software Engineer (B.Sc. Electronics & Communications Engineering, Mansoura University 2026)  
[GitHub](https://github.com/Moatasem-Official) · [LinkedIn](https://www.linkedin.com/in/eng-moatasem-nagy/) · `moatasemnagy3@gmail.com`
