# KHIZAR GROUP OF EDUCATION — Official Portal

A Next.js + Supabase academic portal starter for the 12 selected degree programmes. Includes student registration/login, admin-only uploads and publishing, private file storage, programme filters, previews/downloads, and a responsive dashboard.

**Founder:** Muhammad Khizar

## Included programmes
1. BS Chemistry
2. BS Nursing
3. BS Mathematics
4. BS Physics
5. BS Social Sciences
6. Pharm-D (Pharmacy)
7. BS Environmental Sciences
8. BS Psychology
9. MS Chemistry
10. MS Physics
11. MS Allied Health Sciences
12. MS Social Sciences

## 1. Create the Supabase project
Create a separate Supabase project for this portal. Do not reuse the KhizChat project.

## 2. Create database and storage
1. Open the new Supabase project.
2. Go to **SQL Editor → New query**.
3. Copy all of `supabase/schema.sql` into the editor and click **Run**.
4. This creates programmes, profiles, materials, access policies, and the private `learning-materials` storage bucket.

## 3. Configure environment
In Supabase open **Project Settings → API** (or Connect, depending on dashboard layout). Copy the Project URL and the publishable/anon public key.

Create `.env.local` in the project root using `.env.example`:
```env
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_PUBLIC_ANON_KEY
```
Only use the public anon/publishable key in this frontend. **Never put the service-role key in browser code or share it.**

## 4. Install and run locally
Requires Node.js 20 or later.
```bash
npm install
npm run dev
```
Open http://localhost:3000

## 5. Create the first admin
1. Register your own account through the portal.
2. In Supabase open **SQL Editor** and run this, replacing the email:
```sql
update public.profiles
set role = 'admin'
where id = (select id from auth.users where email = 'YOUR_EMAIL');
```
3. Sign out and sign in again. The admin navigation will appear.

The admin can upload material. Uploads are saved as **drafts**. Open **Manage materials** and publish each item when ready. Students only see published material assigned to their programme (or resources assigned to all programmes).

## 6. Deploy to Vercel
1. Create a GitHub repository and upload the extracted project files.
2. In Vercel choose **Add New → Project** and import that repository.
3. Add the two environment variables from `.env.local` under Vercel Project Settings → Environment Variables.
4. Deploy.
5. In Supabase Authentication → URL Configuration, set the Site URL to your Vercel domain and add the Vercel domain to Redirect URLs.

## Security notes
- User accounts default to the `student` role. Admin role is granted manually in Supabase SQL.
- RLS policies protect programme, profile, materials and private storage access.
- The Supabase service-role secret is not used in this client app.
- The file upload size limit is 50 MB. MIME types are restricted in the storage bucket.
- DOC/DOCX and other office files can be downloaded; browser preview is provided for PDF, images and video. A compatible office app is required to open Word documents.

## Current scope
The project provides the portal foundation and working content workflow. Attendance, GPA/CGPA, quizzes/mock tests, assignments grading, certificates, forums and analytics are not yet implemented in this first build.
