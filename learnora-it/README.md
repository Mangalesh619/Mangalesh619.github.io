# Learnora IT course website

Static site. Course HTML is AES-GCM encrypted in `courses/*.enc.json` and decrypted in-browser only after the account owns the course. NOTE: on static hosting this is obfuscation-level protection, not real DRM — a technical user can extract content. Real protection needs a server + payment verification. Checkout is TEST MODE (no real money) until a payment gateway is connected. Firebase project: learnora-apps (RTDB Singapore); Email/Password Auth must be enabled in Firebase console + web API key added to go live with cloud accounts.


Payments: set PAY in index.html. Verify each UTR in your bank app, then make a code with unlock-code-maker.html (keep that file private).
