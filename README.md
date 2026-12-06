# mahfuz portfolio: GitHub Pages + free Supabase dashboard

Files: index.html (site), admin.html (dashboard), config.js (your 3 keys), backend.js, setup.sql, .nojekyll

1. supabase.com > Sign in with GitHub > New project (free). Wait until it is ready.
2. SQL Editor > New query > paste all of setup.sql > Run.
3. Authentication > Users > Add user > Create new user: your email + a strong password (tick Auto Confirm).
   Authentication > Sign In / Providers > turn OFF "Allow new users to sign up".
4. Project Settings > API: copy Project URL and the anon / publishable key. Put them and your admin email in config.js.
5. GitHub repo > upload all files > Settings > Pages > Deploy from branch: main, folder / (root).
6. Site: https://USERNAME.github.io/REPO/   Dashboard: .../admin.html (password = the one from step 3).
