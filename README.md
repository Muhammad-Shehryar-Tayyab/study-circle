# StudyCircle - Collaborative Study Platform for Pakistan

StudyCircle is a production-grade educational SaaS platform built for Pakistani students preparing for FSC, BS, CSS, MDCAT, ECAT, and other exams.

## Tech Stack

- **Framework**: Next.js 16.2.4 (App Router)
- **Auth**: Clerk (@clerk/nextjs)
- **Database**: Firebase Cloud Firestore
- **Storage**: Vercel Blob
- **UI**: Tailwind CSS + shadcn/ui
- **Icons**: Lucide React
- **Charts**: Recharts
- **Validation**: Zod + React Hook Form

## Setup Instructions

### 1. Clerk Setup
- Enable **Organizations** in Clerk Dashboard.
- Create a JWT Template named `firebase` with the following claims:
  ```json
  {
    "user_id": "{{user.id}}",
    "email": "{{user.primary_email_address}}",
    "org_id": "{{org.id}}",
    "org_role": "{{org.role}}",
    "platform_role": "{{user.public_metadata.platformRole}}",
    "org_slug": "{{org.slug}}"
  }
  ```
- Set `platformRole` in User Public Metadata (default is "student").

### 2. Firebase Setup
- Create a Firebase project.
- Enable **Firestore** and **Authentication**.
- Generate a Service Account Key (JSON) and add it to `.env.local` as `FIREBASE_SERVICE_ACCOUNT_KEY`.

### 3. Vercel Blob
- Set up a Vercel Blob store and add `BLOB_READ_WRITE_TOKEN` to your environment variables.

### 4. Environment Variables
Copy `.env.example` to `.env.local` and fill in the values.

### 5. Run Locally
```bash
npm install
npm run dev
```

## Deployment (Google Cloud Run)

### 1. Build Docker Image
```bash
docker build -t gcr.io/[PROJECT_ID]/study-circle .
```

### 2. Push to Registry
```bash
docker push gcr.io/[PROJECT_ID]/study-circle
```

### 3. Deploy to Cloud Run
```bash
gcloud run deploy study-circle \
  --image gcr.io/[PROJECT_ID]/study-circle \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=...,CLERK_SECRET_KEY=...
```

## Features
- ✅ Multi-tenant Study Groups (Clerk Orgs)
- ✅ Resource Sharing (Notes, Past Papers)
- ✅ Threaded Discussions
- ✅ Virtual Meeting Scheduler
- ✅ Gamification (Points & Badges)
- ✅ Task/Assignment Management
- ✅ Advanced Analytics Dashboard
- ✅ Platform Admin Panel
