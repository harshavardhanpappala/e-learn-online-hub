# e-learn-online-hub
E-Learn Online Hub is a modern developer-focused learning platform, built with Next.js, Supabase, and secure RLS. It features authentication, course enrollment, module-based progression, randomized assessments, project submissions, certificate approval, and public certificate verification.
E-Learn Online Hub — Frontend UI Implementation
Stack
*Next.js (App Router)
*TypeScript
*Tailwind CSS
*Lucide React for icons
*Reusable component-based structure
*Dummy data included for all pages

Project Structure

e-learn-online-hub/
├─ app/
│  ├─ globals.css
│  ├─ layout.tsx
│  ├─ page.tsx                         # Landing page
│  ├─ (auth)/
│  │  ├─ login/page.tsx
│  │  └─ signup/page.tsx
│  ├─ dashboard/
│  │  ├─ layout.tsx
│  │  ├─ page.tsx                      # Student dashboard
│  │  ├─ courses/page.tsx              # My courses
│  │  ├─ courses/[courseId]/page.tsx   # Course detail
│  │  ├─ modules/[moduleId]/page.tsx   # Module detail
│  │  ├─ assignments/[assignmentId]/page.tsx
│  │  ├─ projects/[projectId]/page.tsx
│  │  └─ certificates/page.tsx
│  ├─ verify/
│  │  └─ [certificateCode]/page.tsx    # Public certificate verification
│  └─ admin/
│     ├─ layout.tsx
│     ├─ page.tsx                      # Admin dashboard
│     ├─ users/page.tsx
│     ├─ courses/page.tsx
│     ├─ questions/page.tsx
│     ├─ reviews/page.tsx
│     └─ certificates/page.tsx
│
├─ components/
│  ├─ ui/
│  │  ├─ badge.tsx
│  │  ├─ button.tsx
│  │  ├─ card.tsx
│  │  ├─ input.tsx
│  │  ├─ textarea.tsx
│  │  ├─ progress.tsx
│  │  ├─ table.tsx
│  │  ├─ stat-card.tsx
│  │  ├─ section-title.tsx
│  │  ├─ tabs.tsx
│  │  └─ empty-state.tsx
│  ├─ layout/
│  │  ├─ brand-logo.tsx
│  │  ├─ app-sidebar.tsx
│  │  ├─ admin-sidebar.tsx
│  │  ├─ topbar.tsx
│  │  └─ page-shell.tsx
│  ├─ course/
│  │  ├─ course-card.tsx
│  │  ├─ module-card.tsx
│  │  └─ lesson-checklist.tsx
│  ├─ assignment/
│  │  ├─ question-card.tsx
│  │  └─ question-navigator.tsx
│  └─ admin/
│     ├─ review-card.tsx
│     └─ users-table.tsx
│
├─ lib/
│  ├─ utils.ts
│  └─ constants.ts
│
├─ data/
│  ├─ student.ts
│  ├─ admin.ts
│  └─ public.ts
│
├─ types/
│  └─ index.ts
│
├─ tailwind.config.ts
├─ postcss.config.js
├─ package.json
└─ tsconfig.json
