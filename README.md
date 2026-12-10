<div align="center">

# 🩺 We Care: Personal Health Record

**One place for a patient's entire medical history: records, lab results, medications, biometrics, and online doctor consultations.**

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)
![Platforms](https://img.shields.io/badge/Android%20%7C%20iOS-3DDC84?style=flat)
![Bloc](https://img.shields.io/badge/Bloc%20%2F%20Cubit-5C6BC0?style=flat)
![Languages](https://img.shields.io/badge/Arabic%20(RTL)%20%7C%20English-informational?style=flat)
![Modules](https://img.shields.io/badge/38%20medical%20modules-E91E63?style=flat)

</div>

> This repository is a **visual showcase only**. We Care is a private, commercial product, so the source code is not public.

---

## 📱 About the app

Patient data is usually scattered across hospitals, clinics and paper records. That leads to medical errors (unknown allergies, drug interactions), incomplete histories in front of doctors, and lost records.

**We Care works as a digital health passport.** Patients, and family members caring for them, keep every part of their medical life in one secure app, and can share it with a doctor in a consultation.

| Who | What they get |
|---|---|
| **Patients** | A complete, organized medical file they control |
| **Chronic patients** | Medication reminders, biometric tracking and trend charts |
| **Caregivers** | Delegated access to manage a family member's records |
| **Doctors** | The patient's full file during an online consultation |

---

## ✨ Screens

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/WhatsApp%20Image%202026-01-11%20at%2010.48.44%20PM.jpeg" width="230" /><br /><b>Create account</b></td>
    <td align="center"><img src="assets/screenshots/WhatsApp%20Image%202026-01-11%20at%2010.49.11%20PM.jpeg" width="230" /><br /><b>Login</b></td>
    <td align="center"><img src="assets/screenshots/WhatsApp%20Image%202026-01-11%20at%2010.50.20%20PM.jpeg" width="230" /><br /><b>Health dashboard</b></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/WhatsApp%20Image%202026-01-11%20at%2010.50.20%20PM%20(1).jpeg" width="230" /><br /><b>Medical modules</b></td>
    <td align="center"><img src="assets/screenshots/WhatsApp%20Image%202026-01-11%20at%2010.54.16%20PM.jpeg" width="230" /><br /><b>Lab test results</b></td>
    <td align="center"><img src="assets/screenshots/WhatsApp%20Image%202026-01-11%20at%2010.52.52%20PM.jpeg" width="230" /><br /><b>Result details & trend</b></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/WhatsApp%20Image%202026-01-11%20at%2010.54.42%20PM.jpeg" width="230" /><br /><b>Interactive dental chart</b></td>
    <td align="center"><img src="assets/screenshots/WhatsApp%20Image%202026-01-11%20at%2010.59.04%20PM.jpeg" width="230" /><br /><b>Biometrics tracking</b></td>
    <td align="center"><img src="assets/screenshots/WhatsApp%20Image%202026-01-11%20at%2010.49.30%20PM.jpeg" width="230" /><br /><b>Support chat</b></td>
  </tr>
</table>

---

## 🧩 Key features

**🗂️ Complete medical record (38 modules)**
- Medical history: surgeries, chronic diseases, illnesses, genetic diseases, risky behaviors
- Diagnostics: lab tests, X-rays, eye exams, interactive dental chart
- Allergies, vaccines, essential info and emergency complaints
- Downloadable medical report as a PDF

**💊 Medications**
- Prescriptions and medicine history
- Medication compatibility checks between stored medicines
- Medicine alarms and local reminders
- Supplements and nutrition tracking

**📈 Monitoring**
- Biometrics (blood sugar, pressure and more) with trend charts
- Lab results compared against normal ranges, with out-of-range warnings
- Physical activity and quality-of-life tracking

**👨‍⚕️ Online doctor**
- Book consultations, scheduled bookings and waiting list
- Video consultations, with the patient's medical file open during the call
- Real-time doctor-patient chat
- Close family members can join a consultation

**👪 Care access**
- Delegate access to family members to view or manage a patient's records
- Fine-grained permissions per medical module

**⚙️ Platform**
- Arabic-first with full RTL, plus English
- OCR for reports and speech-to-text input
- Push notifications with Firebase Cloud Messaging

---

## 🛠️ Tech stack

| Area | Tools |
|---|---|
| Framework | Flutter, Dart |
| State management | Bloc / Cubit |
| Dependency injection | get_it |
| Networking | Dio + Retrofit, json_serializable, freezed |
| Real-time | SignalR |
| Local storage | Hive, Shared Preferences, Flutter Secure Storage |
| Charts & UI | fl_chart, flutter_screenutil, skeletonizer, lottie |
| Device & AI | Google ML Kit text recognition (OCR), speech_to_text, camera |
| Notifications | Firebase Cloud Messaging, flutter_local_notifications, alarm |
| Documents | pdf (medical report export) |
| Build | Development & production flavors |

**Architecture:** feature-first modules, each with its own Cubits, repositories and Retrofit services:
`View` → `Cubit` → `Repository` → `Retrofit service` → `REST API`

---

## 🔒 Security

- Auth tokens kept in the iOS Keychain / Android Keystore via Flutter Secure Storage
- Per-module permission checks for delegated care access
- Configuration kept out of source with environment files

---

## 👨‍💻 My role

Flutter developer on We Care: building the patient app's medical modules, online doctor consultations, real-time chat, care access and Arabic RTL UI.

**Kareem Abdeen**, Flutter Developer
[GitHub](https://github.com/kareemabdeen) · [LinkedIn](https://www.linkedin.com/in/kareem-abdeen-06a4bb203/)

<sub>© We Care. All rights reserved. Screenshots are shared with the company's permission.</sub>
