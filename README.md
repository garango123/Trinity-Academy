# Trinity Academy 
An independent learning platform for Computer Science, Business Administration and Health Science.

## Current platform features
- Free course catalogue with Beginner, Intermediate and Advanced levels.
- Student and instructor/contributor account sign-up and sign-in through Supabase Auth.
- Student dashboard with enrolments, course completion and assessment counts.
- Course enrolment and lesson progress saved to Supabase.
- Interactive practice response area (a learner can submit and save a solution; it is not yet a secure browser code-execution sandbox).
- Multiple-choice quizzes and assessment attempts, with a 70% pass threshold.
- Downloadable learning-note links (PDF/documents should be hosted in Supabase Storage or another service you control).
- Certificate print layout for courses recorded as completed.
- Instructor/contributor course-submission area.
- CEO/Admin dashboard for course approval, role assignment, quiz and notes publishing, and platform metrics.
- Original starter lessons remain available in the main academy.
- Each of the 12 starter topics now has a topic-specific instructor-video discovery link that opens YouTube results for instructor explanations and demonstrations.
- Each starter topic includes a practical question bank, randomized quiz attempts, instant scoring and explanations, and unlimited retries. Quiz history is saved locally on the learner's device.

## Required setup — Supabase
The website is a static GitHub Pages site. Accounts, synced progress, course publishing, quizzes, notes and admin functions require a Supabase project dedicated to Trinity Academy.

1. Create a Supabase project.
2. Open **SQL Editor** and run the complete contents of `supabase/schema.sql`.
3. In **Authentication → Users**, create/register your own account. Confirm the email if confirmation is enabled.
4. Copy your Auth user UUID.
5. In SQL Editor, promote your account to the platform administrator (this updates `profiles.role`; do not add yourself to the legacy `admin_users` table):
   ```sql
   update public.profiles
   set role = 'admin'
   where id = 'YOUR-SUPABASE-AUTH-USER-UUID';
   ```
6. Open `index.html` in GitHub and replace:
   - `YOUR_SUPABASE_PROJECT_URL` with the Project URL.
   - `YOUR_SUPABASE_ANON_KEY` with the public anon/publishable key.
   Never place the service-role/secret key in browser code.
7. Commit the change and open the deployed site. Sign in through **Learning Portal**.

## Adding courses and learning content
- Admins and approved instructors can submit or publish course material according to the database policies.
- Admin approves courses in the CEO/Admin dashboard.
- Notes should be uploaded to a storage bucket with suitable read permissions; paste the resulting file URL in the notes publisher.
- Promote instructor/contributor accounts using their Auth UUID in the CEO/Admin dashboard.
- Course lesson records can be added from Supabase Table Editor in `course_lessons`; set `published = true` and choose a course ID and position.

## Important limitations / next development phase
This is an initial platform foundation, not yet a production-grade clone of W3Schools or GeeksforGeeks. The practice area saves learner responses but does not execute arbitrary code. Quiz answer keys are currently readable by the browser, so do not use it for high-stakes examinations until server-side grading and exam controls are implemented. Certificate printing is a printable certificate view, not a cryptographically verified credential. Add more course lessons, expand the question banks, and publish/curate direct instructor video URLs before public launch. The starter quiz lab currently contains three practical questions per built-in topic and randomizes each attempt; unlimited attempts do not mean an infinite question bank. Topic video buttons open YouTube search results rather than embedding a preselected video, so learners can choose an appropriate instructor video. Test all account roles and policies with separate student, instructor and admin accounts.

External resources are optional further reading. Trinity Academy does not copy copyrighted books or bypass paid access controls.


## Troubleshooting the Supabase SQL setup
- Confirm you are using the separate Supabase project created for Trinity Academy.
- Copy the complete, latest `supabase/schema.sql` file from the repository (not a partial selection).
- Paste it into a fresh SQL Editor query and run the complete script.
- If Supabase reports an error, copy the complete error text and line number. Do not keep rerunning an older copied query.
- The script creates the legacy `lessons` and `admin_users` tables if they are absent, and it only resets policies on Trinity Academy tables.
