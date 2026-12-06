MY MONEY PLAN - install steps

1. Put every file in this folder on a free web host (all in the same folder):
   - Netlify: go to app.netlify.com/drop, sign in, drag this whole folder onto the page.
   - or GitHub Pages: make a repository, upload these files, then turn on Pages in Settings.
2. Open the address the host gives you on your phone.
3. iPhone (Safari): Share button, then Add to Home Screen.
   Samsung/Android (Chrome): three dots, then Install app (or Add to Home screen).
4. Open it from the new icon. It opens full-screen with no address bar and works offline after the first visit.

Notes
- Your numbers are saved on the phone, inside the installed app. They do not move between phones, so enter them again when you switch to the Samsung.
- The address must start with https:// or the install and offline parts will not work.
- To change the app later, replace index.html on the host. Then change CACHE='money-plan-v1' to 'money-plan-v2' in sw.js so phones pick up the update.
