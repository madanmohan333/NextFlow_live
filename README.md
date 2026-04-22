# NextFlow_live

# 🚀 Next.js Full Stack Web App

A full-stack web application built with **Next.js**, integrating authentication, database, file uploads, and AI features.

---

## 🌐 Live Demo

👉 **Live Website:** [https://your-app.vercel.app](https://next-flow-ten-tau.vercel.app/)
👉 **GitHub Repo:** https://github.com/madanmohan333/NextFlow

---

## 🛠️ Tech Stack

* **Frontend & Backend:** Next.js
* **Authentication:** Clerk
* **Database:** PostgreSQL (Neon)
* **ORM:** Prisma
* **Background Jobs:** Trigger.dev
* **File Uploads:** Transloadit
* **AI Integration:** Google AI

---

## ⚙️ Features

* 🔐 User authentication (Sign up / Login)
* 📊 Dashboard functionality
* ☁️ File upload system
* 🤖 AI-powered features
* ⚡ Background job processing

---

## 📁 Project Structure

```
.
├── app/            # Next.js app directory
├── components/     # Reusable UI components
├── lib/            # Utility functions
├── prisma/         # Database schema
├── public/         # Static assets
└── pages/api/      # API routes
```

---

## 🔑 Environment Variables

Create a `.env.local` file and add:

```env

# Clerk Auth

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

# Database

DATABASE_URL=

# Trigger.dev

TRIGGER_SECRET_KEY=
TRIGGER_PROJECT_REF=

# Google AI

GOOGLE_AI_API_KEY=

# Transloadit

TRANSLOADIT_KEY=
TRANSLOADIT_SECRET=
NEXT_PUBLIC_TRANSLOADIT_KEY=
```

---

## 🧑‍💻 Run Locally

```bash
git clone https://github.com/your-username/your-repo
cd your-repo
npm install
npm run dev
```

---

## 🚀 Deployment

This project is deployed on **Vercel**.

Steps:

1. Push code to GitHub
2. Import project in Vercel
3. Add environment variables
4. Click Deploy

---

## 📌 Notes

* Do not commit `.env.local`
* Rotate API keys if exposed
* Ensure database is connected before deployment

---

## 🤝 Contributing

Feel free to fork and improve the project!

---

## 📄 License

This project is licensed under the MIT License.

---

## 🙌 Acknowledgements

* Next.js
* Vercel
* Clerk
* Neon
* Trigger.dev
* Transloadit
