# Done Right launcher

Home-screen launcher for GAI Done Right (Georgia Insulation's QA/QC app). The page carries the home-screen icon and forwards to the app; the app itself needs a @georgiainsulation.com sign-in.

- https://donerightapp.org/ → Live, https://donerightapp.org/beta/ → Beta, https://donerightapp.org/dev/ → developer beta (made-up data, developer account only). Beta and dev each have their own icon (BETA / DEV band).
- Open the link in Safari, tap Share → Add to Home Screen. The page rewrites its own address to `?go=1`, which is what the home-screen icon saves, so the icon goes straight to the app.

© 2026 Adam Butson. Code for the app is in a private repo.

GAI site: gai/index.html is copied from AdamButson/gaiqaqc web/index.html on each Live release (0.15.71).
