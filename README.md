# Trinity Academy
An independent free learning portal for Computer Science, Business Administration and Health Science.

## Included
- Responsive learning portal and three department pathways.
- Twelve original starter lessons with explanations and examples.
- Search, bookmarks and device-local learning progress.
- Optional further-reading links to reputable open learning resources.
- Supabase-backed administrator login and lesson publishing/deletion.
- Database Row Level Security: public read access; writes restricted to manually approved admin accounts.

## Publish with GitHub Pages
In repository Settings → Pages, choose Deploy from a branch, select main and /root. The expected site URL is https://garango123.github.io/Trinity-Academy-/.

## Configure the Admin dashboard
1. Create a Supabase project.
2. Run supabase/schema.sql in Supabase SQL Editor.
3. In Supabase Authentication → Users, create your own email/password account.
4. Copy your user UUID and run this SQL, replacing the example UUID:
   insert into public.admin_users (user_id) values ('YOUR-AUTH-USER-UUID');
5. In index.html replace YOUR_SUPABASE_PROJECT_URL and YOUR_SUPABASE_ANON_KEY with the Project URL and public anon/publishable key from Supabase.
6. Commit the changes and use the Admin button to sign in and publish/delete lessons.

IMPORTANT: Never place a Supabase service-role or secret key in frontend code. Only use the public anon/publishable key with Row Level Security enabled.

## Limitations and content policy
- Starter lessons are built into the website and do not require learner accounts or external services.
- Bookmarks and progress currently remain in the learner's browser/device; they do not sync between devices.
- The Admin dashboard is not operational until Supabase is configured as above.
- External sites may change availability or impose sign-in restrictions. Trinity cannot bypass those controls. Create original learning content and use openly licensed or public educational resources; do not reproduce copyrighted/paywalled books without permission.
