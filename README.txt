TCF Students Portal: phone app
================================

This folder turns the portal into an app students can install on their phones.
The portal itself does not change: it still runs from Apps Script and reads your sheets live.


1. PORTAL LINK
   - Already filled in config.js. Nothing to do.

2. PUT IT ONLINE WITH GITHUB PAGES (free, about 5 minutes)
   - Sign up or sign in at github.com.
   - Top right "+" > New repository. Name: tcf-portal. Choose Public. Click Create repository.
   - Click "uploading an existing file". Open this folder, select EVERYTHING inside it
     (all 12 files)
     and drag it onto the page. Click Commit changes.
   - Settings > Pages (left menu). Under "Build and deployment": Source = Deploy from a branch,
     Branch = main, folder = / (root). Click Save.
   - Wait 1 to 2 minutes and refresh. The link appears at the top:
     https://YOUR-USERNAME.github.io/tcf-portal/

3. SHARE THE NEW LINK
   - Give students the GitHub link instead of the long Apps Script link
     (on slips: python make_slips.py --link https://YOUR-USERNAME.github.io/tcf-portal/).
   - Android (Chrome): an "Install" card appears at the top. Tap Install.
     Or use Chrome's menu (⋮) > "Add to Home screen" / "Install app".
   - iPhone (Safari): tap Share > "Add to Home Screen".
   - The TCF leaf icon appears on the phone. It opens full screen, like an app.


WHEN YOU UPDATE THE PORTAL
   Nothing to do here. Keep using Deploy > Manage deployments > Edit > New version
   in Apps Script, so the /exec link stays the same.
   Only if you ever create a brand-new deployment (a new /exec link): open config.js on
   GitHub, click the pencil icon, paste the new link, and Commit changes.


WHAT'S INSIDE
   index.html            the app screen (opening screen, offline screen, install card)
   config.js             the portal link: the only file you edit
   manifest.webmanifest  app name, icon and colours, so phones can install it
   sw.js                 lets the app open quickly and show "You're offline" without internet
                   app icons (TCF leaf on portal green)
