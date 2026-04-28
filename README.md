# NGO Connect

**Smart Resource Allocation & Volunteer Coordination Portal** for NGOs and Social Impact Organizations.

Built for **Google Solution Challenge 2026**.

---

## 📋 Project Description

NGO Connect is a web platform that connects NGOs with volunteers and enables secure, efficient resource allocation and partnership requests. 

It allows NGOs to register their profiles, volunteers to showcase their skills and availability, and facilitates structured data access/partnership requests with proper approval workflows — all secured by Firebase Security Rules.

### Key Features
- **NGO Profile Management** – Register and manage NGO details (tier, required skills, location, etc.)
- **Volunteer Profile Management** – Skills, availability, experience, and interests
- **Smart Matching & AI Recommendations** – Powered by **Google Gemini AI**
- **Partnership/Data Requests** – Submit, review, approve, or reject requests
- **Secure Authentication** – Firebase Auth with email verification
- **Role-based Access Control** – Strict Firestore Security Rules
- **Modern UI** – Built with React 19, Tailwind CSS, and smooth animations

---

## 🛠️ Tech Stack

- **Frontend**: React 19, Vite, TypeScript, Tailwind CSS, Lucide React, Motion
- **Backend/Database**: Firebase (Authentication + Firestore)
- **AI Integration**: Google Gemini API (`@google/genai`)
- **Styling**: Tailwind CSS v4
- **Deployment**: **Vercel**
- **Linting**: ESLint with Firebase Security Rules plugin

---

## 📁 Project Structure Highlights

- `/ngos/{ngoId}` – NGO profiles
- `/volunteers/{volunteerId}` – Volunteer profiles
- `/requests/{requestId}` – Partnership and data access requests
- Firebase Security Rules with ownership validation and input sanitization
- Entity schemas defined in `firebase-blueprint.json`

---

## 🚀 Getting Started

## Open the Website Url for Demo
