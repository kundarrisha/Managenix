# 🎓 Managenix — Next-Gen Student Management System

<div align="center">

![Java](https://img.shields.io/badge/Java-100%25-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-Studio-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Firestore%20%26%20Auth-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![ML Kit](https://img.shields.io/badge/ML%20Kit-AI%20Powered-4285F4?style=for-the-badge&logo=google&logoColor=white)

*Transforming educational administration — one institution at a time.*

</div>

---

## 📌 Overview

**Managenix** is a cloud-integrated, AI-ready Android application built to modernize student management in educational institutions. From automating fee tracking and managing student records to AI-powered placement analytics and an intelligent chatbot — Managenix handles the logistics so educators can focus on what truly matters: **teaching**.

Designed for schools, colleges, and universities of all sizes, Managenix brings speed, security, and smart automation to every corner of campus administration.

---

## ✨ Features

- 👤 **Intelligent Student Profiles** — Centralized records covering academics, attendance, and personal data, all in one place.
- 💳 **Automated Fee Management** — Secure payment tracking, invoice generation, and real-time due-date notifications.
- 📈 **Smart Placement Tracking** — AI-powered analytics on job opportunities, applications, and placement success rates.
- 🔐 **Advanced Security** — Role-based authentication, AES-encrypted databases, and multi-factor login via Firebase Auth.
- 🤖 **AI-Powered Chatbot** — Instant support for students with NLP-driven query resolution.
- ☁️ **Cloud-Backed Storage** — Real-time data sync across all devices via Firebase Realtime Database & Firestore.
- 🌙 **Dark Mode Support** — Material UI with full dark mode compatibility for a modern, accessible experience.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Java (Android Studio, Kotlin-ready) |
| **Frontend** | XML with Material UI, Dark Mode |
| **Database** | Firebase Realtime Database & Firestore |
| **Authentication** | Firebase Authentication (OAuth, MFA) |
| **Backend** | REST API Integration |
| **AI & Automation** | Google ML Kit (Predictive Analytics), NLP (Chatbot) |

---

## 👥 User Roles

### 🎯 Students
- Register/login and manage personal profiles
- Track attendance and academic records
- View fee invoices, pay dues, and get payment alerts
- Explore AI-driven placement and job recommendations

### 🧑‍🏫 Faculty
- Monitor student performance through detailed analytics
- Approve and moderate student records
- Communicate with students via the integrated chatbot

### 🔑 Admins
- Manage role-based access control across the platform
- Generate AI-enhanced reports for academics and finances
- Perform system-wide updates via cloud-based administration

---

## 🚀 Getting Started

### Prerequisites

- Android Studio (Hedgehog or later recommended)
- Java 11+
- A Firebase project with Authentication & Firestore enabled

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/kundarrisha/Managenix.git
cd Managenix
```

2. **Open in Android Studio**

   Import the project and let Gradle sync all dependencies.

3. **Configure Firebase**

   - Create a Firebase project at [console.firebase.google.com](https://console.firebase.google.com)
   - Enable **Authentication** (Email/Password + OAuth) and **Firestore**
   - Download your `google-services.json` and place it in the `app/` directory

4. **Run the Application**

   Launch on an Android emulator or connect a physical device and hit **Run ▶️**

---

## 📂 Project Structure

```
Managenix-main/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/         # Java source files (Activities, Fragments, Adapters)
│   │   │   ├── res/          # XML layouts, drawables, and resources
│   │   │   └── AndroidManifest.xml
│   └── google-services.json  # Firebase config (add manually)
├── gradle/
└── build.gradle
```

---

## 🔮 Roadmap

- [ ] 🤖 **AI Academic Assistant** — Personalized study and course recommendations
- [ ] 📅 **Automated Scheduling** — Smart timetables and event management
- [ ] 📴 **Offline Mode** — Full functionality in low or no-network conditions
- [ ] 🔔 **Push Notifications** — Smart alerts for deadlines, events, and placement updates
- [ ] 🌐 **Web Dashboard** — Browser-based admin panel for cross-platform management

---

## 🤝 Contributing

Contributions are welcome! Here's how to get involved:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 👤 Author

**Kundarrisha**
- GitHub: [@kundarrisha](https://github.com/kundarrisha)

---

<div align="center">

⭐ If Managenix helped you, consider giving it a star — it means a lot!

</div>
