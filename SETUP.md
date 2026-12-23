# LYALLPUR GYM — online admin website

This is a deployable React + Supabase starter application. It is not connected to a database until you complete the setup below. After setup, member, attendance and payment records are stored in your Supabase project.

## 1) Create your private database
1. Open https://supabase.com and create a project.
2. Choose a strong database password and keep it private.
3. In the project, open **SQL Editor → New query**.
4. Paste and run the complete `supabase/schema.sql` file from this package.

## 2) Create the admin login
1. In Supabase, open **Authentication → Users → Add user**.
2. Create your admin email and a strong password.
3. Do not enable public sign-ups. Only create accounts yourself.
4. In Authentication settings, turn off public signups if enabled.

The website has no public registration page. Only accounts you create in Supabase can sign in.

## 3) Connect the website
1. In Supabase, open **Project Settings → API** (or **Data API**).
2. Copy the Project URL and the publishable/anon key. Never use a `service_role` or secret key in the browser.
3. Copy `.env.example` to a new file named `.env` in the project root.
4. Fill in `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.

## 4) Run locally (optional)
Install Node.js 20 or newer. In this folder run:
```bash
npm install
npm run dev
```
Open the local address printed by Vite.

## 5) Publish online with Vercel
1. Create a private GitHub repository and upload the project files (do not upload `.env`).
2. Sign in at https://vercel.com and import that repository.
3. Framework preset: Vite. Build command: `npm run build`. Output directory: `dist`.
4. Add environment variables `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in Vercel Project Settings.
5. Deploy. Vercel gives you a website URL.
6. In Supabase Authentication → URL Configuration, add your Vercel URL as the Site URL and Redirect URL.

## Included
- Admin email/password login (Supabase Auth)
- Dashboard and member directory/search
- Member registration and profile photo upload
- Membership plans, fee, start and expiry dates
- Manual attendance by date
- Payment entry and payment history
- Monthly payment total

## Important production notes
- This starter uses Supabase authenticated-user access as the admin gate. Only create accounts for trusted gym admins. For a single-admin gym, create just one account.
- Configure Supabase database backups and keep recovery codes/passwords secure.
- Photo bucket is public for image display; only authenticated users can upload/change/delete. Do not upload sensitive documents.
- The current UI does not yet create PDF receipts, automated WhatsApp/SMS reminders, recurring invoices, or fingerprint-device integration.
- This package does not contain your real gym/member records. Add them after deployment.
- Never share your Supabase database password or service-role key with anyone, including in chat.
