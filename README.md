# 🏥 Hospital Management System

A full-stack Hospital Management System developed using **React.js, Node.js, Express.js, Firebase, and Google Gemini API**. The platform provides an integrated healthcare management solution with separate access for patients, doctors, administrators, and pharmacists.

## 🚀 Features

- **Patient Management:** Manage patient information and healthcare activities.
- **Doctor Management:** Support doctor-related operations and patient care.
- **Admin Dashboard:** Manage users and oversee hospital operations.
- **Pharmacist Management:** Support pharmacy-related activities.
- **Role-Based Access Control:** Separate access according to user roles.
- **Authentication:** Secure user authentication using Firebase Authentication.
- **REST APIs:** Backend APIs developed using Node.js and Express.js.
- **Database Integration:** Cloud Firestore for storing and managing application data.
- **File Storage:** Firebase Storage integration.
- **AI Healthcare Assistant:** Google Gemini API integration for AI-powered healthcare assistance.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js |
| Backend | Node.js, Express.js |
| Database | Firebase Cloud Firestore |
| Authentication | Firebase Authentication |
| Storage | Firebase Storage |
| AI Integration | Google Gemini API |
| API Architecture | REST APIs |
| Hosting | Firebase Hosting |

## 📂 Project Structure

```text
Hospital-Management-System/
├── public/
├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   ├── assets/
│   └── ...
├── package.json
└── README.md
```

*The structure above is illustrative; actual folders may differ.*

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Samratroy2/Doctor-Patient-Pharmacist.git
```

### 2. Navigate to the Project Directory

```bash
cd Doctor-Patient-Pharmacist
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file and add your required Firebase and Gemini API configuration.

```env
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
VITE_FIREBASE_PROJECT_ID=your_firebase_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
VITE_GEMINI_API_KEY=your_gemini_api_key
```

Use the environment variable names expected by your actual application. Never commit real API keys or credentials to GitHub.

### 5. Start the Development Server

```bash
npm run dev
```

The application will be available at the local URL displayed in your terminal.

## 👥 User Roles

| Role | Description |
|---|---|
| Patient | Access patient-related services |
| Doctor | Access doctor-related functionality |
| Administrator | Manage and oversee the platform |
| Pharmacist | Access pharmacy-related functionality |

## 🔐 Security

- Firebase Authentication for user authentication.
- Role-based access control.
- Firestore security rules for database access.
- Secure handling of API credentials through environment variables.

## 👨‍💻 Developer

**Samrat Roy**

CSE Undergraduate | Full-Stack Developer

- GitHub: [@Doctor Patient Pharmacist](https://github.com/Samratroy2/Doctor-Patient-Pharmacist)

## 📄 License

All rights reserved.

This project is developed by Samrat Roy. Unauthorized copying, modification, redistribution, or commercial use of this project's source code without prior written permission is prohibited. Third-party libraries and dependencies remain subject to their respective licenses.

---

⭐ If you find this project interesting, consider starring the repository.

**Developed with ❤️ by Samrat Roy**
